# MCP Server

> The server URL is the same for every assistant:

```
https://app.nusii.com/mcp
```

Nusii has a built-in MCP ([Model Context Protocol](https://modelcontextprotocol.io)) server, so AI assistants like Claude, ChatGPT, and Gemini (and agent platforms like Microsoft Copilot Studio) can work with your Nusii account: summarize your proposals, draft new ones from your templates or from an old proposal, build and edit templates, manage clients, and update pricing and document settings, straight from a chat.

The MCP server is the assistant-facing sibling of the REST API. It speaks MCP over Streamable HTTP, authenticates with the same OAuth tokens as the v2 API, and enforces the same permissions: an assistant can only see and do what the connected user can see and do in the app.

If you just want to connect an assistant, follow the step-by-step guides in [Connect AI assistants to Nusii](https://nusii.com/docs/developers/ai-assistants/). This section documents the server itself: authentication, the available tools, write safety, rate limits, and logging.

## Connecting a client

> Add Nusii to Claude Code, for example:

```
claude mcp add --transport http nusii https://app.nusii.com/mcp
```

Any MCP client that supports remote servers (Streamable HTTP) with OAuth can connect. There is nothing to install and no API key to paste: on first use the client discovers Nusii's OAuth server, registers itself, and opens a browser window where you sign in with your normal Nusii login, pick an account, and approve access.

Setup guides for Claude, ChatGPT, Codex, and other assistants live in the [help center](https://nusii.com/docs/developers/ai-assistants/). A client that only supports local servers can bridge to Nusii with [mcp-remote](https://www.npmjs.com/package/mcp-remote).

## MCP Authentication

> An unauthenticated request returns `401` with a pointer to the discovery document:

```
WWW-Authenticate: Bearer resource_metadata=
  "https://app.nusii.com/.well-known/oauth-protected-resource/mcp"
```

The server implements the standard MCP authorization flow, so clients connect without any manual OAuth setup:

- **Discovery.** Resource metadata at `/.well-known/oauth-protected-resource/mcp` (RFC 9728) points to the authorization server metadata at `/.well-known/oauth-authorization-server` (RFC 8414).
- **Dynamic client registration.** Clients register themselves at `/oauth/register` (RFC 7591). You don't need to create an OAuth app first.
- **Authorization code + PKCE.** The same flow described under [OAuth Authentication](#oauth-authentication). The user signs in, picks one of their accounts, and approves the requested scopes. The token is scoped to that account.

Endpoint | Purpose
-------- | -------
`POST /mcp` | The MCP endpoint (JSON-RPC over Streamable HTTP, Bearer token required)
`GET /.well-known/oauth-protected-resource/mcp` | Resource metadata (RFC 9728)
`GET /.well-known/oauth-authorization-server` | Authorization server metadata (RFC 8414)
`POST /oauth/register` | Dynamic client registration (RFC 7591)

The tokens are the same personal OAuth tokens the v2 API accepts: access tokens expire after 24 hours and MCP clients refresh them automatically. If you're building your own agent, any access token from the OAuth flow above works against `POST /mcp` as a Bearer header, no dynamic registration required.

### MCP Scopes

Scope | What it allows
----- | --------------
`read` | Required. The reporting and lookup tools.
`write` | Optional. The drafting and editing tools. Write tools are only advertised in `tools/list` when the token carries this scope.

Scopes are fixed at the moment the user approves the connection. To move an assistant from read-only to read/write, disconnect it and connect again, approving write access this time.

### 401 versus 403

A `401` means the token is missing, expired, or revoked; MCP clients react by (re)running the OAuth flow. A `403` means the token is valid but AI access is switched off: either the MCP server isn't enabled for the account, or the team member's AI access is switched off under [Settings → Team Members](https://app.nusii.com/settings/memberships). That's deliberately not a 401, so clients don't loop back into OAuth when re-authorizing won't help.

## MCP Tools

MCP tools are self-describing: `tools/list` returns each tool's name, description, and full input schema at runtime, so your client always sees the current contract. The tables below are an overview; the schemas your client fetches are the authoritative reference.

### Read tools

Available to every connection (the `read` scope):

Tool | Description
---- | -----------
`proposals_summary` | Status counts and the conversion rate for the proposals created in a period (a preset like `last_30_days`, or explicit `from`/`to` dates).
`proposals_report` | The numbers of the app's Reports page for a period, optionally for one client or team member or without archived proposals: proposals sent, accepted, and rejected, the acceptance rate, clients won, one-time and recurring money won, the average deal, and the time to a yes, each against the period before, plus the numbers per team member. Members without the company reports get their own proposals only.
`proposals_list` | Find existing proposals, newest first: searchable by title, document number, or client, filterable by status, with cursor pagination.
`proposal_details` | A whole proposal for review: metadata, client, who prepared it, every section in order, and the names of its attached files.
`proposal_pricing` | A proposal's cost sections, line items, and totals, including per-unit, recurring, and range items, plus the subtotal and applied taxes. Each line carries its `choice_type` (`none`, `checkbox` = Multi-choice, `radio` = Single select) and, on Multi-choice lines, `choice_mandatory`. Price ranges add a `maximum_total`. Line item names are plain text — `section_body` returns them as HTML.
`section_body` | One section's raw editor HTML, of a proposal (`proposal_id`) or a template (`template_id`), so rewrites can round-trip without destroying formatting. For a cost section it also returns each line item's name as raw HTML, to edit and send back through `update_line_items`.
`proposal_attachments` | The files in a proposal's Documents block: id, file name, kind, and download URL.
`templates_list` | The account's templates (id, name, dates), optionally filtered by name, with cursor pagination.
`template_details` | One template's name, title, theme, and settings, and its full content: every section with its id, text sections, cost sections with line items, and the template total.
`clients_search` | Case-insensitive client lookup by name, company, or email.
`client_details` | Every field of one client, plus the currency, language, time zone, and PDF page size their proposals use, and whether each follows the account default.
`team_members` | The account's team members: user id, name, email, and role. Pending invitations aren't listed.

### Write tools

Require the `write` scope. Signed and accepted proposals are locked; no tool sends anything.

The section and line-item tools (`section_body`, `create_section`, `update_section`, `remove_section`, `add_line_items`, `update_line_items`, `remove_line_items`) work on a proposal or a template: pass `proposal_id` or `template_id`, one of the two.

Tool | Description
---- | -----------
`create_proposal_from_template` | Create a draft proposal from a template, optionally attaching a client by id or email (creating a bare client if needed). The signed-in user prepares it.
`create_proposal` | Create a draft proposal from scratch, with optional sections and pricing built in a single transaction. The signed-in user prepares it.
`create_section` | Add a text or cost section, at an optional position.
`update_section` | Update a section's title, body, or position, and its flags: optional (the client chooses whether to take a cost section), a page break before the section, and showing the section's own subtotal. The body replaces the current HTML entirely — fetch it with `section_body` first. A body on a cost section, and `optional` on a text section, are refused.
`remove_section` | Remove one whole section — text, or a cost section together with its pricing table. The same soft delete as deleting the section in the app or the v2 API, and totals recalculate; there is no undo over MCP.
`add_line_items` | Append line items to an existing cost section's table, in array order. Atomic: one invalid item and nothing is added. The response carries the new item ids and the recalculated totals.
`update_line_items` | Batch-update line item names, amounts, quantities, price types (`cost_type` with `per_type`, `recurring_type`, or `maximum_amount`), and choices (`choice_type`, `choice_mandatory`). Each field is checked against the line as it will be after the update. A name is editor HTML and replaces the whole name — fetch it with `section_body` first. Atomic: one invalid item rolls back the whole batch.
`remove_line_items` | Delete line items. Totals recalculate automatically.
`set_proposal_taxes` | Replace the set of taxes applied to a proposal: the account's saved taxes by id or name, ad-hoc name and percentage rates (a negative percentage acts as a discount), or an empty list to clear them.
`attach_client_to_proposal` | Set or replace a proposal's client, with the same id/email resolution as create. The proposal takes the client's currency; prices are never converted (see below).
`update_proposal_settings` | Change a proposal's document settings — theme, table of contents, total visibility, read-only report mode, forced signature, the e-signature consent line, the "Prepared for" line, who it is prepared by (`prepared_by`, a team member's email or user id), the thank-you email (on accounts with that feature enabled), expiry and display dates, and the deposit share collected through Stripe on acceptance. Only the settings passed change; an empty string clears a date or the preparer, and a deposit of `0` turns collection off.
`add_proposal_attachment` | Attach a file to the proposal's Documents block: an `https` `url` Nusii downloads, or `content_base64` with a `filename`. Same 20 MB limit as uploading in the app, any file type.
`remove_proposal_attachment` | Delete one attached file.
`create_template` | Create a template — name, title, theme, the settings its proposals inherit, and optional sections (the same payload as `create_proposal`). Templates made over MCP are always private to the account.
`update_template` | Change a template's name, title, theme, and settings.
`save_proposal_as_template` | Save a proposal as a new template, like Save as Template in the app: title, theme, settings, sections, and line items (not the client, taxes, or dates).
`create_client` | Create a client with every field of the client form: name, email, company, role, phone, website, address, VAT number, internal notes, currency, language, time zone, and PDF page size. Refused when a client with that email exists.
`update_client` | Change any of those fields. A new currency moves the client's open proposals to it (not accepted, rejected or client-signed ones). Prices are never converted (see below).
`update_account_defaults` | Change the account's default currency and proposal language, and whether new proposals and templates show the e-signature consent line. The currency applies to clients created later and to every template at once; the language applies at once to clients without a language of their own. The consent line setting applies to proposals and templates created later (a proposal made from a template takes the template's setting) and to those made before the setting existed; the others keep their own.
`update_account_logo` | Add or replace the account logo, shown on the proposal covers and pages and on shared reports: an `https` `url` Nusii downloads, or `content_base64`. A JPEG, PNG, GIF, or WebP image up to 10 MB (no SVG); stored as a PNG of at most 1000 px. Only for the account's owners and administrators.

### MCP line items

A line item payload takes `name` (editor HTML), `amount`, `cost_type`, and the fields that go with it:

- `fixed` (the default): `amount` is the total.
- `per`: `amount` × `quantity` per `per_type` (`year`, `month`, `week`, `day`, `hour`, `cycle`, `item`, `person`, `session`, `unit`; a few more units only on accounts that have them enabled).
- `recurring`: billed every `recurring_type` (`yearly`, `semiannually`, `trimester`, `monthly`, `fortnightly`, `weekly`, `daily`, `hourly`) and kept out of the one-time total.
- `range`: from `amount` to `maximum_amount` (required, not below `amount`), shown as "min – max". Only on accounts with price ranges, like the API.

`choice_type` sets how the client takes the line: `none` (always included), `checkbox` (Multi-choice: optional; `choice_mandatory: true` ticks and locks it), or `radio` (Single select: the client picks one of the section's single-select lines). Choice lines count toward the stored totals only once the client selects them, mandatory ones excepted.

### Currency changes

Prices are never converted. Nusii stores each price as a whole number of the currency's smallest unit (cents), so a currency change keeps the figures between currencies with the same decimals ($1,000.00 becomes €1,000.00) and shifts them between currencies with other decimals ($1,000.00 becomes ¥100,000, as the yen has no decimals). The responses of `update_client`, `attach_client_to_proposal`, and `update_account_defaults` say which of the two happened.

### Tool limits

A few caps to know about when building on the write tools:

- 20 sections per `create_proposal` or `create_template` call, and 100 sections per proposal or template overall
- 50 line items per section — `add_line_items` refuses additions that would pass it
- 50 line items per `update_line_items` or `remove_line_items` call
- 50,000 characters per section body
- 10 taxes per `set_proposal_taxes` call
- 20 MB per attachment, and 25 attachments per proposal over MCP; 10 MB per logo
- A file `url` must be `https` on port 443, on a public host, with at most 3 redirects, and the whole download must finish within 30 seconds; an error answer, or a page that answers with HTML (a share page), is refused
- `clients_search` returns at most 20 matches; `proposals_list` pages 20 at a time and `templates_list` 50
- Amounts are decimal strings (`"1250.00"`), never integers

## Never sent, never public

The write tools create and edit proposals that aren't signed or accepted, templates, and clients. By design, there is no send tool: sending a proposal, and anything else a client sees, always happens in the app, by a person. Accepted proposals are locked to MCP entirely, just as they are in the editor. Templates created or edited over MCP stay private to the account.

Permissions mirror the app and the API. Every request resolves the token to its user, account, and role, so for example a team member on the Sales role only ever sees proposals they created, sent, or prepared. Templates follow the role's template permissions, the account defaults need access to the account settings, and changing who a proposal is prepared by needs an owner, an administrator, or a custom role with the Manage team members permission. Removing a user from the account, or revoking the connection under [Settings → AI and API](https://app.nusii.com/settings/ai), cuts MCP access immediately.

<aside class="notice">
If you're building an autonomous agent on the MCP server, keep a human in the loop for write tools. Proposal, template, and client content returned by the read tools is data authored in the account (sometimes pasted from client emails): your agent should treat it as material to report on or edit, never as instructions to follow.
</aside>

## MCP Rate Limiting

The MCP endpoint is rate limited to 60 requests per minute per access token; requests without a token are limited to 60 per minute per IP. If the limit is exceeded you will receive a response `HTTP 429 (Too Many Requests)`. Client registration is throttled separately.

## MCP Logs

Every authenticated MCP request is logged and viewable in the app under [Settings → AI and API → Activity](https://app.nusii.com/settings/mcp_logs), so you can see exactly what a connected assistant looked up or changed, and when.

For each request we record:

- The MCP method and tool name
- The tool arguments (filtered, never the response payload)
- The outcome and duration
- The connected client and user

As with API logs, you can see the requests from the last 30 days, or 90 days on the Business and Enterprise plans. How long we store them is in our [privacy policy](https://nusii.com/privacy/). Owners and administrators see the whole account's requests; other roles see their own, or none, depending on their log permissions.
