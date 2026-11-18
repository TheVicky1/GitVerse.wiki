# 03. System Architecture & Engineering

> **Dual-Engine Technical Architecture, Package Boundaries & Data Flow**

---

## 🏗️ High-Level System Architecture

GitVerse is engineered in **Go 1.25+** as a dual-engine architecture: a single analytical core compiled into both a high-performance command-line binary (`cmd/gitverse`) and lightweight serverless HTTP handlers running on Vercel's Edge Network (`api/*`).

```mermaid
graph TD
    subgraph Client Layer
        WebUser[Web Browser Client]
        TermUser[Terminal CLI Client]
    end

    subgraph Entrypoints
        VercelFuncs["Vercel Go Serverless Handlers (api/*)"]
        CLIMain["CLI Entrypoint (cmd/gitverse/main.go)"]
    end

    subgraph GitVerse Core Engine
        Engine["internal/engine (Calculation & Delta Math)"]
        Catalog["internal/catalog (15 Badges, Tiers, Metadata)"]
        GHClient["internal/github (Scraping, OAuth, GraphQL/REST)"]
        WebUI["internal/webui (HTML Templates & Asset Pipeline)"]
    end

    subgraph External Boundaries
        GHWeb["GitHub Public HTML (Profile Modals)"]
        GHAPI["GitHub REST & GraphQL API"]
        GHOAuth["GitHub OAuth Consent Server"]
    end

    WebUser -->|HTTPS| VercelFuncs
    TermUser -->|Exec| CLIMain

    VercelFuncs --> Engine
    VercelFuncs --> WebUI
    CLIMain --> Engine

    Engine --> Catalog
    Engine --> GHClient

    GHClient -->|Scrape /achievements| GHWeb
    GHClient -->|Fetch Milestones & PRs| GHAPI
    GHClient -->|Token Exchange| GHOAuth
```

---

## 📦 Package Boundaries & Directory Layout

The codebase strictly adheres to standard Go project conventions:

```text
GitVerse/
├── api/                           # Vercel Serverless Go entrypoints
│   ├── index.go                   # Root redirect / landing proxy
│   ├── login/index.go             # Initiates GitHub OAuth handshake
│   ├── callback/index.go          # Handles OAuth code exchange
│   ├── result/index.go            # Serves public/private achievement reports
│   ├── private/index.go           # Processes direct PAT authentication
│   ├── stars/index.go             # Edge-cached repository stargazers proxy
│   └── markdown/index.go          # Generates dynamic markdown badge snippets
├── cmd/
│   ├── gitverse/                  # Main terminal CLI entrypoint
│   │   └── main.go
│   └── gitverse-devserver/        # Local development HTTP server
│       └── main.go
├── internal/
│   ├── catalog/                   # Canonical achievement specifications
│   │   ├── achievements.go        # Definitions of all 15 badges and tiers
│   │   └── types.go               # Badge, Tier, and Status domain types
│   ├── engine/                    # Core calculation & reconciliation unit
│   │   ├── engine.go              # Evaluates badges against contribution events
│   │   └── deltas.go              # Computes exact next-tier gap metrics
│   ├── github/                    # GitHub communication layer
│   │   ├── client.go              # Resilient HTTP client with retry & backoff
│   │   ├── scraper.go             # High-precision HTML parser for badge modals
│   │   └── oauth.go               # OAuth 2.0 flow & ephemeral token management
│   └── webui/                     # Presentation layer
│       ├── templates/             # Embedded HTML5 templates
│       ├── renderer.go            # Go html/template execution
│       └── assets/                # Static CSS, SVG, and branding assets
├── scripts/
│   └── gendocs/                   # Static page pre-rendering & drift checker
├── site/                          # Prerendered static pages (Explore, About, Privacy)
├── vercel.json                    # Vercel routing, rewrites, and headers
└── go.mod                         # Go module definition (Go 1.25+)
```

---

## 🔄 Core Request Lifecycles

### 1. Public Profile Analysis Lifecycle

```mermaid
sequenceDiagram
    participant User as Web/CLI User
    participant App as GitVerse Engine
    participant Scraper as internal/github Scraper
    participant GH as GitHub Web & API

    User->>App: Request analysis for username
    App->>Scraper: Fetch profile achievements HTML
    Scraper->>GH: GET https://github.com/username?tab=achievements
    GH-->>Scraper: HTML Response with badge tokens
    Scraper->>GH: GET https://github.com/users/username/achievements/{badge} (Detail Modal)
    GH-->>Scraper: HTML Response with unlock timestamps & tier milestones
    Scraper-->>App: Raw Achievement Records
    App->>App: Reconcile with internal/catalog rules
    App->>App: Calculate Next-Tier Deltas & Provenance
    App-->>User: Rendered Web Report or ANSI CLI Table
```

### 2. Ephemeral Private Repository Lifecycle

```mermaid
sequenceDiagram
    participant User as Developer
    participant App as GitVerse Serverless
    participant GH as GitHub OAuth / API

    User->>App: Initiate Private Scan (OAuth or PAT)
    App->>GH: Request repo-scoped token exchange
    GH-->>App: Ephemeral Access Token (In-Memory Only)
    App->>GH: Query GraphQL for private PRs, reviews & discussions
    GH-->>App: Private Contribution Milestones
    App->>App: Calculate Aggregated Achievements & Deltas
    App->>GH: POST /applications/{client_id}/grant (Revoke Token Immediately)
    GH-->>App: 204 Revocation Confirmed
    App-->>User: Rendered Private Achievement Report (Zero Token Retained)
```

---

## ⚡ Caching, Rate Limiting & Resilience

1. **Exponential Backoff**: `internal/github` implements jittered exponential backoff when encountering HTTP 429 (Too Many Requests) or secondary GitHub rate limits.
2. **Edge CDN Caching**: Endpoints that serve aggregated or public metrics (such as `/api/stars`) set `Cache-Control: s-maxage=60, stale-while-revalidate=120`, offloading 99% of requests directly to Vercel's global edge network.
3. **Bot Token Fallback**: If an unauthenticated user query triggers a GitHub rate limit, GitVerse can seamlessly fall back to an internal pooled GitHub App / Bot token (`GH_BOT_TOKEN`) to guarantee high availability for public queries.
