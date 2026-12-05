# My version of t3code (fork)

A record of changes that I want to preserve across every merge. **I do not want** telemetry, Tailscale support, GitHub workflows, mobile features, T3 Connect, Clerk, DPoP, agent feedback, the GitHub star prompt, OTLP export, or the shared task cache (`infra/task-cache`).

## Commits

| Hash      | Data       | Commit                                                          |
| --------- | ---------- | --------------------------------------------------------------- |
| 7e26234f2 | 2026-09-08 | feat(telemetry): remove telemetry                               |
| dfde2babc | 2026-09-13 | feat(remote)!: remove Tailscale support                         |
| 9efa889fc | 2026-09-14 | feat(github): remove github workflows                           |
| cd0d161d9 | 2026-09-20 | refactor(connect)!: remove T3 Connect from server and contracts |
| 837b7e0c1 | 2026-12-04 | refactor(auth)!: remove DPoP and fix merge errors               |

## Merge rules

- `.md` files and docs: use the version from `main`.
- The fork does not modify existing product features, it only removes some. Tests: take the version from `main` and discard ours. Delete the tests that reference removed code. All remaining tests must pass.
- Conflicts in removed files (modify/delete): keep them removed.
- `pnpm-lock.yaml`: exclude the `packages/tailscale` importer.
- Some classes or methods are part of the module we want to remove, but may be preserved if they are used by the features we wish to retain.
- DPoP: keep removed `apps/server/src/auth/dpop*.ts`, `apps/server/src/auth/replayMarkers*.ts` and `packages/shared/src/dpop*.ts`, plus the proof, token renewal and socket handoff code in server, contracts and client runtime.
- DPoP leftovers to preserve: `jkt: Schema.optionalKey(Schema.Never)` in `SessionStore.ts` and `proof_key_thumbprint IS NULL` in `AuthPairingLinks.ts` (key-bound tokens and codes must stay rejected), the `dpop-access-token` literal, database columns and migrations (existing data), and `dpop` redaction in logs.
- Without Tailscale, `DirectEndpoints` has only `resolve`. Replace calls to `resolveAvailable` from `main`.
- Client connection params carry no owner or telemetry values (`readClientOwnerParams` is removed).
- OTLP: keep removed every exporter, the endpoint settings and environment variables, and `ProcessGroupMetrics`. Keep the local trace files and the browser route `/api/observability/v1/traces`, which only records into them.

## How to merge the main branch

1. `node scripts/merge-main.mjs` runs `git merge --no-commit main`, removes everything that the `dev` branch keeps removed (defined in the `REMOVED` list within the script), preserves the `dev` branch's `pnpm-lock.yaml`, and outputs a list of the remaining files.
2. Manually resolve the listed files, following the "What to keep removed" guidelines and the standards below.
3. Run `pnpm install --no-frozen-lockfile --ignore-scripts`, run `vp run typecheck` and fix every error (the build does not check types, so a call to removed code only fails at runtime), then `git add -A`.
4. Run `git commit`. The hook will execute `vp lint` and `knip` on the staged files; any new failures are almost always due to imports or exports that were only used by the code that has been removed.
5. Log the merge in the "Main branch merge history."

The following local configurations have already been applied: `merge.renameLimit=20000` (to prevent rename detection from failing when many files are involved) and `rerere.enabled=true` (to reuse previous conflict resolutions). The following folders are kept removed in the `dev` branch: `.github`, `.claude`, `.cursor`, `.agents`, and `.devcontainer`; the `.repos/` directory is included in `.gitignore` (use `vpr sync:repos` instead). The `ci-changes.cjs` file is located in `scripts/lib/`. Please update the `REMOVED` list in the script whenever additional areas are removed.
