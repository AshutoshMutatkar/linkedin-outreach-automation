# Architecture Overview

## System Flow Diagram

```
                                    LINKEDIN OUTREACH AUTOMATION SYSTEM
                                    ===================================

┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    DATA COLLECTION LAYER                                 │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │   LinkedIn   │    │    Apify     │    │    Posts     │    │  Reactions   │          │
│  │   Profiles   │───▶│   Scrapers   │───▶│   + Stats    │───▶│  + Comments  │          │
│  └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘          │
│                                                                      │                  │
│                                          ┌───────────────────────────┘                  │
│                                          ▼                                              │
│                                 ┌──────────────────┐                                    │
│                                 │  Google Sheets   │                                    │
│                                 │ RawEngagementData│                                    │
│                                 └──────────────────┘                                    │
└─────────────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                   ENRICHMENT LAYER                                       │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │  Parse Raw   │    │   Dedupe     │    │   Profile    │    │   Apollo     │          │
│  │    Data      │───▶│   Leads      │───▶│  Enrichment  │───▶│  (Fallback)  │          │
│  └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘          │
│                                                                      │                  │
│                                          ┌───────────────────────────┘                  │
│                                          ▼                                              │
│                                 ┌──────────────────┐                                    │
│                                 │  Google Sheets   │                                    │
│                                 │  ProcessedLeads  │                                    │
│                                 └──────────────────┘                                    │
└─────────────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                  AI QUALIFICATION LAYER                                  │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                              │
│  │    OpenAI    │    │  Pain Point  │    │   Campaign   │                              │
│  │   GPT-4o     │───▶│Classification│───▶│   Routing    │                              │
│  └──────────────┘    └──────────────┘    └──────────────┘                              │
│                                                 │                                       │
│                      ┌──────────────────────────┼──────────────────────────┐            │
│                      ▼                          ▼                          ▼            │
│             ┌──────────────┐           ┌──────────────┐           ┌──────────────┐     │
│             │   Agency     │           │   Creative   │           │   General    │     │
│             │   Scaling    │           │   Fatigue    │           │   Outreach   │     │
│             └──────────────┘           └──────────────┘           └──────────────┘     │
└─────────────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    OUTREACH LAYER                                        │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │  Filter &    │    │  Personalize │    │    Multi-    │    │    Track     │          │
│  │   Exclude    │───▶│   Messages   │───▶│   Channel    │───▶│   Results    │          │
│  └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘          │
│                                                 │                                       │
│                      ┌──────────────────────────┼──────────────────────────┐            │
│                      ▼                          ▼                          ▼            │
│             ┌──────────────┐           ┌──────────────┐           ┌──────────────┐     │
│             │    Gmail     │           │  LinkedIn    │           │   Lemlist    │     │
│             │   (Auto)     │           │  DM (Manual) │           │  Campaigns   │     │
│             └──────────────┘           └──────────────┘           └──────────────┘     │
│                      │                          │                          │            │
│                      └──────────────────────────┼──────────────────────────┘            │
│                                                 ▼                                       │
│                                        ┌──────────────┐                                 │
│                                        │ OutreachLog  │                                 │
│                                        └──────────────┘                                 │
└─────────────────────────────────────────────────────────────────────────────────────────┘


                                    DATA FLOW SUMMARY
                                    =================

  LinkedIn Profiles ──▶ Apify Scrapers ──▶ Raw Data ──▶ Enrichment ──▶ AI Scoring ──▶ Outreach


                                    TECHNOLOGY STACK
                                    ================

  ┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
  │   n8n       │   Apify     │   OpenAI    │   Google    │   Lemlist   │
  │ Workflow    │  Scraping   │  AI/LLM     │  Sheets     │  Email      │
  │ Automation  │  Platform   │  Analysis   │  Database   │  Campaigns  │
  └─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

## Workflow Dependencies

```
Workflow 1 (Data Collector)
     │
     ▼
Workflow 2 (Lead Enrichment)
     │
     ├──────────────────────────┐
     ▼                          ▼
Workflow 3                 Workflow 4
(Basic Outreach)          (AI Pipeline)
                               │
                               ▼
                          Workflow 5
                       (AI Personalization)
```

## Data Schema

### Lead Object

```json
{
  "lead_id": "LEAD-1234567890-abc123",
  "batch_id": "batch_1234567890_xyz",
  "full_name": "John Smith",
  "first_name": "John",
  "last_name": "Smith",
  "email": "john@company.com",
  "company": "Acme Corp",
  "job_title": "Marketing Director",
  "location": "San Francisco, CA",
  "country": "United States",
  "profile_url": "https://linkedin.com/in/johnsmith",
  "headline": "Marketing Director at Acme Corp",
  "follower_count": 5000,
  "connection_count": 500,
  "is_open_to_work": false,
  "engagement_type": "like",
  "source_account": "Your Profile",
  "post_url": "https://linkedin.com/posts/...",
  "pain_point": "agency_scaling",
  "enrichment_status": "success",
  "enrichment_source": "apify_batch",
  "processed_at": "2024-01-15T10:30:00Z"
}
```
