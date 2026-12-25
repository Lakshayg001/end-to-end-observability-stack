# End-to-End Observability Stack

A containerized observability project built using **Prometheus, Grafana, Loki, Grafana Alloy, Node Exporter, and Alertmanager**.

The project demonstrates infrastructure monitoring, centralized log collection, visualization, and automated email alert notifications using Docker Compose.

## Architecture

```mermaid
flowchart TB
    NE[Node Exporter] --> P[Prometheus]
    P --> G[Grafana]
    P --> AM[Alertmanager]
    AM --> EMAIL[Gmail Notifications]

    DC[Docker Containers] --> A[Grafana Alloy]
    A --> L[Loki]
    L --> G
```

## Tech Stack

| Technology     | Purpose                                 |
| -------------- | --------------------------------------- |
| Docker Compose | Container orchestration                 |
| Prometheus     | Metrics collection and monitoring       |
| Node Exporter  | System metrics collection               |
| Grafana        | Monitoring dashboards and visualization |
| Loki           | Log aggregation                         |
| Grafana Alloy  | Log collection and forwarding           |
| Alertmanager   | Alert management and notifications      |
| Gmail SMTP     | Email notifications                     |

## Features

- **Infrastructure Monitoring:** Collect system metrics using Prometheus and Node Exporter.
- **Grafana Dashboards:** Visualize CPU usage, memory usage, disk usage, and monitoring target status.
- **Log Aggregation:** Collect Docker container logs using Grafana Alloy and Loki.
- **Alert Rules:** Detect unavailable monitoring targets using Prometheus alert rules.
- **Email Notifications:** Receive Gmail notifications when alerts fire.
- **Resolved Notifications:** Receive email notifications when alerts are resolved.
- **Containerized Deployment:** Run the monitoring stack using Docker Compose.

## Project Structure

```text
end-to-end-observability-stack/
│
├── alertmanager/
│   └── alertmanager.yml
│
├── alloy/
│   └── config.alloy
│
├── prometheus/
│   ├── prometheus.yml
│   └── alert-rules.yml
│
├── docker-compose.yml
├── prometheus.yml
└── .gitignore
```

## Getting Started

### Prerequisites

- Docker Desktop
- Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Lakshayg001/end-to-end-observability-stack.git
```

```bash
cd end-to-end-observability-stack
```

### 2. Configure Gmail Notifications

Create a Gmail App Password through your Google Account security settings.

Create the password file:

**Windows PowerShell:**

```powershell
New-Item alertmanager/gmail_app_password.txt -ItemType File
```

Paste your Gmail App Password into this file without spaces.

Update `alertmanager/alertmanager.yml` with your sender and recipient email addresses:

```yaml
global:
  smtp_smarthost: "smtp.gmail.com:587"
  smtp_from: "YOUR_GMAIL@gmail.com"
  smtp_auth_username: "YOUR_GMAIL@gmail.com"
  smtp_auth_password_file: "/etc/alertmanager/gmail_app_password.txt"
  smtp_require_tls: true
```

Keep `gmail_app_password.txt` private. It is excluded from Git using `.gitignore`.

### 3. Start the Monitoring Stack

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

### 4. Access Services

| Service       | URL                    |
| ------------- | ---------------------- |
| Prometheus    | http://localhost:9090  |
| Grafana       | http://localhost:3000  |
| Loki          | http://localhost:3100  |
| Alloy UI      | http://localhost:12345 |
| Alertmanager  | http://localhost:9093  |
| Node Exporter | http://localhost:9100  |

Grafana's initial default credentials are commonly `admin/admin`, unless changed during setup.

## Prometheus Alerting

The project includes an `InstanceDown` alert rule.

It detects when a monitored target becomes unavailable for more than one minute.

**Alert testing:**

Stop Node Exporter:

```bash
docker stop node-exporter
```

Restore Node Exporter:

```bash
docker start node-exporter
```

Prometheus evaluates the alert, Alertmanager receives it, and Gmail sends firing and resolved notifications.

## Grafana Dashboard

The dashboard includes:

- Monitoring Target Status
- CPU Usage (%)
- Memory Usage (%)
- Disk Usage (%)
- Active Alerts

## Logging Pipeline

Docker container logs are discovered and collected by Grafana Alloy.

Alloy forwards the logs to Loki, where they can be queried and explored through Grafana.

## Future Improvements

- Windows Exporter integration for native Windows host metrics.
- Additional infrastructure monitoring metrics.
- Improved Grafana dashboards.
- Dashboard provisioning and configuration automation.

## Author

**Lakshay Goel**

GitHub: [@Lakshayg001](https://github.com/Lakshayg001)

---

_Built as a hands-on project to learn infrastructure monitoring, centralized logging, and alerting using open-source observability tools._
