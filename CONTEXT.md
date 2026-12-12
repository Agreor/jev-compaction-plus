---
name: jev-compaction-plus
purpose: Claude Code plugin that compacts a full session in under a second by having Jev move old tool results to a drawer file instead of summarizing.
keywords: [jev, compaction, compact, claude code plugin, drawer, context window, typesafe, preservation, precompact]
search: [docs/]
---
# jev-compaction-plus - where things live

ICM root map: routes, holds no content. Keep it under 60 lines.

## Purpose

A Claude Code plugin (self-maintained fork of tamaratran/fast-jev-compaction). On /compact or
auto-compact, Jev keeps or drops each old tool result; dropped ones go to `.jev-drawer/`.

## Current Goal

Keep the fork working; no feature work is planned.

## Status

active - 2026-10-26

## ICM parts

- technical: `src/` the compactor library (compact, request, messages, state)
- technical: `hooks/` Claude Code function hooks and `hooks.json` (plugin layout, path fixed)

## Where things live

- Install, settings, results, limitations: `README.md`
- Agent rules and routing: `AGENTS.md` (not created yet)
- Terms: `GLOSSARY.md`. Decisions: `docs/adr/` (both created lazily).
- Current state, workstreams, open questions: `docs/status.md`
- Standing constraints and things not to do: `docs/rules.md`
- Plugin layout is fixed by Claude Code: `.claude-plugin/`, `hooks/`, `dist/`; do not move them.
