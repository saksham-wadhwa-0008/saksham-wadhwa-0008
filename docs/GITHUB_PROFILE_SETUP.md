# GitHub Profile Settings & Pinned Repositories Runbook

> Note: The active `gh` CLI token on this workstation holds scopes `gist, read:org, repo` (without `user`). Update the profile metadata below either via the GitHub Settings UI (`https://github.com/settings/profile`) or after running `gh auth refresh -s user`.

---

## 1. Exact Profile Fields

- **Name:** `Saksham Wadhwa`
- **Bio (`145` chars):**
  ```text
  Senior BI & Data Engineer @ Gulaq by Estee | Co-Founder @ Kadam | Founder @ AKMERA Studio | Ex-Deloitte (2TB+ BigQuery) | 3x Cloud & BI Certified
  ```
- **Company:** `Gulaq by Estee · Kadam · AKMERA`
- **Location:** `Gurgaon, India`
- **Website:** `https://saksham-wadhwa-0008.github.io`
- **Social Account 1:** `https://www.linkedin.com/in/saksham-wadhwa-/`
- **Social Account 2:** `https://kadam.health`
- **Busy / Limited Availability Badge:** Set to **OFF** (`indicatesLimitedAvailability: false`)

---

## 2. Optional CLI Update (After `gh auth refresh -s user`)

```bash
gh auth refresh -s user

gh api -X PATCH /user \
  -f name="Saksham Wadhwa" \
  -f bio="Senior BI & Data Engineer @ Gulaq by Estee | Co-Founder @ Kadam | Founder @ AKMERA Studio | Ex-Deloitte (2TB+ BigQuery) | 3x Cloud & BI Certified" \
  -f company="Gulaq by Estee · Kadam · AKMERA" \
  -f location="Gurgaon, India" \
  -f blog="https://saksham-wadhwa-0008.github.io"

# Disable busy status badge via GraphQL
gh api graphql -f query='mutation { changeUserStatus(input: { limitedAvailability: false }) { status { indicatesLimitedAvailability } } }'
```

---

## 3. Recommended Pinned Repositories Grid (6 Slots)

Pin these repositories in exact priority order from `https://github.com/saksham-wadhwa-0008` ("Customize your pins"):

1. `saksham-wadhwa-0008/saksham-wadhwa-0008.github.io`: Interactive portfolio, Kadam showcase, AKMERA client studio, and live resume
2. `saksham-wadhwa-0008/sql-interview-frontier`: Interactive SQL practice arena and auto-grader (22 BigQuery/T-SQL/ANSI challenges, 6 tracks)
3. `saksham-wadhwa-0008/ipo-gmp-tracker-extension`: Manifest V3 Chrome Extension with GMP trend modal and 15 Node tests
4. `saksham-wadhwa-0008/saksham-wadhwa-0008`: GitHub profile README and custom Camo-safe dual-theme animated SVGs
5. *(Optional private/org showcase if showcasing private activity)* Keep private contributions visible under **Contribution settings -> Include private contributions on my profile** so Kadam's `1,081` commits and AKMERA client repositories (`KRIPTI`, `Blush Hair & Beauty`, `LandMyProject`) reflect accurately on your contribution heatmap without exposing private code.
