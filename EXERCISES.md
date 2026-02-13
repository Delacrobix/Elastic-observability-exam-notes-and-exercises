# Exercises extracte from the practice exam

## Exercise 1  

Install the Docker integration to collect metrics only from the containers running on the host machine and meet the following requirements:

- Name the integration as `docker`.
- Add the integration to the agent policy named `Practice Exam`.
- If the `Practice Exam` policy does not exist also meet the following requirements:
  - Install the Elastic Agent in your host.
  - Use the default enrollment token to enroll the agent.
  - Use `--certificate-authorities=/home/elastic/ca/ca.crt` for setting the path to the certificate authorities at the end, so the agent can communicate with Elasticsearch and Kibana.

## Exercise 2

Install the MySQL integration to collect logs and metrics from the MySQL server running on the host machine and meet the following requirements:

- Name the integration as `mysql`.

- Set `root` and `petclinic` as the username and password for collecting metrics from the MySQL host.
- Add the integration to the agent policy named Practice Exam.
- If the Practice Exam policy does not exist also meet the following requirements:
  - Install the Elastic Agent in your host.
  - Use the default enrollment token to enroll the agent.
  - Use `--certificate-authorities=/home/elastic/ca/ca.crt` for setting the path to the certificate authorities at the end, so the agent can communicate with Elasticsearch and Kibana.
## Exercise 3

Set up the **APM** preconfigured machine learning job to detect anomalies in transaction latency, throughput and error percentage for metric data. Also meet the following requirement:

- Start job running in real time.

## Exercise 4  

Use the APM data available in your deployment to create a Rare machine learning job and meet the following requirements:

- Use full data.
- Use the Rare detector to find rare values overtime in the `client.geo.city_name` field.
- Set the Job ID to `apm_rare_city`.
- Add the job the the `apm` group.
- Start job running in real time.

## Exercise 5 

Create a map visualization that meets the following requirements:

- Add a Documents layer.
- Use the APM Data view.
- Display the `client.geo.location` Geospatial field.
- Name the layer as `Petclinic accesses`.
- Save the visualization as `Petclinic accesses` and add to the library.
- You don't need to add the visualization to any existing dashboard.

## Exercise 6

Create a dashboard that meets the following requirements:

- Add the CPU Usage visualization from system metrics.
- Add the Memory Usage visualization from system metrics.
- Add the System Load visualization from system metrics.
- Add the Network Traffic (Bytes) visualization from system metrics.
- Save the dashboard as `Practice Exam Metrics`.

![alt text](/assets/image.png)

**TIP:** You can find the visualizations in the `[Metrics System] Host overview`
dashboard.

## Exercise 7 

Create an Alert that meets the following requirements:

- Name the alert as `Petclinic latency threshold`.
- Check every `5 minutes` and Notify `On status change`.
- Use the `Latency threshold` rule type on APM data.
- Alert WHEN the `95th percentile` of any service IS ABOVE `100ms` FOR THE LAST `5 minutes`.
- Send an email to your registered email when `Threshold met`.

## Exercise 8
Install Heartbeat on the host to monitor the uptime of Petclinic by meeting the following requirements:

- Monitor `petclinic-server` using `tcp` on port 8000 every 1 minute.
- Monitor `petclinic-client` using `tcp` on port 4000 every 1 minute.
- Monitor `address-finder` using `tcp` on port 5000 every 1 minute.
- Send the uptime data being collected to the Elasticsearch instance running on the `elasticsearch` server:
  - Recall the username and password are `training` and `nonprodpwd`, respectively.
  - The Elasticsearch instance responds via `https` on port 9200.
  - The Elasticsearch instance requires a certificate authority from `/home/elastic/ca/ca.crt`.

## Exercise 9 

Use the User Experience app to answer the following questions about the 95th percentile of the Petclinic application during the Last 15 minutes:

- What is the total page load?
- What is the total page views?
- What is the most used operating system?
- What is the most used browser?
- What is the most frequent location?

## Exercise 10 

Install the Custom Logs integration to collect logs from `/var/1og/kern.1og` and meet the following requirements:

- Name the integration as `kernel-log`.
- Use `kernel` as the dataset name.
- Define a pipeline named `kernel_logs_pipeline` to parse any `message` field in the following format:

```
Aug 30 20:07:17 ip-172-31-39-31 kernel: [ 4978.629546] TCP:
request_sock_TCP: Possible SYN flooding on port 22. Sending cookies.
Check SNMP counters.
```

- Parse lines into the following fields: `@timestamp`, `host.name`, `event.type`, `event.timestamp`, and `event.message`.
- Convert `@timestamp` to the default IS08601 format.
- Convert `event.timestamp` to `double`.
- Remove the original `message`.
- Test your pipeline with the following documents:

```json
{
  "_source": {
    "message": "Aug 30 20:07:17 ip-172-31-39-31 kernel: [ 4978.629546]\nTCP: request_sock_TCP: Possible SYN flooding on port 22. Sending cookies.\nCheck SNMP counters."
  }
},
{ 
  "_source": {
    "message": "Aug 30 21:39:10 ip-172-31-39-31 kernel: [ 20.407040]\nloop6: detected capacity change from 0 to 8"
  }
},
{
  "_source": {
    "message": "Aug 30 21:39:03 ip-172-31-39-31 kernel: [ 12.909227]\ndevice veth96fbb7e entered promiscuous mode"
  }
}
```

The output should be similar to the one as follows:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_version": "-3",
        "_source": {
          "host": {
            "name": "ip-172-31-39-31"
          },
          "@timestamp": "2024-08-30T20:07:17.000Z",
          "event": {
            "message": "TCP: request_sock_TCP: Possible SYN flooding on port 22. Sending cookies. Check SNMP counters.",
            "type": "kernel",
            "timestamp": 4978.629546
          }
        },
        "_ingest": {
          "timestamp": "2024-01-12T16:31:59.636798299Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_version": "-3",
        "_source": {
          "host": {
            "name": "ip-172-31-39-31"
          },
          "@timestamp": "2024-08-30T21:39:10.000Z",
          "event": {
            "message": "loop6: detected capacity change from 0 to 8",
            "type": "kernel",
            "timestamp": 20.40704
          }
        },
        "_ingest": {
          "timestamp": "2024-01-12T16:31:59.636815054Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_version": "-3",
        "_source": {
          "host": {
            "name": "ip-172-31-39-31"
          },
          "@timestamp": "2024-08-30T21:39:03.000Z",
          "event": {
            "message": "device veth96fbb7e entered promiscuous mode",
            "type": "kernel",
            "timestamp": 12.909227
          }
        },
        "_ingest": {
          "timestamp": "2024-01-12T16:31:59.636818791Z"
        }
      }
    }
  ]
}
```

- Add the integration to the agent policy named `Practice Exam`.
- If the `Practice Exam` policy does not exist also meet the following requirements:
  - Install the Elastic Agent in your host.
  - Use the default enrollment token to enroll the agent.
  - Use `--certificate-authorities=/home/elastic/ca/ca.crt` for setting the path to the certificate authorities at the end, so the agent can communicate with Elasticsearch and Kibana.

# Others exercises

## Exercise 11

Configure the `checkoutservice` server so that its system metrics are being collected and shipped to the `elasticsearch` instance.

## Exercise 12

- What is the average number of requests per minute being handled by the `shippingService` process?
- Which transaction of the shippingService has the largest impact?

## Exercise 13

The `recommendationservice` server has a Python application running on it that provides product recommendations for the Hipster
Shop. The Python process is sending log events to `/home/elastic/logs/recommendationservice.log`. Configure `recommendationservice` so that these log events are being sent to the Elasticsearch instance running on `elasticsearch`.