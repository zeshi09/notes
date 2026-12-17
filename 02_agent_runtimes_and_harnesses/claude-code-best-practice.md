---
title: "Claude Code Best Practice: Полный инженерный справочник перехода от вайб-кодинга к agentic engineering (72k+ ★)"
repo: "https://github.com/shanraisshan/claude-code-best-practice"
category: "02_agent_runtimes_and_harnesses"
tags: [claude-code, best-practices, agentic-engineering, subagents, skills, hooks, mcp, memory, workflows, ralph-wiggum, ultrareview, reference]
stars: "72.1k+"
date: 2026-12-17
---

# 📘 Claude Code Best Practice: От вайб-кодинга к Agentic Engineering

> **Ссылка на репозиторий:** [https://github.com/shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)  
> **Автор:** Shan Raisshan (сборка практик, ссылок на первоисточники и инсайтов Бориса Черны / команды Anthropic)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 72,100+ ★ (#6 Daily 17 декабря 2026, +848 ★ за сутки)  
> **Лицензия:** MIT

---

## 🎯 1. В чём ценность репозитория: живая карта всех механизмов Claude Code

Claude Code развивается настолько быстро, что большинство инженеров используют лишь 10% его возможностей (обычный чат в терминале). **`claude-code-best-practice`** — это постоянно обновляемая **инженерная энциклопедия** с парными материалами на каждую фичу: теоретический гайд (`best-practice/`) + рабочая референсная реализация (`implementation/`).

---

## 🧠 2. Базовые концепции (Core Architecture)

| Компонент | Где живёт | Что разбирается в репо |
| :--- | :--- | :--- |
| **Subagents** | `.claude/agents/<name>.md` | Специализированные роли с изолированным контекстом |
| **Commands & Skills** | `.claude/commands/`, `.claude/skills/<name>/SKILL.md` | Разница между слэш-командами и прогрессивно загружаемыми скиллами + гайд по скиллам для больших монорепо |
| **Hooks** | `.claude/hooks/` | Детерминированные хуки жизненного цикла (валидация, линтинг, защита) |
| **MCP Servers & Settings** | `.mcp.json`, `.claude/settings.json` | Permissions, Auto Mode Config, Sandboxing, Output Styles, Keybindings, кастомный Status Line |
| **Memory & Rules** | `CLAUDE.md`, `.claude/rules/`, `~/.claude/projects/.../memory/` | Иерархия памяти, Auto Memory deep-dive и модульные правила |
| **Sessions & Context** | `--resume`, `/branch`, `/compact`, `/clear`, `/context` | Авто-чекпоинтинг правок файлов и гигиена контекстного окна |

---

## 🔥 3. Новейшие фичи («Hot» стек конца 2026 года)

Репозиторий систематизирует самые свежие возможности экосистемы Claude Code:
* **Code Mode (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`):** программное исполнение тулов кодом вместо лавины JSON-вызовов.
* **Advisor Strategy (`/advisor`, `--advisor`):** стратегия «умный советник + быстрый исполнитель» прямо из коробки.
* **Agent Teams & Agent View (`claude agents`, `--bg`, `/bg`):** встроенная мультиагентная координация и фоновые агенты.
* **Dynamic Workflows (`/workflows`, `/effort ultracode`) и Ultrareview (`/code-review ultra`):** глубокое ревью и оркестрация сложных многошаговых задач.
* **Ralph Wiggum Loop:** самоэволюционирующий цикл итеративной доработки до прохождения всех проверок.
* **Remote Control (`/rc`), Headless Mode, Channels (`--channels`), Auto Mode (`Shift+Tab`), No Flicker Fullscreen (`CLAUDE_CODE_NO_FLICKER=1`) и Chrome DevTools MCP (`--chrome`).**

---

## 🔗 4. Синергия с базой знаний

* Отличный **навигационный хаб** поверх наших более глубоких заметок: [shadcn /improve](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/improve.md) (Advisor/Split-Brain), [Chrome DevTools MCP](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Context Mode](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/context-mode.md) и [Anthropic Sandbox Runtime](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/sandbox-runtime.md).
