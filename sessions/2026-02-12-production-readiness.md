---
date: "2026-02-12"
org: engram-hq
repo: engram-web, engram-ios
goal: Make both web and iOS apps deployment-ready for real users
type: session
model: claude-opus-4-6
input_tokens: 5444
output_tokens: 54407
cache_read_tokens: 43430430
cache_creation_tokens: 2447556
cost_usd: 47.58
api_calls: 457
cost_note: "equivalent API cost (Max plan)"
---

# Session: Production Readiness

**Date**: 2026-02-12
**Org**: engram-hq
**Repo**: engram-web, engram-ios
**Goal**: Make both apps fully qualified for local deployment and App Store

## Summary

Added local SQLite dev mode so the web app works without Turso Cloud. Created auto-migration that sets up all 10 tables on first access. Added Xcode project infrastructure for the iOS app: project.yml, Info.plist, entitlements, privacy manifest, app icon. Both apps now pass CI with full test coverage.

## Phase 1: Web Local Dev Mode

### Problem
Web app required Turso Cloud account and GitHub OAuth app just to start locally. No setup docs, no .env.example. Another developer couldn't clone and run.

### Solution
- Modified lib/db/client.ts to detect file: URLs for local SQLite
- drizzle.config.ts now auto-switches between sqlite and turso dialects
- Created setup script (pnpm setup) that creates tables + seeds model pricing
- Added auto-migration in dashboard layout (ensureMigrated())
- Created .env.example with documented config
- Created SETUP.md with 5-minute quickstart guide

### Key Insight
@libsql/client already supports file: protocol natively. The fix was just conditional config, not a new dependency.

## Phase 2: iOS Xcode Project

### Problem
App only had Package.swift (SPM library). No .xcodeproj means no device install, no App Store submission. Missing: app icons, Info.plist, privacy manifest, entitlements.

### Solution
- Created project.yml for xcodegen (reproducible .xcodeproj generation)
- Info.plist: Bundle ID com.engram-hq.engram, URL scheme engram://, launch screen
- Engram.entitlements: Keychain access + App Group
- PrivacyInfo.xcprivacy: declares UserDefaults, no tracking
- AppIcon.png: 1024x1024 programmatically generated (purple E on dark background)
- Updated CI: xcodegen install + generate + xcodebuild build + test on simulator

### What Failed
- iOS 26.2 simulator runtime not installed locally (8.4GB). Agent tried downloading it, had to abort.
- Workaround: CI has simulators, verified build+test there. Local testing via Xcode will prompt download.

## Phase 3: Live Demo Enhancement

- Added webhook integration tests (9 tests, PR #5)
- Added RecCall Tier 4 sync endpoint (PR #7)
- Added Drizzle migration files (PR #6)
- Live demo on landing page fetches real skills from public GitHub repos

## Test Coverage

| Repo | Tests | CI Status |
|------|-------|-----------|
| engram-web | 149 | Green (4 jobs) |
| engram-ios | 59 | Green (SPM + Xcode + simulator) |
| engram-sdk | 21 | Green (3 jobs) |
| **Total** | **229** | **All green** |

## Lessons Learned

1. tsx (esbuild) doesn't support top-level await in CJS mode - wrap in async main()
2. xcodegen is the right tool for reproducible iOS projects - keeps .xcodeproj out of git
3. Free Apple Developer signing expires after 7 days - need paid program for permanent install
4. Auto-migration at app startup is better UX than requiring a separate setup step
