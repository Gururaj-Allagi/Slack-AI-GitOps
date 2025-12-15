# Slack-AI-GitOps
**🚀 What this project does**

This project demonstrates a production-style bot that automates Git workflows using Slack commands with AI assistance:

* Trigger Jenkins pipelines from Slack (conversational CI/CD).
* Raise PRs and assign reviewers via Slack.
* AI-assisted merge conflict resolution (file-by-file; falls back to heuristics).
* AI code review comments posted on PRs (security, tests, performance, style).
* Safe rollback via PR (controlled resets, no force-pushing protected branches).
* Always-PR merge policy (no direct pushes to main).


#✨ Key Features


**Slack Commands**

* merge ui-staging -> main → Creates a resolved merge branch and raises a PR.
* raise-pr ui-staging -> main --assign @alice,@bob → Raises PR and assigns reviewers.
* review-pr 123 → AI posts review comments on PR #123.
* rollback branch hotfix to abc123 --new-branch rollback/hotfix-<date> → Safe rollback PR.



**AI Merge Resolution**

* Detects conflict markers and resolves content using OpenAI.
* If AI is unavailable or cautious, uses path-based heuristics (OURS for tests/config, THEIRS for src/frontend).
* Runs as part of a temporary merge branch and only merges via PR.



**Audit & Safety**

* Always PR (no direct pushes to protected branches).
* Audit logs stored under ops-logs/.
* Branch protections and CODEOWNERS recommended.

#  🏗️ Architecture
<img width="640" height="173" alt="image" src="https://github.com/user-attachments/assets/5b8b7712-b613-421d-a9d7-f2e75f4dbe39" />


**Design principles**

* Prefer PR-based merges; no direct pushes to main.
* Use AI for conflicts; fallback to heuristics; if still risky → raise conflict PR.
* All actions are reversible and audited.

# 🧠 AI Conflict Resolution & Review


**Conflict handling**

Detects <<<<<<<, =======, >>>>>>> markers.
Uses AI (OpenAI) to output the resolved file content.
If AI is disabled/unavailable, uses heuristics:

Prefer THEIRS for src/, frontend/
Prefer OURS for tests/, config/, infra/





**PR Review**

* Bot fetches file patches and posts concise bullets:
* security, tests, performance, style
* Single PR comment to avoid spam.

**📊 Audit Trail**

Every operation writes a JSON log to ops-logs/:

* merge_pr-<timestamp>.json
* merge_conflict_pr-<timestamp>.json
* raise_pr-<timestamp>.json
* review_pr-<timestamp>.json
* rollback_pr-<timestamp>.json




**🧰 Tech Stack**

Python, Slack Bolt, GitPython, PyGithub
OpenAI (AI merge resolution & PR review)
Jenkins (CI gate)
GitHub CODEOWNERS (review assignment)
