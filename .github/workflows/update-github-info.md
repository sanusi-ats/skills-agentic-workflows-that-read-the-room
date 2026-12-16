---
name: update-github-info
description: Review recent GitHub Blog and Changelog updates and propose a website content refresh.
intent: Keep the GitHub Info website practical and current with recent official GitHub Blog and Changelog updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch: 
  github:
    mode: gh-proxy
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    draft: false
    if-no-changes: "warn"
---

# Update GitHub Info

Review the repository guidance and prepare a concise update to the GitHub Info website.

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Fetch and inspect https://github.blog/latest/ and https://github.blog/changelog/.
3. Read `site/content/github-info.md` and identify practical, accurate additions or revisions supported by those sources.
4. Update only `site/content/github-info.md`. Keep summaries short and practical, mention the GitHub Blog or GitHub Changelog as the source for sourced changes, and avoid unsupported claims or duplicating existing themes.
5. If the content would not change meaningfully or the new sources do not add a reliable update, emit `noop` and do not open a pull request.
6. Otherwise, use `create-pull-request` to open a pull request for Mona to review. In the title and body, clearly describe the proposed website changes and cite the source URLs used.
