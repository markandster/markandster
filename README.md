## Mark Sternberg · Sternberg Research LLC

I work on machine reading of 18th-century American handwriting: letters, diaries, orderly books and ledgers that general OCR cannot read.

### Current work

**[early-american-htr-halo](https://github.com/markandster/early-american-htr-halo)**: post-training Gemma 4 12B for diplomatic transcription of Revolutionary-era manuscripts, built on White Circle Halo.

- Two stages: supervised fine-tuning, then preference optimization (SMPO) on near-miss transcriptions.
- Trained on the Revolutionary City corpus (3,316 pages, CC BY 4.0), with training and evaluation pages split by volume rather than by page.
- Scored on character error rate and line-break accuracy, with confidence intervals clustered by document.
- Runs at full image resolution (1,120 image tokens per page) with pinned model and trainer revisions.

**ArchiveLens** (private, in development): a desktop app that turns scanned archival PDFs into searchable, transcribed documents, using both hosted and local models.

### Other work

- Benchmarking general vision-language models against trained Kraken recognizers on Revolutionary War manuscripts, reporting unseen-writer results separately.
- Line detection and layout analysis for bound manuscript volumes.

### Contact

GitHub issues on the repos above.
