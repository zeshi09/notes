---
title: "fast-anything: Агентное переписывание «горячих 5%» кода на Rust с автоматическим доказательством эквивалентности"
repo: "https://github.com/EL4CTEO/fast-anything"
category: "02_agent_runtimes_and_harnesses"
tags: [fast-anything, rust, optimization, profiler, coding-agents, claude-code, mcp, pyo3, napi-rs, ffi, verification-gates]
stars: "1.3k+"
date: 2026-11-22
---

# ⚡ fast-anything: Не переписывай всё на Rust — перепиши только горячие 5% под проверкой эквивалентности

> **Ссылка на репозиторий:** [https://github.com/EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)  
> **Пакеты:** `@el4cteo/fast-anything` (npm) · `fast-anything` (crates.io)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 1,297+ ★ (Trendshift #4, 2026-11-22)  
> **Стек:** Rust, PyO3 (Python), `napi-rs` (Node/Bun/Deno/TS), C ABI (`Fiddle`, Java FFM, cgo, PHP FFI, NativeLibrary .NET, C/C++), Claude Code plugin + встроенный MCP-сервер  
> **Лицензия:** MIT

---

## 🎯 1. В чём идея: хирургический Rust вместо многомесячного переписывания

Переписывать приложение целиком на Rust ради скорости — долго, дорого и рискованно, хотя **95% времени работы обычно сидит в паре функций или внешнем цикле**. **fast-anything** автоматизирует цикл точечной оптимизации для coding-агентов (Claude Code, Codex и др.): профилирует приложение на 10 языках, выбирает лучший кандидат (желательно внешний цикл, чтобы минимизировать число переходов через FFI), записывает реальные вызовы, отдаёт переписывание агенту и **не включает Rust-версию, пока математически не докажет её эквивалентность и реальный прирост скорости**.

---

## 🏗️ 2. Цикл работы и жёсткие ворота верификации (*Proof, not vibes*)

```text
1. `scan -- <cmd>`    ──► Профилирует приложение (время × переносимость)
                              │
2. `port [id]`        ──► Записывает до 500 реальных вызовов функции +
                              создаёт 1-функционный Rust-крейт и `TASK.md`
                              │
3. Coding Agent       ──► Портирует функцию (Claude / Codex / любой агент)
                              │
4. `verify`           ──► Release-сборка и строгая проверка на:
                              • 500 реальных записанных вызовах
                              • edge cases (NaN, ±∞, -0.0, 0/±1, non-ASCII,
                                пустые и до 16× увеличенные входы)
                              • shrunk inputs (мини- и случайные срезы)
                              • равенство значений (float ≤ 1e-9) и ошибок
                              • проверка: порт реально БЫСТРЕЕ с учётом FFI!
                              │
5. `enable` / `bench` ──► Атомарная подмена (1 маркированный блок в коде;
                          выключается мгновенно через `FAST_ANYTHING_DISABLE=1`)
```

### Главные инженерные особенности
* **10 языков через 3 типа мостов:** **PyO3** (Python 3.10+), **`napi-rs`** (Node 22+, Bun, Deno 2+) и **единый C ABI + JSON** для Ruby (`Fiddle`), Java 22+ (`FFM API`), Go (`cgo`/`dlopen`), PHP (`FFI`), C/C++ и C# (.NET 8 `NativeLibrary`).
* **Портирование внешнего цикла:** инструмент старается перенести самую внешнюю допустимую петлю, а не мелкую внутреннюю функцию — например, на бенчмарке `fuzzy dedupe` перенос всей петли дал **116×** на Python (4.91s → 42ms) и **20×** на TypeScript (3.11s → 155ms), тогда как перенос одного `levenshtein` давал кратно меньше из-за FFI-оверхеда.
* **Быстрая сборка и нулевой риск:** каждый порт — изолированный однофункционный крейт с общим кэшем `.fast/target`, а `enable`/`disable` меняют ровно один помеченный блок байт-в-байт.

---

## 🚀 3. Быстрый старт и интеграция с агентами

```bash
npm i -g @el4cteo/fast-anything   # или: cargo install fast-anything

# Полный автоматический прогон с агентом
fast-anything go --agent claude -- python app.py

# Подключение MCP-сервера (8 тулов: fast_scan, fast_port, fast_verify, fast_enable, ...)
claude mcp add fast-anything -- fast-anything mcp

# Плагин для Claude Code
/plugin marketplace add EL4CTEO/fast-anything
/plugin install fast-anything@fast-anything
```

---

## 🔗 4. Синергия с базой знаний

* **Связка с [Addy Osmani Agent Skills](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md) и [Landmines](https://github.com/interfere-inc/landmines):** эталон **verification-gated** разработки с агентами — агент не имеет права «на слово» заменить горячий путь, пока `verify` не пройдёт все записанные вызовы, сгенерированные крайние случаи и замер FFI-окупленности.
* **Связка с [Open Code Review](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/open-code-review.md):** пример того же паттерна «детерминированный инженерный харнес + узко сфокусированный AI-воркер на одном `TASK.md`».
