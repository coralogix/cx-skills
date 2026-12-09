---
name: claude-code-integration
description: >
  Connect Claude Code to Coralogix AI Center for a whole organization, with the admin at every step. Builds the Claude Code telemetry settings, opens the Claude admin console and says where to paste them, checks that telemetry arrives, then offers the Coralogix hooks for Code Agents ROI: downloads the Coralogix hooks plugin, opens the claude.ai plugin admin page and says how to upload and publish it, and checks the hook spans. For sign-ins that do not sync claude.ai plugins, finds or drafts an MDM deploy script instead.
  Use when asked to connect, set up, or roll out Claude Code telemetry to Coralogix, install the Coralogix Claude Code hooks, set up Code Agents ROI, or adapt the hook deploy script to an MDM tool. Not for GenAI application traces — use ai-app-instrumentation for those.
license: Apache-2.0
allowed-tools: Bash(curl -fsSL -o coralogix-claude-code/*) Bash(claude plugin list*) WebFetch(domain:coralogix.com) WebFetch(domain:github.com) WebFetch(domain:raw.githubusercontent.com) WebFetch(domain:api.github.com) WebFetch(domain:code.claude.com) WebSearch Bash(open *) Bash(xdg-open *) Bash(cx docs *) Bash(cx profiles *) Bash(cx datasets *) Bash(cx metrics *) Bash(cx dataprime *)

metadata:
  version: "0.1.0"
  integration: ai-center
  signals:
    - metrics
    - logs
    - traces
  deployment:
    - macos
    - windows
    - linux
  triggers:
    description: >
      Load when a user wants to send Claude Code telemetry to Coralogix, set up the Claude
      dashboard in AI Center, deliver Claude Code managed settings for Coralogix, install or
      deploy the Coralogix Claude Code hooks, set up Code Agents ROI, or deploy the Coralogix
      hook script with Jamf, Intune, Kandji, or another MDM tool.
    always: false
    keywords:
      - Claude Code
      - Claude Code telemetry
      - Claude Code hooks
      - Code Agents
      - Code Agents ROI
      - managed settings
      - MDM
  docs: https://coralogix.com/docs/integrations/ai-observability/claude/claude-code/
---
# Coralogix Claude Code integration — telemetry, hooks, verify

Takes an organization from no Claude Code data in Coralogix to the full integration: telemetry first, then the optional hooks. The user is usually an admin, not a developer. You cannot click in their consoles, so you prepare each piece, open the page, and say exactly what to paste or upload where. Explain each step in plain words.

| Stage | Result | Who acts |
|---|---|---|
| 1 Ask | Delivery path, region, subsystem | User answers |
| 2 Telemetry | Managed settings with the telemetry `env` block | You build, user pastes |
| 3 Check telemetry | Claude Code metrics in Coralogix | You query |
| 4 Hooks | The Coralogix hooks plugin, published for the organization | You download, user uploads |
| 5 Check hooks | Hook spans in Coralogix | You query |

## Sources
Fetch these when you need them. Never write settings from memory.

| What | Where |
|---|---|
| Telemetry setup, every delivery path | https://coralogix.com/docs/integrations/ai-observability/claude/claude-code/ |
| Hooks setup | https://coralogix.com/docs/integrations/ai-observability/claude/claude-code-hooks/ |
| Hooks plugin | https://github.com/coralogix/ai-agent-instrumentation/raw/master/claude-code/plugin/coralogix-roi-hooks.zip |
| OTLP endpoint per region | https://coralogix.com/docs/integrations/coralogix-endpoints/ |
| Claude managed settings | https://claude.ai/admin-settings/claude-code |
| Claude organization plugins | https://claude.ai/admin-settings/skills?tab=inventory |
| MDM fallback: hook scripts, deploy scripts, `hooks` block | https://api.github.com/repos/coralogix/ai-agent-instrumentation/contents/claude-code/hooks |

## Rules
1. **Keys never in chat.** Never ask the user to paste an API key, and never print one. Files you write keep the `<YOUR_CX_API_KEY>` placeholder, and the user replaces it in the console, the MDM tool, or the file.
2. **Open the page, then say "Paste this here".** Before each paste or upload, open the page in the browser (`open <url>` on macOS, `xdg-open <url>` on Linux, `start "" <url>` on Windows). If the command fails, print the URL. Then show exactly what to paste or upload, where on the page, and which button to select.
3. **Paste only what changes.** When the settings already hold a value the user set, such as the real API key, tell the user which keys to add and keep the rest. Never ask them to replace the whole JSON with a file that has the placeholder.
4. **Keep state in a folder.** Write every file to `coralogix-claude-code/` in the working folder, and keep `coralogix-claude-code/STATUS.md` current: the stage, the answers from Stage 1, the files, and the date. Never write a key there.
5. **Resume from the state.** When the skill starts and `STATUS.md` exists, read it, say where the user stopped, and continue from that stage. When it does not exist but the user says that telemetry or the hooks are already deployed, run the checks of Stage 3 or Stage 5 first.
6. **One source of hooks.** The plugin carries the hooks. When the managed settings already have a `hooks` block from an MDM setup, tell the user to remove it when they publish the plugin, or each event sends two spans.
7. **Test first.** Every rollout step targets the user's own account, one test machine, or one test group first. Widen the scope only after the check passes.
8. **Evidence or label it.** A pass needs a query result from this session, or is labelled "reported by the user".
9. **Ask only what is the user's to decide.** Ask in one call, with the agent's structured question tool when it has one, the recommended option first. Infer the rest and list it in the report.

## Stage 1 — Ask
Find out what already exists before you ask anything:
1. **The team.** Run `cx profiles list`. With several profiles, run the Stage 3 query once with every profile (`cx metrics query '<query>' --profile <a> --profile <b> ...`). A profile that already has `claude_code_*` metrics is the team that receives the data: recommend it, and do not ask the user to pick from a long list. A profile also gives the region. With no profile, offer to set one up (`cx init --oauth --url <the Coralogix URL they open> --no-skills`), so that you can run the checks yourself.
2. **The settings on this machine.** Read the `env` block of `~/.claude/remote-settings.json` (the admin console settings) and `~/.claude/settings.json`. Show only the endpoint, the application and subsystem, and the variable names. Never print `OTEL_EXPORTER_OTLP_HEADERS`. Also run `claude plugin list` and look for `coralogix-roi-hooks`.
3. **Existing telemetry or hooks** change the plan: Stage 2 shows only the keys to add or change (Rule 3), and a stage whose check already passes is done. Say what you found in one short table before the questions.

Ask only what these checks do not answer:

| Question | Options | Recommended |
|---|---|---|
| How do your developers sign in to Claude Code? | Claude Team or Enterprise plan / a third-party platform, such as Amazon Bedrock or Google Vertex AI / Claude apps gateway / only my own machine | Claude Team or Enterprise |
| Which Coralogix region is your team in? (only without a cx profile) | The regions from the endpoints page | — |
| Which subsystem name should the data have? | The team or company name / one name per team | The team or company name |
| Do you also want prompts and responses in Coralogix? | No / Yes | None. Mark no option as recommended. Say that they can carry sensitive data. |

## Stage 2 — Telemetry
1. From the Claude Code page, take the settings for the delivery path: the managed settings `env` block, the `gateway.yaml` blocks for Claude apps gateway, or the per-developer `env` block. Add the content capture variables only when the user said yes. Add no `hooks` block: the plugin brings the hooks.
2. Fill in the endpoint for the region and the subsystem name. Keep `<YOUR_CX_API_KEY>`. Keep the `CX-Application-Name` and `CX-Subsystem-Name` headers: without them, Claude Desktop sends no logs or traces.
3. Write the file to `coralogix-claude-code/` and check that it parses (`python3 -m json.tool`, `jq .`, or a YAML parser). Show the full JSON in the chat, ready to copy.
4. Deliver it:
   - **Claude Team or Enterprise:** open https://claude.ai/admin-settings/claude-code. Tell the user: open the organization-wide configuration, or the configuration of a test group, select the **Advanced** tab, and paste the JSON into `settings.json`. Replace `<YOUR_CX_API_KEY>` with a Coralogix Send-Your-Data API key (in Coralogix: **Settings**, then **API Keys**), then save. Only an organization Owner or Primary Owner can change these settings.
   - **Third-party platform:** the MDM tool delivers the file. On macOS it is a configuration profile with the preference domain `com.anthropic.claudecode` (`plutil -convert xml1 -o coralogix-claude-code/com.anthropic.claudecode.plist coralogix-claude-code/managed-settings.json`). On Windows it is `C:\Program Files\ClaudeCode\managed-settings.json`. Tell the user to send it to IT for one test machine, and to come back after the deployment.
   - **Claude apps gateway:** tell the user where each block goes in `gateway.yaml`, as the Claude Code page shows.
   - **Only my own machine:** add the `env` block to `~/.claude/settings.json`, keep its other keys, and tell the user to replace the placeholder in that file.
5. Tell the user how a machine picks up the settings (the [Fetch and caching behavior](https://code.claude.com/docs/en/server-managed-settings#fetch-and-caching-behavior) section of the Claude documentation has the details):
   - Claude Code fetches the settings at startup and hourly, but applies the OpenTelemetry settings only when it starts. A machine that already runs Claude Code needs two starts: in a new terminal, run `claude`, approve the settings with **Yes, I trust these settings**, run `/exit`, and run `claude` again. On Claude Desktop, quit the menu-bar or tray icon too.
   - `claude -p` does not refresh the settings: it cannot show the approval dialog, and it does not save settings that need approval.
   - Run `/status` in the new session: **Setting sources** shows the managed settings.

## Stage 3 — Check telemetry
Ask the user to send one prompt in the second session from Stage 2. A minute later, query:

```bash
cx metrics query 'count by (cx_application_name, cx_subsystem_name) (max_over_time(claude_code_session_count_total[1h]))'
```

A pass is a row with the application and subsystem from Stage 2. Without a cx profile, tell the user to search for `claude_code` in **Metrics Explorer**. Then open AI Center, **Code Agents**, then **Claude**, and tell the user that the dashboard is ready.

On a fail, use the **Troubleshoot** section of the Claude Code page. The common causes are a wrong API key, a missing `OTEL_METRICS_EXPORTER`, and a machine that did not start Claude Code twice after the change (Stage 2, step 5).

## Stage 4 — Hooks
Tell the user what the hooks add: the Git branch of each session, which Code Agents ROI uses to tie cost to pull requests and to Jira or Linear tickets. The hooks run on macOS and Windows only, and read the endpoint and key from the telemetry settings of Stage 2.

### Claude Team or Enterprise: the plugin
1. Download the plugin: `curl -fsSL -o coralogix-claude-code/coralogix-roi-hooks.zip https://github.com/coralogix/ai-agent-instrumentation/raw/master/claude-code/plugin/coralogix-roi-hooks.zip`. Reveal the file for the user (`open -R <file>` on macOS, `explorer /select,<file>` on Windows).
2. Test on the user's own account first: open https://claude.ai/customize/plugins/yours, and tell the user to select **Add**, then **Upload plugin**, and select the zip.
3. Run Stage 5 for the user's own machine.
4. Roll out: open https://claude.ai/admin-settings/skills?tab=inventory. Tell the user to select **Add**, then **Upload a plugin**, select the zip, then **Publish** with the access **Required**. Required plugins sync to every Claude Code session that signs in with claude.ai, and members cannot turn them off. Only an organization Owner can publish. To pilot with a group first, set the plugin to **Required** for that group only.
5. Remove the copy on the user's own account, so the hooks do not run twice.

### Other sign-ins: MDM
Sessions that sign in with an API key, Amazon Bedrock, Google Vertex AI, or a Claude apps gateway do not sync claude.ai plugins. Deliver the hooks with MDM:
1. Ask which MDM tool manages the developer machines, and which operating systems they run.
2. List the repository folder and read every deploy script, including its comments. If one targets the MDM tool, use it, and write no new one.
3. Otherwise search the MDM tool's current documentation: how it runs a script, which user it runs as, which script formats it accepts, and how to scope a script to one device. Write `coralogix-claude-code/deploy-<mdm>.sh` or `.ps1`, based on the existing deploy scripts. Keep `claude.sh` and `claude.ps1` unchanged, at `/usr/local/bin/claude.sh` (root, mode 755) on macOS and `C:\ProgramData\Coralogix\claude-code\claude.ps1` on Windows, because the hook command calls these paths. Put no secret in the script. Cite the documentation you used.
4. Add the `hooks` key of `managed-settings.example.json` to the same settings source as the `env` block, because Claude Code takes hooks only from the highest managed source.
   - **Claude apps gateway:** the endpoint and key are set on the gateway, so the hook finds none in the client settings. Add `CX_HOOK_OTLP_ENDPOINT` and `CX_HOOK_API_KEY` to the same `env` block.
5. Write `coralogix-claude-code/IT-HANDOFF.md`: what to deploy, where, as which user, to which test machine, and how to check that the file exists. Tell the user to read the script, send the handoff to IT, and come back to this skill when the test machine has the script.

## Stage 5 — Check hooks
1. `claude plugin list` shows `coralogix-roi-hooks@synced`. If the plugin arrived during this session, ask the user to run `/reload-plugins`, so that this session loads its hooks.
2. **Probe with this session.** Its ID is in `$CLAUDE_CODE_SESSION_ID`. The span carries a branch only in a Git repository with at least one commit, on a branch. If the working folder is not one, create `coralogix-claude-code/probe/` as a new repository with one commit on the branch `coralogix-hook-check`, and `cd` into it. Then change one file there with the **Write or Edit tool**, not with Bash, because only those tools fire `PostToolUse`. Do not start a nested `claude -p` session for the probe: in testing, a nested session in a new folder sent no hook spans.
3. About a minute later, find the spans dataset with `cx datasets list` (its name ends in `claude_code.spans`) and query it for the session ID over an absolute UTC window that covers the probe:

```bash
cx dataprime query "source <dataset> | filter \$l.operationName.startsWith('agent_hook') && \$d.tags['session_id']:string == '<session id>' | groupby \$d.tags['session_id']:string as session, \$l.operationName, \$d.tags['vcs_ref_head_name']:string as branch aggregate count() as spans" --start <start> --end <end>
```

A pass is one `agent_hook.SessionStart`, `agent_hook.UserPromptSubmit`, and `agent_hook.PostToolUse` span per event of this session, with the branch in `vcs_ref_head_name` on the spans after the probe. Finish the check in this session. Ask the user to run another session only when this one cannot load the plugin. Two spans per event means two hook sources (Rule 6). Without a cx profile, give the user the same query for **Explore**. The dataset is restricted by default, so they grant read access in its access policy first.

| Symptom | Cause | Fix |
|---|---|---|
| `claude plugin list` has no `coralogix-roi-hooks` | The plugin is not published, or the session does not sign in with claude.ai | Check the plugin's access on the plugins page; run `claude auth status` |
| `/hooks` lists the hook, but no span arrives | The telemetry settings did not reach the machine | Check **Setting sources** in `/status` |
| `~/.claude/coralogix-hook-last-error.txt` shows `401` or `403` | Wrong API key in `OTEL_EXPORTER_OTLP_HEADERS` | Use a Send-Your-Data API key |
| Spans arrive without `vcs_ref_head_name` | The session ran outside a Git repository, on a detached HEAD, or without `git` | Start the session in a repository on a branch |

After a pass, widen the rollout to all developers.

## Report
End each session with one table: each stage, its status (done / user to do / IT to do / blocked), and the file or page. Then list the decisions you made (region, subsystem, delivery path, hooks route) and any MDM documentation pages you used. When the session stops for the user or IT, end with the line the user says to resume, such as "The plugin is published".
