# TrayPage skill and Claude Code plugin

Create HTML or Markdown pages, collect browser review feedback, and publish revised
versions with [TrayPage](https://tray.page).

The Claude Code plugin bundles the existing TrayPage skill and the HTTP MCP
connection. Both installation methods use the same root `SKILL.md`; there is no
second copy to keep in sync.

## Claude Code plugin

Run these commands in Claude Code:

```text
/plugin marketplace add 8d-inc/traypage-skills
/plugin install traypage@traypage
```

Reload plugins with `/reload-plugins`, or start a new session. Open `/mcp`, select
the TrayPage server added by the plugin, and authenticate in the browser. Choose
the organization, accessible projects, and default project on the consent screen.
The plugin uses OAuth; it does not contain or ask you to paste an API token.

Then ask naturally, or invoke the skill explicitly:

```text
/traypage:page Create a Markdown report as a draft and give me its review URL.
```

If you already installed the standalone skill, it can remain installed; the plugin
skill is exposed as `traypage:page` by the plugin; the standalone skill keeps its
`traypage` name. The command prefix identifies the plugin. Existing MCP configurations for the same
endpoint may take precedence over the plugin connection. Use the server shown in
`/mcp` and authenticate it; you do not need to add a second connection manually.

Update an installed plugin with:

```bash
claude plugin marketplace update traypage
claude plugin update traypage@traypage
```

Reload plugins or start a new session after updating.

## Standalone skill for Claude Code, Codex, and other agents

The existing installation continues to work:

```bash
npx skills add 8d-inc/traypage-skills -g
```

This installs the skill only. Connect MCP separately using the
[MCP setup guide](https://tray.page/docs/en/mcp).

## Connected browser review

MCP creates drafts, publishes versions, and handles review comments. To let an
agent wait for browser review completion and continue with revisions, install the
CLI with Node.js 22 or newer and authenticate it separately:

```bash
npm install -g @traypage/cli
traypage auth login
traypage auth status
```

The MCP login and CLI login are separate. Select matching organization/project
access when using them together.

For a later change request in T3 Code or standalone Codex, use Node.js 22.13 or
later and a CLI whose help lists both `review ensure` and `review follow`.
Run this from the original conversation
after creating each draft through MCP:

```bash
traypage review follow --page <page_id> --version <version_number>
```

Check `agent_connected` and open the returned version URL. Select **Request changes**
as the signed-in page creator. For CLI uploads, use `traypage publish <file> --follow`.

The CLI starts a background listener without registering a service. The skill uses
`traypage review ensure` to restore existing follows when the agent next uses TrayPage.
If the host stops child processes, requests saved with **Send on reconnect** can wait
until then. Inspect the current state with `traypage review status`.

For optional recovery when Claude Code starts a session on macOS or Linux, run
`traypage review hook` and inspect the printed settings. Append just the entry to
`hooks.SessionStart` in your user settings. Remove it to opt out. The plugin does not
install hooks. Other hosts with startup commands can run `traypage review ensure --quiet`.
After upgrading the CLI, use `traypage review restart` to hand off its background listener
and regenerate the hook if the executable paths changed.

For a live review, keep the agent waiting with this command instead:

```bash
traypage review start --page <page_id> --version <version_number> --watch
```

Open the session-specific review URL printed by that command. When you finish the
review in the browser, the waiting agent receives the result and can create a
revised draft. Starting a review does not publish the draft. See the
[CLI guide](https://tray.page/docs/en/cli) for the full workflow.

## Self-hosted instances and review links

By default, the plugin connects to TrayPage SaaS at `https://tray.page/api/mcp`.
To use a self-hosted TrayPage instance, point the MCP endpoint and (if you use
connected review sessions) the CLI API base URL at your instance's API address:

```bash
export TRAYPAGE_MCP_URL=http://localhost:3000/api/mcp
export TRAYPAGE_API_BASE_URL=http://localhost:3000
```

Keep `TRAYPAGE_MCP_URL` on the MCP endpoint (`/api/mcp`) and
`TRAYPAGE_API_BASE_URL` (or `--api-base-url`) on the matching API origin without
`/api/mcp`.

### Reachable review links across devices (`REVIEW_ORIGIN`)

If your agent talks to TrayPage over `http://localhost:3000` or an internal
address, you can keep that local/internal API connection while having TrayPage
return a single HTTPS review link reachable from another device (such as a phone
or another laptop).

Set `REVIEW_ORIGIN` in your **TrayPage server configuration** to an HTTPS origin
that already reaches the same authenticated TrayPage review UI—for example a
Tailscale or private reverse proxy host:

```bash
REVIEW_ORIGIN=https://reviews.example.com
```

Important notes for administrators and users:

- **Server-side setting only**: do not set `TRAYPAGE_MCP_URL`,
  `TRAYPAGE_API_BASE_URL`, or `--api-base-url` to `REVIEW_ORIGIN`. MCP and CLI
  keep talking to your local or internal API endpoint, and the server returns
  human-facing `review_url` values with `REVIEW_ORIGIN` applied (preserving the
  version number and `reviewSession` parameter).
- **Network routing and access control are prerequisites**: setting
  `REVIEW_ORIGIN` alone does not create HTTPS routing, Tailscale exposure, SSO,
  or access controls. Expose the same TrayPage instance on that HTTPS origin
  before configuring `REVIEW_ORIGIN`, and never put secrets or tokens in the
  origin.
- **Scoped to `review_url` only**: `REVIEW_ORIGIN` affects human-facing
  `review_url` responses for page creation, revisions, and review sessions. It
  does not change `share_url`, authentication, API endpoints, watch/poll/socket
  connections, `/viewer/...` URLs, or page visibility and publishing. When
  `REVIEW_ORIGIN` is unset (or on TrayPage SaaS), default URL resolution is
  unchanged—including local-only setups.
- **Matching MCP and CLI environments**: because the returned `review_url` host
  can differ from the API host when `REVIEW_ORIGIN` is set, verify that MCP and
  CLI target the same TrayPage instance by comparing `TRAYPAGE_MCP_URL` against
  `traypage auth status` (`TRAYPAGE_API_BASE_URL`), not by comparing the
  `review_url` hostname.

### Server version compatibility

`REVIEW_ORIGIN` and per-version `review_url` responses from
`create_page_version` require a compatible newer version of the TrayPage server
(and matching CLI/MCP support).

On older self-hosted TrayPage servers:

- `REVIEW_ORIGIN` is ignored until the server is upgraded, so `create_page` and
  review sessions continue returning the server's default origin.
- `create_page_version` may omit `review_url`. When that happens and no CLI
  review session URL is available, the skill instructs the agent to report the
  saved `page_id` and `version_number` (as a draft) and note that no
  `review_url` was returned—rather than guessing a URL, re-creating the page, or
  publishing the draft. Upgrade the TrayPage server to enable `REVIEW_ORIGIN`
  and revision `review_url` responses.

## Local development

Load this checkout for a single session without installing it globally:

```bash
claude --plugin-dir /absolute/path/to/traypage-skills
```

To exercise the marketplace install path before merging, use the local checkout:

```text
/plugin marketplace add /absolute/path/to/traypage-skills
/plugin install traypage@traypage
```

If the `traypage` marketplace already points to GitHub, use `--plugin-dir` for local
testing rather than replacing your existing marketplace.

The default MCP endpoint is `https://tray.page/api/mcp`. Override it for a local or
staging TrayPage instance before launching Claude Code:

```bash
TRAYPAGE_MCP_URL=http://localhost:3000/api/mcp \
  claude --plugin-dir /absolute/path/to/traypage-skills
```

Authenticate against that instance via `/mcp`. If you also use connected review
sessions there, set the CLI API base URL to the origin, without `/api/mcp`:

```bash
TRAYPAGE_API_BASE_URL=http://localhost:3000 traypage auth login
TRAYPAGE_API_BASE_URL=http://localhost:3000 \
  traypage review start --page <page_id> --version <version_number> --watch
```

Keep these overrides pointed at the local or staging API endpoint even if the
server configures `REVIEW_ORIGIN` for human-facing review links (see
[Self-hosted instances and review links](#self-hosted-instances-and-review-links)).

Validate the package using Claude Code:

```bash
claude plugin validate --strict .claude-plugin/plugin.json
claude plugin validate --strict .claude-plugin/marketplace.json
```

Package contents:

```text
.claude-plugin/plugin.json       plugin metadata; exposes the root skill as page
.claude-plugin/marketplace.json  marketplace catalog
.mcp.json                       HTTP MCP connection with OAuth
SKILL.md                        shared create/review/publish/revise instructions
agents/openai.yaml              existing Codex skill metadata
```

The plugin does not require a build, bundled server, or startup hook. Page storage,
permissions, comments, and version management run in TrayPage itself.
