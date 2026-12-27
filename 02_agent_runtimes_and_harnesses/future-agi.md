---
title: "Future AGI: Open-source self-hosted платформа для самосовершенствующихся AI-агентов (Tracing, Evals, Simulations, Epoch, Gateway & Guardrails)"
repo: "https://github.com/future-agi/future-agi"
category: "02_agent_runtimes_and_harnesses"
tags: [future-agi, self-improving-agents, agent-evals, tracing, opentelemetry, simulations, prompt-optimization, ai-gateway, guardrails, mcp, a2a, jev, self-hosted, python, apache-2]
stars: "6.9k+"
date: 2026-12-27
---

# 🔁 Future AGI: Полная open-source инфраструктура самосовершенствующихся AI-агентов

> **Ссылка на репозиторий:** [https://github.com/future-agi/future-agi](https://github.com/future-agi/future-agi)  
> **Сайт / Облако:** [https://futureagi.com](https://futureagi.com) · [Cloud (app.futureagi.com)](https://app.futureagi.com)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 6,891+ ★ (#10 GitHub Trending Daily 27.12.2026, релиз `v1.68.2` от 25 декабря 2026)  
> **Стек:** Python (backend + `fi-instrumentation-otel`), TypeScript / Java / Go / C# (TraceAI SDKs), OpenTelemetry (OTLP `:4318`), Docker Compose  
> **Лицензия:** Apache-2.0

---

## 🎯 1. В чём суть: замкнутый цикл эволюции агента (`v1 → v2`)

Большинство observability-инструментов останавливаются на графиках и логах падений. **Future AGI** собирает в одной self-hosted платформе под Apache-2.0 весь контур, который превращает продакшн-сбои агента в проверенные исправления без регрессий:

```text
[1. Trace & Monitor] ──▶ [2. Evaluate & Label] ──▶ [3. Simulate & Test]
         ▲                                                  │
         └──────────── [5. Protect: Gateway] ◀── [4. Improve: Epoch]
```

---

## 🏗️ 2. Пять этапов контура (+ Build-модуль)

1. **Trace & Monitor:** пошаговый OpenTelemetry-трейсинг вызовов LLM/тулов (`fi-instrumentation-otel`, `@traceai/fi-core`, SDK для Python/TS/Java/Go/C#), группировка по сессиям и пользователям, live & instant evals, дашборды, алерты и **Error Feed**.
2. **Evaluate & Label:** оценки агентов, LLM и кода, поддержка **Jev**, составные (composite) evals, датасеты, эксперименты, ручная разметка (annotations) и запуск evals в CI.
3. **Simulate & Test:** воспроизведение реальных продакшн-ошибок с помощью симулированных пользователей и персон в **текстовых и голосовых** тестовых мирах.
4. **Improve (`Epoch` + Prompt Optimization):** автоматическая генерация и прогон кандидат-фиксов как полноценных прогонов — платформа оставляет победившие варианты и **автоматически отклоняет любое исправление, вызвавшее регрессию хотя бы на одном ранее проходившем кейсе**.
5. **Protect (AI Gateway & Guardrails):** единый API ко множеству моделей, роутинг и фолбэки, guardrails, кэширование, ключи и бюджеты, shadow-эксперименты, а также поддержка **MCP и A2A**.

Дополнительно встроен слой **Build**: управление промптами, Agent Playground, базы знаний, Falcon AI, собственный MCP-сервер и командные воркспейсы.

---

## 🚀 3. Быстрый старт (Self-Hosted через Docker Compose)

Требования: **Docker Compose v2.24+**, от 2 vCPU и 4 GB RAM (~800 MB образы; первичные миграции при первом запуске занимают 10–15 минут).

```bash
git clone https://github.com/future-agi/future-agi.git
cd future-agi
./bin/install
```

После запуска поднимаются:
* **UI:** `http://localhost:3000`
* **API:** `http://localhost:8000`
* **OTEL Collector:** `http://localhost:4318`

Подключение трейсинга из Python-агента:

```bash
pip install -U "fi-instrumentation-otel>=1.5.0" traceai-openai openai
```

---

## 🔗 4. Синергия с базой знаний

* **Связка с [iFixAi](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/ifixai.md) и [NVIDIA SkillEvaluator](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/skill-evaluator.md):** iFixAi и SkillEvaluator фокусируются на точечном аудите и оценке навыков, тогда как Future AGI закрывает полный production-цикл от OTEL-трейсов и симуляций до автооптимизации с анти-регрессионным гейтом (`Epoch`).
* **Связка с [Experiential](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/experiential.md):** схожая идея использования реального трафика для улучшения агентов, но с разными акцентами — Experiential идёт в сторону BYOK-шлюза и дистилляции, Future AGI — в сторону evals/симуляций/оптимизации промптов и MCP/A2A-гейтвея.
* **Связка с [Jev Ultrafast](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/jev-ultrafast.md) и [Harness²](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/harness2.md):** примечательно, что в модуле оценки Future AGI напрямую заявлена поддержка **Jev** (экосистема System-1 / Option-Attention моделей).
