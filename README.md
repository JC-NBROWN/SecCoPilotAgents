# Phishing Response & Remediation — Security Copilot Agent

A custom Microsoft Security Copilot plugin that executes remediation actions for phishing emails confirmed as **true positive** by Microsoft's built-in Phishing Triage agent.

Rather than duplicating Microsoft's triage capability, this agent acts purely as a **response executor** — it takes the confirmed verdict and carries out the actions a SOC analyst would otherwise perform manually:

- Discovers all company mailboxes that received the phishing email
- Purges the email from every affected mailbox
- Blocks the sender address and domain in the Microsoft Defender Tenant Allow/Block List (TABL)
- Submits the confirmed threat sample to Microsoft for cross-tenant protection

---

## How It Works

```
Microsoft Phishing Triage Agent (built-in)
        │
        │  Confirmed TRUE POSITIVE verdict
        ▼
Phishing Response & Remediation Agent (this plugin)
        │
        ├─ FindSimilarEmailsAcrossAllMailboxes  (KQL → Defender)
        ├─ SearchEmailsInMailbox                (Graph API)
        ├─ PurgeEmailFromMailbox                (Graph API)
        ├─ BlockSenderInTenantAllowBlockList    (Graph API)
        └─ SubmitEmailThreatReport              (Graph API)
```

The agent requires explicit analyst confirmation (`ConfirmAction: CONFIRMED`) before executing any destructive actions.

---

## Files

```
PhishingTriageAndManagement/
├── agent.yaml                     # Security Copilot plugin manifest
└── openapi/
    └── remediation-api.yaml       # Microsoft Graph API OpenAPI spec
```

> **Note:** The `openapi/remediation-api.yaml` file must be hosted at a publicly accessible HTTPS URL. The `agent.yaml` references it via `OpenApiSpecUrl`. Update this value if you re-host the spec.

---

## Prerequisites

| Requirement | Detail |
|---|---|
| Microsoft Security Copilot | Active capacity units assigned |
| Microsoft Defender for Office 365 | Plan 2 — required for `EmailEvents` Advanced Hunting table |
| Microsoft Phishing Triage agent | Built-in Security Copilot plugin — must be enabled |
| Azure subscription | Required to create the Entra ID app registration |
| Global Administrator or Application Administrator | Required to grant admin consent on API permissions |

---

## Deployment Guide

### Step 1 — Create an Entra ID App Registration

This provides Security Copilot with a service identity to call Microsoft Graph across your tenant.

1. Go to [portal.azure.com](https://portal.azure.com) → **Microsoft Entra ID** → **App registrations** → **New registration**
2. Set the following:
   - **Name:** `SecCopilot-PhishingRemediation` (or your preferred name)
   - **Supported account types:** Accounts in this organizational directory only
   - **Redirect URI:** Leave blank
3. Click **Register**
4. On the app overview page, note down:
   - **Application (client) ID**
   - **Directory (tenant) ID**

---

### Step 2 — Grant API Permissions

1. In your new app → **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**
2. Search for and add each of the following:

| Permission | Purpose |
|---|---|
| `Mail.ReadWrite.All` | Search and delete emails from any mailbox |
| `ThreatSubmission.ReadWrite.All` | Submit confirmed phishing samples to Microsoft |
| `SecurityEvents.ReadWrite.All` | Manage the Tenant Allow/Block List |

3. Click **Grant admin consent for [your organisation]** → **Yes**
4. Confirm all three permissions show a green **Granted** status

---

### Step 3 — Create a Client Secret

1. In your app → **Certificates & secrets** → **New client secret**
2. Enter a description (e.g. `SecCopilot-PhishingRemediation`) and set an expiry (**24 months** recommended)
3. Click **Add**
4. **Immediately copy the secret Value** — it will not be shown again

> Store the client secret securely (e.g. Azure Key Vault or your password manager). You will need it in Step 5.

---

### Step 4 — Host the OpenAPI Spec

The `remediation-api.yaml` file must be accessible at a public HTTPS URL so Security Copilot can fetch it at upload time. The simplest options are:

**Option A — GitHub Gist**
1. Go to [gist.github.com](https://gist.github.com)
2. Create a new public gist with the contents of `openapi/remediation-api.yaml`
3. Click the **Raw** button and copy the URL

**Option B — GitHub Repository**
Push this project to a public GitHub repository. The raw URL format is:
```
https://raw.githubusercontent.com/{username}/{repo}/{branch}/PhishingTriageAndManagement/openapi/remediation-api.yaml
```

**Option C — Azure Blob Storage**
Upload `remediation-api.yaml` to a public Azure Blob Storage container and use the blob URL.

Once hosted, update `agent.yaml` line 62 with your URL:
```yaml
OpenApiSpecUrl: https://your-public-url/remediation-api.yaml
```

---

### Step 5 — Upload the Plugin to Security Copilot

1. Open [securitycopilot.microsoft.com](https://securitycopilot.microsoft.com)
2. Click the **plugin button** (puzzle piece icon) in the prompt bar
3. Scroll to the **Custom** section → click **Upload plugin**
4. Select scope:
   - **Just me** — for testing (recommended initially)
   - **Anyone in the organisation** — for production rollout
5. Select **Security Copilot plugin**
6. Upload `agent.yaml`

---

### Step 6 — Configure Authentication

After upload, Security Copilot will prompt you to complete the plugin setup. Enter the following:

| Field | Value |
|---|---|
| **Tenant ID** | Directory (tenant) ID from Step 1 |
| **Client ID** | Application (client) ID from Step 1 |
| **Client Secret** | Secret value from Step 3 |

Click **Save**. The plugin should appear as active in the Custom section.

---

### Step 7 — Enable Required Plugins

Click the plugin button and confirm the following are toggled **on**:

| Plugin | Section | Required for |
|---|---|---|
| **Microsoft Defender XDR** | Microsoft | KQL blast radius discovery |
| **Microsoft Phishing Triage** | Microsoft | Source of triage verdicts |
| **PhishingTriageAndManagement** | Custom | This plugin |

---

### Step 8 — Test the Agent

Run the Microsoft Phishing Triage agent against a known test phishing email first to get a verdict. Then invoke the remediation agent with:

```
The Microsoft Phishing Triage agent has confirmed a true positive.
Sender: attacker@evil-domain.com
Domain: evil-domain.com
Subject: Your account has been suspended
ConfirmAction: CONFIRMED
```

The agent will:
1. Discover all affected mailboxes via Defender Advanced Hunting
2. Purge the email from each mailbox
3. Block the sender address and domain in TABL
4. Submit the threat sample to Microsoft
5. Return a remediation summary with counts and any failures

---

## Dry Run Mode (Testing Without API Permissions)

The agent supports a `DryRun` mode that lets you validate the full workflow without needing the Entra ID app registration or any Graph API permissions configured.

In dry run mode the agent:
- Runs `FindSimilarEmailsAcrossAllMailboxes` against **live Defender data** (real results)
- Reports every mailbox that **would** be purged
- Lists every action that **would** execute (purge, block, threat submission)
- **Takes no action** — no emails are deleted, no senders are blocked

To use it, invoke the agent with `DryRun: true` instead of `ConfirmAction: CONFIRMED`:

```
The Microsoft Phishing Triage agent has confirmed a true positive.
Sender: attacker@evil-domain.com
Domain: evil-domain.com
Subject: Your account has been suspended
DryRun: true
```

When you are ready to go live, set up the app registration (Steps 1–3 above) and re-run with `ConfirmAction: CONFIRMED`.

---

## Promoting to Production

Once testing is complete:

1. Click the plugin button → **Custom** → gear icon on the plugin → **Edit**
2. Change the scope from **Just me** to **Anyone in the organisation**
3. Notify your SOC team that the agent is available

---

## Permissions Reference

| Permission | Type | Reason |
|---|---|---|
| `Mail.ReadWrite.All` | Application | Required to search and delete emails from all mailboxes without user context |
| `ThreatSubmission.ReadWrite.All` | Application | Required to submit confirmed phishing samples via the Graph threat submission API |
| `SecurityEvents.ReadWrite.All` | Application | Required to add entries to the Defender Tenant Allow/Block List |

> All permissions require **admin consent**. The app uses the **client credentials flow** (no user sign-in) so it can operate on all mailboxes across the tenant.

---

## Troubleshooting

| Error | Likely cause | Fix |
|---|---|---|
| `Failed to import OpenAPI spec` | `OpenApiSpecUrl` is not a valid public HTTPS URL | Host the spec file publicly and update the URL in `agent.yaml` |
| `Invalid cast from System.String to IList` | A manifest field expects a list but received a plain string | Ensure the field uses YAML list syntax (`- item`) not a block scalar |
| `Requested value was not found` | An enum field contains an unrecognised value | Remove or correct the offending field (e.g. `Category`) |
| `At least one trigger is required` | `AgentDefinitions` block has no `Triggers` | Ensure a trigger with `DefaultPeriodSeconds: 0` is present |
| Agent finds 0 affected mailboxes | Microsoft Defender XDR plugin is not enabled | Enable it in Manage Plugins |
| Purge returns 403 Forbidden | `Mail.ReadWrite.All` admin consent not granted | Re-check Step 2 and ensure admin consent is applied |
| TABL block returns 403 Forbidden | `SecurityEvents.ReadWrite.All` not granted | Re-check Step 2 and ensure admin consent is applied |
| Client secret expired | App registration secret has passed its expiry date | Create a new secret in Entra ID and update the plugin settings in Security Copilot |
