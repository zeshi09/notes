---
title: "Oh-my-mermaid (omm): Рекурсивные интерактивные архитектурные диаграммы кодовой базы на Mermaid в Git-дереве .omm/ через Claude Code"
repo: "https://github.com/oh-my-mermaid/oh-my-mermaid"
category: "06_developer_tools_and_apps"
tags: [oh-my-mermaid, omm, mermaid, codebase-visualization, architecture-diagrams, claude-code, agent-skills, cli, documentation, typescript]
stars: "3.5k+"
date: 2026-12-11
---

# 🧜 Oh-my-mermaid (`omm`): Интерактивная архитектурная документация кодовой базы для людей и AI-агентов

> **Ссылка на репозиторий:** [https://github.com/oh-my-mermaid/oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid)  
> **Облачный просмотр:** [https://ohmymermaid.com](https://ohmymermaid.com) · **npm:** [`oh-my-mermaid`](https://www.npmjs.com/package/oh-my-mermaid)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 3,460+ ★ (272 форка)  
> **Стек:** TypeScript, Node.js CLI (`omm`), Mermaid (`.mmd`), Agent Skills (`/omm-scan`, `/omm-push`), локальный интерактивный веб-вьюер  
> **Лицензия:** MIT

---

## 🎯 1. В чём идея: закрыть разрыв между скоростью AI и пониманием человека

> *"AI writes code in seconds. Humans understand it in hours. But skip understanding, the codebase becomes a black box — even to you."*

При активном вайб-кодинге и агентной разработке кодовая база растёт быстрее, чем инженер успевает удерживать её ментальную модель. Обычные диаграммы в Wiki устаревают в первый же день.

**Oh-my-mermaid (`omm`)** встраивается прямо в цикл AI-кодинга: вы запускаете скилл `/omm-scan`, агент рекурсивно разбирает кодовую базу и сохраняет живые архитектурные перспективы прямо в каталог `.omm/` внутри Git-репозитория, а команда (и следующие сессии агентов) изучает их через интерактивный вьюер `omm view`.

---

## 🏗️ 2. Архитектура: Файловая система как иерархическое дерево перспектив

Агент формирует **перспективы (perspectives)** — разные проекции системы (общая структура, потоки данных, внешние интеграции). Каждый сложный узел рекурсивно декомпозируется во вложенную папку со своей диаграммой, а простые элементы остаются листьями:

```text
.omm/
├── overall-architecture/           ← перспектива (линза)
│   ├── description.md
│   ├── diagram.mmd
│   ├── context.md
│   ├── main-process/               ← вложенная подсистема (раскрываемая группа)
│   │   ├── description.md
│   │   ├── diagram.mmd
│   │   └── auth-service/           ← более глубокий уровень вложенности
│   │       └── ...
│   └── renderer/
│       └── ...
├── data-flow/
└── external-integrations/
```

### Ключевые свойства формата `.omm/`
* **Вложенность из ФС (Zero Config):** вьюер автоматически определяет иерархию по структуре каталогов — папки с детьми рендерятся как раскрываемые группы (drill-down), остальные как узлы.
* **7 семантических полей на каждый элемент:** помимо самой схемы `diagram.mmd`, каждый узел может хранить до 7 файлов-полей: `description`, `diagram`, `context`, `constraint`, `concern`, `todo`, `note` — это фиксирует не только *как устроено*, но и *почему*, ограничения и техдолг.
* **Git-native:** директория `.omm/` коммитится в репозиторий, версионируется вместе с кодом и служит общей картой для всей команды и AI-ассистентов.
* **Кастомизация вьюера:** опциональный `.omm/viewer.css` позволяет переопределить стили локального вьюера под проект.

---

## 🚀 3. Быстрый старт, CLI и агентные скиллы

### Установка и первый скан
```bash
# 1. Глобальная установка и регистрация скиллов в AI-инструментах
npm install -g oh-my-mermaid && omm setup

# 2. Внутри Claude Code / AI-кодинг агента запустить скилл:
#    /omm-scan

# 3. Открыть интерактивный вьюер в браузере
omm view
```

### Основные команды CLI и скиллы
```bash
omm setup                               # Регистрация скиллов в AI-инструментах
omm view                                # Интерактивный локальный вьюер .omm/
omm export [path] -o architecture.md    # Экспорт диаграмм в единый Markdown / Mermaid
omm config language ru                  # Язык генерации контента (ru, en, ko и др.)
omm update                              # Обновление CLI
omm login && omm link && omm push       # Публикация в облако ohmymermaid.com (или скилл /omm-push)
```

---

## 🔗 4. Синергия с базой знаний

* **Связка с [Floorplan](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/floorplan.md) и [Whiteboard](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/whiteboard.md):** если `Floorplan` даёт быструю обзорную карту на простом языке, а `Whiteboard` заточен под визуальное код-ревью PR, то **Oh-my-mermaid** создаёт **версионируемую в Git многоуровневую архитектурную документацию** с полями `constraint`/`concern`/`todo` и drill-down навигацией.
* **Связка с [OpenHeart](file:///home/blackzeshi/Documents/Notes/03_knowledge_graphs_and_ontologies/openheart.md):** OpenHeart строит детерминированные сжатые графы программ (SCPG + 19 проекций UML), а `omm` дополняет их человеко-ориентированными семантическими перспективами и контекстом решений.
