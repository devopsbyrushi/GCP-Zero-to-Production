# Lecture 04 – Basic gcloud Commands

**Course:** GCP Zero to Production  
**Section 02:** IAM and Service Accounts  
**Training:** RushiInfotech

## 1. What is gcloud?

gcloud is a command-line tool used to create, manage and configure Google Cloud resources using commands instead of manually using the Google Cloud Console.

```mermaid
flowchart LR
    A[Terminal / Cloud Shell] --> B[gcloud CLI]
    B --> C[Google Cloud Resources]
```

## 2. Prerequisites

- Google Cloud account and a practice project with billing enabled.
- Compute Engine API enabled and default VPC network available.
- Required IAM permissions, including permission to use the default VM service account if attached.
- Open Google Cloud Console → Activate Cloud Shell. gcloud is already installed in Cloud Shell.

## 3. Our lab configuration

| Parameter | Generic term | Example used in our lecture |
|---|---|---|
| Project ID | `PROJECT_ID` | `icici-devproject01` |
| Zone | `ZONE` | `us-central1-a` |
| VM name | `VM_NAME` | `flipkart-vm` |
| Machine type | `MACHINE_TYPE` | `e2-micro` |

Use your own project ID and a new practice VM name if the example name already exists.

## 4. Project management commands

| Command | Explanation |
|---|---|
| `gcloud projects list` | List accessible projects. |
| `gcloud projects create PROJECT_ID` | Create a new project. |
| `gcloud config set project PROJECT_ID` | Select a project. |
| `gcloud config get-value project` | Check the selected project. |
| `gcloud projects describe PROJECT_ID` | Display project details. |

### Step 1 – List projects

```bash
gcloud projects list
```

### Step 2 – Create a project (optional)

**Generic syntax:**

```bash
gcloud projects create PROJECT_ID
```

**Practice example:**

```bash
gcloud projects create icici-dev-lab-2026
```

Project IDs must be globally unique. Use an available ID. For today's VM practical, let's use our existing billing-enabled project instead of the newly created project.

### Step 3 – Select our project

**Generic syntax:**

```bash
gcloud config set project PROJECT_ID
```

**Example used in our lecture:**

```bash
gcloud config set project icici-devproject01
```

### Step 4 – Verify the selected project

```bash
gcloud config get-value project
```

### Step 5 – Describe the project

**Generic syntax:**

```bash
gcloud projects describe PROJECT_ID
```

**Example used in our lecture:**

```bash
gcloud projects describe icici-devproject01
```

### Step 6 – Set the default zone

**Generic syntax:**

```bash
gcloud config set compute/zone ZONE
```

**Example used in our lecture:**

```bash
gcloud config set compute/zone us-central1-a
```

By setting the project and zone once, we can keep the VM commands short.

## 5. VM management commands

### Step 1 – Create a VM

**Generic syntax:**

```bash
gcloud compute instances create VM_NAME --machine-type=MACHINE_TYPE --no-address
```

**Example used in our lecture:**

```bash
gcloud compute instances create flipkart-vm --machine-type=e2-micro --no-address
```

| Parameter | Explanation |
|---|---|
| `flipkart-vm` | Name of our virtual machine. |
| `--machine-type=e2-micro` | Selects the machine type (CPU and memory). |
| `--no-address` | Creates the VM without an external IPv4 address. |

For today's practical, we use the default OS image, network and boot disk settings. No SSH access is required.

### Step 2 – List virtual machines

```bash
gcloud compute instances list
```

Expected status for our new VM: `RUNNING`.

### Step 3 – Describe a VM

**Generic syntax:**

```bash
gcloud compute instances describe VM_NAME
```

**Example used in our lecture:**

```bash
gcloud compute instances describe flipkart-vm
```

### Step 4 – Stop a VM

**Generic syntax:**

```bash
gcloud compute instances stop VM_NAME
```

**Example used in our lecture:**

```bash
gcloud compute instances stop flipkart-vm
```

Verify using `gcloud compute instances list`. Expected status: `TERMINATED`.

### Step 5 – Delete a VM

**Generic syntax:**

```bash
gcloud compute instances delete VM_NAME
```

**Example used in our lecture:**

```bash
gcloud compute instances delete flipkart-vm
```

Verify the project and VM name before confirming. Enter `Y` when prompted to delete our practice VM.

### Step 6 – Verify deletion

```bash
gcloud compute instances list
```

Our practice VM should no longer appear in the list. We can also verify the resources from Google Cloud Console → Compute Engine → VM instances.

## 6. Quick revision

| Command | Purpose |
|---|---|
| `create` | Create a resource. |
| `list` | List resources. |
| `describe` | Display resource details. |
| `stop` | Stop a running VM. |
| `delete` | Delete a resource. |

**Note:** Stopping a VM does not stop persistent disk charges. Delete our practice VM after the session and check for any remaining billable resources. Never delete production resources during practice.

## Official references

- [Google Cloud CLI reference](https://docs.cloud.google.com/sdk/gcloud/reference)
- [gcloud compute instances create](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/create)
- [gcloud configuration](https://docs.cloud.google.com/sdk/gcloud/reference/config/set)
