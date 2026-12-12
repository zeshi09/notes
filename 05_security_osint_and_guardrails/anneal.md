---
title: "Google Anneal: Формальная верификация Rust-программ (включая unsafe Rust) в Lean 4 с минимальной TCB и проверяемыми квитанциями"
repo: "https://github.com/google/anneal"
category: "05_security_osint_and_guardrails"
tags: [anneal, google, rust, lean4, formal-verification, unsafe-rust, tcb, mir, miri, minirust, security, agent-skills]
stars: "2.3k+"
date: 2026-12-11
---

# 🛡️ Google Anneal: Формальная верификация Rust (включая `unsafe`) в Lean 4

> **Ссылка на репозиторий:** [https://github.com/google/anneal](https://github.com/google/anneal)  
> **Разработчик:** Google  
> **Категория:** `05_security_osint_and_guardrails`  
> **Звёзды GitHub:** 2,250+ ★ (#2 Daily 9 декабря 2026, +1,644 ★ за сутки)  
> **Стек:** Lean 4, Rust (`rustc` MIR), `cargo-anneal`, `lean-miri`, `MiniRust`, Linux sandboxing (`bwrap` / Landlock+seccomp), внешние ядра (`nanoda`, `con-ron`)  
> **Статус:** Alpha (активная разработка; полезный оракул поиска багов и прототипирования доказательств)

---

## 🎯 1. В чём проблема: почему `safe Rust` недостаточно для `unsafe`-кода

Главный афоризм Rust — *«если скомпилировалось, значит работает»* — опирается на систему типов, гарантирующую memory safety для **любых** значений, переданных в безопасную функцию (например, `usize::strict_div` обязан корректно обработать `rhs == 0`, даже если это паника).

В `unsafe Rust` это правило ломается: система типов не умеет выражать контракты вида *«пара `usize`, где `rhs != 0` и `self % rhs == 0`»* (как в `usize::unchecked_div_exact`). Такие значения проходят проверку типов, компилируются и вызывают **Undefined Behavior (UB)** в рантайме.

**Цель Google Anneal** — сделать контракты `unsafe`-кода и свойства функциональной корректности машинно-проверяемыми наравне с системой типов:

| Критерий | Обычный Rust | Google Anneal |
| :--- | :--- | :--- |
| **Команда** | `cargo check` | `cargo anneal verify` |
| **Поверхность контракта** | Типы Rust | Типы Rust + формальные спецификации (Lean 4) |
| **Гарантия** | Safe-код безопасен по памяти | Верифицированный код свободен от UB и соблюдает спецификацию |
| **Граница доверия** | `unsafe`-код не проверяется | Только код вне Rust Abstract Machine (FFI, inline asm) аксиоматизируется |
| **Что ревьюит человек** | Все `unsafe`-блоки и их инварианты | Только спецификации + TCB audit log |

---

## 🏗️ 2. Архитектура доверия: Разделение поиска и проверки доказательства

Anneal следует фундаментальному принципу **Trusted Computing Base (TCB)**: поиск доказательства может выполнять любой недоверенный код (тактики, библиотеки и даже **AI-агенты**), но проверяет его крошечное ядро Lean 4 из первых принципов. Враждебное или ошибочное доказательство может лишь провалить проверку, но не способно «протащить» ложную теорему.

```mermaid
flowchart TD
    subgraph Untrusted["Недоверенная зона (люди, тактики, AI-агенты)"]
        RustCode["Исходный код Rust (safe + unsafe)"]
        Spec["Спецификация поведения"]
        Proof["Доказательство в Lean 4"]
    end

    subgraph TCB["Минимальная TCB (trusted/) + OS Sandbox (bwrap / Landlock+seccomp)"]
        MIR["1. Compiler-to-MIR Capture<br/>Захват MIR rustc + флагов компиляции"]
        Audit["2. Boundary & Spec Auditing<br/>Default-deny pre-flight (защита от макросов/override)"]
        Semantics["3. Mechanized Rust MIR Semantics<br/>Формальная семантика MIR в Lean 4"]
        Kernel["Ядро Lean 4 (+ replay в nanoda / con-ron)"]
    end

    subgraph Authorities["Привязка к эталонам (Blocking CI)"]
        Refinement["Refinement-доказательства против lean-miri и MiniRust"]
        DiffFuzz["Differential Testing / Fuzzing: rustc (-O0/-O2) vs Miri vs Anneal"]
        RedTeam["Непрерывный агентный Red-Teaming мутациями trusted/"]
    end

    RustCode --> MIR --> Semantics
    Spec & Proof --> Audit --> Kernel
    Semantics --> Kernel
    Kernel --> Receipt["Аудируемая квитанция (Receipt):<br/>Proven / Assumed / Failed"]
    Authorities -.->|Гарантия корректности модели| Semantics
```

### Четыре компонента TCB (`trusted/`)
1. **Compiler-to-MIR Capture:** точный захват Mid-level Intermediate Representation (`rustc` MIR), флагов сборки и layout целевой платформы.
2. **Boundary & Specification Auditing:** строгая защита от обхода ядра Lean 4 через хитрые макросы, элабораторы или подмену неймспейсов (`default-deny` pre-flight проверки + изоляция элаборации в `bwrap` / Landlock+seccomp).
3. **Orchestration & Receipt Integrity:** связывает исходники, конфиг компилятора, спеки и вердикт в единую проверяемую квитанцию (`receipt`).
4. **Mechanized Rust MIR Semantics:** формальная модель семантики MIR в Lean 4, подкреплённая:
   * **доказательствами уточнения (refinement proofs)** против эталонов `lean-miri` и `MiniRust` (для скалярного Profile v1; расширение на Profile v2 со срезами и сырыми указателями в активной работе);
   * **дифференциальным фаззингом** против реальных `rustc` (`-O0`/`-O2`) и `Miri` (Tree Borrows);
   * **агентным Red-Teaming** с мутацией правил внутри `trusted/` (гарантия режима *fail-closed*).

---

## 🤖 3. Интеграция с кодинг-агентами (`SKILL.md`)

Anneal поставляется со встроенным агентным скиллом, позволяющим LLM-агентам писать спецификации и доказательства в Lean 4 и прогонять их через `cargo anneal verify`:

```bash
# Вывести встроенный SKILL.md без полной установки тулчейна
cargo anneal skill
cargo anneal skill list

# Установка скилла через gh skill с пиннингом ревизии
gh skill install google/anneal \
  trusted/cargo-anneal/skills/cargo-anneal/SKILL.md \
  --agent codex --scope project --pin "${ANNEAL_REV:?set the source revision}"
```

---

## 💡 4. Главные инженерные выводы

1. **Идеальная пара для AI-кодинга системного кода:** LLM отлично ищут доказательства в Lean 4, но могут галлюцинировать. Минимальная TCB + независимый kernel replay (`nanoda`, `con-ron`) превращают агента из ненадёжного генератора в проверяемого поставщика доказательств.
2. **Образец инженерии TCB:** Репозиторий ценен сам по себе как эталон построения защищённых верификаторов: изоляция границ Cargo-крейтов (`anneal-audit`), OS-песочница на фазе элаборации и непрерывный мутационный red-teaming.
3. **Связь с базой знаний:** Прямо дополняет [TCB & Reference Monitor](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/tcb-agent-security.md) и [NVIDIA OpenShell](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/openshell.md) в части формальной верификации критического кода.
