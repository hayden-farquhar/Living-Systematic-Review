# Deploying a Living Systematic Review with GitHub Actions

This document describes how to deploy the living systematic review pipeline as an automated, continuously running service using GitHub Actions. This is the approach described in the accompanying manuscript.

## Overview

The pipeline runs on the 1st of each month via a GitHub Actions scheduled workflow. Each cycle:

1. Searches PubMed for new studies matching the review protocol
2. Screens all retrieved articles using an LLM (Claude Haiku, triple-run majority vote)
3. Extracts PICO data and risk of bias from newly included studies (Claude Sonnet)
4. Updates the random-effects meta-analysis
5. Regenerates the forest plot, funnel plot, and HTML evidence report
6. Commits updated results to the repository
7. Opens a GitHub issue if the evidence base has changed (new studies detected)

Estimated cost per monthly cycle: **~US$1.70** (dominated by screening API calls).

## Setup Instructions

### 1. Fork and clone

```bash
git clone https://github.com/hayden-farquhar/living-systematic-review.git
cd living-systematic-review
```

### 2. Configure API keys as repository secrets

In your GitHub repository, go to **Settings → Secrets and variables → Actions** and add:

| Secret name | Description | How to obtain |
|---|---|---|
| `NCBI_API_KEY` | PubMed E-utilities API key | Register at [ncbi.nlm.nih.gov/account](https://www.ncbi.nlm.nih.gov/account/) → Settings → API Key |
| `ANTHROPIC_API_KEY` | Anthropic API key for Claude | Create at [console.anthropic.com](https://console.anthropic.com/) |

### 3. Enable GitHub Actions

Go to the **Actions** tab in your repository and enable workflows if prompted. The `living_update.yml` workflow is pre-configured to run monthly.

### 4. Test with a manual run

Click **Actions → Living Systematic Review Update → Run workflow** to trigger a test run. Monitor the logs to confirm all stages complete successfully.

### 5. Monitor updates

When the pipeline detects new studies, it will:
- Commit updated results (forest plot, meta-analysis, extraction data)
- Open a GitHub issue tagged `living-update` summarising what changed

Subscribe to repository notifications to receive these alerts.

## Adapting for a Different Review Question

To apply this pipeline to a new systematic review topic:

1. **Modify the search query** in `src/search/query_builder.py` — update the MeSH terms and free-text synonyms for your PICO
2. **Update the screening prompt** in `prompts/screening_prompt.md` — replace the inclusion/exclusion criteria with your protocol
3. **Update the extraction prompt** in `prompts/pico_extraction_prompt.md` — adjust the fields for your outcomes of interest
4. **Replace the ground truth** in `data/cochrane_reference/ground_truth.json` — use your reference review's included studies and effect estimates
5. **Update the protocol** in `data/protocol.json` — document your PICO, search strategy, and analysis plan

The pipeline architecture (search → screen → extract → synthesise) remains the same regardless of the clinical question.

## Cost Management

| Action | Approximate cost |
|---|---|
| Monthly update cycle (search + screen 200 articles) | US$1.70 |
| Extraction of 1 new study (3 API calls) | US$0.03 |
| Full pipeline re-run (all stages) | US$1.95 |
| Annual cost (12 monthly cycles) | US$20–25 |

To reduce costs further:
- Use `--min-date` to search only for articles published since the last run
- Cache screening decisions for previously screened PMIDs (avoid re-screening known articles)
- Use Claude Haiku for both screening and extraction (lower quality but ~70% cost reduction)

## Workflow File Reference

The workflow is defined in `.github/workflows/living_update.yml`. Key configuration:

```yaml
on:
  schedule:
    - cron: '0 6 1 * *'  # Monthly on the 1st at 06:00 UTC
  workflow_dispatch: {}     # Manual trigger
```

To change the schedule, modify the cron expression. For example:
- Weekly: `'0 6 * * 1'` (every Monday)
- Quarterly: `'0 6 1 1,4,7,10 *'` (1st of Jan/Apr/Jul/Oct)
