# android

An Android phone that agents can see and operate, through
[Mobile MCP](https://github.com/mobile-next/mobile-mcp):

- **The packages** `android-tools` (adb) and `scrcpy` from the Arch repositories. systemd's own
  udev rules already give the signed-in user a phone's adb interface.
- **The MCP server** `@mobilenext/mobile-mcp`, at the release `mise.toml` pins, which mise
  installs from npm with the Node.js it runs on. Shaffy OS adds it as `mobile` to Claude Code,
  Claude Desktop and Codex, which start it with `mise exec npm:@mobilenext/mobile-mcp -- mcp-server-mobile`.

What it can do: while a phone is connected and has allowed this computer's adb key, the server
can read the screen and its accessibility tree, tap, swipe and type, list, start, install and
uninstall apps, clear their data, open links and record the screen, all with adb's rights on
the phone. It does nothing until an agent calls one of its tools, and agents ask before they
call one unless you allow it. Its anonymous usage reports to PostHog and Scarf stay off
(`MOBILEMCP_DISABLE_TELEMETRY`). Its cloud-device tools reach Mobile Next's service only when
you sign in to it. Nothing is installed as root, apart from the packages.

## Use it

After you list the profile, `./bin/shaffy apply --system --tags packages` installs the
packages, `./bin/shaffy apply --home` adds the MCP server to the agents, and
`./bin/shaffy update` installs it. Then restart Claude Desktop and any running agent
sessions.

On the phone, turn on **Settings › System › Developer options › USB debugging** (tap
**Settings › About phone › Build number** seven times to show Developer options), connect it,
and allow this computer when the phone asks. `adb devices` then lists it as `device`.

Without a cable, use **Wireless debugging** in the same menu: **Pair device with pairing
code** shows an address and a code for `adb pair ADDRESS`, after which `adb connect ADDRESS`
connects to the address the Wireless debugging screen shows. `scrcpy` mirrors the phone in a
window, so you can watch and take over.

Some screens refuse to be captured, such as banking apps and password fields; the agent sees
them as black.

## Update it

Set the new release in `mise.toml` and in this README, and read its changes for new tools or
settings first.

## Licence

MIT, as the repository. Mobile MCP itself is Apache-2.0; nothing of it is copied here.
