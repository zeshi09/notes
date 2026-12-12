---
title: "Microsoft Freehand: Минималистичный агентный харнес «Bitter Lesson» — 200 слов промпта, один bash-тул и самоконтроль контекста (AgentOpt)"
repo: "https://github.com/microsoft/FreeHand"
category: "02_agent_runtimes_and_harnesses"
tags: [freehand, microsoft, agent-harness, bitter-lesson, agentopt, bash-only, context-management, frontier-models, coding-agents, arxiv, python]
stars: "9.1k+"
date: 2026-12-11
---

# 🖐️ Microsoft Freehand: Агентный харнес, отдающий решения самой модели

> **Ссылка на репозиторий:** [https://github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand)  
> **Научная статья:** [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) · **Project Page:** [microsoft.github.io/FreeHand](https://microsoft.github.io/FreeHand/)  
> **Серия:** Microsoft Research **AgentOpt** (`SkillLens`, `SkillOpt`, `Resource2Skill`, `EnvOpt`, `EvalOpt`, `Freehand`)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 9,100+ ★ (#4 Weekly & #5 Monthly 9 декабря 2026)  
> **Стек:** Python 3.10+ (`freehand-ai` на PyPI), CLI + Web UI + опциональный Electron Desktop App, OpenAI / Anthropic / Bedrock / Azure / Vertex / LiteLLM  
> **Лицензия:** MIT

---

## 🎯 1. В чём идея: «Горький урок» (The Bitter Lesson) для агентных харнесов

Мейнстримные харнесы (Claude Code, Codex, Gemini CLI, OpenCode, Pi, DeepSeek Harness) встраивают в себя огромную массу жёстких эвристик ещё до того, как модель увидела задачу: длинные системные промпты с правилами, 20+ преднастроенных инструментов, фиксированные таймауты команд и автоматическую компакцию контекста по жёсткому порогу.

**Тезис Freehand:** для слабых моделей такие пресеты — полезный костыль, но для **frontier-моделей они превращаются в клетку**.  
> **Одно правило Freehand:** *«Дай модели shell, её собственную память и счётчик — и позволь ей решать всё остальное самой».*

| Решение | Обычный харнес (Claude Code / Codex / Pi) | Microsoft Freehand |
| :--- | :--- | :--- |
| **Стратегия (промпт)** | Длинный system prompt с правилами, воркфлоу и напоминаниями | Чисто описательный runtime-промпт на **~200 слов** без правил |
| **Инструменты (execution)** | Десятки предсозданных тулов (read, grep, edit, patch...) | **Один инструмент `bash`**, из которого модель сама собирает нужное |
| **Таймауты и фоновые джобы** | Фиксированные таймауты и интервалы опроса | Модель **сама задаёт таймаут** каждой команды и запускает detached-джобы |
| **Память и контекст** | Авто-компакция по фиксированному порогу токенов | Модель **сама чистит и сжимает свою историю** в рантайме (авто-компакция выключена по умолчанию) |

---

## 📊 2. Результаты бенчмарков и важное ограничение

В экспериментах Microsoft Research на **5 бенчмарках** с тремя семействами моделей против Codex, Claude Code, Gemini CLI, OpenCode, Pi и DeepSeek Harness:
* **С frontier-моделями (GPT-6-astra, Claude Opus 5.5):** Freehand показал **наивысший средний балл (63.2%)**, **самую низкую среднюю стоимость задачи ($3.41)** и **лучшее среднее время выполнения (31.7 мин)** во всех прогонах.
* **С более слабыми/быстрыми моделями (обратный эффект!):** на Terminal-Bench 4 фирменные харнесы обыгрывают Freehand — с GPT-6 Sol (Codex 34.9% vs 29.2%), Claude Sonnet 5.5 (Claude Code 41.6% vs 34.9%) и DeepSeek V4.1 Flash (DeepSeek Harness 28.9% vs 23.8%).

**Главный практический вывод:** Freehand окупается именно на самых сильных reasoning-моделях. Для бюджетных моделей классические харнесы с «подпорками» пока эффективнее.

---

## 🛡️ 3. Безопасность, установка и провайдеры

> [!WARNING]
> **В Freehand нет встроенной песочницы и диалогов подтверждения (approval prompts).** Все команды `bash` выполняются напрямую с правами вашего пользователя. Для недоверенного кода обязательно запускайте Freehand внутри контейнера или ВМ (`docs/container.md`).

* `AGENTS.md` и проектные скиллы загружаются только в явно доверенных папках.
* **Нулевая телеметрия:** Freehand общается только с выбранным провайдером моделей и настроенными MCP-серверами.

### Быстрый старт (macOS / Linux / WSL2)
```bash
# Установка одной командой
curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh

# Или через PyPI (Python 3.10+)
pip install freehand-ai

# Вход (OpenAI, Anthropic, Bedrock, Azure, Vertex или любой OpenAI-compatible шлюз)
freehand login
freehand login anthropic
freehand --provider anthropic
```
Внутри запущенной сессии команда `/model` на лету переключает модель вместе с провайдером. Опциональное desktop-приложение делит сессии и конфиг с терминалом.

---

## 🧭 4. Место в серии Microsoft AgentOpt и синергия с базой знаний

Freehand — часть исследовательской серии **AgentOpt**:
* `SkillLens` (arXiv:2605.23899) и `SkillOpt` (arXiv:2605.23904) — изучение и обучение переиспользуемых скиллов;
* `Resource2Skill` (arXiv:2606.29538) — дистилляция туториалов в исполняемые скиллы;
* `EnvOpt` (arXiv:2611.41901) и `EvalOpt` (arXiv:2612.02431) — генерация сред обучения и эволюция эвалюаторов;
* **`Freehand`** (arXiv:2612.02442) — сам минималистичный харнес.

**Синергия:** сравнить с [Ponytail](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/ponytail.md) (минимализм в коде) и обязательно оборачивать в OS-песочницы уровня [Anthropic Sandbox Runtime (srt)](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/sandbox-runtime.md) или [NVIDIA OpenShell](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/openshell.md) при работе с внешними репо.
