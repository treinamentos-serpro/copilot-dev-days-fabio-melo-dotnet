<!-- l10n-sync: source-file="README.md" -->

<div align="center">

# 🎱 Soc Ops

### *O jogo de bingo social que anima qualquer encontro*

[![Jogar Agora](https://img.shields.io/badge/🎮%20Jogar%20Agora-Demo%20ao%20Vivo-4f46e5?style=for-the-badge)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![Guia do Lab](https://img.shields.io/badge/📚%20Guia%20do%20Lab-Ver%20Docs-0ea5e9?style=for-the-badge)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/)
[![.NET 10](https://img.shields.io/badge/.NET-10-512bd4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/download/dotnet/10.0)

</div>

---

## O que é o Soc Ops?

**Soc Ops** é um jogo de bingo social criado para encontros presenciais, workshops e eventos de equipe. Os jogadores recebem uma cartela 5×5 com perguntas divertidas como *"Já visitou mais de 3 países"* ou *"Sabe resolver um cubo mágico."* Circule pelo evento, encontre pessoas que correspondam a cada item e seja o primeiro a completar **5 em uma fileira**!

> **Desenvolvido com Blazor WebAssembly + .NET 10.** Este projeto também é um lab prático que demonstra desenvolvimento assistido por IA com GitHub Copilot.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|----------------|-----------|
| 🎲 **Cartelas aleatórias** | Cada jogador recebe uma cartela única e embaralhada |
| ✅ **Toque para marcar** | Marque as casas ao encontrar correspondências |
| 🏆 **Detecção de bingo** | Vitória automática em linhas, colunas e diagonais |
| 📱 **Mobile-first** | Funciona em qualquer dispositivo, sem instalação |
| 🌐 **Sem backend** | 100% estático — hospede em qualquer lugar |

---

## 🧪 Guia do Lab

Este projeto é o playground para um **lab de desenvolvimento multi-agente com GitHub Copilot**. Siga os passos para construir funcionalidades usando IA como par de programação:

| Etapa | Título | O que você vai aprender |
|-------|--------|------------------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Visão Geral & Lista Rápida | Objetivos, ferramentas e visão geral |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | Configurando o Copilot com contexto do projeto |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Frontend Design-First | Construindo UI a partir de especificações em linguagem natural |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Agente Quiz Master Personalizado | Criando um agente Copilot customizado |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agent | Orquestrando múltiplos agentes de IA |

> 📝 Prefere leitura offline? Os guias estão disponíveis na pasta [`workshop/pt_BR/`](workshop/pt_BR/).

---

## 🚀 Como Começar

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) ou superior

### Executar localmente

```bash
cd SocOps
dotnet run
```

Em seguida, abra [http://localhost:5166](http://localhost:5166) no navegador.

### Compilar

```bash
cd SocOps
dotnet build
```

### ☁️ Abrir no GitHub Codespaces

Zero configuração — ambiente de desenvolvimento completo no navegador:

1. Clique em **Code** → **Codespaces** → **Create codespace on main**
2. Aguarde a finalização do devcontainer
3. Execute `cd SocOps && dotnet run`

---

## 🛠️ Stack Tecnológica

- **[Blazor WebAssembly](https://learn.microsoft.com/aspnet/core/blazor/)** — C# no navegador
- **[.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)** — runtime LTS mais recente
- **GitHub Pages** — deploys automáticos ao fazer push para `main`
- **GitHub Copilot** — desenvolvimento assistido por IA ao longo do lab

---

## 📄 Licença

[MIT](LICENSE) — use, faça fork, construa em cima.
