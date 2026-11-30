# Week 13 Lecture: CI/CD with GitHub Actions and Jenkins

Follow this guide from top to bottom. You type every command in a real terminal **on your own laptop**: Terminal on macOS, your Linux terminal, or the **Ubuntu (WSL 2) app** on Windows. You need Git and a GitHub account with an SSH key (Week 6), and Python 3. GitHub Actions runs on GitHub's computers, so you do not need Docker on your laptop today.

## Setup

Check your tools before you start. Every command must answer without an error:

```bash
git --version  # Git answers with a version.
```

```bash
python3 --version  # Python 3 answers with a version.
```

```bash
ssh -T git@github.com  # GitHub answers "Hi YOUR-USERNAME! You've successfully authenticated". If not, repeat the SSH key part of Week 6.
```

On Ubuntu or WSL, install the virtual environment tool once. **Skip this on macOS:**

```bash
sudo apt update && sudo apt install -y python3-venv  # Ubuntu and WSL only.
```

## How to follow this guide

- Every `bash` box is **one command** (or one file you create). The text after `#` says what it does. Copy the whole box, paste it, press Enter, then go to the next box.
- Every step has the same shape: **Goal**, a figure, the commands, **You should see**, and **If you do not**. Do not go to the next step until you see what you should see.
- Steps and subsections marked **REFERENCE** are not presented in class. The full detail stays here for you to read on your own.
- All practice work happens in one folder, `~/ci-practice`. If you close the terminal, open a new one and run:

```bash
mkdir -p ~/ci-practice && cd ~/ci-practice && if [ -f .venv/bin/activate ]; then source .venv/bin/activate; fi  # Come back to the practice folder. (Only after Step 1.)
```

The hands-on part is GitHub Actions (Steps 1 to 5). Jenkins is explained at the end, and you only read it: you install nothing.

---
## The big picture

### The problem

Five developers change the same code every day. One of them breaks it and nobody notices. **CI/CD** solves this: a machine runs the same checks on **every change**.

![Without CI a bug stays hidden under more changes until a big release takes the site down. With CI the tests run on every push, a red cross shows the bug, and the fix turns it green](images/without-with-ci.svg)

### Three names that people mix up

![Continuous Integration: you push, the machine builds and tests, and it stops there. Continuous Delivery: the machine also packages the change, then a person approves the release. Continuous Deployment: the machine also releases the change, no person is needed](images/ci-cd-levels.svg)

| Name | Meaning |
|---|---|
| **Continuous Integration (CI)** | Every push is built and tested automatically |
| **Continuous Delivery** | Every change that passes is **ready** to release. A person presses the button. |
| **Continuous Deployment** | Every change that passes is released **automatically** |

### A pipeline

A **pipeline** is the ordered list of stages that a change goes through.

![A good change passes checkout, install, lint, test, build image and deploy. A broken change fails at test, so build image and deploy do not run](images/pipeline-fail-fast.svg)

**Fail fast:** quick checks come first, slow stages come last. **A red pipeline is the team's top priority:** fix it before anything else.

### Terminology

| Word | Meaning |
|---|---|
| **Pipeline** | The stages a change goes through: build, test, package, deploy |
| **Lint** | A check that reads the code and looks for mistakes, without running it |
| **Test** | A small function that calls your code and checks the answer |
| **Runner** | The computer that runs a job of GitHub Actions |
| **Trigger** | The event that starts the pipeline, for example a push |
| **Artifact** | A file that a pipeline produces and keeps: a Docker image, a package, a report |

---
## GitHub Actions

### Step 1. A small project with tests

**Goal:** have a program, and tests that check it, on your laptop.

![You write a test with assert. pytest calls your function and compares the answer. Equal means passed, shown as a dot. Different means failed, shown as F. One F makes the pipeline red](images/test-checks-code.svg)

**1a.** Create the project folder:

```bash
mkdir -p ~/ci-practice && cd ~/ci-practice && git init -b main  # Create the folder and make it a Git repository.
```

**1b.** The program. It calculates an average, with two mistakes on purpose (an unused import, and nothing to handle an empty list):

```bash
cat > calc.py <<'EOF'
"""A tiny module to test."""

import os


def average(numbers):
    """Return the average of a list of numbers. An empty list gives 0."""
    return sum(numbers) / len(numbers)
EOF
```

**1c.** The tests. A test is a function whose name starts with `test_`. The line with `assert` says what must be true:

```bash
cat > test_calc.py <<'EOF'
from calc import average


def test_average_of_three():
    assert average([1, 2, 3]) == 2


def test_average_of_empty_list():
    assert average([]) == 0
EOF
```

**1d.** The tools, in a virtual environment (a private folder of Python packages):

```bash
python3 -m venv .venv && source .venv/bin/activate  # Create and activate it. Your prompt now shows (.venv).
```

```bash
pip install -q pytest ruff  # pytest runs the tests. ruff is the linter.
```

```bash
printf '.venv/\n__pycache__/\n.pytest_cache/\n.ruff_cache/\n' > .gitignore  # Git must ignore the environment and the caches.
```

**1e.** Lint the code:

```bash
ruff check .  # Look for mistakes without running the code.
```

**You should see**

```text
F401 [*] `os` imported but unused
 --> calc.py:3:8
...
Found 1 error.
```

`ruff` caught the unused `import os` without running the program.

**1f.** Run the tests:

```bash
pytest -q  # Run the tests.
```

**You should see**

```text
.F                                    [100%]
...
>       return sum(numbers) / len(numbers)
E       ZeroDivisionError: division by zero
...
1 failed, 1 passed in 0.01s
```

The dot means the first test passed; `F` means the second test failed because `average([])` divided by zero.

**1g.** Fix both mistakes in `calc.py` (remove `import os` and return `0` when `numbers` is empty), then run both checks again:

```bash
cat > calc.py <<'EOF'
"""A tiny module to test."""


def average(numbers):
    """Return the average of a list of numbers. An empty list gives 0."""
    if not numbers:
        return 0
    return sum(numbers) / len(numbers)
EOF
```

```bash
ruff check . && pytest -q  # Both checks must pass now.
```

**You should see**

```text
All checks passed!
..                                    [100%]
2 passed in 0.00s
```

Two dots mean that two tests passed. The time, and the space before `[100%]`, can be different on your screen.

**If you do not:** `command not found` means the environment is not active. Run `source .venv/bin/activate`. `No module named 'calc'` means you are not in `~/ci-practice`.

### Step 2. Write the workflow

**Goal:** GitHub runs the same two checks on every push.

![Step 1: you push calc.py, test_calc.py and ci.yml. Step 2: GitHub reads ci.yml and the trigger matches. Step 3: GitHub starts a job on a runner, a new empty computer, which gets the code, installs the tools, lints and tests. Step 4: the runner sends back a green check or a red cross](images/push-to-result.svg)

A **workflow** is a YAML file in the folder `.github/workflows/`. It says **when** to run (`on`), **where** to run (`runs-on`) and **what** to do (`steps`).

**2a.** Create it:

```bash
mkdir -p .github/workflows  # GitHub looks in exactly this folder. Note the dot and the s.
```

```bash
cat > .github/workflows/ci.yml <<'EOF'
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@v5
      - name: Install the tools
        run: pip install pytest ruff
      - name: Lint
        run: ruff check .
      - name: Test
        run: pytest -q
EOF
```

**2b.** Read it. A box inside a box means that this part belongs to that part:

![The CI workflow in boxes: the trigger on lines 3 to 6, the job test on lines 8 to 19, and its four steps: get the code, install the tools, lint, test](images/workflow-anatomy.svg)

| Line | Text | Meaning |
|---|---|---|
| 1 | `name: CI` | The title that you see on GitHub |
| 3 to 6 | `on:` | The **triggers**: every push to `main`, and every pull request. A push to another branch does not start it. |
| 8, 9 | `jobs:` `test:` | The list of jobs. This file has one job, and you chose its name: `test`. |
| 10 | `runs-on: ubuntu-latest` | The **runner**: a new Ubuntu virtual machine for this job. It is empty, and it is deleted at the end. |
| 11 | `steps:` | What to do, in order. Each step starts with a dash and has a `name`. |
| 13 | `uses: actions/checkout@v5` | Copy your repository to the empty runner. `uses` runs a ready-made tool from GitHub (an **action**). `@v5` is its version. |
| 15 | `run: pip install pytest ruff` | `run` is a shell command, as you type it on your laptop. The runner already has Python. |
| 17, 19 | `run: ruff check .` `run: pytest -q` | The two checks. A command that ends with an error makes its step red, and the steps after it do not run. |

**2c.** Create an **empty public** repository named `ci-practice` at <https://github.com/new>. Do not add a README. Then:

```bash
git add -A && git commit -m "Lint and test on every push"  # Save everything.
```

```bash
git remote add origin git@github.com:YOUR-USERNAME/ci-practice.git  # Link your GitHub repository. Use your own user name.
```

```bash
git push -u origin main  # Upload. This push is the trigger.
```

**2d.** Open `https://github.com/YOUR-USERNAME/ci-practice` in the browser and find your run:

![Four clicks: click the Actions tab, click the title of your run, click the job test, click a step to read its output](images/actions-page.svg)

**You should see** a green check, and `2 passed` in the step **Test**.

**If you do not:** no run in the Actions tab means that the file is not in `.github/workflows/`, or you did not push. `Invalid workflow file` means a YAML mistake: check the spaces at the start of the line that GitHub names. If a step is red, open it and read its last lines.

### Step 3. Break it, then fix it

**Goal:** see the pipeline catch a bug before it reaches `main`.

![On the branch break-it you commit a bug, the pull request shows failed checks, you revert the bug, and the pull request shows passed checks. The branch main is never broken](images/pr-red-green.svg)

**3a.** Make a branch and add a bug (the function forgets to divide):

```bash
git switch -c break-it  # Create a branch for the experiment.
```

```bash
sed -i.bak 's/return sum(numbers) \/ len(numbers)/return sum(numbers)/' calc.py && rm calc.py.bak  # Add the bug.
```

```bash
pytest -q  # Your laptop already shows the problem.
```

**You should see**

```text
F.                                    [100%]
...
>       assert average([1, 2, 3]) == 2
E       assert 6 == 2
...
1 failed, 1 passed in 0.01s
```

`...` means that some lines are left out. The time can be different. Read it like this: the test wanted `2`, your code gave `6`.

**3b.** Imagine you did not run the tests. Push the bug:

```bash
git commit -am "Break average on purpose" && git push -u origin break-it  # Push the broken branch.
```

**3c.** On GitHub, click **Compare & pull request** in the yellow banner, then **Create pull request**. This is the trigger: a pull request into `main`.

**You should see** after about a minute a red cross and **Some checks were not successful**. Click **Details** to read the failed step. It is the same message as on your laptop.

GitHub warns you, but it does not block the merge by default. Teams add a rule (**branch protection**) that does.

**3d.** Fix it with a revert (Week 6):

```bash
git revert --no-edit HEAD  # Undo the bug with a new commit.
```

```bash
git push  # The pull request runs the checks again.
```

**You should see** the same pull request turn green. You do not need to merge it.

```bash
git switch main  # Go back to main for the next step.
```

### Step 4. A matrix: many versions at once

**Goal:** find a bug that exists only on one Python version, then fix it.

Your code works on your laptop. Does it work on the Python version of your users? A **matrix** runs the same job once for each version.

![The job test is written once with a matrix of 3.11, 3.12 and 3.13. First try: 3.11 fails because it has no itertools.batched, 3.12 and 3.13 pass. After the fix: all three pass](images/matrix.svg)

**4a.** On a new branch, add a function that splits a list into groups of two. It uses `batched`, which exists only **since Python 3.12**:

```bash
git switch -c versions  # A branch for this step, so main stays green.
```

```bash
cat > calc.py <<'EOF'
"""A tiny module to test."""

from itertools import batched


def average(numbers):
    """Return the average of a list of numbers. An empty list gives 0."""
    if not numbers:
        return 0
    return sum(numbers) / len(numbers)


def pairs(numbers):
    """Split a list into groups of two."""
    return list(batched(numbers, 2))
EOF
```

```bash
cat > test_calc.py <<'EOF'
from calc import average, pairs


def test_average_of_three():
    assert average([1, 2, 3]) == 2


def test_average_of_empty_list():
    assert average([]) == 0


def test_pairs():
    assert pairs([1, 2, 3, 4]) == [(1, 2), (3, 4)]
EOF
```

**4b.** Add the matrix to the workflow:

```bash
cat > .github/workflows/ci.yml <<'EOF'
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.11", "3.12", "3.13"]
    steps:
      - name: Get the code
        uses: actions/checkout@v5
      - name: Install Python ${{ matrix.python-version }}
        uses: actions/setup-python@v6
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install the tools
        run: pip install pytest ruff
      - name: Lint
        run: ruff check .
      - name: Test
        run: pytest -q
EOF
```

Only these lines are new:

| Line | Text | Meaning |
|---|---|---|
| 12 | `fail-fast: false` | If one version fails, let the others finish |
| 13, 14 | `matrix:` `python-version: [...]` | Run the job once for each value in the list |
| 19 to 21 | `uses: actions/setup-python@v6` | Install the Python version you ask for. `with` gives it the setting. |
| 18, 21 | `${{ matrix.python-version }}` | GitHub puts the value here before it runs the line. Ansible does the same with `{{ ... }}`. |

```bash
git commit -am "Add pairs and test on three Python versions" && git push -u origin versions  # Push the branch.
```

Open a pull request from `versions` into `main`, as in Step 3.

**You should see** `test (3.12)` and `test (3.13)` green, and `test (3.11)` **red**. Open it. The step **Test** says:

```text
ImportError: cannot import name 'batched' from 'itertools'
```

The same code, the same tests. Only the Python version is different. (On your laptop `pytest -q` passes or fails for the same reason: look at `python3 --version`.)

**4c.** Fix it: do the same work without `batched`, so that it runs on every version:

```bash
cat > calc.py <<'EOF'
"""A tiny module to test."""


def average(numbers):
    """Return the average of a list of numbers. An empty list gives 0."""
    if not numbers:
        return 0
    return sum(numbers) / len(numbers)


def pairs(numbers):
    """Split a list into groups of two."""
    return [tuple(numbers[i:i + 2]) for i in range(0, len(numbers), 2)]
EOF
```

```bash
git commit -am "Make pairs work on Python 3.11" && git push  # The pull request runs the checks again.
```

**You should see** all three jobs green.

**4d.** Now it is safe to bring the branch into `main`:

```bash
git switch main && git merge versions && git push  # main gets the matrix and the fixed code.
```

### Step 5. Build an image, but only after the tests

**Goal:** package the program as a Docker image when every test has passed.

![When all three test jobs pass, the job package runs docker build and docker run. When one test job fails, package is skipped and no image is built](images/needs.svg)

**5a.** A Dockerfile, as in Week 9:

```bash
cat > Dockerfile <<'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY calc.py .
EOF
```

**5b.** Add the job `package` at the **end** of the workflow. `>>` adds to the file:

```bash
cat >> .github/workflows/ci.yml <<'EOF'

  package:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@v5
      - name: Build the image
        run: docker build -t ci-practice:${{ github.sha }} .
      - name: Run the image
        run: docker run --rm ci-practice:${{ github.sha }} python -c "import calc; print(calc.average([2, 4]))"
EOF
```

```bash
git add -A && git commit -m "Build an image after the tests" && git push  # Push to main.
```

| Text | Meaning |
|---|---|
| `package:` | A second job. It is indented as much as `test:`, so it is also inside `jobs:`. |
| `needs: test` | Start only after **all** `test` jobs have passed |
| `uses: actions/checkout@v5` | Again, because a new job is a new, empty computer |
| `${{ github.sha }}` | The ID of the commit. Every commit gets its own image tag. |

**You should see** the three test jobs first, then `package`. The step **Run the image** prints `3.0`.

**If you do not:** `package` is grey (skipped) when a test job failed. If it appears next to `test` and starts at the same time, `needs: test` is missing. If GitHub says `Invalid workflow file`, you ran 5b twice: repeat the box of 4b, then 5b once.

### Secrets

> **REFERENCE** Not presented in class. Read it on your own.

A pipeline often needs a password or a token. **Never write it in the workflow.** On GitHub, open **Settings > Secrets and variables > Actions** in your repository and add it there. A workflow reads it as `${{ secrets.NAME }}`, and GitHub hides it in the logs.

### Keep an artifact

> **REFERENCE** Not presented in class. Read it on your own.

The runner is deleted after the job, and the image of Step 5 disappears with it. To keep a result, a real pipeline pushes the image to a registry such as Docker Hub, or saves a file with the action `actions/upload-artifact`.

---
## Jenkins

**Jenkins** is a free, open-source program that runs pipelines, like GitHub Actions. The big difference: you install it on **your own server** and you look after it. You do not install it today.

### Which one, and when?

| | GitHub Actions | Jenkins |
|---|---|---|
| Who runs it | GitHub | You: install, update, back up, secure |
| Setup | Add one file | A server, plug-ins and jobs |
| Pipeline file | `.github/workflows/NAME.yml`, in YAML | `Jenkinsfile`, in Groovy |
| Works with | GitHub | Any Git server |
| Choose it when | The code is on GitHub and you want to start now | The code must stay inside the company, you need special hardware, or the company already uses Jenkins |

### Read a Jenkinsfile

It is the same pipeline in another language. The same colour means the same idea:

![The Jenkinsfile and ci.yml side by side: agent any matches runs-on, triggers with pollSCM matches on push, and sh python3 -m pytest matches run pytest. Jenkins gets the code by itself](images/jenkinsfile-vs-actions.svg)

### The Jenkinsfile, part by part

> **REFERENCE** Not presented in class. Read it on your own.

| Part | Meaning | In GitHub Actions |
|---|---|---|
| `pipeline { }` | The whole pipeline. Braces show what is inside what, so the spaces do not matter. | The whole file |
| `agent any` | Run on any free agent | `runs-on` |
| `triggers { pollSCM('* * * * *') }` | Ask Git every minute: is there something new? | `on` |
| `stages { }`, `stage('Test')` | The parts of the pipeline, in order | `jobs` and `steps` |
| `steps { sh '...' }` | Run a shell command | `run` |
| `post { always { } }` | Do this at the end, whatever the result | not used today |

**Why does it ask every minute?** GitHub can send a message to a server on the internet when you push (a **webhook**). A Jenkins server inside a company often cannot be reached from the internet, so it asks instead (**polling**).

### How Jenkins works

> **REFERENCE** Not presented in class. Read it on your own.

![Developers push code to a repository, on GitHub, GitLab or a private server. The Jenkins controller notices the change, reads the Jenkinsfile and decides what to run. Agents, for example a Linux, a Windows and a special hardware computer, do the work. The result goes back to the team. Everything except the repository is run by your company](images/jenkins-overview.svg)

| Word | Meaning | In GitHub Actions |
|---|---|---|
| **Controller** | The Jenkins server. It has the web page, keeps the jobs and decides what runs where. | GitHub |
| **Agent** | A computer that does the work | Runner |
| **Job** | One pipeline in Jenkins, connected to a repository | Workflow |
| **Plug-in** | An extra piece you install, for example for Git, Docker or Slack | Action |

---
**Next:** the Week 13 lab (graded) builds a GitHub Actions pipeline with your own seed.
