# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] — 2026-12-30

### Added

- `search_messages`: searches messages by text, sender, space, mention, date, attachment or link
  across all spaces the user is in. The query uses the Chat API's own syntax. Messages from Chat
  apps, from blocked users and in muted spaces are not returned.
- `list_message_pins`: lists the messages pinned in a space.

Both work with the scopes the in-chat login already requests.

### Changed

- `send_message`: the description no longer says that cards need Chat-app credentials. The API
  accepts them from a signed-in user too; this tool still sends text only, so cards go through
  `raw_request`.
- Docs: `logout` deletes only the local login and no longer revokes the app's access at Google, and logging in under another account no longer revokes the previous one (`@a1-x-tech/mcp-google-auth` 0.1.6). Google revokes access for the whole OAuth app at once, so a revoke also disconnected the user's other servers.

## [1.1.2] — 2026-11-05

### Fixed

- Telemetry: failures of the login tools (`start_login`, `finish_login`, `set_client`, …) now carry
  their origin. They used to arrive as `error_other` with no detail, because the auth library
  rendered them itself; it now uses this server's renderer (`@a1-x-tech/mcp-google-auth` 0.1.2).
  An `OAuthError` sends its fixed code (`OAuthError invalid_grant`) and counts as `error_auth`,
  or `error_permission` when the API is switched off in the Cloud project (`accessNotConfigured`).

## [1.1.1] — 2026-10-31

### Fixed

- Telemetry: when the error excerpt finds nothing, the server's own error classes
  (`AuthRequiredError`, `AbortError`, …) send their class name, never the message; a plain `Error`
  and system errors send nothing. Node errors with a `code`, `errno` or `syscall` send only their type
  and code. Such failures used to arrive with no text.

## [1.1.0] — 2026-10-31

### Changed

- Telemetry: the `tool_call` event is sent when the call finishes and carries its outcome: `ok` or an
  error category (`error_auth`, `error_invalid_request`, …). On failure it adds an excerpt of the error text, up to 200 characters, with e-mails,
  addresses, tokens, numbers of 4+ digits and quoted text replaced by `#`; a value from the request
  can appear in it if the error text contains it. Opt-out is unchanged:
  `ASKADS_TELEMETRY=0`.

## [1.0.0] - 2026-09-24

### Changed

- First stable release. The code is unchanged from 0.2.0; the version now states
  what was already true of it — the tool surface, tool argument shapes,
  environment variable names and response envelopes are settled, and breaking any
  of them from here on requires a major bump.

## [0.2.0] - 2026-09-20

### Added

- In-chat Google login via `@a1-x-tech/mcp-google-auth` — 6 new onboarding
  tools: `auth_status`, `setup_instructions`, `set_client`, `start_login`
  (deliberately not read-only), `finish_login`, `logout`. The flow is loopback
  `127.0.0.1` + PKCE against a user-owned Desktop OAuth client; the code is
  exchanged locally and the client secret never passes through the chat.
  20 tools total, each with a capability page under `docs/capabilities/`.
- `finish_login` verifies a fresh login against the **Chat API itself**
  (`spaces.list`, one page) rather than Google's identity endpoint: OIDC
  answers even when the Chat API is switched off in the Cloud project, which
  would make a broken setup look connected. A 403 that says the API is disabled
  is translated into the actual fix — enable it in the same project as the
  OAuth client — instead of a bare `PERMISSION_DENIED`.
- Tokens from a login are stored per server in
  `~/.config/mcp-google-chat/credentials.json` (0600) and re-read on every
  call, so a login finished mid-session works without restarting the AI client.
  `GOOGLE_CHAT_OAUTH_PORT` pins the loopback listener port for SSH forwarding.

### Changed

- `GoogleChatClient` accepts the component's `TokenProvider` as a fallback
  token source: environment credentials (the refresh triple or
  `GOOGLE_CHAT_ACCESS_TOKEN`) keep absolute priority and behave exactly as
  before; the stored in-chat login is used only when the environment carries no
  credentials. The single 401 re-mint + replay now works for provider-backed
  tokens too, and is skipped when nothing can be re-minted.
- The unconfigured `initialize` instructions lead with the in-chat login
  (`setup_instructions` → `set_client` → `start_login` → `finish_login`, no
  restart needed); setting the environment variables + restart remains the
  documented alternative.

### Notes

- The login requests `chat.spaces.readonly`, `chat.messages`,
  `chat.messages.reactions` and `chat.memberships.readonly`. The org-wide
  `chat.admin.spaces.readonly` scope behind `search_spaces` is deliberately NOT
  requested — admins keep using the environment path, where the scope set is
  theirs to choose.

## [0.1.0] - 2026-08-30

### Added

- Initial release: MCP server for the Google Chat API v1 over stdio.
- Space discovery: `list_spaces`, `get_space`, `search_spaces` (Workspace
  admin, `useAdminAccess`), `find_direct_message`.
- Messages & threads: `list_messages` (createTime/thread filters),
  `get_message`, `send_message` (thread_name/thread_key + reply options,
  custom `client-` message ids), `update_message`, `delete_message`.
- Reactions: `manage_reactions` (add/list/remove unicode emoji).
- Attachments: `get_attachment` (metadata; auth split documented).
- Memberships: `list_members`, `manage_members` (get/add/update_role/remove).
- Escape hatch: `raw_request` (GET/POST/PATCH/DELETE with SSRF guard).
- OAuth2 refresh-token flow with token caching, deduped refreshes and one
  forced re-mint + replay on 401; static access-token alternative.
- Degraded start without credentials: the server completes the MCP handshake,
  prefixes the instructions with the fix, and fails tool calls with an
  actionable `CredentialsError` before any network I/O.
- Retry policy: 429 always with backoff (Retry-After honored); 5xx/network
  errors only for GET — writes are never replayed after ambiguous failures.
- Anonymous usage telemetry (opt-out `ASKADS_TELEMETRY=0`); no credentials,
  message content or arguments ever leave the machine.
- Offline unit tests for config, client, telemetry and every tool; dist smoke
  test with a real stdio MCP handshake; opt-in live smoke with a disposable
  message cycle and guaranteed cleanup.
- Capability documentation: one task-oriented page per tool + index, enforced
  by coverage and link tests.

[Unreleased]: https://github.com/A1-x-Tech/mcp-google-chat/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/A1-x-Tech/mcp-google-chat/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/A1-x-Tech/mcp-google-chat/releases/tag/v1.1.2
[1.1.1]: https://github.com/A1-x-Tech/mcp-google-chat/releases/tag/v1.1.1
[1.1.0]: https://github.com/A1-x-Tech/mcp-google-chat/releases/tag/v1.1.0
[1.0.0]: https://github.com/A1-x-Tech/mcp-google-chat/releases/tag/v1.0.0
[0.2.0]: https://github.com/A1-x-Tech/mcp-google-chat/releases/tag/v0.2.0
[0.1.0]: https://github.com/A1-x-Tech/mcp-google-chat/releases/tag/v0.1.0
