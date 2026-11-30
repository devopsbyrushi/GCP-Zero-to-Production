# Lecture 05 – Create a Virtual Machine and Connect Using SSH

**Course:** GCP Zero to Production  
**Section:** 01 – GCP Fundamentals  
**Instructor:** Rushi (Lead DevOps & Cloud)  
**Training:** RushiInfotech

## 1. What is a Virtual Machine?

A virtual machine (VM) is a software-based computer with its own operating system, CPU, memory and storage.

Google Cloud provides virtual machines through **Compute Engine**.

## 2. What is SSH?

SSH (Secure Shell) is a protocol used to securely connect to and manage remote Linux servers. It normally uses TCP port 22.

## 3. Lab workflow

```mermaid
flowchart LR
    A[Google Cloud Console] --> B[SSH through IAP]
    B --> C[Ubuntu VM]
    C --> D[Create flipkart file]
```

## 4. Prerequisites

- Google Cloud account and project with billing enabled.
- Budget alerts configured.
- Permissions to create a VM, configure its network and connect through IAP.

## 5. Create a virtual machine

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Select your training project.
3. Search for **Compute Engine** and open **VM instances**.
4. Enable the Compute Engine API if prompted.
5. Click **Create instance** and configure the following values.

| Parameter | Value |
|---|---|
| Name | `flipkart-vm` |
| Region | Mumbai (`asia-south1`) |
| Zone | `asia-south1-a` |
| Machine series | E2 |
| Machine type | `e2-micro` |
| Operating system | Ubuntu |
| Version | Ubuntu 24.04 LTS (x86/64) |
| Boot disk | 10 GB standard persistent disk, or the minimum offered for the image |


Click **Create** and wait until the instance is running.

> These are suggested lab settings. Mumbai VMs may incur charges; check the estimated cost shown before creating the VM. If the default VPC is unavailable, use an authorized VPC with a subnet in Mumbai.



## 7. Connect to the VM using SSH

1. Navigate to **Compute Engine → VM instances**.
2. Locate `flipkart-vm`.
3. Click **SSH**.
4. Authorize the connection if prompted.
5. Wait for the browser terminal to open.

Run the following commands inside the VM:

```bash
date
cal
```


## 8. Create a simple file named flipkart

### Step 1: Create the file

```bash
touch flipkart
```

### Step 2: Verify the file

```bash
ls -l flipkart
```




## 9. Student assignment

Create a file called `amazon`, and display the file 

## 10. Resource cleanup

- Copy any files you want to keep before deleting the VM.
- Go to **Compute Engine → VM instances**, select `flipkart-vm` and delete it when the lab is finished.
- Verify the boot disk was deleted; remove any unused lab disks or reserved IP addresses if created.

Stopping a VM does not necessarily stop all charges. Budget alerts do not automatically limit spending.

## 11. Quick quiz

1. Which GCP service creates virtual machines?
2. What is the default SSH port?
3. Which Linux command creates an empty file?
4. Does closing SSH stop the VM?

**Answers:** 1. Compute Engine; 2. TCP 22; 3. `touch`;  4. No.

## 12. Official references

- [Create a Linux VM](https://docs.cloud.google.com/compute/docs/create-linux-vm-instance)
- [SSH-in-browser](https://docs.cloud.google.com/compute/docs/connect/ssh-in-browser)
- [IAP TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
