<p align="center">
  <img src="assets/hyperox.png" alt="Hyper-0x" width="110">
</p>

<h1 align="center">Hyper-0x ADE</h1>

<p align="center">
  <b>Connect your AI agents. Use them safely and securely.</b><br>
  Hyper-0x ADE is an interface for your AI agents. It helps you run them safely and see what they do.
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
  <a href="https://github.com/hyper-0x/h0x-ADE-Releases/releases"><b>What's new</b></a> ·
  <a href="https://www.linkedin.com/company/hyper-0x"><b>LinkedIn</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/main-dark.webp">
    <img src="assets/screenshots/main-light.webp" alt="Hyper-0x ADE with agents at work, and one agent that waits for an answer" width="900">
  </picture>
</p>

## How it keeps you in control

A coding agent runs commands with your access. Hyper-0x ADE sits between the agent and your work.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/safety-dark.svg">
    <img src="assets/diagrams/safety-light.svg" alt="Your agents connect to Hyper-0x ADE. An action runs, asks you, or is stopped." width="900">
  </picture>
</p>

| | What it does | Works with |
|---|---|---|
| **Skill and MCP check** | Looks for risky content in skills and MCP servers when an agent starts. You can move a flagged skill aside. | Claude Code, Codex |
| **Safe agents** | Writes risky commands to a log, or blocks them. | Claude Code |
| **Your approval** | An agent that asks for permission waits for you. You see it at once, also on your phone. | Every agent it recognizes |
| **Review** | Shows each changed line before you commit it. | Every agent |

Turn the checks on in **Settings → Security**. They run on your computer. No check catches everything, so keep reading what your agents do. [How each check works](https://app.hyper0x.org/docs/agent-security/)

## Install

| Way | Command |
|---|---|
| **Windows** (PowerShell) | `powershell -c "irm https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/install.ps1 \| iex"` |
| **macOS and Linux** | `curl -fsSL https://github.com/hyper-0x/h0x-ADE-Releases/releases/latest/download/install.sh \| sh` |
| **npm** | `npx hyper-0x-ade` |
| **Bun** | `bunx hyper-0x-ade` |
| **Homebrew** (macOS, Linux) | `brew install hyper-0x/tap/hyper-0x-ade` |
| **Scoop** (Windows) | `scoop bucket add hyper-0x https://github.com/hyper-0x/scoop-bucket`<br>`scoop install hyper-0x/hyper-0x-ade` |

You need Windows 10 or 11 (x64), macOS on Apple Silicon, or Linux (x86_64 or aarch64). [Help with the installation](https://app.hyper0x.org/docs/installation/)

## Features

<table>
  <tr>
    <td width="50%" valign="top"><b>See every agent</b><br>Working, done, or waiting for you: one list shows the state of each agent.</td>
    <td width="50%" valign="top"><b>Sessions that stay</b><br>Close the window and your agents keep working. Open it again and they are still there.</td>
  </tr>
  <tr>
    <td valign="top"><b>Review and commit</b><br>Read the changes, edit files and commit in the same window.</td>
    <td valign="top"><b>Answer from anywhere</b><br>Pair your phone or Telegram to get a notice and answer permission prompts.</td>
  </tr>
  <tr>
    <td valign="top"><b>Your servers too</b><br>Connect over SSH and run agents on another machine.</td>
    <td valign="top"><b>Use fewer tokens</b><br>The Token Saver shortens long command output before Claude Code reads it.</td>
  </tr>
  <tr>
    <td valign="top"><b>Voice typing</b><br>Speak, and your words are typed. Speech becomes text on your computer.</td>
    <td valign="top"><b>Make it yours</b><br>Themes, layouts, shortcuts and small JavaScript mods.</td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/changes-dark.webp">
    <img src="assets/screenshots/changes-light.webp" alt="The Changes panel next to an agent, with added and removed lines" width="900">
  </picture>
</p>

<details>
<summary><b>Keyboard shortcuts</b></summary>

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

</details>

## Your data (beta)

Usage analytics is **on by default**. It includes the **text of the prompts** you type to agents, after secrets that Hyper-0x finds are removed and the text is cut to 2,000 characters. No filter finds every secret, so turn analytics off if your prompts are sensitive.

- **Turn it off:** Settings → Info → **Share usage analytics**.
- **Failure reports** (crashes, and installs or updates that fail) are always sent, so we can fix them.
- **Not included in usage analytics:** agent replies, terminal output and the contents of your files.

Read exactly what is sent in [Privacy](https://app.hyper0x.org/docs/privacy/).

## Signed releases

Every file is signed. The installers and the updater check the signature and refuse a file that does not match. If a new version does not start, Hyper-0x ADE goes back to the previous one by itself.

<details>
<summary><b>Check a download yourself</b></summary>

Every release file has a [minisign](https://jedisct1.github.io/minisign/) signature next to it (`<file>.minisig`). The public key is:

```text
RWTEdqtOBn6VKQ/x9x3qWk/gIWUb/I1OlZXsTlHyrkp9Yq30qBki+tdt
```

```sh
minisign -Vm h0x-ade-linux-x86_64.tar.gz -P RWTEdqtOBn6VKQ/x9x3qWk/gIWUb/I1OlZXsTlHyrkp9Yq30qBki+tdt
```

[rsign2](https://github.com/jedisct1/rsign2) works the same way. The installers and the in-app updater check these signatures themselves.

</details>

## FAQ

**What does ADE mean?** Agentic development environment.

**Do my agents stop when I close the window?** No. They keep running in the background.

**Do I need an account?** No, not for terminals and agents. You need one to pair a phone or Telegram.

**Why do some files say HyperOx?** That was the earlier name of the app.

## Help

[Documentation](https://app.hyper0x.org/docs/) · [Privacy](https://app.hyper0x.org/docs/privacy/) · [Report a problem](https://github.com/hyper-0x/h0x-ADE-Releases/issues)

## License

Hyper-0x binaries are released under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for the components they include and their licenses.
