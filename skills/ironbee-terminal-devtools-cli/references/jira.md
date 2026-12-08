# Jira Tools

Platform-agnostic shared tool domain for closing the verify-and-report loop back to Jira: take an issue (intake), attach evidence, set the outcome, and post the verification report. Registered centrally on **all seven platform CLIs** (browser, node, python, backend, android, ios, terminal) — same subcommands, same flags everywhere. MCP tool names use the underscore form (`jira_get-issue`); CLI subcommands live under the `jira` group (`jira get-issue`).

**Availability (credential-gated):** the `jira` subcommand group exists only when `JIRA_BASE_URL` plus a usable credential are configured — Cloud basic auth (`JIRA_EMAIL` + `JIRA_API_TOKEN`) or a Server/DC personal access token (`JIRA_PAT`). No creds ⇒ the domain is never registered.

**Writes are a second opt-in:** with `JIRA_WRITE_ENABLED` unset (default `false`) only the four read-only **intake** tools register (`get-issue`, `search-issues`, `list-transitions`, `download-attachment`). Set `JIRA_WRITE_ENABLED=true` to also get the **evidence** (`add-comment`, `attach-file`), **outcome** (`create-issue`, `update-issue`, `transition-issue`, `link-issue`) and **report** (`report-verification`) tools. Treat the write tools as outward, hard-to-reverse actions — they post to a team-visible tracker.

**Other env knobs:** `JIRA_DEPLOYMENT` (`cloud` | `server`) — inferred from the base-URL host when unset (`*.atlassian.net` / `*.jira.com` → cloud, else server); `JIRA_DEFAULT_PROJECT` — project key used by `create-issue` when `--project` is omitted. Markdown bodies (`--body`, `--description`, `--report`, `--comment`) are converted to ADF on Cloud and passed through as wiki markup on Server/DC.

---

## get-issue

Fetch an issue by key: summary, description, status, assignee, labels, attachments, links. The "take a task" primitive.

```bash
ironbee-terminal-devtools-cli jira get-issue --key "PROJ-123"
ironbee-terminal-devtools-cli jira get-issue --key "PROJ-123" --fields customfield_10010 duedate
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key, e.g. `PROJ-123`. |
| `--fields` | array | No | - | Extra field ids/names to resolve to display values. Variadic — repeated/space-separated tokens, NOT JSON. |

Returns `{ key, summary, description?, status?, assignee?, labels, fields?, attachments, links, url }`.

---

## search-issues

Run a JQL query; returns matching issues (key, summary, status, assignee) and the total count. Lets the agent pick up its own work (e.g. `assignee = currentUser() AND status = "Ready for QA"`).

```bash
ironbee-terminal-devtools-cli jira search-issues --jql 'project = PROJ AND status = "Ready for QA"' --max-results 20
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--jql` | string | Yes | - | JQL query string. |
| `--max-results` | number | No | `50` | Max issues to return. |

---

## list-transitions

List an issue's currently available workflow transitions as `{ id, name, to }`. Consult before `transition-issue`.

```bash
ironbee-terminal-devtools-cli jira list-transitions --key "PROJ-123"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key. |

---

## download-attachment

Download an issue attachment (spec / design / repro) to a local file so it can feed later verification. Identify it by `--attachment-id`, or by `--filename` on `--key` (errors if ambiguous). Image attachments are also surfaced as a collector artifact.

```bash
ironbee-terminal-devtools-cli jira download-attachment --key "PROJ-123" --filename "design.png"
ironbee-terminal-devtools-cli jira download-attachment --attachment-id "10042" --output-path ./specs
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Conditional* | - | Issue key — required unless `--attachment-id` given. |
| `--attachment-id` | string | Conditional* | - | Attachment id. |
| `--filename` | string | No | - | Match an attachment on `--key` by filename. |
| `--output-path` | string | No | working dir | Directory to save into. |

\* Provide either `--attachment-id`, or `--key` (optionally narrowed by `--filename`). With `--key` alone the issue must have exactly one attachment.

Returns `{ path, filename, mimeType?, size }`.

---

## add-comment

Post a Markdown comment on an issue (typically the verification report). Converted to ADF on Cloud. **Write tool — requires `JIRA_WRITE_ENABLED=true`.**

```bash
ironbee-terminal-devtools-cli jira add-comment --key "PROJ-123" --body "Verified on staging — all checks pass."
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key. |
| `--body` | string | Yes | - | Comment body in Markdown. |

Returns `{ commentId, url }`.

---

## attach-file

Attach a local file (evidence) to an issue — e.g. the `filePath` a screenshot/recording tool returned. **Write tool.**

```bash
ironbee-terminal-devtools-cli jira attach-file --key "PROJ-123" --path ./artifacts/dashboard.png
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key. |
| `--path` | string | Yes | - | Local path of the file to upload. |
| `--filename` | string | No | basename of `--path` | Override the attachment filename. |

Returns `{ attachmentId, filename, url? }`.

---

## create-issue

Create an issue (e.g. a bug on verification failure). Link it back to the story with `link-issue` and attach evidence with `attach-file`. **Write tool.**

```bash
ironbee-terminal-devtools-cli jira create-issue \
  --issue-type "Bug" \
  --summary "Login button unresponsive on mobile viewport" \
  --description "Steps to reproduce: ..."
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--project` | string | No | `JIRA_DEFAULT_PROJECT` | Project key. |
| `--issue-type` | string | Yes | - | Issue type name, e.g. `Bug`. |
| `--summary` | string | Yes | - | Issue summary / title. |
| `--description` | string | No | - | Description in Markdown. |
| `--fields` | object | No | - | Extra raw Jira fields merged into the create payload. Single JSON flag — do NOT split. |

Returns `{ key, url }`. Errors if `--project` is omitted and `JIRA_DEFAULT_PROJECT` is unset.

---

## update-issue

Set fields on an issue: summary, labels, assignee, or any raw field via `--fields` (e.g. a custom "verified" field / fix version). **Write tool.**

```bash
ironbee-terminal-devtools-cli jira update-issue --key "PROJ-123" --labels verified regression-checked
ironbee-terminal-devtools-cli jira update-issue --key "PROJ-123" --fields '{"customfield_10020":"2026-07-16"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key. |
| `--summary` | string | No | - | New summary. |
| `--labels` | array | No | - | Replacement label set. Variadic — repeated tokens, NOT JSON. |
| `--assignee` | string | No | - | accountId (Cloud) or username (Server/DC). |
| `--fields` | object | No | - | Raw Jira field payload merged into the update. Single JSON flag. |

---

## transition-issue

Move an issue to another status (e.g. In Review → Done on pass, or Reopen on fail). `--transition` is a name (case-insensitive) or id — see `list-transitions`. **Write tool.**

```bash
ironbee-terminal-devtools-cli jira transition-issue --key "PROJ-123" --transition "Done" --comment "Verified — closing."
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key. |
| `--transition` | string | Yes | - | Transition name or id. |
| `--comment` | string | No | - | Inline Markdown comment posted with the transition. |
| `--fields` | object | No | - | Raw fields required by the transition screen. Single JSON flag. |

Returns `{ key, status? }` (the post-transition status).

---

## link-issue

Create a directional link between two issues (e.g. connect a filed bug back to the story it regressed). **Write tool.**

```bash
ironbee-terminal-devtools-cli jira link-issue --inward-key "PROJ-456" --outward-key "PROJ-123" --link-type "Blocks"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--inward-key` | string | Yes | - | Inward-side issue key. |
| `--outward-key` | string | Yes | - | Outward-side issue key. |
| `--link-type` | string | Yes | - | Link-type name, e.g. `Blocks`, `Relates` (for `Blocks`: inward blocks outward). |

---

## report-verification

Close the verification loop in one call: attach `--artifacts`, post a pass/fail-badged report comment (image/video attachments render inline; other files are listed by name), optionally `--transition`, and on failure optionally file + link a bug carrying the same evidence. Use the primitives above for finer control. **Write tool.**

```bash
# Pass: report + evidence + transition
ironbee-terminal-devtools-cli jira report-verification \
  --key "PROJ-123" \
  --result pass \
  --report "All acceptance criteria verified. See attached evidence." \
  --artifacts ./artifacts/dashboard.png ./artifacts/requests.har \
  --transition "Done"

# Fail: report + evidence + file a linked bug
ironbee-terminal-devtools-cli jira report-verification \
  --key "PROJ-123" \
  --result fail \
  --report "AC-2 fails: submit button stays disabled." \
  --artifacts ./artifacts/failure.png \
  --create-bug
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue key being verified. |
| `--result` | enum | Yes | - | `pass` \| `fail`. |
| `--report` | string | Yes | - | Report body in Markdown. |
| `--artifacts` | array | No | - | Local file paths to attach as evidence. Variadic — repeated tokens, NOT JSON. |
| `--transition` | string | No | - | Transition name/id to apply after reporting. |
| `--create-bug` | boolean | No | - | On failure, file a linked bug with the same evidence. Switch — pass the flag alone. |
| `--bug-project` | string | No | issue's key prefix, else `JIRA_DEFAULT_PROJECT` | Project for the filed bug. |
| `--bug-issue-type` | string | No | `Bug` | Issue type for the filed bug. |
| `--link-type` | string | No | `Relates` | Link type from the bug to this issue. |

Returns `{ key, result, commentId, attachments, transitionedTo?, bugKey?, bugUrl? }`.
