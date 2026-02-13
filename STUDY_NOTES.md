## Main stack
- Logs data
- APM data
- User experience data
- Metric data
- Synthetics data
- Uptime data

## Tools
### Fleet

- Centralized management for agents
- It is a communication channel back to the Elastic Agent
- You can see the agent, agents policies and manage them in fleet
- Fleet is available in Cloud and self-managed
- The recommended way to install Fleet is to use Fleet-managed Elastic Agent.

#### Configuration

---
### Heartbeat

- Lightweight shipper for uptime monitoring
- Needs an index template to work properly
- Heartbeat along with Beats tools was used before, and is the standard tool of Elastic. This tool is the first recommended option for clients. Elastic Agent is the evolution of Beats tools and it works in conjunction with Fleet. It is instances of Beats working in Kibana.
- To add monitor instances in heartbeat, you need to configure them in the heartbeat.yml file.
```
# heartbeat.yml
heartbeat.monitors:
- type: icmp
  id: ping-myhost
  name: My Host Ping
  hosts: ["myhost"]
  schedule: '*/5 * * * * * *'
- type: tcp
  id: myhost-tcp-echo
  name: My Host TCP Echo
  hosts: ["myhost:777"]
  check.send: "Check"
  check.receive: "Check"
  schedule: '@every 5s'
- type: http
  id: service-status
  name: Service Status
  service.name: my-apm-service-name
  hosts: ["http://localhost:80/service/status"]
  check.response.status: [200]
  schedule: '@every 5s'
heartbeat.scheduler:
  limit: 10
  ```
#### Commands
- `/.heartbeat test config` is useful to confirm changes in the configuration file.
- `/.heartbeat test output` is useful to ping the services.
- `/.heartbeat &` starts Heartbeat in background mode.

#### Monitor types
- **HTTP:** Checks availability and performance of HTTP/HTTPS endpoints.
  - What it monitors:
    - HTTP response codes (200, 404, 500, etc.)
    - Response time
    - Body content (can validate it contains certain text)
    - SSL certificates (expiration, validity)
    - Response headers

- **TCP:** Verifies that a TCP port is open and accepting connections.
  - What it monitors:
    - Connectivity to a specific port
    - Connection establishment time
    - Optionally can send/receive data
  - Common use cases:
    - Databases (MySQL 3306, PostgreSQL 5432, Redis 6379)
    - Messaging services (RabbitMQ 5672, Kafka 9092)
    - Internal services without HTTP endpoint

- **ICMP:** Performs ping (ICMP Echo Request) to verify basic network connectivity.
  - What it monitors:
    - Whether the host is reachable at network level
    - Latency (round-trip time)
    - Packet loss
  - Common use cases:
    - Network infrastructure monitoring
    - Verify connectivity to servers/routers
    - Detect network issues before application issues


#### Configuration

---

### APM
- Application Performance Monitoring (APM)
- Can be found in `Observability > APM`
- You can run APM in edge machines or in Elastic Cloud
- APM can be used to monitor frontend and backend performance
- APM is installed by default enrolled with an agent policy. `Management > Integrations > Installed integrations`
- APM allows you to monitor the performance in time of a server or a database.

#### RUM Agent
- Real User Monitoring (RUM) 
- It is usually enabled by default in the Elastic APM integration.

---

### Elastic Agent

Can be installed using an enrollment token on console. The commands can be found when you add an integration and there is no agent enrolled yet. Also can be added using Fleet.

```
TODO: Example
```

---

### KQL syntax

- Can be used in Discover and logs views

---

### Conditionals syntax ingest pipelines

---

### nginx

It is used for load balancing, reverse proxy, and web server.

---
## General notes

- Elasticsearch standard timestamp format is ISO 8601 (e.g., 2023-01-15T13:45:30Z)
- To see all fields or ECS (Elasticsearch Common Schema) go to `Stack Management > Kibana > Data Views`
- Discover tab can be used to quickly check the logs and metrics that are reaching Elasticsearch.
- [file].log: `log.file.path` (save events from a specific log file)
- `Observability > Infrastructure` TODO: pending
- `Observability > Logs > Anomalies` Allows you to create machine learning jobs to detect anomalies in log data.
- `Observability > Logs > Categories` TODO: pending
- `Observability > User Experience` TODO: pending
- Grok patterns can be found using Kibana dev tools console executing `GET _ingest/processor/grok` 


### Logs

Logs describe events that have occurred at a specific point in time (what and when something happened). `Observability > Logs`

**Log example:**
```
[2018-09-07T07:48:00,1271][INFO ][o.e.x.m.MlDailyMaintenanceService] triggering scheduled [ML] maintenance tasks
[2018-09-07T07:48:00,381][INFO ][o.e.x.m.a.TransportDeleteExpiredDataAction] [_8LMCWg] Deleting expired data
[2018-09-07T07:48:00, 648] [INFO ][o.e.x.m.MlDailyMaintenanceService] Successfully completed [ML] maintenance tasks
```

### Metrics
  
Metrics focus on a periodic measurement of a system. They provide quantitative data about performance over time (how much, how many, how often).

**Metric example:**
```
[2018-09-07T06:00:00,000] [filesystem] 50085941248 overlay / 67371577344
[2018-09-07106:05:00,000] [filesystem] 50085917352 overlay / 67371577344
[2018-09-07T06:10:00,000] [filesystem] 50075903715 overlay / 67371577344
```

- Metrics are only taken from your machine, if you have a docker container running and you want to have metrics from it, you need to install the Docker integration `management > Integrations`
- Metrics can be found in discover view.

## Resource links

- [Youtube playlist by Mohamed Saidani explaining the main concepts of Elastic Observability](https://www.youtube.com/playlist?list=PLt2o5FfmWylFrgWlEBhO3OYOfo_N_pPEA)