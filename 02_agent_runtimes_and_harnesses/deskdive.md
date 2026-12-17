---
title: "DeskDive: 17 МБ нативная Rust-альтернатива OpenAI Skydive для Linux, Windows и macOS (<6 мс захват экрана, MCP и оффлайн-режим)"
repo: "https://github.com/lymvista/DeskDive"
category: "02_agent_runtimes_and_harnesses"
tags: [deskdive, rust, computer-use, voice-agent, desktop-automation, skydive-alternative, mcp, low-latency, ollama, whisper, linux, apache-2]
stars: "2.0k+"
date: 2026-12-17
---

# ⚡ DeskDive: 17 МБ нативная Rust-альтернатива OpenAI Skydive с миллисекундным откликом и MCP

> **Ссылка на репозиторий:** [https://github.com/lymvista/DeskDive](https://github.com/lymvista/DeskDive)  
> **Официальный сайт и заметки:** [https://lymvista.github.io/DeskDive/](https://lymvista.github.io/DeskDive/)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 1,960+ ★ (#7 Daily 17 декабря 2026, +810 ★ за сутки)  
> **Стек:** Rust 1.89+ (~17 МБ одиночный бинарник без Electron/Chromium), MCP stdio server (`deskdive mcp`), DeepSeek / Gemini 4 Live / Ollama / `Dexter-1-0.8B` / Whisper STT, Agent Skill (`skills/deskdive/SKILL.md`)  
> **Лицензия:** MIT OR Apache-2.0 (`v0.3.0`)

---

## 🎯 1. В чём прорыв: нативный Computer Use на скорости 20–40 шагов в секунду

Большинство desktop-агентов представляют собой тяжёлые Electron/Python-обёртки с секундными задержками на захват экрана и инъекцию кликов. **DeskDive** компилируется в один **~17 МБ бинарник на чистом Rust** без браузерной оболочки и работает на **Linux, Windows и macOS**:

| Метрика (реальные замеры `v0.3.0`) | Показатель DeskDive |
| :--- | :--- |
| **Захват 1080p экрана (p50)** | **5.74 мс** (<6 мс) |
| **Реальный клик и экстренный Stop** | **10–15 мс** (`10.74 мс` Stop ack, `15.89 мс` Cancel ack) |
| **Полный цикл управления десктопом** | **49 мс/шаг (~20 действий/сек)** |
| **Локальный GPU-контроль курсора (`Dexter-1-0.8B`, RTX 4090)** | **<25 мс/шаг (~40 шагов/сек)** |

---

## 🛡️ 2. Безопасность, HUD и работа с любыми моделями

* **Click-through HUD, скрытый от захвата:** полупрозрачный оверлей показывает, что делает агент, но автоматически исключается из кадров скриншота, чтобы модель не «видела» собственный интерфейс.
* **Human-in-the-Loop и защитный шлюз:** физическое движение мышью или нажатие клавиши мгновенно ставит агента на паузу; опасные/деструктивные клики блокируются локальным окном **`Confirm action?`**.
* **Model-Agnostic + 100% оффлайн:** поддерживает **DeepSeek**, **Gemini 4 Live**, любой OpenAI-compatible API, локальные GPU-воркеры или полностью приватную связку **Ollama + локальный Whisper STT** (ни один кадр и ни один байт аудио не уходят в сеть).

---

## 🔌 3. Подключение к coding-агентам через MCP (`deskdive mcp`)

DeskDive работает не только как голосовой ассистент, но и как **нативный stdio MCP-сервер** для **Claude Code, Codex, Cursor и OpenCode** — агент может сам посмотреть живое окно браузера, воспроизвести баг вёрстки, поправить код и перепроверить результат.

```bash
# Установка скилла и автоматическая настройка MCP через агента:
npx skills add lymvista/DeskDive

# Проверка окружения и вывод конфига MCP:
deskdive doctor --json
deskdive mcp --print-config
```

---

## 🔗 4. Синергия с базой знаний

* **Идеальный выбор для Linux/NixOS** среди клонов Skydive (в сравнении с macOS-ориентированным `freefall` и Electron-based [Opensky](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/opensky.md)).
* **Связка с [Chrome DevTools MCP](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md):** `chrome-devtools-mcp` даёт глубокий DOM/Network/Performance в Chrome, а `DeskDive` добавляет сверхбыстрое управление **любыми** нативными окнами ОС (IDE, терминалы, десктопные приложения) на чистом Rust.
