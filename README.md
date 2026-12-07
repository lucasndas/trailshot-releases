<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="README.pt-BR.md">Português</a>
</p>

<p align="center">
  <b>Ask, and your AI agent documents it.</b><br>
  Finished a flow, a new screen or a release? Ask your AI agent. It uses the apps on Windows, marks what matters and hands you screenshots, GIFs, videos and a README.
</p>

<p align="center">
  <a href="https://get.microsoft.com/installer/download/9NTB55V2XNVS?referrer=appbadge&source=github"><picture><source media="(prefers-color-scheme: dark)" srcset="https://get.microsoft.com/images/en-us%20light.svg"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get it from Microsoft Store"></picture></a>
</p>

<p align="center">
  <a href="#connect-your-agent">Connect your agent</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://trailshot.app">trailshot.app</a>
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/lucasndas/trailshot-releases?label=latest&color=1968c8"></a>
</p>

Works with **Claude Code, Cursor, VS Code, Claude Desktop, Codex** and other MCP agents. For you: instant Print Screen, correct HDR colors, video and GIF.

**Free** for Windows 10 and 11 (64-bit). No account, no telemetry. Closed source: this repository holds the installers and release notes.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/01-open-general-escuro-recorte.png">
    <img src="docs/img/01-open-general-recorte.png" width="820" alt="Crop of a screenshot handed over by the agent: in Trailshot's Settings, a red box on General, an arrow and the label “1. Open General”; the folder path, which had the user name, is blurred">
  </picture>
  <br>
  <sub>Crop of a screenshot the agent handed over in a real session (Claude Code, December 3, 2026), <code>01-open-general.png</code>.</sub>
</p>

## What your agent hands you

You just ask. The agent opens the app, gets to each step and captures it. It marks the button or field that matters, records a GIF or a video of what moves and writes the README. Before moving on, it looks at every image: if something covers the button or a mark lands in the wrong place, it notices and fixes it.

**A real session with Claude Code, December 3, 2026.** You: *"Document how to switch Trailshot to Portuguese, with marked screenshots and a GIF of the clicks."*

1. `01-open-general.png`: box and arrow on General; the folder path, which had the user name, blurred. Checked.
2. `02-pick-portugues.png` and `02-general-and-portugues.gif`: box around Português, and both clicks recorded with the agent's cursor. Its note overlapped the page subtitle: the agent saw it and moved it. Checked.
3. `03-in-portuguese.png`: the screen already in Portuguese, with Português marked. Checked.

Saved in `Pictures\Trailshot\trailshot-in-portuguese\` with a `README.md`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/02-general-and-portugues-escuro.gif">
    <img src="docs/img/02-general-and-portugues.gif" width="820" alt="Recording made by the agent: in Trailshot's Settings, its cursor moves to General with the narration “click General”, then to Português, and the whole screen switches to Portuguese">
  </picture>
  <br>
  <sub>The GIF from that session, recorded by the agent itself with Trailshot: the cursor and narration are its own.</sub>
</p>

**Ask in your own words:**

- **A release:** *"Show what changed in this release, with a marked screenshot of each new screen."*
- **A how-to for a flow:** *"Write the step-by-step for issuing an invoice, with a GIF of the end."*
- **A bug:** *"Record a video of the error happening and mark where it shows up."*
- **A pull request:** *"Take a before and after of the login screen and put them in the PR."*

Many screenshot tools for agents only see web pages. Trailshot captures whatever is on your Windows screen: desktop apps, games, several monitors.

## Connect your agent

1. [Install Trailshot](#install) and keep it open: it lives in the tray, by the clock.
2. In Settings, **AI agents**, turn on **Allow AI agents** and copy the setup for your app (**Claude Code**, **Codex**, **Cursor** or **VS Code**): it already has your access token and the right path to Trailshot. That lets the agent see the screen; using your apps stays off until you allow it under Agent actions.
3. Paste it where your agent reads MCP servers (see your app below), then start a new chat.

<!-- gerado:conectar-md (fonte: docs/fonte/conectar.toml; rode python tools/docs.py, não edite aqui) -->
**Claude Code:** Click **Claude Code** in Trailshot and paste it in the terminal. To type it yourself (PowerShell):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=YOUR_TOKEN -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

Or install it as a plugin, which also adds a skill for documenting a flow step by step. In Claude Code, run these lines; it asks for your access token:

```
/plugin marketplace add lucasndas/trailshot-releases
/plugin install trailshot@trailshot
```

**Cursor and Claude Desktop:** Click **Cursor** in Trailshot and paste it into the app's MCP file: in Cursor, `~/.cursor/mcp.json` (Settings, MCP); in Claude Desktop, Settings, Developer, Edit Config. It looks like this:

```json
{
  "mcpServers": {
    "trailshot": {
      "command": "C:\\Users\\YOUR_USER\\AppData\\Local\\Programs\\Trailshot\\trailshot.exe",
      "args": ["--mcp"],
      "env": { "TRAILSHOT_TOKEN": "YOUR_TOKEN" }
    }
  }
}
```

**VS Code:** Click **VS Code** in Trailshot and paste it into `mcp.json` (it uses `servers` instead of `mcpServers`):

```json
{
  "servers": {
    "trailshot": {
      "type": "stdio",
      "command": "C:\\Users\\YOUR_USER\\AppData\\Local\\Programs\\Trailshot\\trailshot.exe",
      "args": ["--mcp"],
      "env": { "TRAILSHOT_TOKEN": "YOUR_TOKEN" }
    }
  }
}
```

**Codex:** Click **Codex** in Trailshot and paste it in the terminal (PowerShell):

```powershell
codex mcp add trailshot --env TRAILSHOT_TOKEN=YOUR_TOKEN -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

Or install it as a plugin, which also adds the same skill. Save your access token once, add the plugin and restart Codex (PowerShell):

```powershell
setx TRAILSHOT_TOKEN "YOUR_TOKEN"
codex plugin marketplace add lucasndas/trailshot-releases
codex plugin add trailshot@trailshot
```

**Gemini CLI:** Install the extension in the terminal. It asks for your access token (Copy, next to Access token in Trailshot):

```powershell
gemini extensions install https://github.com/lucasndas/trailshot-releases
```

Installed from the **Microsoft Store**? The buttons in Trailshot already use the right path. If you type a command yourself, use `%LOCALAPPDATA%\Microsoft\WindowsApps\trailshot.exe` instead of `%LOCALAPPDATA%\Programs\Trailshot\trailshot.exe`. The plugins and the Gemini extension find either one.
<!-- /gerado:conectar-md -->

Writing it by hand, replace `YOUR_TOKEN` with your access token (Copy, next to Access token) and, in the JSON, `YOUR_USER` with your Windows user folder. Easiest is to paste what Trailshot copies, which comes ready. Trailshot runs as a local stdio MCP server: no network port. Keep the token in your user-level settings, not in a project file you commit; if it leaks, click **New token** in Settings.

<details>
<summary><b>Not connecting?</b></summary>

- **The agent has no Trailshot tools?** Start a new chat: agents read their MCP servers when a chat starts. In Claude Code, `claude mcp list` shows whether it's connected.
- **The agent says it can't reach Trailshot?** Check that Trailshot is open (its icon by the clock) and that Allow AI agents is on: when it's off, nothing is listening.
- **A notice in the corner says the token is wrong?** You made a new token: copy your app's setup again.
- **Using the portable `trailshot.exe`?** Use the setup copied by Trailshot itself: it has the right path.
- **It works on the PC but not from WSL, a container or another machine?** Trailshot only answers programs running as your Windows user on the same PC. Run the agent on the Windows side.
- **None of this helped?** [Open an issue](https://github.com/lucasndas/trailshot-releases/issues) or write to hello@trailshot.app with what you see.

</details>

<details>
<summary><b>All the tools the agent gets</b></summary>

| Tool | What it does |
|---|---|
| `capture` | Screenshot of a monitor, a region or a window (even when covered by other windows), with correct HDR colors. Can save it with a name, in a folder, so a documented flow stays in order, draw arrows, boxes, highlights and text on it, blur personal data, and copy it to the clipboard if you allow it. |
| `annotate` | Marks up a saved screenshot with the same tools you use (arrow, rectangle, highlighter, line, text, blur). Redoing it replaces the previous marks, so the agent can fix a mark that landed in the wrong place. |
| `record` | MP4 or GIF of a monitor, a region or a window, up to your limit. It can blur personal data in the video (by element name, following the page as it changes, or by area), and the agent can act while it records: its cursor and narration show in the video. You see the recording bar and can stop it. |
| `list_monitors`, `list_windows` | The monitors and open windows, with names and sizes (Trailshot's own Settings window included, so the agent can document Trailshot too). |
| `find_elements` | The buttons, fields and links of a window, by name, with their exact position. Annotations can point at an element by name instead of pixels. |
| `get_settings` | The limits you set, before it starts. |
| `request_settings_change` | Ask for a longer recording or larger images, if you allow it. |
| `desktop_*` | Operate apps: read a window, click, fill in fields, pick options, scroll, press keys and open programs. **Only if you allow it** (see below). About 55 tools from the open-source [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Vercel Labs, Apache-2.0), included with Trailshot. They're always listed; while Agent actions is off, Trailshot refuses them. |

Every image result says how its pixels map to screen coordinates.

</details>

## You decide how far it goes

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro-en.png">
    <img src="docs/img/config-agentes-escuro-en.png" width="720" alt="Settings, AI agents page: allow agents, connect an agent (command or JSON), access token, permissions for screenshots and recordings, changes requested by the agent and the clipboard, and limits for recording length, image size and the wait after a wrong token">
  </picture>
</p>

- **Off until you turn it on.** Then Trailshot only answers your own Windows user, opens no network port and every request needs your access token. A new token cancels the old one at once.
- **Always visible:** while an agent uses Trailshot, an indicator at the top of the screen says which one and the last thing it did, blue while it only sees the screen and amber while it acts. Its Stop button stops the agent's actions, or turns agent access off if it was only looking.
- **Screenshots and recordings:** ask first, or just show them in the indicator. Requests show up in the corner of the screen without taking focus from your game, and neither the indicator nor the notices ever show up in your screenshots or recordings.
- **Your limits:** the maximum recording length (or no recording at all) and the size of the images sent to the agent.
- **Settings changes are up to you:** the agent can ask; you choose whether that's refused, asked or allowed. Access and the token are never up to the agent.
- **Where your screenshots go:** Trailshot itself sends nothing anywhere. Images go only to the agent you connected, and from it to its AI provider, so use blur, a smaller image size or *Ask* for sensitive screens. Update checks only contact GitHub and can be turned off.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro-en.png">
    <img src="docs/img/aviso-pedido-escuro-en.png" width="440" alt="Claude Code asks for permission to record a video of the Chrome window for 30 s, with Deny and Allow buttons and the time left before it denies on its own">
  </picture>
  <br>
  <sub><b>Ask first:</b> nothing is captured until you click Allow.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro-en.png">
    <img src="docs/img/aviso-mudanca-escuro-en.png" width="440" alt="Claude Code asks to raise the max recording length from 1 to 2 minutes and says why">
  </picture>
  <br>
  <sub><b>Changing a limit:</b> the agent says what it needs and why.</sub>
</p>

### When the agent operates your apps

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-acoes-claro-en.png">
    <img src="docs/img/config-acoes-escuro-en.png" width="720" alt="Settings, Agent actions page: click, type and open programs (don't allow, ask or allow), show the agent's cursor, real mouse and keyboard, the shortcut to stop the agent and how it's protected">
  </picture>
</p>

- **Off by default.** In Settings → Agent actions: don't allow (the default), ask before each action (with *All for 5 min* to stop asking for a while), or allow with a notice.
- **Out of your way.** It works through Windows accessibility: the programs it opens stay behind your windows and your mouse stays yours. A second cursor of its own shows where it acts; when the program is covered, a notice says what it's doing.
- **Never types passwords.** Password fields are always refused, even with everything allowed.
- **Real mouse and keyboard** stays off unless you turn it on, for apps without accessible controls; then the agent does move your mouse.
- **Stops at once:** Ctrl+Shift+F12, a click on the tray icon (amber while the agent acts), or the notice's *Stop* button.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/indicador-agindo-claro-en.png">
    <img src="docs/img/indicador-agindo-escuro-en.png" width="560" alt="The indicator at the top of the screen: “Claude Code is acting”, “Click “Save” in Notepad · just now”, with a Stop button and a small arrow to collapse it">
  </picture>
  <br>
  <sub><b>While an agent uses Trailshot:</b> who, and the last thing it did. Stop is one click; the small arrow tucks it away.</sub>
</p>

More in [How agent access is protected](https://trailshot.app/security/#agents).

## And for you: press Print Screen, paste

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/demo-escuro-en.gif">
    <img src="docs/img/demo-en.gif" width="800" alt="In VS Code, Print Screen freezes the screen, the folder of an agent session is selected, an arrow is drawn to its README and the image is copied">
  </picture>
</p>

The screen freezes, you drag over what you want and, when you let go, the image is already on the clipboard: Ctrl+V works right away. A whole 3440×1440 screen goes in 16 ms (measured).

Hover a window, a panel or even a button inside your browser and click: Trailshot selects exactly that. The mouse wheel moves between levels (button, panel, window). Then adjust the edges and mark it up with pencil, line, arrow, rectangle, highlighter, text and blur, in eight colors, with undo. Copying is still just Enter.

### Hide names, emails and phone numbers

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/borrar-escuro-en.gif">
    <img src="docs/img/borrar-en.gif" width="800" alt="Print Screen on a sample customer list, the Blur tool goes over the email and phone columns, which become unreadable, and the image is copied">
  </picture>
</p>

Pick **Blur** (the drop icon) in the toolbar and drag over what shouldn't show: it becomes unreadable before the screenshot ever leaves your screen (the list above is a sample). Your agent blurs too, in screenshots and in recordings: in a documented flow, it hides personal data before handing over the trail.

## Video and GIF

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/gravando-escuro-en.png">
    <img src="docs/img/gravando-en.png" width="800" alt="A region outlined in red with the recording bar: time, computer sound, microphone, pause and stop">
  </picture>
</p>

- **MP4 video** (H.264 or HEVC) using your graphics card's hardware encoder, with computer sound and the microphone you pick. Turn either on or off, or switch microphones, while recording.
- **GIF** with colors picked frame by frame; each frame only stores what changed, so files stay small.
- Record a region, a window (followed if you move it) or the full screen. Recording spans monitors and pauses by itself if the recorded window is minimized.

## The right colors, even with HDR on

| Regular screenshot | Trailshot |
|---|---|
| <img src="docs/img/hdr-antigo.jpg" alt="The HDR photo captured the regular way: the sky and the sun blow out and the colors shift"> | <img src="docs/img/hdr-trailshot.jpg" alt="The same HDR photo captured by Trailshot: the sky and the sun look as they do on screen"> |

Many capture tools read the screen through the older Windows path: with HDR on, the sky and the sun blow out and colors shift. Trailshot captures the full image and converts it with your monitor's white level. The screenshot looks like what you see, in photos, videos and games, and your agent gets the same colors.

<sub>The same HDR photo, on the same monitor, captured both ways. Photo: Spruit Sunrise by Greg Zaal (Poly Haven, public domain).</sub>

## Settings and shortcuts

Every change applies right away, with no save button. Shortcuts are configurable and Trailshot tells you when one is already taken by another program. The window follows the Windows light or dark theme, works fully from the keyboard and with screen readers, and the whole app speaks English and Portuguese (Automatic follows the Windows language).

| Default shortcut | What it does |
|---|---|
| Print Screen | Screenshot of a region |
| Shift+Print Screen | Record video |
| Ctrl+Shift+Print Screen | Record GIF |
| Ctrl+Shift+F9 / F10 | Pause / stop recording |
| Ctrl+Shift+F7 / F8 | Computer sound / microphone |
| Ctrl+Shift+F12 | Stop the agent's actions |

## Install

1. Install from the **[Microsoft Store](https://get.microsoft.com/installer/download/9NTB55V2XNVS?referrer=appbadge&source=github)**: the link downloads a small installer from Microsoft that puts Trailshot on your PC, with no warning from Windows. It's also on the [Store page](https://apps.microsoft.com/detail/9NTB55V2XNVS).
2. Trailshot lives in the tray, by the clock. Right-click it to open Settings.

Next: [connect your agent](#connect-your-agent).

**Rather skip the Store?** Download **[trailshot-setup.exe](https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe)** (4 MB, always the latest version) and open it. It installs just for your user, without asking for an administrator password, and gets new versions as soon as they are out.

Rather not install? Download **trailshot.exe** from the [latest version](https://github.com/lucasndas/trailshot-releases/releases/latest) and open it directly (agent actions need the installer, which brings the agent-desktop component).

**"Windows protected your PC"** (only with the GitHub installer or `trailshot.exe`): that's SmartScreen; they aren't digitally signed yet, so Windows shows this warning the first time. Click *More info* and then *Run anyway*.

**To check your download**, get `SHA256SUMS.txt` from the same [release](https://github.com/lucasndas/trailshot-releases/releases/latest), then in PowerShell, in the download folder, run `Get-FileHash .\trailshot-setup.exe`. The `Hash` it shows must match the line for `trailshot-setup.exe` in `SHA256SUMS.txt` (upper or lower case doesn't matter).

**Does Print Screen open the Snipping Tool?** On the General page in Settings, Trailshot shows a warning and fixes it in one click.

**Uninstall** from Windows Settings → Apps. The portable `trailshot.exe` only leaves its settings in `%APPDATA%\Trailshot`.

## Updates

Installed from the Microsoft Store, the Store updates it (a new version gets there after Microsoft's certification). With the GitHub installer, Trailshot checks for new versions on its own and lets you know with a notification; one click updates and reopens it. After updating, another notification shows what changed, and the What's new page in Settings keeps the history of every version. You can turn the checks off in Settings → General.

## Requirements

Windows 10 or 11, 64-bit. On "N" editions of Windows, video recording needs the Media Feature Pack.

## Support, privacy and terms

- Found a bug or have an idea? [Open an issue](https://github.com/lucasndas/trailshot-releases/issues/new/choose).
- Like Trailshot? [Sponsor it on GitHub](https://github.com/sponsors/lucasndas) or leave a review on the [Microsoft Store](https://apps.microsoft.com/detail/9NTB55V2XNVS). Everything it does today stays free; more ways to help at [trailshot.app/support](https://trailshot.app/support/).
- Anything private, or a security problem? Write to hello@trailshot.app (for security, with "Security" in the subject; [details](https://trailshot.app/security/)).
- [Privacy policy](https://trailshot.app/privacy/) and [terms of use](https://trailshot.app/terms/).

## Licenses

Trailshot is free to use under its [terms](https://trailshot.app/terms/); the source code is not public. It uses the [IBM Plex Sans](https://github.com/IBM/plex) font (SIL Open Font License) and, for agent actions, [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). The full list is at [trailshot.app/licenses](https://trailshot.app/licenses/) and in THIRD-PARTY-NOTICES.txt in the install folder.
