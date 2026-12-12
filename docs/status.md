# jev-compaction-plus - status

Moved from PROJECT_CONTEXT.md on 2026-12-12 (ICM split); the root CONTEXT.md routes here.

## Status
- Fork of `tamaratran/fast-jev-compaction`, maintained by Agreor on its own since 2026-10-06.
  No upstream PRs and no automated upstream watching; reassess upstream by hand.
- Shipped: drawer mode, previews for Jev, tiny results always kept, split-reply fix,
  TypeSafe or OpenRouter key.
- `docs/assessment/` holds an opt-in compaction-preservation prototype (Claude Haiku 5.5 or
  GPT-6 Luna compactors). It is an assessment tool, not an enabled replacement for either host's compactor.
- Last change: 2026-10-26 (merge bot sync, #15).

## Where things are
- `src/`: the compactor (`compact.ts`, `request.ts`, `messages.ts`, `state.ts`).
- `hooks/`: Claude Code function hooks (`fast-jev.ts`, `hooks.json`).
- `docs/assessment/`: preservation prototype plan, report and evidence.
- README: results, settings and limitations.

## Current Workstreams
- None active. The preservation prototype in `docs/assessment/` is opt-in and not enabled.

## Open Questions
- None recorded. Upstream is reassessed by hand only (see Status).
