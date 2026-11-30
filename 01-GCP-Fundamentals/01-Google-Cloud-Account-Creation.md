# Lecture 01 – Google Cloud Account Creation

**Course:** Google Cloud Administrator – Beginner to Advanced  
**Phase:** 01 – Google Cloud Fundamentals  
**Instructor:** Rushi (Lead DevOps & Cloud)  
**Training:** RushiInfotech

---

## 1. Prerequisites

- A Google (Gmail) account.
- A valid payment method supported by Google Cloud, if requested.
- Mobile number and identity verification details, if required.
- A web browser and internet connection.

> **Note:** The instructor uses `rushiinfotechlabs@gmail.com` for this demonstration. Students must use their own Google account and payment details. Never share passwords, OTPs, card details or identity documents in GitHub or recorded videos.

## 2. Create a Google Cloud Account

1. Open [https://cloud.google.com/free](https://cloud.google.com/free).
2. Click **Get started for free** (or the equivalent free-trial signup button).
3. Sign in using your Google account.

   | Field | Instructor demonstration |
   | --- | --- |
   | Email | `rushiinfotechlabs@gmail.com` |
   | Country | India (if this is your actual billing country) |
   | Purpose | Google Cloud learning and training |

4. Select your country and accept the applicable terms after reviewing them.
5. Complete the account and payments profile information requested on the screen.
6. Choose the correct account type: **Individual** for personal learning, or **Business/Organization** for a genuine business account.
7. Enter your actual billing name and address and add a supported payment method if prompted.
8. Complete payment and identity verification as requested.
9. Review the signup summary. If eligible, select the option to start the **Free Trial**.
10. Open the [Google Cloud Console](https://console.cloud.google.com/).

> **India:** If your billing address is in India, complete Google's mandatory identity verification within 30 days of creating a new billing account, following the prompts in Billing → Overview. Complete it sooner if prompted during signup. Keep this portion of the demonstration off-screen.

### Google Cloud Free Trial

| Feature | Details |
| --- | --- |
| Welcome credit | Approximately ₹27,900 (official offer: USD 300) for eligible new customers |
| Validity | 90 days, or until the credit is exhausted, whichever comes first |
| Free Tier | Selected services within specified usage limits |
| Paid upgrade | Manual upgrade; paid usage can incur charges beyond applicable credits and free limits |

A temporary bank authorization may appear during payment verification. Check whether it is a pending hold or a settled charge. If the trial is unavailable, check your eligibility rather than assuming a paid account includes free credits. Do not upgrade to a paid account just to complete this lecture.

### Payment Methods – India

| Payment method | Approximate initial amount |
| --- | --- |
| Credit Card | ₹0–₹93 (temporary hold) |
| Debit Card | ₹0–₹93 (temporary hold, if supported) |
| PhonePe / Google Pay (UPI) | ₹500–₹1,000 (prepayment, if eligible) |

> **Note:** Card holds are temporary; UPI prepayments apply to eligible accounts and may not be available for individual Free Trial signup. Amounts are indicative; check the payment screen before approving.

> [!WARNING]
> The Free Trial does not automatically convert to a paid account. Do not manually upgrade just to complete this lecture. After upgrading, charges can accrue for usage outside applicable credits and free limits. A budget alert or an AutoPay limit does not cap total cloud usage charges.

## 3. Explore the Google Cloud Console

Google Cloud Console → Navigation menu (☰)

| Service | Purpose |
| --- | --- |
| IAM & Admin | Manage identity, permissions and projects |
| Billing | Track usage costs, credits and budgets |
| Compute Engine | Manage virtual machines |
| VPC network | Manage cloud networking |
| Cloud Storage | Store objects and files |
| Cloud Shell | Run Google Cloud CLI commands |

## 4. Verify the Billing Account

Google Cloud Console → Billing → Manage billing accounts → Select your billing account

- Check the account status and whether it is a Free Trial or paid account.
- If eligible for the trial, review the available credits and expiry date in the billing overview or credits page.
- Complete any outstanding verification prompts.
- Do not create another billing account if an appropriate one already exists.

## 5. Create Your First Google Cloud Project

Google Cloud Console → Project selector (top bar) → New Project

| Field | Example value |
| --- | --- |
| Project name | `rushiinfotech-labs` |
| Project ID | `rushiinfotech-labs-2026` (example only; must be globally unique) |
| Organization / Location | No organization, if available for your personal account |

1. Enter the project name and review the generated project ID.
2. Select **No organization** if available for personal learning; otherwise select your authorized organization or folder.
3. Click **Create**.
4. Open the project selector and select the new project.

> Students must use a unique project ID. If the example is unavailable, accept the generated ID. The project ID cannot be changed after creation.

### Verify Project Billing

Google Cloud Console → Billing → Select the new project → Verify linked billing account

If billing is not linked, use the available **Link a billing account** or **Enable billing** action and choose the intended existing billing account. Verify that it is the correct trial or authorized paid account before continuing.

## 6. Configure a Billing Budget and Alerts

Google Cloud Console → Billing → Select billing account → Budgets & alerts → Create budget

Use the following example for a low-cost training environment:

| Setting | Example |
| --- | --- |
| Budget name | `rushiinfotech-monthly-budget` |
| Scope | All projects linked to this training billing account |
| Time period | Monthly |
| Target amount | ₹500 (if billed in INR; otherwise choose a suitable amount in your billing currency) |
| Thresholds | 50%, 90%, 100% of actual spend |
| Notifications | Enable email notifications for billing administrators and users, as appropriate |

1. Select the scope and monthly budget amount.
2. Add the alert thresholds.
3. Review how credits are treated in the budget; exclude promotional credits if you want alerts based on usage costs before those credits.
4. Save the budget and verify it appears in **Budgets & alerts**.

> [!WARNING]
> An alerts-only budget does **not** stop services or guarantee a spending limit. Cost reporting and alerts can be delayed. Monitor billing regularly and delete unused resources. Some services support separate spend-cap budgets, but these are not universal or instantaneous.

## 7. Secure Your Google Account

Google Account → Security → 2-Step Verification

- Enable 2-Step Verification and configure recovery options.
- Never share login credentials or create service account keys unnecessarily.
- Do not expose SSH, RDP, Jenkins or Docker management ports to the public internet.
- Use restricted access and minimum permissions when creating resources in later lectures.

## 8. Activate Cloud Shell

Google Cloud Console → Select your training project → Activate Cloud Shell (top-right terminal icon)

Authorize Cloud Shell when prompted. Run the following read-only commands:

```bash
gcloud auth list
```

```bash
gcloud projects list
```

```bash
gcloud config list
```

If necessary, set the active project using your actual project ID:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Verify the selected project:

```bash
gcloud config get-value project
```

Expected result: your own training project ID. These commands do not deploy virtual machines, disks or databases into your project.

## 9. Verify Your Environment

- [ ] Google Cloud signup completed.
- [ ] Billing account type and status verified.
- [ ] Identity verification completed, if required.
- [ ] Training project created and selected.
- [ ] Correct billing account linked, if needed.
- [ ] Monthly budget and email alerts configured.
- [ ] Google account secured with 2-Step Verification.
- [ ] Cloud Shell opened and active project verified.

**End of lab:** Keep the empty training project for subsequent lectures. Check Billing → Reports for unexpected usage. No VM, disk, static IP, database or other billable workload needs to be created in this lecture.

## 10. Student Assignment

Create your own Google Cloud training project, verify billing, configure a budget and run the Cloud Shell verification commands. Keep a screenshot of the project dashboard with sensitive information hidden. Do not share payment information, identity documents or credentials.

## 11. Next Lecture

**Lecture 02 – Google Cloud Console Overview and Resource Hierarchy**

- Organization, folders, projects and resources.
- Project name, project ID and project number.
- Introduction to APIs and services.

## Official References

- [Google Cloud Free Trial and Free Tier](https://cloud.google.com/free)
- [Free Trial FAQs](https://cloud.google.com/signup-faqs)
- [Free Trial payment authorization details](https://docs.cloud.google.com/free/docs/free-cloud-features)
- [UPI payments in India](https://docs.cloud.google.com/billing/docs/resources/upi-payment-india)
- [Payment methods and prepayment requirements](https://docs.cloud.google.com/billing/docs/how-to/payment-methods)
- [Create a Cloud Billing account and India identity verification](https://docs.cloud.google.com/billing/docs/how-to/create-billing-account)
- [Create projects](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)
- [Manage project billing](https://docs.cloud.google.com/billing/docs/how-to/modify-project)
- [Create budgets and alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets)
- [Launch Cloud Shell](https://docs.cloud.google.com/shell/docs/launching-cloud-shell)
- [Google Account security](https://myaccount.google.com/security)



---

**RushiInfotech | Google Cloud Administrator Training**
