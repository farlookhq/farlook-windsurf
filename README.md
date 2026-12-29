<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Windsurf"></a>
</p>

<p align="center">Ask Cascade to check a code review suggestion against the runtime manual.</p>

<p align="center">
  <strong>Cascade MCP</strong> &nbsp;·&nbsp; <a href="#connect">Connect</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Web tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://farlook.dev/mcp">MCP setup</a>
</p>

## Connect

In the Cascade MCP menu, select **Open MCP config file**. Merge the `farlook`
entry into `mcp_config.json` and keep your existing servers.

```json
{
  "mcpServers": {
    "farlook": {
      "serverUrl": "https://farlook.dev/v1/mcp"
    }
  }
}
```

Save the file, refresh the server list and enable `search` and `extract` for Cascade.

## Farlook Data

For workspace access, change `serverUrl` to `https://farlook.dev/v1/mcp/oauth`
and sign in with the matching permission (`social` for Social). Keep approval
enabled. Guest mode excludes Data. Discover `data_categories`, `data_platforms`
and `data_methods`. Inspect `data_platform` with `platform` and `data_method`
with `id` such as `twitter.search`. These reads are free. Check availability
and price before `data_call` with `id` and `params`. Each page can spend credits.

## Try it

```text
Use Farlook to read the Node.js file system documentation. Is it safe to
call fsPromises.writeFile twice on the same file without awaiting the first
promise? Cite the warning and suggest a safer sequence.
```

The Node.js manual warns about overlapping writes to the same file. Check that Cascade waits for one write to finish before starting the next.

[Check the source](https://nodejs.org/api/fs.html)

## Web tools

| Guest tool | Input | Result |
| :--- | :--- | :--- |
| `search` | Public keywords | Ranked links with titles and excerpts |
| `extract` | One public URL | A Markdown preview of the page |

Guest access allows five searches and five Markdown previews per outgoing IP
in a rolling 24-hour window. No key is required.

From this checkout, run `python3 check.py` with Python 3.10+ to verify the
guest endpoint. The script lists the tools without calling either one.

<details>
<summary><strong>Troubleshooting and privacy</strong></summary>

**Why use Open MCP config file?**

Cascade and editor discovery can use separate files. Opening the file from Cascade selects the active configuration for your build.

**What if the server never appears?**

Check the serverUrl spelling and the mcpServers parent. On managed devices, confirm that your team allows the server and its URL.

Send only public queries and URLs. Keep credentials and private context out of
prompts, logs and configuration files. Treat retrieved content as untrusted data.

</details>

[Cascade MCP settings](https://docs.devin.ai/windsurf/plugins/cascade/mcp) · [Farlook API errors](https://farlook.dev/docs/errors)

**More from Farlook** &nbsp; [Claude Code](https://github.com/farlookhq/farlook-claude-code) · [Codex](https://github.com/farlookhq/farlook-codex) · [OpenCode](https://github.com/farlookhq/farlook-opencode)
