# Week 14 Lecture: Monitoring with Nagios and ELK
**NET2008 DevOps · Algonquin College**

Run the commands on your own laptop. You need Docker with Compose (Week 9). Run **one stack at a time**.

---
## The idea

You cannot fix what you cannot see. Monitoring watches your systems all the time and tells you when something breaks.

| Signal | Question |
|---|---|
| **Latency** | How long does a request take? |
| **Traffic** | How many requests arrive? |
| **Errors** | How many requests fail? |
| **Saturation** | How full is the resource (CPU, memory, disk)? |

| Tool | What it does |
|---|---|
| **Nagios** | Checks a service every minute and shows OK or a problem |
| **ELK** (Elasticsearch, Logstash, Kibana) | Stores log events and counts or searches them |

---
## 1. Nagios: watch a web server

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

## 2. Nagios: make it fail

```bash
docker stop practice-target  # Stop the web server. Nagios keeps watching.
```

Wait about 90 seconds and refresh the page. HTTP is now red (**CRITICAL** or **UNKNOWN**). This is the alert.

```bash
docker compose down  # Remove the Nagios stack.
```

---
## 3. ELK: store some log events

On **Linux and WSL**, run this once first: `sudo sysctl -w vm.max_map_count=262144`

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
EOF
```

```bash
docker compose up -d  # Start Elasticsearch. Wait about a minute.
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

```bash
curl -s -X POST "localhost:8690/_bulk?refresh=true" -H 'Content-Type: application/x-ndjson' --data-binary @events.ndjson  # Send the four events. The answer contains "errors":false.
```

## 4. ELK: count the errors

```bash
curl -s "localhost:8690/practice-events/_count"  # How many events? 4.
```

```bash
curl -s -H 'Content-Type: application/json' "localhost:8690/practice-events/_count" -d '{"query":{"range":{"status":{"gte":500}}}}'  # How many server errors (status 500 or more)? 1. This is the Errors signal.
```

```bash
docker compose down  # Remove the stack.
```

---
## Summary

- **Nagios** checks a service on a schedule and turns red when it fails.
- **ELK** stores log events so you can count and search them.
- Watch latency, traffic, errors and saturation.

**Next:** the Week 14 lab (graded) uses your own seed for both stacks. PA4 is due at the end of Week 14. It is submission only: there is no demo.
