<div align="center">

# CLOUD INFRASTRUCTURE & DEVOPS

### Manufacturing Engineering Student at COEP

**Cloud Infrastructure (AWS) · DevOps · Kubernetes**

<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />

</div>

## Profile

I'm a Manufacturing Engineering student at COEP, building my technical career around Cloud Infrastructure and DevOps, with a growing focus on Kubernetes, Platform Engineering, and MLOps. I focus on learning by building systems, working with real cloud infrastructure, and understanding how the pieces work together.

## Technical Focus

Cloud - Amazon Web Services <br>
Infrastructure as Code - Terraform <br>
CI/CD - GitHub Actions <br>
Containerization - Docker & Kubernetes <br>
Observability & Monitoring - Prometheus & Grafana <br>
Programming Language - Python <br>
Machine Learning <br>

## Projects Done

### [fls-worldgen-local](https://github.com/samyakchhajed/fls-worldgen-local)  <br>
**December 2026** <br>
Local Kubernetes batch-job reliability platform — Python 3.15 · Docker · kind · Helm · Redis Streams · Postgres · Prometheus · Grafana.  <br>
Runs 100-season football world simulations as queued batch jobs on a local kind cluster using a Postgres transactional outbox, Redis Streams consumer groups, and atomic output writes. Includes a self-contained Helm chart, Grafana SLI dashboard, Prometheus symptom alerts, and a seeded game-day fault-injection runner. Deployed locally with kind and Helm; no cloud services or GPU.

### [resource-lifecycle-manager](https://github.com/samyakchhajed/resource-lifecycle-manager)  <br>
**December 2026** <br>
AWS resource lifecycle automation in Mumbai — Python · Lambda · Resource Explorer · EventBridge · DynamoDB · SNS · CloudWatch · Terraform · AWS CLI.  <br>
Discovers AWS resources in ap-south-1, reports expiry findings, and enforces reversible EC2 stops and ECS scale-to-zero after an SNS warning and one-hour grace period. Tested with disposable resources: the EC2 instance stopped and the ECS service scaled to zero. Deployed locally with Terraform; no GitHub Actions.

### [football-life-simulation](https://github.com/samyakchhajed/football-life-simulation) <br>
**September - October 2026** <br>
Football career simulation on AWS — Python · FastAPI · Lambda · S3 · DynamoDB · EKS · Docker · ECR · Terraform · GitHub Actions OIDC.  <br>
A deterministic simulation engine behind a stateless Lambda API with a static S3 frontend, plus a Kubernetes (EKS) batch pipeline that pre-generates simulated worlds. The EKS batch generated 2 worlds. The four-layer Terraform setup and 18 deployment failures are documented in-repo.


### [ML-Model-and-Deployment-Comparison](https://github.com/samyakchhajed/ML-Model-and-Deployment-Comparison) <br>
**August - September 2026** <br>
Serverless ML benchmarking platform on AWS — Lambda · API Gateway · DynamoDB · S3 · SageMaker · Terraform · GitHub Actions OIDC.  <br>
Compares a user-supplied scikit-learn model across serving paths. The Lambda path was benchmarked end to end; SageMaker Serverless and Autopilot were built but blocked by new-account limits. Deployment log and limitations documented in-repo.

### [secure-cloud-storage](https://github.com/samyakchhajed/secure-cloud-storage) <br>
**August - September 2026** <br>
Serverless secure file storage on AWS — Cognito · Lambda · DynamoDB · S3 · API Gateway · Terraform · GitHub Actions OIDC.  <br>
Deep dive into keyless CI/CD, IAM/OIDC debugging, and hexagonal architecture. Full engineering journey and known issues documented in-repo.

### [aws-projects](https://github.com/samyakchhajed/aws-projects) <br>
**December 2025 – January 2026** <br>
Hands-on AWS engineering work covering: EC2 · Lambda · ECS/Fargate · Docker · Amazon ECR · Python
