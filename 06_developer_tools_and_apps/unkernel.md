---
title: "unkernel: Настоящее ядро Linux 7.x, скомпилированное в WebAssembly, с реальным MMU и aarch64→Wasm JIT"
repo: "https://github.com/pithings/unkernel"
category: "06_developer_tools_and_apps"
tags: [unkernel, linux-kernel, webassembly, zig, mmu, jit, aarch64, jspi, vsock, cross-platform, typescript]
stars: "1.0k+"
date: 2026-11-22
---

# 🐧 unkernel: Настоящее ядро Linux 7.x в WebAssembly (загрузка за < 1 с)

> **Ссылка на репозиторий:** [https://github.com/pithings/unkernel](https://github.com/pithings/unkernel)  
> **Онлайн-демо:** [https://unkernel.dev](https://unkernel.dev)  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 1,035+ ★ (Trendshift #17, 2026-11-22)  
> **Стек:** Linux 7.x (`arch/wasm` с Sv39 MMU), Zig (`kwemu` aarch64 CPU + JIT), WebAssembly (`JSPI`), TypeScript SDK (`npm: unkernel`), IndexedDB / 9p / Wisp  
> **Лицензия:** GPL-2.0 / MIT (SDK)

---

## 🎯 1. В чём суть: почему все прежние «Linux в браузере» были компромиссом

Традиционные способы запустить Linux в браузере или JS-рантайме выбирали один из трёх тупиков:
1. **Эмулировать весь ПК вместе с ядром (`v86`, `JSLinux`, `container2wasm`):** точно, но каждый syscall и page fault проходит через эмуляцию железа → медленно.
2. **Эмулировать только CPU и переписывать syscalls в JS/Runtime:** быстрее, но совместимость ограничена тем, сколько Linux-API переписали авторы.
3. **Собирать приложения под Wasm без MMU (`WASIX`, `WebContainers`, `LKL`):** надо пересобирать софт, а `fork`, CoW и настоящая виртуальная память не работают.

**unkernel** объединяет лучшее из трёх подходов: **само ядро Linux 7.x нативно скомпилировано в WebAssembly (`arch/wasm`) с реальными таблицами страниц Sv39**, а эмулируются (и JIT-компилируются в Wasm) только немодифицированные пользовательские бинарники **`aarch64`** из обычных репозиториев Alpine 3.24 и Debian 13.

---

## 🏗️ 2. Архитектура и замеры производительности

```text
[Немодифицированные aarch64-бинарники (Alpine / Debian / OpenSSL / Python / systemd)]
        │  исполняются в kwemu (CPU на Zig, встроен в ядро)
        │  • Tier 1: декодированный интерпретатор (250–300M instr/s в Node)
        │  • Tier 2: runtime JIT hot-блоков aarch64 ─► WebAssembly-модули
        ▼  прямой возврат без эмуляции trap/kernel-mode!
┌─────────────────────────────────────────────────────────────────────────┐
│ unkernel.wasm — реальное ядро Linux 7.x (`arch/wasm`, Sv39 MMU)         │
│ • Нативные syscalls, fork/CoW, mmap, cgroups, namespaces, epoll, 9p     │
│ • ФС: ext4 + overlayfs поверх persistent-диска (IndexedDB / http-range) │
│ • Переключение контекстов задач через JSPI (`WebAssembly.Suspending`)   │
│ • Паравиртуальные драйверы: kwblk, kwnet, kwfb, kwinput, kwsnd, kwvsock │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │
                                    ▼
                 Zero-dependency TypeScript SDK (`unkernel`)
```

### Ключевые цифры (измерения в Node, ноябрь 2026)
* **Старт системы:** ядро доходит до `/init` за **~70 ms**, приглашение shell в Alpine появляется через **0.3 s** после запуска `node` (в браузере скачивается ~10 MB, гостевой памяти нужно **48 MiB**).
* **Сисколлы почти с нативной скоростью:** `getppid` — **172 ns** (110 ns натив, 1.66 µs в `qemu-system`); `read(64 B)` — **172 ns** (161 ns натив).
* **`fork + exit + wait`:** **~57–60 µs** (против **73 µs** нативно и **1.2 ms** в `qemu-system`).
* **JIT и криптография:** включает aarch64-инструкции AES, PMULL и SHA — OpenSSL в госте выдаёт ~100 MB/s (AES-128-GCM) и ~160 MB/s (SHA-256), ускоряя shell-циклы и `sort` в 1.6–2.3 раза.
* **Полноценные возможности ОС:** достаточная поддержка `cgroups`, `namespaces`, `userfaultfd`, `fanotify` и `TUN`, чтобы `systemd` грузил Ubuntu 26.10 до `multi-user.target`, плюс `/dev/fb0`, `evdev`, ALSA, `AF_VSOCK` и zero-copy shared memory.

---

## 🔗 3. Синергия с базой знаний

* **Связка с [Kiri](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/kiri.md) и [ZeroBoot](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/zeroboot.md):** если Kiri и ZeroBoot доказывают, насколько быстрой может быть настоящая Linux-VM под гипервизором, то `unkernel` показывает альтернативную границу — запуск реального ядра Linux 7.x прямо в Wasm-песочнице браузера или Node с нативной скоростью сисколлов и полным `fork`/`overlayfs`.
* **Связка с [Cloudflare Kitesurf](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/kitesurf.md):** ещё один пример радикальной Wasm-компиляции системного стека (там — браузерного движка внутри V8-изолятов, здесь — целого ядра Linux с `JSPI` и runtime-JIT).
