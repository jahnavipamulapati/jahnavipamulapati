# Hi, I'm Jahnavi

I work on cloud operations, SRE and DevOps. I like building systems that fail safely, then breaking them on purpose to measure how they recover.

Both projects below run on a laptop. Results come from local tests and planned drills, not from production, and each repo records its limits.

## AI-assisted progressive delivery and incident response on Kubernetes

[Repository](https://github.com/jahnavipamulapati/ai-progressive-delivery) · [Demo video](https://youtu.be/B87wmxWPKMQ)

A bad release is stopped by an automatic canary analysis. An alert fires, and an incident agent collects evidence from metrics, logs, the cluster and GitHub, asks an AI model for a diagnosis, and waits for a person to approve the rollback. The agent is read-only in the cluster, and every decision is written to an audit log.

| Measured over 7 live bad releases | Median, seconds after the push |
|---|---|
| Canary aborted automatically | 80 |
| Alert firing | 133 |
| AI diagnosis ready | 151 |
| Healthy again after the revert | about 10 |

## ReliantOps

[Repository](https://github.com/jahnavipamulapati/ReliantOps)

A small service-catalogue API (FastAPI and PostgreSQL) and everything needed to run it reliably: CI with tests, image scanning and Helm and Terraform checks, Prometheus alerts, a Grafana dashboard, backups, an Ansible baseline, a Kubernetes and Helm deployment on a local cluster, and a runbook for every alert. The Terraform code describes an AWS network and was not deployed.

| Planned drill, local | Result |
|---|---|
| API stopped | Critical alert after 83 seconds |
| API pod deleted on Kubernetes | Replacement ready in 11 seconds |
| Database stopped on Kubernetes | API taken out of traffic after 33 seconds, ready again 6 seconds after the database returned |
| Backup restore | 10,000 test rows restored, row count and checksum matched |

33 automated tests with 99.29% coverage of the API code.

## Skills

Kubernetes · Docker · Helm · Argo CD · Argo Rollouts · Prometheus · Grafana · Loki · Alertmanager · GitHub Actions · Terraform · Ansible · Trivy · Python · FastAPI · PostgreSQL · Linux and Bash

## Open to

Cloud operations, SRE and DevOps roles.
