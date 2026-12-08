# Secrets Tools

Platform-agnostic shared tool domain for the run's secrets: credentials the agent may **use** but never **see**. Registered centrally on **all seven platform CLIs** (browser, node, python, backend, android, ios, terminal) — same subcommand everywhere. MCP tool name `secrets_list`; CLI subcommand `secrets list`.

**Where secrets come from:** whoever starts the server seeds them (the IronBee verification harness over its internal surface, or `--secrets-file <path>` on a self-started MCP server). Nothing is read from the environment, and the CLI has no flag to seed them. A run that was given no secrets lists nothing.

---

## list

List the secrets this run was given: name, what each is for, and the reference to write into a tool input in place of the value. Never returns a value.

```bash
ironbee-browser-devtools-cli --json secrets list
```

No arguments.

**Output (JSON):**

```json
{
  "secrets": [
    {
      "name": "app-login",
      "description": "Demo account for the staging app",
      "type": "login-credentials",
      "fields": [
        { "name": "email", "reference": "{{secret:app-login.email}}" },
        { "name": "password", "reference": "{{secret:app-login.password}}", "passwordInputOnly": true }
      ],
      "boundOrigins": ["https://staging.example.com"],
      "usableIn": ["interaction_fill"]
    }
  ]
}
```

| Field | Meaning |
|-------|---------|
| `type` | `login-credentials`, `generic` or `headers` |
| `fields[].reference` | What to write into a tool input. Absent for `headers` secrets |
| `fields[].passwordInputOnly` | This field may be typed into an `<input type="password">` only |
| `boundOrigins` | Hosts the secret may be used on |
| `usableIn` | The tools of this server a reference to it may be written into (MCP names) |
| `note` | For `headers` secrets: applied automatically to requests to their bound hosts, never written |

---

## Using a reference

Write `{{secret:NAME.FIELD}}` exactly as `secrets list` gives it into the input of a tool listed in `usableIn`. The server swaps in the value at the moment of use, and only when the destination matches the secret's `boundOrigins`.

- **Sink tools.** Only a closed list of tools accepts a reference: `interaction_fill` (`value` only) on the browser; `request_http`, `request_graphql`, `request_websocket-open`, `request_websocket-send` and `db_connect` on the backend. Every other tool refuses a reference with an error that names the sinks — navigation included (a secret in a URL ends up in history and referers). On a platform with no sink tool (node, python, android, ios, terminal) `usableIn` is empty.
- **Refused loudly.** A reference written into a tool that is no sink, used against an origin outside `boundOrigins`, a misspelled one (`{{ secret:…}}`, `{{SECRET:…}}`), or written when the run has no secrets is an error, never typed as literal text. Fix the call instead of retrying it.
- **`login-credentials`.** The identifier field (`username`, `user`, `email`, `login`, `identifier`, `account`) may go into any input. Every other field is the password half: it is typed into an `<input type="password">` only, and the binding is checked against the document of the frame the field is in.
- **`headers` secrets** are never written by the agent: the platform applies them to the run's own requests to their bound hosts (and puts a `cookie` field into the browser's cookie jar). A reference to one is refused.
- **Carriers.** `run execute` code and `default scenario-add` / `scenario-update` / `scenario-run` arguments may contain references: they are resolved per inner `callTool` against that call's real destination. A scenario's `command` step may not carry one (a shell is not a sink): `scenario-run` fails before step 1 when one does.
- **Output masking.** A seeded value that appears in any tool output, error or record reads as `[secret:NAME.FIELD]` (a `login-credentials` identifier is left readable, so "Signed in as demo@example.com" can be checked).

```bash
# Look up the reference, then type it into the password field
ironbee-browser-devtools-cli --json secrets list
ironbee-browser-devtools-cli interaction fill --selector "#email" --value "{{secret:app-login.email}}"
ironbee-browser-devtools-cli interaction fill --selector "#password" --value "{{secret:app-login.password}}"
```

A password typed as a literal instead is kept out of the call's record (see [interaction](./interaction.md#fill)), but only a reference keeps it out of every record — an `execute` script or a scenario's args included.
