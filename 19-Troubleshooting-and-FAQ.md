# 19. Troubleshooting & Frequently Asked Questions (FAQ)

> **Diagnosing Common Issues, Error Codes, and Practical Solutions**

---

## 🛠️ Common Error Resolutions

### 1. HTTP 403 "API rate limit exceeded"
- **Cause**: GitHub unauthenticated IP rate limits allow only 60 requests per hour across all users sharing an IP pool.
- **Solution**:
  - In the CLI, pass an authenticated token: `gitverse --token ghp_your_token <username>` or ensure `gh auth login` is active.
  - On the web, GitVerse automatically falls back to internal pooled tokens, but authenticated sign-in eliminates unauthenticated constraints entirely.

---

### 2. "Page Not Found" / 404 on OAuth Callback
- **Cause**: The GitHub OAuth Application callback URL in Developer Settings does not match the deployment URL.
- **Solution**: Ensure your GitHub OAuth Application configuration specifies:
  ```text
  Authorization callback URL: https://mygitverse.vercel.app/auth/callback
  ```
  *(Note: Notice the absence or presence of a trailing slash must match exactly).*

---

### 3. CLI: `gitverse: command not found`
- **Cause**: Your Go binary installation directory is not in your shell's `$PATH`.
- **Solution**:
  Add Go's bin directory to your environment:
  ```bash
  # In ~/.bashrc or ~/.zshrc
  export PATH=$PATH:$(go env GOPATH)/bin
  ```
  On Windows PowerShell:
  ```powershell
  $env:Path += ";$((go env GOPATH))\bin"
  ```

---

### 4. Private Repository PRs Not Appearing in Count
- **Cause**: The Personal Access Token or OAuth grant lacked the `repo` scope.
- **Solution**:
  GitHub requires explicit `repo` scope to read private commit and PR milestones. Ensure you authorize with `repo` selected, or generate a classic PAT with `repo` scope enabled.

---

## ❓ Frequently Asked Questions (FAQ)

### Q1: Does GitVerse store my GitHub credentials or repository code?
**No.** GitVerse operates on a strict **Zero-Persistence Guarantee**. There is no database or permanent cache. When you connect via OAuth or provide a token for private scanning, the credential is used exclusively in volatile RAM to query milestones and is **immediately revoked** via GitHub's API before the page even finishes loading.

### Q2: Why does my badge tier say "Tier 1" when I have 15 merged PRs?
GitHub awards *Pull Shark Tier 2* when you reach **16** merged PRs. Having 15 merged PRs means you are still officially Tier 1 (Bronze). GitVerse highlights this exact gap: `Current: 15 / 1 more needed to reach Tier 2 (Silver)`.

### Q3: How do I get the Galaxy Brain badge?
You must participate in repositories with **GitHub Discussions** enabled. When community members or repository maintainers explicitly mark your response as the **Accepted Answer**, GitHub registers this towards the Galaxy Brain badge (Tier 1 requires 2 accepted answers).

### Q4: Can I embed GitVerse badges in my GitHub README?
**Yes.** On the web report page, click the **Copy Markdown** button. It provides an embeddable markdown badge snippet linking directly to your live, verified profile analysis.

### Q5: Who maintains GitVerse?
GitVerse is created and maintained by **Vicky Patel** and a global community of open-source contributors. For inquiries or questions, reach out at **`vicky.patel.work@gmail.com`**.
