---
name: update-github-info
description: Propose practical, source-linked updates to Mona's GitHub Info page.
intent: Keep Mona's GitHub Info page useful and current with concise, source-linked updates from official GitHub Blog and Changelog posts.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
  pull-requests: read
tools:
  edit:
  web-fetch:
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use
web-fetch to read all of these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select only noteworthy updates that are useful to developers and fit Mona's
editorial angle. Verify every claim against its source, keep summaries short
and practical, and include a direct link to the relevant Blog, Changelog, or
Awesome Copilot workflow for every update. Preserve the existing page's
structure and useful content; avoid duplicate entries. Edit only
`site/content/github-info.md`.

If the sources support a meaningful change, open one pull request for Mona to
review before anything is published. Summarize the changes and link their
sources in the pull request description. Use the configured
`create-pull-request` safe output only; do not write directly to GitHub or
`main`. If an existing update already covers the useful material, or no
meaningful update is supported, call `noop` with a brief reason. If a required
note or source cannot be read, call `report_incomplete` with the missing
evidence and do not propose an unsupported change.
