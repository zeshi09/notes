---
title: "Shirudo: Платформа runtime-безопасности Linux на подписанных eBPF-микропатчах (upatches) и TPM-аттестации от OpenAI и Cisco"
repo: "https://github.com/shirudo-dev/shirudo"
category: "05_security_osint_and_guardrails"
tags: [shirudo, ebpf, linux-kernel, security, runtime-security, tpm, attestation, upatches, openai, cisco, containers, agent-security, c]
stars: "2.4k+"
date: 2026-11-27
---

# 🛡️ Shirudo: Платформа безопасности Linux на подписанных eBPF-микропатчах и TPM 2.0

> **Ссылка на репозиторий:** [https://github.com/shirudo-dev/shirudo](https://github.com/shirudo-dev/shirudo)  
> **Документация:** [https://docs.shirudo.dev](https://docs.shirudo.dev) · **Анонсы:** [OpenAI](https://openai.com/index/introducing-shirudo/) · [Cisco / Isovalent](https://isovalent.com/blog/post/cisco-openai-shirudo/)  
> **Категория:** `05_security_osint_and_guardrails`  
> **Звёзды GitHub:** 2,385+ ★ (Trendshift #4, 2026-11-27)  
> **Стек:** C, Linux Kernel (`signed-loader ABI` + патчи shirudo), eBPF, TPM 2.0, OCI Registries, OpenTelemetry, Java Agents  
> **Лицензия:** BSD-2-Clause

---

## 🎯 1. В чём суть: защита рантайма ядра, которую не может отключить даже локальный `root`

Обычные eBPF-агенты безопасности уязвимы к скомпрометированному `root` на машине, а наложение фиксов ядра на edge/серверах требует перезагрузок. **Shirudo** (яп. *シールド* — «щит»), представленный совместно командами **OpenAI** и **Cisco (Isovalent)**, вводит модель **подписанных микропатчей (`upatches`)** и криптографически привязанной загрузки BPF-программ.

После инициализации на старте (`shirudo init` из `initrd`) загрузка любых пользовательских BPF-программ ограничивается **только подписанными загрузчиками**, а состояние системы измеряется в **TPM 2.0**.

---

## 🏗️ 2. Архитектура доставки, верификации и аттестации

```text
[Operator Host]
  Собирает и подписывает upatch (BPF / Java / kernel-obs) ──► Пушит в OCI Registry
                                                                      │
                                                    Pull-доставка     ▼
[Target Machine (Linux + signed-loader kernel + TPM 2.0)]
  1. `shirudo init` в initrd ставит гарды (защищают runtime даже от локального root!)
  2. Ядро проверяет подпись BPF-лоадера по запечатанному `.bpf` keyring
  3. Любое изменение набора upatches продлевает per-boot регистр TPM 2.0
  4. `shirudo attest` ──► TPM-подписанное доказательство (офлайн-проверка оператором)
  5. Телеметрия (`kernel-obs`) ──► OpenTelemetry Collector
```

### Основные сценарии применения
1. **Runtime-наблюдаемость (`kernel-obs`):** отслеживание запуска процессов, сетевой активности и смены привилегий с экспортом в OpenTelemetry.
2. **Живые митигации (Live Mitigations):** блокировка уязвимых путей на хуках ядра через BPF-upatch или на уровне JVM через **подписанные Java-агенты**, проверяемые в userspace перед загрузкой.
3. **Харденинг контейнеров, Kubernetes Pods и LLM-агентов:** компактные, логически изолированные `upatches` удобно читать, генерировать (в том числе агентами) и поддерживать с принудительными политиками на уровне ядра.
4. **Edge и встраиваемые системы:** быстрая доставка подписанных защит на устройства с длинным циклом обновлений без пересборки всей прошивки.

*(Статус: pre-release; для продакшена требуются пропатченное ядро с `signed-loader ABI` и аппаратный TPM 2.0, для тестов есть локальная VM с программным TPM.)*

---

## 🔗 3. Синергия с базой знаний

* **Связка с [NVIDIA OpenShell](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/openshell.md) и [Linux Kernel & Container Hardening](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md):** если OpenShell сфокусирован на формальной верификации политик песочниц и системных вызовов для агентов, то `Shirudo` опускает гарантию целостности на уровень **подписанных eBPF-загрузчиков в ядре + TPM 2.0 аттестации**, защищая сам контрольный слой даже при компрометации `root`.
* **Связка с [TCB & Reference Monitor](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/tcb-agent-security.md):** практическая реализация доверенной базы вычислений (TCB), запечатанной с этапа `initrd` и подтверждаемой офлайн через TPM.
