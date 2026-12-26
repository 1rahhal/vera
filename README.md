<div align="center">

<img src="docs/icon.png" width="112" alt="">

# Vera

**Claude, GPT and OpenCode in one window, with every chat sorted by project.**

[![Download for Windows](https://img.shields.io/badge/download-windows-8e68f5?labelColor=0d0b12&style=for-the-badge)](https://github.com/1rahhal/vera/releases/latest/download/Vera-Setup.exe)
[![Version](https://img.shields.io/github/v/release/1rahhal/vera?label=version&color=c79bff&labelColor=0d0b12&style=for-the-badge)](https://github.com/1rahhal/vera/releases/latest)
![Updates itself](https://img.shields.io/badge/updates-by%20itself-b3b6ff?labelColor=0d0b12&style=for-the-badge)

<img src="docs/vera.webp" width="100%" alt="Vera: opening a project, scrolling through its chats, changing the layout and deleting a chat, which turns to dust">

</div>

## Get it

1. On Windows 10 or 11, download **[Vera-Setup.exe](https://github.com/1rahhal/vera/releases/latest/download/Vera-Setup.exe)** and open it. It needs no administrator.
2. Windows may say "Windows protected your PC", because Vera is not signed. Choose **More info**, then **Run anyway**.
3. Add a folder as your first project and start a chat.

You use your own accounts: sign in with Claude or ChatGPT inside Vera. OpenCode has free models and needs no account. If an AI's program is not on your PC yet, Vera gets it from its maker the first time you use it.

**Updates:** when a new version is out, Vera asks at the start whether to update now or later. Most updates are about 1 MB and take a few seconds. Your chats and sign-ins stay.

## What it does

| | |
|---|---|
| **Projects first** | Every folder is a project. The icons show which AIs you have chats with there, and how many. |
| **Two chats at a time** | Scroll to the next two. The whole page moves as one piece. |
| **Four layouts** | One button goes through them. |
| **Each AI looks like itself** | Replies are laid out the way each AI's own app does it: steps while it works, then one clean answer with how long it took. |
| **Goals** | `/goal` keeps an AI going until what you asked for is really done. |
| **Side questions** | `/btw` asks something without disturbing the work that is running. |
| **Goes on by itself** | A reply that was cut off when Vera closed continues at the next start. |
| **Dictation** | Speak instead of typing. Your voice is turned into text on your own PC. |
| **From your phone** | Open your chats on an Android phone in the same network. Off until you turn it on. |
| **Usage** | Limits, context and what each chat has used. |

<table>
<tr><td><img src="docs/home.webp" alt="All projects with the icons of their AIs"></td><td><img src="docs/cut.webp" alt="Two chats divided by a slanted cut"></td></tr>
<tr><td><img src="docs/whirl.webp" alt="Two tilted chats around a whirlpool"></td><td><img src="docs/wheel.webp" alt="Two chats with a wheel of icons between them"></td></tr>
<tr><td><img src="docs/side.webp" alt="Two chats side by side"></td><td><img src="docs/new.webp" alt="Two free places for a new chat, with the icons of the three AIs"></td></tr>
</table>

## Keys

| Key | What it does |
|---|---|
| `Ctrl` `1` to `9` | open a project |
| `Ctrl` `N` | new chat |
| `Ctrl` `K` | find a project or chat |
| `F2` | rename the chat you are in |
| `Page Down`, `Page Up` | next or previous two chats |
| `Ctrl` `+`, `Ctrl` `-`, `Ctrl` `0` | larger, smaller, normal size |
| `F11` | full screen |

## What stays on your PC

Chats, settings and sign-ins are in `%APPDATA%\Vera`. Vera has no server of its own: your messages go straight to the AI you picked, through that AI's own program. API keys are encrypted with Windows.

New chats start with **full access**, so the AI can change files and run commands without asking. The button under the message box changes that for each chat.

## Languages

| Language | Used for |
|---|---|
| **JavaScript** | the app, the AI back ends, updates, tests, the build |
| **CSS** | the look |
| **GLSL** | the moving art, the 3D icons and the dust, inside the JavaScript files |
| **HTML** | the pages |
| **Java** | the Android app |
| **C#** | the worker that starts the optional tunnel |
| **NSIS** | the installer |
| **PowerShell**, **Shell** and **Batch** | icon, shortcuts, Android build |

There is no framework: the interface is plain JavaScript on Electron.

## Thanks to

Electron, sherpa-onnx, NVIDIA's Parakeet, qrcode-generator, resedit, and the fonts Archivo, Inter and IBM Plex Mono. Licences are in [CREDITS.txt](CREDITS.txt).

Claude is a trademark of Anthropic. ChatGPT and GPT are trademarks of OpenAI. Vera is not made by or connected to either of them.
