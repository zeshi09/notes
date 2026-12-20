---
title: "Knolo Core (V5 Knowledge Images + V6 KAR): Локальный детерминированный фреймворк обмена верифицируемыми знаниями между AI-агентами без векторных БД"
repo: "https://github.com/HiveForensics-AI/knolo-core"
category: "03_knowledge_graphs_and_ontologies"
tags: [knolo, knowledge-image, kar, evidence-graph, deterministic-retrieval, mcp, provenance, receipts, cbor, sha256, local-first, rust, typescript, apache-2]
stars: "651+"
date: 2026-12-20
---

# 📦 Knolo Core: Портативные верифицируемые Knowledge Images и детерминированный retrieval (KAR)

> **Ссылка на репозиторий:** [https://github.com/HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)  
> **Сайт / Препринт:** [knolo.org](https://knolo.org) · [KAR-1 Preprint (ResearchGate)](https://www.researchgate.net/publication/415581037_KAR-1_Frontier-Constrained_Minimum_Evidence_Retrieval_over_Committed_Knowledge_Images_Deterministic_Support_Opposition_Qualification_Temporal_and_Authority_Frontiers_with_Replayable_Evidence_Certifica)  
> **Организация:** HiveForensics-AI  
> **Категория:** `03_knowledge_graphs_and_ontologies`  
> **Звёзды GitHub:** 651+ ★ *(в трендах GitHub 19 декабря 2026, релиз `v6.2.x`)*  
> **Стек:** TypeScript / JavaScript (`@knolo/core`, `@knolo/cli`, `@knolo/mcp`), Rust (верификатор и KAR V5/KITE), Python (`5.6.0`), детерминированный CBOR + `SHA-256`  
> **Лицензия:** Apache-2.0

---

## 🎯 1. Какую проблему решает Knolo

В классическом RAG знания агента — это непрозрачный индекс в векторной БД: выдача плавает между запусками, доказательства (provenance) теряются сразу после генерации, а передать «снимок знаний» от одного агента другому практически невозможно.

**Knolo** переворачивает модель: **знания упаковываются в переносимый, неизменяемый байтовый файл — Knowledge Image** (по аналогии с Docker-образом или Git-коммитом):
1. Один агент собирает знания в Knowledge Image и фиксирует (pin) его по криптографическому дайджесту (`stateRoot`).
2. Другой агент монтирует этот файл локально (в том числе поверх **MCP** через `@knolo/mcp`), проверяет совпадение дайджеста и делает запросы.
3. Каждый запрос возвращает **детерминированный результат + квитанцию (`receipt`)**, позволяющую воспроизвести, какие именно источники, чанки и утверждения использовались.

> [!NOTE]
> **Честная граница гарантий:** Knolo **не вызывает LLM** и не запускает агентов. Квитанция и статус `SATISFIED` доказывают *целостность образа, происхождение данных и выполнение объявленных правил отбора доказательств*, но не доказывают объективную истинность утверждения.

---

## 🏗️ 2. Ключевые архитектурные слои (V5 + V6 KAR + Cortex)

| Слой | Что делает |
| :--- | :--- |
| **V5 Knowledge Image** | Минимальный верифицируемый бинарный контейнер: двойные суперблоки (восстановление после torn-write), иммутабельные сегменты объектов и событий, запись коммита с корнями (`parent`, `object`, `event`, `view`, `schema`, `policy`, `runtime`), детерминированный CBOR и domain-separated `knolo:<domain>:v1` SHA-256 дайджесты. Fail-closed проверка границ секций, перекрытий и integer overflow. |
| **V6 KAR (Knowledge Applicability Retrieval)** | Альтернатива fuzzy vector search: по объявленному плану извлекает **минимально достаточное множество доказательств** из *Committed Evidence Graph (CEG)* с типизированными границами — **поддержка (`support`), возражение (`opposition`), оговорки (`qualification`), временная применимость (`temporal`) и авторитетность (`authority`)**. Оценка полностью воспроизводима (replayable). |
| **Verifiable Composition (`6.1`) & Cortex (`6.2`)** | Композиция нескольких Knowledge Images с сохранением верифицируемости и `Knolo Cortex` — ограниченный (bounded) evidence retrieval с проверяемой трассой выполнения. |
| **Кросс-языковые Golden Vectors** | TypeScript, Rust и Python разделяют единые золотые тестовые векторы для CBOR, SHA-256 корней, суперблоков и воспроизведения KITE-сертификатов. |

### Чем Knolo отличается от обычного RAG / Vector DB

| Обычный RAG / Vector DB | Knolo Core |
| :--- | :--- |
| Контекст собирается непрозрачно на лету | Смонтированный, инспектируемый Knowledge Image |
| Выдача зависит от скрытых индексов и эмбеддингов | Детерминированные планы (`EQL` / `KAR`), корни и квитанции |
| Привязан к конкретному приложению / БД | Переносимый файл с миграцией (`V1–V4 → V5`) и пиннингом по дайджесту |
| Аудит прикручивается постфактум | Верификация и fail-closed валидация — часть контракта формата |

---

## 🛠️ 3. Экосистема пакетов и CLI

- **Ядро и KAR:** `@knolo/core` (`@knolo/core/kar`, `@knolo/core/kar/authoring`) — `createKarSession`, `evaluateKar`, `verifyKar`, `explainKarResult`, `createKarCoverage`.
- **CLI (`@knolo/cli` v6.2.12):** `knolo ask`, `knolo compose`, `knolo persona`, `knolo kite`, `knolo receipt export|verify|cite`, `knolo outdated`, `knolo research verify`, `knolo exchange relay`.
- **Интеграции с агентами:** `@knolo/mcp` (локальный MCP-сервер с KITE-тулами), `@knolo/ai-sdk`, `@knolo/langchain`, `@knolo/llamaindex`, `@knolo/semantic-ollama`, `@knolo/evidence-gate`.

---

## 🔗 4. Синергия с базой знаний

- Отлично ложится рядом с **[SAG-Wiki](file:///home/blackzeshi/Documents/Notes/03_knowledge_graphs_and_ontologies/sag-wiki.md)** и **[Graphify](file:///home/blackzeshi/Documents/Notes/03_knowledge_graphs_and_ontologies/graphify.md)**: если Graphify строит локальный граф знаний из кода/доков, то Knolo решает задачу **криптографической упаковки, переноса и аудита доказательств** между независимыми агентами без векторных БД.
- Идея детерминированных `receipt` + fail-closed проверки целостности перекликается с **[Pipelock](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/pipelock.md)** (action receipts для сетевого периметра) и планом hash-chained аудита в **[system_one_guard](file:///home/blackzeshi/Code/TS/system_one_guard/docs/IMPROVEMENT_PLAN_v0.4-v0.6.md)**.
