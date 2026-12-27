---
title: "Hyperbox: Сверхбыстрый local-first почтовый клиент на Rust + Qt 6/QML без встроенного браузера (17 мс на открытие письма)"
repo: "https://github.com/daedlock/hyperbox"
category: "06_developer_tools_and_apps"
tags: [hyperbox, email-client, rust, qt6, qml, gpu-rendering, local-first, offline-first, zero-electron, nixos, desktop-app, gpl3]
stars: "2.4k+"
date: 2026-12-27
---

# ⚡ Hyperbox: Local-first почтовый клиент на Rust + Qt 6/QML без браузерного движка

> **Ссылка на репозиторий:** [https://github.com/daedlock/hyperbox](https://github.com/daedlock/hyperbox)  
> **Сайт проекта:** [https://hyperbox.email](https://hyperbox.email)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 2,463+ ★ (релиз `v0.1.84` от 27 декабря 2026)  
> **Стек:** Rust (Edition 2024), Qt 6 / QML (GPU-рендеринг интерфейса и писем), Nix Flake  
> **Лицензия:** GPL-3.0-or-later

---

## 🎯 1. В чём суть: почта за 17 мс без Electron и WebView

Современные десктопные почтовые клиенты почти поголовно завернуты в Electron/WebView и держат переписку в облачных прокси-серверах разработчиков. **Hyperbox** идет противоположным путём:
* **Local-first приватность:** письма, кэш и поиск остаются строго на машине пользователя — никакого стороннего облака между вами и почтовым сервером.
* **Единое спокойное окно:** Unified Inbox, календарь и ссылки бронирования (booking links) в одном приложении без визуального шума.
* **Настоящий оффлайн:** чтение, написание писем и поиск работают полностью без сети.

---

## 🏗️ 2. Инженерная архитектура

Главное архитектурное решение описано в ADR проекта (`docs/adr/0022-mail-pages-drawn-by-the-app.md`):
* **Нет встроенного браузерного движка:** вместо Chromium/WebKit/CEF HTML-письма рисуются напрямую самим приложением на GPU через **Qt 6 / QML** поверх ядра на **Rust (2024 edition)**.
* **17 мс от клика до открытого письма** (подтверждается бенчмарками в `docs/bench/README.md`) — без лагов инициализации WebView, прогрева JS-рантайма и раздувания RAM.
* **Кроссплатформенность:** Linux, macOS и Windows из единой кодовой базы.

---

## 🚀 3. Установка (включая нативный NixOS / Flake)

У проекта есть **первоклассная поддержка Nix/NixOS** — сборка идёт сразу поверх системного Qt из `nixpkgs`:

```bash
# Быстрый тест / установка через Nix profile
nix profile install github:daedlock/hyperbox
```

Или декларативно в `flake.nix`:

```nix
# inputs.hyperbox.url = "github:daedlock/hyperbox";
environment.systemPackages = [
  inputs.hyperbox.packages.${pkgs.system}.default
];
```

Другие платформы:
* **Arch Linux (AUR):** `yay -S hyperbox-bin`
* **Linux (универсально):** AppImage со страницы релизов
* **macOS:** `brew install --cask daedlock/tap/hyperbox`
* **Windows:** `.exe`-установщик или `scoop`

---

## 🔗 4. Синергия с базой знаний

* **Связка с [ytm-rs](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/ytm-rs.md), [Fastpotify](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/fastpotify.md) и [Mister Download Manager](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/misterdownloadmanager.md):** продолжает линейку повседневных zero-Electron Rust-приложений, где отказ от WebView радикально снижает потребление RAM и задержку отклика.
* **Связка с [Motty](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/motty.md) и [Rune](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/rune.md):** ещё один практический пример GPU-нативного рендеринга сложного десктопного UI без HTML/CSS-движка браузера.
