---
title: "Motty: Нативный десктопный SSH/SFTP/VNC/RDP клиент с порт-форвардингом и AI/MCP на Go (без WebView)"
repo: "https://github.com/t8y2/motty"
category: "06_developer_tools_and_apps"
tags: [motty, go, viva, ssh, sftp, vnc, rdp, port-forwarding, ai-assistant, mcp, desktop-app, zero-webview]
stars: "2.2k+"
date: 2026-11-27
---

# 🖥️ Motty: Все инструменты админа (SSH, SFTP, VNC/RDP, туннели и AI + MCP) в одном нативном окне на Go

> **Ссылка на репозиторий:** [https://github.com/t8y2/motty](https://github.com/t8y2/motty)  
> **Документация:** [https://motty.page/en/docs](https://motty.page/en/docs)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 2,191+ ★ (Trendshift #24, 2026-11-27)  
> **Стек:** Go, **Viva** (нативный UI без WebView), SSH/SFTP, VNC/RDP, SOCKS5 / HTTP CONNECT, AES-256-GCM + системный Secret Store, AI Assistant + MCP  
> **Лицензия:** Apache-2.0

---

## 🎯 1. В чём суть: единая консоль вместо зоопарка окон и WebView

Обычно для работы с серверами открыты одновременно терминал, отдельный SFTP-клиент, таблица SSH-туннелей, VNC/RDP-вьювер и чат с LLM, куда приходится руками копировать логи. **Motty** объединяет всё это в **одном нативном десктопном окне на Go (фреймворк Viva, без WebView)**:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Motty (Native Go Desktop App on Viva — No WebView)                      │
├──────────────────┬───────────────────────────┬──────────────────────────┤
│ Host Tree        │ Split Session View        │ AI Assistant + MCP       │
│ • Groups / Tags  │ • SSH Terminal            │ • Читает живой терминал  │
│ • OpenSSH/PuTTY/ │ • Live Resource Monitor   │   рядом с логами деплоя  │
│   MobaXterm imp. │   (CPU/RAM/Disk/Net)      │ • Интеграция MCP-тулов   │
│ • AES-256-GCM    │ • SFTP + Transfer Centre  │                          │
│   Vault + Keyring│ • Tunnels (bind loopback) │                          │
│                  │ • VNC / RDP over SSH      │                          │
└──────────────────┴───────────────────────────┴──────────────────────────┘
```

---

## ⚙️ 2. Ключевые инженерные особенности

* **Безопасный менеджмент секретов и импорт:** группы, теги и цвета хостов; импорт конфигов из **OpenSSH, PuTTY, MobaXterm и ещё 8 клиентов**; пароли хранятся в локальном **AES-256-GCM** хранилище, а мастер-ключ делегируется системному secret store ОС.
* **Управляемые туннели (Local / Remote / SOCKS5 / HTTP CONNECT):** правила сохраняются, по умолчанию биндятся строго на `loopback`, запускаются по требованию и **автоматически гасятся вместе с владеющей SSH-вкладкой**.
* **VNC и RDP поверх SSH:** графические сессии подключаются напрямую или туннелируются через SSH-хост, если VNC/RDP слушает только на loopback сервера.
* **Split-мониторинг и AI-копилот:** панель может делиться с графиками CPU, памяти, диска и сети этого же хоста; встроенный AI-ассистент с поддержкой **MCP** видит вывод активного терминала рядом с собой (например, при чтении логов деплоя).

---

## 🔗 3. Синергия с базой знаний

* **Связка с [Exact](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/exact.md) и [Rune](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/rune.md):** часть волны возвращения к *zero-webview* десктопным приложениям — в `Rune` и `Exact` это делается через Rust/GPU, в `Motty` — на Go (`Viva`), с акцентом на инфраструктурные задачи и встроенный MCP.
* **Связка с [OpenSSH / Agent-Access](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/agent-access.md):** грамотная дефолтная гигиена (AES-256-GCM vault + key in OS secret store, loopback-only bind туннелей, привязка жизни туннеля к SSH-вкладке).
