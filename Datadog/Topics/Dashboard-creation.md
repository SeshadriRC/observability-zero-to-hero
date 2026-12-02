# **How to create a dashboard in Datadog – Step by step**

For DevOps interviews, you should understand how to create a Datadog dashboard, configure integrations, collect infrastructure metrics, build widgets, write metric queries, and configure monitors.

Let's take a practical production scenario.

**Scenario:** Your company runs applications on AWS EC2 and Kubernetes. Your manager asks you to create a Datadog dashboard to monitor:

- CPU utilization
- Memory utilization
- Disk utilization
- Network traffic
- Kubernetes pod health
- Application response time
- HTTP 5xx errors

## **1. Understand Datadog architecture**

[Datadog Agent Architecture Explained: How Metrics, Logs, and Traces Flow | by Yeshwanth | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/UjRrzayE5Tx4MMEfSj8bjyxUCLrz8c0LSwKluVXctmum-NRIHaGyBz2DT1rSO5HTVvkz0z67FnDnADTURKSHnD2V8f0ZqefNvJF46ybHolg9bYH_fwoCN0q1yJLiL3o3AQChFiGq_baDuFeV2CrPLxZV7k4dXrFIWM19YDqF1AA?purpose=inline)

[medium.com](https://medium.com/%40cloudwithyesh/datadog-agent-architecture-explained-how-metrics-logs-and-traces-flow-b6420422b115?utm_source=chatgpt.com)

The monitoring flow:

1. **Datadog Agent:** Installed on servers or deployed as a Kubernetes DaemonSet.
2. **Integrations:** Collect metrics from infrastructure, databases, containers and applications.
3. **Datadog platform:** Receives and processes metrics, logs and traces.
4. **Dashboards:** Visualize the collected monitoring data.
5. **Monitors:** Evaluate conditions and trigger alerts.

Unlike the typical Prometheus and Grafana setup, Datadog is a SaaS-based observability platform. The Datadog Agent sends telemetry to Datadog.

## **2. Log in to Datadog**

Open:

[Datadog application](https://app.datadoghq.com/?utm_source=chatgpt.com)

Log in using your Datadog account.

You will land on the Datadog home page.

[Infrastructure Monitoring | Datadog](https://images.openai.com/static-rsc-4/4Dk6dTYuDlOkMTQpYW0TqRxvBt9NsPoUTBAND6TXBxkaLzPd8xLYjWP7FK8-FId-QgTeE7NfQ7AvSznQ7rJtuaryOK5a3j_U3C_8LK7oWkVgibGp5tPs63Peh-CPfCKw9bZxfRqoZXhS7pECKczqR5lTX4lSXHK3QVd9_2zlteo?purpose=inline)

[datadoghq.com](https://www.datadoghq.com/product/infrastructure-monitoring/?utm_source=chatgpt.com)

## **3. Install the Datadog Agent**

Before creating a dashboard, you need metrics to visualize.

For example, if you want to monitor an EC2 instance, install the Datadog Agent on that instance.

Steps:

1. Navigate to **Integrations → Agent**.
2. Select your operating system (Linux, Windows, etc.).
3. Select the installation method.
4. Follow the installation instructions.
5. Configure your Datadog API key.
6. Start the Datadog Agent.

For example, on Ubuntu:

```
# Download and install the Datadog Agent
DD_API_KEY=<YOUR_DATADOG_API_KEY> \
DD_SITE="datadoghq.com" \
bash -c "$(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"
```

Check the Agent status:

```
sudo datadog-agent status
```

Check whether the Agent service is running:

```
sudo systemctl status datadog-agent
```

Once the Agent starts sending metrics, you can see your infrastructure in Datadog.

Note: Use the Datadog site corresponding to your organization's account region. Protect your API key and never hardcode it in source code.

## **4. Create a new dashboard**

[Dashboards](https://images.openai.com/static-rsc-4/xYQncoxZ5trnw7XBMecLhjNqTbz8xY8P6xj8BUj8ht1X29HGomGyxWk0UP6d10beJRgAmWMvuML7P7xDKWchKb3MZNyWPW5n02bgmEYgsbAYhvRubSmwtMNoU_4j4U98EQSZxDt61JjBHOLjyDqTe4ZGqHm2pg7Cmls10zXt-X0?purpose=inline)

[docs.datadoghq.com](https://docs.datadoghq.com/dashboards/?utm_source=chatgpt.com)

Follow these steps:

1. Navigate to **Dashboards → New Dashboard**.
2. Enter the dashboard name.

Example: `Production Infrastructure Monitoring`

3\. Select the dashboard layout.

- **Dashboard:** Grid-based layout with flexible widget placement.
- **Timeboard:** Automatically arranged widgets sharing a common time context.

4\. Click Create.

Datadog officially documents these dashboard creation options.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.datadoghq.com\&sz=32)

Datadog



## **5. Add your first widget – CPU utilization**

A widget is an individual visualization displayed inside your dashboard.

[Kubernetes CPU limits and requests: A deep dive | Datadog](https://images.openai.com/static-rsc-4/IhuMGvVMGRQJViDsftr55wNs0pNpl-8Oa1NmoyEK04oWr3vjEyga5Xc1bMF219hIXk5v5C7GOQ1m4K6JwszgJ3W_MQYhBJgZa2b-c_hV3GWjNovyqGB4X0VCqv0sK0zmMsELawU0V-mG5l9JFRTCGyCrTFFWgspBdtJobtqMGxw?purpose=inline)

[datadoghq.com](https://www.datadoghq.com/blog/kubernetes-cpu-requests-limits/?utm_source=chatgpt.com)

Steps:

1. Click **Add Widgets**.
2. Select **Timeseries**.
3. Select Metrics as the data source.
4. Search for the CPU metric.
5. Configure the metric query.
6. Select the appropriate aggregation.
7. Give the widget a title.
8. Click Save.

For example, a Datadog metric query for CPU user utilization:

```
avg:system.cpu.user{*} by {host}
```

Explanation:

- `avg`: Average aggregation.
- `system.cpu.user`: CPU time spent executing user processes.
- `{*}`: Includes all matching hosts.
- `by {host}`: Separates the results by host.

You can also filter for a particular environment:

```
avg:system.cpu.user{env:prod} by {host}
```

This displays CPU user utilization for production hosts.

**Important:** This query shows user CPU, not total CPU utilization. For total utilization, select the appropriate CPU metrics and aggregation based on your monitoring requirement.

## **6. Create additional monitoring widgets**

You can add multiple widgets to the same dashboard.

Here are some example metric queries.

**A. Memory utilization**

```
avg:system.mem.used{*} by {host}
```

This displays memory usage in bytes.

For percentage utilization, use a formula based on used memory and total memory, ensuring both metrics have matching tags and aggregation.

**B. Disk utilization**

```
avg:system.disk.in_use{*} by {host}
```

This displays disk utilization by host and device.

**C. Network traffic**

```
avg:system.net.bytes_rcvd{*} by {host}
```

This displays received network bytes. You can apply a rate function to visualize bytes per second.

**D. Application request rate**

Assuming your application sends a custom metric:

```
sum:app.http.requests{env:prod}.as_rate()
```

**E. Application errors**

Assuming your application sends an error counter:

```
sum:app.http.errors{env:prod}.as_rate()
```

These two application metric names are illustrative. Your application instrumentation must actually submit them to Datadog.

## **7. Understand different Datadog widgets**

[Introducing wildcard-filtered metric queries | Datadog](https://images.openai.com/static-rsc-4/Lr7e-gKSDl7TSNAFf3_ocrmTEQqBbv9WnuBAQRQgnRb967OZmBzj3MG6GICPTyV1zoUrisSbsIwMWxqOGUkhW1EHOwspQtlVnzNuq6WDe0GG8PKN4k0Ifyc4N0xtqXShvCysD0FZzkG1oNtNpbdwgkKWdTQKphJkBU4P7JQuhkw?purpose=inline)

**Timeseries**

CPU, memory and network trends.

[Distributions](https://images.openai.com/static-rsc-4/QBvqnIFXfwkKTEeJdfWQWiKC-Sn-xLy0B5StFX1oob0lSoH_eyW01GvV38c4e3OhzUUTuqbMOyURHLZFeJ4bhYpKHoNFSdFfbspINOleUlFX5tIJER6PU1sdgUED2_jtJ_Ywz2pts73PgQxub1tKWWP99p_z5lpurWwIAo5ZV8g?purpose=inline)

**Query Value**

Display a single value, such as current error count.

[Top List Widget](https://images.openai.com/static-rsc-4/a1OCt49GLPEpibzOPo15T-cxz7J8uY8uRUO0jivi67_t3qvBNjuxViofcX6T_zqFl0AwVHU--AnNVNBFbWvKggscuxdF9v4uwuurQo1PLAXquAwNrKm7FvIwNGTx2VIfAgwp7Zi-gYf8HIKZIuUJ76Vd6LTuAP6j-efd78pRNeM?purpose=inline)

**Top List**

Identify top CPU-consuming servers.

[テーブルウィジェット](https://images.openai.com/static-rsc-4/rTQYep-uoEd0ZS9c0l3Yhv1daUOwXmVllIz80MpAyic2NORtt1u05m79UjFBkjsIrjMgU6FJ9ItgWLRQqFdxmdKEdgdhr5oMB3EtRDr7EXieXoAJhvWNRqtF1QL4qlilmzmP7-KNFh7uD5-U0yUb9lL-5HPn_5QtRE71Yh0s570?purpose=inline)

**Table**

Display host, service and metric information.

Other useful widgets include:

- Heatmap
- Change
- Log Stream
- Host Map
- Alert Graph
- Service Summary

[image](https://www.google.com/s2/favicons?domain=https://docs.datadoghq.com\&sz=32)

Datadog+1

## **8. Configure dashboard template variables**

This is particularly useful when monitoring multiple environments.

Suppose you have three environments:

- Development
- Testing
- Production

Instead of creating three separate dashboards, you can create one dashboard with an environment dropdown.

[Using Tags](https://images.openai.com/static-rsc-4/Rckpyzet4W9DiOaVgGbkQi-z_qBUq3MazHMTg0sHgHtkzSbLHYYYBnTTDiOOR-KSEdSbLzqm1pBkh7l9CHWJS5AsLul154CjmGWpmPuAy01QQdaIPbnAvpk0V1uAeCpBW0vuCcr6ZG7wiwVMHyAhKYpw35M1SnoJPeaIz_sEobQ?purpose=inline)

[docs.datadoghq.com](https://docs.datadoghq.com/getting_started/tagging/using_tags/?utm_source=chatgpt.com)

Steps:

1. Open your dashboard.
2. Click **Edit** or the dashboard configuration option.
3. Navigate to **Template Variables**.
4. Add a variable named `env`.
5. Select the tag key `env`.
6. Configure the available values.
7. Save the dashboard.

Now use the variable in your metric query:

```
avg:system.cpu.user{env:$env} by {host}
```

When you select `prod`, the dashboard displays production metrics.

You can similarly create variables for:

- Host
- Service
- Kubernetes cluster
- Namespace
- Region

[image](https://www.google.com/s2/favicons?domain=https://docs.datadoghq.com\&sz=32)

Datadog

## **9. Configure monitors and alerts**

Creating a dashboard and configuring an alert are two different activities.

Suppose you want to receive an alert when CPU utilization goes above 80%.

[Metric Monitor](https://images.openai.com/static-rsc-4/vAvjAmsbAYQaZjy0CaUElFA2KRBmYbFmF-tDAqC8tqnOWTH93GzZZsKNefhJgd25EkvRO0teMOHPKtSp_LZH4xvuETfQyjgLHF7Zh32y9YPcViG5PEdo7hqVGZlYHrNoD3ivRrEVvGLM5-B2E0bC-I71RDYzuGKqMwzeXLiZKTc?purpose=inline)

[docs.datadoghq.com](https://docs.datadoghq.com/monitors/types/metric/?tab=threshold\&utm_source=chatgpt.com)

Steps:

1. Navigate to **Monitors → New Monitor**.
2. Select **Metric**.
3. Select the CPU metric.
4. Configure the aggregation and filtering.
5. Set the alert threshold to 80%.
6. Configure the evaluation window.
7. Add notification details.

Example notification:

```
High CPU utilization detected!

Host: {{host.name}}
Environment: Production

CPU utilization has exceeded 80%.
Please investigate the server.
```

8\. Save the monitor.

You can configure notifications through Slack, email, Microsoft Teams or other supported integrations.

Datadog monitors continuously evaluate configured conditions and generate alerts when those conditions are met.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.datadoghq.com\&sz=32)

Datadog



## **10. Create a Kubernetes monitoring dashboard**

Since Kubernetes and OpenShift monitoring are important DevOps interview topics, let's extend the same dashboard to Kubernetes.

First, deploy the Datadog Agent in your Kubernetes cluster, typically using the Datadog Helm chart.

The Agent can collect:

- Kubernetes node metrics.
- Pod and container metrics.
- Container resource utilization.
- Kubernetes events.
- Application metrics and logs, when configured.

[Manage your dashboards and monitors at scale | Datadog](https://images.openai.com/static-rsc-4/zm5rkqWRf7eMa6yLMaVsN27dDdbiIF9hEP5NiJyc_aZ-VovRTg1-GCI1gUsLIK2Fw7aWjXhZJfubfvUb3xZWVvQu7kiFD7-2BS3VnHkkT0o9gMGfCsCMzbYtVBhUsrXPEwjW8aMAlnbpbszTGoIGS8J4LJIHRKWY5e110M9o5m8?purpose=inline)

[datadoghq.com](https://www.datadoghq.com/blog/dashboards-monitors-at-scale/?utm_source=chatgpt.com)

Example dashboard panels:

| Panel            | Monitoring requirement      |
| ---------------- | --------------------------- |
| Cluster CPU      | Overall cluster CPU usage   |
| Cluster Memory   | Memory consumption          |
| Pod count        | Total running pods          |
| Pod restarts     | Container restart count     |
| Pending pods     | Pods waiting for scheduling |
| Container CPU    | CPU usage per container     |
| Container memory | Memory usage per container  |

You can also integrate Datadog APM to monitor application traces, latency and service errors.

## **11. Save and share the dashboard**

Once you have created all your widgets:

1. Arrange widgets using drag and drop.
2. Set the dashboard time range, such as Last 15 minutes or Last 1 hour.
3. Review the metrics and filters.
4. Save the dashboard.
5. Share it with the relevant team members.

Datadog also supports dashboard cloning, JSON export and programmatic dashboard creation through its API.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.datadoghq.com\&sz=32)

Datadog



## **12. What does the final dashboard look like?**

[Monitor GKE Autopilot with Datadog | Datadog](https://images.openai.com/static-rsc-4/Y-MCbJuJzjJKKfokuUuJg_BcmL5dc-VgHQRXsRMkHm3nYHm4_Xv4TzpCliVMBv7pBNBHOczGLOheNsrLHhotD0Ixb1OJBCdAwX-ZyURZG0WUhqxkkTnSWBZzb181_42n1R7x0bwm_30GKXXYlAbqV1SFGM9XzMYJgFiJx_kw3VM?purpose=inline)

[datadoghq.com](https://www.datadoghq.com/blog/gke-autopilot-monitoring/?utm_source=chatgpt.com)

Your final dashboard could contain:

| Widget              | Purpose                 |
| ------------------- | ----------------------- |
| CPU utilization     | Server performance      |
| Memory utilization  | Memory consumption      |
| Disk utilization    | Storage monitoring      |
| Network traffic     | Network performance     |
| Pod health          | Kubernetes monitoring   |
| Application latency | Application performance |
| HTTP error rate     | Application reliability |
| Monitor status      | Alert visibility        |

## **13. Practical interview scenario**

**Interviewer:** Your manager asks you to create a Datadog dashboard to monitor production infrastructure and application health. How would you approach it?

**Interview-ready answer:**

I would first understand the monitoring requirements from the development and operations teams.

1. I would install the Datadog Agent on the required Linux servers or deploy it as a DaemonSet in Kubernetes.
2. I would configure the necessary integrations to collect infrastructure and application metrics.
3. I would verify whether metrics are reaching the Datadog platform.
4. I would navigate to Dashboards and create a new dashboard.
5. I would add widgets for CPU, memory, disk, network traffic and application performance.
6. I would configure metric queries and filters based on host, environment and service tags.
7. I would configure template variables to reuse the dashboard across different environments.
8. I would create monitors for critical conditions such as high CPU, memory utilization and application errors.
9. Finally, I would save and share the dashboard with the respective teams.

This helps us monitor infrastructure and application health from a centralized platform and troubleshoot production issues more efficiently.

## **14. Important Datadog interview questions**

| Question                        | What you should explain                         |
| ------------------------------- | ----------------------------------------------- |
| What is Datadog Agent?          | Collects and forwards telemetry                 |
| What is an integration?         | Connects Datadog to a technology or service     |
| What is a dashboard?            | Collection of monitoring widgets                |
| What is a widget?               | Individual visualization                        |
| What is a monitor?              | Alerting mechanism                              |
| What are tags?                  | Metadata used to filter and group metrics       |
| What are template variables?    | Dynamic dashboard filters                       |
| What is Datadog APM?            | Application performance monitoring              |
| What is DogStatsD?              | Metric aggregation and submission service       |
| Can Datadog monitor Kubernetes? | Yes, using its Kubernetes integration and Agent |

## **15. Grafana vs Datadog – important interview comparison**

Since you are preparing both technologies, understand this distinction.

| Feature                   | Grafana                                     | Datadog                      |
| ------------------------- | ------------------------------------------- | ---------------------------- |
| Platform                  | Open-source core and commercial offerings   | SaaS observability platform  |
| Metrics collection        | Usually through Prometheus or other sources | Agent, integrations and APIs |
| Dashboard                 | Yes                                         | Yes                          |
| Query language            | Depends on data source, e.g. PromQL         | Datadog metric query syntax  |
| Infrastructure monitoring | Through integrations and data sources       | Built-in integrations        |
| APM                       | Through supported integrations              | Built-in APM capabilities    |
| Alerting                  | Grafana Alerting                            | Datadog Monitors             |
| Deployment                | Self-hosted or cloud                        | Primarily SaaS               |

**Remember this interview distinction:**

- Grafana primarily visualizes data collected by monitoring backends such as Prometheus.
- Datadog provides an integrated observability platform for collecting, analyzing and visualizing metrics, logs and traces.

## **16. Hands-on assignment**

Try this small project in your personal lab.

**Project: Linux and Kubernetes monitoring using Datadog**

0 of 10 completed

0%

Create a Datadog account

Install Datadog Agent on an Ubuntu EC2 instance

Verify the host appears in Infrastructure List

Check CPU and memory metrics

Create a new dashboard

Add CPU, memory and disk widgets

Create an environment template variable

Configure a high CPU monitor

Deploy Datadog Agent in a Kubernetes cluster

Create a Kubernetes monitoring dashboard

Reset checklist

**Official learning resources:**

- [Datadog Dashboard documentation](https://docs.datadoghq.com/dashboards/?lang_pref=en\&utm_source=chatgpt.com)
- [Datadog Widgets documentation](https://docs.datadoghq.com/dashboards/widgets/?lang_pref=en\&utm_source=chatgpt.com)
- [Datadog Monitors documentation](https://docs.datadoghq.com/getting_started/monitors/?utm_source=chatgpt.com)
- [Getting Started with Dashboards](https://docs.datadoghq.com/getting_started/dashboards/?utm_source=chatgpt.com)

**My recommendation:** For your DevOps interview preparation, practise one complete monitoring scenario in both Grafana and Datadog. Focus particularly on Agent installation, metric collection, dashboard creation, tags, alert configuration and troubleshooting when metrics are missing. These are more valuable than simply memorizing dashboard creation steps.
