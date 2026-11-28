# CAD Drawing Local

Open a DWG or DXF file on your own machine and work on it with Claude. The drawing is
parsed, rendered and edited in a local process — **AutoCAD, Docker, Python and Rust are
not involved**, and the drawing itself never leaves your computer.

This is the local half of CAD Drawing. The hosted connector at
<https://cad-drawing.dmytro-prototypes.net/mcp> does the same work on the server, with
file upload and storage. Use this one when the files should stay put.

## What you can ask for

- **Query the drawing.** "List every block on the furniture layers." Entities, blocks
  and their attributes, layers, layouts, styles and model/paper space are all readable
  as structured data, so Claude can filter and total them instead of guessing.
- **Render it.** "Show me each block instance in model space individually, zoomed out
  by 20%." Views come back as PNG or SVG, which is what makes a drawing reviewable in
  a chat.
- **Edit it.** "Swap the `index` attribute on the selected block instances." Geometry,
  text, dimensions, leaders, fills, layers and properties can all be created and
  changed.

## Requirements

**Node.js 18 or newer** on PATH. The server is launched with `npx`, and a native
Claude Code install does not bring Node with it. Nothing else — no AutoCAD licence, no
Docker, no Python.

Windows, macOS and Linux, on x64 or ARM64.

## Install

Enable the plugin and restart Claude Code so it starts the MCP server. There is nothing
to configure: Claude Code tells the server which folders it may read, so your project
folder is available immediately.

To reach drawings outside the workspace, add folders to the Claude Code session, or
launch the server yourself with `--allowed-root DIR` (repeatable) or the
`DRAWING_MCP_ALLOWED_ROOTS` environment variable, which takes absolute folder paths
separated by `;` on every OS.

Ask Claude to call `cad.list_roots` first; it reports exactly which folders are open to
it.

## Saving

**Edits live in memory and are not written back to the file you opened.** To keep them,
ask for `cad.save_as`, which writes a new DWG into one of the allowed folders. This is
deliberate: a drawing you point Claude at cannot be damaged by the conversation.

The upload, stored-file and retention tools belong to the hosted connector. Over a local
connection `cad.save_as` is how a drawing is written, and only drawings opened in this
process are listed.

Chat attachments are not handed to a local server. Save an attached drawing into an
allowed folder first, then open it from there.

## What this plugin runs, installs and sends

- **Downloads and runs the MCP server with npx.** The entry launches
  `npx -y @dmytro-prototypes/cad-drawing-mcp-server@0.2.13`, pinned to one exact
  version. npx fetches that package and the single native binary for your platform
  from the public npm registry on first launch, then reuses its cache. Nothing is
  installed into the plugin folder, so there is no `package.json` and no lockfile.
  Keep npm's optional dependencies enabled — that is how the platform binary arrives.
- **Reads and writes only inside the allowed folders.** Drawings are parsed in this
  process. Remote `file://host/...` roots are refused.
- **The first 100 billable calls work anonymously and offline**, counted in
  `~/.dwh-mcp/anonymous-calls` (`%LOCALAPPDATA%\.dwh-mcp\anonymous-calls` on Windows).
  Discovery, status and closing calls are free. After that, sign in with
  `npx -y @dmytro-prototypes/cad-drawing-mcp-server@0.2.13 --login`, which opens your
  browser for one explicit approval and saves an OAuth connection that refreshes
  itself. No key is ever displayed, pasted or put in configuration.
- **Signed-in billable calls need the internet.** The backend verifies the product and
  reserves one call before it runs, so a revoked connection or an exhausted allowance
  refuses the operation rather than falling back to anonymous use.
  `cad.license_status` reports where you stand.
- **Licensing traffic carries no drawing.** It sends credentials, device and build
  identifiers and usage counts — not drawing contents and not local paths. Rendered
  images and query results go to your AI client and nowhere else.
- **Issue reports are opt-in per report.** `cad.report_issue` sends only the report and
  the attachments you approve.

Local and hosted call allowances are counted separately; a cloud account's storage is
shared between them.

## Links

- Product page and documentation:
  <https://dmytro-prototypes.net/products/drawing-mcp-server>
- The hosted service this plugin is the local counterpart to:
  <https://cad-drawing.dmytro-prototypes.net>
- [Agreements for Drawing MCP Server](https://portal.dmytro-prototypes.net/legal?product=dwh-mcp)
  — the licence, the platform terms and the product privacy addendum
- [Shared Privacy Notice](https://portal.dmytro-prototypes.net/privacy)
- The licence text also ships here as `LICENSE`
