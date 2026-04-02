# Repository Structure — Public vs Study-Specific Files

This document clarifies which files belong in the public GitHub repository (the reusable tool) and which are specific to the statins-for-sepsis validation study.

## Public Repository (forkable tool)

These files are committed to the public repo:

```
├── src/                          # Pipeline code (topic-agnostic)
│   ├── config.py
│   ├── pipeline.py
│   ├── models.py
│   ├── search/
│   ├── screen/
│   ├── extract/
│   ├── synthesise/
│   └── validate/
├── configs/
│   ├── review_config.template.yaml   # Template for new reviews
│   └── examples/
│       └── statins_sepsis.yaml       # Worked example
├── prompts/                      # Fallback prompt templates
│   ├── screening_prompt.md
│   ├── pico_extraction_prompt.md
│   └── quality_assessment_prompt.md
├── tests/                        # Unit tests
├── data/                         # Empty directory structure (outputs gitignored)
├── .github/workflows/
│   └── living_update.yml
├── README.md
├── DEPLOYMENT.md
├── REPO_STRUCTURE.md
├── pyproject.toml
├── .gitignore
└── LICENSE
```

## Study-Specific Files (NOT in public repo)

These files are in `.gitignore` and belong to the Project 31 manuscript:

```
├── manuscript/                   # Paper drafts
│   ├── main.md
│   ├── tables.md
│   ├── figures/
│   └── supplementary/
├── submissions/                  # Journal submission files
├── data/
│   ├── cochrane_reference/       # Ground truth validation data
│   ├── search_results/           # Raw API outputs
│   ├── screened/                 # Screening logs
│   ├── extracted/                # Extraction results
│   ├── synthesis/                # Meta-analysis outputs
│   └── protocol.json             # Study-specific protocol
├── PROGRESS.md                   # Project tracking
├── CLAUDE.md                     # Claude Code instructions
├── .env                          # API keys
└── configs/review_config.yaml    # Active config (users create their own)
```

## How This Works

When a user forks the public repo:
1. They get the pipeline code, template config, example config, and tests
2. They copy the template to `configs/review_config.yaml` and fill in their PICO
3. They set API keys in `.env`
4. They run the pipeline — it creates `data/` outputs automatically
5. They can set up GitHub Actions for monthly living updates

The statins-for-sepsis example config in `configs/examples/` serves as documentation — users can study it to understand how to configure their own review.
