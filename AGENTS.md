# Agent and contributor rules

Read `.claude/skills/vns-coding-and-release-rules/SKILL.md` before writing code, opening a pull request or releasing. It holds the company rules.
This project was written before them: new work follows them, and old code is not rewritten in passing.

## This project

- Tests: `npm ci`, then `npm test` (Jest). They pass on Node 24.
- Node: the workflows still use Node 16, which no longer gets security updates, because the documentation tools (`jsdoc` and its helpers) fail on Node 24.
- Docs: run `npm run docs` on your branch and commit the result. The pipelines no longer commit for you.
- Publishing: a GitHub release publishes the package.
