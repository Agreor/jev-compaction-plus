# hooks - Claude Code plugin hooks
Job: `fast-jev.ts` runs on session.compact and turn.complete, calls ../src/, writes drawer files.
`hooks.json` is read by Claude Code at this fixed path. Do not rename or move this folder.
Details: README.md here.
Check: tests/hook.test.ts, tests/fast-jev-compaction.test.ts.
