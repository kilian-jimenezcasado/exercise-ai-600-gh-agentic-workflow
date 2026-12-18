# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### Corrected VS Code agent counts in Copilot usage metrics

GitHub fixed a bug that counted Copilot agent edits in VS Code twice in usage metrics. Developer usage has not changed, only how it is counted.

- Reports from December 11, 2026 onward count each VS Code agent edit once, under the agent edit feature.
- Earlier reports, from mid-September through December 10, 2026, still include the double count.
- Billing is not affected.

Source: [GitHub Changelog · December 17, 2026](https://github.blog/changelog/2026-12-18-corrected-vs-code-agent-counts-in-copilot-usage-metrics/)

### New ways to build and test with Copilot in the cloud

Copilot cloud sessions now include a file browser, a terminal, port forwarding, and Tailscale connectivity, all generally available. You can inspect Copilot's environment and test its work without checking out the code locally.

- From an agent session on github.com, click Open workbench, then New workbench tab, then Terminal.
- Forwarded port URLs are private. Only your signed-in GitHub account can open them.

Source: [GitHub Changelog · December 15, 2026](https://github.blog/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/)

### Build once, run on any agent: a practical guide to agent skills

Agent skills capture repeatable engineering work in files your team can review and reuse. Tools, project context, and permissions stay specific to the host that runs the skill.

- Give each skill one clear job, input, and output, keep project configuration out of the skill, and put checks and approval points in the workflow.

Source: [GitHub Blog · November 12, 2026](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/)

## Awesome Copilot workflows

### Weekly Comment Sync

A weekly agentic workflow that finds stale code comments and README snippets and fixes their text. It opens at most one draft pull request, and only when changes are needed.

- Only comments and documentation text change. Executable logic is left alone.

Source: [Awesome Copilot workflows · December 18, 2026](https://github.com/github/awesome-copilot/blob/main/workflows/weekly-comment-sync.md)

### Relevance Check

A slash command that evaluates whether an issue or pull request is still relevant, citing commits, pull requests, and files. Use it to triage old backlog items.

- The workflow posts one comment with a verdict: Still Relevant, Likely Outdated, or Needs Discussion.
- Admins, maintainers, and writers can run it.

Source: [Awesome Copilot workflows · December 18, 2026](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md)

### Daily Issues Report

A scheduled weekday workflow that opens a summary issue with new issues, closed or resolved issues, and stale issues that need attention.

Source: [Awesome Copilot workflows · December 18, 2026](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md)
