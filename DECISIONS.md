# DECISIONS (solidworks-mcp)

Why this repo works the way it does. Append only: never edit or delete an entry; a new entry supersedes an old one.
Read every session (session-start) and before changing behavior. How-to rules live in `AGENTS.md`, `CONTRIBUTING.md` and `.claude/rules/`.

## Entry format

```
## ADR-NNN: <title> (YYYY-MM-DD)
- Status: proposed | accepted | superseded by ADR-NNN
- Context: <why this came up>
- Decision: <what we do>
- Rejected: <options not taken, and why>
- Supersedes: <ADR-NNN or none>
- Reopen if: <what would make us revisit it>
```

## Entries

## ADR-001: C# engine is the base; Python server is a porting reference (2026-12-07)
- Status: accepted
- Context: Daniel wanted the best of `soheil-mp/solidworks-mcp` (C#, 161 tools) and `hjbaard/SolidWorks-MCP` (Python, 95 tools) in one repo. Two languages cannot be blended line by line.
- Decision: The C# engine is the repo root, with upstream history kept. The Python server sits read-only under `reference/hjbaard-solidworks-mcp/`; its unique tools (mesh compare, printability checks, threads, slots, text on faces) get ported to C#.
- Rejected: Python as base (porting 100+ C# tools is far more work); running both servers side by side (overlapping tools confuse the agent).
- Supersedes: none
- Reopen if: the C# engine fails badly on SOLIDWORKS 2026. It was only tested upstream on 2025 SP1.2; the Python server was proven on 2026.

## ADR-002: Write access is on by default (2026-12-07)
- Status: accepted
- Context: The point of the server is AI help with design, which needs to create and change geometry.
- Decision: No read-only default mode. The engine's own guards stay: it only edits documents it created or the owner allowed, and it backs up before overwriting.
- Rejected: Read-only by default with a switch for writes.
- Supersedes: none
- Reopen if: an agent damages owner work despite the ownership guards.

## ADR-003: Desktop COM first; browser control is a fallback only (2026-12-07)
- Status: accepted
- Context: The desktop API rides on the running, signed-in SOLIDWORKS, so no login work is needed. No public API was found for xDesign or xShape. The 3DEXPERIENCE REST services manage data only and cannot create geometry.
- Decision: Design goes through the desktop COM API. Browser automation is used only for xDesign and xShape, in its own browser window. No 3DEXPERIENCE REST half. The agent never takes the owner's keyboard or mouse.
- Rejected: REST web services as the dashboard route; browser automation as the main route.
- Supersedes: none
- Reopen if: Dassault ships a public API or MCP server for xDesign, xShape or SOLIDWORKS.

## ADR-004: The agent gets its own SOLIDWORKS instance (2026-12-07)
- Status: proposed
- Context: Daniel wants to keep working while agents run jobs, and to run several jobs at once. Upstream attaches to the one running instance and refuses to start a second.
- Decision: Add an instance manager that starts and tracks agent-owned SOLIDWORKS processes by process ID, separate from the owner's session.
- Rejected: Sharing the owner's instance (it changes the active document under the owner).
- Supersedes: none
- Reopen if: the license refuses a second instance, or the proof test shows focus stealing that cannot be fixed.

## ADR-005: Personal project, private repo (2026-12-07)
- Status: accepted
- Context: Daniel said this is for his Makers license and personal projects.
- Decision: The repo is private under the `living-relation` account. Employer work stays out of it.
- Rejected: Public repo from day one.
- Supersedes: none
- Reopen if: Daniel decides to publish it or use it under a commercial license.
