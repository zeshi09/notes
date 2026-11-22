---
title: "OpenComputer (Digger): Self-Hosted open-source альтернатива Devin на базе Slack, Durable Objects и rootless Podman"
repo: "https://github.com/diggerhq/opencomputer"
category: "02_agent_runtimes_and_harnesses"
tags: [opencomputer, digger, coding-agents, devin-alternative, slack, cloudflare-workers, durable-objects, podman, claude-code, codex, opencode, self-hosted, typescript]
stars: "1.5k+"
date: 2026-11-22
---

# 💻 OpenComputer: Self-Hosted альтернатива Devin (Slack + Cloudflare Workers + Rootless Podman)

> **Ссылка на репозиторий:** [https://github.com/diggerhq/opencomputer](https://github.com/diggerhq/opencomputer)  
> **Официальный сайт:** [https://opencomputer.dev](https://opencomputer.dev) · **Документация:** [https://docs.opencomputer.dev](https://docs.opencomputer.dev)  
> **Организация:** Digger (`diggerhq`)  
> **Категория:** `02_agent_runtimes_and_harnesses`  
> **Звёзды GitHub:** 1,470+ ★ (Trendshift #15, 2026-11-22)  
> **Стек:** TypeScript, Cloudflare Workers & Durable Objects, Calvin gateway, Rootless Podman, Claude Code / Codex / OpenCode, Git-backed storage  
> **Лицензия:** Apache-2.0

---

## 🎯 1. В чём суть: облачный Devin со скоростью локального ноутбука

**OpenComputer** — открытая self-hosted альтернатива Devin: вы тегаете `@Computer` в треде Slack с задачей, агент поднимает изолированную сессию на «своём компьютере», команда наблюдает и направляет его прямо в треде, а на выходе открывается Pull Request.

Главный акцент архитектуры — **минимальный оверхед и простая безопасность**: вместо сложного Kubernetes-кластера весь исполняющий стек помещается на одной VM с **outbound-only** доступом в сеть.

---

## 🏗️ 2. Архитектура: Inbound-Zero VM + Durable Objects

```text
Slack Thread (@Computer)
       │ Slack Events
       ▼
Cloudflare Workers + Durable Objects
       ▲
       │ Outbound-only WebSocket (VM сама стучится наружу — входящие порты закрыты!)
       │
┌──────┴──────────────────────────────────────────────────────────────────┐
│ Single Self-Hosted VM (AWS / GCP / Azure)                               │
│                                                                         │
│   Gateway: Calvin (лёгкий мост событий)                                  │
│      ├──► Session 1 (Rootless Podman): Claude Code / Codex / OpenCode   │
│      └──► Session N (Rootless Podman): ...                              │
│             └─ State -> локальный диск VM -> Git-backed store           │
└─────────────────────────────────────────────────────────────────────────┘
```

### Ключевые инженерные решения
1. **Outbound-only модель VM:** серверу с песочницами не нужны открытые входящие порты и публичный ingress — шлюз **Calvin** сам держит исходящее WebSocket-соединение к Cloudflare Workers / Durable Objects.
2. **Изоляция сессий через Rootless Podman:** каждый Slack-тред с задачей получает собственный rootless-контейнер; внутри работают готовые CLI-харнесы (**Claude Code**, **Codex** или **OpenCode** — включая привязку своей подписки ChatGPT/Codex).
3. **Персистентность «диск → Git»:** состояние сессии сначала пишется на локальный диск VM для максимальной скорости, а затем сохраняется в Git-backed хранилище для долговечных сессий.
4. **Измеренная скорость (по бенчмарку авторов):** 4 PR с зелёным CI открылись за **56 с** против **185 с** у Devin (**в 3.3× быстрее**); первый push в среднем за **24 с** против **62 с** у популярных облачных агентов.

---

## 🔗 3. Синергия с базой знаний

* **Связка с [Tencent LoopForge](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/loopforge.md) и [T3 Code](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/t3code.md):** общая идея управления существующими CLI-агентами (Claude Code, Codex, OpenCode), но OpenComputer максимально упрощает self-hosting: Slack-интерфейс + Durable Objects + одна VM с rootless Podman и Calvin.
* **Связка с [Claude Cage](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/claude-cage.md) и [Dormice](file:///home/blackzeshi/Documents/Notes/02_agent_runtimes_and_harnesses/dormice.md):** показательный пример практичной сетевой безопасности (`outbound-only` VM без входящих портов) и долгоживущих агентных сессий с бэкапом состояния в Git.
