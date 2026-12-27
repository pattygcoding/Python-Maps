# AGENTS.md

This repository follows **AI Rules**, the engineering standards at
https://github.com/pattygcoding/Pattygcoding-Agent-Standards (local: `/root/Pattygcoding-Agent-Standards/README.md`).
Hermes: load the `pattygcoding-web-standards` skill before any code/UI/copy change.

Before making changes, read the relevant folders there:

- Any UI change: `accessibility/README.md`, `design/README.md`, `design/avoiding-ai-ui-slop.md`, `frontend/README.md`
- Security-sensitive change: `security/README.md`, `security/csrf.md`, `security/multi-tenancy.md`, `security/file-uploads.md`, `security/supply-chain.md`, `security/shell-execution.md`, `security/crypto.md`, `security/webhooks.md`
- API change: `api/README.md`, `api/rate-limiting.md`, `api/versioning.md`
- Copy change: `i18n/README.md`
- Data/schema change: `database/README.md`, `database/performance.md`, `database/row-level-security.md`
- Payment/webhook change: `payments/README.md`, `payments/paddle.md`
- New dependency: `security/supply-chain.md`
- Deploy/CI change: `git-and-ci/README.md`
- Images/fonts/video/music/product names (copyright/DMCA): `legal/ip-and-copyright-safety.md`
- Anything autonomous/iterative, or how to prompt/self-review: `ai/agent-loops.md`, `ai/pitfalls.md`, `ai/meta-prompting.md`, `ai/proper-practice.md`
- Email change: `email/README.md`
- Logging/monitoring change: `observability/README.md`
- Jobs/queues/cache change: `jobs/README.md`
- Privacy/consent change: `privacy/README.md`
- Production incident: `ops/README.md`

## Before claiming done

- Run the repo's typecheck, lint, tests, and production build; verify the live result where the repo deploys.
- Self-review the diff against the relevant AI Rules checklists (`ai/meta-prompting.md` self-review + red-team prompts) with `file:line` findings; fix before reporting, and state plainly anything that couldn't be run.

## Non-negotiables in this repo

1. Do not weaken, skip, or delete tests to make a run pass.
2. Never commit secrets; never add an unvetted dependency.
3. User-facing strings live in the repo's English locale file (`en.json` or `en_us.json`) only; do NOT touch other locale files unless the task is to translate.
4. No default AI gradients (blue/purple/cyan), no emojis in the UI or docs, no random web fonts. No font stacks the AI Rules ban (Inter, Geist, Space Grotesk, IBM Plex Mono, JetBrains Mono).
5. Validate all input server-side; enforce authz per object; never emit raw HTML from user input.
6. No silent `catch` returning empty/fake data. Fail loudly with structured errors.
7. Commit locally as part of finishing. GitHub push window (strict): no pushes or deploys to Patrick's GitHub account from 9:00 AM to 5:00 PM Eastern, Mon-Fri (weekends/before 9:00 AM fine). Hold pushes during the window and push/deploy at 5:05 PM ET or later. Verify the live result when deploying.
8. Respect the stop conditions and caps in `ai/agent-loops.md`; small, scoped diffs only.

## Repo-specific overrides

<!-- Fill in when the repo takes shape: package manager, commands (typecheck/lint/test/build),
deploy target and how to verify it, i18n file path, files not to touch. -->
