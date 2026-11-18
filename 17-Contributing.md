# 17. Contributing & Contributor Journey

> **How to Contribute to GitVerse: Guidelines, Code Standards, and Community Values**

---

## 🤝 Welcoming All Contributors

GitVerse is an open-source project licensed under the permissive **MIT License**. We welcome contributions from developers of all skill levels, from first-time open-source contributors fixing documentation typos to seasoned Go engineers architecting new scraping pipelines.

- 🏷️ **Good First Issues**: We maintain a dedicated collection of curated [good first issues](https://github.com/TheVicky1/GitVerse/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) designed to be resolved in under an hour.
- 🎃 **Hacktoberfest Ready**: GitVerse actively participates in Hacktoberfest and open-source celebrations.
- ⚡ **Fast Reviews**: We commit to reviewing pull requests within **24 hours**.

---

## 🛣️ Step-by-Step Contribution Flow

```mermaid
graph LR
    Fork[Fork & Clone] --> Branch[Create Feature Branch]
    Branch --> Code[Write Code & Tests]
    Code --> GenDocs[Run make gendocs]
    GenDocs --> Commit[Conventional Commit]
    Commit --> PR[Open Pull Request]
    PR --> Review[Automated CI & Code Review]
    Review --> Merge[Merged to main!]
```

### 1. Find or Propose an Issue
Browse the [Issue Tracker](https://github.com/TheVicky1/GitVerse/issues). If you have an idea for a new feature or notice a bug, please open an issue first to discuss the design before submitting code.

### 2. Branch Naming Conventions
Use descriptive branch names:
- `feat/badge-svg-exporter`
- `fix/starstruck-tier-boundary`
- `docs/clarify-quickdraw-rules`

### 3. Conventional Commit Messages
We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat(engine): add support for fine-grained personal access tokens`
- `fix(scraper): handle empty discussion answer nodes gracefully`
- `docs(wiki): update pull shark tier 4 threshold documentation`
- `test(catalog): add unit test asserting all badge asset URLs are HTTPS`

### 4. Running Verification Checks
Before pushing your branch, ensure all tests pass and static pages are in sync:
```bash
make test
make gendocs
git diff --exit-code site/
```

---

## 📜 Code of Conduct

All contributors and participants are expected to adhere to our [Code of Conduct](https://github.com/TheVicky1/GitVerse/blob/main/CODE_OF_CONDUCT.md), fostering an inclusive, welcoming, and harassment-free environment for everyone.
