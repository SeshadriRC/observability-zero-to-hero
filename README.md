# 📚 7-Day Observability Tutorial Series

Welcome to the 7-Day Observability Tutorial Series! This repository contains the code and detailed explanations for setting up and understanding observability in Kubernetes using Prometheus, Grafana, Elasticsearch, Fluent Bit, Kibana, Jaeger, OpenTelemetry, Datadog, and OpenSearch.

## Quick Navigation

- **[Day 1: Introduction to Observability](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-1)**
- **[Day 2: Prometheus - Setting Up Monitoring](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-2)**
- **[Day 3: Metrics and PromQL in Prometheus](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-3)**
- **[Day 4: Instrumentation and Custom Metrics](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-4)**
- **[Day 5: Logging with EFK & ELK Stack](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-5)** ([ELK Course](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-5/ELK-Course))
- **[Day 6: Distributed Tracing with Jaeger](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-6)**
- **[Day 7: OpenTelemetry – Setting Up Unified Observability](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-7)**
- **[Datadog](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/Datadog)** | **[Grafana](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/Grafana)** | **[My Activities](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/My-Activities)** | **[OpenSearch Stack](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/opensearch-stack)**

---

## 📅 Overview of Each Day

### [Day 1: Introduction to Observability](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-1)
- **Concepts Covered**:
  - [Introduction to Observability, Monitoring, Logging, and Tracing](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#-introduction-to-observability) ([Three Pillars Notes](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/youtube-notes.md#three-pillars-of-observability))
  - [The difference between Monitoring and Observability](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#-what-is-the-exact-difference-between-monitoring-and-observability) ([Why Monitoring](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#-why-monitoring) | [Why Observability](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#-why-observability))
  - [Tools available for Monitoring and Observability](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#%EF%B8%8F-what-are-the-tools-available)
  - Comparison between monitoring and observing in Bare-Metal Servers vs. Kubernetes: [Monitoring](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#-monitoring-on-bare-metal-servers-vs-monitoring-kubernetes) | [Observing](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md#-observing-on-bare-metal-servers-vs-observing-kubernetes)
- **Key Learning**:
  - Understand the fundamental concepts of observability.
  - Learn why monitoring and observability are crucial in modern IT environments.
- **Files**:
  - [day-1/readme.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/readme.md) | [day-1/youtube-notes.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-1/youtube-notes.md)

### [Day 2: Prometheus - Setting Up Monitoring](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-2)
- **Concepts Covered**:
  - [Introduction to Prometheus and its architecture](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-prometheus-architecture) ([Prometheus Overview](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-prometheus))
  - [Setup and configuration of Prometheus in an EKS cluster](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-step-1-create-eks-cluster)
  - [Installation of kube-prometheus-stack with Helm and integrating it with Grafana](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-step-2-install-kube-prometheus-stack) ([Custom Values](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/custom_kube_prometheus_stack.yml) | [Grafana](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-grafana))
  - [Basic queries and setup for monitoring with Prometheus and Grafana](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-step-4-verify-the-installation) ([Clean Up](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md#-step-5-clean-up))
- **Key Learning**:
  - Get hands-on experience with Prometheus and Grafana.
  - Learn to install and configure Prometheus on Kubernetes.
- **Files**:
  - [day-2/readme.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/readme.md) | [custom_kube_prometheus_stack.yml](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/custom_kube_prometheus_stack.yml) | [my-notes.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-2/my-notes.md)

### [Day 3: Metrics and PromQL in Prometheus](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-3)
- **Concepts Covered**:
  - [Introduction to PromQL and basic querying techniques](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/readme.md#%EF%B8%8F-what-is-promql) ([Metrics in Prometheus](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/readme.md#-metrics-in-prometheus) | [Basic Examples](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/readme.md#-basic-examples-of-promql))
  - [Aggregation and functions in PromQL to analyze metrics data](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/readme.md#%EF%B8%8F-aggregation--functions-in-promql)
- **Key Learning**:
  - Master the Prometheus Query Language (PromQL) for querying and analyzing metrics.
- **Files**:
  - [day-3/readme.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/readme.md) | [my-activity.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/my-activity.md) | [ingress_kube_prom_stack.yaml](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/ingress_kube_prom_stack.yaml) | [alb_controller.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-3/alb_controller.md)

### [Day 4: Instrumentation and Custom Metrics](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-4)
- **Concepts Covered**:
  - [Instrumentation for adding monitoring capabilities to applications](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#%EF%B8%8F-instrumentation) ([How it Works](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#%EF%B8%8F-how-it-works))
  - [Understanding different types of metrics in Prometheus: Counter, Gauge, Histogram, and Summary](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#-types-of-metrics-in-prometheus)
  - [Writing custom metrics in a Node.js application using the `prom-client` library](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#1-write-custom-metrics) ([Application Code](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-4/application))
  - [Dockerizing the application and deploying it on Kubernetes](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#2-dockerize--push-it-to-the-registry) ([Kubernetes Manifests](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-4/kubernetes-manifest) | [Test Endpoints](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#4-test-all-the-endpoints))
  - [Setting up Alertmanager for alerting based on custom metrics](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#5-configure-alertmanager) ([Testing Alerts](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md#6-testing-alerts) | [Alertmanager Manifests](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-4/alerts-alertmanager-servicemonitor-manifest))
- **Key Learning**:
  - Learn how to instrument applications to expose custom metrics.
  - Configure alerts in Alertmanager to monitor application performance.
  - Understand how to work with different types of metrics in Prometheus.
- **Files**:
  - [day-4/readme.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/readme.md) | [my-activities.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/my-activities.md) | [test.sh](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-4/test.sh)

### [Day 5: Logging with EFK Stack](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-5)
- **Concepts Covered**:
  - [Introduction to logging in distributed systems and Kubernetes](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md#-logging-overview) ([Tools Available](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md#%EF%B8%8F-tools-available-for-logging-in-kubernetes))
  - [Setting up the EFK stack (Elasticsearch, Fluentbit, Kibana) on Kubernetes](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md#-efk-stack-elasticsearch-fluentbit-kibana) ([Architecture](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md#-architecture))
  - [Detailed setup and configuration for collecting and visualizing logs](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md#-step-by-step-setup) ([Complete Production Setup Guide](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/SETUP-GUIDE.md))
  - [Cleaning up the Kubernetes cluster and resources](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md#-clean-up)
- **Key Learning**:
  - Understand the importance of logging and how to set up the EFK/ELK stack on Kubernetes.
- **Guides & Resources**:
  - [day-5/readme.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/readme.md) | [SETUP-GUIDE.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/SETUP-GUIDE.md) | [SENIOR-DEVOPS-ELK-EFK-GUIDE.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/SENIOR-DEVOPS-ELK-EFK-GUIDE.md)
  - [DASHBOARDS-AND-SLACK-ALERTING.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/DASHBOARDS-AND-SLACK-ALERTING.md) | [ELK-PRACTICE-TASKS.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/ELK-PRACTICE-TASKS.md) | [RESUME-NOTES.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/RESUME-NOTES.md)
  - [kibana-log-investigation-guide.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/kibana-log-investigation-guide.md) | [kibana-troubleshooting.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/kibana-troubleshooting.md) | [ELK-Course](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-5/ELK-Course)

### [Day 6: Distributed Tracing with Jaeger](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-6)
- **Concepts Covered**:
  - [Introduction to Jaeger and its architecture for distributed tracing](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#%EF%B8%8F%E2%80%8D%EF%B8%8F-what-is-jaeger) ([Core Concepts](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#-core-concepts-of-jaeger) | [Architecture](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#-architecture))
  - [Setting up Jaeger in a Kubernetes cluster using Helm](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#%EF%B8%8F-setting-up-jaeger) ([jaeger-values.yaml](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/jaeger-values.yaml))
  - [Instrumenting services using OpenTelemetry to enable tracing](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#step-1-instrumenting-your-code) ([Deploy Application](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#step-10-deploy-the-application))
  - [Viewing and analyzing traces in the Jaeger UI](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#step-9-port-forward-jaeger-query-service)
  - [Cleaning up the environment after setting up Jaeger](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md#-clean-up)
- **Key Learning**:
  - Gain insights into distributed tracing and how it helps in debugging and performance optimization.
  - Learn how to set up and configure Jaeger for tracing in a microservices architecture.
- **Files**:
  - [day-6/readme.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/readme.md) | [my-activities.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/my-activities.md) | [jaeger-values.yaml](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-6/jaeger-values.yaml)

### [Day 7: OpenTelemetry – Setting Up Unified Observability](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-7)
- **Concepts Covered**:
  - [Introduction to OpenTelemetry, a unified framework for observability](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#-what-is-opentelemetry)
  - [Understanding how OpenTelemetry integrates tracing, metrics, and logging](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#architecture) ([My Notes](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/my-notes.md))
  - [Comparison of OpenTelemetry with prior observability tools like Jaeger, Prometheus](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#%EF%B8%8F-how-is-it-different-from-other-libraries) ([What Existed Before](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#-what-existed-before-opentelemetry))
  - [Supported programming languages and multi-language support in OpenTelemetry](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#-supported-programming-languages)
  - Step-by-step setup of OpenTelemetry in Kubernetes: [EKS Setup](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#%EF%B8%8F-step-1-create-eks-cluster) | [OTel Collector](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#-step-15-install-opentelemetry-collector) | [Prometheus](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#-step-16-install-prometheus) | [Jaeger](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#%EF%B8%8F%E2%80%8D%EF%B8%8F-step-13-install-jaeger-with-custom-values) | [Clean Up](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md#-clean-up)
- **Key Learning**:
  - Learn how OpenTelemetry simplifies the process of collecting and exporting telemetry data.
  - Understand the benefits of a unified observability approach using OpenTelemetry.
  - Gain hands-on experience with setting up [OpenTelemetry Collector](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/otel-collector-values.yaml), [Prometheus](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/prometheus-values.yaml), [Jaeger](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/jaeger-values.yaml), and Elasticsearch to monitor a Golang microservice application ([microservice-a](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-7/microservice-a), [microservice-b](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-7/microservice-b), [k8s-manifests](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-7/k8s-manifests)).
- **Files**:
  - [day-7/README.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/README.md) | [my-notes.md](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/my-notes.md) | [test.sh](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-7/test.sh)

---

## 🛠️ Additional Guides & Labs

- **[Datadog](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/Datadog)**: [Important Concepts](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/Datadog/Important-concepts.md) | [Dashboard Creation](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/Datadog/Topics/Dashboard-creation.md)
- **[Grafana](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/Grafana)**: [Important Concepts](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/Grafana/Important-concepts.md) | [Dashboard Creation](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/Grafana/Topics/Dashboard-creation.md)
- **[My Activities](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/My-Activities)**: [Prometheus & Grafana Installation](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/My-Activities/Prometheus/Prometheus-Grafana-Installation.md)
- **[ELK Course](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/day-5/ELK-Course)**: [Course Index & Labs](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/day-5/ELK-Course/Readme.md)
- **[OpenSearch Stack](https://github.com/SeshadriRC/observability-zero-to-hero/tree/main/opensearch-stack)**: [Prerequisites](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/opensearch-stack/prerequisites.md) | [Fluent Bit Config](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/opensearch-stack/fluent-bit-config.yaml) | [Fluent Bit DaemonSet](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/opensearch-stack/fluent-bit-daemonset.yaml) | [Log Generator](https://github.com/SeshadriRC/observability-zero-to-hero/blob/main/opensearch-stack/log-generator.yaml)
