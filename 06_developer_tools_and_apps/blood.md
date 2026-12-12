---
title: "Blood (Anomaly Co.): Безопасный системный язык программирования с нулевым unsafe, типизированными эффектами и self-hosting компилятором"
repo: "https://github.com/anomalyco/blood"
category: "06_developer_tools_and_apps"
tags: [blood, anomalyco, systems-programming, programming-language, zero-unsafe, typed-effects, ownership, value-semantics, compiler, cli-tools]
stars: "750+"
date: 2026-12-13
---

# 🩸 Blood: Системный язык программирования с нулевым `unsafe` от Anomaly Co.

> **Ссылка на репозиторий:** [https://github.com/anomalyco/blood](https://github.com/anomalyco/blood)  
> **Официальный сайт и бенчмарки:** [https://blood-lang.org](https://blood-lang.org)  
> **Разработчик:** Anomaly Co. (создатели локального голосового редактора [Hex](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/hex.md) и GPU UI-фреймворка [Rune](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/rune.md))  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 750+ ★ (#18 Daily 12 декабря 2026, +653 ★ за сутки)  
> **Лицензия:** MIT

---

## 🎯 1. В чём прорыв: системная скорость без `unsafe` и без сборщика мусора

Даже в Rust системные библиотеки, парсеры, SIMD-поисковики и CLI-утилиты регулярно прибегают к блокам `unsafe` ради скорости. **Blood** ставит более радикальную цель — доказать, что компилятор, стандартная библиотека и сверхбыстрые нативные утилиты могут быть написаны целиком в **безопасном языке с нулевым `unsafe`**.

### Четыре архитектурных столпа Blood
1. **Zero `unsafe`:** ни одного `unsafe`-блока во всём стеке — включая сам self-hosting компилятор, стандартную библиотеку и боевые системные утилиты.
2. **Типизированные эффекты и capabilities (`needs` / `fails`):** каждая функция явно объявляет в сигнатуре, какие системные сервисы ей требуются (`Fs`, `Net`, `Tasks`, `Arena`) и какими ошибками она может завершиться — жёсткий контроль побочных эффектов на этапе компиляции.
3. **Value semantics & lexical ownership:** нативные бинарники с предсказуемым потреблением памяти и без сборщика мусора (GC).
4. **Инкрементальный definition-addressed компилятор:** программа хранится в едином хранилище по определениям (а не файлам целиком), поэтому проверка типов, верификация владения и затронутые тесты пересчитываются за **миллисекунды**.

---

## ⚡ 2. Пять живых zero-`unsafe` CLI-утилит (бенчмарки против Rust/C)

Пока команда финализирует публикацию исходников компилятора и stdlib, уже доступны 5 нативных drop-in замен популярных утилит (macOS, Linux, Windows), написанных целиком на безопасном Blood:

| Утилита | Замена для | Заявленный бенчмарк | Установка |
| :--- | :--- | :--- | :--- |
| **`bgrep`** | `rg` / `grep` | Быстрее `ripgrep` на multi-core поиске + встроенная декомпрессия `-z` на чистом Blood | `curl -fsSL https://blood-lang.org/install-bgrep.sh \| sh` |
| **`bfd`** | `fd` | **1.88× быстрее** `fd`, **3.58× меньше RAM** | `curl -fsSL https://blood-lang.org/install-bfd.sh \| sh` |
| **`bdu`** | `du` / `dua` / `dust` | **1.12× быстрее** `dua`, **12.6× меньше RAM** чем `dust` | `curl -fsSL https://blood-lang.org/install-bdu.sh \| sh` |
| **`bjq`** | `jq` / `jaq` | **7.28× быстрее** `jaq` (**14.96×** на NDJSON) | `curl -fsSL https://blood-lang.org/install-bjq.sh \| sh` |
| **`bawk`** | `gawk` / `mawk` | **3.04× быстрее** ближайшего конкурента | `curl -fsSL https://blood-lang.org/install-bawk.sh \| sh` |

Установка всего набора разом через Homebrew (macOS arm64 и Linux):
```bash
brew install anomalyco/tap/blood-tools
```

---

## 💡 3. Главные инженерные выводы

1. **Эффекты и capabilities (`needs` / `fails`) — мощный тренд безопасности:** явное объявление `Fs`/`Net`/`Arena` в сигнатуре функции делает supply-chain атаки и скрытые побочные эффекты невозможными на уровне системы типов.
2. **Definition-addressed компиляция:** миллисекундные инкрементальные проверки критически важны не только для людей, но и для циклов обратной связи AI-кодинг агентов.
3. **Связь с базой знаний:** интересно сравнивать с [Google Anneal](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/anneal.md) — если Google идёт путём формальной верификации `unsafe Rust` в Lean 4, то Anomaly Co. пытается вообще убрать `unsafe` из системного языка.
