# Week 14 Lecture: Monitoring with Nagios and ELK
**NET2008 DevOps · Algonquin College**

Follow this guide from top to bottom. You type every command in a real terminal **on your own laptop**: Terminal on macOS, your Linux terminal, or the **Ubuntu (WSL 2) app** on Windows. You need Docker with Compose (see [How to install Docker](../week09/W09_Lecture_Containers.md#how-to-install-docker) in Week 9).

This lecture has three parts:

1. **The big picture:** the ideas and words of monitoring.
2. **Nagios:** Step 1 and Step 2, watch a web server and make it fail.
3. **ELK:** Step 3 to Step 5, store log events, count the errors, and see them in Kibana.

## Setup

Docker must be **running** before you start. Elasticsearch (Step 3) also needs one system setting on Windows and Linux. Open the block for your system:

<details open>
<summary>Windows: Docker Desktop with the Ubuntu (WSL 2) app</summary>

Start **Docker Desktop** from the Start menu and wait until it says it is running. Then, in **PowerShell** (not Ubuntu), run this once for Elasticsearch:

```powershell
wsl -d docker-desktop sysctl -w vm.max_map_count=262144  # Elasticsearch needs this setting. Run it again after a restart.
```

Type every other command of this guide in the **Ubuntu (WSL 2) app**.

</details>

<details>
<summary>macOS</summary>

Start Docker Desktop and wait until the whale icon in the menu bar stops moving. You do **not** need the `sysctl` setting on macOS.

```bash
open -a Docker  # Start Docker Desktop.
```

</details>

<details>
<summary>Ubuntu / Debian Linux</summary>

```bash
sudo systemctl start docker  # Start Docker if it is not running.
```

```bash
sudo sysctl -w vm.max_map_count=262144  # Elasticsearch needs this setting. Run it again after a restart.
```

</details>

Then, on every system (Windows, macOS and Linux):

```bash
docker ps  # Docker must answer with a table (it can be empty). If it says "Cannot connect to the Docker daemon", Docker is not running: start it and wait.
```

```bash
docker compose version  # Compose must answer with a version number.
```

## How to follow this guide

- Every grey box is **one command** (or one file you create). The text after `#` says what it does. Copy the whole box, paste it, press Enter, then go to the next box.
- All practice work happens in one folder, `~/monitor-practice`.
- Run **one stack at a time**. Remove the Nagios stack (`docker compose down`) before you start Elasticsearch.
- If you close the terminal, open a new one and `cd` back to the folder of the step you are on.

---
## The big picture

You cannot fix what you cannot see. Monitoring watches your systems all the time and tells you when something breaks.

### The three parts of monitoring

![Monitoring has three parts. Metrics are numbers over time, such as CPU 82 percent or 40 requests per second. Logs are one text line per event, such as GET /login 500 at 10:41:07. Alerts are a message when something is wrong, such as web-17 is CRITICAL, and a person must act on it](images/three-pillars.svg)

| Part | What it is | Example |
|---|---|---|
| **Metrics** | Numbers measured again and again over time | CPU 82%, 40 requests per second, disk 91% full |
| **Logs** | One text line for each event, with a time | `GET /login 500` at 10:41:07 |
| **Alerts** | A message sent to a person when something is wrong | "web-17 is CRITICAL" |

**Tip:** a number that changes over time is a metric. A line that says what happened at one moment is a log.

### The four golden signals

![The four golden signals. Latency: how long one request takes, for example 120 ms. Traffic: how many requests arrive, for example 40 per second. Errors: how many requests fail, for example 3 percent answer 500. Saturation: how full a resource is, for example 82 percent of the disk](images/golden-signals.svg)

| Signal | Question it answers | Example of a problem |
|---|---|---|
| **Latency** | How long does one request take? | Pages took 0.2 s, now they take 3 s |
| **Traffic** | How many requests arrive? | 40 per second suddenly drops to 0 |
| **Errors** | How many requests fail? | More answers with status 500 |
| **Saturation** | How full is a resource (CPU, memory, disk)? | The disk is 98% full |

If you can watch only four numbers on a service, watch these four.

#### Example: an online store on Black Friday

At 8 a.m. the sale starts and the four signals change one after another:

| Time | What happens | Signal that shows it |
|---|---|---|
| 8:00 | Ten times more shoppers arrive than on a normal day | **Traffic** goes up |
| 8:05 | The servers and the database are almost full | **Saturation** goes up (CPU 98%) |
| 8:10 | The checkout page takes 6 seconds instead of 0.3 | **Latency** goes up |
| 8:15 | Some orders fail with status 500 or 503 | **Errors** go up |

A good team watches traffic and saturation and adds servers **before** latency and errors reach the customers.

### Two ways to collect data: pull and push

![Two kinds of monitoring. Nagios makes an active check (pull): it asks the web server every minute "are you OK?" and turns red when the answer is wrong or does not come. ELK uses log shipping (push): servers send their events to Elasticsearch, so you can search and count them later](images/two-tools.svg)

| | Active check (pull) | Log shipping (push) |
|---|---|---|
| Who starts it | The **monitor** connects and asks | The **server** sends its events |
| Tool today | Nagios | ELK (Elasticsearch) |
| It answers | Is it working **right now**? | **What happened**, and how often? |
| Example | Nagios opens `http://web/` every minute | Each web server sends every log line to Elasticsearch |

### SLI, SLO and good alerts

![SLI, SLO and good alerts. The SLI is the measured number, here 99.2 percent of requests succeeded. The SLO is the target, here 99.5 percent. A good alert fires when the SLI falls below the SLO and a person must act. An alert that fires for every small thing is noise: nobody acts, people ignore it, and a real problem is missed](images/sli-slo-alert.svg)

| Word | Meaning | Example |
|---|---|---|
| **SLI** (service level indicator) | The number you **measure** | 99.2% of requests succeeded this week |
| **SLO** (service level objective) | The **target** for that number | 99.5% must succeed |
| **Alert** | Fires when the SLI is worse than the SLO | 99.2% is below 99.5%: a person must act |

**Rule:** every alert should need a person to act. An alert that nobody acts on is **noise**. People learn to ignore noise, and then they miss the real problem.

### The tools

| Tool | What it does |
|---|---|
| **Nagios** | Active checks. Gives each service a state: OK, WARNING, CRITICAL or UNKNOWN. |
| **ELK** | **E**lasticsearch stores events as JSON documents and counts them. **L**ogstash collects and ships logs. **K**ibana shows the events as searches and charts. |
| **Zabbix** | Collects metrics from an **agent** installed on each server. Graphs and alerts. |
| **Splunk** | Commercial tool that searches **log events**, used by large companies and security teams. |

---
## Nagios

Nagios watches services with **active checks**. You start a web server and Nagios, then you break the web server and see the alert.

### Step 1. Watch a web server

![You write two files. compose.yaml starts two containers on one private network: practice-nagios and practice-target, an nginx web server. practice.cfg tells Nagios what to watch, and it is mounted into the Nagios container. Nagios sends GET / to the target every minute. You open localhost:8680/nagios in your browser to see the result](images/nagios-setup.svg)

| Part | Role |
|---|---|
| `compose.yaml` | Starts two containers on one private network |
| `practice-target` | The web server (nginx) that we watch |
| `practice-nagios` | The monitor. It runs the check `check_http` every minute |
| `conf.d/practice.cfg` | Tells Nagios what to watch: a **host** (the machine) and a **service** (the check on it) |
| `localhost:8680/nagios` | The Nagios page in your browser |

Nagios reaches the target by its container name, `practice-target`, because both containers are on the same Compose network.

```bash
mkdir -p ~/monitor-practice/nagios/conf.d && cd ~/monitor-practice/nagios  # Create the folder.
```

```bash
cat > compose.yaml <<'EOF'
services:
  target:
    image: nginx:1.27-alpine
    container_name: practice-target
  nagios:
    image: jasonrivers/nagios:latest
    container_name: practice-nagios
    ports:
      - "8680:80"
    volumes:
      - ./conf.d:/opt/nagios/etc/conf.d:ro
EOF
```

```bash
cat > conf.d/practice.cfg <<'EOF'
define host {
    use                   linux-server
    host_name             practice-web
    address               practice-target
    max_check_attempts    1
}

define service {
    use                   generic-service
    host_name             practice-web
    service_description   HTTP
    check_command         check_http
    max_check_attempts    1
    normal_check_interval 1
}
EOF
```

```bash
docker compose up -d  # Start the web server and Nagios.
```

Wait about 90 seconds. Open <http://localhost:8680/nagios> (user `nagiosadmin`, password `nagios`) and click **Services**: HTTP is green, **OK**.

#### What the colours mean: the four Nagios states

![The four Nagios states. OK, exit code 0: all is fine. WARNING, exit code 1: look at it soon. CRITICAL, exit code 2: serious trouble, act now. UNKNOWN, exit code 3: the check could not decide](images/nagios-states.svg)

| State | Exit code of the check | Meaning |
|---|---|---|
| **OK** | 0 | All is fine |
| **WARNING** | 1 | Not broken yet, look at it soon |
| **CRITICAL** | 2 | Serious trouble, act now |
| **UNKNOWN** | 3 | The check could not run or could not decide |

A check is a small program. Nagios runs it and uses its **exit code** as the state.

### Step 2. Make it fail

![Before: the Nagios Services page shows practice-web HTTP in green, OK. You run docker stop practice-target and wait 90 seconds. After: the same row is red, CRITICAL, connection refused. This is the alert. You may also see UNKNOWN instead of CRITICAL](images/nagios-ok-critical.svg)

| Before | You do | After about 90 seconds |
|---|---|---|
| The page answers. HTTP is **OK** (green). | `docker stop practice-target` | No answer. HTTP is **CRITICAL** (red) or **UNKNOWN** (orange), and the host is **DOWN**. This is the alert. |

Nagios keeps running while the target is down: the monitor must never stop with the thing it watches. When you start the target again, the state goes back to OK.

```bash
docker stop practice-target  # Stop the web server. Nagios keeps watching.
```

Wait about 90 seconds and refresh the page. HTTP is now **CRITICAL** (red) or **UNKNOWN** (orange), and the host `practice-web` is **DOWN**. This is the alert.

Why UNKNOWN? When a container stops, Docker also removes its name from the network. Nagios cannot even find `practice-target`, so the check says `Invalid hostname/address - practice-target` and cannot decide: that is **UNKNOWN** (exit code 3). Both states mean: something is wrong, act now.

```bash
docker compose down  # Remove the Nagios stack.
```

---
## ELK

ELK stores **log events** and lets you search and count them. Today you start **Elasticsearch** (the store) and **Kibana** (the web page that shows it).

### Step 3. Store log events

On **Windows and Linux**, first run the `vm.max_map_count` command from [Setup](#setup). Without it Elasticsearch stops after a few seconds.

```bash
mkdir -p ~/monitor-practice/elk && cd ~/monitor-practice/elk  # A new folder.
```

```bash
cat > compose.yaml <<'EOF'
services:
  es:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.3
    container_name: practice-es
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    ports:
      - "8690:9200"
  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.3
    container_name: practice-kibana
    environment:
      - ELASTICSEARCH_HOSTS=http://es:9200
    ports:
      - "8691:5601"
    depends_on:
      - es
EOF
```

| Container | Role | Address |
|---|---|---|
| `practice-es` | **Elasticsearch**: stores the events and counts them | `localhost:8690` |
| `practice-kibana` | **Kibana**: a web page that reads from Elasticsearch and shows the events | <http://localhost:8691> |

Kibana reaches Elasticsearch by its service name, `es`, on the Compose network.

```bash
docker compose up -d  # Start Elasticsearch and Kibana. Wait about a minute. The first start downloads the images.
```

```bash
cat > events.ndjson <<'EOF'
{"index":{"_index":"practice-events"}}
{"path":"/login","status":200}
{"index":{"_index":"practice-events"}}
{"path":"/login","status":500}
{"index":{"_index":"practice-events"}}
{"path":"/api/devices","status":200}
{"index":{"_index":"practice-events"}}
{"path":"/api/devices","status":404}
EOF
```

#### The bulk format

![events.ndjson has 8 lines: an action line that says where to put the event, then the event itself, four times. One curl request to _bulk sends the whole file, and Elasticsearch stores 4 documents in the index practice-events](images/elk-bulk.svg)

| Word | Meaning |
|---|---|
| **Index** | A collection of documents, like a table. Here: `practice-events` |
| **Document** | One event, stored as one JSON object |
| **Bulk file** (`.ndjson`) | Many lines in pairs: an **action line** (where to put it), then the **document** |
| `_bulk` | The address that receives a bulk file and stores every document in one request |

Each JSON object must be on **one line**, and the file must end with a newline.

```bash
curl -s -X POST "localhost:8690/_bulk?refresh=true" -H 'Content-Type: application/x-ndjson' --data-binary @events.ndjson  # Send the four events. The answer contains "errors":false.
```

### Step 4. Count the errors

![_count counts every event in practice-events: 4. _count with a range query on status 500 or more counts only the server errors: 1. One error out of four requests is 25 percent: this is the Errors golden signal](images/es-count.svg)

| Request | What it counts | Answer |
|---|---|---|
| `practice-events/_count` | Every document in the index | 4 |
| `practice-events/_count` with `{"query":{"range":{"status":{"gte":500}}}}` | Only documents with status 500 or more (server errors) | 1 |

`gte` means "greater than or equal". One error out of four requests is 25%: that number is the **Errors** golden signal.

```bash
curl -s "localhost:8690/practice-events/_count"  # How many events? 4.
```

```bash
curl -s -H 'Content-Type: application/json' "localhost:8690/practice-events/_count" -d '{"query":{"range":{"status":{"gte":500}}}}'  # How many server errors (status 500 or more)? 1. This is the Errors signal.
```

### Step 5. See the events in Kibana

![Kibana Discover page. The search bar has the query status >= 500. The result says Documents (1), and the table shows one event: path /login, status 500. On the left, the field status shows the top values 200 (50 percent), 404 (25 percent) and 500 (25 percent). Kibana sends the same _count and range query to Elasticsearch for you](images/kibana-discover.svg)

| You do in Kibana | Kibana asks Elasticsearch | You see |
|---|---|---|
| Open **Discover** | all documents in `practice-events` | **Documents (4)** |
| Type `status >= 500` in the search bar | the same `range` query, `gte` 500 | **Documents (1)**: the Errors signal |
| Click the field `status` on the left | how many events have each value | 200: 50%, 404: 25%, 500: 25% |

Kibana does not store anything. It only sends queries to Elasticsearch and draws the answers. You did the same with `curl` in Step 4.

1. Wait until <http://localhost:8691> shows the Kibana home page (up to two minutes the first time).
2. Close the pop-up messages (**Dismiss**). Open the menu (☰), click **Discover**, then **Create data view**.
3. Name: `practice-events`. Index pattern: `practice-events`. Leave **Timestamp field** empty (our events have no time). Click **Save data view to Kibana**.
4. You see **Documents (4)**. In the search bar type `status >= 500` and press Enter: **Documents (1)**.
5. Clear the search. On the left, under **Available fields**, click `status`: **Top values** shows each status code and its share.

```bash
docker compose down  # Remove the stack.
```

---
## Summary

- Monitoring has three parts: **metrics**, **logs** and **alerts**. Watch the four golden signals: latency, traffic, errors, saturation.
- **Nagios** makes active checks (pull) and gives a state: OK, WARNING, CRITICAL, UNKNOWN.
- **ELK** receives log events (push). Elasticsearch stores and counts (`_count`), Kibana shows the same data in the browser (Discover, `status >= 500`).
- An **SLI** is the measured number, an **SLO** is the target. A good alert fires only when a person must act.

**Next:** the Week 14 lab (graded) uses your own seed for both stacks. PA4 is due at the end of Week 14. It is submission only: there is no demo.
