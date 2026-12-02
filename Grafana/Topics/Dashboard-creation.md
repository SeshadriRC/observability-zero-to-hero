# **How to create a Grafana dashboard – Step-by-step**

For DevOps interviews, you should be able to explain how you create a Grafana dashboard from scratch, connect Prometheus as a data source, configure panels, write PromQL queries, and set up alerts.

Let's understand this using a practical production scenario.

## **1. Understand the architecture**

Consider a Kubernetes/OpenShift environment where you want to monitor application and infrastructure health.

[Kubernetes Monitoring with Prometheus & Grafana](https://images.openai.com/static-rsc-4/QSD5F3co7yo5L8saD6zw_4xqbAxSiS5T4zLG1y1JxgU4MIyijO4RG6IjdwGSVoI5GYPWPh4KTqofOX9gW5T-q1GZRs-eX0dSe1zjaNWvE89FEfS211IFSpJRoiI4xZX8XLrTrC5D4P3OTIQauSl1laaV31rlYNun2llrieo20vE?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/kubernetes-monitoring-prometheus-grafana-rohan-tambat-tdjuf?utm_source=chatgpt.com)

The monitoring flow is:

1. **Node Exporter:** Collects Linux server metrics such as CPU, memory, disk and network.
2. **Prometheus:** Scrapes metrics from Node Exporter and application endpoints.
3. **Grafana:** Connects to Prometheus and visualizes the collected metrics.
4. **Alerting:** Grafana or Prometheus Alertmanager sends notifications when predefined conditions are met.

**Example scenario:** Your application is running in Kubernetes, and you want a dashboard to monitor CPU utilization, memory utilization, pod status, application response time and HTTP error rate.

## **2. Install and start Grafana and Prometheus**

For interview preparation, you can explain that Grafana and Prometheus can run on separate servers, containers or Kubernetes pods.

For a simple Docker-based lab:

**Start Prometheus:**

```
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  prom/prometheus
```

**Start Grafana:**

```
docker run -d \
  --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

Access Grafana:

```
http://localhost:3000
```

Default credentials:

```
Username: admin
Password: admin
```

You may be prompted to change the password.

Note: A production setup needs a properly configured Prometheus scrape configuration and persistent storage. These basic commands are just for learning the Grafana interface.

## **3. Add Prometheus as a data source**

[An Introduction to Monitoring Microservices with Prometheus and Grafana | Navendu Pottekkat - The Open Source Absolutist](https://images.openai.com/static-rsc-4/2Jk-OReY3dy2ePFQ8lzG1VkQz0NfESL07oabFg7fXnrH7F-ng4M2jVhfsFjQuhmo-DKayenWe06LiXvedGlOT0WhuXzEpXun5BYQKK5S97Ru7SyRPGTj2706suMGEkzk6Tp7Wi7KNvSMfTHlcexwhI-9ZvjXeg5qh88rCWpWTNE?purpose=inline)

[navendu.me](https://navendu.me/posts/introduction-to-monitoring-microservices/?utm_source=chatgpt.com)

Follow these steps:

1. Log in to Grafana.
2. Navigate to **Connections → Data sources**.
3. Click **Add data source**.
4. Select **Prometheus**.
5. Provide the Prometheus server URL.

For example:

```
http://localhost:9090
```

6\. Click **Save & test**.

Expected result

You should see a successful connection message.

Important interview point: Grafana does not normally collect metrics itself. It queries data sources such as Prometheus, Loki, Elasticsearch, InfluxDB and others.

## **4. Create a new dashboard**

[Installing Grafana on your Kubernetes cluster - TransIP](https://images.openai.com/static-rsc-4/cZf4zduuiPI_wKeukPbQO9DU5Njsd2h6UYsqS9I8vrGpWRNv2oXtQ1iTomCjigJgZ2nLZ1lSAinfX7VK9EQRb9ftTLabBQpmMtDpF2uEVwqIs-lYyBGkXX4XLsy_djVK144zLfvJca2SaBqECwIH-KnmVhdMEj1hUQu14RSjshw?purpose=inline)

[transip.eu](https://www.transip.eu/knowledgebase/7276-installing-grafana-your-kubernetes-cluster?utm_source=chatgpt.com)

Follow these steps:

1. Navigate to **Dashboards**.
2. Click **New → New dashboard**.
3. Click **Add visualization**.
4. Select your Prometheus data source.
5. You will now see the panel editor.

A panel is an individual visualization inside a dashboard.

For example:

- Panel 1 – CPU utilization
- Panel 2 – Memory utilization
- Panel 3 – Disk utilization
- Panel 4 – Pod status
- Panel 5 – Application response time

## **5. Configure your first panel using PromQL**

Let's assume Prometheus is collecting Node Exporter metrics from your Linux servers.

[Beginner’s Hands-On Guide: Monitor Your Computer with Prometheus and Grafana | by Snehatuladhar | Medium](https://images.openai.com/static-rsc-4/nOLPgOA33ZtiquPv3OE3Oa0g-mRHT4Fo_UnPRNx1-XhaDmDNXAAsfo0EE4HPFJE8Z28vdiS5bjI7074FpzzO9SjLgTS8Loz5l6jzoynVabiN6tlPWXZlorLIYU0thLXB_wnfHAZEXk9uBntcKN-NJt0seF1QsfJUMy_Hcui1cXY?purpose=inline)

[medium.com](https://medium.com/%40snehatuladhar098/beginners-hands-on-guide-monitor-your-computer-with-prometheus-and-grafana-e3c9011e47c8?utm_source=chatgpt.com)

**Example 1: CPU utilization**

Query:

```
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Explanation:

- `node_cpu_seconds_total`: Total CPU time spent in different modes.
- `mode="idle"`: Selects idle CPU time.
- `rate(...[5m])`: Calculates the average per-second rate over five minutes.
- `avg by (instance)`: Calculates average idle CPU per server.
- `100 -`: Converts idle percentage into CPU utilization.

Select the visualization type as **Time series**.

Set the panel title to:

`CPU Utilization (%)`

**Example 2: Memory utilization**

```
100 * (
  1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

Set the panel title to:

`Memory Utilization (%)`

**Example 3: Disk utilization**

```
100 * (
  1 -
  node_filesystem_avail_bytes{
    mountpoint="/",
    fstype!=""
  } /
  node_filesystem_size_bytes{
    mountpoint="/",
    fstype!=""
  }
)
```

Set the panel title to:

`Disk Utilization (%)`

**Example 4: Application HTTP request rate**

Assuming your application exposes a Prometheus counter named `http_requests_total`:

```
sum(rate(http_requests_total[5m]))
```

This displays the number of HTTP requests per second.

**Example 5: Application HTTP 5xx error rate**

```
sum(rate(http_requests_total{status=~"5.."}[5m]))
```

This displays the rate of HTTP 5xx errors per second.

Note: These application queries depend on your application exposing the corresponding metrics. Metric names and labels can differ between applications.

## **6. Select visualization types**

Grafana supports different visualization types depending on the metric you want to monitor.

[Panel editor | Grafana documentation](https://images.openai.com/static-rsc-4/u8msKEe85lPStTbDUZnfuS6eGLh9OOkOoreT3nXwf7lsAkm-j_MU_QnEFs5XvJ0dnwsV8CEVxIQo5KY-pKXNomaDG1CJ7gOaKGoZ5oWBddMOa_SrvAS6tQQFYU4BSEudkYobYyulUkkJWcx745lIbJYXOkFeXUksxtEJ3u6lncE?purpose=inline)

**Time series**

CPU, memory, network traffic and response time over time.

[Gauge Panel - Grafana Tutorials](https://images.openai.com/static-rsc-4/1ZWEhYDyT3408eYh79C_cu4KC5c6u7L0xOyJPzeJJttFb2MNyvp9cRWhw9xjVWg85CyqJRbR2lxRVGx1fRhGMpIUa5I0KxYnyQ5dfYyGXRQcmkjxTRyUCDDt4Vxl3axxXy0cDo4IAJUIyYyF47Igy8GtsGe0FmXu1a2AienV7MA?purpose=inline)

**Gauge**

Current CPU and memory utilization.

[What's new in Grafana v7.0 | Grafana documentation](https://images.openai.com/static-rsc-4/XGqwFISyBYtGOoy0BVE0nEJ_gcbEGDAKnwqwbeZcXh9XZFMbQt-FboDiaB4Cp_C_avhjUJ9ddGC8r6TugKE1L64XxmfBrTpaRnAoaBzztg0BBawA59rtJfgIox8KI0hDrHBYI14tljux1mnxELu7EGTksKSxk8SzxE9D2NuisfE?purpose=inline)

**Stat**

Total pods, running pods and error counts.

[Table Panel - Grafana Tutorials](https://images.openai.com/static-rsc-4/Sd2bqo3HAKXU10DONKAGvcDchF3Z8u_2LGqYkFa-WASWJ9Pc4DEP8P7Ncm2VMd9XdTd19cB6Jze6y3ZHJLLOASFr_OG2X1e0FhcFKv9_G7Svf3PlDri1vZlSKliPna_ISEV_8F-dM4pdO8fPoJ6ygjEJr5FigSzUBdo1UqyxOJs?purpose=inline)

**Table**

Pod names, server details and application status.

For every panel:

1. Enter the PromQL query.
2. Select the visualization.
3. Configure the panel title.
4. Configure units (percentage, seconds, bytes, etc.).
5. Configure thresholds if required.
6. Click **Apply**.

## **7. Arrange and save the dashboard**

[Grafana Dashboards & Visualization | Grafana Cloud | Grafana Labs](https://images.openai.com/static-rsc-4/OV7wSBfBMMuidBEokmB1K691qTQcaQNYK7a5sIQ1gV6p_96ovIZ7NZGE5HowsnYyvDmo3DiawGqYq3FMXUmtoEp6ZxclckW1y6NGXQcUz-_48swnL9RPTQyud4VCE7WAlWnfi0hLgWF6mQCvRrVJPYOUIaKScrjZBihrP0LXTZQ?purpose=inline)

[grafana.com](https://grafana.com/grafana/?utm_source=chatgpt.com)

Once you have created multiple panels:

1. Arrange the panels using drag and drop.
2. Resize panels according to your requirements.
3. Set the dashboard time range, such as Last 15 minutes or Last 1 hour.
4. Click **Save dashboard**.
5. Enter a dashboard name.

Example:

`Production Kubernetes Monitoring Dashboard`

You have now created a basic Grafana dashboard.

## **8. Configure dashboard variables**

This is an important topic for DevOps interviews.

Suppose you have 20 Kubernetes namespaces. Instead of creating separate dashboards for each namespace, you can create one dashboard with a namespace dropdown.

[Explore your infrastructure with Kubernetes Monitoring | Grafana Cloud documentation](https://images.openai.com/static-rsc-4/cqcX_PbBeXRiebC4HjsbrO8lIXKfS6UwlTI6ttCioI5t6LJWUg4z7jFrr1TX1e-LKCcQ8jiJU-dmf58kb610ud5FX7T6MevIF_1irwVXfnddammPCvhBERRJBqcg5dsVJNSxKQiluYBoMPuDrUE3oJ7PdTgxZdp8YXzi-ERZr1Y?purpose=inline)

[grafana.com](https://grafana.com/docs/grafana-cloud/monitor-infrastructure/kubernetes-monitoring/navigate-k8s-monitoring/?utm_source=chatgpt.com)

Steps:

1. Open your dashboard.
2. Click **Dashboard settings**.
3. Select **Variables**.
4. Click **Add variable**.
5. Enter the variable name: `namespace`.
6. Select the Prometheus data source.
7. Choose Query as the variable type.
8. Enter:

```
label_values(kube_pod_info, namespace)
```

9\. Save the variable.

Now you can select a namespace from the dashboard dropdown.

You can use that variable in your panel query:

```
sum(
  rate(container_cpu_usage_seconds_total{
    namespace="$namespace"
  }[5m])
)
```

This makes your dashboard reusable across multiple namespaces.

## **9. Configure alerts in Grafana**

Suppose CPU utilization goes above 80%.

You want Grafana to notify your team through email or Slack.

[Enhance Amazon EMR observability with automated incident mitigation using Amazon Bedrock and Amazon Managed Grafana | AWS Big Data Blog](https://images.openai.com/static-rsc-4/mcYChoUhSsMGyjS4lRQcz9ShaOv-mCn0UeSkm5tI4J2GiR1EiktydlAuZ-6v4VvmXLs2wNVnvsBNcRxTNOwS-zYszBIfsclDMRLEUCQteJnvLupeyL-fmwIRGEkEthK0o2OJhnFkHtytYex6wSxYCwO6NboW6UshJF4iM6bZ66E?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/big-data/enhance-amazon-emr-observability-with-automated-incident-mitigation-using-amazon-bedrock-and-amazon-managed-grafana/?utm_source=chatgpt.com)

Steps:

1. Navigate to **Alerting → Alert rules**.
2. Click **New alert rule**.
3. Enter the alert name: `High CPU Utilization`.
4. Select Prometheus as the data source.
5. Enter your CPU utilization PromQL query.
6. Configure the condition:

```
WHEN CPU utilization > 80
```

7. Configure the evaluation period, for example, 5 minutes.
8. Configure the contact point (email or Slack).
9. Save the alert rule.

Now Grafana can evaluate the condition and send notifications when the alert fires.

In a real production environment, you would also configure notification policies, grouping, repeat intervals and recovery notifications.

## **10. What does your final dashboard look like?**

Here is an example of the type of monitoring dashboard you should aim to build.

[Giant Swarm - The Curated Platform Engineering Stack](https://images.openai.com/static-rsc-4/XXVbEriHiJNkiu7aj-iwMd_G4ToOu1WFnCC1hnWrGyftAH8fVbhAsBWB_Lpcw57twpJY6Uu86bmZRKM8TqjNCOqjUNaudxjpZFeUSMmSZISvTHLjeA1EbsFGGgIPUp3n6WyI3vWkjF742cY4amERNGCbpQHGheKv428QBlYz1pQ?purpose=inline)

[giantswarm.io](https://www.giantswarm.io/?utm_source=chatgpt.com)

| Panel              | What it monitors                 |
| ------------------ | -------------------------------- |
| CPU Utilization    | Server CPU consumption           |
| Memory Utilization | Server memory consumption        |
| Disk Utilization   | Disk space usage                 |
| Pod Status         | Running, pending and failed pods |
| HTTP Request Rate  | Application traffic              |
| HTTP 5xx Errors    | Application server errors        |
| Response Time      | Application latency              |
| Alerts             | Critical infrastructure issues   |

## **11. Practical interview scenario**

**Interviewer:** Suppose you are working as a DevOps Engineer. Your application is deployed in Kubernetes, and your manager asks you to create a Grafana dashboard to monitor production application health. How would you approach it?

**Your answer:**

I would follow these steps:

1. First, I would identify the monitoring requirements, such as CPU, memory, disk, pod status, application response time and HTTP error rate.
2. I would ensure Prometheus is configured to scrape metrics from Node Exporter, Kubernetes components and application endpoints.
3. I would log in to Grafana and configure Prometheus as the data source.
4. I would create a new dashboard and add individual panels for each metric.
5. I would write PromQL queries to retrieve the required metrics.
6. I would select appropriate visualizations such as Time series, Gauge, Stat and Table.
7. I would configure dashboard variables for namespaces and applications so that the same dashboard can be reused.
8. I would configure alert rules for critical conditions, such as high CPU utilization, memory pressure and application errors.
9. Finally, I would save the dashboard and share it with the development and operations teams.

This helps us monitor application health, identify performance bottlenecks and troubleshoot production issues proactively.

## **12. Important follow-up interview questions**

| Interview question                    | Key point to remember                              |
| ------------------------------------- | -------------------------------------------------- |
| What is a Grafana dashboard?          | Collection of visualization panels                 |
| What is a panel?                      | Individual visualization                           |
| What is a data source?                | Backend from which Grafana retrieves data          |
| What is PromQL?                       | Prometheus Query Language                          |
| What is a dashboard variable?         | Dynamic filtering mechanism                        |
| What is a threshold?                  | Configured limit for visual indication             |
| What is a time range?                 | Period for which metrics are displayed             |
| Can Grafana monitor multiple servers? | Yes, through suitable data sources                 |
| Can we create alerts?                 | Yes, through Grafana Alerting                      |
| Can we import dashboards?             | Yes, using dashboard JSON or Grafana dashboard IDs |
| Can we provision dashboards?          | Yes, using files and provisioning configurations   |

## **13. Hands-on practice for your DevOps lab**

Since you are practising DevOps technologies using Docker and Kubernetes, I suggest building this small project:

**Project: Linux server monitoring using Prometheus and Grafana**

1. **Install Prometheus**

   Collect infrastructure metrics.
2. **Install Node Exporter**

   Expose CPU, memory, disk and network metrics.
3. **Configure Prometheus scraping**

   Add Node Exporter as a scrape target in `prometheus.yml`.
4. **Install Grafana**

   Access it on port 3000.
5. **Configure Prometheus data source**

   Connect Grafana to Prometheus.
6. **Create a dashboard**

   Build CPU, memory, disk and network panels.
7. **Configure alerts**

   Generate an alert when CPU utilization exceeds 80%.

**One important Docker networking correction:** If Grafana and Prometheus run in separate Docker containers, `localhost:9090` inside Grafana will not reach the Prometheus container. Create a shared Docker network and use `http://prometheus:9090` as the data source URL, assuming the Prometheus container is named `prometheus`.

**My recommendation for interview preparation:** Don't stop with creating panels. Practise explaining how you troubleshoot a situation where Grafana shows no data, Prometheus is up but metrics are missing, or an alert is not firing. These real-world troubleshooting questions are particularly useful for DevOps Engineer interviews.
