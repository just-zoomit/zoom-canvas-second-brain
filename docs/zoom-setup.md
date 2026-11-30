# Connect Zoom Canvas to Claude Code

Use a Zoom account with Canvas access, permission to configure a Zoom Marketplace General App, and Node.js with npm. The direct CLI route below was verified with Claude Code 2.1.229 and the Zoom Public Client ID. Anthropic documents that 2.1.231 restored the localhost callback. A fresh public-client login on newer versions is unverified for this setup. [Claude Code callback behavior](https://code.claude.com/docs/en/mcp#use-pre-configured-oauth-credentials)

## Configure the Zoom app

In [Zoom App Marketplace](https://marketplace.zoom.us/), create a General App for user-authorized OAuth or open one you can configure. In **Development**, enable **Use Public Client OAuth** under **App Credentials**. Save the following URL in the public client’s redirect settings or the shared **OAuth Allow Lists**. Copy the **Development Public Client ID**. [Zoom public-client setup](https://developers.zoom.us/docs/integrations/PKCE/#register-a-loopback-redirect-uri)

```text
http://127.0.0.1:8080/callback
```

For Focus Board, start with `docs:write:import` to create a document with content and `docs:read:export` to read it. Add `docs:update:content` if you’ll have Claude update the document after the second session. If Claude proposes a different tool, check its scope below before approving the call.

## Register and sign in

**In your terminal**, change into the project folder you’ll work in. Run these commands with your Zoom Public Client ID. The registration is local to that folder. If `zoom-canvas` already exists for the folder and is connected, reuse it. If your working connection uses another name, substitute that name in the walkthrough prompts.

```sh
npx --yes @anthropic-ai/claude-code@2.1.229 --version

npx --yes @anthropic-ai/claude-code@2.1.229 mcp add \
  --scope local --transport http \
  --client-id YOUR_ZOOM_PUBLIC_CLIENT_ID --callback-port 8080 \
  zoom-canvas https://mcp.zoom.us/mcp/canvas/streamable
```

**Launch the pinned CLI** from the same folder for both tutorial sessions.

```sh
npx --yes @anthropic-ai/claude-code@2.1.229
```

**At the Claude Code prompt**, open the MCP menu.

```text
/mcp
```

Select **zoom-canvas**, choose **Authenticate**, and complete Zoom consent in the browser. Confirm the entry shows **Connected**. If Zoom returns error 4700, check that the decoded `redirect_uri` is the numeric URL above and that the Public Client ID and saved redirect belong to the same Development app. If the CLI requests extra scopes, review the request before consenting. Return to the [Focus Board walkthrough](demo-walkthrough.md) once connected.

## Tool and scope reference

| Operation | Documented tool | Zoom scope |
| --- | --- | --- |
| Create with content | `create_file_with_content` | `docs:write:import` |
| Create empty file if required | `canvas_create_file` | `docs:write:file` |
| Export or read spec | `get_file_content`, `canvas_get_spec` | `docs:read:export` |
| Read metadata | `canvas_get_file_metadata` | `docs:read:file` |
| Discover files | `canvas_file_search` | `canvas:write:file_search` |
| Insert content | `canvas_insert_block` | `docs:write:content` |
| Targeted edit | `canvas_update_block`, `canvas_replace_range_of_blocks` | `docs:update:content` |
| Create table, columns and rows | `canvas_data_table_create_data_table`, `canvas_data_table_create_column`, `canvas_data_table_create_rows` | `canvas:write:data_table` |
| Discover tables and columns, query rows | `canvas_data_table_list_data_tables`, `canvas_data_table_list_columns`, `canvas_data_table_query_rows` | `canvas:read:data_table` |
| Update rows | `canvas_data_table_update_rows` | `canvas:update:data_table` |

Skip empty-file creation scope when import is sufficient. Omit table scopes when choosing the document fallback. The documented search scope contains `write` in its name and grants file discovery. No delete or sharing tools are needed. Exact input and output schemas must be verified from authenticated MCP discovery. See the [Zoom Canvas MCP tool catalog](https://godevelopers.zoom.us/docs/mcp/zoom-canvas-mcp-server/).
