---
title: "ytm-rs: Нативный клиент YouTube Music на чистом Rust (egui + rodio) без Electron"
repo: "https://github.com/grapedjuice/ytm-rs"
category: "06_developer_tools_and_apps"
tags: [ytm-rs, rust, egui, rodio, desktop-app, youtube-music, audio-player, sponsorblock, zero-electron, cross-platform]
stars: "1.2k+"
date: 2026-11-27
---

# 🎵 ytm-rs: Сверхлёгкий нативный клиент YouTube Music на Rust

> **Ссылка на репозиторий:** [https://github.com/grapedjuice/ytm-rs](https://github.com/grapedjuice/ytm-rs)  
> **Сайт проекта:** [https://grapedjuice.github.io/ytm-rs/](https://grapedjuice.github.io/ytm-rs/)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 1,195+ ★ (Trendshift #17, 2026-11-27)  
> **Стек:** Rust, `egui` (GPU/нативный UI), `rodio` (аудиодвижок), Opus, SponsorBlock  
> **Лицензия:** GPL-3.0

---

## 🎯 1. В чём суть: нативное аудио вместо скрытого Chromium

Подавляющее большинство «десктопных» клиентов YouTube Music — это Electron/CEF-обёртка вокруг веб-страницы, съедающая полгигабайта RAM ради фоновой музыки. **ytm-rs** написан целиком на Rust с кастомным рендерингом интерфейса в `egui` и прямым аудиопайплайном через `rodio` — без браузера внутри.

| Метрика (Windows 11, воспроизведение трека) | **ytm-rs (0.3.0)** | YouTube Music в Chrome 155 | Pear Desktop (3.12.0) |
| :--- | :---: | :---: | :---: |
| **Потребление RAM** | **~130 MB** | 496 MB | 638 MB |
| **Размер установщика (Windows)** | **11 MB** | — | 107 MB |
| **Размер на диске** | **36 MB** | — | 397 MB |
| **Встроенный браузер** | Нет | Да | Да |

---

## ⚙️ 2. Ключевые возможности

* **Синхронизированная лирика и темы:** встроенное караоке с подсветкой строк в реальном времени и **30 тем оформления** (включая стиль Apple Music и др.).
* **Умное воспроизведение:** предпочтение альбомной аудиодорожки вместо клипов со вступлением и скитами (или ручное переключение на видео), интеграция **SponsorBlock** для автоматического пропуска разговорных/спонсорских вставок, prefetch следующего трека, crossfade, нормализация громкости, 10-полосный эквалайзер и изменение скорости с сохранением тона.
* **Качество звука и библиотека:** стриминг в Opus (~256 kbps с YouTube Premium / ~130 kbps без него), выбор аудиоустройства вывода, загрузка своих треков, подкасты, миксы и drag-and-drop управление очередью.

---

## 🔗 3. Синергия с базой знаний

* **Связка с [Fastpotify](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/fastpotify.md):** парный пример нативных десктопных аудиоклиентов на Rust + `egui` (там — замена Spotify-клиента на `librespot`, здесь — замена Electron-клиентов YouTube Music на `rodio` + `egui`).
* **Связка с [Mister Download Manager](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/misterdownloadmanager.md):** оба проекта показывают, насколько компактнее и экономичнее становятся ежедневные GUI-утилиты при переходе с WebView/Electron на `egui`.
