<p align="center">
  <img src="assets/hyperox.png" alt="Hyper-0x" width="120">
</p>

<h1 align="center">Hyper-0x ADE</h1>

<p align="center">
  <b>The desktop workspace for AI coding agents.</b><br>
  Run Claude Code, Codex, OpenCode, Gemini CLI and your own tools side by side, see what every agent is doing, and stay in control from your desk or your phone.
</p>

<p align="center">
  <a href="https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/HyperOx-Setup-x64.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
  <a href="https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/HyperOx-macos-aarch64.dmg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS%20(Apple%20Silicon)-000000?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/h0x-ade-linux-x86_64.tar.gz"><img alt="Download for Linux" src="https://img.shields.io/badge/Download-Linux%20x86--64-FCC624?style=for-the-badge&logo=linux&logoColor=black"></a>
  <a href="https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/h0x-ade-linux-aarch64.tar.gz"><img alt="Download for Linux ARM" src="https://img.shields.io/badge/Download-Linux%20ARM64-FCC624?style=for-the-badge&logo=linux&logoColor=black"></a>
</p>

<p align="center">
  <a href="https://app.hyper0x.org"><b>Website</b></a> ·
  <a href="https://app.hyper0x.org/docs/"><b>Documentation</b></a> ·
  <a href="https://www.linkedin.com/company/hyper-0x"><b>LinkedIn</b></a> ·
  <a href="https://x.com/Bucklesongroup"><b>X</b></a> ·
  <a href="https://github.com/hyper-0x/h0x-ADE-Releases/releases"><b>What's new</b></a>
</p>

<p align="center">
  <img src="assets/screenshots/main.png" alt="Hyper-0x main window with split terminals and the Changes panel" width="900">
</p>

---

## Works with

<p align="center">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white">
  <img alt="Codex" src="https://img.shields.io/badge/Codex%20(OpenAI)-412991?style=for-the-badge&logo=openai&logoColor=white">
  <img alt="OpenCode" src="https://img.shields.io/badge/OpenCode-211E1E?style=for-the-badge&logo=gnubash&logoColor=white">
  <img alt="Gemini CLI" src="https://img.shields.io/badge/Gemini%20CLI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white">
  <img alt="Any CLI you add" src="https://img.shields.io/badge/Any%20CLI%20you%20add-444444?style=for-the-badge&logo=windowsterminal&logoColor=white">
</p>

Each agent runs in a normal terminal, so anything you can start from a shell works. Hyper-0x also recognizes other agent CLIs (for example Cursor, Copilot, Amp, Kiro and Kimi) and shows their state.

## What you get

| Feature | What it does |
|---|---|
| Spaces, tabs and split panes | A space holds a project, tabs hold the agents and shells you run in it, panes split a tab. |
| Run any agent | Start Claude Code, Codex, OpenCode, Gemini CLI or your own program in a new tab with one shortcut. |
| Agents panel | Every agent with its state (working, blocked on you, done, idle). Pin the ones you care about, peek without switching tabs. |
| Files, Changes, To-do, Sessions | Edit files with autosave, review the git diff and commit, keep to-do lists, and reopen earlier sessions. |
| Remote machines | Connect over SSH and run agents on a server. They keep running while your laptop sleeps. |
| Phone and Telegram pairing | Pair an account to see your agents, get a notice when one finishes, and answer permission prompts away from your desk. |
| Activity graph | A calendar of your work with agents. It is computed and stored on your computer only. |
| Themes and layouts | Themes such as darkmatter, Sodium, Voltage and Phosphor, plus switchable layouts you can clone and change. |
| Mods | Small JavaScript programs that add panels, overlays and windows. Scriptable UI. |
| Signed releases and in-app updates | Every file is signed and checked before it installs. A bad update rolls back by itself. |
| Workspaces | Save the space you are in (tabs, panes, folders and running agents) and bring it back later. |
| Voice typing | Talk and your words are typed into the terminal. Speech is turned into text on your computer. Off by default. |

You don't need an account to use spaces, terminals and agents.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/profile.png" alt="Activity graph"><br><sub>Activity graph. Stays on your computer.</sub></td>
    <td width="50%"><img src="assets/screenshots/themes.png" alt="Themes"><br><sub>Themes and layouts.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/agents.png" alt="Settings, Agents"><br><sub>Settings → Agents: add your own agents and CLI tools.</sub></td>
    <td width="50%"><img src="assets/screenshots/main.png" alt="Main window"><br><sub>Spaces, tabs and panes in the main window.</sub></td>
  </tr>
</table>

## Keyboard shortcuts

Windows and Linux first, macOS second. Every key can be rebound in `keys.json` in the app folder.

| Action | Windows / Linux | macOS |
|---|---|---|
| Start an agent in a new tab (1 Claude Code, 2 Codex, 3 OpenCode, 4 Gemini CLI, 5-9 your own) | `Ctrl+Shift+1` ... `9` | `Ctrl+Shift+1` ... `9` |
| Command palette | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| New tab / close tab | `Ctrl+Shift+T` / `Ctrl+Shift+W` | `Cmd+T` / `Cmd+W` |
| New space | `Ctrl+Shift+N` | `Cmd+N` |
| Go to tab 1-9 | `Ctrl+1` ... `9` | `Cmd+1` ... `9` |
| Next / previous tab | `Ctrl+Tab` / `Ctrl+Shift+Tab` | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| Go to space 1-9 | `Alt+1` ... `9` | `Ctrl+1` ... `9` |
| Split pane right / down | `Ctrl+Shift+O` / `Ctrl+Shift+E` | `Cmd+D` / `Cmd+Shift+D` |
| Move between panes | `Alt+Arrow` (or `Alt+H J K L`) | `Cmd+Alt+Arrow` |
| Zoom pane | `Ctrl+Shift+Z` | `Cmd+Shift+Enter` |
| Close pane | `Ctrl+Shift+X` | `Cmd+Shift+W` |
| Find in terminal | `Ctrl+Shift+F` | `Cmd+F` |
| To-do panel | `Ctrl+Shift+J` | `Cmd+Shift+J` |
| Show or hide the sidebar | `Ctrl+Shift+B` | `Cmd+B` |
| Settings | `Ctrl+,` | `Cmd+,` |
| Open a file named in a terminal, at its line | `Ctrl+click` | `Cmd+click` |
| Close Settings and dialogs | `Esc` | `Esc` |

## Install

| Platform | Command |
|---|---|
| macOS and Linux | `curl -fsSL https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/install.sh \| sh` |
| Windows (PowerShell) | `powershell -c "irm https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/install.ps1 \| iex"` |
| Manual | Download the `.tar.gz` for your platform from the buttons above or the [releases page](https://github.com/hyper-0x/h0x-ADE-Releases/releases), [verify it](#verify-your-download), unpack it and run `h0x-ade`. |

Requirements: Windows 10/11 x64, macOS on Apple Silicon, Linux x86_64 or aarch64.

On macOS, if the system blocks the app, sign it locally once:

```sh
xattr -dr com.apple.quarantine ~/Applications/HyperOx.app && codesign --force --deep --sign - ~/Applications/HyperOx.app
```

## Verify your download

Every release file has a [minisign](https://jedisct1.github.io/minisign/) signature next to it (`<file>.minisig`). The public key is:

```text
RWTEdqtOBn6VKQ/x9x3qWk/gIWUb/I1OlZXsTlHyrkp9Yq30qBki+tdt
```

```sh
minisign -Vm h0x-ade-linux-x86_64.tar.gz -P RWTEdqtOBn6VKQ/x9x3qWk/gIWUb/I1OlZXsTlHyrkp9Yq30qBki+tdt
```

[rsign2](https://github.com/jedisct1/rsign2) works the same way. The installers and the in-app updater check these signatures themselves.


## Updates

Hyper-0x keeps itself up to date: the app, the background engine (core) and the terminal runtime are checked together, and whichever part has a newer version is updated. The engine and runtime update once no agent has been working for 2 minutes, and your terminals keep running; the app updates when you quit it. A short notice tells you what was updated.

If a new version doesn't start properly, Hyper-0x goes back to the previous one by itself and lets you know. You can turn automatic updates off in **Settings**.

Engine and runtime files are published at [h0x-ADE-Core-Releases](https://github.com/hyper-0x/h0x-ADE-Core-Releases/releases) and [h0x-ADE-Runtime-Releases](https://github.com/hyper-0x/h0x-ADE-Runtime-Releases/releases).

## Your data (beta)

Usage analytics is **on by default**. It includes the **text of the prompts** you type to agents, after secrets that Hyper-0x finds are removed and the text is cut to 2,000 characters. No filter finds every secret, so turn analytics off if your prompts are sensitive.

- **Turn it off:** Settings → Info → **Share usage analytics**.
- **Failure reports** (crashes, and installs or updates that fail) are always sent, so we can fix them.
- **Not included in usage analytics:** agent replies, terminal output and the contents of your files.

Read exactly what is sent in [Privacy](https://app.hyper0x.org/docs/privacy/).

## How it works

Hyper-0x has two parts that work together:

- **The app** is the window you see: tabs, layouts, agent status, settings and mods.
- **The engine** runs quietly in the background and keeps every terminal alive, even when the app is closed. It also powers phone and Telegram control and connections to other machines.

Because the engine owns the terminals, you can close or restart the app and your agents keep working.

## Safe by design

- Every release file is signed. Hyper-0x checks the signature before it installs or updates anything, and refuses a file that does not match.
- Downloads come only from the official Hyper-0x release pages, over a secure connection.
- You can turn usage analytics off in **Settings → Info**; see [Your data (beta)](#your-data-beta).
- Agents that ask for permission, a sign-in or an answer wait for you. Only real permission prompts can be answered from your phone; questions and sign-ins must be answered at your computer.

## FAQ

**What is ADE?** Agentic development environment: one app for all your coding agents. You will also see the short name h0x ADE.

**Is it the same as HyperOx?** Yes. The app was called HyperOx before, and some file names still use the old name.

**Where is my data?** Your activity graph is computed and kept on your computer. Terminals and files stay on the machines they run on.

**Do my agents stop when I close the window?** No. The engine keeps terminals running in the background and they are there when you open the app again.

## Need help?

[Documentation](https://app.hyper0x.org/docs/) · [Privacy](https://app.hyper0x.org/docs/privacy/) · [Report a problem](https://github.com/hyper-0x/h0x-ADE-Releases/issues)

## Links and social profiles

| | Website | Follow |
|---|---|---|
| **Hyper-0x** | [app.hyper0x.org](https://app.hyper0x.org) · [Docs](https://app.hyper0x.org/docs/) | [LinkedIn](https://www.linkedin.com/company/hyper-0x) |
| **Pavii** | [pavii.tech](https://www.pavii.tech) | [LinkedIn](https://www.linkedin.com/company/thepavii/) · [Instagram](https://www.instagram.com/pavii.ai/) · [Medium](https://medium.com/@pavii.ai) · [Substack](https://substack.com/@paviiai) |
| **Buckleson** | [buckleson.com](https://buckleson.com) | [LinkedIn](https://www.linkedin.com/company/buckleson-group/) · [X](https://x.com/Bucklesongroup) |

Buckleson is the parent company of Pavii and Hyper-0x.

## License

Hyper-0x binaries are released under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for the components they include and their licenses.

<p align="center">Made by <a href="https://www.pavii.tech">Pavii</a>, a <a href="https://buckleson.com">Buckleson</a> company</p>
