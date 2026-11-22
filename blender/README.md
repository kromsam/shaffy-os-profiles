# blender

Blender, and Blender Lab's [MCP server](https://www.blender.org/lab/mcp-server/) so that
agents can inspect scenes, run Python and render in it:

- **The package** `blender` from the Arch repositories.
- **The add-on** `mcp` of Blender Lab's release 1.0.3, copied unchanged from its
  `mcp-1.0.3.zip` into Blender 5.3's local extension repository,
  `~/.config/blender/5.3/extensions/user_default/`, with the licence its repository added
  after that release. Its preferences start and stop a socket server on `localhost:9876`.
- **The MCP server** `blender-mcp` of the same release. It is not on PyPI (`blender-mcp`
  there is a different project), so uv builds it from release 1.0.3's commit on the system
  Python. Shaffy OS adds it as `blender` to Claude Code, Claude Desktop and Codex. Codex's
  entry also serves the Codex in the ChatGPT desktop app. It needs `uv` and `git`, which
  Shaffy OS installs unless your supplement omits them.

What runs code: the MCP server can run Python in Blender, with your rights, in two ways.
It can start `blender --background` on a saved `.blend` file and run code there, which
needs only the package, not the add-on, a running Blender or online access. When that file
is open in Blender with unsaved changes, it saves a copy beside it for the run and deletes
the copy afterwards. And while the
add-on's socket server runs, it can run code in the open Blender. That server takes no
token and listens on `localhost` by default, so any program on this machine can use it,
under any account. Blender starts it only when online access is on, a setting for all of
Blender. Once you enable the add-on, it starts with Blender; untick **Auto Start** in its
preferences to start it yourself. Text in a `.blend` file from someone else reaches the
agent too, so open such files with care while an agent works in Blender. The MCP server's
first start downloads it and its Python packages, as PyPI had them on the date in
`profile.yaml`, and uv keeps them in its cache. Nothing is installed as root, apart from
the package.

## Use it

After you list the profile, `./bin/shaffy apply --system --tags packages` installs Blender
and `./bin/shaffy apply --home` places the add-on and adds the MCP server to the agents.
Run the server's help once in a terminal, so that uv downloads and builds it before an agent
waits for it, and again after an update of the profile or a `uv cache clean`:

```sh
/usr/bin/uvx --python /usr/bin/python3 --exclude-newer 2026-11-19T00:00:00Z --from "git+https://projects.blender.org/lab/blender_mcp.git@2cea8d566dde07fbac28a61d698909d69724e853#subdirectory=mcp" blender-mcp --help
```

Then set the two settings below in Blender, and restart Claude Desktop and any running agent
sessions.

### Set in Blender

Blender keeps these two settings in its own preferences, `userpref.blend` in
`~/.config/blender/5.3/config/`, a binary file that Blender rewrites itself, so the profile
cannot set them. A script that set them at every start could, but then you could not turn
either off, and online access is a setting for all of Blender. Set them once:

1. **Online access.** Under **Edit > Preferences > System > Network**, tick **Allow Online
   Access**. Blender's first start may ask the same. Without it, the add-on's server does
   not start.
2. **The add-on.** Under **Edit > Preferences > Add-ons**, tick **MCP**. Expanded, its entry
   says **Server is running**, and from then on the server starts with Blender.

Blender saves its preferences when it quits. If you turned off **Auto-Save Preferences** in
the menu (☰) at the bottom left of the preferences, click **Save Preferences** there
instead. A new Blender release starts with new preferences unless you load the previous
release's, so set both again then.

Install neither of the other copies: Blender Lab's extension repository,
`https://lab.blender.org/`, offers the same add-on, and Claude Desktop's directory the same
server. Two add-ons compete for the port, and Claude Desktop would list the server twice.
The next home apply also overwrites an add-on installed over this one.

ChatGPT's own chats cannot start a server on your machine; they reach only remote MCP
servers. Use Codex, in the terminal or in the ChatGPT desktop app.

When Blender's next release arrives, **MCP** is missing from its add-ons until this profile
moves to that release's folder, and the agents' Blender tools fail to reach it. Update the
profile then, or ask for that update.

## Update it

The add-on and the MCP server come from one release, so they move together: replace `mcp/`
with the files of the new release's `mcp-VERSION.zip`, keep `LICENSE`, list exactly its
files in `profile.yaml` and `REUSE.toml`, and set the release's commit, and a date three
days before the profile's release, in the server's arguments in `profile.yaml` and in the
command above. A file the new release drops stays in Blender's extension folder until you
delete it there.

A later Blender release reads its extensions from another folder, such as `5.4`. Move the
assets' targets with it.

## Licence

Blender Lab's files in `mcp/` are GPL-3.0-or-later, copyright 2026 Blender Authors, as their
headers and `LICENSE` say. `REUSE.toml` at the repository's root names them.
