🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### *The social bingo game that gets people talking*

[![Play Now](https://img.shields.io/badge/🎮%20Play%20Now-Live%20Demo-4f46e5?style=for-the-badge)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![Lab Guide](https://img.shields.io/badge/📚%20Lab%20Guide-Read%20Docs-0ea5e9?style=for-the-badge)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/)
[![.NET 10](https://img.shields.io/badge/.NET-10-512bd4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/download/dotnet/10.0)

</div>

---

## What is Soc Ops?

**Soc Ops** is a social bingo game built for in-person mixers, workshops, and team events. Players receive a 5×5 bingo card filled with fun prompts like *"Has visited more than 3 countries"* or *"Can solve a Rubik's cube."* Mingle with the crowd, find people who match each prompt, and race to complete **5 in a row**!

> **Built with Blazor WebAssembly + .NET 10.** This project is also a hands-on lab demonstrating real-world AI-assisted development with GitHub Copilot.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎲 **Randomized boards** | Every player gets a unique shuffled card |
| ✅ **Tap to mark** | Mark off tiles as you find matches |
| 🏆 **Bingo detection** | Automatic win detection across rows, columns, and diagonals |
| 📱 **Mobile-first** | Works great on any device, no install needed |
| 🌐 **No backend** | Fully static — deployable anywhere |

---

## 🧪 Lab Guide

This project is the playground for a **GitHub Copilot multi-agent development lab**. Work through the steps to build features using AI pair-programming:

| Step | Title | What you'll learn |
|------|-------|-------------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Overview & Checklist | Goals, tools, and the big picture |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Setup & Context Engineering | Configuring Copilot with project context |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Design-First Frontend | Building UI from natural language specs |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Custom Quiz Master Agent | Creating a custom Copilot agent |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrating multiple AI agents |

> 📝 Prefer offline reading? Lab guides are available in the [`workshop/`](workshop/) folder.

---

## 🚀 Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or higher

### Run locally

```bash
cd SocOps
dotnet run
```

Then open [http://localhost:5166](http://localhost:5166) in your browser.

### Build

```bash
cd SocOps
dotnet build
```

### ☁️ Open in GitHub Codespaces

Zero setup — get a full dev environment in your browser:

1. Click **Code** → **Codespaces** → **Create codespace on main**
2. Wait for the devcontainer to finish setup
3. Run `cd SocOps && dotnet run`

---

## 🛠️ Tech Stack

- **[Blazor WebAssembly](https://learn.microsoft.com/aspnet/core/blazor/)** — C# in the browser
- **[.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)** — latest LTS runtime
- **GitHub Pages** — automatic deploys on push to `main`
- **GitHub Copilot** — AI-assisted development throughout the lab

---

## 📄 License

[MIT](LICENSE) — use it, fork it, build on it.
