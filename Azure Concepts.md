# Azure Concepts (Beginner-Friendly)

## 1. TL;DR
Microsoft Azure is a cloud computing platform that provides on-demand infrastructure, managed services, and developer tools over the internet. It exists to help teams build and run applications without owning physical data centers, scaling up/down as needed. Use Azure when you want reliable hosting, global reach, security/compliance features, and a wide catalog of managed services.

_Assumption / scope_: This note is a beginner overview of the most common Azure building blocks and how they fit together (not an exhaustive reference of every Azure service).

## 2. Background & Motivation
Before cloud, organizations typically bought servers, configured networks, installed databases, and maintained everything themselves (“on-prem”). This caused:

- Long lead times to procure hardware
- Overprovisioning (wasted capacity) or underprovisioning (outages)
- High ops burden for patching, backups, HA/DR, monitoring
- Difficulty deploying globally

Cloud platforms like Azure solve these by providing:

- **Elastic capacity** (scale when demand changes)
- **Pay-as-you-go** pricing
n- **Managed services** (Azure runs the platform; you focus on apps)
- **Global regions** and built-in resiliency patterns
- **Security, identity, and compliance** capabilities

## 3. Core Concepts

### 3.1 Key Terms

| Term | Meaning |
|---|---|
| Cloud computing | Renting compute/storage/network services on demand over the internet |
| IaaS | Infrastructure as a Service (you manage OS/app; Azure manages hardware) |
| PaaS | Platform as a Service (Azure manages OS/runtime; you deploy code) |
| SaaS | Software as a Service (you consume the app; provider runs everything) |
| Region | A geographic area with one or more datacenters (e.g., East US) |
| Availability Zone (AZ) | Physically separate datacenters within a region for higher resiliency |
| Resource | A manageable Azure entity (VM, storage account, database, etc.) |
| Resource group (RG) | Logical container for resources, often by app/environment |
| Subscription | Billing + quota boundary that contains resource groups |
| Management group | Hierarchy above subscriptions for governance across many subscriptions |
| Tenant | Azure AD / Microsoft Entra ID boundary (identity directory) |
| Azure Resource Manager (ARM) | Azure’s control plane for deploying/managing resources |
| RBAC | Role-Based Access Control (permissions on Azure resources) |
| VNet | Virtual network, your private network space in Azure |
| Subnet | A slice of a VNet used to segment resources |
| NSG | Network Security Group (allow/deny inbound/outbound rules) |
| Load balancer | Distributes traffic across instances |
| SLA | Service Level Agreement (availability guarantee) |

### 3.2 First principles (simple to complex)
- **Cloud is a shared pool of resources**: you allocate resources when needed.
- **Azure has a control plane and data plane**:
  - Control plane: create/update/delete resources (ARM, portal, CLI, IaC).
  - Data plane: actual runtime traffic (your app requests, database queries, etc.).
- **Azure organizes everything**: tenant → management groups → subscriptions → resource groups → resources.

### 3.3 Analogy (for the hardest idea)
**Resource groups and subscriptions** are like organizing a company’s spending and assets:
- A **subscription** is like a department budget + spending account.
- A **resource group** is like a project folder containing all related assets.
- **RBAC** is like who has keys to which rooms (resources).

## 4. Theory (Deep Dive)

### 4.1 Azure hierarchy and governance
Azure uses a hierarchy to apply policies and control access:

- **Tenant (Entra ID)**: users, groups, app registrations, authentication.
- **Management groups**: apply governance across multiple subscriptions.
- **Subscriptions**: billing boundary + quotas.
- **Resource groups**: lifecycle boundary (delete RG → delete all contained resources).

**Key governance tools**:
- **RBAC**: who can do what (authorization).
- **Azure Policy**: what is allowed (enforcement), e.g., “only certain VM sizes”, “tags required”.
- **Tags**: metadata for cost allocation, ownership, environment.
- **Locks**: prevent accidental deletion/changes.

### 4.2 Control plane deployment model
Most resource operations go through Azure Resource Manager.

```mermaid
flowchart LR
  Dev[Developer / Ops] -->|Portal/CLI/PowerShell/IaC| ARM[Azure Resource Manager]
  ARM --> RP[Resource Provider<br/>e.g., Microsoft.Compute]
  RP --> Res[Resource<br/>VM, Storage, DB]
```

**Important idea**: ARM is consistent and declarative (especially with IaC). You describe what you want, Azure figures out the steps.

### 4.3 Availability, resiliency, and SLAs
Resiliency is achieved by distributing workloads across failure domains.

- **Single VM**: vulnerable to host failure, maintenance.
- **Availability Set**: spreads VMs across fault/update domains (legacy pattern).
- **Availability Zones**: stronger isolation using separate datacenters.
- **Multi-region**: protect against region-wide outages.

Trade-off: more resiliency typically increases cost and complexity.

### 4.4 Performance characteristics (high-level)
- **VMs**: performance depends on size/series (CPU/memory), disk type (Standard vs Premium SSD), and networking.
- **PaaS services**: often offer predictable scaling and built-in HA but can have feature constraints.
- **Networking**: latency increases with distance; keep services in same region/VNet when possible.

## 5. Practical Usage

### 5.1 Minimal “hello world”: deploy a simple web app (conceptual)
A beginner-friendly approach is using **Azure App Service** (PaaS):

1. Create a **Resource group**.
2. Create an **App Service Plan** (compute for your web apps).
3. Create a **Web App** and deploy code.

Why App Service? Azure manages OS patching, load balancing (within plan), and offers easy deployment.

### 5.2 Realistic example: typical 3-tier web application
Common architecture:

- Frontend: App Service / Static Web Apps
- API: App Service / Container Apps
- Data: Azure SQL Database / Cosmos DB
- Networking: VNet integration, private endpoints
- Security: Key Vault for secrets
- Observability: Application Insights + Log Analytics

```mermaid
flowchart TD
  User --> DNS[Azure DNS]
  DNS --> WAF[Application Gateway (WAF)]
  WAF --> Web[App Service - Web]
  Web --> API[App Service - API]
  API --> KV[Key Vault]
  API --> DB[Azure SQL Database]
  Web --> AI[App Insights]
  API --> AI
```

### 5.3 Common commands (Azure CLI)
> These commands illustrate typical workflows; names and regions are examples.

Create a resource group:
```bash
az group create --name rg-demo-dev --location eastus
```
List resource groups:
```bash
az group list -o table
```
Create a storage account (name must be globally unique):
```bash
az storage account create \
  --name stmydemostorage123 \
  --resource-group rg-demo-dev \
  --location eastus \
  --sku Standard_LRS
```

## 6. Common Pitfalls & Best Practices

| Mistake | Why it happens | Fix |
|---|---|---|
| Putting unrelated resources in one RG | “RG = folder” misunderstanding | Use RG per app + environment (dev/test/prod) |
| Overusing Owner role | Convenience | Use least privilege: Reader/Contributor + custom roles |
| Hardcoding secrets in code | Quick prototypes | Use Key Vault + managed identities |
| Publicly exposing databases | Default networking confusion | Use private endpoints, VNet integration, firewall rules |
| Ignoring cost monitoring | Costs creep over time | Use Cost Management + budgets + tagging |
| Not planning for regions/AZs | Start small | For prod, use zones and DR strategy |

## 7. Comparison with Alternatives

| Need | Azure option | Alternatives / notes |
|---|---|---|
| Run full OS control | Virtual Machines | AWS EC2, GCP Compute Engine |
| Deploy web apps easily | App Service | AWS Elastic Beanstalk, GCP App Engine |
| Run containers with minimal ops | Container Apps / AKS | AWS ECS/EKS, GCP Cloud Run/GKE |
| Managed relational DB | Azure SQL / PostgreSQL | AWS RDS/Aurora, GCP Cloud SQL |
| Object storage | Blob Storage | AWS S3, GCP Cloud Storage |
| Identity and SSO | Entra ID (Azure AD) | Okta, AWS IAM Identity Center |

## 8. Real-World Applications
- **Enterprise web apps** hosted on App Service + Azure SQL with Entra ID authentication.
- **Microservices platforms** using AKS (Kubernetes) with Azure Monitor and managed ingress.
- **Data analytics** using Azure Data Lake Storage + Synapse / Databricks.
- **IoT solutions** using IoT Hub + Stream Analytics + Cosmos DB.
- **Hybrid deployments** using VPN/ExpressRoute to connect on-prem networks to Azure VNets.

## 9. Practice Questions

### 9.1 Conceptual (5 questions)
1. 🟢 What is the difference between a subscription and a resource group?
2. 🟢 Explain IaaS vs PaaS with an example of each in Azure.
3. 🟡 What problem do Availability Zones solve compared to a single datacenter region?
4. 🟡 What is the difference between Azure Policy and RBAC?
5. 🔴 Why might a team prefer private endpoints over service firewall rules?

### 9.2 Applied / Scenario-Based (4 questions)
1. 🟢 You need to host a small REST API with minimal operations. Which Azure compute option is a good default and why?
2. 🟡 Your database should not be publicly reachable. Describe the steps/concepts to make access private.
3. 🟡 You have three environments (dev/test/prod). How would you structure subscriptions/resource groups/tags?
4. 🔴 A production app must survive a datacenter outage within a region. What design would you choose and what trade-offs does it introduce?

### 9.3 Coding / Hands-On (3 tasks)
1. 🟢 Use Azure CLI to create a resource group and deploy a storage account.
2. 🟡 Create an App Service and deploy a basic “hello world” web app (language of your choice).
3. 🔴 Create a budget and alerts for a subscription and validate that cost tags are enforced with Azure Policy.

### 9.4 Interview-Style (3 questions)
1. 🟡 Walk through how authentication and authorization typically work for an Azure-hosted app using Entra ID.
2. 🟡 Compare AKS vs Container Apps: when would you pick each?
3. 🔴 Design a secure baseline landing zone for a new organization in Azure (high level).

## 10. Answers & Explanations

<details>
<summary>Answer to Q1 (Conceptual)</summary>

A **subscription** is primarily a **billing and quota boundary** that contains many resource groups. A **resource group** is a **lifecycle container** for related resources (often one application + one environment). Deleting a resource group deletes all resources in it.

</details>

<details>
<summary>Answer to Q2 (Conceptual)</summary>

**IaaS** means you manage the OS, runtime, patches, and app (Azure provides the hardware/virtualization). Example: **Azure Virtual Machines**.

**PaaS** means Azure manages much more (OS/runtime/platform), and you focus on deploying code/config. Example: **Azure App Service** (web apps) or **Azure SQL Database** (managed DB platform).

</details>

<details>
<summary>Answer to Q3 (Conceptual)</summary>

Availability Zones protect you from a **datacenter-level failure** (power/network issues in one facility) by running instances in physically separate facilities within the same region. A single-region deployment without zones may still be vulnerable to a single datacenter outage.

</details>

<details>
<summary>Answer to Q4 (Conceptual)</summary>

**RBAC** answers: “**Who** can do **what** on which resources?” (authorization). **Azure Policy** answers: “What configurations are **allowed/required**?” (governance and compliance), e.g., forcing encryption or disallowing public IPs.

</details>

<details>
<summary>Answer to Q5 (Conceptual)</summary>

Private endpoints put the service behind a **private IP in your VNet**, meaning traffic stays on private networking and can be controlled with NSGs and routing. Firewall rules still expose a **public endpoint** (even if restricted by IP), which can be riskier and harder to manage for dynamic client IPs.

</details>

<details>
<summary>Answer to Scenario Q1</summary>

A good default is **Azure App Service** (or **Azure Container Apps** if containerized). These options reduce operational work (patching, scaling primitives, deployment integrations) compared to managing VMs.

</details>

<details>
<summary>Answer to Scenario Q2</summary>

Use private networking patterns:
- Put clients (apps) in a **VNet**.
- Enable **VNet integration** for the app (where applicable).
- Use a **Private Endpoint** for the database/service.
- Configure **private DNS** so the service name resolves to the private IP.
- Lock down public access (disable public network access if supported).

</details>

<details>
<summary>Answer to Scenario Q3</summary>

A common approach:
- Separate **prod** from **non-prod** using separate subscriptions (strong isolation for billing and access).
- Use resource groups per application per environment (e.g., `rg-app1-dev`, `rg-app1-prod`).
- Apply consistent **tags**: `env`, `owner`, `costCenter`, `app`.
- Use management groups + policy for consistent governance.

</details>

<details>
<summary>Answer to Scenario Q4</summary>

Use **Availability Zones** (zone-redundant services) with at least two instances across zones and a load balancer (or zone-aware App Gateway). Trade-offs include higher cost, more complex networking, and potential cross-zone latency (usually small).

</details>

<details>
<summary>Answer to Interview Q1</summary>

Authentication is typically handled by **Entra ID** (users/apps obtain tokens via OAuth2/OpenID Connect). Authorization then uses:
- App-level roles/claims to control features, and/or
- Azure RBAC when accessing Azure resources.

Managed identities can allow the app to access Key Vault/Storage/SQL without storing credentials.

</details>

<details>
<summary>Answer to Interview Q2</summary>

**AKS** is Kubernetes: maximum control and ecosystem, but more operational overhead.

**Container Apps** abstracts Kubernetes: easier, faster to run microservices, autoscaling (including scale to zero), but less low-level control.

Pick AKS for complex workloads needing Kubernetes primitives; pick Container Apps for simpler ops and rapid delivery.

</details>

<details>
<summary>Answer to Interview Q3</summary>

A baseline landing zone typically includes:
- Management group hierarchy (prod/non-prod/sandbox)
- Policies (tagging, allowed regions, encryption, deny public IPs)
- Networking hub-spoke design with shared services
- Central logging/monitoring (Log Analytics, Azure Monitor)
- Identity standards (MFA, PIM, least privilege)
- Cost management (budgets, alerts)

</details>

## 11. Summary / Cheat Sheet
- Azure is organized: **Tenant → Management groups → Subscriptions → Resource groups → Resources**.
- Use **RBAC** for access control; **Policy** for governance rules.
- Prefer **PaaS** when possible to reduce ops; use **IaaS** when you need OS-level control.
- For production resiliency, use **Availability Zones** and consider multi-region DR.
- Use **Key Vault + managed identity** to avoid secrets in code.
- Always plan **networking (VNet/subnets/NSGs)** and **cost controls (tags/budgets)** early.

## 12. Further Reading
- Microsoft Learn: Azure Fundamentals (AZ-900 learning path)
- Azure Architecture Center
- Cloud Adoption Framework for Azure
- Well-Architected Framework (Azure)
- Microsoft Entra ID documentation
