# Lecture 01 – Introduction to IAM, Roles and Permissions

**Course:** GCP Zero to Production  
**Section 02:** Identity and Access Management (IAM)  
**Instructor:** Rushi – Lead DevOps & Cloud  
**Training:** RushiInfotech

---

## 1. What is IAM?

IAM stands for **Identity and Access Management**.

IAM controls **who can do what on which Google Cloud resources**.

```mermaid
flowchart TD
    A[Identity and Access Management] --> B[Who?]
    A --> C[Can do what?]
    A --> D[On which resources?]
    B --> E[Users and service accounts]
    C --> F[Create, view, delete]
    D --> G[VMs, databases, GKE]
    classDef blue fill:#e8f0fe,stroke:#4285f4,color:#173b63
    class A,B,C,D,E,F,G blue
```

| Component | Meaning | Example |
|---|---|---|
| Who | Principal (identity) | Rushi, Shyam, Ram, service accounts |
| Can do what | Permissions | Create, view, update, delete |
| On which resources | Cloud resources | VM, database, Kubernetes cluster |

A **principal** can be a human identity (Google account) or a machine identity (such as a service account).

## 2. Real-time scenario

Assume I am a DevOps Lead. My daily responsibilities include attending stand-up calls, assigning tasks and creating CI/CD pipelines.

A fresher joins my team. I want the fresher to create resources in the development project, but I do not want the fresher to delete existing resources or grant access to other users.

How do we achieve this? By assigning an appropriate IAM role to the fresher in the development project.

## 3. What is a Permission?

A permission allows a specific action on a resource.

| Permission | Explanation |
|---|---|
| `compute.instances.create` | Create a VM |
| `compute.instances.get` | View VM details |
| `compute.instances.list` | List VMs |
| `compute.instances.start` | Start a VM |
| `compute.instances.stop` | Stop a VM |
| `compute.instances.delete` | Delete a VM |

## 4. What is a Role?

A role is a collection of one or more permissions. Instead of granting individual permissions directly to users, we grant a role that contains the required permissions.

An IAM **role binding** associates a principal with a role on a resource, such as a project. An IAM allow policy contains these bindings.

```mermaid
flowchart LR
    A[Fresher] --> B[IAM role]
    B --> C[Permissions]
    C --> D[Development project]
    classDef blue fill:#e8f0fe,stroke:#4285f4,color:#173b63
    class A,B,C,D blue
```

## 5. Types of IAM Roles

```mermaid
flowchart TD
    A[IAM Roles] --> B[Basic roles]
    A --> C[Predefined roles]
    A --> D[Custom roles]
    B --> E[Owner, Editor, Viewer]
    C --> F[Managed by Google]
    D --> G[Created by administrators]
    classDef blue fill:#e8f0fe,stroke:#4285f4,color:#173b63
    class A,B,C,D,E,F,G blue
```

### 5.1 Basic Roles (formerly Primitive Roles)

| Role | Role ID | Explanation |
|---|---|---|
| Owner | `roles/owner` | Broad project control, including project IAM administration |
| Editor | `roles/editor` | Create, modify and delete many resources; does not grant general project IAM policy management |
| Viewer | `roles/viewer` | Read-only access to many resources |

These are the three legacy basic roles used in this demonstration. Google Cloud also offers newer basic roles: Admin, Writer and Reader. For production, prefer narrowly scoped predefined or custom roles.

> Billing accounts have their own IAM roles. Do not assume that project Owner or Editor automatically grants billing-account administration.

**Console demonstration:** IAM & Admin → Roles → Search `roles/owner`, `roles/editor`, and `roles/viewer`. Open each role and show its permissions.

### 5.2 Predefined Roles

Predefined roles are maintained by Google and provide permissions for specific services or tasks. We can grant or revoke these roles, but cannot modify or delete their definitions.

| Role | Role ID |
|---|---|
| Compute Instance Admin (v1) | `roles/compute.instanceAdmin.v1` |
| Compute Viewer | `roles/compute.viewer` |
| Storage Admin | `roles/storage.admin` |
| Cloud SQL Admin | `roles/cloudsql.admin` |
| Kubernetes Engine Admin | `roles/container.admin` |

**Console demonstration:** IAM & Admin → Roles → Search `roles/compute.instanceAdmin.v1`. Show the create and delete permissions.

### 5.3 Custom Roles

A custom role is created by an administrator using selected supported IAM permissions. It can include permissions from Compute Engine, Cloud SQL and GKE when supported at the chosen scope.

Custom roles can be created at project or organization level. A deleted custom role can be restored within seven days; permanent deletion is not immediate.

**Optional role-definition demonstration:** IAM & Admin → Roles → select the lab project → Create custom role. Set title `VM Read Demo`, ID `vmReadDemo`, and add `compute.instances.get` and `compute.instances.list`. Create, inspect and delete the unassigned role. This is a read-only demonstration, not the final VM creation role.

## 6. Practical – Assigning IAM roles to a second user

### Lab configuration

| Parameter | Value |
|---|---|
| Development project | `icici-dev-project` (example; select your actual project ID) |
| Primary account | `rushiinfotechlabs@gmail.com` |
| Secondary account | `rushiawslabs@gmail.com` |
| Test VM | `iam-test-vm` |

These are instructor demonstration accounts. Students should use their own separate test accounts. Replace instructor emails with placeholders if publishing notes publicly and you prefer not to expose them.

### Step 1 – Prepare the environment

1. Sign in with the primary account at https://console.cloud.google.com/.
2. Select an isolated, disposable development project, not a project containing production resources.
3. Verify billing and budget alerts. Enable the Compute Engine API as the primary account if needed.
4. Use a separate browser profile or private window for the secondary account.
5. Verify that the secondary account has no other effective roles (including inherited roles and group memberships) that would change the test results.

### Step 2 – Open IAM and inspect roles

1. Navigate to **IAM & Admin → IAM → Grant access**.
2. Enter the secondary email in **New principals**.
3. Search for the legacy **Owner** role (`roles/owner`) to explain broad access. There is no generic project role ID `role/admin`.
4. Prefer demonstrating Owner permissions by inspecting the role, without assigning it. If a live demonstration is essential, temporarily grant it only to your own controlled second account in an empty lab project; accept any required invitation. Keep the primary owner and immediately remove the temporary binding after the demonstration.

To demonstrate why Owner is risky, show that it can manage project IAM access. If demonstrating a grant to a third identity, use only another controlled lab identity and grant a narrowly scoped read-only role; revoke it immediately. Do not use student or external identities for this demonstration.

### Step 3 – Grant Editor role

1. Remove any temporary Owner binding for the secondary account before proceeding.
2. In **IAM & Admin → IAM**, select **Grant access** (or edit the existing principal).
3. Enter `rushiawslabs@gmail.com` and select **Editor** (`roles/editor`).
4. Click **Save**. Allow time for IAM propagation.
5. Sign in as the secondary user in the separate browser session and select the lab project.

### Step 4 – Create and delete a test VM

Navigate to **Compute Engine → VM instances → Create instance**.

| Setting | Suggested value |
|---|---|
| Name | `iam-test-vm` |
| Zone | `us-central1-a` (example) |
| Machine type | `e2-micro` |
| OS | Ubuntu 24.04 LTS |
| Service account | No service account |
| External IP | None |
| Allow HTTP/HTTPS | Unchecked |

Use an existing permitted VPC/subnet. Create the VM and verify that it appears in the instance list. Then delete only `iam-test-vm`. If creation is blocked, check billing, quota, API, network permissions and organization policies instead of granting broad additional roles. If attaching a service account is required, additional `iam.serviceAccounts.actAs` permission may be necessary; avoid attaching a privileged account for this lab.

### Step 5 – Verify IAM access

As the secondary user, open **IAM & Admin → IAM** and check whether project access can be granted to a new principal. With only Editor, the user should not have general project IAM policy administration permission. Do not grant actual access in this step.

| Action | Owner (legacy) | Editor (legacy) | Viewer (legacy) |
|---|---|---|---|
| View VMs | Yes | Yes | Yes |
| Create test VM | Yes* | Yes* | No |
| Delete test VM | Yes* | Yes* | No |
| Manage project IAM policy | Yes | No | No |

*Expected when other required permissions and service prerequisites are satisfied and no policy blocks the action. IAM permissions are cumulative; these outcomes assume no other grants.

### Step 6 – Conclusion and cleanup

The fresher should not be given Owner access. Editor prevents general project IAM policy changes, but still allows many resource deletions. Neither role is suitable for the desired restricted fresher access.

1. Delete the test VM and any lab-only disks that remain.
2. As the primary account, remove the secondary account's temporary Editor (and any Owner) binding and revoke any third-account lab grant.
3. Verify that only intended users and roles remain. Check the billing report for lab usage.

## 7. What permissions should the fresher receive?

| Action | Requirement |
|---|---|
| Create VM | Allow |
| View and list VMs | Allow |
| Delete VM | Do not grant |
| Grant access to other users | Do not grant |

A custom role is one possible solution when predefined roles cannot meet this requirement. The exact role needs additional supported dependencies for creating a VM (such as permissions to use the chosen network, image and disk). Omitting delete from a custom role is not an explicit denial: another role can still grant it. Test effective permissions before using it in production.

We will implement and test this custom role in the next lecture.



## 9. Official references

- [IAM overview](https://cloud.google.com/iam/docs/overview)
- [IAM roles overview](https://cloud.google.com/iam/docs/roles-overview)
- [Manage project access](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
- [Compute Engine IAM roles](https://cloud.google.com/compute/docs/access/iam)
- [Create and manage custom roles](https://cloud.google.com/iam/docs/creating-custom-roles)

---

