---
title: "Context Mode: Локальный плагин для 11 coding-агентов (песочница + SQLite FTS5), удерживающий выводы тулов вне окна контекста (-98% токенов)"
repo: "https://github.com/mksglu/context-mode"
category: "02_agent_runtimes_and_harnesses"
tags: [context-mode, context-engineering, token-optimization, sandbox, sqlite, fts5, mcp, claude-code, codex, pi, opencode, hooks]
stars: "37.6k+"
date: 2026-12-13
---

# 📦 Context Mode: Песочница и SQLite FTS5 для вывода тулов вне контекста агента

> **Ссылка на репозиторий:** [https://github.com/mksglu/context-mode](https://github.com/mksglu/context-mode)  
> **Официальная документация:** [https://contextmode.ai/docs/engine/install](https://contextmode.ai/docs/engine/install)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 37,560+ ★ · **1.1M+ скачиваний на npm** (#5 Daily 12 декабря 2026, +885 ★ за сутки)  
> **Стек:** JavaScript / Node.js `>=24.15.0`, MCP Server, Agent Hooks, Skills, локальная песочница, SQLite FTS5 (`ctx_execute`, `ctx_index`, `ctx_search`)  
> **Лицензия:** ELv2 (сам плагин бесплатный и 100% локальный, без телеметрии; отдельно существует платный облачный *Context Mode Gateway* для recall/memory)

---

## 🎯 1. В чём проблема и как работает Context Mode

Главная причина мгновенного раздувания контекста у кодинг-агентов — **сырые выводы инструментов**: `WebFetch` HTML-страниц (600 КБ), большие JSON API (1 МБ), системные логи (`syslog`), простыни вывода тестов и сборок. Всё это оседает в истории диалога и оплачивается на каждом следующем ходе.

**Context Mode** перехватывает тяжелые вызовы через **хуки** и перенаправляет их в **локальную песочницу + локальный индекс SQLite FTS5**:
1. Агент выполняет скрипт или загрузку внутри изолированной песочницы (`ctx_execute`).
2. Большие документы и логи индексируются локально в SQLite FTS5 (`ctx_index`).
3. В контекстное окно LLM возвращаются только компактные факты, найденные через `ctx_search`, или короткий `stdout` скрипта.

### Замеры экономии (бенчмарки от 2026-11-01 / 2026-11-02)
* **Медиана по 36 сценариям (≥10 КБ сырого вывода):** **99.4% экономии байт**.
* **Полная сессия отладки:** с `281,261 B` (~70k токенов) до `3,266 B` (~817 токенов).
* **Парсинг 5,000 JSON-записей (1.04 МБ):** в контекст попало `393 B` (**99.96% экономии**).
* **Анализ 2,000 строк Linux `syslog` (216 КБ):** в контекст попало `566 B` (**99.7% экономии**).
* **Чтение документации `react.dev` (602 КБ):** в контекст попало `20.8 КБ` (**96.5% экономии**).

---

## 🔌 2. Поддержка 11 coding-агентов и установка

Плагин поставляет связку **Hooks + MCP + Skills** под 11 агентов: **Claude Code, Codex, Gemini CLI, Qwen Code, Pi, OMP, OpenCode, Copilot CLI, Kiro, VS Code, ZCode**.

```bash
# Универсальная установка через npm (требует Node >= 24.15.0)
npm i -g context-mode
context-mode setup

# Нативная установка для Pi (pi.dev)
pi install npm:context-mode

# Нативная установка для Claude Code
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode

# Проверка здоровья после перезапуска агента:
# /ctx-doctor
```

---

## 💡 3. Инженерные выводы и место в стеке

1. **Идеальная альтернатива «самописному Code Mode» для агентов без него:** если агент (Claude Code, Codex, Gemini CLI, Copilot) работает через классические tool calls, `context-mode` превращает его в песочницу + FTS5-поисковик и режет расход контекста на ~98%.
2. **В паре с `pi.dev` + `codemode`:** если ты уже пишешь всё через Code Mode, часть пользы перекрывается, но **`ctx_index` + `ctx_search` на SQLite FTS5** и авто-перехват `WebFetch`/больших выводов всё равно полезны при чтении документации и длинных логов.
3. **Разделение слоёв:** `context-mode` чистит *входной шум тулов*, а [billion-context](https://github.com/ranxianglei/billion-context) / **LCM** (`pi-lossless`) управляют *долгоживущей историей диалога*.
