---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
engine:
   id: copilot
   copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:
- `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/

Update `site/content/github-info.md` with concise,
practical updates for readers and include source context when content comes
from the GitHub Blog or GitHub Changelog.

Include all changed files in the pull request, including this workflow markdown and its compiled `.lock.yml` file. Use the existing `create-mona-updater` branch and push the latest commits there. Open a pull request into `main` if one does not already exist, with the exact title "Create Mona website updater workflow". Do not write directly to `main`; rely on `safe-outputs` with `create-pull-request`.