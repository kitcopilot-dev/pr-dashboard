# Village PR Dashboard 🏘️

A lightweight dashboard for tracking Village-App pull requests. No build step required - just open `index.html` or serve it.

## Features

- 📊 **Real-time stats** - Total PRs, safe merges, DB requirements
- 🏷️ **Smart categorization** - Auto-detects features, fixes, and docs
- 🟢 **Merge safety indicators** - Know which PRs are safe to merge immediately
- 🟡 **DB requirement detection** - Identifies PRs that need PocketBase setup
- ⚡ **Quick merge commands** - Copy-paste `gh pr merge` commands
- 🔍 **Filtering** - Filter by type, safety, or DB requirements

## How It Works

The dashboard fetches open PRs from `kitcopilot-dev/Village-App` using the public GitHub API and categorizes them:

- **🟢 Safe to Merge**: Docs and small fixes that don't need database changes
- **🟡 Needs DB**: Features that require PocketBase collection setup
- **🔵 Review Needed**: Features that should be reviewed before merging

## Usage

### Option 1: Open directly
```bash
open pr-dashboard/index.html
# or
xdg-open pr-dashboard/index.html  # Linux
```

### Option 2: Serve locally
```bash
cd pr-dashboard
npx serve .
# Visit http://localhost:3000
```

### Option 3: Use Python
```bash
cd pr-dashboard
python3 -m http.server 8080
# Visit http://localhost:8080
```

## Quick Merge Workflow

1. Open the dashboard
2. Click the "🟢 Safe to Merge" filter
3. Review the safe PRs (usually docs and fixes)
4. Copy the merge commands from the bottom
5. Paste into terminal

## Rate Limits

This uses the unauthenticated GitHub API (60 requests/hour). For personal use, this is plenty. If you hit limits, wait an hour or add authentication.

## Built By

Kitt 🐾 - Your friendly AI coding companion

---

*Part of the Village Homeschool project*
