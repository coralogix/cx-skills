# Live progress page

A private web page the user keeps open while the skill works. It shows the four phases as a track, what is happening now, the decisions made, the files changed, the test run and the checks. The page is a view of work the skill already does. It never adds a step, a question or a pause.

## Pick the mode

The same file works in two modes. Pick the first that applies:

| Mode | When | How the user sees it |
|---|---|---|
| **Hosted** | The agent has a tool that publishes an artifact or a hosted HTML page (Claude Code signed in to claude.ai, the Claude apps) | A private link that updates when the page is republished |
| **Local file** | No such tool, but the agent runs on the user's own machine with a desktop: Cursor, Copilot in VS Code, Claude Code without artifacts, other coding agents | The file opens once in the user's default browser and reloads itself every 5 seconds until the work is done |
| **Off** | Neither: CI, `claude -p` or another headless run, a remote or SSH session, a container or cloud sandbox, no display (`$CI` set, or Linux with no `$DISPLAY` / `$WAYLAND_DISPLAY`) | Nothing; skip this whole file and say nothing about it |

A step that fails (publish, or opening the browser) is retried once. After that, the page is dropped for the session, and the report's *Could not check* line says so in a few words. A page problem never stops or delays the work.

## When to open it

Open the page **after the four Assess questions are answered**, not before. The repo discovery and tenant preflight are quick and end in questions the user answers in the chat; opening the page earlier would send the user to the page and straight back to the chat. Once the answers are in, the long stretch of work starts (Instrument, Run, Verify), and the user can watch it from the page.

- Full flow: set the page up right after the user answers the Assess questions, before the first step of Instrument. Its first state already holds the preflight `facts`, the `decisions` and phase 1 `done`.
- Verify-only mode (no questions): set it up right after the tenant preflight, before the canonical queries.
- A question asked before the page exists (which cx profile, the cx onboarding) is answered in the chat as usual; it does not open the page early.

## Set it up (once)

1. Copy `assets/progress-page.html` from this skill into a temporary folder outside the user's repo, for example `${TMPDIR:-/tmp}/ai-center-progress-<app>.html`. Never write it into the repo: it is not part of the integration, and the user did not ask for a new file there.
2. Replace the whole JSON block inside `<script type="application/json" id="cx-progress">` with this run's state (schema below). Drop `"sample": true`.
3. Show it:
   - **Hosted:** publish the page with the title `AI Center: <app>` (or `AI Center check: <app>` in verify-only mode). Keep the returned page id and version.
   - **Local file:** open the file once in the default browser: `open <file>` on macOS, `xdg-open <file>` on Linux, `start "" "<file>"` on Windows (PowerShell: `Start-Process <file>`). Open it only this once; the page reloads itself after that.
4. Tell the user in one line: "Thanks, that's all I need for now. Follow along here; it will tell you if I need you again: <url or file path>". Then go straight on with Instrument (or the Verify queries).

## Update it at milestones, not on every step

Republish the page after each of these events, and only these:

| Event | What changes |
|---|---|
| Page set up (after the Assess answers) | `facts`, `decisions`, phase 1 `done`, phase 2 `active`, log lines for preflight and answers |
| Any question for the user, or anything the user must do | `ask` (see below), `status: "waiting"` |
| The user answered or did it | `ask` removed, the answer in `decisions`, `status: "running"` |
| Span source chosen per call path | `sources` |
| Code and config changed, tests run | `files`, phase 2 `done` |
| Who-runs question, or waiting for the user's run | `status: "waiting"`, `run.who`, `run.marker`, `run.entry` |
| Probe started / finished | `run.start` / `run.end` |
| First spans arrived | log line with the span count |
| Gates graded (each round) | `gates` |
| Gap list sent back to Instrument | phases go back: Instrument `active`, Verify `todo`; `status: "failed"` while fixing |
| Verdict | `headline` is the report's verdict line; `findings`, `fine`, `unchecked`, `next`, `links`; `status: "done"` |

Update the page **before** a pause (a question, the user's run, a long probe wait), so the page says what is needed while the user is away. Never update it inside a wait loop. Never stop or ask about the page itself.

## Questions after the page is open

The user is now watching the page, not the chat, so every later question goes to both places, in this order:

1. Set `ask` on the page and republish: `{"title": "...", "items": ["..."], "where": "..."}`. `title` says in a few words what is needed ("Two answers needed before I run the app"); `items` are the questions or steps in the same plain words as in the chat, one line each; `where` names where to reply ("the Claude Code chat", "the Cursor agent panel"). The page then shows a full-width banner at the top telling the user to go back to the agent, lists the items, and marks the browser tab, so it is seen from another tab too.
2. Ask in the chat exactly as the skill says (structured question tool or a short numbered list). The page cannot take answers: it only points to the chat.
3. When the answer arrives, remove `ask`, record the answer in `decisions` and republish before going on.

This covers every pause after the page is open: the who-runs question, the credentials and dependency preflight, the user-run checklist and its done signal, approval for a package upgrade, a fifth question about a shared resource, and a BLOCKED run waiting for the user. Never put a secret value in `ask`; name the variable and the file it goes in.

## How to update

Change only the JSON block. Never edit the HTML or CSS around it.

- **Hosted:** edit the JSON block in the local copy, then republish the whole file to the same page with the version from the last publish. Prefer a publish-from-file tool where there is one. A small text-replace tool also works if `old_text` is the exact current JSON block. On a version conflict, read the page again, apply the change to what is live and retry once.
- **Local file:** write the new version to a sibling temp file, then move it over the open file (`mv -f new old`; PowerShell `Move-Item -Force`), so a reload never reads a half-written file. Never reopen the browser. Once `status` is `"done"`, the page stops reloading.

## Never on the page

The page is uploaded to the user's account, so it holds no secrets and no payloads:

- No API keys, tokens or header values. Name an env var (`CORALOGIX_SEND_YOUR_DATA_KEY is set`), never its value.
- No prompt, response or tool-call content, and no `gen_ai.input.messages` / `gen_ai.output.messages` values. The G2 evidence on the page is "user message with the probe marker found in input messages", not the text. The quoted prompt goes in the chat report only.
- No personal data: user ids, emails or names from spans. Counts and the probe marker are fine.
- File paths, `path:line: VAR=value` lines for switches (never secrets), span counts, model names, providers, trace ids and the "View in Coralogix" URL are fine.

A hosted page starts private to the user. The skill never shares it and never suggests sharing it. A local file stays in the temp folder; the skill never copies it elsewhere.

## State schema

All text is plain language for the user, as in the report: product terms, gate ids only in parentheses.

| Field | Type | Content |
|---|---|---|
| `app`, `subsystem` | string | `cx.application.name` and `cx.subsystem.name` once known |
| `mode` | `"full"` \| `"verify-only"` | verify-only marks Assess, Instrument and Run `skipped` |
| `headline` | string | one sentence: where things stand now; at the end, the report's verdict |
| `status` | `"running"` \| `"waiting"` \| `"blocked"` \| `"failed"` \| `"done"` | `waiting` = needs the user; `blocked` = stopped for a reason outside the instrumented path (Run rule 21) |
| `now` | string | the current step, or exactly what the user needs to do |
| `ask` | `{title, items[], where}` or absent | only while waiting for the user; drives the "go back to the agent" banner; removed once answered |
| `updated` | ISO-8601 UTC | time of this publish, from `date -u +%Y-%m-%dT%H:%M:%SZ` |
| `phases` | 4 × `{name, state, note}` | `state`: `todo` \| `active` \| `done` \| `skipped` \| `failed`; names Assess, Instrument, Run, Verify |
| `facts` | `[{label, value}]` | tenant and region, profile name, archive connected, registration, maturity path, environments |
| `decisions` | `[{what, value, by}]` | the four answers (`by: "you"`) and *Decisions I made* (`by: "skill"`) |
| `sources` | `[{path, source, rung, shape}]` | span source per call path, with version; `shape` New \| Legacy |
| `files` | `[{path, change}]` | each file changed, one short line each; switch lines as `path:line` |
| `run` | `{who, entry, marker, start, end}` | entry point with its label if it is a dev shortcut; window as absolute UTC |
| `gates` | `[{id, tier, name, result, evidence}]` | `tier` MUST \| SHOULD \| IF-APPLICABLE; `result` PASS \| FAIL \| BLOCKED \| N/A \| PENDING; evidence as one short line with counts, never payloads |
| `findings` | `[{severity, text, owner}]` | the report's findings table; severity blocking \| should fix \| nice to have |
| `fine`, `unchecked`, `next` | string | the report's *Already fine*, *Could not check* and *Next* lines |
| `links` | `[{label, url}]` | https only: the "View in Coralogix" URL, docs pages used |
| `log` | `[{t, text}]` | one line per milestone, oldest first, at most 30 (drop the oldest) |

The page and the chat report say the same thing. The report stays the deliverable (Rule 18); the page is its live view.
