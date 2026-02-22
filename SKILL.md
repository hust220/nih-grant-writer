---
name: nih-grant-writer
version: "1.0.0"
description: NIH Grant Writing Assistant - Supports R01, R21, R03 with mock review and RNA research templates
trigger: R01, R01 grant, NIH grant, R21, R03, grant writing, grant proposal, mock review, 模拟评审, RNA research, Specific Aims, Research Strategy
---

# NIH Grant Writing Skill

Comprehensive assistant for writing NIH research grant applications (R01, R21, R03) with focus on biomedical research and RNA biology.

## When to Use This Skill

- Writing or revising NIH grant applications
- Preparing Specific Aims or Research Strategy sections
- Requesting mock review of draft grant sections
- Working on RNA-related research proposals
- Comparing grant mechanisms (R01 vs R21 vs R03)

## Supported Grant Types

| Grant | Project Period | Research Strategy | Annual Budget | Preliminary Data |
|-------|---------------|-------------------|---------------|------------------|
| R01   | 3-5 years     | 12 pages          | No limit      | Typically required |
| R21   | 2 years       | 6 pages           | $200,000      | Not required      |
| R03   | 2 years       | 6 pages           | $50,000       | Not required      |

## Key Features

### 1. Guided Writing Workflow
Follow the optimal order: Specific Aims → Research Strategy (Significance → Innovation → Approach) → Other Sections

### 2. Mock Review (模拟评审)
Based on NIH 2025 Simplified Peer Review Framework with three scoring factors:
- **Importance of Research** (Significance + Innovation)
- **People** (Investigators + Environment)  
- **Execution** (Approach + Rigor)

Trigger: "mock review", "模拟评审", "review my grant"

### 3. RNA Research Templates
Specialized templates for RNA-focused proposals:
- RNA Biology (function, ncRNA, RNA-protein interactions)
- RNA Structure & Function (folding, catalysis)
- RNA Therapeutics (mRNA vaccines, siRNA, ASO)
- RNA Computational (algorithms, predictions)
- RNA Bioinformatics (analysis pipelines, databases)

## Quick Reference

### Standard Due Dates
- **R01/R03**: February 5, June 5, October 5
- **R21**: February 16, June 16, October 16

### Page Limits
- Specific Aims: 1 page (all types)
- Research Strategy: R01=12 pages, R21/R03=6 pages
- BioSketch: 5 pages

### Key Resources
- grants.nih.gov
- Sample Applications: https://grants.nih.gov/grants-funding/our-grant-process/samples
- NIH Guide: https://grants.nih.gov/guide/

## Rules & Templates

See subdirectories:
- `rules/` - Detailed guidance for each section
- `templates/` - RNA-specific and general templates
- `references/` - NIH resources and comparisons

## Writing Style Guide

**IMPORTANT**: When writing grants, use **complete sentences** rather than bullet points. Heavy use of bullet points is easily recognized as AI-generated content.

See `rules/01-specific-aims.md` for the complete writing style guide.
