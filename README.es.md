<!-- l10n-sync: source-file="README.md" -->

<div align="center">

# 🎱 Soc Ops

### *El juego de bingo social que hace que la gente se conecte*

[![Jugar Ahora](https://img.shields.io/badge/🎮%20Jugar%20Ahora-Demo%20en%20Vivo-4f46e5?style=for-the-badge)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![Guía del Lab](https://img.shields.io/badge/📚%20Guía%20del%20Lab-Ver%20Docs-0ea5e9?style=for-the-badge)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/)
[![.NET 10](https://img.shields.io/badge/.NET-10-512bd4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/download/dotnet/10.0)

</div>

---

## ¿Qué es Soc Ops?

**Soc Ops** es un juego de bingo social diseñado para encuentros presenciales, talleres y eventos de equipo. Los jugadores reciben una tarjeta 5×5 con preguntas divertidas como *"Ha visitado más de 3 países"* o *"Sabe resolver un cubo de Rubik."* Circula por el evento, encuentra personas que coincidan con cada item y sé el primero en completar **5 en fila**!

> **Desarrollado con Blazor WebAssembly + .NET 10.** Este proyecto también es un laboratorio práctico que demuestra el desarrollo asistido por IA con GitHub Copilot.

---

## ✨ Características

| Característica | Descripción |
|----------------|-------------|
| 🎲 **Tarjetas aleatorias** | Cada jugador recibe una tarjeta única y mezclada |
| ✅ **Toca para marcar** | Marca las casillas al encontrar coincidencias |
| 🏆 **Detección de bingo** | Victoria automática en filas, columnas y diagonales |
| 📱 **Mobile-first** | Funciona en cualquier dispositivo, sin instalación |
| 🌐 **Sin backend** | 100% estático — despliega en cualquier lugar |

---

## 🧪 Guía del Lab

Este proyecto es el playground para un **laboratorio de desarrollo multi-agente con GitHub Copilot**. Sigue los pasos para construir funcionalidades usando IA como par de programación:

| Paso | Título | Lo que aprenderás |
|------|--------|-------------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Descripción General & Lista Rápida | Objetivos, herramientas y visión general |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Configuración & Ingeniería de Contexto | Configurando Copilot con contexto del proyecto |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Frontend Design-First | Construyendo UI desde especificaciones en lenguaje natural |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Agente Quiz Master Personalizado | Creando un agente Copilot personalizado |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agent | Orquestando múltiples agentes de IA |

> 📝 ¿Prefieres lectura offline? Las guías están disponibles en la carpeta [`workshop/es/`](workshop/es/).

---

## 🚀 Cómo Empezar

### Requisitos Previos

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) o superior

### Ejecutar localmente

```bash
cd SocOps
dotnet run
```

Luego abre [http://localhost:5166](http://localhost:5166) en tu navegador.

### Compilar

```bash
cd SocOps
dotnet build
```

### ☁️ Abrir en GitHub Codespaces

Cero configuración — entorno de desarrollo completo en el navegador:

1. Haz clic en **Code** → **Codespaces** → **Create codespace on main**
2. Espera a que el devcontainer termine de configurarse
3. Ejecuta `cd SocOps && dotnet run`

---

## 🛠️ Stack Tecnológico

- **[Blazor WebAssembly](https://learn.microsoft.com/aspnet/core/blazor/)** — C# en el navegador
- **[.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)** — runtime LTS más reciente
- **GitHub Pages** — deploys automáticos al hacer push a `main`
- **GitHub Copilot** — desarrollo asistido por IA a lo largo del laboratorio

---

## 📄 Licencia

[MIT](LICENSE) — úsalo, hazle fork, construye sobre él.
