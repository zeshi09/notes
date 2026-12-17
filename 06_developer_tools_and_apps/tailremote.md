---
title: "TailRemote: 0.5 МБ нативный remote desktop хост на C (120fps HEVC over P2P WebRTC) для macOS, Windows и Linux поверх Tailscale / LAN"
repo: "https://github.com/LewisOrton/tailremote"
category: "06_developer_tools_and_apps"
tags: [tailremote, remote-desktop, webrtc, hevc, tailscale, wireguard, c, low-latency, p2p, zero-electron, hyprland, agpl]
stars: "9.8k+"
date: 2026-12-17
---

# 🖥️ TailRemote: 0.5 МБ нативный Remote Desktop (120fps HEVC over P2P WebRTC)

> **Ссылка на репозиторий:** [https://github.com/LewisOrton/tailremote](https://github.com/LewisOrton/tailremote)  
> **Официальный сайт и бенчмарки:** [https://tailremote.com](https://tailremote.com) · [Benchmark Repo](https://github.com/LewisOrton/remote-desktop-benchmark)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 9,770+ ★ (#1 Daily 14 декабря / #2 Weekly 17 декабря 2026, +8,051 ★ за неделю)  
> **Стек:** Чистый C (0.5 МБ хост: `0.52 MB` macOS, `0.49 MB` Windows, `262 KB` Arch/Hyprland), аппаратный HEVC, P2P WebRTC, Tailscale / WireGuard / LAN, встроенный `SKILL.md` для установки агентом  
> **Лицензия:** AGPL-3.0

---

## 🎯 1. В чём прорыв: зачем клиент на 100 МБ Electron, если браузер уже умеет аппаратный HEVC?

> *"Every modern browser already decodes hardware HEVC over WebRTC. Your devices already share an encrypted WireGuard tunnel. Yet remote desktop software still demands 100 MB Electron clients, cloud accounts, and third-party relays."*

**TailRemote** убирает всё лишнее — это **нативный хост размером <0.5 МБ на C**, который стримит экран **до 120 FPS с аппаратным кодированием HEVC по P2P WebRTC** прямо в **любой современный браузер** (ноутбук, iPad, телефон) поверх твоей существующей сети **Tailscale / WireGuard / LAN**:
* **Без облачных аккаунтов и сторонних релеев:** трафик ходит напрямую P2P внутри твоего туннеля.
* **#1 в бенчмарке против 8 крупных конкурентов** (включая сценарии с высоким пингом 240 ms RTT — подробный отчёт и 4K60 видео в `LewisOrton/remote-desktop-benchmark`).
* **Мгновенное подключение:** открываешь ссылку или сканируешь QR-код с любого устройства — клиентское приложение ставить вообще не нужно.

---

## 🚀 2. Поддерживаемые платформы и установка

| Платформа | Требования | Размер пакета |
| :--- | :--- | :---: |
| **macOS** | macOS 13.0+ (Apple Silicon) | **0.52 MB** (`.dmg`) |
| **Windows** | Windows 10 / 11 (x64) | **0.49 MB** (installer / portable `.zip`) |
| **Linux (Omarchy)** | Arch Linux · Hyprland (`x86_64`) | **262 KB** (`.pkg.tar.zst` + `systemd --user`) |

Поддерживает автоустановку через coding-агента:
```text
Read https://tailremote.com/SKILL.md and install TailRemote on this machine.
```
На Arch/Hyprland после установки запускается как юзер-сервис:
```bash
systemctl --user enable --now tailremote-host.service
```

---

## 💡 3. Главные инженерные выводы

1. **Эталон минималистичной системной инженерии:** хост на чистом C весом 262–520 КБ обходит по задержке и плавности многомегабайтные коммерческие комбайны за счёт прямой опоры на аппаратный HEVC + браузерный WebRTC + WireGuard/Tailscale.
2. **Идеальная пара для удалённой разработки:** вместе с [Motty](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/motty.md) (SSH/SFTP) и [T3 Code](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/t3code.md) закрывает сценарий «быстро заглянуть в GUI рабочей машины с телефона или iPad через Tailscale».
