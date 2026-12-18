# SSED (AI316B) ESE Set-A — Submission Summary

## Student Information

| Field | Details |
|---|---|
| **Student Name** | Adarsh Kumar |
| **Roll Number** | 202401100300012 |
| **Branch / Year** | CSE AI — Third Year |
| **College** | KIET Group of Institutions |
| **GitHub Username** | Adarsh165787 |
| **Personal Fork** | [https://github.com/Adarsh165787/SSED-ESE-Set-A](https://github.com/Adarsh165787/SSED-ESE-Set-A) |
| **Pull Request** | [https://github.com/atindeRR/SSED-ESE-Set-A/pull/71](https://github.com/atindeRR/SSED-ESE-Set-A/pull/71) |
| **Docker Hub Backend** | [https://hub.docker.com/r/adarsh165787/bookstore-backend](https://hub.docker.com/r/adarsh165787/bookstore-backend) (`1.0.0`, `latest`) |
| **Docker Hub Frontend** | [https://hub.docker.com/r/adarsh165787/bookstore-frontend](https://hub.docker.com/r/adarsh165787/bookstore-frontend) (`1.0.0`, `latest`) |

---

## Implementation Status

| Question / Part | Deliverable | Status |
|---|---|---|
| **Q1 Part A** | Multi-stage `backend/Dockerfile`, `frontend/Dockerfile`, `.dockerignore`, `docker-compose.yml` | Complete |
| **Q1 Part A** | Docker Hub Push (`adarsh165787/bookstore-backend:1.0.0`, `adarsh165787/bookstore-frontend:1.0.0`) | Complete |
| **Q1 Part B** | Kubernetes manifests (`k8s/00-namespace.yaml` .. `k8s/08-hpa.yaml`) in namespace `bookstore` | Complete |
| **Q1 Part B** | Live deployment, ConfigMap, Secret, Bound PVC, Ingress, NodePort, Probes, Scaling & Self-Healing | Complete |
| **Q2 Part A** | `/metrics` instrumentation (`http_requests_total` + process metrics), Prometheus RBAC & scrape config | Complete |
| **Q2 Part A** | All 3 Prometheus targets `UP` (`bookstore-backend`, `kube-state-metrics`, `kubernetes-cadvisor`) + 3 PromQL queries | Complete |
| **Q2 Part B** | Grafana datasource + **Online Bookstore Monitoring** dashboard (4 panels) + JSON export | Complete |
| **Q2 Part C** | Grafana Alert rule (`High HTTP 5xx Error Rate (>5% for 2m)`) with minimum-traffic guard, tested `Pending -> Firing -> Normal` | Complete |
| **Q2 Part D** | Screenshots, evidence logs, `EXAM_ANSWERS.md`, `SUBMISSION.md`, `SSED_ESE_Set_A_Final_Submission.pdf` | Complete |

---

## Automated Technical Verification Results (Local Script)

- **Script:** Locally authored `verify_all.ps1` (distinct from official faculty evaluation)
- **Checks Executed:** 33
- **Passed:** 33
- **Failed:** 0
- **Skipped:** 0
- **Verification Reports:**
  - JSON: `submission/evidence/verification_report.json`
  - JUnit XML: `submission/evidence/verification_junit.xml`
  - Full Log: `submission/evidence/04_verification_output.txt`

---

## Application & Monitoring URLs (Running on Minikube)

| Service | Local Port-Forward URL | Cluster Service / NodePort |
|---|---|---|
| **Bookstore Frontend** | `http://127.0.0.1:8880` | `frontend.bookstore.svc.cluster.local:80` (NodePort `30180`, Ingress `bookstore.local`) |
| **Bookstore Backend API** | `http://127.0.0.1:8880/api/books` (via Nginx proxy) | `backend.bookstore.svc.cluster.local:3000` (ClusterIP) |
| **Backend Health & Metrics** | `http://127.0.0.1:8880/health`, `/metrics` | `http://backend.bookstore.svc.cluster.local:3000/metrics` |
| **Prometheus UI** | `http://127.0.0.1:9091` | `prometheus.monitoring.svc.cluster.local:9090` (NodePort `30090`) |
| **Grafana Dashboard** | `http://127.0.0.1:3001` | `grafana.monitoring.svc.cluster.local:3000` (NodePort `30300`) |

---

## Evidence Locations

- **Final PDF:** `SSED_ESE_Set_A_Final_Submission.pdf`
- **Written Answers:** `EXAM_ANSWERS.md`
- **Screenshots:** `submission/screenshots/`
- **Raw Evidence & Reports:** `submission/evidence/`
- **Grafana Dashboard JSON:** `grafana/online-bookstore-dashboard.json`
- **Prometheus Config:** `prometheus/prometheus.yml`

---

## GitHub Submission Instructions

1. Ensure the personal fork exists at `https://github.com/Adarsh165787/SSED-ESE-Set-A`.
2. Push all committed files to `Adarsh165787/SSED-ESE-Set-A`.
3. Open a Pull Request from `Adarsh165787/SSED-ESE-Set-A` to `atindeRR/SSED-ESE-Set-A` including student details, deployment summary, and application URLs.
