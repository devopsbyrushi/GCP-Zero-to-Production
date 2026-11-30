# Lecture 05 – Creating and Managing a Google Cloud Project

**Course:** GCP Zero to Production  
**Section:** 01 – GCP Fundamentals  
**Instructor:** Rushi (Lead DevOps & Cloud)  
**Training:** RushiInfotech

## 1. What is a Project?

A project is a logical container for organizing and administering Google Cloud resources such as virtual machines, VPC networks, storage buckets and databases.

```mermaid
flowchart TD
    P[Project: Flipkart Dev] --> VM[Compute Engine]
    P --> VPC[VPC Network]
    P --> CS[Cloud Storage]
    P --> DB[Cloud SQL]
```

Projects help manage permissions, service APIs, quotas and costs, and separate application environments.

## 2. Project Name vs Project ID vs Project Number

| Parameter | Project Name | Project ID | Project Number |
| --- | --- | --- | --- |
| Example | Flipkart Dev | `flipkart-dev-2026` | `123456789012` |
| Unique globally | No | Yes | Yes |
| Can be changed | Yes | No | No |
| Assigned by | User | User or Google | Google |
| Purpose | Display name | CLI and API identification | System identifier |

All identifiers above are examples.

### Project ID rules

- 6–30 characters; lowercase letters, digits and hyphens only.
- Start with a letter; do not end with a hyphen.
- Must not have been used previously, even for a deleted project.
- Avoid restricted strings (such as `google` and `ssl`) and personal or sensitive information.
- The ID is permanent after project creation.

## 3. Practical: Create a Google Cloud Project

### Step 1: Sign in

Open [Google Cloud Console](https://console.cloud.google.com/). Instructor demo account: `rushiinfotechlabs@gmail.com`. Students should use their own accounts.

### Step 2: Open the new project page

Project selector → New Project, or [Manage Resources](https://console.cloud.google.com/cloud-resource-manager) → Create project.

### Step 3: Configure the project

| Parameter | Value |
| --- | --- |
| Project name | Flipkart Dev |
| Project ID | `flipkart-dev-2026` (example; choose an available ID) |
| Organization / parent | No organization, if available for your personal Gmail account |
| Billing account | Existing active billing account |

In an enterprise account, select the authorized organization and folder instead. The parent location is not a deployment region.

Click **Create**. Select the new project using the project selector.

### Step 4: Verify the project details

IAM & Admin → Settings (or Manage Resources). Record the project name, ID and number. Check the selected project before creating resources.

## 4. Essential checks after creating a project

| Check | Console navigation | What to verify |
| --- | --- | --- |
| Billing | Billing | Correct active billing account; link it if needed |
| Budget | Billing → Budgets & alerts | Existing account-wide budget covers this project, or create a project-specific alert |
| IAM | IAM & Admin → IAM | Only authorized users have access; grant minimum required permissions |
| APIs | APIs & Services → Enabled APIs & services | Enable only APIs needed for the lab |
| Quotas | IAM & Admin → Quotas & System Limits | Check service limits before deployment |
| Networking | VPC network → VPC networks / Firewall | Inspect existing networks and rules; restrict administrative access |
| Labels | IAM & Admin → Settings / Labels, or Manage Resources | Add environment and application labels where supported |

Menu labels can differ by account permissions and console updates. Search for the relevant page if needed.

### Budget and security

- Suggested monthly project alerts-only budget: ₹500, with actual-cost alerts at 50%, 90% and 100%.
- Select this project and all services for a project-specific budget; verify recipients and credit treatment (exclude promotional credits if you want to track costs before those credits).
- Alerts can be delayed and do not stop resource usage or cap spending.
- A new project does not receive a separate Free Trial credit allowance. Projects linked to the same billing account share its applicable credits.
- Do not create service account keys unless necessary. Never publish credentials, billing details or payment information in GitHub.
- Avoid public SSH/RDP, unrestricted administrative ports and unnecessary external IPs.

### Enable Compute Engine API (for the VM lab only)

Select the project → APIs & Services → Library → Compute Engine API → Enable (if not already enabled). Some APIs require active billing and appropriate permissions. Enabling this API is not the same as creating a VM; resource usage can incur charges.

### Recommended labels

| Key | Value |
| --- | --- |
| environment | dev |
| application | flipkart |
| purpose | training |

## 5. Real-world example: Separate environments

```mermaid
flowchart LR
    A[Flipkart application] --> D[Dev project]
    A --> Q[QA project]
    A --> P[Prod project]
```

| Environment | Example project ID | Purpose |
| --- | --- | --- |
| Development | `flipkart-dev-2026` | Development and experiments |
| QA | `flipkart-qa-2026` | Application testing |
| Production | `flipkart-prod-2026` | Live workloads |

Only create the development project for this lecture. Separate projects support access and cost isolation when configured correctly; shared billing is possible.

## 6. Optional: Verify using Cloud Shell

Replace the example ID with your actual project ID.

```bash
gcloud projects list
gcloud config set project flipkart-dev-2026
gcloud config get-value project
gcloud projects describe flipkart-dev-2026
```

## 7. Student checklist

- [ ] Project created with an appropriate name and unique ID.
- [ ] Correct project selected in Console.
- [ ] Billing account verified.
- [ ] Budget alerts configured or coverage verified.
- [ ] IAM permissions and networking reviewed.
- [ ] Required API enabled before the next lab.

## 8. Quick quiz

1. Can a project name be changed after creation?
2. Can a project ID be changed after creation?
3. Who generates the project number?
4. Does an alerts-only budget stop resources automatically?
5. Is the project parent location the same as a VM region?

**Answers:** 1. Yes. 2. No. 3. Google. 4. No. 5. No.

## 9. Cleanup

No VM or other workload is required for this lecture. Keep the development project for future labs. If you create resources later, delete unused resources and review billing. Do not shut down an active project unless you intend to remove its resources and have verified dependencies and backups. Existing charges remain payable.

## 10. Official references

- [Create projects](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)
- [Resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
- [Link or change billing](https://docs.cloud.google.com/billing/docs/how-to/modify-project)
- [Budgets and alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets)
- [Enable and disable services](https://cloud.google.com/service-usage/docs/enable-disable)

---
RushiInfotech | GCP Zero to Production
