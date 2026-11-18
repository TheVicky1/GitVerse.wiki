# 05. The GitHub Achievement Catalog (All 15 Badges)

> **The Definitive Guide to GitHub Badges, Tier Thresholds, and Unlock Criteria**

---

## 🏆 Catalog Overview & Status Matrix

GitHub launched Achievements in mid-2022. While some badges have multiple progressive tiers (Bronze, Silver, Gold, Platinum/Diamond), others are single-tier binary unlocks. Furthermore, some historical badges are completely retired, while others remain internal to GitHub employees.

GitVerse provides 100% visibility across all **15 known GitHub achievements**:

```mermaid
graph TD
    All[All 15 GitHub Badges] --> Earnable[8 Active Earnable Badges]
    All --> Disabled[2 Inactive / Disabled Badges]
    All --> Retired[2 Historical Retired Badges]
    All --> Internal[3 GitHub Staff Badges]

    Earnable --> MultiTier[Multi-Tier Badges: Pull Shark, Starstruck, Pair Extraordinaire, Galaxy Brain]
    Earnable --> SingleTier[Single-Tier Badges: Quickdraw, YOLO, Public Sponsor, Finishing Touch]
```

---

## 🥇 Active Earnable Achievements (8 Badges)

### 1. 🦈 Pull Shark
*Awarded for opening and having pull requests merged across GitHub.*

| Tier | Badge Visual | Merged PRs Required | Multiplier | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **Tier 1 (Base)** | Bronze Shark | **2** | `x1` | Unlocked upon having 2 PRs successfully merged |
| **Tier 2 (Bronze+)** | Silver Shark | **16** | `x2` | Progressively harder milestone |
| **Tier 3 (Gold)** | Gold Shark | **128** | `x3` | Milestone for seasoned open-source contributors |
| **Tier 4 (Diamond)** | Diamond / Gold+ | **1,024** | `x4` | The pinnacle of GitHub contribution activity |

- **Official Rule**: The pull requests must be merged, not merely closed. PRs merged into your own repositories count towards this badge.
- **GitVerse Engine Support**: Tracks both public and private merged PRs, with precise delta counts to the next tier floor.

---

### 2. ⭐ Starstruck
*Awarded for creating repositories that attract community stars.*

| Tier | Badge Visual | Total Stars Required | Multiplier | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **Tier 1 (Base)** | Bronze Star | **16** | `x1` | Achieved across any repository created by your account |
| **Tier 2 (Bronze+)** | Silver Star | **128** | `x2` | Indicates substantial open-source adoption |
| **Tier 3 (Gold)** | Gold Star | **512** | `x3` | Prominent repository or popular tool milestone |
| **Tier 4 (Diamond)** | Diamond / Gold+ | **4,096** | `x4` | Elite open-source library or framework tier |

- **Official Rule**: Based on stargazers across repositories owned by the user. If you transfer a repository away, star counts may adjust accordingly.
- **GitVerse Engine Support**: Tallies aggregate stargazer numbers across all owned repositories.

---

### 3. 👥 Pair Extraordinaire
*Awarded for co-authoring commits in merged pull requests.*

| Tier | Badge Visual | Merged Co-Authored PRs | Multiplier | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **Tier 1 (Base)** | Bronze Peas | **1** | `x1` | At least 1 merged PR containing a `Co-authored-by:` trailer |
| **Tier 2 (Bronze+)** | Silver Peas | **10** | `x2` | Active collaborative programming milestone |
| **Tier 3 (Gold)** | Gold Peas | **24** | `x3` | Substantial team pair-programming record |
| **Tier 4 (Diamond)** | Diamond / Gold+ | **48** | `x4` | The highest collaborative development achievement tier |

- **Unlock Syntax**: Commits must include a valid Git commit message trailer:
  ```text
  Co-authored-by: Name <name@example.com>
  ```
- **GitVerse Engine Support**: Detects co-authored commit metadata inside merged PR event streams.

---

### 4. 🧠 Galaxy Brain
*Awarded for having your answers marked as the accepted solution in GitHub Discussions.*

| Tier | Badge Visual | Accepted Answers | Multiplier | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **Tier 1 (Base)** | Bronze Brain | **2** | `x1` | Unlocked when 2 answers are marked as accepted solutions |
| **Tier 2 (Bronze+)** | Silver Brain | **8** | `x2` | Consistent technical mentorship in community discussions |
| **Tier 3 (Gold)** | Gold Brain | **16** | `x3` | Community expert milestone |
| **Tier 4 (Diamond)** | Diamond / Gold+ | **32** | `x4` | Elite discussion problem solver |

- **Official Rule**: The repository must have **GitHub Discussions** enabled and the question author/maintainer must explicitly click "Mark as answer".
- **GitVerse Engine Support**: Evaluates discussion answer nodes via GraphQL.

---

### 5. 🤠 Quickdraw
*Awarded for closing an issue or pull request within 5 minutes of its creation.*

- **Tier Structure**: Single-tier binary badge (No multipliers).
- **Milestone Criteria**: Close an issue or PR within $\le 300\text{ seconds}$ (5 minutes) after it was opened.
- **GitVerse Engine Support**: Scrapes and verifies historical timestamp deltas between `created_at` and `closed_at`.

---

### 6. 🎲 YOLO
*Awarded for merging a pull request without code review.*

- **Tier Structure**: Single-tier binary badge (No multipliers).
- **Milestone Criteria**: Merge a pull request into the default branch of a repository where branch protection rules or required reviews are not enforced, with 0 approving reviews.
- **GitVerse Engine Support**: Detects direct unreviewed PR merge events.

---

### 7. 💖 Public Sponsor
*Awarded for actively sponsoring an open-source contributor or organization through GitHub Sponsors.*

- **Tier Structure**: Single-tier binary badge (No multipliers).
- **Milestone Criteria**: Sponsor an open-source maintainer with public sponsorship visibility enabled in your GitHub Sponsors settings.
- **GitVerse Engine Support**: Inspects public sponsorship affiliations.

---

### 8. 🍵 Finishing Touch
*Awarded for merging a pull request that closes an open issue.*

- **Tier Structure**: Single-tier binary badge (No multipliers).
- **Milestone Criteria**: Link an issue in a pull request description using closing keywords (`fixes #123`, `closes #123`, `resolves #123`) and successfully merge the PR.
- **GitVerse Engine Support**: Analyzes PR issue-closing linked event references.

---

## ⏸️ Inactive & Disabled Badges (2 Badges)

GitHub created these badges during initial gamification testing, but currently has them inactive or disabled for new earners:

1. **❤️ Heart on Your Sleeve**:
   - *Intended Purpose*: Awarded for reacting to issues, PRs, or discussions with emojis (e.g. ❤️, 🎉, 🚀).
   - *Current Status*: Disabled / Inactive. No longer awarded due to potential reaction spam.
2. **🧙 Open Sourcerer**:
   - *Intended Purpose*: Awarded for having public repositories utilized as dependencies by other open-source projects.
   - *Current Status*: Disabled / Inactive in native badge rolls.

---

## 🏛️ Retired & Historical Badges (2 Badges)

Badges tied to one-off historical moments in software engineering history. These can never be unlocked again:

1. **🚀 Mars 2020 Contributor**:
   - *Historical Context*: Awarded to developers who authored code used in the NASA Jet Propulsion Laboratory (JPL) Mars 2020 Perseverance Helicopter (*Ingenuity*) mission.
   - *Status*: Permanently Retired.
2. **❄️ Arctic Code Vault Contributor**:
   - *Historical Context*: Awarded to developers who contributed code preserved in the GitHub Arctic Code Vault in Svalbard, Norway on 02/02/2020 during the GitHub Archive Program.
   - *Status*: Permanently Retired.

---

## 🏢 GitHub Internal & Staff Badges (3 Badges)

Reserved exclusively for GitHub employees and internal infrastructure teams:

1. **🪐 Proxima Pioneer**: GitHub staff badge honoring early contributors to the Proxima internal ecosystem.
2. **📦 Proxima Staffshipper**: Awarded to GitHub employees who have shipped production code within the Proxima internal stack.
3. **💻 Proxima Staffuser**: Awarded to internal staff using Proxima developer workstations.
