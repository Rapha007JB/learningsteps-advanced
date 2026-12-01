<p align="center">
  <img src="docs/banner.png" alt="LearningSteps on Azure: from manual to automated" width="100%">
</p>

<p align="center">
  <img alt="Azure" src="https://img.shields.io/badge/Microsoft-Azure-0078D4?logo=microsoftazure&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white">
  <img alt="AKS" src="https://img.shields.io/badge/Kubernetes-AKS-326CE5?logo=kubernetes&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-container-2496ED?logo=docker&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white">
  <img alt="Trivy" src="https://img.shields.io/badge/Trivy-security%20scans-1904DA">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-metrics-E6522C?logo=prometheus&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-dashboard-F46800?logo=grafana&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white">
</p>

<p align="center">
  <b>A FastAPI + PostgreSQL app deployed to AKS by a fully automated pipeline:</b><br>
  everything as code, every push scanned, and a database the Internet cannot reach.
</p>

<p align="center">
  <a href="#-architecture">Architecture</a> |
  <a href="#-results">Results</a> |
  <a href="#-cicd-pipeline">Pipeline</a> |
  <a href="#-security-gates">Security gates</a> |
  <a href="#-monitoring-and-autoscaling">Monitoring</a> |
  <a href="#-build-evidence">Evidence</a> |
  <a href="#-reproduce-it">Reproduce</a> |
  <a href="docs/LearningSteps_DevOps_Report.pdf">Full report (PDF)</a>
</p>

> **Credit.** The application ([LearningSteps](https://github.com/CyberstepsDE/learningsteps-advanced)) is a Cybersteps course project and is **not** my work.
> This repo contains my infrastructure code, Kubernetes manifests, pipelines, tests, image hardening and write-up.
> It evolves my earlier hand-built version: [learningsteps-azure-2tier](https://github.com/Rapha007JB/learningsteps-azure-2tier).

---

## 🏗 Architecture

Traffic enters through an Azure load balancer to the API pods in AKS. The pods reach PostgreSQL over a private address in a separate subnet.
The database has **no public endpoint**, and the connection string never appears in code: Terraform writes it into Key Vault and the pods read it through the Secrets Store CSI driver.

<p align="center">
  <img src="docs/architecture.png" alt="Architecture diagram" width="100%">
</p>

| Layer | Resource | Details |
|---|---|---|
| Network | `vnet-dev-learningsteps` | `10.0.0.0/16`, West Europe. `snet-aks` `10.0.1.0/24`, `snet-db` `10.0.2.0/24` (delegated to PostgreSQL) |
| Database firewall | `nsg-dev-db` | Allow TCP 5432 from `10.0.1.0/24` only (priority 100), deny all other inbound (priority 4000) |
| Compute | `aks-learningsteps` | 2 nodes (`Standard_D2s_v7`), Azure CNI + network policy, RBAC, Key Vault secrets provider add-on |
| Data | `psql-dev-aks-learningsteps` | PostgreSQL 16, `GP_Standard_D2ds_v5`, **public access disabled**, private DNS zone inside the VNet |
| Secrets | `kv-ls-8024` | Holds `database-url`. The AKS add-on identity can only read secrets. |
| Registry | `acrrawad8024` | Basic SKU, admin user disabled, cluster pulls with the `AcrPull` role (no pull secrets) |
| Delivery | GitHub Actions | Two workflows: application and infrastructure |
| Monitoring | Prometheus + Grafana | ServiceMonitor for the API, dashboard in `monitoring/` |

---

## ✅ Results

| Success criterion | Result | Evidence |
|---|:---:|---|
| Continuous deployment: a push goes live on the public IP automatically | ✅ | [Live change](#-continuous-deployment) |
| Security enforcement: a vulnerable package fails the pipeline | ✅ | [Gate 1](#-security-gates) |
| Security enforcement: an insecure Terraform rule fails the pipeline | ✅ | [Gate 2](#-security-gates) |
| Autoscaling under load | ✅ | [Monitoring and autoscaling](#-monitoring-and-autoscaling) |
| Visual insights: Grafana with real metrics | ✅ | [Dashboard](#-monitoring-and-autoscaling) |
| Infrastructure recovery: `terraform destroy` then `apply` | ⏳ | Run last, as the brief requires. Results will be added here. |

---

## ⚙️ CI/CD pipeline

**Application pipeline** (`app-pipeline.yml`) runs on every push that touches `app/` or `k8s/`:

| Stage | What it does | Fails when |
|---|---|---|
| Lint and Test | `ruff` and 7 unit tests (the database is replaced by a fake) | Lint or a test fails |
| Secret Scan | TruffleHog over the full git history | A *verified* live secret is found |
| Scan Dependencies | Trivy on the pinned requirements | A High or Critical vulnerability is found |
| Build, Scan and Push | Builds the image, scans it, pushes to ACR tagged with the run number | A High or Critical vulnerability is found, so nothing vulnerable is pushed |
| Deploy to AKS | Sets the image tag, applies the manifests, waits for the rollout | The rollout does not complete |

**Infrastructure pipeline** (`infra-pipeline.yml`): Trivy IaC scan (fails on High or Critical), a tfsec report, `terraform fmt -check` and `terraform validate`.
Terraform plan and apply are not run from CI because this subscription does not allow the service principal they would need; infrastructure is applied from my machine.

**Hardening in the workflows:** the deploy job verifies the cluster's TLS certificate (the starter skipped it); the deploy account is limited to one namespace; the registry token is push and pull on a single repository;
security tools are pinned to exact versions or digests; the workflow token is read-only.

### 🚀 Continuous deployment

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/10-pipeline-green.png" alt="Green pipeline run"><br><sub>A fully green run: lint, tests, scans, build, push and deploy in under two minutes</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/11-live-change.png" alt="Change live on the public IP"><br><sub>The pushed change (new description text) is live on the public IP with no manual step</sub></td>
  </tr>
</table>

---

## 🛡 Security gates

I proved the gates by breaking things on purpose, then reverting.

| Finding | Where | Decision |
|---|---|---|
| Key Vault network ACL allows by default (AZU-0013, Critical) | `keyvault.tf` | **Documented exception** in `.trivyignore`. Terraform runs from a laptop and the pods read the vault over its public endpoint. Production fix: default deny, a VNet service endpoint and an IP allow-list. |
| 5 High vulnerabilities in the image (msgpack, setuptools, urllib3) | Bundled inside `pip` | **Fixed** by removing `pip` from the final image. The rescan reports 0. |
| Unpinned dependencies, 3 unused packages | `requirements.txt` | Pinned the 5 packages the app uses, removed the rest |
| TLS verification disabled for kubectl | Starter workflow | **Fixed** with the cluster CA certificate |
| Secret-looking strings in the instructor's old README commits | Git history | Unverified placeholders (the word `PASSWORD`); the gate fails only on verified secrets |

### Gate 1: a vulnerable package stops the pipeline

I added `django==2.2.0`. Trivy reported **22 findings (16 High, 6 Critical)**, the dependency scan failed, and the build and deploy jobs were skipped. Nothing vulnerable reached the registry or the cluster.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/12-pipeline-red-package.png" alt="Red run"><br><sub>Scan Dependencies fails; build and deploy are skipped</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/13-vulnerability-log.png" alt="Vulnerability log"><br><sub>The Trivy log: 22 findings for django 2.2.0</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/screenshots/14-pipeline-green-after-revert.png" alt="Green after revert" width="50%"><br><sub>After reverting the commit, the pipeline is green and deploys again</sub></td>
  </tr>
</table>

### Gate 2: an insecure Terraform rule stops the infrastructure pipeline

I added a network rule allowing SSH from any address. Trivy reported two Critical findings (AZU-0047 and AZU-0050); the validate job was skipped. The test file was never applied to Azure.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/15-pipeline-red-terraform.png" alt="Red infrastructure run"><br><sub>The IaC Security Scan fails</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/16-terraform-finding.png" alt="Terraform findings"><br><sub>Two Critical findings pointing at <code>source_address_prefix = "*"</code></sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/screenshots/17-infra-pipeline-green-after-revert.png" alt="Green after revert" width="50%"><br><sub>Green again after the revert. The documented Key Vault exception passes in CI.</sub></td>
  </tr>
</table>

### Findings in my own code

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/07-keyvault-scan-finding.png" alt="Key Vault finding"><br><sub>Critical finding in my Key Vault Terraform (documented as a lab exception)</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/08-image-findings-before.png" alt="Image findings before"><br><sub>5 High findings in the image, all inside <code>pip</code>'s bundled libraries</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/screenshots/09-image-scan-clean.png" alt="Image scan clean" width="60%"><br><sub>After removing <code>pip</code> from the final image: 0 findings</sub></td>
  </tr>
</table>

---

## 📈 Monitoring and autoscaling

Prometheus scrapes the API's `/metrics` endpoint through a ServiceMonitor, and Grafana shows request volume, status codes, p95 latency, a database-health proxy, pods scraped and CPU per pod.
The app has no dedicated database metric, so the proxy panel shows the share of 5xx responses.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/18-prometheus-targets.png" alt="Prometheus targets"><br><sub>Prometheus scraping both API pods (2 of 2 up)</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/19-grafana-dashboard.png" alt="Grafana dashboard"><br><sub>Grafana dashboard with live data</sub></td>
  </tr>
</table>

**Autoscaling under load.** Three load-generator pods called the API from inside the cluster. CPU reached **105% of the 70% target** and the horizontal pod autoscaler went from 2 to 3 pods.
Grafana shows the same moment: pods scraped rise to 3 and p95 latency rises to roughly 700 ms while the pods were saturated. I have not profiled the cause of that latency.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/20-autoscaling-hpa.png" alt="HPA scaling"><br><sub>CPU 105% of target, replicas 2 to 3</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/21-grafana-under-load.png" alt="Grafana under load"><br><sub>The same moment in Grafana</sub></td>
  </tr>
</table>

---

## 📸 Build evidence

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/01-terraform-apply.png" alt="Terraform apply"><br><sub>Final <code>terraform apply</code>: 3 added, 9 changed, 0 destroyed</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/02-resource-group.png" alt="Resource group"><br><sub>Resources in <code>rg-dev-aks</code></sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/03-local-container.png" alt="Local container test"><br><sub>Container tested locally: healthy, non-root user, database round trip</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/04-acr-image.png" alt="Image in ACR"><br><sub>First push of the image to Azure Container Registry</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/05-autoscaler-private-db.png" alt="Autoscaler and private database"><br><sub>Autoscaler active (2 to 6 pods); the database reports public access <code>Disabled</code></sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/06-live-api-first-deploy.png" alt="Live API"><br><sub>Swagger UI on the load balancer address after the first deployment</sub></td>
  </tr>
</table>

---

## 🔁 Reproduce it

<details>
<summary><b>Click to expand the step-by-step guide</b></summary>

Requirements: an Azure subscription, the Azure CLI, Terraform, kubectl, Docker, a GitHub account.

1. Create a Terraform state storage account and point `infra-terraform/backend.tf` at it.
2. Set secrets as environment variables (never in files): `TF_VAR_subscription_id` and `TF_VAR_postgresql_admin_password`.
3. Register the providers once: `Microsoft.ContainerService`, `Microsoft.DBforPostgreSQL`, `Microsoft.KeyVault`, `Microsoft.ContainerRegistry`, `Microsoft.Network`.
4. `terraform init`, `terraform plan -out=tfplan`, `terraform apply tfplan` (about 15 minutes).
5. `az aks get-credentials`, then apply `k8s/namespace.yaml` and `k8s/github-deployer-*.yaml`.
6. Apply `k8s/secretproviderclass.yaml` with your tenant ID and the add-on client ID substituted for the `__TENANT_ID__` and `__KV_CLIENT_ID__` placeholders (they are never committed).
7. Create a push-only registry token and add six GitHub secrets: `ACR_LOGIN_SERVER`, `ACR_USERNAME`, `ACR_PASSWORD`, `K8S_SERVER`, `K8S_CA_DATA`, `K8S_TOKEN`. Push to start the pipeline.
8. Apply `k8s/configmap.yaml` and `k8s/hpa.yaml` once by hand (the CI deploy account deliberately has no rights on those resource types).
9. Optional monitoring: follow `monitoring/README.md`.

> **Note.** In my subscription, resources stop overnight. If a deployment fails with `no such host`, check the cluster's power state first.

</details>

<details>
<summary><b>Repository layout</b></summary>

```
.github/workflows/   app-pipeline.yml, infra-pipeline.yml
app/                 FastAPI source, Dockerfile, unit tests, lint config
infra-terraform/     VNet, AKS, ACR, PostgreSQL, Key Vault
k8s/                 Deployment, Service, ConfigMap, HPA, Key Vault SecretProviderClass, CI deploy account
monitoring/          ServiceMonitor, Grafana dashboard, install notes
.trivyignore         One documented scan exception
docs/                banner, architecture diagram, PDF report, screenshots
```

</details>

---

## 🧩 Challenges and what I learned

<details>
<summary><b>Click to expand</b></summary>

- **Region and zone restrictions:** in Germany West Central the VM sizes were restricted, and in West Europe the PostgreSQL server failed three times with `SkuNotAvailable` although the size was listed for the region. Test servers in separate resource groups showed that public-endpoint servers worked while private ones did not. I never identified the exact cause; I switched to General Purpose `GP_Standard_D2ds_v5` in zone 1. Lesson: a size listed for a region is not a size my subscription may use, so test with a real create.
- **Unregistered resource providers:** the first apply created 11 resources, then failed with `MissingSubscriptionRegistration`. After registering them, the next apply created only what was missing.
- **Provider v5 schema changes:** `terraform validate` rejected two resources before anything was created.
- **Resources stopped overnight:** the cluster and database were found `Stopped` several times. I believe the training subscription stops resources outside working hours, but could not confirm it.
- **Unexpected scanner finding:** the 5 High findings were inside `pip`'s bundled libraries, not my requirements. Removing `pip` from the final image fixed it.
- **A gate test that proved the wrong thing:** my first test package failed at install and passed the scan. I checked candidates locally with Trivy before the second attempt.
- **Tooling:** TruffleHog failed in CI because it tried to update itself; Docker Desktop's engine did not start at first; a Windows Application Control policy blocks `helm.exe`, so I ran Helm inside a Docker container rather than bypass it.
- **Monitoring detail:** Prometheus does not read `prometheus.io` annotations, so the API needs a ServiceMonitor. Prometheus also renames a scraped `endpoint` label to `exported_endpoint`.

</details>

## ⚠️ Known limitations and next steps

| Limitation | Next step |
|---|---|
| Key Vault is reachable over its public endpoint (documented exception) | Default-deny rule, VNet service endpoint, IP allow-list |
| The Kubernetes API server accepts any address (CI runner addresses change) | Self-hosted runners or a private cluster |
| HTTP only, and the API has no authentication | Ingress with TLS, authentication on write endpoints |
| No dedicated database metric | A database ping metric instead of the 5xx proxy |
| p95 latency rose to about 700 ms under saturation | Profile the API (I have not checked the cause) |
| Terraform runs from a laptop | Federated identity so GitHub Actions can run plan and apply |
| General Purpose database tier costs more than Burstable | Revisit when the subscription restriction is lifted |

## 🛡 Safety notes

- No secrets in the repository: passwords and tokens live in GitHub Secrets, Key Vault and local environment variables.
- Destroy the lab when finished (`terraform destroy`). Do not leave an unauthenticated API running on the public internet.

---

<p align="center"><sub>Built as a hands-on DevOps capstone. Full technical write-up: <a href="docs/LearningSteps_DevOps_Report.pdf">docs/LearningSteps_DevOps_Report.pdf</a></sub></p>
