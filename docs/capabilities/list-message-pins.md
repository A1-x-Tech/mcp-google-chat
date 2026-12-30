# Google Chat: List pinned messages — MCP tool

**Google Chat MCP tool:** Lists the messages pinned in a space.

Technical name: `list_message_pins`

## What task it solves

> I want to see what is pinned in a Google Chat space.

Returns the resource names of the pinned messages.

## When to use it

Use it to collect the links, rules or announcements a team has pinned. Read the content of each message with `get_message`.

## What to provide

- `space` — **required**. `spaces/<id>` or the bare id.
- `page_size`, `page_token` — optional pagination (1..100 per page, default 100).

## What it returns

A page of `messagePins[]`, each with the pin `name` and the `message` name, and `nextPageToken` when more exist.

## What changes in Google Chat

The tool reads Google Chat data and does not change it.

## Example request

> Show the messages pinned in spaces/AAAAAAAAAAA.

## Errors and limitations

Works only with user authentication and one of the scopes chat.spaces.readonly, chat.spaces.pins.readonly, chat.spaces.pins or chat.spaces. Pinning and unpinning have no dedicated tool: they need chat.spaces.pins or chat.spaces, which `start_login` does not request, and go through `raw_request`.

## Related MCP tools

- [Get a message](./get-message.md) — `get_message`
- [List messages](./list-messages.md) — `list_messages`
- [Raw Google Chat API call](./raw-request.md) — `raw_request`

## Technical details

- **Impact:** read-only
- **Group:** Messages
- **Description source:** `list_message_pins` registration in `src/tools/messages.ts`
- [Full technical reference](../TOOLS.md)
- [All MCP capabilities](./index.md)
