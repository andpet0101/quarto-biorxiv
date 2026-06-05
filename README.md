# quarto-biorxiv

A Quarto extension that adds a `biorxiv-pdf` format for producing PDF manuscripts
with bioRxiv-oriented defaults.

## Usage

In a Quarto project:

```bash
quarto add andpet0101/quarto-biorxiv
```

Then in your `.qmd`:

```yaml
---
title: "My preprint"
format:
  biorxiv-pdf: default
---
```

Render with:

```bash
quarto render manuscript.qmd
```