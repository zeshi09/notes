---
title: "AnyDive (JD.com / Joy Future Academy): Унифицированный Anything-Use Agent (CUA + RUA) с прерываемым голосовым управлением ПК, Android и роботов"
repo: "https://github.com/jd-opensource/AnyDive"
category: "02_agent_runtimes_and_harnesses"
tags: [anydive, jd-opensource, computer-use, robot-use, cua, rua, voice-agent, interruptible-agents, androidworld, libero, robodojo, rosworld, apache-2]
stars: "650+"
date: 2026-12-18
---

# 🤖 AnyDive: Унифицированный Anything-Use Agent (CUA + RUA) от Joy Future Academy (JD.com)

> **Ссылка на репозиторий:** [https://github.com/jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive)  
> **Организация:** Joy Future Academy (`jd-opensource`)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 650+ ★ (#8 Daily 18 декабря 2026, +535 ★ за сутки)  
> **Стек:** JavaScript (Desktop App для macOS Apple Silicon и Windows 11 Preview), Python 3.11 (RUA-консоль, LIBERO, RoboDojo / Isaac Sim 5.1, ROSWorld, AndroidWorld), OpenAI Realtime Voice / Vision API (`--base-url` + `--model`)  
> **Лицензия:** Apache-2.0 (`v0.1.0-preview.2`)

---

## 🎯 1. В чём отличие AnyDive от других клонов OpenAI Skydive

Большинство открытых альтернатив OpenAI Skydive (`freefall`, `opensky`, `DeskDive`) ограничены сценарием **CUA (Computer-Use Agent)** — клики по окнам на ПК. **AnyDive** расширяет концепцию до **AUA (Anything-Use Agent)**, объединяя под одним интерфейсом **CUA (компьютеры и Android)** и **RUA (робототехнические манипуляторы)**.

### Ключевые фичи, отличающие AnyDive от OpenSky и Freefall
* **Мгновенное локальное прерывание голосом (Local Speech Hold):** как только микрофон локально детектирует речь пользователя, следующее запланированное действие агента мгновенно ставится на паузу — не нужно ждать ответа облака.
* **Точный трекинг прерванного ввода текста:** если вы перебили агента посреди печати, система помнит, какие именно символы уже были отправлены, и продолжает без дублей и мусора.
* **Read-only вопросы без сброса задачи:** можно задать уточняющий вопрос посреди выполнения сценария, получить ответ и продолжить исходную задачу с той же точки.
* **Управление Android и роботами:** удалённое управление Android через **AndroidWorld**, однорукая и двурукая симуляция манипуляторов (**LIBERO** на CPU/Mesa и **RoboDojo** на Isaac Sim 5.1) с перепланированием траектории прямо в движении, а также управление компьютером через симулированного робота за клавиатурой (**ROSWorld**).

---

## 💻 2. Платформы и режимы работы

| Сценарий | Платформа | Как запускается |
| :--- | :--- | :--- |
| **Desktop CUA (управление ПК)** | **macOS** (Apple Silicon `.dmg`) и **Windows 11 x64** (preview `.exe`) | Нативные десктопные сборки (`Ctrl+Space`, режим `Preview` ➔ `Control`, пауза по `Esc`) |
| **RUA ① (LIBERO / RoboDojo)** | **Linux** (хост симуляции + веб-консоль `:8772` / `:8773`) | Python 3.11 (`benchmarks live --benchmark libero`), поддерживает кастомный `--base-url` и `--model` + `--no-realtime-voice` |
| **RUA ② (ROSWorld)** | **Linux + NVIDIA GPU** (веб-консоль `:8774`) | Управление ПК через симулированного робота за мышью и клавиатурой |

> [!NOTE]
> **Важное ограничение для Linux:** готового десктопного CUA-приложения для управления обычным Linux-десктопом у AnyDive на момент `v0.1.0-preview.2` **нет** (Linux используется как сервер для RUA-симуляторов роботов). Для нативного Linux Desktop CUA лучше подходит [DeskDive](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/deskdive.md) или [Opensky](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/opensky.md).

---

## 🔗 3. Синергия с базой знаний

* **Сравнение с [DeskDive](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/deskdive.md) и [Opensky](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/opensky.md):** `AnyDive` — самый амбициозный R&D-фреймворк (CUA + RUA + Android + умное прерывание речи на полуслове), но для ежедневного Linux-десктопа с локальной VLM/LLM и MCP-интеграцией пока явно выигрывает `DeskDive`.
