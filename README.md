# Access Hub 3R

**Review · Renew · Revoke**

A single-file IAM recertification platform for SailPoint IdentityNow and Okta Identity Governance. Load CSV exports, review 1,000+ identities, certify, revoke, or escalate access with bulk actions and filters. Save progress as JSON, export structured PDF audit reports by action. No backend, no install.

---

## Overview

Access Hub 3R is a self-contained HTML tool for running access recertification campaigns. Open the file in any modern browser, load your CSV export, work through decisions, and export a PDF audit report — everything runs client-side with no server, no build step, and no dependencies to install.

The platform covers two identity providers under a single tabbed interface:

- **SailPoint IdentityNow** — service account recertification
- **Okta Identity Governance** — user application access reviews

---

## Getting Started

1. Download `access-hub-3r.html`
2. Open it in Chrome, Firefox, Edge, or Safari
3. Click the tool you want — **SailPoint** or **Okta**
4. Drop your CSV file onto the upload zone or click to browse
5. Make decisions, export your PDF

An internet connection is required on first load to pull dependencies from CDN. After that the page works offline.

---

## Sample Datasets

Six sample CSV files are included in the repository — three per tool — each containing 1,000 rows of realistic synthetic data.

### SailPoint

| File | Departments |
|------|-------------|
| `dataset_1_finance_infra.csv` | Finance, Infrastructure, Compliance, Legal Tech, HR |
| `dataset_2_platform_devops.csv` | DevOps, SRE, Cloud Platform, App Dev, ML |
| `dataset_3_security_data.csv` | Security, Data Engineering, IAM, Compliance |

### Okta

| File | Applications |
|------|--------------|
| `okta_dataset_1_saas_apps.csv` | Salesforce, Workday, M365, ServiceNow, Slack, Concur, NetSuite |
| `okta_dataset_2_dev_eng_tools.csv` | GitHub Enterprise, AWS SSO, GCP, Azure, Vault, K8s, Datadog, Snyk |
| `okta_dataset_3_internal_admin.csv` | Okta Admin, CrowdStrike, Rippling, Duo, 1Password, Jamf, Proofpoint |

---

## CSV Format

### SailPoint — Service Account Fields

| Column | Description |
|--------|-------------|
| `id` | Account ID (e.g. `SA-0001`) |
| `account_name` | Service account name |
| `display_name` | Human-readable name |
| `owner_email` | Owner email address |
| `owner_name` | Owner display name |
| `department` | Owning department |
| `environment` | Production / Non-Production / All / Staging / DR |
| `last_certified` | Date of last certification |
| `last_login` | Date of last login |
| `status` | Active / Dormant / Disabled |
| `risk_score` | Integer 1–100 |
| `risk_level` | Critical / High / Medium / Low |
| `entitlements` | Pipe-delimited entitlement records, `;;` separated — `name\|type\|source\|Y\|N` |
| `certification_history` | `;;` separated history entries |

### Okta — User Application Access Fields

| Column | Description |
|--------|-------------|
| `user_id` | Okta user ID (`00u...`) |
| `login` | User login / email |
| `display_name` | Full name |
| `user_type` | Employee / Contractor / ServiceAccount / Guest |
| `status` | ACTIVE / SUSPENDED / DEPROVISIONED / LOCKED_OUT / PASSWORD_EXPIRED / STAGED / RECOVERY |
| `department` | Department |
| `title` | Job title |
| `manager_email` | Manager email |
| `app_id` | Okta application ID |
| `app_name` | Application internal name |
| `app_label` | Application display name |
| `app_roles` | Role within the application |
| `assignment_type` | USER (direct) or GROUP (inherited) |
| `assigned_via_group` | Group name if group assignment |
| `risk_level` | CRITICAL / HIGH / MEDIUM / LOW |
| `risk_score` | Integer 1–100 |
| `is_privileged` | Y / N |
| `mfa_enrolled` | Y / N |
| `days_since_login` | Integer days idle |
| `last_login` | Date of last login |
| `last_certified` | Date of last certification |
| `certification_history` | `;;` separated, each entry `date\|status\|reviewer` |

---

## Features

### Review Interface

- **50 accounts per page** with full pagination
- **Search** across account name, login, display name, department, owner, and ID
- **Filters** — Risk level, Status, Decision state (Pending / Certified / Revoked / Escalated)
- **User Type filter** (Okta only) — Employee, Contractor, ServiceAccount, Guest
- **Detail panel** — click any row to see full entitlements, cert history, profile attributes, and metadata
- **Security indicators bar** (Okta only) — live counts of privileged without MFA, stale access, non-active users
- **Decision badges** on every card update in real time

### Decisions

Each account or assignment receives one of four decisions:

| Decision | Meaning |
|----------|---------|
| **Certify** | Access confirmed — user retains access |
| **Revoke** | Access removed — user loses access |
| **Escalate** | Flagged for further review by a manager or security team |
| **Pending** | No decision recorded yet |

### Bulk Actions

Apply a decision to all accounts matching the current filter set in one click. A **Clear** option resets decisions for the filtered set. Page resets automatically after bulk actions.

### Progress Tracking

A campaign progress bar at the top tracks completion percentage across all accounts. The submit button enables only when every account has a decision.

### Save and Resume

At any point during review, click **Save JSON** to export the current session — all account data plus every decision made so far — as a `.json` file. Load that file on the upload screen to resume exactly where you left off, including partial decisions.

### PDF Audit Report

Export a structured PDF report at any time. The report is generated entirely in the browser using pdfmake and requires no server.

**Report structure:**

| Section | Contents |
|---------|----------|
| Cover | Campaign metadata, stat boxes (Total / Certified / Revoked / Escalated / Pending / Completion %), risk distribution, progress bar |
| Certified | Full table of all certified accounts/assignments |
| Revoked | Full table of all revoked accounts with entitlement count |
| Escalated | Reason breakdown summary + full table with escalation reason per row |
| Pending | Full table of any undecided accounts |
| Security Finding *(Okta only)* | All privileged users without MFA enrolled |

Each section opens on a new page with a coloured header bar. Risk values are colour-coded in the tables. Every page carries a confidential footer with page numbers.

---

## Architecture

The entire application is a single HTML file. No build process, no npm, no server.

| Layer | Technology |
|-------|-----------|
| UI framework | React 18 (UMD, loaded from CDN) |
| JSX transpilation | Babel Standalone 7.23 |
| CSV parsing | PapaParse 5.4 |
| PDF generation | pdfmake 0.2.7 |
| State management | React hooks only |
| Persistence | Browser `FileReader` + `Blob` download |

### File Structure

```
access-hub-3r.html          Single-file application
dataset_1_finance_infra.csv          SailPoint sample — Finance & Infrastructure
dataset_2_platform_devops.csv        SailPoint sample — DevOps & Platform
dataset_3_security_data.csv          SailPoint sample — Security & IAM
okta_dataset_1_saas_apps.csv         Okta sample — SaaS Applications
okta_dataset_2_dev_eng_tools.csv     Okta sample — Dev & Engineering Tools
okta_dataset_3_internal_admin.csv    Okta sample — Internal & Admin Systems
README.md
```

### Component Structure

```
AccessHub               Tab shell — landing page and navigation
├── SPApp               SailPoint review engine
│   ├── SP_UploadScreen     CSV / JSON upload
│   ├── SP_parseCSV         CSV parser
│   ├── SP_exportPDF        pdfmake PDF engine
│   └── SP_exportProgressJSON / SP_parseProgressJSON
└── OktaApp             Okta review engine
    ├── OK_UploadScreen     CSV / JSON upload
    ├── OK_parseCSV         CSV parser
    ├── OK_exportPDF        pdfmake PDF engine
    └── OK_exportProgressJSON / OK_parseProgressJSON
```

---

## Security and Privacy

All processing happens entirely in the browser. No data is sent to any server. CSV files, decisions, and exported PDFs never leave the user's machine. The only external requests are the initial CDN loads for React, Babel, PapaParse, and pdfmake.

---

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome 90+ | Full |
| Firefox 88+ | Full |
| Edge 90+ | Full |
| Safari 14+ | Full |

---

## License

MIT
