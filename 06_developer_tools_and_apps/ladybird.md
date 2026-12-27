---
title: "Ladybird: По-настоящему независимый веб-браузер с собственным движком с нуля (LibWeb/LibJS, multi-process sandboxing, Rust + C++)"
repo: "https://github.com/LadybirdBrowser/ladybird"
category: "06_developer_tools_and_apps"
tags: [ladybird, browser, browser-engine, libweb, libjs, rust, cpp, sandboxing, multi-process, serenityos, web-standards, bsd]
stars: "72.9k+"
date: 2026-12-27
---

# 🐞 Ladybird: Независимый браузер со своим движком с нуля

> **Ссылка на репозиторий:** [https://github.com/LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)  
> **Сайт / Сборки:** [https://ladybird.org](https://ladybird.org) · [Downloads](https://ladybird.org/download/)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 72,879+ ★ (альфа-релиз `2026.52.0` от 22 декабря 2026)  
> **Стек:** Rust (основной язык новых подсистем) + C++ (ядро библиотек SerenityOS), `LibWeb`, `LibJS`, `LibWasm`, `LibGfx`, `LibHTTP`, `LibTLS`, `LibIPC`  
> **Лицензия:** BSD-2-Clause

---

## 🎯 1. В чём суть: четвёртый независимый движок веба

Почти все «альтернативные» браузеры — это лишь UI-оболочки поверх **Blink (Chromium)**, **Gecko (Firefox)** или **WebKit (Safari)**. **Ladybird** — один из редчайших проектов, который строит полноценный браузер **с нуля на собственном движке**, строго ориентируясь на актуальные веб-стандарты (WHATWG, W3C, ECMA-262), без форков и заимствования кода Chromium/Gecko/WebKit.

* **Статус:** активно развивающаяся **alpha** для Linux, macOS, Windows (WSL2) и других *Nix-систем; уже есть готовые предсобранные альфа-бинарники для Linux и macOS.
* **Динамика конца 2026:** переход значительной части кодовой базы на **Rust** (в GitHub-статистике Rust стал главным языком репозитория), регулярные еженедельные альфа-релизы (в `2026.52.0` добавлены улучшения менеджера паролей).

---

## 🏗️ 2. Архитектура и модель безопасности

### Многопроцессная песочница (`Documentation/ProcessArchitecture.md`)
Ladybird с самого начала проектируется с жёсткой изоляцией недоверенного контента:
* **Главный UI-процесс:** управление вкладками, окном и привилегированными операциями.
* **Отдельные песочницы `WebContent` per-site:** рендеринг и JS каждого сайта изолированы в собственном процессе.
* **Вынесенные вспомогательные процессы (out-of-process helpers):** сетевой стек, **декодирование изображений**, композитинг и **медиа-декодирование** выполняются вне основного процесса — это напрямую снижает поверхность атак против 0-day в парсерах картинок/видео и веб-контенте.

### Модульный стек библиотек (наследие SerenityOS)
| Библиотека | Назначение |
| :--- | :--- |
| **`LibWeb`** | Движок верстки, DOM, CSS и рендеринга веб-страниц |
| **`LibJS`** | Собственный JavaScript-движок (ECMAScript) |
| **`LibWasm`** | Исполнение WebAssembly |
| **`LibGfx`** | 2D-графика и декодеры изображений |
| **`LibHTTP` / `LibCrypto` / `LibTLS`** | Сетевой протокол HTTP/1.1, криптография и TLS |
| **`LibUnicode` / `LibMedia`** | Работа с Юникодом и мультимедиа |
| **`LibCore` / `LibIPC`** | Event loop, системные абстракции ОС и межпроцессное взаимодействие |

---

## 🚀 3. Как попробовать

* **Готовые альфа-сборки (Linux / macOS):** скачать на [ladybird.org/download/](https://ladybird.org/download/).
* **Сборка из исходников:** по официальной инструкции `Documentation/BuildInstructionsLadybird.md` (поддерживаются Linux, macOS и Windows WSL2).

---

## 🔗 4. Синергия с базой знаний

* **Связка с [Moli](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/moli.md), [Obscura](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/obscura.md) и [Cloudflare Kitesurf](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/kitesurf.md):** если Moli/Obscura/Kitesurf решают задачу лёгких headless-браузеров для AI-агентов, то Ladybird — полноценный пользовательский браузер-движок с нуля, важный как точка отсчёта в архитектуре современного веба.
* **Связка с [SilentSniffer](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/silentsniffer.md):** чистая реализация Web API и строгая изоляция процессов делают Ladybird интересным объектом для аудита приватности и фингерпринтинга по сравнению с монополией Chromium.
