# LinkedIn Outreach Automation System

An end-to-end n8n workflow system that transforms LinkedIn engagement into qualified leads with AI-powered personalization and multi-channel outreach.

![n8n](https://img.shields.io/badge/n8n-workflow%20automation-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-production--ready-green)

## Overview

This repository contains a complete lead generation pipeline that:

1. **Monitors** LinkedIn profiles for post engagement (likes, comments)
2. **Extracts** unique leads from engagement data
3. **Enriches** profiles with detailed professional information
4. **Qualifies** leads using AI-powered pain point classification
5. **Personalizes** outreach with GPT-generated email sequences
6. **Executes** multi-channel campaigns via email and LinkedIn DMs

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Data Collector │───▶│ Lead Enrichment │───▶│    Outreach     │
│   (Workflow 1)  │    │   (Workflow 2)  │    │  (Workflow 3)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                      │
                       ┌──────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Advanced Pipeline (Optional)                  │
├─────────────────────────────┬───────────────────────────────────┤
│  Posts to Leads + AI        │  AI Personalization + Lemlist     │
│  (Workflow 4)               │  (Workflow 5)                     │
│  • Pain point classification│  • GPT email personalization      │
│  • Apollo enrichment        │  • Campaign routing               │
└─────────────────────────────┴───────────────────────────────────┘
```

## Workflows

| File | Name | Description |
|------|------|-------------|
| `01_data_collector.json` | Data Collector | Scrapes posts, likes, and comments from target LinkedIn profiles on a 6-hour schedule |
| `02_lead_enrichment.json` | Lead Enrichment | Processes raw engagement data, deduplicates leads, and enriches profiles via batch API |
| `03_outreach_messaging.json` | Outreach & Messaging | Filters leads, generates personalized messages, sends emails via Gmail, queues LinkedIn DMs |
| `04_posts_to_leads_with_ai.json` | Posts to Leads + AI | Advanced pipeline with Apollo enrichment and OpenAI pain point classification |
| `05_ai_personalization_lemlist.json` | AI Personalization | GPT-4o email personalization with Lemlist campaign integration |

## Technical Highlights

### Async API Orchestration
- Polling pattern for long-running scraping jobs
- Configurable wait times between API calls
- Graceful handling of rate limits

### Data Processing at Scale
- Batch processing with 500-lead chunks
- Profile URL normalization and deduplication
- Cross-workflow data consistency via Google Sheets

### AI Integration
- Pain point classification for lead scoring
- Dynamic email personalization with GPT-4o-mini
- Campaign routing based on AI analysis

### Multi-Channel Outreach
- Automated Gmail sending for leads with emails
- LinkedIn DM queue for manual follow-up
- Client exclusion to prevent duplicate outreach

## Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- API accounts for:
  - [Apify](https://apify.com/) - LinkedIn scraping
  - [Google Cloud](https://console.cloud.google.com/) - Sheets API + Gmail API
  - [OpenAI](https://platform.openai.com/) - GPT-4o-mini (for AI workflows)
  - [Apollo.io](https://www.apollo.io/) - Email enrichment (optional)
  - [Lemlist](https://www.lemlist.com/) - Email campaigns (optional)

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/linkedin-outreach-automation.git
cd linkedin-outreach-automation
```

### 2. Import Workflows to n8n

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Import each workflow from the `workflows/` folder in order (01 → 05)

### 3. Configure Credentials

See [docs/SETUP.md](docs/SETUP.md) for detailed credential setup instructions.

### 4. Set Up Google Sheets

Create a Google Sheet with the following tabs:
- `RawEngagementData` - Raw scraped data from Workflow 1
- `ProcessedLeads` - Enriched lead data from Workflow 2
- `OutreachLog` - Track all outreach activities
- `LinkedIn_Manual_Queue` - Queue for manual LinkedIn DMs
- `ClientList` - Existing clients to exclude

### 5. Configure Target Profiles

Edit the `LinkedIn Accounts Config` node in Workflow 1 to add your target profiles:

```javascript
return [
  {
    json: {
      type: "founder",
      name: "Target Person Name",
      linkedinUrl: "https://www.linkedin.com/in/username/",
      profileId: "username"
    }
  }
];
```

### 6. Activate Workflows

1. Start with Workflow 1 (Data Collector)
2. After data populates, activate Workflow 2 (Enrichment)
3. Finally, activate Workflow 3 (Outreach)

## Project Structure

```
linkedin-outreach-automation/
├── README.md
├── LICENSE
├── .gitignore
├── workflows/
│   ├── 01_data_collector.json
│   ├── 02_lead_enrichment.json
│   ├── 03_outreach_messaging.json
│   ├── 04_posts_to_leads_with_ai.json
│   └── 05_ai_personalization_lemlist.json
├── docs/
│   ├── SETUP.md
│   ├── CREDENTIALS.md
│   └── TROUBLESHOOTING.md
└── assets/
    └── architecture.png
```

## Configuration

### Environment Variables (Optional)

If using n8n with environment variables:

```env
APIFY_API_TOKEN=your_apify_token
OPENAI_API_KEY=your_openai_key
APOLLO_API_KEY=your_apollo_key
LEMLIST_API_KEY=your_lemlist_key
```

### Workflow Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Schedule Interval | 6 hours | How often to scrape new engagement |
| Batch Size | 500 | Leads per API batch call |
| Wait Time (Posts) | 60s | Delay for post scraper completion |
| Wait Time (Profiles) | 300s | Delay for profile enrichment |
| Max Reactions | 1000 | Maximum likes to scrape per post |

## Customization

### Adding More Target Profiles

Edit the `Profile URLs` or `LinkedIn Accounts Config` node to add more profiles to monitor.

### Changing Email Templates

Modify the `Generate Personalized Messages` node in Workflow 3 to customize your outreach templates.

### Adjusting AI Prompts

The AI classification prompts in Workflows 4 and 5 can be customized in their respective `AI Agent` nodes.

## Troubleshooting

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for common issues and solutions.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This tool is designed for legitimate lead generation and outreach purposes. Please ensure your usage complies with:
- LinkedIn's Terms of Service
- GDPR and other applicable privacy regulations
- CAN-SPAM Act and email marketing laws
- Local laws regarding automated outreach

Use responsibly and respect people's privacy.

## Acknowledgments

- [n8n](https://n8n.io/) - Workflow automation platform
- [Apify](https://apify.com/) - Web scraping infrastructure
- [OpenAI](https://openai.com/) - AI language models

---

**Questions?** Open an issue or reach out!
