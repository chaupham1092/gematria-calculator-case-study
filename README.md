# Gematria Calculator & Decode — Case Study

Cross-platform numerology calculator with fully offline databases and a built-in SEO growth loop.

[App Store](https://apps.apple.com/us/app/gematria-calculator-decode/id6744337544) · [Google Play](https://play.google.com/store/apps/details?id=com.gematriacalculator.gematriacalculator) · [Web](https://gematriacalculator.xyz)

## Problem

Users want instant word/number decoding anywhere, including offline, across iOS, Android, and web — while the product also needs organic discovery in a search-driven niche.

## Architecture

```mermaid
flowchart LR
  A[Expo app iOS/Android] --> L[(Offline databases)]
  B[React web] --> L
  A --> S[(Supabase sync/share links)]
  W[Weekly GitHub Actions job] --> SEO[Programmatic SEO pages]
```

Local-first design: roughly 14 MB of bundled offline databases power instant decoding with no network dependency. Accounts add share-link collections and sync.

## Key engineering decisions

- **Offline-first over API-first:** instant results, zero marginal serving cost, works in airplane mode.
- **Growth loop as engineering:** a scheduled, least-privilege GitHub Actions pipeline generates programmatic SEO content weekly.
- **Monetization mix:** Premium subscription plus rewarded ads, daily-notification re-engagement.

## Stack

Expo · React Native + React Native Web · TypeScript · Supabase · RevenueCat · AdMob

## What I'd do next

More decode systems, richer sharing, and continued SEO expansion.

---
*Case study only: this repository contains documentation, not source code. The product code is private (commercial app). Architecture is described at a high level; a code walkthrough is available in interviews.*
