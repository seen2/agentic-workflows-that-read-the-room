---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule: daily
permissions:
  contents: read
  metadata: read
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
tools:
  edit:
  web-fetch:
  bash: false
  cli-proxy: false
  github:
    toolsets: [repos]
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes. Use the GitHub repository API `get_file_contents` tool to read this note and any repository guidance or reference files, supplying this repository and the requested path. Do not use terminal, CLI, or sandboxed commands to read repository guidance or reference files. Do not use those commands for any other task either.

Use web-fetch to review:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Use relevant, verifiable information from the listed sources. Treat Awesome Copilot as a community collection, verify guidance against official GitHub references where practical, and attribute it clearly. Update `site/content/github-info.md` with concise, practical guidance for developers, preserving Mona's editorial direction and including source context for information from the GitHub Blog or GitHub Changelog. Make no changes to other files.

Open a pull request for Mona to review using the configured `safe-outputs` `create-pull-request` output. Use a pull request title that mentions Mona or GitHub Info, explain the source-backed content change, and do not write directly to `main`. If none of the sources supports a useful update, leave the file unchanged and call `noop` with a brief reason.
