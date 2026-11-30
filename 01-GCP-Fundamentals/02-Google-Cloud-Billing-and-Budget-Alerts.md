# Lecture 03 – Google Cloud Billing and Budget Alerts

**Course:** GCP Zero to Production  
**Section:** 01 – GCP Fundamentals  
**Instructor:** Rushi (Lead DevOps & Cloud)  
**Training:** RushiInfotech

---

## 1. What is a Billing Budget?

A billing budget is a spending target used to monitor Google Cloud costs during a selected period.

A budget alert sends an email when actual or estimated costs cross a configured threshold.

> **Important:** An alerts-only budget is not a spending limit. Resources can continue running and generating charges even after the budget is exceeded. Billing data and notifications can be delayed.

## 2. How do Billing Alerts Work?


<img width="1448" height="1086" alt="google-cloud-billing-alerts" src="https://github.com/user-attachments/assets/dcafb17e-1350-4800-a431-d96605ca89b8" />
<img width="1485" height="742" alt="image" src="https://github.com/user-attachments/assets/e9769c20-57ea-4130-a90e-c52700a4ee2b" />



> Budget alerts notify you about costs; they do not automatically stop resources or charges.

## 3. Lab Configuration

| Parameter | Value |
| --- | --- |
| Budget name | `rushiinfotech-monthly-budget` |
| Budget type | Alerts only |
| Time range | Monthly |
| Projects | All projects linked to the billing account |
| Services | All services |
| Target amount | ₹500 (for an INR billing account) |
| Alert recipient | Billing admins and users |

## 4. Practical: Create a Budget Alert

### Step 1: Open Cloud Billing

1. Sign in to [Google Cloud Console](https://console.cloud.google.com/).
2. Open **Navigation menu → Billing**.
3. Select your billing account.
4. Under **Cost management**, click **Budgets & alerts**.
5. Click **Create budget**.

### Step 2: Define the Budget

1. Select **Alerts only**, if a budget type selection is displayed.
2. Enter the name `rushiinfotech-monthly-budget`.
3. Click **Next**.

### Step 3: Configure the Scope

1. Set the time range to **Monthly**.
2. Select all projects and services (requires appropriate billing account permissions).
3. Under **Savings**, clear the **Promotions** checkbox if you want to track costs before Free Trial promotional credits are applied. Keep other savings settings as required.
4. Click **Next**.

### Step 4: Set the Budget Amount

1. Select **Specified amount**.
2. Enter **500** if the billing currency is INR.
3. Click **Next**.

### Step 5: Configure Alert Thresholds

| Threshold | Amount | Trigger on |
| --- | ---: | --- |
| 50% | ₹250 | Actual spend |
| 90% | ₹450 | Actual spend |
| 100% | ₹500 | Actual spend |
| 100% (optional) | ₹500 | Forecasted spend |

- **Actual spend:** Costs already recorded during the budget period.
- **Forecasted spend:** Estimated costs by the end of the budget period.

### Step 6: Configure Email Notifications

1. Enable **Email alerts to billing admins and users**.
2. Confirm your lab account has an eligible billing role. For a different email recipient, link a Cloud Monitoring email notification channel.
3. Click **Finish**.

### Step 7: Verify the Budget

Go to **Billing → Budgets & alerts** and verify the budget name, amount, scope and thresholds. Open **Billing → Reports** to review costs by project or service.

No virtual machines or paid resources are required for this lab. Do not create resources just to trigger an alert.

## 5. Best Practices

- Configure budget alerts before creating cloud resources.
- Review billing reports regularly, including network data transfer charges.
- Delete unused lab resources, disks, snapshots and reserved IP addresses when no longer needed.
- Restrict public access to administrative ports.
- Never assume that an alert will stop billing automatically.

## 6. Student Assignment

Create a monthly budget of ₹500 (or a suitable amount in your billing currency), configure 50%, 90% and 100% actual-spend alerts, and verify your settings.

## 7. Quiz

1. Does an alerts-only budget automatically stop resources? **No.**
2. What is the 50% alert amount for a ₹500 budget? **₹250.**
3. Can a budget monitor multiple projects? **Yes, with suitable billing permissions.**
4. What does forecasted spend mean? **Estimated cost by the end of the budget period.**
5. Are billing alerts guaranteed to arrive immediately? **No.**

## 8. Official Reference

- [Create and manage Cloud Billing budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)

---

**Next Lecture:** Google Cloud Global Infrastructure
