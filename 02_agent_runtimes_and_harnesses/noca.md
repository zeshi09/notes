---
title: "NVIDIA NOCA (Open Computer Agent): Изолированный Computer-Use агент на OpenShell с пятью инженерными контролями безопасности"
repo: "https://github.com/NVIDIA/NOCA"
category: "02_agent_runtimes_and_harnesses"
tags: [noca, nvidia, computer-use, cua, openshell, sandboxing, pydantic-ai, multipass, mcp, security-controls, hitl, osworld, go, python, apache-2]
stars: "537+"
date: 2026-12-19
---

# 🛡️ NVIDIA NOCA (Open Computer Agent): Безопасный Computer-Use на базе OpenShell

> **Ссылка на репозиторий:** [https://github.com/NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)  
> **Документация / Блог / Paper:** [Docs](https://docs.nvidia.com/noca/docs/overview) · [Five Controls Blog](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope) · [Whitepaper PDF](https://github.com/NVIDIA/NOCA/blob/main/whitepaper/noca-whitepaper-preview.pdf)  
> **Организация:** NVIDIA Research / NVIDIA Labs  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 537+ ★ (релиз и белый доклад — декабрь 2026)  
> **Стек:** Go (оркестратор-CLI, VM/sandbox lifecycle, model router), Python + Pydantic AI (агент `ghcr.io/nvidia/noca`), [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) (песочница), Multipass / SSH (целевые VM), HTTPS-контроллеры экрана/браузера/терминала  
> **Лицензия:** Apache-2.0

---

## 🎯 1. Что такое NOCA и зачем NVIDIA его сделала

**NOCA (NVIDIA Open Computer Agent)** — это открытый исследовательский тулкит и CLI для запуска **computer-use агентов** поверх десктопных приложений, браузеров и терминалов на **изолированных целевых машинах** (например, 8 параллельных VM и 8 задач из одного терминала).

Главный тезис NVIDIA: просить модель «вести себя аккуратно» в промпте бесполезно при косвенных инъекциях, галлюцинациях или гонках интерфейса — **границы безопасности должны жить в софт-харнесе снаружи модели**.

---

## 🏗️ 2. Архитектура (3 физически разделённых контура)

В отличие от большинства CUA-агентов, которые запускаются прямо на хосте пользователя с его SSH-ключами и `.env`, NOCA жёстко разносит три роли:

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         ХОСТ ОПЕРАТОРА                               │
│  NOCA CLI (Go): управляет VM/песочницами, держит API-ключи и OAuth   │
│  в локальном роутере (Model Router), принимает HITL-подтверждения    │
└───────────────┬──────────────────────────────────────┬───────────────┘
                │ (1) HTTPS model proxy                │ (2) Lifecycle / SSH
                ▼ (креды НЕ попадают в sandbox)        ▼
┌──────────────────────────────┐        ┌──────────────────────────────┐
│   NVIDIA OpenShell Sandbox   │ HTTPS  │    Изолированная Target VM   │
│  Python Agent (Pydantic AI)  │───────▶│  (Multipass или SSH-хост)    │
│  Planner → Executor → Assessor        │  Сервисы: Screen / Browser / │
│  + MCP + Lite mode           │        │  Terminal + noVNC дашборд    │
└──────────────────────────────┘        └──────────────────────────────┘
```

1. **CLI (Go):** поднимает целевую VM (Multipass или произвольную машину по SSH), ставит на неё HTTPS-сервисы управления, запускает подписанный контейнер агента (`ghcr.io/nvidia/noca`) внутри **OpenShell** и держит все секреты провайдеров/MCP на хосте.
2. **Agent (Python / Pydantic AI):** разделён на три роли:
   - **Planner** — строит шаги (можно назначить сильную OpenAI-compatible модель);
   - **Executor** — работает с инструментами экрана, браузера, терминала и MCP (можно назначить быструю/локальную модель);
   - **Assessor** — проверяет фактический результат по собранным артефактам (использует конфигурацию Planner).
   - Есть **Lite mode** — прямое управление контроллерами VM без LLM (для детерминированных тестов/скриптов) и встроенная компакция контекста.
3. **VM Services:** отдельные HTTPS-демоны на целевой машине (экран, браузер, терминал) + встроенный noVNC-дашборд для наблюдения.

---

## 🔒 3. Пять инженерных контролей безопасности NVIDIA

В сопровождающей статье *«Five controls help keep computer-use agents within scope»* NVIDIA формулирует 5 паттернов, которые стоит забирать в любой агентский харнес:

1. **Separation of Authority (Разделение полномочий):** агент живёт в `OpenShell`, целевая ОС — отдельная VM, а ключи LLM/MCP остаются в хост-роутере. Даже полностью скомпрометированный агент не видит кредов провайдера и хостовой файловой системы.
2. **Observation-Bound Actions (Привязка действия к наблюдению):** перед исполнением GUI-действия харнес проверяет, что состояние экрана/UI не успело неожиданно измениться. Закрывает TOCTOU-гонки (когда за секунду до клика всплывает диалог подтверждения или другое окно).
3. **Reconciliation Instead of Replay (Сверка вместо слепого повтора):** при таймауте или сетевом сбое система сверяет фактическое состояние цели, а не повторяет команду вслепую — предотвращает двойное выполнение неидемпотентных действий.
4. **Exact-Call Approvals (Одобрение точного вызова):** HITL-подтверждение привязывается к конкретным параметрам конкретного вызова, без «широких» оверрайдов на всё подряд.
5. **Evidence-Gated Completion (Завершение только по доказательствам):** агент не может просто объявить задачу решённой — `Assessor` требует трассируемых артефактов/наблюдений из журнала событий и состояния VM.

---

## 🧪 4. Реальные сценарии и бенчмарки

В репозитории и датасете `OSWorld-NOCA-Traces` (OSWorld 2.1) приведены воспроизводимые демо сложного multi-app computer-use:
- Цветокоррекция фото по референсной паре (GUI + проверка результата через терминал — 25 шагов, score `1.0`).
- Поиск геолокации уличного фото через сопоставление вывесок в Google Street View.
- Бронирование сложного ж/д маршрута на двоих с ограничениями по датам, пересадкам и бюджету.
- Воспроизведение 3D-детали в **SolveSpace** по референсному видео CAD-сессии.
- Правка PCB-схемы и разводка дорожек в **KiCad** + разбор комментариев соавторов в **Overleaf**.

---

## 🔗 5. Синергия с базой знаний и личными проектами

- **Сравнение с [DeskDive](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/deskdive.md) и [AnyDive](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/anydive.md):**
  - `DeskDive` / `AnyDive` — это быстрые интерактивные ассистенты для повседневного десктопа (голос, хоткеи, управление своей машиной).
  - `NOCA` — тяжёлый **security-first research/production харнес** для автономных многошаговых задач в изолированных VM с раздельными моделями Planner/Executor и полным аудитом траекторий.
- **Связка с [OpenShell](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/openshell.md) и [system_one_guard](file:///home/blackzeshi/Code/TS/system_one_guard):**
  - `Exact-Call Approvals` в NOCA — ровно тот же принцип, что `Allow exact action for this session` в `system_one_guard v0.3`.
  - Паттерны **Observation-Bound Actions** и **Reconciliation Instead of Replay** — отличные ориентиры для дальнейшего развития guardrails в GUI и MCP-автоматизации.
