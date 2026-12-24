---
title: "Reverse API Engineer (RAE): Автоматический реверс-инжиниринг любого сайта в типизированный API-клиент, CLI и MCP-сервер"
repo: "https://github.com/kalil0321/reverse-api-engineer"
category: "06_developer_tools_and_apps"
tags: [reverse-api-engineer, rae, api-client, reverse-engineering, har, mcp-generator, playwright, chrome-devtools, claude-code, codex, opencode, ollama, python, mit]
stars: "9.5k+"
date: 2026-12-24
---

# 🔌 Reverse API Engineer (RAE): Превращение любого сайта в типизированный API-клиент и MCP-сервер

> **Ссылка на репозиторий:** [https://github.com/kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)  
> **Сайт / PyPI:** [reverseapi.dev](https://reverseapi.dev) · [PyPI `reverse-api-engineer`](https://pypi.org/project/reverse-api-engineer/)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 9.5k+ ★ *(#7 Daily 24 декабря 2026, +851 ★ за сутки)*  
> **Стек:** Python 3.11+, Node.js browser tooling (`chrome-mcp`, Playwright MCP, Vercel `agent-browser`), HAR capture, 10 целевых языков генерации, RAE Desktop  
> **Лицензия:** MIT

---

## 🎯 1. Какую проблему решает RAE

Вместо ручного копания в DevTools, копирования `cURL`, разбора заголовков/кук и склейки хрупкого скрапера, **Reverse API Engineer** автоматизирует весь цикл:
1. Вы задаёте сайт и цель (например, *«вытащи все вакансии Apple»* или *«поиск жилья Airbnb»*).
2. Браузер (под вашим управлением или автономно под управлением агента) проходит нужный сценарий.
3. Сетевой трафик перехватывается в **HAR**.
4. Модель анализирует реальные XHR/Fetch-эндпоинты и генерирует рабочий типизированный клиент (`api_client.*`, `README.md`, `example_usage.*`) на одном из **10 языков**: `Python`, `JavaScript`, `TypeScript`, `Go`, `Java`, `C#`, `PHP`, `Ruby`, `C`, `PowerShell`.

---

## ⚡ 2. Режимы работы и ключевые фичи

### Три режима (`Shift+Tab` в сессии)
| Режим | Как работает |
| :--- | :--- |
| **`agent`** *(по умолчанию)* | AI-агент сам управляет браузером через `chrome-mcp`, Playwright MCP или Vercel `agent-browser` CLI и сразу собирает клиент. |
| **`manual`** | Вы сами кликаете в локальном Playwright-браузере (удобно для сложных логинов/капч), а модель генерирует клиент по записанному HAR. |
| **`engineer`** | Повторная генерация/доработка клиента по уже сохранённому `run_id` и HAR без повторного открытия браузера. |

### Главные инженерные фишки
- **Генерация готового CLI и MCP-сервера поверх сайта (`generate_cli` / `generate_mcp`):** для Python, JS и TS RAE дополнительно генерирует и прогоняет тестами:
  - `cli.<ext>` — по подкоманде на операцию с JSON-выводом;
  - `mcp_server.<ext>` — готовый stdio MCP-сервер на официальном MCP SDK. **По умолчанию он строго read-only** — запись включается только явной переменной `<PREFIX>_MCP_ALLOW_WRITES=1`.
- **Изоляция от личных настроек агентов:**
  - Claude Code запускается изолированно (не подтягивает личные `CLAUDE.md`, хуки, плагины и MCP, чтобы они не уводили генератор в сторону);
  - Codex запускается в отдельном `~/.reverse-api/codex` (не засоряет основную историю);
  - OpenCode 2 поддерживает локальную **Ollama** (отбирает только установленные модели с tool-calling и контекстом 64k+); поддерживается также Antigravity и Cursor.
- **Приватный режим `--isolated` (`RAE_ISOLATED=1`):** для сайтов с аккаунтами и персональными данными позволяет прогнать `engineer` полностью локально на своей машине (например, с Ollama).

---

## 🚀 3. Установка и интеграция в агентский стек

```bash
# Базовая установка (agent mode)
uv tool install reverse-api-engineer

# С локальным Playwright для manual mode
uv tool install "reverse-api-engineer[manual]"
playwright install chromium

# Подключить как Agent Skill (Claude Code, Codex, Cursor, OpenCode, Pi)
npx skills add kalil0321/reverse-api-engineer

# Запуск
reverse-api-engineer
```

---

## 🔗 4. Синергия с базой знаний

- Отлично дополняет **[Scrapling](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/scrapling.md)**, **[Crawl4AI](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/crawl4ai.md)** и **[Moli](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/moli.md)**: вместо парсинга HTML/DOM или постоянного держания браузера ради одного сайта позволяет один раз снять скрытое JSON-API и получить быстрый типизированный клиент + read-only MCP-сервер.
