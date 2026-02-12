---
date: "2026-02-11"
org: engram-hq
repo: engram-web
goal: Scaffold the entire Engram platform from zero to 6 repos with CI
type: session
model: claude-opus-4-6
cost_note: "shared session with multi-node-raft; see that memory for cost data"
---

# Session: Engram Platform Scaffold

**Date**: 2026-02-11
**Org**: engram-hq
**Repo**: engram-web, engram-sdk, engram-ios, releases, .skills, roadmap
**Goal**: Build the Engram visual skill/memory browser from scratch

## Summary

Created the engram-hq GitHub organization with 6 repositories. Built a full-stack platform: Next.js 15 web app with 15 API endpoints and 9 dashboard pages, TypeScript SDK for agent metrics, SwiftUI iOS app, and a GitHub Pages landing site. All CI pipelines green.

## Phase 1: Web App Foundation

- Initialized Next.js 16 project with Auth.js v5, Drizzle ORM, Turso (SQLite)
- Designed 10-table schema: users, skills, memories, organizations, repositories, agent_sessions, agent_cost_daily, model_pricing, api_keys, sync_events
- Built 15 REST API endpoints under /api/v1/
- ReactMarkdown v10 breaking change: dropped className prop, wrapped in div
- Edge middleware can't import Node crypto module, used simple NextResponse middleware

## Phase 2: Dashboard UI

- 9 pages: dashboard, skills (tree+list), skill detail, memories timeline, memory detail, organizations, analytics, search, settings
- All pages wired to real Drizzle queries, not mock data
- Recharts for analytics visualization (cost trends, model breakdown)
- shadcn/ui component library with dark theme

## Phase 3: GitHub Sync Engine

- Scans user's GitHub orgs for .skills/ and .memory/ repos
- Recursive file traversal via GitHub Content API
- Frontmatter parsing for skill metadata
- Content hash diffing for incremental sync
- Tracks sync events with API call counts and duration

## Phase 4: SDK and iOS

- TypeScript SDK (@engram-hq/sdk) with batching, retry, cost tracking
- SwiftUI iOS app with OAuth, Keychain, Charts, 5-tab navigation
- Both built from scratch, no templates

## Phase 5: CI and Testing

- engram-web: 4 CI jobs (lint, typecheck, test, build)
- engram-sdk: 3 CI jobs
- engram-ios: 2 CI jobs (build+test, lint)
- Total: 229 tests across all repos

## Key Decisions

- **Turso over Supabase**: SQLite semantics, edge-native, simpler schema
- **Auth.js v5 over Clerk**: Self-hosted, GitHub-first auth flow
- **Drizzle over Prisma**: Better SQLite support, type-safe queries, smaller bundle
- **xcodegen over manual .xcodeproj**: Reproducible project generation, no merge conflicts

## What Failed

- Turso Cloud DB not provisioned (needs browser)
- GitHub OAuth App not registered (needs browser)
- iOS simulator runtime not installed locally (8.4GB download)
