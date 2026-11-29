# Week 13 Lecture: CI/CD with GitHub Actions and Jenkins

Follow this guide from top to bottom. You type every command in a real terminal **on your own laptop**: Terminal on macOS, your Linux terminal, or the **Ubuntu (WSL 2) app** on Windows. You need Git and a GitHub account with an SSH key (Week 6), Python 3, and Docker (see [How to install Docker](../week09/W09_Lecture_Containers.md#how-to-install-docker) in Week 9). GitHub Actions runs on GitHub's computers. Jenkins runs in one Docker container on your laptop (about 1 GB of memory).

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

```bash
docker ps  # Docker answers with a table (it can be empty). If it shows an error, start Docker Desktop. You need it only for Jenkins.
```

On Ubuntu or WSL, install the virtual environment tool once. **Skip this on macOS:**

```bash
sudo apt update && sudo apt install -y python3-venv  # Ubuntu and WSL only.
```

## How to follow this guide

- Every `bash` box is **one command** (or one file you create). The text after `#` says what it does. Copy the whole box, paste it, press Enter, then go to the next box.
- Every step has the same shape: **Goal**, a figure, the commands, **You should see**, and **If you do not**. Do not go to the next step until you see what you should see.
- Parts marked **REFERENCE** are not presented in class. Read them on your own.
- All practice work happens in one folder, `~/ci-practice`. If you close the terminal, open a new one and run:

```bash
cd ~/ci-practice && source .venv/bin/activate  # Come back to the practice folder. (Only after Step 1.)
```

| Topic | Steps | What you build |
|---|---|---|
| The big picture | | The words and the idea |
| GitHub Actions | 1 to 7 | A pipeline that checks every push |
| Jenkins | 8 to 11 | The same pipeline on your own server |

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

### Two tools, one idea

| | GitHub Actions | Jenkins |
|---|---|---|
| Where it runs | On GitHub's computers | On a server that you run (today: a container) |
| Pipeline file | `.github/workflows/NAME.yml` | `Jenkinsfile` |
| Language | YAML | Groovy (declarative form) |
| Setup | None: add a file | Install it, add plug-ins, create jobs |
| Typical use | Open source and cloud projects | Company servers and private networks |

Both keep the pipeline **as code in the repository**: it is reviewed and versioned like the program.

---
## GitHub Actions

### Step 1. A small project with tests

**Goal:** have a program, and tests that check it, on your laptop.

![You write a test with assert. pytest calls your function and compares the answer. Equal means passed, shown as a dot. Different means failed, shown as F. One F makes the pipeline red](images/test-checks-code.svg)

**1a.** Create the project folder:

```bash
mkdir -p ~/ci-practice && cd ~/ci-practice && git init -b main  # Create the folder and make it a Git repository.
```

**1b.** The program. It calculates an average:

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
All checks passed!
```

**1f.** Run the tests:

```bash
pytest -q  # Run the tests.
```

**You should see**

```text
..                                    [100%]
2 passed in 0.00s
```

Two dots mean that two tests passed. The time, and the space before `[100%]`, can be different on your screen.

**If you do not:** `command not found` means the environment is not active. Run `source .venv/bin/activate`. `No module named 'calc'` means you are not in `~/ci-practice`.

### Step 2. What will happen after a push

**Goal:** understand the whole path before you build it.

![Step 1: you push calc.py, test_calc.py and ci.yml. Step 2: GitHub reads ci.yml and the trigger matches. Step 3: GitHub starts a job on a runner, a new empty computer, which gets the code, installs Python and the tools, lints and tests. Step 4: the runner sends back a green check or a red cross](images/push-to-result.svg)

| Number | What happens | Who does it |
|---|---|---|
| 1 | You push your commit | You |
| 2 | GitHub reads the files in `.github/workflows/` and looks at the trigger | GitHub |
| 3 | GitHub starts a runner, and the runner does your steps | The runner |
| 4 | The result appears next to your commit | GitHub |

In the next steps you build this one piece at a time.

### Step 3. Your first workflow: say hello

**Goal:** see GitHub run something for you. No tests yet.

A **workflow** is a YAML file in the folder `.github/workflows/`.

**3a.** Create the smallest useful workflow:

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
      - name: Say hello
        run: echo "Hello from the runner"
      - name: Show the files
        run: ls -A
EOF
```

**3b.** Create an **empty public** repository named `ci-practice` at <https://github.com/new>. Do not add a README. Then:

```bash
git add -A && git commit -m "Add the first workflow"  # Save everything.
```

```bash
git remote add origin git@github.com:YOUR-USERNAME/ci-practice.git  # Link your GitHub repository. Use your own user name.
```

```bash
git push -u origin main  # Upload. This push is the trigger.
```

**3c.** Open `https://github.com/YOUR-USERNAME/ci-practice` in the browser and find your run:

![Four clicks: click the Actions tab, click the title of your run, click the job test, click a step to read its output](images/actions-page.svg)

**You should see** a green check. The step **Say hello** prints `Hello from the runner`. The step **Show the files** prints **nothing**. Step 4 explains why.

**If you do not:** no run in the Actions tab means that the file is not in `.github/workflows/`, or you did not push. `Invalid workflow file` means a YAML mistake: check the spaces at the start of the line that GitHub names.

### Step 4. Build the real pipeline, piece by piece

**Goal:** lint and test your code on every push.

**4a. Get the code.** The runner is a new computer. Your files are not on it:

![Without checkout, ls -A on the runner prints nothing. With actions/checkout, it prints your files, because checkout copies your repository to the runner](images/empty-runner.svg)

Add one step. `uses` runs a ready-made **action** that somebody else wrote:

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
      - name: Show the files
        run: ls -A
EOF
```

```bash
git commit -am "Check out the code" && git push  # Push to main. The workflow runs again.
```

**You should see** in the step **Show the files**: `.git`, `.github`, `.gitignore`, `calc.py` and `test_calc.py`.

**4b. Install, lint and test.** Now the runner has your code. Give it Python and the tools, then run the same two checks as on your laptop:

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
      - name: Install Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Install the tools
        run: pip install pytest ruff
      - name: Lint
        run: ruff check .
      - name: Test
        run: pytest -q
EOF
```

```bash
git commit -am "Lint and test on every push" && git push  # Push to main.
```

**You should see** a green run with your five named steps. The step **Test** ends with `2 passed`.

**If you do not:** open the red step and read its last lines. `ruff: command not found` means the step **Install the tools** is missing.

**4c. Read the file.** Every workflow has the same five parts:

![A workflow file has five parts: name is the title, on says when it runs, the job is what runs together, runs-on says where it runs, and steps say what to do in order](images/workflow-anatomy.svg)

| Part | Meaning |
|---|---|
| `on` | The **triggers**: every push to `main`, and every pull request |
| `jobs` | The jobs. Each job runs on its own new computer. |
| `runs-on` | The type of runner: a new Ubuntu virtual machine |
| `steps` | What to do, in order. A failed step stops the job. |
| `uses` | Run a ready-made action. `@v5` is its version. |
| `with` | The settings of the action |
| `run` | Run a shell command |

### Step 5. Break it, then fix it

**Goal:** see the pipeline catch a bug before it reaches `main`.

![On the branch break-it you commit a bug, the pull request shows failed checks, you revert the bug, and the pull request shows passed checks. The branch main is never broken](images/pr-red-green.svg)

**5a.** Make a branch and add a bug (the function forgets to divide):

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

**5b.** Imagine you did not run the tests. Push the bug:

```bash
git commit -am "Break average on purpose" && git push -u origin break-it  # Push the broken branch.
```

**5c.** On GitHub, click **Compare & pull request** in the yellow banner, then **Create pull request**. This is the trigger: a pull request into `main`.

**You should see** after about a minute a red cross and **Some checks were not successful**. Click **Details** to read the failed step. It is the same message as on your laptop.

GitHub warns you, but it does not block the merge by default. Teams add a rule (**branch protection**) that does.

**5d.** Fix it with a revert (Week 6):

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

### Step 6. A matrix: many versions at once

**Goal:** test on three Python versions without writing three jobs.

![The job test is written once with a matrix of 3.11, 3.12 and 3.13. GitHub runs three jobs at the same time, each on its own runner with its own Python version](images/matrix.svg)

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

```bash
git commit -am "Test on three Python versions" && git push  # Push to main.
```

| Syntax | Meaning |
|---|---|
| `strategy.matrix` | Run the job once for each value in the list |
| `${{ matrix.python-version }}` | The value of this copy of the job |
| `"3.11"` in quotes | Needed. Without quotes YAML reads `3.10` as the number `3.1`. |

**You should see** three jobs: `test (3.11)`, `test (3.12)` and `test (3.13)`, all green.

### Step 7. Build an image, but only after the tests

**Goal:** package the program as a Docker image when every test has passed.

![When all three test jobs pass, the job package runs docker build and docker run. When one test job fails, package is skipped and no image is built](images/needs.svg)

**7a.** A Dockerfile, as in Week 9:

```bash
cat > Dockerfile <<'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY calc.py .
EOF
```

**7b.** Add the job `package` at the **end** of the workflow. `>>` adds to the file:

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

| Syntax | Meaning |
|---|---|
| `needs: test` | `package` starts only after **all** `test` jobs have passed |
| `${{ github.sha }}` | The ID of the commit. Every commit gets its own image tag. |

`package` needs its own checkout, because it runs on its own new computer.

**You should see** the three test jobs first, then `package`. The step **Run the image** prints `3.0`.

**If you do not:** `package` is grey (skipped) when a test job failed. If it appears next to `test` and starts at the same time, `needs: test` is missing. If GitHub says `Invalid workflow file`, you ran 7b twice: repeat Step 6, then 7b once.

### Secrets (REFERENCE)

A pipeline often needs a password or a token. **Never write it in the workflow.** On GitHub, open **Settings > Secrets and variables > Actions** in your repository and add it there. A workflow reads it as `${{ secrets.NAME }}`, and GitHub hides it in the logs.

### Keep an artifact (REFERENCE)

The runner is deleted after the job, and the image of Step 7 disappears with it. To keep a result, a real pipeline pushes the image to a registry such as Docker Hub, or saves a file with the action `actions/upload-artifact`.

---
## Jenkins

Jenkins does the same work on a server that **you** run.

### Step 8. Start Jenkins

**Goal:** have Jenkins running at <http://localhost:8080>.

![Your browser opens localhost:8080. The container named jenkins holds the Jenkins server, and Python with pytest that you install. Its data is in the volume jenkins_home, which survives docker stop and docker rm. Jenkins clones the repository ci-practice from GitHub and reads its Jenkinsfile](images/jenkins-container.svg)

**8a.** Start the container:

```bash
docker run -d --name jenkins -p 8080:8080 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk21  # Start Jenkins. The volume keeps its settings.
```

**8b.** The container has no Python. Install it, because the pipeline runs your tests:

```bash
docker exec -u root jenkins sh -c "apt-get update -qq && apt-get install -y -qq python3 python3-pytest"  # Takes about a minute.
```

```bash
docker exec jenkins python3 -m pytest --version  # pytest answers with a version.
```

**8c.** Wait about a minute, then print the one-time password and copy it:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword  # If the file does not exist yet, wait and repeat.
```

**8d.** Open <http://localhost:8080> and go through the five screens:

![Screen 1: paste the password and click Continue. Screen 2: click Install suggested plugins. Screen 3: wait two to five minutes. Screen 4: create the first admin user. Screen 5: keep the URL and click Save and Finish](images/jenkins-setup.svg)

**You should see** the Jenkins dashboard with **Welcome to Jenkins!** Remember your user name and password.

**If you do not:** check `docker ps`. If `jenkins` is not there, read `docker logs jenkins`. `port is already allocated` means another program uses 8080: stop it, run `docker rm jenkins`, and repeat 8a. `The container name "/jenkins" is already in use` means you have it already: run `docker start jenkins`.

### Step 9. Write a Jenkinsfile

**Goal:** describe the pipeline in a file called `Jenkinsfile`, in your repository.

You know these ideas already. Only the language is new:

![The Jenkinsfile and ci.yml side by side: agent any matches runs-on, triggers with pollSCM matches on push, and sh python3 -m pytest matches run pytest. Jenkins gets the code by itself](images/jenkinsfile-vs-actions.svg)

```bash
cd ~/ci-practice  # Go back to your project.
```

```bash
cat > Jenkinsfile <<'EOF'
pipeline {
    agent any
    triggers {
        pollSCM('* * * * *')
    }
    stages {
        stage('Show the commit') {
            steps {
                sh 'git log -1 --oneline'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m pytest -q'
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished'
        }
    }
}
EOF
```

| Part | Meaning | In GitHub Actions |
|---|---|---|
| `pipeline { }` | The whole pipeline | the whole file |
| `agent any` | Run on any available Jenkins computer | `runs-on` |
| `triggers { pollSCM }` | Ask Git every minute: is there something new? | `on` |
| `stages`, `stage` | The named parts, in order | `jobs`, `steps` |
| `sh` | Run a shell command | `run` |
| `post { always }` | Do this at the end, whatever the result | not used today |

**Why polling?** GitHub can tell a server on the internet about a push (a **webhook**). It cannot reach your laptop, so Jenkins asks GitHub instead.

```bash
git add Jenkinsfile && git commit -m "Add Jenkinsfile" && git push  # Jenkins reads the file from GitHub, so it must be pushed.
```

**You should see** `Jenkinsfile` on the GitHub page of your repository.

### Step 10. Create the job

**Goal:** tell Jenkins where your repository is.

On the Jenkins page click **New Item** and follow the numbers:

![Numbers 1 to 3: type the name ci-practice, click Pipeline, click OK. Numbers 4 to 9, in the section Pipeline: Definition is Pipeline script from SCM, SCM is Git, Repository URL is the https address of your repository, Branch Specifier is */main, Script Path is Jenkinsfile, click Save](images/jenkins-job.svg)

| Number | Field | Value |
|---|---|---|
| 1 | Item name | `ci-practice` |
| 2, 3 | Type | **Pipeline**, then **OK** |
| 4 | Definition | **Pipeline script from SCM** |
| 5 | SCM | **Git** |
| 6 | Repository URL | `https://github.com/YOUR-USERNAME/ci-practice.git` |
| 7 | Branch Specifier | `*/main` |
| 8 | Script Path | `Jenkinsfile` |
| 9 | | **Save** |

**You should see** the page of the job `ci-practice`.

**If you do not:** a red message under the URL means that the address has a typo, or the repository is not public.

### Step 11. Run it and read the result

**Goal:** a green build, then a build that starts by itself.

![Click Build Now, click the build number 1, click Console Output. The console shows the two stages, 2 passed, and the last line Finished: SUCCESS](images/jenkins-build.svg)

**11a.** Click **Build Now**, then **#1**, then **Console Output**.

**You should see** the two stages and `Finished: SUCCESS` as the last line.

**11b.** Now change something and push. The first build has switched the polling on:

```bash
git commit --allow-empty -m "Wake up Jenkins" && git push  # A commit without changes is enough.
```

**You should see** build **#2** start by itself within about a minute.

**11c.** Stop Jenkins when you are done. `docker start jenkins` brings it back with all its settings:

```bash
docker stop jenkins  # The volume keeps everything.
```

**If you do not:** `python3: not found` or `No module named pytest` means that you skipped 8b. `couldn't find any revision to build` means that the Branch Specifier is not `*/main`.

---
## Cheat sheet

| Task | GitHub Actions | Jenkins |
|---|---|---|
| Pipeline file | `.github/workflows/*.yml` | `Jenkinsfile` |
| Where it runs | `runs-on: ubuntu-latest` | `agent any` |
| When it runs | `on: push`, `on: pull_request` | `triggers`, or **Build Now** |
| Get the code | `uses: actions/checkout@v5` | automatic |
| Run a command | `run: cmd` | `sh 'cmd'` |
| Parts of the pipeline | `jobs` and `steps` | `stage` and `steps` |
| Order | `needs:` | the order of the stages |
| Many versions | `strategy.matrix` | not shown here |
| Always do this at the end | not shown here | `post { always { } }` |
| Hide a secret | `${{ secrets.NAME }}` | Credentials |

## If something goes wrong

| Message or symptom | Cause and fix |
|---|---|
| The workflow does not appear in the Actions tab | The file is not in `.github/workflows/` (check the spelling), or it is not pushed. |
| `Invalid workflow file` | A YAML error: wrong spaces or a tab. The page shows the line. |
| Nothing runs after you push a branch | Normal. The triggers are a push to `main` and a pull request. Open the pull request. |
| The test passes on your laptop and fails on GitHub | Another Python version, or a file that you did not commit. Check `git status`. |
| One matrix job is red and the others are cancelled | Normal. GitHub stops the other copies when one fails. Read the red one. |
| The `package` job does not start | A `test` job failed, or `needs:` has a typo. |
| `Permission denied (publickey)` when you push | The SSH key is not set up (Week 6). |
| The Jenkins page does not open | Wait one minute after `docker run`, then read `docker logs jenkins`. |
| Jenkins: `Repository not found` | Use the `https://` address of a **public** repository. |
| Jenkins: build #2 does not start | Run **Build Now** once first. The polling starts after the first build. |
| `Cannot connect to the Docker daemon` | Start Docker Desktop. |

**Next:** the Week 13 lab (graded) builds a pipeline with your own seed, in both tools.
