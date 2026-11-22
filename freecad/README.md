# freecad

FreeCAD, and [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) so that agents can model
in it:

- **The package** `freecad` from the Arch repositories.
- **The addon** `FreeCADMCP`, copied unchanged from FreeCAD MCP's release 0.1.32 into FreeCAD
  1.1's addon folder, `~/.local/share/FreeCAD/v1-1/Mod/`. It adds the **MCP Addon** workbench,
  whose **Start RPC Server** opens an XML-RPC server on `127.0.0.1:9875`.
- **The MCP server** `freecad-mcp` of the same release, which mise installs on the system
  Python. Shaffy OS adds it as `freecad` to Claude Code, Claude Desktop and Codex, which
  start it with `mise exec pypi:freecad-mcp -- freecad-mcp`. Codex's entry also serves the
  Codex in the ChatGPT desktop app.

What runs code: FreeCAD runs the addon, and while its RPC server runs, the MCP server can
send it Python to execute, with your rights. The RPC server starts only when you click
**Start RPC Server** (its **Auto-Start Server** setting is off), accepts connections from
this machine only, and refuses requests from web pages. Remote connections and its token
stay off. Nothing is installed as root, apart from the package.

## Use it

After you list the profile, `./bin/shaffy apply --system --tags packages` installs FreeCAD,
`./bin/shaffy apply --home` places the addon and adds the MCP server to the agents, and
`./bin/shaffy update` installs the MCP server. Then open FreeCAD, select the **MCP Addon**
workbench, click **Start RPC Server**, and restart Claude Desktop and any running agent
sessions.

ChatGPT's own chats cannot start a server on your machine; they reach only remote MCP
servers. Use Codex, in the terminal or in the ChatGPT desktop app.

## Update it

The addon and the MCP server warn when their releases differ, so they move together:
replace `FreeCADMCP/` with `addon/FreeCADMCP` of the new release and its `LICENSE`, list
exactly its files in `profile.yaml` and `REUSE.toml`, and set the same release in
`mise.toml`. A file the new release drops stays in FreeCAD's addon folder, where FreeCAD can
still import it, until you delete it there.

A later FreeCAD release reads its addons from another folder, such as `v1-2`. Move the
assets' targets with it.

## Licence

FreeCAD MCP's files in `FreeCADMCP/` are MIT, copyright 2025 Shirokuma (k tanaka), as its
`LICENSE` says. `REUSE.toml` at the repository's root names them.
