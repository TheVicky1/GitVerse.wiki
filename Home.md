# GitVerse - GitHub Achievement Intelligence Platform

> **Deterministic Milestone Visibility & Real-Time Achievement Verification.**  
> Know exactly where you stand. Turn opaque GitHub badges into actionable, quantified developer milestones.

---

## ⚡ What is GitVerse?

**GitVerse** is an open-source, dual-engine developer intelligence platform designed to eliminate the asymmetry of GitHub achievements. While GitHub displays unlocked badges on user profiles, it completely conceals upcoming tier milestones, progress counters, and private contribution influence. GitHub's official REST and GraphQL APIs offer zero achievement endpoints.

GitVerse solves this by reverse-calibrating milestone unlock records, scraping verified detail telemetry, and inspecting private contributions under a zero-retention privacy protocol. It delivers exact tier progress, next-tier deltas, and markdown embed badges via both a **blazing-fast web platform** and a **compiled command-line interface (CLI)**.

```mermaid
graph TD
    User([Developer / Community]) -->|Check Username or OAuth| GitVerse[GitVerse Core Engine]
    GitVerse --> EngineA[Scraping & History Engine]
    GitVerse --> EngineB[Milestone Calibration Unit]
    GitVerse --> EngineC[Private Repo Analyzer]
    EngineA --> Aggregator[Provenance Aggregator]
    EngineB --> Aggregator
    EngineC --> Aggregator
    Aggregator --> OutputA[OLED Aurora Web UI]
    Aggregator --> OutputB[Terminal ANSI CLI]
    Aggregator --> OutputC[Dynamic Markdown Badges]
```

---

## 🎯 The Problem

Developers across the global open-source ecosystem face major hurdles with GitHub's native gamification system:

1. **Opaque Tier Thresholds**: GitHub does not show whether you are 1 pull request or 50 pull requests away from the next tier of *Pull Shark* or *Galaxy Brain*.
2. **Missing Official Endpoints**: The GitHub REST and GraphQL APIs expose zero direct endpoints for badges or achievement progress.
3. **Private Work Exclusion**: Default badge calculations often fail to clearly reflect achievements earned across private corporate or personal repositories unless authorized under strict ephemeral bounds.
4. **Retired & Mystery Badges**: Badges like *Mars 2020 Contributor* or *Arctic Code Vault* lack historical context, and undocumented internal badges (such as *Proxima*) confuse developers.

---

## 🧠 Core Philosophy & Guarantees

GitVerse is engineered around four non-negotiable principles:

1. **Deterministic Accuracy**: We never display speculative or fabricated numbers. If a metric cannot be calibrated with high confidence against verified milestones, GitVerse displays the verified official tier floor.
2. **Zero-Retention Ephemeral Privacy**: **Zero databases, zero logs, zero persistent tokens.** OAuth access tokens and Personal Access Tokens are held exclusively in volatile RAM for the exact duration of the analytical check, used once, and immediately revoked.
3. **Dual-Engine Parity**: The exact same battle-tested analytical Go engine powers both the standalone compiled terminal CLI (`cmd/gitverse`) and the serverless edge web application (`https://mygitverse.vercel.app`).
4. **Three-Tier Provenance Classification**: Every metric is tagged with its provenance:
   - `official`: Read directly from verified GitHub profile HTML telemetry.
   - `calibrated`: Reverse-engineered and matched against confirmed milestone cutoffs.
   - `counted`: Dynamically tallied from real-time API contribution events.

---

## ✨ Implemented Capabilities

| Capability | Terminal CLI (`gitverse`) | Web App (`mygitverse.vercel.app`) | Architectural Highlight |
| :--- | :---: | :---: | :--- |
| 🔍 **Public Profile Tracking** | ✅ | ✅ | Sub-second analysis of any public GitHub handle |
| 🔒 **Private Repository Milestones** | ✅ (`gh auth` reuse) | ✅ (Ephemeral OAuth / PAT) | Transient in-memory calculation with zero persistence |
| 📊 **15-Badge Catalog** | ✅ (`--all`) | ✅ (Dedicated Guides) | Full coverage of Active, Disabled, Retired & Staff badges |
| 🎯 **Milestone Delta Calculation** | ✅ | ✅ | Tells you exactly what is required to reach the next tier |
| 🏷️ **Provenance Tagging** | ✅ (`--json`) | ✅ (Badges & Pills) | Distinguishes between official, calibrated, and counted metrics |
| 📋 **Shareable Markdown Badges** | ✅ | ✅ (Copyable snippets) | Embeddable markdown links for your GitHub README |
| ⚡ **Live Star Synchronization** | — | ✅ | Edge-cached Vercel serverless proxy with bot fallback |
| 🎨 **Aurora Minimal Design** | ANSI Color Shelves | OLED Glassmorphism | Custom dark theme with zero external UI bloat |

---

## 🏆 GitHub Achievement Catalog Snapshot

GitVerse categorizes all **15 known GitHub achievements** into four distinct lifecycle states:

```mermaid
pie title GitHub Achievement Catalog (15 Total)
    "Earnable (8 Badges)" : 8
    "Disabled (2 Badges)" : 2
    "Retired (2 Badges)" : 2
    "Internal / Staff (3 Badges)" : 3
```

- **Active Earnable (8)**:
  - 🦈 **Pull Shark**: Merged pull requests (Tiers: 2, 16, 128, 1024).
  - ⭐ **Starstruck**: Repository stargazers (Tiers: 16, 128, 512, 4096).
  - 👥 **Pair Extraordinaire**: Co-authored commits in merged PRs (Tiers: 1, 10, 24, 48).
  - 🧠 **Galaxy Brain**: Accepted discussion answers (Tiers: 2, 8, 16, 32).
  - 🤠 **Quickdraw**: Closed an issue or PR within 5 minutes of opening.
  - 🎲 **YOLO**: Merged a pull request without code review.
  - 💖 **Public Sponsor**: Actively sponsored an open-source contributor via GitHub Sponsors.
  - 🍵 **Finishing Touch**: Merged a pull request that closed an open issue.
- **Disabled (2)**: *Heart on Your Sleeve*, *Open Sourcerer*.
- **Retired (2)**: *Mars 2020 Contributor*, *Arctic Code Vault Contributor*.
- **Internal / Staff (3)**: *Proxima Pioneer*, *Proxima Staffshipper*, *Proxima Staffuser*.

---

## 🏗️ Technology Stack

```mermaid
graph LR
    subgraph Frontend & Web
        A[HTML5 Templates + Vanilla CSS] --> B[Vercel Serverless Edge Go Handlers]
        B --> C[Edge Caching s-maxage=60]
    end
    subgraph Core Engine
        D[internal/catalog] --> F[internal/engine]
        E[internal/github] --> F
    end
    subgraph CLI Binary
        F --> G[cmd/gitverse standalone binary]
    end
    B --> F
```

- **Language**: Go 1.25+ (Standard Library, zero heavy external runtime frameworks)
- **Web Runtime**: Vercel Go Serverless Functions (`api/login`, `api/result`, `api/private`, `api/stars`, `api/markdown`)
- **CLI Framework**: Pure Go with POSIX standard flag parsing and ANSI formatting
- **Styling**: Aurora Design System (Custom OLED Black `#0a0a0c`, Gold `#ffd700`, Amber `#d97706`, JetBrains Mono & Inter typography)
- **CI/CD**: GitHub Actions (Go unit test matrix, CodeQL analysis, release binaries via GoReleaser)

---

## 🚀 Quick Links & Navigation Matrix

| Topic | Description | Link |
| :--- | :--- | :--- |
| **Product Overview** | Deep-dive into vision, problem space, and developer impact | [[Product Overview|01-Product-Overview]] |
| **Features & Capabilities** | Detailed breakdown of all platform features and modes | [[Core Features|02-Features]] |
| **System Architecture** | Dual-engine design, serverless edge, and scraping pipeline | [[System Architecture|03-Architecture]] |
| **Codebase Tour** | Walkthrough of directories, modules, and key source files | [[Codebase Tour|04-Codebase-Tour]] |
| **Achievement Catalog** | Comprehensive breakdown of all 15 GitHub badges and thresholds | [[Achievement Catalog|05-Achievement-Catalog]] |
| **Telemetry & Scraping** | How GitVerse queries profile detail pages and milestones | [[Telemetry & Scraping|06-Telemetry-and-Scraping-Engine]] |
| **Provenance Model** | Understanding `official`, `calibrated`, and `counted` confidence tiers | [[Provenance Model|07-Provenance-and-Confidence-Model]] |
| **CLI Deep Dive** | Terminal commands, JSON flags, Docker, and CI integration | [[CLI Deep Dive|08-CLI-Deep-Dive]] |
| **Web & Edge Platform** | Vercel serverless functions, caching layers, and responsive UI | [[Web Platform|09-Web-and-Edge-Platform]] |
| **Design System** | Minimalist aesthetic, color tokens, and accessibility standards | [[Design System|10-Design-System]] |
| **Security & Privacy** | Ephemeral memory architecture and token revocation lifecycle | [[Security & Privacy|11-Security-and-Privacy]] |
| **API & Data Models** | JSON schema, Go structs, and REST endpoints reference | [[API Reference|12-API-and-Data-Models]] |
| **Developer Guide** | Local workstation setup, prerequisites, and devserver | [[Developer Guide|13-Development-Guide]] |
| **Testing & QA Matrix** | Go test suites, template drift checks, and JS browser tests | [[Testing & QA|14-Testing-and-Verification]] |
| **CI/CD Pipelines** | Workflows for testing, CodeQL security, and multi-arch builds | [[CI/CD|15-CI-CD-and-Automation]] |
| **Production Deployment** | Deploying to Vercel, DNS routing, and secret management | [[Deployment|16-Production-Deployment]] |
| **Contributing Guide** | How to contribute code, report bugs, or submit badge telemetry | [[Contributing|17-Contributing]] |
| **Project Roadmap** | Planned milestones, SVG generators, and GitHub Actions | [[Roadmap|18-Roadmap]] |
| **Troubleshooting & FAQ** | Common errors, rate limit mitigation, and FAQ | [[Troubleshooting & FAQ|19-Troubleshooting-and-FAQ]] |
| **Maintainer Runbook** | Release operations, security auditing, and token rotation | [[Maintainer Runbook|20-Maintainer-Runbook]] |
