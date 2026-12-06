# Trailshot plugin for Codex

Screenshots and screen recording on Windows for Codex: capture a monitor, a region or a single window (even when it is covered) with correct colors when HDR is on, mark it up with arrows, boxes, text and blur, record MP4 or GIF, and find buttons and fields through UI Automation. It also adds the **document-a-flow** skill.

## Requirements

- Windows 10 or 11 and the free **Trailshot app** from [trailshot.app](https://trailshot.app), in its default location (`%LOCALAPPDATA%\Programs\Trailshot`), or from the [Microsoft Store](https://apps.microsoft.com/detail/9NTB55V2XNVS). The plugin finds either one.
- In Trailshot, Settings, **AI agents**: turn on **Allow AI agents** and copy the **access token**.

## Install

Save the access token once as a user environment variable, add the plugin and restart Codex (PowerShell):

<!-- gerado:codigo:cmd-codex-plugin (fonte: docs/fonte/conectar.toml; rode python tools/docs.py, não edite aqui) -->
```powershell
setx TRAILSHOT_TOKEN "YOUR_TOKEN"
codex plugin marketplace add lucasndas/trailshot-releases
codex plugin add trailshot@trailshot
```
<!-- /gerado:codigo:cmd-codex-plugin -->

Everything stays on your PC: the MCP server talks to the Trailshot app over a local pipe, with no network port. See the [privacy policy](https://trailshot.app/privacy/) and the [MCP reference](https://trailshot.app/docs/mcp/).
