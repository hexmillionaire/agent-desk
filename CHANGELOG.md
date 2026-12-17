# Changelog

## 0.4.4 — 2026-12-17

- Security: Git and filesystem failures no longer reach the browser verbatim. Their text names absolute local paths, so the server now logs it to its own terminal and returns a generic message. Validation messages are unchanged, and a duplicate task ID returns "A task with this ID already exists."
- Add a Dependabot configuration so the pinned GitHub Actions receive update PRs.

## 0.4.3 — 2026-12-09

- Update the vendored Agent Lanes core to 0.4.3. `vendor/source.json` and `vendor/README.md` now record the upstream commit SHA instead of a tag, which could be moved.
- On a Node.js older than 24.8.0 the CLI now stops with a short message naming the required and the running version and how to update, instead of a syntax or import error. The entry file `bin/agent-desk.mjs` is a small guard that loads `bin/agent-desk-cli.mjs` after the check.
- Releases publish from `.github/workflows/publish.yml` on a version tag, using npm trusted publishing (OIDC, no stored token) with a provenance attestation.

## 0.4.2 — 2026-10-28

- Vendor the 0.4.2 shared core with bounded task reads, strict UTF-8 decoding and observed file-change checks.
- Validate current patched Node 24 and Node 26 LTS while retaining the Node 24.8 functional minimum.
- Security: the dogfood policy denies `.github/workflows/**` in every lane. GitHub runs a `pull_request` workflow from the PR head, so a lane that may edit workflow files can rewrite the scope check that gates it and still report green.
- The scope workflow pins the reviewed Agent Lanes 0.4.2 engine, including the deny, ignored-path and symlink hardening.
- Security: re-vendor the Agent Lanes core from the `security/audit-fixes` branch: deny patterns also match case-folded, NFC-normalised paths; local audits ignore the global Git excludes file and report entries hidden by repository ignore rules in a new `ignored` field; `parseRawDiff` is exported.
- Task details list entries ignored by repository rules below the audited changes.

## 0.4.1

- Update the vendored Agent Lanes core to 0.4.1: deny patterns now also match hidden files and directories.
- Send `Cross-Origin-Resource-Policy` and `Cross-Origin-Opener-Policy`, and add `object-src 'none'` and `form-action 'none'` to the CSP.
- Add `--version`; reject empty or malformed `--port` values and config entries without a `path` string.
- Add `llms.txt` and npm `homepage`/`bugs` metadata.

## 0.4.0

- Display saved allow/deny paths and the full captured base in task details.
- Preview and explicitly apply per-repository data-only scope templates.
- Review original/current/draft note conflicts, merge independent edits and require explicit overlapping choices before saving again.
- Use core revision checks under cross-process writer coordination; preserve drafts on occupied-lock errors.


## 0.3.0

- Share overlapping overview audits, collect up to two repositories concurrently, and invalidate snapshots after writes.
- Preserve newer note/create drafts and keep delayed saves or handoffs from affecting a different task.
- Keep refresh/session errors visible, preserve keyboard focus, and refresh audits while notes are being edited.
- Update the shared engine to 0.3.0 and verify its version and hash in CI.

## 0.2.0

- Browser task creation and state, agent label, summary, and next-step editing.
- Same-origin authenticated writes, body limits, field allowlists, and stale-save conflicts.
- Automatic refresh every ten seconds while visible, with pause and draft preservation.
- Read-only launch option; sample mode stays read-only.
- Agent Lanes 0.2.0 engine, shared quickstart, and feedback templates.

## 0.1.0

- Local read-only task board across configured repositories.
- Task search, state and attention filters, changed paths, and handoff copy.
- Explicit demo data and empty/error states.
- Loopback Host/Origin restrictions and HTTP integration tests.
