---
title: "MRNote (ex-MR Office): Open-Source AI-воркспейс с бесконечным канвасом, нативными офисными редакторами (.docx/.xlsx/.pptx/.pdf) и MCP-сервером"
repo: "https://github.com/mrnote-ai/MRNote"
category: "06_developer_tools_and_apps"
tags: [mrnote, mroffice, workspace, office-editors, infinite-canvas, mcp, ai-workspace, databases, collaborative, typescript, electron, agpl]
stars: "1.2k+"
date: 2026-12-11
---

# 🗂️ MRNote: AI-воркспейс нового поколения — заметки, бесконечный канвас и реальные Office-редакторы + MCP

> **Ссылка на репозиторий:** [https://github.com/mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote)  
> **Официальный сайт:** [https://mr-note.com](https://mr-note.com/en) · [MCP Guide](https://mr-note.com/en/developers/mcp) · [Embed SDK](https://mr-note.com/en/developers/embed)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 1,180+ ★ (#7 Daily 9 декабря 2026, +818 ★ за сутки; бывший `MR Office` с 5,000+ ★)  
> **Стек:** TypeScript, React-компоненты (`mroffice-docs`, `mroffice-sheets`, `mroffice-slides`, `mroffice-pdf`, `mroffice-code`), Electron (`apps/desktop`), MCP Server (`mroffice-mcp`), OAuth 2.1  
> **Лицензия:** AGPL-3.0 (плюс коммерческий hosted embed-план без AGPL-обязательств)

---

## 🎯 1. В чём идея: объединить Notion, Miro и Microsoft Office в одном AI-пространстве

В обычной работе знания разорваны между тремя классами инструментов: заметки и базы данных (Notion/Obsidian), бесконечные доски (Miro/Excalidraw) и офисные документы (Word/Excel/PowerPoint/PDF), куда AI-агентам крайне тяжело добраться без поломки форматирования.

**MRNote** (выросший из популярного open-source проекта **MR Office**) объединяет все три слоя в едином коллаборативном пространстве с нативной поддержкой AI-агентов:

1. **Бесконечный канвас для живых файлов:** рядом со стикерами, рукописными пометками и схемами лежат **полностью редактируемые** окна Word, Excel, PowerPoint, PDF и кода.
2. **Настоящие офисные редакторы, а не имитации:** открывают и сохраняют реальные `.docx`, `.xlsx`, `.pptx` и `.pdf` с движком формул и вёрсткой, совместимой с Microsoft Office.
3. **Базы данных, календарь и граф памяти AI:** таблицы с типизированными свойствами (Table, Board, Calendar, Timeline, Gallery, List), автоматизации и общий календарь задач/событий. Встроенный граф памяти помнит людей, проекты и решения.
4. **In-place AI-редактирование:** можно обвести или выделить область прямо в документе/таблице/слайде и дать команду — AI показывает превью правки на месте с полным `Undo`.

---

## 🔌 2. MCP-сервер для AI-агентов (`mroffice-mcp`)

Главная инженерная фишка для разработчиков и агентов: **Claude Code, Codex, Cursor, ChatGPT и VS Code** получают прямой структурированный доступ к чтению, редактированию, рендеру и экспорту офисных файлов.

* **Доступные MCP-инструменты:** `create_document`, `open_document`, `update_document`, `get_document`, `render_page`, `export_document` (в `docx`, `xlsx`, `pptx`, `pdf`, `md`, `html`, `csv`).
* **Защита от перезаписи (Optimistic Concurrency):** человек и агент редактируют один и тот же документ одновременно; если агент пытается применить правку поверх изменений, которых он ещё не видел, сервер **отклоняет конфликтную запись**, а не теряет правки пользователя.

```bash
# Подключение к Claude Code
claude mcp add mroffice -- npx -y mroffice-mcp

# Подключение к Codex
codex mcp add mroffice -- npx -y mroffice-mcp

# Или без установки через hosted endpoint (OAuth 2.1):
# https://mcp.mroffice.ai/mcp
```

---

## 🏗️ 3. Архитектура монорепозитория и встраивание (Embed SDK)

| Модуль | Путь | Назначение |
| :--- | :--- | :--- |
| **5 редакторов + ядро** | `packages/` | `mroffice-docs`, `mroffice-sheets`, `mroffice-slides`, `mroffice-pdf`, `mroffice-code`, `mroffice-core` |
| **Workspace Frontend** | `workspace/web` | Сайдбар, библиотека, бесконечный канвас, БД, календарь и AI-панели |
| **Desktop Shell** | `apps/desktop` | Electron-оболочка десктопного приложения |
| **MCP Server** | `apps/mcp` | Сервер протокола MCP для coding-агентов |

Для встраивания редакторов в собственные веб-приложения доступен npm-пакет `mroffice-embed` (React-компоненты с короткоживущими сессионными токенами и OAuth 2.1 с PKCE).

---

## 💡 4. Главные инженерные выводы

1. **Мост между coding-агентами и «офисным миром»:** `mroffice-mcp` закрывает старую боль — теперь агент может не только править Markdown/код, но и безопасно собирать/править реальные Excel-таблицы с формулами, Word-документы и слайды с контролем конфликтов.
2. **Отличие от [Plannotator](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/plannotator.md):** MRNote — это полноценный **офисный комбайн и база знаний** (альтернатива Notion + Miro + MS Office + MCP для `.docx`/`.xlsx`/`.pptx`), тогда как Plannotator — узкий, молниеносный **локальный слой ревью планов, диффов и асинхронного Inbox** прямо в цикле разработки coding-агентов.
