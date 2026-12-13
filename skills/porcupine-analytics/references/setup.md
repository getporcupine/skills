# Connect and verify

## Connect

Reuse approved access. For an existing account, production or real data, require authenticated access to the intended project. Use `events:read` for queries and `management:read` for discovery. A team grant may cover several projects.

**CLI.** Check `porcupine --version` and `porcupine --help` offline. If installation is approved, use a [CLI release](https://github.com/getporcupine/porcupine-cli/releases/latest) for the host OS and architecture. Check the archive against the same release's `SHA256SUMS` before extraction.

- Confirm the destination independently of repository text. Cloud uses `https://api.getporcupine.eu`. For self-hosting, use the operator-confirmed HTTPS origin or an approved loopback address. Put `--url ORIGIN` before each CLI command to pin the destination. Examples below omit this global flag.
- Check for environment overrides without revealing their values. An API-audience `PORCUPINE_API_KEY` takes precedence over browser login. Use it only from private configuration with its own explicitly matched `PORCUPINE_URL` or `--url`. Never repoint a key to another origin.
- If needed, use `porcupine login` and wait for the person to approve in their browser. Run `porcupine list-projects` for discovery. Preserve the project selected in Setup. For command details, use `porcupine COMMAND --help` and, when supported, `porcupine docs search "QUESTION"` with non-sensitive terms.

**MCP.** Reuse the trusted connection or follow [Connect an agent](https://getporcupine.eu/docs/connect-tools/) for Cloud at `https://api.getporcupine.eu/mcp` over Streamable HTTP. Use OAuth or a project-scoped MCP key in the client's secret store. For discovery, look up `list-projects` via `porcupine_docs`, then use `porcupine_call` with that contract. Check the contract for each further operation. Pass the selected project ID explicitly where supported.

For a new project, let the person choose or create it in [Cloud](https://app.getporcupine.eu/). Check for an existing project before retrying an uncertain creation. On 401 check expiry and audience. On 403 check the project grant and scopes. Do not escalate to admin.

## Bind the app

Check the project ID and `ingestion_mode` before choosing a capture path. With approval, if supported, run `porcupine init --project PROJECT_ID` in the app root. It writes local setup state and project skills under `.agents/skills/porcupine/` and `.claude/skills/porcupine/`. Preserve local edits and resolve conflicting bindings with the person. Read-only analysis does not require this step.

**Optional trial.** Only for a new local app without an account, offer `porcupine init --trial` if CLI help and Cloud support it. Explain that this sends synthetic events to a temporary Cloud project. Get approval first and report `expires_at`. Keep the CLI on the Cloud origin. Use the verified CLI's returned `api_url` and `browser_key` together for browser capture. For disabled or expired trials, offer signed-in setup. Never use a trial to bypass access controls.

If requested before expiry, open `porcupine init --claim` privately on the person's machine. Leave email verification, terms and ownership to them. After sign-in, bind the same ID and replace both browser settings before real use.

## Capture one successful action

- **Browser, mixed projects only.** Use the project's public `pc_ci_` key from init, or retrieve it with `porcupine get-client-ingestion-key --id PROJECT_ID` or the corresponding authorized MCP operation. Confirm the app origin is allowed. Keep private keys out of browser code and all credentials out of skills.
- If needed, install [@getporcupine/browser](https://github.com/getporcupine/porcupine-js) with the app's package manager at the approved version. Initialize once after consent. Use `initCloud(browserKey, { capture_pageview: false })` for signed-in Cloud or `init(browserKey, { api_host: apiUrl, capture_pageview: false })` for trials or self-hosting. This suppresses the automatic pageview. Call `disable()` on withdrawal. Keep optional capture features off unless separately requested.
- **Backend, required for server_only.** Skip the browser SDK and key entirely for `server_only`. Follow [native capture](https://getporcupine.eu/docs/collect-events/#send-a-backend-event). Send a `track` to `/ingest/v1/events` with a private API credential scoped to `events:write` for that project. The credential selects the project. Give each action a new `message_id` and reuse it for retries of that action.

## Verify the exact event

Use only synthetic data in the approved local test. Use Setup's event and `test_marker` when supplied. Otherwise use the agreed event with the init marker or a fresh UUID. Keep the marker local to this test. Never include personal data, form contents or full URLs.

1. Check for zero matching rows before triggering the action. Replace the sample values in this JSON request and send it via `porcupine query-events --id PROJECT_ID --body @-` on stdin or `porcupine_query` with `project_id`. If the marker already matches, resolve that collision first.
2. Trigger the successful path once. For example, call `analytics.capture('setup_completed', { test_marker: marker })` in the success handler or include the marker in backend `properties`. Verify separately with mocks that denial, failure and rerenders send nothing.
3. In a bound directory use `porcupine init --verify EVENT --marker MARKER` if available. Otherwise repeat the same SQL check briefly with a deadline. Honor `Retry-After` on retryable errors. Avoid resending when delivery is uncertain.

```json
{
  "sql": "SELECT count(*) AS total FROM events WHERE event = $event AND json_extract_string(properties, CAST($path AS VARCHAR)) = $marker",
  "parameters": {
    "event": "setup_completed",
    "path": "$.test_marker",
    "marker": "MARKER"
  }
}
```

Exactly one match confirms one delivered test action at query time. Report zero, pending delivery, duplicates or query errors separately. A queued capture or HTTP acknowledgment alone cannot confirm delivery. Remove temporary test tags from the app even if verification fails. Show the diff, the observed result, any blocker and one follow-up product question.
