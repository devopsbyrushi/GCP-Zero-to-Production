# Lecture 02 – Predefined and Custom IAM Roles

**Course:** GCP Zero to Production  
**Section 02:** IAM and Service Accounts  
**Instructor:** Rushi – Lead DevOps & Cloud  
**Training:** RushiInfotech

---

## 1. Quick revision – IAM

IAM (Identity and Access Management) controls **who can do what on which resources**.

| Who? (Principal) | What? (Permission) | On which resources? |
| --- | --- | --- |
| Senior DevOps Engineer | Create, update, delete | Virtual machines |
| Junior Cloud Engineer | Create, view | Databases |
| Developer / Tester | View or use as required | Kubernetes clusters |
| Manager / Lead | Access based on responsibility | Project resources |
| Fresher | Only assigned tasks | Development resources |

A principal is an identity, such as a human user or a service account. A role is a collection of permissions. The table illustrates possible responsibilities, not default Google Cloud access.

```mermaid
flowchart TD
    A[ICICI development project] --> B[IAM]
    B --> C[Principal: Who?]
    B --> D[Role and permissions: What actions?]
    B --> E[Resources: On what?]
    C --> F[Senior engineer / Fresher]
    D --> G[Create / View / Delete]
    E --> H[VM / Database / GKE]
```

## 2. Real-time scenario – New cloud engineer

Suppose a fresher joins our ICICI development project. The team includes senior DevOps engineers, junior cloud engineers, developers, testers and a lead. The fresher is assigned the task of creating a development VM.

| Parameter | Our lab configuration |
| --- | --- |
| Project ID | `icici-devproject01` |
| Our primary account | `rushiinfotechlabs@gmail.com` |
| Newly joined engineer | `rushiawslabs@gmail.com` |
| Practice VM | `icici-devserver02` |

For this practical session, we will use the above accounts and project. You can practice using your own Google Cloud accounts and development project.

**Note:** Always perform these activities in a development or practice environment, not in a production environment.

### Required access

| Activity | Expected access |
| --- | --- |
| Create development VM | Allowed |
| View VM | Allowed |
| Delete VM | Not allowed |
| Create GKE cluster | Not allowed |
| Grant access to another user | Not allowed |

## 3. Why not use basic roles?

Basic roles give broad access. A fresher does not need administrative access to all project resources.

| Basic role | Limitation |
| --- | --- |
| Admin / legacy Owner | Broad access including project IAM management; too much for this task |
| Writer / legacy Editor | Broad resource write access, which can include deletion; not appropriate for this task |
| Reader / legacy Viewer | Read-oriented access; cannot create the requested VM by itself |

Admin, Writer and Reader are distinct basic roles from legacy Owner, Editor and Viewer; check each exact role's permissions rather than treating them as identical.

## 4. What is a predefined role?

A predefined role is a collection of permissions created and maintained by Google for a particular service or job function.

| Role | Role ID | Purpose |
| --- | --- | --- |
| Compute Instance Admin (v1) | `roles/compute.instanceAdmin.v1` | Manage VM instances and related compute resources |
| Compute Viewer | `roles/compute.viewer` | View compute resources |
| Kubernetes Engine Admin | `roles/container.admin` | Manage GKE resources |
| Cloud SQL Admin | `roles/cloudsql.admin` | Manage Cloud SQL resources |

Predefined roles cannot be edited by users. A role can be granted at project level or on a supported individual resource; a project-level compute role may apply to many VMs in that project.

## 5. Practical – Assign Compute Instance Admin

### Step 1: Grant the role

1. Sign in using our primary account.
2. Select the development project.
3. Navigate to **IAM & Admin → IAM → Grant access**.
4. Under **New principals**, enter our secondary account.
5. Select **Compute Instance Admin (v1)** and click **Save**.

Before the test, remove any previous broad test roles from the secondary user (not the primary administrator). Check inherited roles too; adding a narrower role does not remove existing access.

### Step 2: Test GKE access

Sign in as the secondary account using a separate browser profile. Select the same project and navigate to **Kubernetes Engine**.

Expected result: insufficient permission to create a GKE cluster if no other role grants that access. We may see the message **You need additional access**, as shown in our practical session. Do not create a cluster in this lab.

### Step 3: Try creating a VM

Navigate to **Compute Engine → VM instances → Create instance**. Use a small practice VM, with no external IP and no unnecessary firewall access.

When we tried to create a VM, we received the following error because our secondary account did not have permission to use the VM's service account.

```text
The user does not have access to service account ...
Ask a project owner to grant you the iam.serviceAccountUser role
on the service account.
```

### Step 4: Resolve the service account permission error

Sign in using our primary account:

1. Go to **IAM & Admin → Service Accounts**.
2. Select the service account intended for this lab VM (prefer a dedicated account with minimal permissions).
3. Open its **Permissions / Manage access** view and grant the secondary user **Service Account User** (`roles/iam.serviceAccountUser`) on that specific account.
4. Retry VM creation using that service account.

This role allows the user to attach the service account to a VM (`iam.serviceAccounts.actAs`). It does not grant all the service account's permissions directly to the human user. Avoid granting access to a highly privileged service account. For a VM that does not need an identity, selecting no service account is another option.

### Step 5: Observe the problem

Now our secondary account can create the VM if the required permissions and configurations are in place. However, Compute Instance Admin also allows VM deletion. Let's test this using only our practice VM, not an existing shared or production resource.

## 6. Alpha, Beta and GA

| Stage | Simple meaning |
| --- | --- |
| Alpha | Early testing; features can change |
| Beta | Broader testing before general availability |
| GA (General Availability) | Generally available for production use, subject to service terms |

For our practical session, use Compute Instance Admin (v1), rather than the older beta role.

## 7. What is a custom role?

A custom role is a collection of permissions that we define based on our requirements.

For example, we can allow Compute Engine, Cloud SQL or GKE actions without granting unnecessary deletion permissions.

```mermaid
flowchart TD
    A[IAM Roles] --> B[Basic: broad access]
    A --> C[Predefined: Google managed]
    A --> D[Custom: administrator defined]
    C --> E[Compute Instance Admin v1]
    E --> F[Create / View / Delete]
    D --> G[Custom VM role]
    G --> H[Create / View - no VM delete]
```

## 8. Practical – Create a custom role without VM deletion

### Step 1: Inspect predefined permissions

Navigate to **IAM & Admin → Roles**, select the project and search for:

```text
roles/compute.instanceAdmin.v1
```

Find these permissions:

| Permission | Purpose |
| --- | --- |
| `compute.instances.create` | Create a VM |
| `compute.instances.get` | View VM details |
| `compute.instances.list` | List VMs |
| `compute.instances.delete` | Delete a VM |

### Step 2: Create the custom role

Select the predefined role and choose **Create role from selection** (or **Create custom role** and add supported permissions from the existing role).

| Parameter | Value |
| --- | --- |
| Title | Compute Instance Admin Without VM Delete |
| ID | `ComputeWithoutDelete` |
| Stage | General Availability |

Remove `compute.instances.delete` from the custom role's permission list and save. Do not try to edit the Google-managed predefined role itself. VM creation requires additional permissions for disks, images and networking, so the four sample permissions above are not a complete role.

In this practical, we are learning how to remove a single permission. Our custom role may still allow other powerful actions, such as deleting disks or modifying VMs. In a production environment, we must review all permissions and grant only the required access.

### Step 3: Replace the role

In **IAM & Admin → IAM**, edit the secondary user's access. Remove Compute Instance Admin (v1) and other test grants that permit VM deletion. Add the custom role. Retain the narrowly scoped Service Account User grant only if needed.

### Step 4: Verify using the secondary account

| Test | Expected result |
| --- | --- |
| List and view VMs | Allowed |
| Create practice VM | Allowed, with required dependencies and service account access |
| Delete practice VM | Permission denied |
| Create GKE cluster | Permission denied |

These are expected lab results, assuming IAM changes have propagated and no other grant allows the restricted action. Removing a permission from one role is not an explicit deny.

## 9. Summary

- Basic roles: broad access across a project.
- Predefined roles: more focused permissions maintained by Google.
- Custom roles: permissions tailored to our requirement.
- Give only the access needed to complete the assigned task (least privilege).

## 10. Cleanup

Using our primary account, delete the practice VM, verify its disks and associated resources, remove temporary IAM grants, and delete or disable our custom role if it is no longer required. Do not remove Google-managed service agents.

## References

- [IAM roles overview](https://cloud.google.com/iam/docs/roles-overview)
- [Compute Engine IAM roles](https://cloud.google.com/compute/docs/access/iam)
- [Create and manage custom roles](https://cloud.google.com/iam/docs/creating-custom-roles)

---
**Next lecture:** Service Accounts and Basic gcloud Commands
