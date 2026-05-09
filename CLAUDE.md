# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

This directory is a new, empty project. No source code exists yet.

## Monorepo Context

`breathwork-os` lives inside the `GithubDev` monorepo (single `.git` at `~/Documents/GithubDev/`). Sibling projects using consistent conventions include:

- `Author-Intelligence/dashboard/` — Next.js 16 + React 19 + Tailwind 4 + Airtable + Anthropic SDK
- `Weekly-Revenue-Meeting/` — Next.js app
- `Content_Master/` — content pipeline tooling

When this project gets scaffolded, expect to follow the same stack conventions: **Next.js App Router**, **TypeScript strict mode**, **Tailwind CSS 4**, and **Airtable** as the primary data source (with `AIRTABLE_PAT` in `.env.local`).

## Deployment

Projects in this workspace deploy via **Kessel** (Mindvalley's platform, sitting in front of Cloud Run). Do not suggest `gcloud` CLI commands — there is no GCP Console access. Use the Kessel platform interface instead.

## Design System

Shared OneFlow design system applies across all Mindvalley projects:
- All colors via `--mv-*` CSS custom properties (no hard-coded hex)
- `data-mv-theme="dark"` toggle for dark mode
- Base spacing unit: 4px
- Typography: Google Sans + Plus Jakarta Sans
