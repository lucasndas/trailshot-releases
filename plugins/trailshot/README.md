# Trailshot plugin for Claude Code and Cursor

Screenshots and screen recording on Windows for Claude. With this plugin Claude can capture a monitor, a region or a single window (even when it is covered) with correct colors when HDR is on, draw arrows, boxes, text and blur on the image, record MP4 or GIF, and find the exact position of buttons and fields through UI Automation. Agent actions (clicking and typing in apps) are a separate opt-in in the app.

It also adds the **document-a-flow** skill: ask Claude to "document how to do X" and it produces a numbered set of annotated screenshots, checked one by one, with personal data blurred.

## Requirements

- Windows 10 or 11.
- The free **Trailshot app**, from [trailshot.app](https://trailshot.app) (default location `%LOCALAPPDATA%\Programs\Trailshot`) or from the [Microsoft Store](https://apps.microsoft.com/detail/9NTB55V2XNVS). The plugin finds either one.
- In Trailshot → Settings → AI agents: turn on **Allow AI agents** and copy the **access token**.

## Install

<!-- gerado:codigo:cmd-claude-plugin (fonte: docs/fonte/conectar.toml; rode python tools/docs.py, não edite aqui) -->
```
/plugin marketplace add lucasndas/trailshot-releases
/plugin install trailshot@trailshot
```
<!-- /gerado:codigo:cmd-claude-plugin -->

Claude Code asks for the access token when the plugin is enabled; it is stored as a secret.

The same folder is also a **Cursor** plugin (`.cursor-plugin/plugin.json`): after installing it, set the access token under Plugins → Configure.

## Privacy

Everything stays on your PC: the MCP server talks to the Trailshot app over a local pipe, with no network port, and only programs running as your Windows user can connect. You choose in the app whether each use is asked first or only shown. See the [privacy policy](https://trailshot.app/privacy/) and the [MCP reference](https://trailshot.app/docs/mcp/).

## Support

[Issues](https://github.com/lucasndas/trailshot-releases/issues) · hello@trailshot.app
