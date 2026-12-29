# GitHub Profile Settings & Pinned Repositories Runbook

## 1. Exact Profile Fields (Bain & Company Live Edition)

- **Name:** `Saksham Wadhwa`
- **Bio (`141` chars):**
  ```text
  Specialist @ Bain & Company | Ex-Deloitte & Ex-Gulaq | Founder @ AKMERA Studio & Kadam.health | 2TB+ BigQuery & AI | 3x Cloud & BI Certified
  ```
- **Company:** `Bain & Company · AKMERA · Kadam`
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
  -f bio="Specialist @ Bain & Company | Ex-Deloitte & Ex-Gulaq | Founder @ AKMERA Studio & Kadam.health | 2TB+ BigQuery & AI | 3x Cloud & BI Certified" \
  -f company="Bain & Company · AKMERA · Kadam" \
  -f location="Gurgaon, India" \
  -f blog="https://saksham-wadhwa-0008.github.io"

# Disable busy status badge via GraphQL
gh api graphql -f query='mutation { changeUserStatus(input: { limitedAvailability: false }) { status { indicatesLimitedAvailability } } }'
```

---

## 3. Recommended Pinned Repositories Grid

Pin these repositories in exact priority order from `https://github.com/saksham-wadhwa-0008` ("Customize your pins"):

1. `saksham-wadhwa-0008/saksham-wadhwa-0008.github.io`: Interactive portfolio, Kadam showcase, AKMERA client studio, and live resume
2. `saksham-wadhwa-0008/sql-interview-frontier`: Interactive SQL practice arena and auto-grader (22 BigQuery/T-SQL/ANSI challenges, 6 tracks)
3. `saksham-wadhwa-0008/ipo-gmp-tracker-extension`: Manifest V3 Chrome Extension with GMP trend modal and 15 Node tests
4. `saksham-wadhwa-0008/saksham-wadhwa-0008`: GitHub profile README and custom Camo-safe dual-theme animated SVGs
