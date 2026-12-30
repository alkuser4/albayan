<p align="center"><img src="media/banner.svg" width="100%" alt="Bayanix: several AI models, one team, on your PC"></p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/alkuser4/Bayanix?label=version&color=14b886" alt="Latest version"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/alkuser4/Bayanix/total?label=downloads&color=14b886" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-11-14b886" alt="Windows 11">
  <img src="https://img.shields.io/badge/interface-English%20%7C%20%D8%B9%D8%B1%D8%A8%D9%8A-f5b52e" alt="English and Arabic interface">
</p>

<p align="center"><b>English</b> · <a href="README.ar.md">العربية</a> · <a href="../../releases/latest"><b>Download for Windows</b></a></p>

Bayanix is a Windows app that turns several AI models into one team for building software and understanding programs. A manager model writes the plan, worker models carry it out, and you approve what touches your PC.

<a href="https://cdn.jsdelivr.net/gh/alkuser4/Bayanix@main/media/bayanix.mp4"><img src="media/preview.webp" alt="Watch the Bayanix video" width="100%"></a>

Click the preview to open the full video (77 seconds, English with Arabic translation).

## Contents

[What it does](#what-it-does) · [What you can build](#what-you-can-build) · [How it works](#how-it-works) · [What it supports](#what-it-supports) · [Install](#install) · [First steps](#first-steps) · [Safety and privacy](#safety-and-privacy) · [Requirements](#requirements) · [Updating and removing](#updating-and-removing) · [Questions](#questions)

## What it does

### A team, not one chat
Choose a model for each role. A strong cloud model can plan while local models on your own PC do the work, so you pay a provider for less.

<img src="media/team.jpg" alt="The manager and three workers on one job" width="100%">

### A plan before the work
Ask for something with several steps and the manager writes a plan inside the chat. Change it, approve it or cancel it. Steps that do not depend on each other run at the same time, and by default every file waits for your approval before it is written.

<img src="media/plan.jpg" alt="A work plan waiting for approval" width="70%">

### Fix until it passes
Turn this on for a plan and Bayanix writes its files at once, runs the check command you can see, and sends the errors back to the worker, up to three tries. It can also open the page it built in a hidden browser with no internet and press its buttons. Test and set-up files still wait for you, and you can take the files back afterwards.

<img src="media/fix.jpg" alt="A finished job: the check passed on the second try" width="70%">

### Understand an old program
Choose an `.exe` or `.dll`. Bayanix reads the file without running or changing it, and shows what the program can do and where in the file the evidence is. With the [zword](https://github.com/sai2fast/zword) tool installed, a model suggests names for its important functions, each with a line of code behind it. From there you can start a new program from a numbered spec that you review first.

<img src="media/program.jpg" alt="What an old program can do, and names for its functions" width="100%">

### Answers you can see
Numbers, tables, charts, steps and choices are drawn inside the answer.

<img src="media/answers.jpg" alt="An answer with numbers and charts" width="80%">

### And also
- **Files:** ask about PDF, Word and text files. For a PDF, the answer can name the page.
- **Web:** search and read pages. New sites, important clicks and typing ask you first.
- **Schedules:** repeat a job on the days and at the time you choose.
- **Notices:** a Windows notice when a job ends, and an optional Telegram bot.
- **Skills, plugins and MCP servers:** add ways of working and new tools. You see what is inside before you install.
- **Phone:** open your chats from your phone over your own Tailscale network.

## What you can build

| You ask for | Bayanix does |
| --- | --- |
| A web page or a small tool | Plans the files, writes them, opens the page and tries its buttons |
| A Python or JavaScript project | Writes code and tests, then runs your project's own check |
| A fix in an existing project | Finds where a name is defined and used, then proposes the change |
| A replacement for an old program | Reads the old file, writes a numbered spec, then builds and lists requirements with no test |
| A report on files or a log | Shares the reading between workers and shows the lines behind each result |

## How it works

```mermaid
flowchart LR
    A([You ask]) --> B[Manager writes a plan]
    B --> C{You approve}
    C -->|change it| B
    C -->|start| D[Workers run the steps]
    D --> E[A second look at the result]
    E -->|something is wrong| D
    E --> F([Files wait for your approval])
```

1. **You ask** in a chat, and choose the work folder.
2. **The manager plans.** You see every step and every file it will write.
3. **Workers do the steps.** Each one sees only its own instructions and the files it needs.
4. **The result is checked** by the model you assign to review, or by your project's own tests.
5. **You decide** what is written to your PC.

## What it supports

| | |
| --- | --- |
| **Local models** | GGUF files, run by the engine inside Bayanix. It uses CUDA on NVIDIA cards, Vulkan on others, or the processor |
| **Cloud models** | OpenAI, Google Gemini, Anthropic, DeepSeek, OpenRouter, Groq, Mistral AI, xAI, Venice AI, and any service compatible with the OpenAI interface, with your own key |
| **Documents** | PDF with a text layer, Word (`.docx`) and text files |
| **Programs** | Windows `.exe` and `.dll`, 32-bit and 64-bit |
| **Tools** | MCP servers, skills and plugins |
| **Interface** | English and Arabic, light and dark |

Scanned documents with no text are not supported yet.

## Install

1. Open the [releases page](../../releases/latest) and download **`Bayanix-Setup-<version>.exe`**.
2. Run it. If Windows shows **"Windows protected your PC"**, make sure the file came from this page, then choose **More info** and **Run anyway**. The installer has no commercial signature yet.
3. Follow the steps and open **Bayanix** from the desktop or the Start menu.

**Check the file (optional).** Compare its fingerprint with `sha256` in the `update.json` file of the same release:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Bayanix-Setup-*.exe" -Algorithm SHA256
```

## First steps

1. **Add a model.** Open **Models & budgets**. For a local model choose a GGUF file or download one. For a cloud model choose the provider and paste your key.
2. **Assign the roles.** Pick a manager, then one or more workers. One model can do everything if that is all you have.
3. **Choose a work folder.** Press the shield button in the writing box. Bayanix works inside this folder.
4. **Ask.** Try: *"Build a page that converts centimetres to inches, with tests."*
5. **Read the plan, then press Start.**

## Safety and privacy

- **You approve.** By default, commands that change your PC wait on a card that shows the exact command.
- **You can go back.** Files written by a job can be put back as they were, unless you changed them after it.
- **The browser has limits.** It never types passwords or card numbers, and it does not get around robot checks.
- **Programs you study are only read.** They are never started or changed.
- **Your data stays with you.** Chats are stored on your PC, and keys in the Windows credential store. A cloud provider receives what you send it in a chat. For work that must not leave your PC, use local models.

<img src="media/approve.jpg" alt="A command waits for approval" width="80%">

## Requirements

| | |
| --- | --- |
| **System** | Windows 11 (the system it is tested on) |
| **Local models** | A graphics card helps a lot. Tested with Qwen3 8B on a card with 8 GB of memory |
| **Cloud models** | An internet connection and a key from the provider |

## Updating and removing

Check for updates in **Settings**, and you choose when to install them. You can also download the new installer and run it over the old version. Your chats, settings and keys stay. To remove the app, use **Settings > Apps** in Windows. Your data is kept in `%LOCALAPPDATA%\Albayan` until you delete that folder yourself.

## Questions

<details><summary><b>Does it work without the internet?</b></summary><br>Yes, with a local model. Cloud models, web search and updates need a connection.</details>
<details><summary><b>Do I need several models?</b></summary><br>No. One model can be both manager and worker. A second model makes the review stronger.</details>
<details><summary><b>Can it change files without asking me?</b></summary><br>By default files wait for your approval. If you turn on "Fix until it passes" for a plan, that plan's files are written at once, except test and set-up files. You can also change the permissions yourself.</details>
<details><summary><b>Are the answers always right?</b></summary><br>No. Models make mistakes. Bayanix shows the lines behind a worker's result and runs checks, but review important work yourself.</details>

---

<p align="center">© 2026 Bayanix · All rights reserved<br><a href="mailto:albayan4p@gmail.com">albayan4p@gmail.com</a></p>
