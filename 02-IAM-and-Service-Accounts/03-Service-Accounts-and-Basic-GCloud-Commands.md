# Lecture 03 – Service Accounts and Basic gcloud Commands

**Course:** GCP Zero to Production  
**Section 02:** IAM and Service Accounts  
**Instructor:** Rushi – Lead DevOps & Cloud  
**Training:** RushiInfotech

---

## 1. What is a Service Account?

A **Service Account** is a special Google Cloud identity used by applications, virtual machines and automation tools to access Google Cloud resources instead of using a human account.

In simple words, human accounts are for people; service accounts are for machines and applications.

## 2. Why do we need Service Accounts?

### Real-time example – Automated server creation in our ICICI development project

Suppose we are working on our `icici-devproject01` project. We need to create and manage Google Cloud resources such as virtual machines and databases.

If we create a server manually, we log in to the Google Cloud Console, select the server configuration and click **Create**.

But what if we want to create servers automatically from our Windows, Mac or Linux machine, without manually opening the Google Cloud Console every time?

For this requirement, we can create a dedicated service account and assign the required IAM roles. Our automation can use this machine identity to create servers through gcloud commands.

**Example used in our lecture:** `machineaccountcreatingservers`.

```mermaid
flowchart LR
    A[Windows / Mac / Linux] --> B[gcloud commands]
    B --> C[Service Account]
    C --> D[Compute Engine VM]
```

| Component | Generic value / meaning | Example used in our lecture |
| --- | --- | --- |
| Project ID | `PROJECT_ID` | `icici-devproject01` |
| Primary human account | `PRIMARY_USER_EMAIL` | `rushiinfotechlabs@gmail.com` |
| Secondary human account | `SECONDARY_USER_EMAIL` | `rushiawslabs@gmail.com` |
| Service account ID | `SERVICE_ACCOUNT_ID` | `machineaccountcreatingservers` |
| Task | Required automation activity | Create virtual machines using gcloud commands |

### What happens when an employee leaves the organization?

Suppose we configure automation using an employee's personal credentials. The automation may stop when the organization revokes those credentials after the employee leaves.

Instead, we use a dedicated service account with the required permissions. The automation can continue independently of that employee, as long as its service account and authentication remain valid.

### Another example – Automated file transfer

Suppose we need to transfer files from one server to another during the night, on weekends or multiple times during the day. Instead of performing the task manually every time, we can automate the file transfer.

For example, an SCP script needs the source and destination details and valid SSH authentication. If the automation also needs to access Google Cloud APIs, it can use a service account with the required IAM permissions. A service account alone does not replace the SSH credentials required by SCP.

## 3. Human Account vs Service Account

| Human account | Service account |
| --- | --- |
| Used by people | Used by applications and machines |
| Example: We log in to Google Cloud and create a server manually | Example: Our machine account creates a server through automation |
| Human sign-in | Programmatic authentication |
| `rushiinfotechlabs@gmail.com` | `machineaccountcreatingservers@icici-devproject01.iam.gserviceaccount.com` |
| IAM roles define what we can do | IAM roles define what our machine account can do |

A service account has an email-like identifier, not a normal Gmail inbox or a human password.

**Remember:** Human accounts are for people. Service accounts are for applications and machines.

## 4. Types of Service Accounts

```mermaid
flowchart TD
    A[Service Accounts] --> B[User-managed]
    A --> C[Google-managed service agents]
    B --> D[User-created]
    B --> E[Default: automatically created]
```

| Type | Created by | Purpose |
| --- | --- | --- |
| User-created service account | Cloud administrator | Dedicated identity for our applications and automation |
| Default service account | Google automatically | Default identity for certain services, such as Compute Engine |
| Service agent | Google | Allows a Google Cloud service to perform operations on our behalf |

**Important:** Both user-created and automatically created default service accounts are user-managed service accounts. Default service accounts are not the same as Google-managed service agents.

## 5. Service Account naming convention

Before creating a service account, let's understand the common terms.

| Parameter | Meaning | Example used in our lecture |
| --- | --- | --- |
| Service account name | Human-readable display name | Machine Account Creating Servers |
| Service account ID | Identifier selected when creating the service account | `machineaccountcreatingservers` |
| Project ID | Unique ID of the Google Cloud project | `icici-devproject01` |
| Project number | Numeric identifier automatically assigned by Google | `222447287553` (example from our class diagram) |
| Service account email | Email-like identifier used to identify the service account | See the example below |

| Type | Email format |
| --- | --- |
| User-created | `SERVICE_ACCOUNT_ID@PROJECT_ID.iam.gserviceaccount.com` |
| Compute Engine default | `PROJECT_NUMBER-compute@developer.gserviceaccount.com` |
| Google APIs Service Agent (example) | `PROJECT_NUMBER@cloudservices.gserviceaccount.com` |

### A. User-created service account

**Generic format:**

```text
SERVICE_ACCOUNT_ID@PROJECT_ID.iam.gserviceaccount.com
```

**Example used in our lecture:**

```text
machineaccountcreatingservers@icici-devproject01.iam.gserviceaccount.com
```

### B. Automatically created Compute Engine default service account

**Generic format:**

```text
PROJECT_NUMBER-compute@developer.gserviceaccount.com
```

**Example used in our class diagram:**

```text
222447287553-compute@developer.gserviceaccount.com
```

### C. Google APIs Service Agent

**Generic format:**

```text
PROJECT_NUMBER@cloudservices.gserviceaccount.com
```

The actual email depends on the project number. Google assigns the project number automatically. Service account IDs must be unique within a project. The uppercase terms in the generic formats are placeholders; replace them with your own values.

## 6. Practical – Explore and create a Service Account

### Step 1: Explore existing accounts

1. Sign in to [Google Cloud Console](https://console.cloud.google.com/).
2. Select `icici-devproject01` (or your own development project).
3. Navigate to **IAM & Admin → Service Accounts**.
4. Identify the Compute Engine default service account if present. It is usually created when Compute Engine is enabled or first used, depending on project configuration.

### Step 2: Create a user-managed service account

Click **Create service account**.

| Parameter | Generic value | Example used in our lecture |
| --- | --- | --- |
| Service account name | `SERVICE_ACCOUNT_NAME` | Machine Account Creating Servers |
| Service account ID | `SERVICE_ACCOUNT_ID` | `machineaccountcreatingservers` |
| Description | `DESCRIPTION` | Training account for VM automation |

Click **Create and continue**, then **Done**. Grant only the roles required for the intended task. Creating the account does not automatically grant VM creation permissions.

### Step 3: Explore IAM and roles

Navigate to **IAM & Admin → IAM**. Use the option to include Google-provided role grants if needed to see service agents.

Both human accounts and service accounts can be principals and receive roles. Do not delete Google-managed service agents or modify their permissions for this lab.

### Step 4: Service Account User and keys

| Term | Meaning |
| --- | --- |
| Service Account User role | Allows an authorized principal to attach a service account to a resource such as a VM |
| Service account key | A credential that can authenticate as the service account |

We can grant a human user permission to use a service account. The Service Account User role alone does not let a human obtain access tokens as the service account from a local CLI.

Prefer attached service accounts or other short-lived credentials. Do not create or download a JSON key for today's lab. Never share keys or commit them to GitHub.

## 7. What is gcloud CLI?

**gcloud** is a command-line tool used to create and manage Google Cloud resources through commands instead of manually clicking through the Console.

We can run gcloud from Windows, macOS, Linux or Google Cloud Shell. After authentication, we can create a VM through commands and verify it in the Console.

```mermaid
flowchart LR
    A[Windows / Mac / Linux or Cloud Shell] --> B[gcloud commands]
    B --> C[Google Cloud project]
    C --> D[Virtual machine]
```

For today's practical, let's use **Google Cloud Shell** with our signed-in Google account to learn the basic commands first. We will use the machine account for authenticated automation in a separate practical.

## 8. Prerequisites

- Google Cloud account and an existing development project with billing enabled.
- Compute Engine API enabled, default VPC network available, and sufficient IAM permissions to create and manage a practice VM (including use of the selected service account if attached).
- Open Cloud Shell from the Google Cloud Console.

## 9. Basic project management commands

| Command | Explanation |
| --- | --- |
| `gcloud projects list` | List accessible projects. |
| `gcloud projects create PROJECT_ID` | Create a new project using a globally unique ID. |
| `gcloud config set project PROJECT_ID` | Select a project. |
| `gcloud config get-value project` | Check the selected project. |
| `gcloud projects describe PROJECT_ID` | View project information. |

**Generic command:** `gcloud config set project PROJECT_ID`

**Example used in our lecture:**

For our VM practical, let's select our existing project, where billing and the Compute Engine API are already configured.

```bash
gcloud config set project icici-devproject01
gcloud config get-value project
```

Set the default zone once, so we don't need to repeat it in every command.

**Generic command:** `gcloud config set compute/zone ZONE`

**Example used in our lecture:**

```bash
gcloud config set compute/zone us-central1-a
```

## 10. Basic VM management commands

| Command | Explanation |
| --- | --- |
| `gcloud compute instances create VM_NAME` | Create a VM. |
| `gcloud compute instances list` | List VMs. |
| `gcloud compute instances describe VM_NAME` | View VM details. |
| `gcloud compute instances stop VM_NAME` | Stop a VM. |
| `gcloud compute instances delete VM_NAME` | Delete a VM. |

### Create a VM

**Generic syntax:** `gcloud compute instances create VM_NAME --machine-type=MACHINE_TYPE --no-address`

**Example used in our lecture:**

```bash
gcloud compute instances create flipkart-vm --machine-type=e2-micro --no-address
```

| Parameter | Explanation |
| --- | --- |
| `flipkart-vm` | Name of the VM |
| `e2-micro` | Small machine type |
| `--no-address` | No external IP address |

The default OS image, disk and network settings are used. The selected account must be authorized to use any default service account attached by the CLI. If `flipkart-vm` already exists, use a new name for our practice VM.

### List VMs

```bash
gcloud compute instances list
```

### Describe the VM

```bash
gcloud compute instances describe flipkart-vm
```

### Stop the VM

```bash
gcloud compute instances stop flipkart-vm
```

### Delete the VM

```bash
gcloud compute instances delete flipkart-vm
```

Confirm deletion only for our practice VM. List the VMs again to verify cleanup.

## 11. Quick revision

| Keyword | Meaning |
| --- | --- |
| `create` | Create a resource |
| `list` | List resources |
| `describe` | Display resource details |
| `stop` | Stop a VM |
| `delete` | Delete a resource |

- A service account is a machine identity; gcloud is a command-line tool.
- Both human and service accounts need appropriate IAM permissions.
- Always verify the project before running commands.
- Stopping a VM may leave disk charges. Delete our practice VM and verify that unused disks are removed.
- Remove the newly created service account if it was only for practice and is no longer in use.

## References

- [Service account types](https://cloud.google.com/iam/docs/service-account-types)
- [Service accounts overview](https://cloud.google.com/iam/docs/service-account-overview)
- [Service account key best practices](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)
- [gcloud compute instances create](https://cloud.google.com/sdk/gcloud/reference/compute/instances/create)
