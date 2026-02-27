# Workflow Details

## Quick Reference

| Workflow | File | Schedule | Max Items |
|----------|------|----------|-----------|
| Contact Scraping | `contact-scraping.json` | Bi-weekly Mon 10PM | All events found |
| Lead Merging | `lead-merging.json` | Manual trigger | All new leads |
| Cold Mail Sender | `coldmail-sender.json` | Mon-Fri 10AM UTC | 120 emails/run |
| Reply Handler | `coldmail-reply-handler.json` | Hourly 10AM-6PM | All new replies |

## Execution Order

```
1. Contact Scraping (auto, bi-weekly)
      |
      v
2. Lead Merging (manual, after scraping completes)
      |
      v
3. Cold Mail Sender (auto, daily Mon-Fri)
      |
      v
4. Reply Handler (auto, hourly during business hours)
```

## Google Sheets Architecture

### Source Sheets (written by Contact Scraping)

**Document:** `lead scraper-1` (ID: `16Hrj5YFtDjTxFDStcoAarTjqJnEv9An9PLat6gwXU8Q`)

| Tab | Source | Match Key |
|-----|--------|-----------|
| hitex | HITEX Exhibition Centre | `event_id` |
| indiaexpomart | India Expo Mart | `fair_id` |
| tradeindia | TradeIndia | `event_id` |

### Master Queue (read/written by all workflows)

**Document:** `Master_Queue` (ID: `1n6pKLr9xqmcInVsZq-EJ6fM3BHoaPMIEMMFTLpRCoxY`)

| Tab | Purpose | Match Key |
|-----|---------|-----------|
| Sheet1 | Main CRM queue | `email` (for sender/handler), `client_id` (for merging) |

## Rate Limits & Delays

| Workflow | Delay | Purpose |
|----------|-------|---------|
| Contact Scraping | 1-1.5s between event scrapes | Jina AI rate limit |
| Lead Merging | 2s between batch writes | Google Sheets API |
| Cold Mail Sender | 180-300s (random) between emails | Gmail daily limits, human-like |
| Reply Handler | Hourly poll | Gmail API rate |
