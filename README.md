# Video Note — Turn videos into reusable knowledge

**A self-hosted personal knowledge management application by Joe Park, an independent AI-assisted builder.**

Video Note helps people move beyond watching and bookmarking YouTube videos. It collects content from selected channels and video links, preserves source timestamps, and turns transcripts into structured notes that can be reviewed and reused.

## What is already working

- Video and channel URL intake, with a processing queue and retry workflow.
- Transcript collection with original timestamps and source links.
- Separate raw notes and processed summaries, key ideas, suggested excerpts and review candidates.
- Categorized knowledge cards and daily review notes.
- Markdown export compatible with personal knowledge management tools such as Obsidian.
- Optional AI-assisted analysis, with a local rules-based fallback.
- Local persistence and recovery safeguards for interrupted processing.

The project began as a working Python-based local application and has evolved into Video Note, a self-hosted workflow that I use and continue to improve. The application is not currently offered as a public service.

## How it works

1. Register a video or channel.
2. Collect available public transcript data and retain source timestamps.
3. Generate a structured draft using rules or an optional AI provider.
4. Organize outputs into reusable Markdown notes and knowledge cards.
5. Review the results and verify claims against the original source.

## Current application workflow

- **Collection dashboard:** Register individual YouTube videos, playlists or channels, choose a topic category, and search previously collected transcripts by keyword.
- **Processing monitor:** Inspect queued and completed collection jobs, including duplicate detection and review-needed items.
- **Recommended watching:** Prioritize videos worth watching using interest keywords, recency and duration signals; mark videos as watched or not relevant.
- **Local second brain:** Configure transcript language preferences and batch collection limits, with local Markdown note storage for Obsidian-compatible workflows.

## What I want to build with Grok

I have primarily used GPT-based tools for development so far. I would like to evaluate Grok Build and the Grok API on a real, ongoing project rather than a one-off demo.

- Compare Grok's transcript analysis with the existing pipeline, especially for Korean-language content.
- Improve topic classification, source-grounded summaries and cross-video knowledge discovery.
- Prototype question answering over collected video notes, with references back to original timestamps.
- Use Grok Build to improve reliability, testing and the self-hosted user experience.
- Share practical feedback about model quality, latency, cost and developer workflows.

## Project status and privacy

This repository is a public showcase, not the application source repository. The original implementation remains private. No personal notes, private datasets, configuration, credentials, infrastructure addresses or production data are included here.

The project is actively being developed for personal use. Grok integration is a proposed next step, not an existing feature.
