# Lecture 04 – Regions and Availability Zones

**Course:** GCP Zero to Production  
**Instructor:** Rushi – Lead DevOps & Cloud  
**Training:** RushiInfotech

---

## 1. What is a Region?

A Region is a geographical location where Google Cloud operates its infrastructure and provides cloud services.

Google Cloud maintains multiple regions across the world.

**Examples:**

| Region Name | Region Code |
|---|---|
| Mumbai, India | `asia-south1` |
| Delhi, India | `asia-south2` |
| Iowa, USA | `us-central1` |
| London, UK | `europe-west2` |
| Singapore | `asia-southeast1` |

## 2. What is an Availability Zone?

A Zone is an isolated deployment area within a region where we can deploy cloud resources such as virtual machines.

Google Cloud officially calls these **Zones**.

Each zone is designed as a separate failure domain.

<img width="1200" height="720" alt="gcp-regions-and-zones" src="https://github.com/user-attachments/assets/b79d2654-db42-4432-a709-949a40010f62" />


**Example:** Mumbai Region (`asia-south1`) contains three zones:

- `asia-south1-a`
- `asia-south1-b`
- `asia-south1-c`

## 3. Why does Google Cloud maintain multiple regions?

- To provide services closer to customers.
- To reduce network latency.
- To support data residency requirements.
- To support disaster recovery across geographical locations.
- To provide global cloud infrastructure.

## 4. Why does Google Cloud maintain multiple zones?

- High availability.
- Fault tolerance.
- Improved application reliability.
- Reduced impact of zonal failures.
- Business continuity.

## 5. Real-time example

Consider a banking application deployed on two virtual machines in two different zones within the Mumbai region.

<img width="1200" height="720" alt="gcp-multi-zone-high-availability" src="https://github.com/user-attachments/assets/34798297-7eb3-4311-a4b1-56aae323d08a" />


If Zone A becomes unavailable, the load balancer can redirect traffic to the healthy virtual machine in Zone B.

The banking application can continue serving customers, provided its application and database architecture are also designed for high availability.

## 6. Region vs Availability Zone

| Parameter | Region | Availability Zone |
|---|---|---|
| Definition | Geographical location | Deployment area within a region |
| Example | `asia-south1` | `asia-south1-a` |
| Purpose | Geographical distribution | Workload isolation |
| Availability | Contains multiple zones | Separate failure domain |
| Failure protection | Regional resilience when using multiple regions | Zonal resilience when using multiple zones |

## 7. How to select a Region?

Before deploying an application, consider:

- Customer location.
- Network latency.
- Infrastructure pricing.
- Service availability.
- Data residency and compliance requirements.

**Example:** For an application primarily serving Indian customers, Mumbai or Delhi can be considered.

## 8. Practical demonstration

Open [Google Cloud Console](https://console.cloud.google.com/).

Navigate to:

**Compute Engine → VM instances → Create instance**

Observe the available Region and Zone options.

Select:

| Parameter | Value |
|---|---|
| Region | Mumbai (`asia-south1`) |
| Zone | `asia-south1-a` |



##  Official references

- [Google Cloud Global Locations](https://cloud.google.com/about/locations)
- [Google Cloud Regions and Zones](https://cloud.google.com/compute/docs/regions-zones)
