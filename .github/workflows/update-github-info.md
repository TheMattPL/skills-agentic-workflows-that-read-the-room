---
name: update-github-info
description: Update Mona's GitHub Info page from the latest GitHub Blog and Changelog.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model: router/economy
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    allowed-files:
      - "site/content/github-info.md"
    draft: true
    close-older-pull-requests: true
---

# Update GitHub Info

Update `site/content/github-info.md` with useful, practical information about recent GitHub announcements.

## Required sources

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Fetch `https://github.blog/latest/`.
3. Fetch `https://github.blog/changelog/`.
4. Fetch `https://awesome-copilot.github.com/workflows/`.
5. Use only information supported by those sources and mention the source for each update.

## Update instructions

- Keep summaries short and practical.
- Preserve Mona's existing editorial angle and site structure.
- Add or refresh only relevant GitHub Blog and Changelog information that developers can use.
- Do not invent facts, dates, links, or feature availability.
- Make changes only in `site/content/github-info.md`.
- If the sources provide no meaningful new update, call `noop` with a brief reason and do not create a pull request.

## Pull request

Use the configured `create-pull-request` safe output. Open a draft pull request for Mona to review, with a concise title and body that:

- summarizes the page changes,
- lists the source URLs used, and
- identifies Mona as the intended reviewer.
