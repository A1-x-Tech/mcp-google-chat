# Google Chat: Search messages — MCP tool

**Google Chat MCP tool:** Finds messages by text, sender, mention, date, attachment or link across all spaces the user is in.

Technical name: `search_messages`

## What task it solves

> I want to find a Google Chat message without knowing which space it is in.

Returns matching messages, newest first, each with the full name that shows its space.

## When to use it

Use it when you remember a phrase, a person or a mention but not the place. To read one space or thread in full, use `list_messages`.

## What to provide

- `query` — **required**. The Chat API search syntax, up to 1000 characters. Keywords or a quoted phrase, plus:
  - `sender.name = "users/alex@example.com"`
  - `space.name = "spaces/AAA"`, `space.display_name:Project`, `space.space_type = "DIRECT_MESSAGE"`
  - `create_time >= "2026-08-01T00:00:00Z"` and `create_time < "2026-09-01T00:00:00Z"`
  - `annotations.user_mentions.user.name:"users/me"`
  - `attachment:*`, `has_link()`
- `page_size`, `page_token` — optional pagination (1..100 per page, default 25).

Different fields combine only with `AND`. `OR` works only within one field and needs parentheses when mixed with `AND`.

## What it returns

A page of `results[]`, each with a `message`, and `nextPageToken` when more exist.

## What changes in Google Chat

The tool reads Google Chat data and does not change it.

## Example request

> Find where Alex mentioned me about the release in August.

## Errors and limitations

The API does not return messages posted by Chat apps, Chat app direct messages, private messages, messages from blocked users or messages in spaces the user has muted. An empty result does not prove that the message does not exist; check the space with `list_messages`.

Works only with user authentication and the chat.messages.readonly (or chat.messages) scope. `space.display_name` and `space.space_type` also need chat.spaces.readonly (or chat.spaces). `is_unread()` needs chat.users.readstate.readonly, which `start_login` does not request. An invalid query fails with INVALID_ARGUMENT.

## Related MCP tools

- [List messages](./list-messages.md) — `list_messages`
- [Get a message](./get-message.md) — `get_message`
- [List spaces](./list-spaces.md) — `list_spaces`

## Technical details

- **Impact:** read-only
- **Group:** Messages
- **Description source:** `search_messages` registration in `src/tools/messages.ts`
- [Full technical reference](../TOOLS.md)
- [All MCP capabilities](./index.md)
