---
title: "Opensky: Кроссплатформенная open-source альтернатива OpenAI Skydive (голос + управление десктопом) для macOS, Windows и Linux"
repo: "https://github.com/saadkamal/opensky"
category: "02_agent_runtimes_and_harnesses"
tags: [opensky, computer-use, voice-agent, desktop-automation, skydive-alternative, cross-platform, local-ai, hyprland, javascript, mit]
stars: "4.4k+"
date: 2026-12-17
---

# 🪂 Opensky: Кроссплатформенный голосовой и экранный desktop-агент (альтернатива OpenAI Skydive)

> **Ссылка на репозиторий:** [https://github.com/saadkamal/opensky](https://github.com/saadkamal/opensky)  
> **Официальный сайт и демо:** [https://saadkamal.github.io/opensky/](https://saadkamal.github.io/opensky/)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 4,380+ ★ (#2 Daily 17 декабря 2026, +1,481 ★ за сутки)  
> **Стек:** JavaScript, Electron/Desktop App (подписанные релизы macOS DMG, Windows EXE, Linux AppImage / tar.gz + поддержка Omarchy/Hyprland), 74 языка интерфейса  
> **Лицензия:** MIT (`v0.9.0`)

---

## 🎯 1. В чём суть: управление всем компьютером голосом и текстом

**Opensky** — открытая альтернатива OpenAI Skydive, работающая сразу на всех трёх ОС (**macOS, Windows и Linux**, включая Wayland/Hyprland/Omarchy). Вы нажимаете глобальный хоткей (`Ctrl+Space` / `⌃+Space`), говорите голосом или печатаете задачу — и агент видит экран, открывает приложения, наводит курсор, кликает, скроллит и печатает между окнами.

### Гибкость моделей и приватность
* **Три режима бэкенда:** вход через существующую подписку **ChatGPT**, подключение собственного API-ключа (BYOK) или **полностью локальный режим** (`docs/local.md`), при котором скриншоты и голос вообще не покидают компьютер.
* **Голос из коробки:** встроенный голосовой ввод работает сразу после установки на macOS и Windows; поддерживается 74 языка.
* **Подписанные релизы:** сборки для macOS (Apple Silicon) нотаризованы Apple, Windows-инсталляторы подписаны, для всех релизов публикуются `SHA256SUMS`.

---

## 🚀 2. Установка и быстрый старт

* **Linux (`v0.9.0`):** скачать `Opensky-0.9.0-linux-x64.AppImage` или `tar.gz` с [GitHub Releases](https://github.com/saadkamal/opensky/releases/latest) и поставить desktop-утилиты по `docs/linux.md` (есть отдельный гайд под Hyprland/Omarchy).
* **macOS / Windows:** готовые `.dmg` и `Setup.exe`.
* **Запуск:** нажать `Ctrl+Space` (`⌃+Space` на Mac) или выбрать **Ask Opensky** в трее; панель можно перетаскивать по экрану и переназначать хоткей в `Settings → Shortcut`.

---

## 🔗 3. Сравнение и синергия с базой знаний

* **Opensky vs [DeskDive](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/deskdive.md):** `Opensky` — дружелюбный полированный комбайн на JS с упором на простой старт (подписка ChatGPT, 74 языка, подписанные установщики), тогда как `DeskDive` — сверхбыстрый 17 МБ нативный Rust-бинарник (<6 мс захват экрана + встроенный MCP-сервер для coding-агентов).
* **Связка с [Agent Desktop](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/agent-desktop.md):** `Agent Desktop` работает через дерево доступности ОС (Accessibility Tree), а `Opensky` / `DeskDive` закрывают визуально-голосовой сценарий «увидел на экране ➔ кликнул».
