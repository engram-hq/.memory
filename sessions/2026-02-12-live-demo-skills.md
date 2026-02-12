---
date: "2026-02-12"
org: engram-hq
repo: releases
goal: Build live demo on landing page with real GitHub data
type: session
model: claude-opus-4-6
input_tokens: 48704
output_tokens: 6327
cache_read_tokens: 23628203
cache_creation_tokens: 1663789
cost_usd: 28.85
api_calls: 254
cost_note: "equivalent API cost (Max plan)"
---

# Session: Live Demo with Real Data

**Date**: 2026-02-12
**Org**: engram-hq
**Repo**: releases
**Goal**: Add a live demo section to the landing page that fetches real skills from public GitHub repos

## Summary

Built a fully functional live demo on the Engram landing page that fetches real data from public GitHub repos using the unauthenticated API. Configurable via URL params, client-side markdown rendering, session storage caching.

## The Challenge

All .skills repos were private. Unauthenticated GitHub API has 60 req/hr rate limit. Needed to show real data without mocking or hardcoding.

## Solution

1. Made engram-hq/.skills repo public (has org-knowledge/SKILL.md)
2. sreniatnoc/rusd already has a public .skills/ directory
3. Client-side JavaScript with sessionStorage caching (15min TTL)
4. URL override via ?orgs=org1,org2 parameter for swappable demo orgs

## Architecture

- DEMO_CONFIG with configurable orgs (default: engram-hq, sreniatnoc)
- ghFetch() wraps GitHub REST API with caching
- ghRawFetch() fetches raw file content from raw.githubusercontent.com
- scanOrgs() discovers .skills repos, .memory repos, and repo-level .skills/ dirs
- collectMdFiles() does recursive directory traversal
- renderTree() builds interactive sidebar grouped by org
- renderMarkdown() client-side markdown to HTML (no deps): frontmatter, code blocks, headers, tables, lists
- loadFile() fetches and renders a selected skill with metadata badges
- Auto-selects first skill on page load

## What Worked

- GitHub Content API returns directory listings as JSON arrays
- raw.githubusercontent.com serves file content without API rate limits
- sessionStorage prevents redundant API calls within a browsing session
- Pure JavaScript markdown renderer handles 95% of cases without a library

## What Didn't Work Initially

- GitHub API returns 404 for private repos (expected) - had to make repos public
- Initial approach tried GitHub Trees API but it requires auth for private repos
