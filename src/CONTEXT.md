# src - the compactor library
Job: decide per old tool result keep or drop, write drawer files, return compacted messages.
Files: compact.ts (entry), request.ts (Jev call, TypeSafe or OpenRouter), messages.ts, state.ts, client.ts, types.ts, index.ts.
`assessment/` is the prototype code; its contract is docs/assessment/.
Compiled by tsc to `dist/` (rootDir src); do not edit dist.
Check: `npm test` (tests/).
