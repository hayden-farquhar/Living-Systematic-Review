# Living Systematic Review Engine

An open-source, LLM-automated pipeline for continuously updated systematic reviews. Searches PubMed, screens abstracts, extracts structured data, runs meta-analyses, and generates evidence reports — automatically, on a monthly schedule, for under $2/cycle.

**Paper:** A Living Systematic Review Engine: LLM-Automated Evidence Surveillance Validated Against a Published Meta-Analysis of Statins for Sepsis (forthcoming)

## How It Works

```
PubMed Search  →  LLM Screening  →  LLM Extraction  →  Meta-Analysis  →  Report
  (E-utils)       (3-run vote)     (2-pass verify)    (DerSimonian-    (HTML +
                                    + RoB 2            Laird RE)        forest plot)
```

1. **Search** — queries PubMed via E-utilities API using configurable MeSH + free-text terms
2. **Screen** — each article screened 3x by an LLM at low temperature; majority vote decides include/exclude
3. **Extract** — included studies undergo structured PICO extraction with self-verification and Cochrane RoB 2 assessment
4. **Synthesise** — DerSimonian-Laird random-effects meta-analysis with forest plots, funnel plots, heterogeneity stats, and sensitivity analyses
5. **Report** — HTML evidence summary with all results, updated automatically each cycle

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/hayden-farquhar/living-systematic-review.git
cd living-systematic-review
python -m venv .venv && source .venv/bin/activate
pip install -e .
```

### 2. Configure your review

```bash
cp configs/review_config.template.yaml configs/review_config.yaml
```

Edit `configs/review_config.yaml` with your:
- PICO criteria and research question
- PubMed search terms (MeSH + free-text)
- Inclusion/exclusion criteria for screening
- Model preferences and schedule

See `configs/examples/statins_sepsis.yaml` for a complete worked example.

### 3. Set API keys

```bash
# In .env file (gitignored):
NCBI_API_KEY=your_ncbi_key        # Free: https://www.ncbi.nlm.nih.gov/account/
ANTHROPIC_API_KEY=your_api_key    # https://console.anthropic.com/
```

### 4. Run

```bash
python -m src.pipeline --config configs/review_config.yaml
```

Options:
```
--config PATH        Path to review config YAML
--min-date YYYY-MM-DD  Only search for articles after this date
--max-date YYYY-MM-DD  Only search for articles before this date
--skip-screening     Use ground truth inclusions (for extraction testing)
```

### 5. Deploy as a living review

See [DEPLOYMENT.md](DEPLOYMENT.md) for GitHub Actions setup. Once configured, the pipeline runs monthly and opens a GitHub issue when new evidence is found.

## Project Structure

```
├── src/
│   ├── config.py              # YAML config loader
│   ├── pipeline.py            # End-to-end orchestrator
│   ├── models.py              # Pydantic data models
│   ├── search/                # PubMed E-utilities client
│   ├── screen/                # LLM abstract screening
│   ├── extract/               # LLM data extraction + RoB
│   ├── synthesise/            # Meta-analysis, plots, reports
│   └── validate/              # Validation metrics
├── configs/
│   ├── review_config.template.yaml   # Template — copy and customise
│   └── examples/
│       └── statins_sepsis.yaml       # Worked example
├── prompts/                   # Fallback prompt templates
├── data/                      # Pipeline outputs (gitignored)
├── tests/                     # Unit tests
├── .github/workflows/         # Living update automation
├── DEPLOYMENT.md              # GitHub Actions setup guide
└── pyproject.toml
```

## Using Different LLMs

The pipeline is model-agnostic. While the default configuration uses Anthropic's Claude, any instruction-following LLM with structured output capability can be substituted. Suitable alternatives include:

| Provider | Screening (high volume) | Extraction (high accuracy) |
|---|---|---|
| Anthropic | Claude Haiku 4.5 | Claude Sonnet 4 |
| OpenAI | GPT-4o-mini | GPT-4o |
| Google | Gemini 2.5 Flash | Gemini 2.5 Pro |
| Meta | Llama 4 Scout | Llama 4 Maverick |
| Mistral | Mistral Small | Mistral Large |

To use a different provider, update the `models` section in your config and modify the API client in `src/screen/abstract_screener.py` and `src/extract/pico_extractor.py`.

## Validation Results (Statins for Sepsis)

Validated against Chen et al. 2018 meta-analysis (9 RCTs, 2333 patients):

| Stage | Metric | Result |
|---|---|---|
| Screening | Sensitivity | 1.00 (8/8) |
| Screening | Specificity | 0.98 |
| Screening | Cohen's kappa | 0.79 |
| Extraction | Exact match (event counts) | 4/7 (57%) |
| Synthesis | Pooled RR (LLM) | 0.94 (0.74–1.21) |
| Synthesis | Pooled RR (reference) | 0.96 (0.83–1.11) |
| Synthesis | Conclusion concordance | Yes — no significant effect |
| Pipeline | Total cost | US$1.95 |
| Pipeline | Total time | 32 minutes |

## Cost

| Action | Cost |
|---|---|
| Full pipeline run (~200 articles) | ~US$2.00 |
| Monthly living update | ~US$1.70 |
| Annual surveillance (12 cycles) | ~US$20 |

## License

MIT

## Citation

If you use this pipeline in your research, please cite:

```
Farquhar H. A Living Systematic Review Engine: LLM-Automated Evidence
Surveillance Validated Against a Published Meta-Analysis of Statins for
Sepsis. 2026. Manuscript under consideration at a peer-reviewed journal.
```
