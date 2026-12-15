---
name: dvlflow
description: Development workflow rules for ticket-driven work. Use when analyzing an issue-tracker ticket (Jira etc.) or writing its rationale.html, setting up a worktree for a ticket, drafting or creating a ticket (Bug, Task, Story, Epic), or opening a pull request. Triggers on "analyze PROJ-123", "work on ticket", "rationale.html", "create a ticket/bug/story/epic", "open a PR", "dvlflow".
---

# dvlflow

Rules for working on tickets, from first look to pull request. Pick the file that matches the job, read it whole, and follow it.

| Job | Read |
|---|---|
| Set up a worktree for a ticket, analyze a ticket, write `rationale.html` | `workflow.md` |
| Draft or create a ticket (Bug, Task, Story, Epic) | `ticket_creation_rules.md` |
| Commit, push, open a pull request | `pr_creation_rules.md` |

The files are in this skill's folder, next to this file.

## Placeholders

The rules use placeholders (`{board}`, `{xyz}`, `{repo}`, `{wt_root}`, `{remote_url}`, `{PROJECT}`, `{KEY}`, `{base}`). Fill them from, in this order:

1. what the user said in the conversation;
2. the current project's `CLAUDE.md` or notes (board → repo mapping, worktree root, custom field IDs, default branch);
3. the git repository itself (`git remote get-url origin`, default branch).

If a value is still unknown and it matters (a path to create, a project key, a required field), ask the user instead of guessing.

## Rules that always apply

- Project instructions (`CLAUDE.md`) override these files where they conflict.
- Never name an AI as author or co-author of a ticket, commit or PR.
- Show drafts (ticket text, PR text) to the user before creating anything in a shared system.
- PRs are always drafts unless the user explicitly says otherwise.
- Analysis is analysis: no code changes while analyzing a ticket.
