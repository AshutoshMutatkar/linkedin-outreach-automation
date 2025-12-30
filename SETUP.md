# Setup Guide

This guide walks you through setting up all required credentials and configurations for the LinkedIn Outreach Automation system.

## Table of Contents

1. [n8n Installation](#n8n-installation)
2. [Google Sheets & Gmail Setup](#google-sheets--gmail-setup)
3. [Apify Setup](#apify-setup)
4. [OpenAI Setup](#openai-setup)
5. [Apollo.io Setup](#apolloio-setup-optional)
6. [Lemlist Setup](#lemlist-setup-optional)
7. [Google Sheets Structure](#google-sheets-structure)
8. [Importing Workflows](#importing-workflows)

---

## n8n Installation

### Option A: n8n Cloud (Recommended for beginners)

1. Sign up at [n8n.io](https://n8n.io/)
2. Create a new workspace
3. You're ready to import workflows

### Option B: Self-Hosted (Docker)

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

Access n8n at `http://localhost:5678`

### Option C: Self-Hosted (npm)

```bash
npm install n8n -g
n8n start
```

---

## Google Sheets & Gmail Setup

Both Google Sheets and Gmail require OAuth2 credentials from Google Cloud Console.

### Step 1: Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click **Select a project** → **New Project**
3. Name it (e.g., "LinkedIn Automation")
4. Click **Create**

### Step 2: Enable APIs

1. Go to **APIs & Services** → **Library**
2. Search and enable:
   - **Google Sheets API**
   - **Gmail API**

### Step 3: Configure OAuth Consent Screen

1. Go to **APIs & Services** → **OAuth consent screen**
2. Select **External** (or Internal if using Google Workspace)
3. Fill in required fields:
   - App name: "LinkedIn Automation"
   - User support email: Your email
   - Developer contact: Your email
4. Click **Save and Continue**
5. Add scopes:
   - `https://www.googleapis.com/auth/spreadsheets`
   - `https://www.googleapis.com/auth/gmail.send`
6. Add your email as a test user

### Step 4: Create OAuth Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **Create Credentials** → **OAuth client ID**
3. Application type: **Web application**
4. Add Authorized redirect URI:
   - For n8n Cloud: `https://YOUR_N8N_INSTANCE.app.n8n.cloud/rest/oauth2-credential/callback`
   - For self-hosted: `http://localhost:5678/rest/oauth2-credential/callback`
5. Click **Create**
6. Download the JSON or copy **Client ID** and **Client Secret**

### Step 5: Add Credentials to n8n

#### Google Sheets:
1. In n8n, go to **Credentials** → **Add Credential**
2. Search for **Google Sheets OAuth2 API**
3. Enter your Client ID and Client Secret
4. Click **Sign in with Google** and authorize

#### Gmail:
1. Add another credential for **Gmail OAuth2 API**
2. Use the same Client ID and Client Secret
3. Authorize with the same Google account

---

## Apify Setup

Apify provides the LinkedIn scraping actors.

### Step 1: Create Account

1. Sign up at [Apify](https://apify.com/)
2. Choose the free tier to start (includes $5/month credits)

### Step 2: Get API Token

1. Go to **Settings** → **Integrations**
2. Copy your **Personal API token**

### Step 3: Subscribe to Actors

Subscribe to these actors (free tier available):
- [LinkedIn Profile Posts](https://apify.com/apimaestro/linkedin-profile-posts)
- [LinkedIn Post Reactions](https://apify.com/harvestapi/linkedin-post-reactions)
- [LinkedIn Post Comments](https://apify.com/harvestapi/linkedin-post-comments)
- [LinkedIn Profile Batch Scraper](https://apify.com/apimaestro/linkedin-profile-batch-scraper-no-cookies-required)

### Step 4: Update Workflows

In each workflow, find the HTTP Request nodes that call Apify and replace:
```
YOUR_APIFY_API_TOKEN
```
with your actual API token.

---

## OpenAI Setup

Required for Workflows 4 and 5 (AI-powered features).

### Step 1: Create Account

1. Sign up at [OpenAI Platform](https://platform.openai.com/)
2. Add billing information (pay-as-you-go)

### Step 2: Get API Key

1. Go to **API Keys**
2. Click **Create new secret key**
3. Copy the key (you won't see it again)

### Step 3: Add to n8n

1. In n8n, go to **Credentials** → **Add Credential**
2. Search for **OpenAI API**
3. Paste your API key
4. Save

---

## Apollo.io Setup (Optional)

Used for email enrichment when LinkedIn doesn't provide email.

### Step 1: Create Account

1. Sign up at [Apollo.io](https://www.apollo.io/)
2. Free tier includes 50 email credits/month

### Step 2: Get API Key

1. Go to **Settings** → **Integrations** → **API**
2. Generate an API key

### Step 3: Update Workflow

In Workflow 4, find the Apollo enrichment node and add your API key.

---

## Lemlist Setup (Optional)

Used for multi-step email campaigns in Workflow 5.

### Step 1: Create Account

1. Sign up at [Lemlist](https://www.lemlist.com/)
2. Create your email campaigns

### Step 2: Get API Key

1. Go to **Settings** → **Integrations**
2. Copy your API key

### Step 3: Get Campaign IDs

1. Open each campaign in Lemlist
2. Copy the campaign ID from the URL
3. Update the `Config` node in Workflow 5 with your campaign IDs

### Step 4: Add to n8n

1. In n8n, add a credential for **Lemlist API** or use HTTP Basic Auth
2. Username: Leave empty
3. Password: Your API key

---

## Google Sheets Structure

Create a new Google Sheet and add these tabs:

### Tab: RawEngagementData
| Column | Type | Description |
|--------|------|-------------|
| batch_id | String | Unique batch identifier |
| collected_at | DateTime | When data was collected |
| account_name | String | Source profile name |
| account_type | String | Profile type (founder, etc.) |
| linkedin_url | String | Profile URL |
| profile_id | String | LinkedIn username |
| raw_json | JSON | Raw scraped data |
| posts_count | Number | Number of posts |
| likes_count | Number | Total likes collected |
| comments_count | Number | Total comments collected |
| processed | Boolean | Processing status |
| processed_at | DateTime | When processed |
| leads_extracted | Number | Leads extracted count |

### Tab: ProcessedLeads
| Column | Type | Description |
|--------|------|-------------|
| lead_id | String | Unique lead identifier |
| batch_id | String | Source batch |
| full_name | String | Lead's full name |
| first_name | String | First name |
| last_name | String | Last name |
| email | String | Email address |
| company | String | Current company |
| job_title | String | Current role |
| location | String | Location |
| country | String | Country |
| profile_url | String | LinkedIn URL |
| headline | String | LinkedIn headline |
| follower_count | Number | Followers |
| connection_count | Number | Connections |
| is_open_to_work | Boolean | Open to work status |
| engagement_type | String | like/comment |
| source_account | String | Which profile they engaged with |
| post_url | String | Post URL |
| enrichment_status | String | success/failed |
| enrichment_source | String | Data source |
| processed_at | DateTime | When processed |

### Tab: OutreachLog
| Column | Type | Description |
|--------|------|-------------|
| lead_id | String | Lead identifier |
| full_name | String | Lead name |
| profile_url | String | LinkedIn URL |
| email | String | Email address |
| linkedin_dm_status | String | pending_manual/sent |
| linkedin_dm_sent_at | DateTime | DM sent timestamp |
| linkedin_message_used | String | Message content |
| email_status | String | sent/no_email |
| email_sent_at | DateTime | Email sent timestamp |
| email_message_used | String | Email content |
| workflow_used | String | Which workflow |
| created_at | DateTime | Log creation time |

### Tab: LinkedIn_Manual_Queue
| Column | Type | Description |
|--------|------|-------------|
| lead_id | String | Lead identifier |
| full_name | String | Lead name |
| profile_url | String | LinkedIn URL |
| linkedin_message | String | Message to send |
| dm_sent | Boolean | Manual tracking |
| dm_sent_at | DateTime | When sent |
| created_at | DateTime | Queue time |

### Tab: ClientList
| Column | Type | Description |
|--------|------|-------------|
| client_email | String | Client email to exclude |
| client_name | String | Client name |
| added_at | DateTime | When added |

---

## Importing Workflows

### Step 1: Import in Order

Import workflows in numerical order:
1. `01_data_collector.json`
2. `02_lead_enrichment.json`
3. `03_outreach_messaging.json`
4. `04_posts_to_leads_with_ai.json` (optional)
5. `05_ai_personalization_lemlist.json` (optional)

### Step 2: Update Credentials

After importing, each workflow will show credential errors. Click on each node with an error and:
1. Select your configured credential from the dropdown
2. Save the node

### Step 3: Update Google Sheet IDs

In each workflow, find the Google Sheets nodes and update:
- **Document ID**: Your Google Sheet ID (from the URL)
- **Sheet Name**: Match the tab names above

### Step 4: Test Individual Workflows

1. Start with Workflow 1
2. Click **Execute Workflow**
3. Check Google Sheets for data
4. Proceed to next workflow

### Step 5: Activate Scheduled Workflows

Once tested, toggle workflows to **Active** for automatic execution.

---

## Next Steps

- Read [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues
- Customize email templates in the workflows
- Add more target profiles to monitor
- Set up Lemlist campaigns for advanced sequences

---

**Need help?** Open an issue on GitHub!
