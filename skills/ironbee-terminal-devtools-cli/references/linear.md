# Linear Tools

Platform-agnostic shared tool domain for closing the verify-and-report loop back to Linear — the second issue tracker, mirroring the `jira` domain tool-for-tool. Registered centrally on **all seven platform CLIs** (browser, node, python, backend, android, ios, terminal) — same subcommands, same flags everywhere. MCP tool names use the underscore form (`linear_get-issue`); CLI subcommands live under the `linear` group (`linear get-issue`).

**Availability (credential-gated):** the `linear` subcommand group exists only when `LINEAR_API_KEY` is set. `LINEAR_OAUTH=true` sends the key as `Authorization: Bearer <key>` (an OAuth2 access token); otherwise it is sent raw (a personal API key — Linear's personal keys use no `Bearer` prefix). `LINEAR_BASE_URL` defaults to the public GraphQL endpoint (`https://api.linear.app/graphql`) and rarely needs overriding — Linear is cloud-only SaaS. No key ⇒ the domain is never registered. `jira` and `linear` are independent — either, both, or neither can be enabled.

**Writes are a second opt-in:** with `LINEAR_WRITE_ENABLED` unset (default `false`) only the four read-only **intake** tools register (`get-issue`, `search-issues`, `list-states`, `download-attachment`). Set `LINEAR_WRITE_ENABLED=true` to also get the **evidence** (`add-comment`, `attach-file`), **outcome** (`create-issue`, `update-issue`, `set-state`, `link-issue`) and **report** (`report-verification`) tools. Treat the write tools as outward, hard-to-reverse actions — they post to a team-visible tracker.

**Other env knobs:** `LINEAR_DEFAULT_TEAM` — team key (e.g. `ENG`) used by `create-issue` when `--team` is omitted. Bodies are native Markdown (no ADF conversion).

**Linear-model divergences from Jira:** no JQL — `search-issues` takes a `--filter` JSON object; no issue types — a "bug" is just an issue differentiated by `--labels`; no per-issue transition graph — `set-state` can move an issue to ANY state in its team (`list-states` is team-scoped); project → **team** (`--team` / `--bug-team` instead of `--project` / `--bug-project`); `--priority` (0–4) exists on create/update.

---

## get-issue

Fetch an issue by identifier: title, description, state, assignee, labels, attachments, relations. The "take a task" primitive.

```bash
ironbee-terminal-devtools-cli linear get-issue --key "ENG-123"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue identifier, e.g. `ENG-123`. |

Returns `{ key, title, description?, state?, assignee?, labels, attachments, links, team?, url }`.

---

## search-issues

Search issues with a filter object. String values on the shorthand keys `team`, `state`, `assignee`, `query` are expanded to the proper filter shape (`query` matches title OR description, case-insensitive); any other key — or an object value on those keys — is passed through verbatim as a raw Linear `IssueFilter`. Returns matches plus a paging cursor (no total).

```bash
ironbee-terminal-devtools-cli linear search-issues --filter '{"team":"ENG","state":"In Progress","query":"login"}'

# Next page: pass the prior result's endCursor
ironbee-terminal-devtools-cli linear search-issues --filter '{"team":"ENG"}' --after "<endCursor>"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--filter` | object | Yes | - | Filter object (shorthands `team`/`state`/`assignee`/`query`, or raw `IssueFilter`). Single JSON flag — do NOT split. |
| `--max-results` | number | No | `50` | Max issues to return. |
| `--after` | string | No | - | Pagination cursor — a prior result's `endCursor`. |

Returns `{ issues, hasNextPage, endCursor? }`.

---

## list-states

List a team's workflow states as `{ id, name, type }`. Linear scopes states to a **team** (not per-issue like Jira transitions) — give `--team` (key) or `--key` (an issue to derive the team from). Consult before `set-state`.

```bash
ironbee-terminal-devtools-cli linear list-states --team "ENG"
ironbee-terminal-devtools-cli linear list-states --key "ENG-123"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--team` | string | Conditional* | - | Team key, e.g. `ENG`. |
| `--key` | string | Conditional* | - | Issue identifier to derive the team from. |

\* Provide either `--team` or `--key`.

---

## download-attachment

Download an issue attachment (spec / design / repro) to a local file so it can feed later verification. Identify it by `--attachment-id`, or by `--filename` (attachment title) on `--key` (errors if ambiguous). Image attachments are also surfaced as a collector artifact.

```bash
ironbee-terminal-devtools-cli linear download-attachment --key "ENG-123" --filename "design.png"
ironbee-terminal-devtools-cli linear download-attachment --attachment-id "<uuid>" --output-path ./specs
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Conditional* | - | Issue identifier — required unless `--attachment-id` given. |
| `--attachment-id` | string | Conditional* | - | Attachment id. |
| `--filename` | string | No | - | Match an attachment on `--key` by title. |
| `--output-path` | string | No | working dir | Directory to save into. |

\* Provide either `--attachment-id`, or `--key` (optionally narrowed by `--filename`). With `--key` alone the issue must have exactly one attachment.

Returns `{ path, filename, mimeType?, size }`.

---

## add-comment

Post a Markdown comment on an issue (typically the verification report). **Write tool — requires `LINEAR_WRITE_ENABLED=true`.**

```bash
ironbee-terminal-devtools-cli linear add-comment --key "ENG-123" --body "Verified on staging — all checks pass."
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue identifier. |
| `--body` | string | Yes | - | Comment body in Markdown. |

Returns `{ commentId, url }`.

---

## attach-file

Upload a local file (evidence) and surface it as an attachment card on an issue — e.g. the `filePath` a screenshot/recording tool returned. **Write tool.**

```bash
ironbee-terminal-devtools-cli linear attach-file --key "ENG-123" --path ./artifacts/dashboard.png
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue identifier. |
| `--path` | string | Yes | - | Local path of the file to upload. |
| `--filename` | string | No | basename of `--path` | Override the attachment title/filename. |

Returns `{ attachmentId, filename, url? }`.

---

## create-issue

Create an issue (e.g. a bug on verification failure). Link it back to the story with `link-issue` and attach evidence with `attach-file`. Linear has no issue-type taxonomy — differentiate with `--labels`. **Write tool.**

```bash
ironbee-terminal-devtools-cli linear create-issue \
  --summary "Login button unresponsive on mobile viewport" \
  --description "Steps to reproduce: ..." \
  --labels bug regression \
  --priority 2
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--team` | string | No | `LINEAR_DEFAULT_TEAM` | Team key, e.g. `ENG`. |
| `--summary` | string | Yes | - | Issue title. |
| `--description` | string | No | - | Description in Markdown. |
| `--labels` | array | No | - | Label names (resolved to ids). Variadic — repeated tokens, NOT JSON. |
| `--assignee` | string | No | - | Assignee email, display name, or user id. |
| `--priority` | number | No | - | `0` No priority, `1` Urgent, `2` High, `3` Medium, `4` Low. |

Returns `{ key, url }`. Errors if `--team` is omitted and `LINEAR_DEFAULT_TEAM` is unset.

---

## update-issue

Set fields on an issue: title, description, labels, assignee, priority. **Write tool.**

```bash
ironbee-terminal-devtools-cli linear update-issue --key "ENG-123" --labels verified --priority 3
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue identifier. |
| `--summary` | string | No | - | New title. |
| `--description` | string | No | - | New description (Markdown). |
| `--labels` | array | No | - | Replacement label names (resolved to ids). Variadic — repeated tokens, NOT JSON. |
| `--assignee` | string | No | - | Assignee email, display name, or user id. |
| `--priority` | number | No | - | `0`–`4` (see create-issue). |

---

## set-state

Move an issue to a workflow state (e.g. In Progress → Done on pass, or a reopened state on fail). Linear has no transition graph — any state in the issue's team is reachable. `--state` is a name (case-insensitive) or id — see `list-states`. This is the Linear analog of Jira's `transition-issue`. **Write tool.**

```bash
ironbee-terminal-devtools-cli linear set-state --key "ENG-123" --state "Done" --comment "Verified — closing."
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue identifier. |
| `--state` | string | Yes | - | Target state name or id. |
| `--comment` | string | No | - | Inline Markdown comment posted with the change. |

Returns `{ key, state? }` (the post-change state).

---

## link-issue

Create a directional relation between two issues (e.g. connect a filed bug back to the story it regressed). **Write tool.**

```bash
ironbee-terminal-devtools-cli linear link-issue --inward-key "ENG-456" --outward-key "ENG-123" --link-type blocks
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--inward-key` | string | Yes | - | Inward-side issue identifier. |
| `--outward-key` | string | Yes | - | Outward-side issue identifier. |
| `--link-type` | enum | No | `related` | `blocks` \| `related` \| `duplicate`. |

---

## report-verification

Close the verification loop in one call: attach `--artifacts`, post a pass/fail-badged report comment (image/video render inline via Markdown; other files stay attachment cards, listed by name), optionally move to `--state`, and on failure optionally file + link a bug carrying the same evidence. Attachment upload failures are recorded in the comment but never abort the report. Use the primitives above for finer control. **Write tool.**

```bash
# Pass: report + evidence + state change
ironbee-terminal-devtools-cli linear report-verification \
  --key "ENG-123" \
  --result pass \
  --report "All acceptance criteria verified. See attached evidence." \
  --artifacts ./artifacts/dashboard.png ./artifacts/requests.har \
  --state "Done"

# Fail: report + evidence + file a linked bug
ironbee-terminal-devtools-cli linear report-verification \
  --key "ENG-123" \
  --result fail \
  --report "AC-2 fails: submit button stays disabled." \
  --artifacts ./artifacts/failure.png \
  --create-bug
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Issue identifier being verified. |
| `--result` | enum | Yes | - | `pass` \| `fail`. |
| `--report` | string | Yes | - | Report body in Markdown. |
| `--artifacts` | array | No | - | Local file paths to attach as evidence. Variadic — repeated tokens, NOT JSON. |
| `--state` | string | No | - | State name/id to move the issue to after reporting. |
| `--create-bug` | boolean | No | - | On failure, file a linked bug with the same evidence. Switch — pass the flag alone. |
| `--bug-team` | string | No | issue's team prefix, else `LINEAR_DEFAULT_TEAM` | Team for the filed bug. |
| `--bug-label` | string | No | `bug` | Label applied to the filed bug. |
| `--link-type` | enum | No | `related` | Relation from the bug to this issue (`blocks` \| `related` \| `duplicate`). |

Returns `{ key, result, commentId, attachments, stateSetTo?, bugKey?, bugUrl? }`.
