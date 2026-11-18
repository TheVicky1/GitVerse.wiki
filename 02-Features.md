# 02. Features & Capabilities

> **A Complete Inventory of GitVerse Platform Capabilities**

---

## 🚀 Feature Matrix Overview

```mermaid
graph TD
    subgraph Interfaces
        CLI[Go Terminal CLI]
        Web[Web Platform on Vercel]
    end
    subgraph Capabilities
        Public[Public Profile Tracking]
        Private[Private Repo Calculations]
        Deltas[Next-Tier Delta Math]
        Provenance[3-Tier Confidence System]
        Export[Markdown & JSON Export]
        Sync[Live Star Synchronization]
    end
    CLI --> Public
    CLI --> Private
    CLI --> Deltas
    CLI --> Provenance
    CLI --> Export
    Web --> Public
    Web --> Private
    Web --> Deltas
    Web --> Provenance
    Web --> Export
    Web --> Sync
```

---

## 🌟 Detailed Feature Breakdown

### 1. Dual-Engine Execution (Web & Terminal)
GitVerse is intentionally designed so developers never have to sacrifice capability between browser convenience and terminal speed:
- **Web Platform (`mygitverse.vercel.app`)**:
  - Zero-install, mobile-responsive web app running on Vercel Edge Serverless functions.
  - Interactive profile search, drawer modals for badge deep dives, and one-click copyable markdown snippets.
  - Minimalist OLED dark design with glassmorphism cards and smooth fluid layouts.
- **Terminal CLI (`gitverse`)**:
  - Compiled, single-binary Go executable with zero runtime dependencies.
  - ANSI colored terminal output, tables, and progress bars.
  - Headless script integration with `--json` and `--raw` output flags.
  - Automatic authentication token discovery via existing GitHub CLI (`gh auth token`) configurations.

---

### 2. Universal 15-Badge Achievement Catalog
While GitHub's native profile only displays the badges you have already unlocked, GitVerse exposes the full surface area of GitHub gamification:
- **8 Active Earnable Badges**: Full tracking of *Pull Shark*, *Starstruck*, *Pair Extraordinaire*, *Galaxy Brain*, *Quickdraw*, *YOLO*, *Public Sponsor*, and *Finishing Touch*.
- **Multi-Tier Progressions**: Accurately tracks tiers from base bronze (x1) up to gold/diamond (x4) thresholds.
- **2 Inactive / Disabled Badges**: Explains the background and historical criteria of *Heart on Your Sleeve* and *Open Sourcerer*.
- **2 Retired Badges**: Historical documentation for *Mars 2020 Contributor* and *Arctic Code Vault Contributor*.
- **3 Staff & Internal Badges**: Technical breakdown of GitHub employee badges (*Proxima Pioneer*, *Proxima Staffshipper*, *Proxima Staffuser*).

---

### 3. Next-Tier Delta & Progress Engine
GitVerse does not just show what you have achieved—it tells you exactly how much effort remains to unlock the next milestone:
- **Remaining Count**: Calculates `NextThreshold - CurrentCount`.
- **Milestone Forecast**: For example, if you have 8 accepted discussion answers, GitVerse shows:  
  *Galaxy Brain Tier 2 Unlocked (8 answers) ➔ 8 more answers needed for Tier 3 (16 answers).*
- **Tier Progress Bars**: Visual bars rendering percentage completion towards the subsequent tier.

---

### 4. Ephemeral Private Repository Verification
Over half of developer commits exist in private repositories. GitVerse allows developers to include these contributions without sacrificing security:
- **OAuth 2.0 Web Authorization**: Authorize via GitHub's official consent screen with `repo` scope.
- **Direct PAT Support**: Paste a GitHub Personal Access Token (classic or fine-grained) with read access.
- **CLI Automatic Detection**: Terminal CLI automatically inspects `gh` or `GITHUB_TOKEN` environment variables without requiring manual login.
- **Zero-Persistence Guarantee**: The token is held in transient memory, used for a single query cycle, and immediately discarded.

---

### 5. Provenance & Confidence Tagging
To prevent false expectations, GitVerse attaches a provenance tag to every numerical metric:
- **`official`**: Data parsed directly from GitHub's official profile HTML page.
- **`calibrated`**: Data deduced with high certainty by cross-referencing unlock milestones with public commit/PR activity.
- **`counted`**: Real-time aggregation of public API events where milestone history is partially obscured.

---

### 6. Markdown Badges & Social Sharing
Showcase your achievements across your open-source projects:
- **README Snippets**: One-click copyable markdown snippet to embed on your personal GitHub profile README.
- **Structured JSON Export**: Machine-readable JSON output for CI/CD pipelines, Discord bots, or custom personal dashboards.
- **Shareable URLs**: Direct web URLs (`/check?user=<username>`) to share verified progress with mentors, recruiters, and peers.

---

### 7. Real-Time Repository Star Synchronization
The GitVerse website features a dedicated serverless edge function (`/api/stars`) that:
- Synchronizes stargazers count directly from `github.com/TheVicky1/GitVerse`.
- Uses GitHub API authentication (`GH_BOT_TOKEN`) to prevent IP rate-limiting.
- Caches responses on Vercel's global CDN (`s-maxage=60, stale-while-revalidate=120`) to guarantee lightning-fast page loads.
