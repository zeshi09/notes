# 🧭 База знаний и заметок по AI-инженерии, агентам и софту

> **Каталог заметок по передовым GitHub репозиториям и архитектурным паттернам.**
> Структура организована по тематическим категориям с поддержкой YAML Frontmatter тегирования (совместимо с Obsidian, Logseq, VS Code).

🎯 **Главный стратегический документ:** [🚀 Capstone Roadmap: Превращение базы знаний в автономную исследовательскую лабораторию](00_strategy_and_roadmaps/capstone-engineering-roadmap.md)
🛡️ **Архитектурный стандарт безопасности агентов:** [🛡️ TCB & Reference Monitor: Полное руководство](05_security_osint_and_guardrails/tcb-agent-security.md)
🔀 **Архитектура шлюзов и брокеров тулов:** [🔀 Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)

---

## 📂 Тематические категории

### 🚀 00. Стратегия, дорожные карты и Capstone-проекты
*Сквозные роадмапы превращения базы знаний в практическую инженерную экспертизу, сборник практических руководств и архитектур AI-инженерии (ai-engineering-hub), фундаментальные упражнения DevOps/SRE/K8s/Linux (devops-exercises), исчерпывающие конспекты канонического системного дизайна (System Design Notes по книгам Алекса Сю), сборники технических интервью (AI Engineering Interviews), системные руководства по непрерывному обучению в эпоху AI (Up Хань Сянькая) и работающие продукты.*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[AI Engineering Hub: Всеобъемлющая база знаний и практических архитектур RAG, агентов и MCP](00_strategy_and_roadmaps/ai-engineering-hub.md)** | [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) | `39.7k+` | `#ai-engineering` `#rag` `#graphrag` `#multi-agent` `#mcp` `#prompt-engineering` `#llms` `#evaluation` `#python` `#jupyter` |
| 📄 **[AI Engineering Interviews: Всеобъемлющий сборник вопросов и системного дизайна для AI-инженеров](00_strategy_and_roadmaps/ai-engineering-interviews.md)** | [pallavi-shekhar/ai-engineering-interview-questions-company-wise](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise) | `940+` | `#ai-engineering` `#interview-prep` `#system-design` `#llm-infra` `#vllm` `#rag` `#career-roadmap` `#curated-list` |
| 📄 **[Capstone Roadmap: Как превратить базу знаний в персональную исследовательскую лабораторию](00_strategy_and_roadmaps/capstone-engineering-roadmap.md)** | [knowledge-base/strategy](local://knowledge-base/strategy) | `Master-Plan` | `#learning-roadmap` `#capstone-project` `#ai-engineering` `#autonomous-research` `#strategy` `#system-architecture` |
| 📄 **[DevOps Exercises: Крупнейшая база 2600+ практических задач, вопросов и сценариев по Linux, SRE и Cloud Engineering](00_strategy_and_roadmaps/devops-exercises.md)** | [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) | `86.2k+` | `#devops-exercises` `#devops` `#sre` `#linux` `#kubernetes` `#terraform` `#aws` `#docker` `#prometheus` `#python` `#interview-prep` |
| 📄 **[System Design Notes: Полный конспект и архитектурный справочник бестселлера Алекса Сю (Vol 1 & Vol 2)](00_strategy_and_roadmaps/system-design-notes.md)** | [liquidslr/system-design-notes](https://github.com/liquidslr/system-design-notes) | `24.0k+` | `#system-design` `#distributed-systems` `#architecture` `#scalability` `#bytebytego` `#alex-xu` `#faang-interview` `#database-sharding` `#high-availability` |
| 📄 **[Up (人生进阶指南): Системное руководство по непрерывному обучению, созданию продуктов и карьере в эпоху AI](00_strategy_and_roadmaps/up.md)** | [byoungd/up](https://github.com/byoungd/up) | `67.0k+` | `#up` `#career-roadmap` `#lifelong-learning` `#ai-engineering` `#systems-thinking` `#personal-growth` `#evidence-based` `#problem-solving` |
| 📄 **[AI Agents for Beginners (Microsoft): Открытый 18-урочный практический курс по созданию AI-агентов](00_strategy_and_roadmaps/ai-agents-for-beginners.md)** | [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | `80.3k+` | `#ai-agents` `#microsoft` `#learning-roadmap` `#autogen` `#semantic-kernel` `#microsoft-agent-framework` `#agentic-rag` `#mcp` `#a2a` `#context-engineering` `#agent-memory` `#computer-use` `#python` `#jupyter` |

### 🧠 01. Архитектура LLM и обучение моделей с нуля
*Стриминговый MoE-инференс с SSD и Latent-MoE 145B на одной GPU (Edge0), абляция произвольного ранга (ARA) и хирургия весов без дообучения (Heretic), 30 фундаментальных статей Ильи Суцкевера за 30 дней с реализациями на CPU и теорией информации (30u30), компиляция императивного JS в точные дифференцируемые нейросети Чэн Лоу (Handwired), трансформеры с нуля, модели рассуждения (DeepSeek-R1/GRPO), контрастивные модели действий System-1 (CLM), системный дизайн AI-инфраструктуры (AI Infra Book Ли Боцзе), ультралегкие LLM (MiniMind), мультиязычные неавторегрессионные движки решений (Laya), фундаментальные курсы (Dive into LLMs), полностековые роадмапы (LLM Master), локальный System-1 Option-Attention (OpenJev, Kev) и сквозная AI-инженерия.*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[30u30: 30 фундаментальных статей Ильи Суцкевера за 30 дней — практический роадмап от теории информации до RLHF](01_llm_architecture_and_training/30u30.md)** | [Ojhaharsh/30u30](https://github.com/Ojhaharsh/30u30) | `800+` | `#30u30` `#ilya-sutskever` `#deep-learning` `#transformers` `#kolmogorov-complexity` `#mdl` `#information-theory` `#scaling-laws` `#ppo` `#rlhf` `#from-scratch` `#python` `#roadmap` |
| 📄 **[LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md)** | [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | `47.5k+` | `#llm` `#pytorch` `#transformers` `#from-scratch` `#education` `#deep-learning` |
| 📄 **[AI Engineering from Scratch (Рохит Гумаре: 511 уроков, 20 фаз)](01_llm_architecture_and_training/ai-engineering-from-scratch.md)** | [blackzeshi/Git/ai-engineering-from-scratch](https://github.com/blackzeshi/Git/ai-engineering-from-scratch) | `57.2k+` | `#ai-engineering` `#roadmap` `#mcp` `#vllm` `#grpo` `#rag` `#agent-orchestration` |
| 📄 **[AI Infra Book: Количественный анализ и системный дизайн AI-инфраструктуры (Ли Боцзе / Bojie Li)](01_llm_architecture_and_training/ai-infra-book.md)** | [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | `2.2k+` | `#ai-infra-book` `#ai-infrastructure` `#system-design` `#hardware-constraints` `#kv-cache` `#roofline-model` `#distributed-inference` `#distributed-training` `#rdma` `#vllm` `#bojie-li` `#open-source-book` |
| 📄 **[chonk.cpp: CUDA-расширения к llama.cpp с VRAM-кэшем MoE-экспертов и перекрытием PCIe (108+ tok/s на 95B модели на одной RTX 3090)](01_llm_architecture_and_training/chonk-cpp.md)** | [V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp) | `276+` | `#chonk-cpp` `#llama-cpp` `#moe` `#cuda` `#vram-cache` `#pcie-overlap` `#speculative-decoding` `#mtp-2` `#local-llm` `#qwen4` `#nemochonk` `#inference` `#mit` |
| 📄 **[CLM: Фреймворк контрастивного обучения языковых моделей и оптимизации семантических представлений](01_llm_architecture_and_training/clm.md)** | [Contrastive-LM/CLM](https://github.com/Contrastive-LM/CLM) | `1.1k+` | `#clm` `#contrastive-learning` `#embeddings` `#infonce` `#representation-learning` `#rag` `#semantic-search` `#python` `#pytorch` |
| 📄 **[Dive into LLMs (动手学大模型): Практический курс инженерии больших языковых моделей](01_llm_architecture_and_training/dive-into-llms.md)** | [Lordog/dive-into-llms](https://github.com/Lordog/dive-into-llms) | `51.3k+` | `#llm` `#transformers` `#pretraining` `#sft` `#lora` `#rlhf` `#dpo` `#quantization` `#vllm` `#deep-learning` `#jupyter` |
| 📄 **[Edge0: Open-Source фреймворк стримингового MoE-инференса — 35B в 2.5 GB RAM и 145B Latent-MoE на одной GPU](01_llm_architecture_and_training/edge0.md)** | [Edge0-AI/Edge0](https://github.com/Edge0-AI/Edge0) | `10.2k+` | `#edge0` `#moe` `#streaming-inference` `#ssd-offload` `#latent-moe` `#router-prediction` `#ggml` `#strata` `#on-device-ai` `#cuda` `#metal` |
| 📄 **[Handwired: Компиляция императивного JavaScript в точные дифференцируемые нейросети через ReGLU и матричное умножение](01_llm_architecture_and_training/handwired.md)** | [chenglou/handwired](https://github.com/chenglou/handwired) | `1.4k+` | `#handwired` `#cheng-lou` `#differentiable-programming` `#neural-networks` `#reglu` `#matmul` `#webgpu` `#fp32` `#machine-learning` `#typescript` |
| 📄 **[Heretic: Модификация LLM без дообучения — снятие цензуры, подавление слопа и абляция произвольного ранга (ARA)](01_llm_architecture_and_training/heretic.md)** | [p-e-w/heretic](https://github.com/p-e-w/heretic) | `38.6k+` | `#heretic` `#llm` `#abliteration` `#arbitrary-rank-ablation` `#ara` `#weight-surgery` `#anti-slop` `#sycophancy` `#uncensoring` `#safetensors` `#python` |
| 📄 **[Kev: Компактная System-1 модель Option-Attention на базе Qwen2.5-0.5B для обучения и запуска на MacBook](01_llm_architecture_and_training/kev.md)** | [jaredpalmer/kev](https://github.com/jaredpalmer/kev) | `2.9k+` | `#kev` `#jaredpalmer` `#option-attention` `#system-1-models` `#qwen` `#local-training` `#macbook` `#apple-silicon` `#mlx` `#pytorch` `#python` |
| 📄 **[Laya: Неавторегрессионный мультиязычный System-1 движок типизированных решений (100+ языков за 33 мс)](01_llm_architecture_and_training/laya.md)** | [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | `13.6k+` | `#laya` `#system-1-models` `#non-autoregressive` `#typed-decisions` `#rlcd` `#multilingual-ai` `#option-attention` `#direct-logits` `#inference-optimization` `#python` |
| 📄 **[LLM-Master: Полностековая инженерная дорожная карта и учебник по LLM, RAG и Agent](01_llm_architecture_and_training/llm-master.md)** | [youngyangyang04/llm-master](https://github.com/youngyangyang04/llm-master) | `400+` | `#llm-master` `#llm-roadmap` `#prompt-engineering` `#rag` `#ai-agents` `#mcp` `#fine-tuning` `#vllm` `#transformers` `#interview-prep` `#system-design` |
| 📄 **[Magnitude: Open-Source инференс-движок на Rust с иерархическим распределением MoE-моделей по GPU, RAM и NVMe SSD](01_llm_architecture_and_training/magnitude.md)** | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | `14.3k+` | `#magnitude` `#rust` `#llm-inference` `#moe` `#offloading` `#gpu-ram-ssd` `#kv-cache` `#prefix-cache` `#local-llm` `#coding-agents` `#apache-2` |
| 📄 **[MiniMind: Обучение собственной LLM (64M) с нуля за 2 часа](01_llm_architecture_and_training/minimind.md)** | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | `56.7k+` | `#llm` `#pretraining` `#sft` `#lora` `#dpo` `#lightweight-models` `#pytorch` |
| 📄 **[OpenJev: Локальные System-1 модели для мгновенного принятия решений без генерации токенов](01_llm_architecture_and_training/openjev.md)** | [TheoLeeCJ/openjev](https://github.com/TheoLeeCJ/openjev) | `460+` | `#openjev` `#option-attention` `#system-1-models` `#decision-making` `#direct-logits` `#local-llm` `#qwen` `#inference-optimization` `#python` `#pytorch` |
| 📄 **[Reasoning from Scratch (Себастьян Рашка: DeepSeek-R1, GRPO, RLVR)](01_llm_architecture_and_training/reasoning-from-scratch.md)** | [rasbt/reasoning-from-scratch](https://github.com/rasbt/reasoning-from-scratch) | `18.2k+` | `#reasoning` `#deepseek-r1` `#grpo` `#rlvr` `#reinforcement-learning` `#inference-scaling` |
| 📄 **[llm.asm: Инференс Qwen3-0.6B (14.7 KB), bare-metal ОС (24 KB) и обучение Mini-GPT целиком на чистом x86-64 NASM](01_llm_architecture_and_training/llm-asm.md)** | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | `2.0k+` | `#llm-asm` `#assembly` `#nasm` `#qwen3` `#llama-cpp-benchmark` `#avx2` `#bare-metal` `#from-scratch` `#inference-optimization` `#training` `#tui` |

### 🤖 02. Агентные рантаймы, харнесы и оркестрация
*Локальный персональный агент с браузерной песочницей и серверным Trust Check (n8n Nod), эталонные наборы агентных скиллов с evals и анти-рационализацией (Modern Web Guidance Chrome/MDN, Addy Osmani Agent Skills, Jane Street socratic-tutor), изолированная VM-клетка для Claude с fail-closed прокси и мобильным пультом (Claude Cage), суперагент DeepSeek с итеративным планированием и инструментами (dsh-superagent), автономная когнитивная память агентов слон-золотая рыбка от Google (elephant-goldfish-model), минималистичный терминальный AI-кодинг на TypeScript (t3code), песочницы агентов Sandstorm, агентный ревьюер коммитов и PR (hallmark), интеллектуальный мультиагентный репетитор (deeptutor), TDD и Clean Architecture агентный режим Uncle Bob (ub-mode), единый центр управления и human-in-the-loop оркестрации кодинг-агентов (HumanLayer), OpenRouter для инструментов агентов и динамический роутинг 2000+ API (Monid), распределенный рой автономных агентов и детерминированные конвейеры Swarmflow (JiuwenSwarm), рекурсивный харнес автономных агентов для открытого мира от Google Research (Harness²), антидетект-автоматизация браузера по протоколу MCP с обходом Cloudflare (Stealth Browser MCP), официальный стек корпоративных ролевых плагинов Anthropic (Claude Plugins Official, Claude Knowledge Work Plugins), нативная изоляция рабочих сред (CCBaga), универсальный локальный AI-шлюз и роутер квот (Magpie), декларативные OCI-рантаймы Docker Engineering (Docker Agent), анти-оверинжиниринг (Ponytail), дизайн-системы и верстка AI-агентов (Impeccable), визуальные HTML-ответы (Answer Me with HTML) и автономные рантаймы.*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[Addy Osmani Agent Skills: 25 инженерных скиллов полного SDLC-цикла с анти-рационализацией и верификацией](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md)** | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `116.6k+` | `#agent-skills` `#addy-osmani` `#sdlc` `#anti-rationalization` `#verification-gates` `#tdd` `#code-review` `#claude-code` `#antigravity` `#codex` `#cursor` |
| 📄 **[Agent Desktop: Детерминированное управление десктопом (Computer Use) для AI-агентов через дерево доступности ОС на Rust](02_agent_runtimes_and_harnesses/agent-desktop.md)** | [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | `12.0k+` | `#agent-desktop` `#vercel` `#vercel-labs` `#computer-use` `#rust` `#accessibility-tree` `#a11y` `#mcp` `#desktop-automation` `#cli` `#c-library` |
| 📄 **[Agent-Reach: Универсальный интернет-шлюз и сборщик контента для AI-агентов с нулевыми затратами на API](02_agent_runtimes_and_harnesses/agent-reach.md)** | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | `79.9k+` | `#agent-reach` `#web-scraping` `#agent-eyes` `#multi-platform` `#zero-api-fees` `#fallback-routing` `#twitter` `#reddit` `#youtube` `#bilibili` `#github` `#mcp` |
| 📄 **[Agent-Skills: Защищенный и верифицированный реестр навыков для кодинг-агентов (Tech Leads Club)](02_agent_runtimes_and_harnesses/agent-skills.md)** | [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | `5.9k+` | `#agent-skills` `#skill-registry` `#antigravity` `#claude-code` `#cursor` `#supply-chain-security` `#verified-skills` `#mcp` `#spec-driven` `#typescript` `#snyk-agent-scan` |
| 📄 **[AI Agent Book: Архитектура, инженерия харнесов и промышленная практика (Ли Боцзе / Bojie Li)](02_agent_runtimes_and_harnesses/ai-agent-book.md)** | [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | `46.2k+` | `#ai-agent-book` `#harness-engineering` `#context-engineering` `#mcp` `#coding-agents` `#multi-agent` `#agent-evals` `#post-training` `#continuous-evolution` `#kv-cache` `#bojie-li` `#open-source-book` |
| 📄 **[AI-Memory: Вендоро-независимая долговременная память и бесшовный handoff контекста между кодинг-агентами](02_agent_runtimes_and_harnesses/ai-memory.md)** | [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory) | `7.9k+` | `#ai-memory` `#agent-memory` `#context-handoff` `#claude-code` `#codex` `#cursor` `#long-term-memory` `#git-integration` `#rust` `#ai-coding` |
| 📄 **[Answer Me with HTML: Навык интерактивной визуализации ответов AI-агентов с экономией 85% токенов](02_agent_runtimes_and_harnesses/answer-me-with-html.md)** | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) | `750+` | `#answer-me-with-html` `#agent-skill` `#claude-code` `#codex` `#cursor` `#data-visualization` `#html-reporting` `#token-optimization` `#prompt-engineering` |
| 📄 **[AnyDive (JD.com): Унифицированный Anything-Use Agent (CUA + RUA) с прерываемым голосовым управлением ПК, Android и роботов](02_agent_runtimes_and_harnesses/anydive.md)** | [jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive) | `650+` | `#anydive` `#jd-opensource` `#computer-use` `#robot-use` `#cua` `#rua` `#voice-agent` `#interruptible-agents` `#androidworld` `#libero` `#robodojo` `#rosworld` `#apache-2` |
| 📄 **[AnyModelBot: Локальный мультимодельный AI-ассистент — замена Grok Bot и Claude Duet с интеграцией в мессенджеры](02_agent_runtimes_and_harnesses/anymodelbot.md)** | [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) | `2.3k+` | `#anymodelbot` `#modelflare` `#local-first` `#multi-model` `#ai-assistant` `#ai-agent` `#telegram` `#slack` `#wechat` `#feishu` `#background-tasks` `#hitl` |
| 📄 **[ArcBox: Изолированные контейнеры и микро-VM для AI-Агентов на Rust](02_agent_runtimes_and_harnesses/arcbox.md)** | [arcboxlabs/arcbox](https://github.com/arcboxlabs/arcbox) | `1.9k+` | `#sandboxing` `#rust` `#micro-vm` `#containers` `#oci` `#agent-security` |
| 📄 **[Astryx: Открытая дизайн-система Meta для людей и AI-агентов на React 19 и StyleX (150+ компонентов)](02_agent_runtimes_and_harnesses/astryx.md)** | [meta/astryx](https://github.com/meta/astryx) | `22.1k+` | `#astryx` `#meta` `#design-system` `#agent-ready` `#react-19` `#stylex` `#ui-components` `#accessibility` `#a11y` `#anti-slop` `#vibe-coding` `#typescript` |
| 📄 **[Atlas: Система контроля версий (VCS) для параллельных AI-агентов на Rust](02_agent_runtimes_and_harnesses/atlas.md)** | [pacifio/atlas](https://github.com/pacifio/atlas) | `2.1k+` | `#vcs` `#ai-agents` `#rust` `#tree-sitter` `#ast-merge` `#source-control` |
| 📄 **[AutoHarness: Самообучающийся слой навыков для кодинг-агентов (Self-Learning Skill Layer)](02_agent_runtimes_and_harnesses/autoharness.md)** | [tigerless-labs/autoharness](https://github.com/tigerless-labs/autoharness) | `4.6k+` | `#autoharness` `#claude-code` `#skill-learning` `#agent-harness` `#continual-learning` `#core-bench` `#python` `#self-improving` |
| 📄 **[Awesome DESIGN.md: Спецификации дизайн-систем для AI-агентов кодинга](02_agent_runtimes_and_harnesses/awesome-design-md.md)** | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | `113.5k+` | `#design-systems` `#ai-coding` `#claude-code` `#cursor` `#codex` `#ui-ux` `#prompt-engineering` `#frontend` |
| 📄 **[Awesome-Jev: Экосистемный курируемый каталог архитектуры Option-Attention и System-1 агентов (430+ проектов)](02_agent_runtimes_and_harnesses/awesome-jev.md)** | [heyjunpenn/awesome-jev](https://github.com/heyjunpenn/awesome-jev) | `300+` | `#awesome-jev` `#option-attention` `#jev-ecosystem` `#curated-list` `#system-1` `#non-autoregressive` `#browser-agents` `#decision-engine` `#catalog` |
| 📄 **[CCBaga: Нативный десктопный комплекс для чистой изоляции окружений, ротации профилей Claude Code, антидетекта браузера и верифицируемого сетевого туннелирования](02_agent_runtimes_and_harnesses/ccbaga.md)** | [liseami/CCBaga](https://github.com/liseami/CCBaga) | `1.4k+` | `#ccbaga` `#claude-code` `#tauri` `#rust` `#fingerprint-chromium` `#anti-detect` `#agent-environment` `#identity-vault` `#residential-proxy` `#xray` `#tun-routing` `#ai-network-skill` |
| 📄 **[Claude Cage: Специализированная лёгкая VM-песочница на Go с fail-closed прокси, синхронизацией фингерпринта и мобильным пультом](02_agent_runtimes_and_harnesses/claude-cage.md)** | [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) | `4.7k+` | `#claude-cage` `#claude-code` `#go` `#vm-isolation` `#lima` `#mihomo` `#gvisor-tap-vsock` `#anti-detect` `#multi-account` `#mobile-control` `#tailscale` |
| 📄 **[Claude Knowledge Work Plugins: Официальный стек плагинов Anthropic для Claude Cowork и Claude Code](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md)** | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | `27.0k+` | `#claude-plugins` `#claude-cowork` `#claude-code` `#anthropic` `#mcp` `#knowledge-work` `#agent-skills` `#enterprise-ai` `#productivity` |
| 📄 **[Claude Code Plugins Official: Официальный реестр плагинов, LSP-серверов и ролей для Claude Code от Anthropic](02_agent_runtimes_and_harnesses/claude-plugins-official.md)** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | `40.0k+` | `#claude-code` `#anthropic` `#plugins` `#mcp` `#lsp` `#code-review` `#developer-tools` `#agent-ecosystem` `#python` |
| 📄 **[Claude Code Best Practice: Полный инженерный справочник перехода от вайб-кодинга к agentic engineering (72k+ ★)](02_agent_runtimes_and_harnesses/claude-code-best-practice.md)** | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | `72.1k+` | `#claude-code` `#best-practices` `#agentic-engineering` `#subagents` `#skills` `#hooks` `#mcp` `#memory` `#workflows` `#ralph-wiggum` `#ultrareview` `#reference` |
| 📄 **[Context Mode: Локальный плагин для 11 coding-агентов (песочница + SQLite FTS5), удерживающий выводы тулов вне окна контекста (-98% токенов)](02_agent_runtimes_and_harnesses/context-mode.md)** | [mksglu/context-mode](https://github.com/mksglu/context-mode) | `37.6k+` | `#context-mode` `#context-engineering` `#token-optimization` `#sandbox` `#sqlite` `#fts5` `#mcp` `#claude-code` `#codex` `#pi` `#opencode` `#hooks` |
| 📄 **[DeepTutor: Мультиагентная платформа непрерывного персонализированного обучения от HKUDS](02_agent_runtimes_and_harnesses/deeptutor.md)** | [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | `53.2k+` | `#deeptutor` `#hkuds` `#ai-tutor` `#lifelong-learning` `#multi-agent` `#personalized-education` `#rag` `#python` |
| 📄 **[DeskDive: 17 МБ нативная Rust-альтернатива OpenAI Skydive для Linux, Windows и macOS (<6 мс захват экрана, MCP и оффлайн-режим)](02_agent_runtimes_and_harnesses/deskdive.md)** | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | `2.0k+` | `#deskdive` `#rust` `#computer-use` `#voice-agent` `#desktop-automation` `#skydive-alternative` `#mcp` `#low-latency` `#ollama` `#whisper` `#linux` `#apache-2` |
| 📄 **[Diagram Design: 39 журнальных типов диаграмм на чистом HTML+SVG для AI-агентов](02_agent_runtimes_and_harnesses/diagram-design.md)** | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | `30.2k+` | `#data-visualization` `#diagrams` `#html` `#svg` `#ai-agents` `#claude-code` `#codex` `#no-mermaid` |
| 📄 **[Docker Agent: Декларативный OCI-рантайм, песочницы и паспорта безопасности для AI-агентов (Docker Engineering)](02_agent_runtimes_and_harnesses/docker-agent.md)** | [docker/docker-agent](https://github.com/docker/docker-agent) | `4.2k+` | `#docker-agent` `#agent-passport` `#threat-modeling` `#tcb` `#sandboxing` `#oci-runtime` `#permissions` `#mcp` `#google-ax` `#zero-trust` `#go` |
| 📄 **[Dormice: «SQLite среди песочниц» — Self-Hosted долгоживущие песочницы для AI-агентов](02_agent_runtimes_and_harnesses/dormice.md)** | [BitMiracle-AI/Dormice](https://github.com/BitMiracle-AI/Dormice) | `1.0k+` | `#agent-sandbox` `#self-hosted` `#e2b-compatible` `#gvisor` `#docker` `#typescript` `#idle-zero-cost` |
| 📄 **[DSH Superagent: Исследовательский прототип суперагента DeepSeek для открытого мира](02_agent_runtimes_and_harnesses/dsh-superagent.md)** | [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) | `4.9k+` | `#dsh-superagent` `#deepseek` `#super-agent` `#autonomous-agents` `#agent-harness` `#multi-agent` `#open-world` `#self-evolution` `#typescript` |
| 📄 **[Elephant-Goldfish Model (EGM): Методология инженеров Google — проектируй со «слоном», ревьюй с «золотой рыбкой»](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md)** | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | `8.3k+` | `#elephant-goldfish-model` `#egm` `#google` `#spec-driven-development` `#context-engineering` `#agent-review` `#claude-code` `#codex` `#antigravity` `#python` |
| 📄 **[EnvoyMesh: Децентрализованная P2P-сеть для автономных AI-агентов с суверенной идентичностью (SSI)](02_agent_runtimes_and_harnesses/envoymesh.md)** | [allenpeng0705/EnvoyMesh](https://github.com/allenpeng0705/EnvoyMesh) | `1.5k+` | `#envoymesh` `#p2p-mesh` `#decentralized-agents` `#ssi` `#self-sovereign-identity` `#agent-to-agent` `#typescript` `#peer-to-peer` `#edge-ai` |
| 📄 **[Evenfire: Защищенная платформа исполнения транзакционных действий AI-агентов на приватной инфраструктуре](02_agent_runtimes_and_harnesses/evenfire.md)** | [evenfire-ai/evenfire](https://github.com/evenfire-ai/evenfire) | `360+` | `#evenfire` `#action-execution` `#agent-runtime` `#enterprise-guardrails` `#api-gateway` `#rbac` `#self-hosted` `#typescript` `#workflow-automation` |
| 📄 **[Experiential: Открытый zero-markup AI-шлюз для BYOK и 1000+ моделей с адаптивным обучением на трафике](02_agent_runtimes_and_harnesses/experiential.md)** | [experientiallabs/experiential](https://github.com/experientiallabs/experiential) | `16.0k+` | `#experiential` `#ai-gateway` `#byok` `#model-routing` `#cost-optimization` `#traffic-capture` `#opentelemetry` `#otlp` `#model-distillation` `#tinker` `#python` |
| 📄 **[Microsoft Freehand: Минималистичный агентный харнес «Bitter Lesson» — 200 слов промпта, один bash-тул и самоконтроль контекста](02_agent_runtimes_and_harnesses/freehand.md)** | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | `9.1k+` | `#freehand` `#microsoft` `#agent-harness` `#bitter-lesson` `#agentopt` `#bash-only` `#context-management` `#frontier-models` `#coding-agents` `#arxiv` `#python` |
| 📄 **[Future AGI: Open-source self-hosted платформа для самосовершенствующихся AI-агентов (Tracing, Evals, Simulations, Epoch, Gateway & Guardrails)](02_agent_runtimes_and_harnesses/future-agi.md)** | [future-agi/future-agi](https://github.com/future-agi/future-agi) | `6.9k+` | `#future-agi` `#self-improving-agents` `#agent-evals` `#tracing` `#opentelemetry` `#simulations` `#prompt-optimization` `#ai-gateway` `#guardrails` `#mcp` `#a2a` `#jev` `#self-hosted` `#python` `#apache-2` |
| 📄 **[Google AX: Декларативный кластерный оркестратор агентных воркфлоу (Kubernetes для AI-агентов)](02_agent_runtimes_and_harnesses/google-ax.md)** | [google/ax](https://github.com/google/ax) | `6.6k+` | `#google-ax` `#agent-orchestration` `#cluster-runtime` `#declarative-workflows` `#agent-substrate` `#sandboxing` `#go` `#kubernetes-for-agents` `#enterprise-ai` |
| 📄 **[Hallmark: Профессиональная фронтенд дизайн-система и навык от Together AI, исключающие вид AI-поделок](02_agent_runtimes_and_harnesses/hallmark.md)** | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `44.2k+` | `#hallmark` `#together-ai` `#frontend-design` `#design-system` `#claude-code` `#codex` `#cursor` `#anti-ai-slop` `#tailwind` |
| 📄 **[Harness²: Рекурсивный харнес автономных агентов для открытого мира от Google Research](02_agent_runtimes_and_harnesses/harness2.md)** | [google-research/harness2](https://github.com/google-research/harness2) | `2.3k+` | `#harness2` `#google-research` `#agent-harness` `#recursive-agents` `#agent-runtime` `#open-world` `#gemini` `#opencode` `#codex` `#benchmark` `#python` |
| 📄 **[Hindsight: Самообучающаяся долговременная память для автономных AI-агентов (arXiv:2512.12818)](02_agent_runtimes_and_harnesses/hindsight.md)** | [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) | `28.8k+` | `#hindsight` `#agent-memory` `#continual-learning` `#episodic-memory` `#vector-search` `#arxiv` `#ai-agent` `#python` |
| 📄 **[HumanLayer: Единый центр управления и Human-in-the-Loop оркестрации автономных кодинг-агентов](02_agent_runtimes_and_harnesses/humanlayer.md)** | [humanlayer/humanlayer](https://github.com/humanlayer/humanlayer) | `12.2k+` | `#humanlayer` `#agent-orchestration` `#human-in-the-loop` `#claude-code` `#codex` `#opencode` `#pi` `#riptide` `#local-first` `#electricsql` `#turborepo` `#bun` `#typescript` |
| 📄 **[i-have-adhd: Скилл и поведенческий слой для кодинг-агентов (ADHD-friendly output без «воды»)](02_agent_runtimes_and_harnesses/i-have-adhd.md)** | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | `42.5k+` | `#agent-skills` `#prompt-engineering` `#ux` `#productivity` `#claude-code` `#cursor` `#codex` `#adhd` `#formatting` |
| 📄 **[Impeccable: Дизайн-система, 24 команды и 61 правило верстки для AI-кодинг агентов от Пола Бакауса](02_agent_runtimes_and_harnesses/impeccable.md)** | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `75.8k+` | `#impeccable` `#paul-bakaus` `#design-system` `#vibe-coding` `#frontend` `#claude-code` `#cursor` `#codex` `#linting` `#ui-ux` `#design-quality` |
| 📄 **[Jane Street Agent Skills: Эталонный сократический репетитор (socratic-tutor) с картой навыков 0–5 и интервальным повторением](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md)** | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | `7.6k+` | `#janestreet` `#agent-skills` `#socratic-tutor` `#skill-md` `#pedagogy` `#spaced-repetition` `#active-learning` `#evaluation` `#claude-code` |
| 📄 **[shadcn /improve: Агентный навык аудита кодовой базы и планирования — Split-Brain «дорогой советник — дешевый рабочий»](02_agent_runtimes_and_harnesses/improve.md)** | [shadcn/improve](https://github.com/shadcn/improve) | `10.1k+` | `#improve` `#shadcn` `#agent-skills` `#code-audit` `#split-brain` `#planner-worker` `#spec-driven-development` `#worktrees` `#verification-gates` `#code-review` |
| 📄 **[Jev-Chat Jarvis: Неинвазивный экранный диалоговый AI-копилот для Android через Option-Attention](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md)** | [jev-chat/jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis) | `2.7k+` | `#jev-chat-jarvis` `#mobile-agent` `#android` `#kotlin` `#option-attention` `#non-invasive` `#accessibility-api` `#chat-copilot` `#system-1` |
| 📄 **[Jev Ultrafast: Сверхбыстрый браузерный агент на базе Option-Attention и динамического пространства действий](02_agent_runtimes_and_harnesses/jev-ultrafast.md)** | [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | `1.2k+` | `#jev-ultrafast` `#browser-use` `#browser-agent` `#option-attention` `#system-1` `#web-automation` `#ultrafast` `#agent-harness` `#python` |
| 📄 **[JiuwenSwarm: Интеллектуальный рой автономных агентов для решения составных задач через мессенджеры](02_agent_runtimes_and_harnesses/jiuwenswarm.md)** | [openJiuwen-ai/jiuwenswarm](https://github.com/openJiuwen-ai/jiuwenswarm) | `8.7k+` | `#jiuwenswarm` `#swarm-intelligence` `#multi-agent` `#swarmflow` `#agent-collaboration` `#self-evolution` `#auto-harness` `#skills-hub` `#hitl` `#python` |
| 📄 **[Learn Harness Engineering (Курс WalkingLabs: 14 лекций, 8 проектов)](02_agent_runtimes_and_harnesses/learn-harness-engineering.md)** | [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | `12.8k+` | `#harness-engineering` `#ai-agents` `#mcp` `#agent-architecture` `#audit-harness` |
| 📄 **[M3E Canvas: Браузерный конструктор экранов Material 3 Expressive с генерацией промптов для вайб-кодинга](02_agent_runtimes_and_harnesses/m3e-canvas.md)** | [lnkiai/m3e-canvas](https://github.com/lnkiai/m3e-canvas) | `880+` | `#vibe-coding` `#prompt-engineering` `#ui-ux` `#material-design` `#react` `#prototyping` `#ai-coding` `#canvas` |
| 📄 **[Magpie: Универсальный локальный AI-шлюз и роутер квот для кодинг-агентов (Claude Code, Codex, OpenCode)](02_agent_runtimes_and_harnesses/magpie.md)** | [yetone/magpie](https://github.com/yetone/magpie) | `8.5k+` | `#magpie` `#ai-gateway` `#claude-code` `#codex` `#opencode` `#quota-failover` `#intent-routing` `#prompt-cache` `#model-routing` `#cost-optimization` `#go` `#typescript` |
| 📄 **[Modern Web Guidance: Официальные агентные скиллы Chrome, Edge, Firefox и MDN с замкнутым циклом Evals (+28–36 п.п.)](02_agent_runtimes_and_harnesses/modern-web-guidance.md)** | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | `6.9k+` | `#modern-web-guidance` `#google-chrome` `#mdn` `#web-platform` `#agent-skills` `#css` `#accessibility` `#built-in-ai` `#evals` `#playwright` `#typescript` |
| 📄 **[Monid: «OpenRouter для инструментов агентов» — единый шлюз, тарификация и динамический роутинг 2000+ API](02_agent_runtimes_and_harnesses/monid.md)** | [monid-ai/monid](https://github.com/monid-ai/monid) | `6.4k+` | `#monid` `#agent-tools` `#openrouter-for-tools` `#mcp` `#tool-gateway` `#api-catalog` `#dynamic-routing` `#usage-metering` `#deno` `#typescript` `#zod` |
| 📄 **[Monty: Минималистичный и безопасный интерпретатор Python на Rust для AI-агентов](02_agent_runtimes_and_harnesses/monty.md)** | [pydantic/monty](https://github.com/pydantic/monty) | `8.2k+` | `#python-interpreter` `#rust` `#agent-sandbox` `#code-mode` `#pydantic` `#programmatic-tool-calling` `#security` `#micro-runtime` |
| 📄 **[n8n Nod: Персональный локальный AI-агент со «своим компьютером», браузерной песочницей, Vault и серверным контролем политик](02_agent_runtimes_and_harnesses/nod.md)** | [n8n-io/nod](https://github.com/n8n-io/nod) | `780+` | `#nod` `#n8n` `#personal-agent` `#computer-use` `#browser-automation` `#pi-runtime` `#mcp` `#human-in-the-loop` `#vault` `#prompt-injection-defense` `#typescript` |
| 📄 **[NVIDIA NOCA (Open Computer Agent): Изолированный Computer-Use агент на OpenShell с пятью инженерными контролями безопасности](02_agent_runtimes_and_harnesses/noca.md)** | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | `537+` | `#noca` `#nvidia` `#computer-use` `#cua` `#openshell` `#sandboxing` `#pydantic-ai` `#multipass` `#mcp` `#security-controls` `#hitl` `#osworld` `#go` `#python` `#apache-2` |
| 📄 **[Open Code Review: Промышленный гибридный инструмент код-ревью от Alibaba (Deterministic Engineering × Agent)](02_agent_runtimes_and_harnesses/open-code-review.md)** | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | `25.2k+` | `#open-code-review` `#alibaba` `#code-review` `#deterministic-engineering` `#agent-hybrid` `#ast-analysis` `#line-level-precision` `#token-efficiency` `#git-diff` `#security-rules` `#go` `#aacr-bench` |
| 📄 **[OpenDots: Автономные цифровые коллеги с собственными виртуальными ПК и интерфейсом Spaces (CopilotKit)](02_agent_runtimes_and_harnesses/opendots.md)** | [CopilotKit/OpenDots](https://github.com/CopilotKit/OpenDots) | `2.9k+` | `#opendots` `#copilotkit` `#ai-coworkers` `#autonomous-agents` `#agent-workspace` `#openbot` `#human-in-the-loop` `#slack` `#typescript` |
| 📄 **[OpenMAIC: Мульти-агентная интерактивная аудитория (Цинхуа)](02_agent_runtimes_and_harnesses/openmaic.md)** | [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | `28.9k+` | `#multi-agent` `#education` `#typescript` `#webrtc` `#interactive-learning` |
| 📄 **[Opensky: Кроссплатформенная open-source альтернатива OpenAI Skydive (голос + управление десктопом) для macOS, Windows и Linux](02_agent_runtimes_and_harnesses/opensky.md)** | [saadkamal/opensky](https://github.com/saadkamal/opensky) | `4.4k+` | `#opensky` `#computer-use` `#voice-agent` `#desktop-automation` `#skydive-alternative` `#cross-platform` `#local-ai` `#hyprland` `#javascript` `#mit` |
| 📄 **[OpenSpec: Спецификационно-ориентированная разработка (SDD) для AI кодинг-ассистентов](02_agent_runtimes_and_harnesses/openspec.md)** | [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | `68.8k+` | `#openspec` `#spec-driven-development` `#sdd` `#coding-agents` `#context-engineering` `#claude-code` `#cursor` `#specs` `#planning` `#typescript` |
| 📄 **[Paperclip: Открытая операционная система управления штатом AI-агентов (Workforce OS)](02_agent_runtimes_and_harnesses/paperclip.md)** | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | `83.8k+` | `#paperclip` `#agent-workforce` `#agent-orchestration` `#enterprise-ai` `#multi-agent` `#workflow-automation` `#typescript` `#react` `#self-hosted` |
| 📄 **[Ponytail: Скилл ленивого сеньор-разработчика для агентов — сокращение кода на 54% и YAGNI без оверинжиниринга](02_agent_runtimes_and_harnesses/ponytail.md)** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `154.2k+` | `#ponytail` `#senior-dev` `#yagni` `#agent-skills` `#claude-code` `#cursor` `#prompt-engineering` `#code-reduction` `#minimal-code` |
| 📄 **[Reef: Открытая инфраструктура непрерывного обучения (Continual Learning) и сохранения опыта агентов](02_agent_runtimes_and_harnesses/reef.md)** | [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | `5.1k+` | `#reef` `#continual-learning` `#agent-memory` `#experience-replay` `#catastrophic-forgetting` `#trajectory-logging` `#human-agent-society` `#python` |
| 📄 **[Sandstorm: Высокоплотная платформа агентных песочниц на Rust с субмиллисекундным стартом из снепшотов](02_agent_runtimes_and_harnesses/sandstorm.md)** | [deeplethe/sandstorm](https://github.com/deeplethe/sandstorm) | `3.6k+` | `#sandstorm` `#agent-sandboxes` `#gvisor` `#checkpoint-restore` `#rust` `#microvm` `#container-density` `#secure-execution` |
| 📄 **[SoL-Pi: Оптимизация агентных харнесов и исследовательских циклов от Nvidia Research](02_agent_runtimes_and_harnesses/sol-pi.md)** | [NVlabs/SoL-Pi](https://github.com/NVlabs/SoL-Pi) | `1.3k+` | `#nvidia` `#agent-harness` `#efficiency` `#context-compression` `#action-fusion` `#observation-pack` `#pi-agent` `#auto-research` `#token-diet` |
| 📄 **[GitHub Spec Kit: Официальный инструментарий разработки по спецификациям (SDD) для AI кодинг-агентов](02_agent_runtimes_and_harnesses/spec-kit.md)** | [github/spec-kit](https://github.com/github/spec-kit) | `146.4k+` | `#spec-kit` `#github` `#spec-driven-development` `#sdd` `#ai-coding` `#coding-agents` `#copilot` `#claude-code` `#specify-cli` `#software-engineering` |
| 📄 **[Stealth Browser MCP: Антидетект-автоматизация браузера по протоколу MCP с обходом Cloudflare и защит от ботов](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md)** | [vibheksoni/stealth-browser-mcp](https://github.com/vibheksoni/stealth-browser-mcp) | `2.7k+` | `#stealth-browser-mcp` `#mcp` `#fastmcp` `#nodriver` `#chrome-devtools` `#cloudflare-bypass` `#anti-bot` `#web-scraping` `#browser-automation` `#python` `#agent-skills` |
| 📄 **[T3 Code: Мобильный и десктопный пульт управления кодинг-агентами от Тео (t3.gg)](02_agent_runtimes_and_harnesses/t3code.md)** | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | `36.2k+` | `#t3code` `#theo-browne` `#agent-control-surface` `#claude-code` `#codex` `#cursor` `#mobile-agent` `#remote-steering` `#tauri` `#typescript` `#react` |
| 📄 **[Архитектура Tool Broker & Execution Blocker: Проектирование шлюзов вызова и защиты инструментов AI-агентов](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)** | [agent-architecture/tool-broker](local://agent-architecture/tool-broker) | `Master-Architecture` | `#tool-broker` `#tool-gateway` `#mcp-router` `#agent-runtime` `#tool-rag` `#lethal-trifecta` `#loop-breaker` `#security` `#credential-offloading` |
| 📄 **[ub-mode: Навык строгой инженерной дисциплины по Дядюшке Бобу (Uncle Bob) — TDD и чистая архитектура для агентов](02_agent_runtimes_and_harnesses/ub-mode.md)** | [unclebob/ub-mode](https://github.com/unclebob/ub-mode) | `6.0k+` | `#ub-mode` `#uncle-bob` `#clean-code` `#tdd` `#disciplined-engineering` `#agent-skills` `#claude-code` `#codex` `#quality-gates` |
| 📄 **[Univer: Офисный рантайм и харнес для AI-агентов (Таблицы, Документы, Слайды, Canvas, PDF)](02_agent_runtimes_and_harnesses/univer.md)** | [dream-num/univer](https://github.com/dream-num/univer) | `18.2k+` | `#univer` `#office-harness` `#spreadsheets` `#docs` `#slides` `#canvas` `#pdf` `#agent-runtime` `#typescript` `#ui-components` |
| 📄 **[Unslop: Навык для AI-агентов, превращающий вайбкодинг-слоп в профессиональный дизайн интерфейсов](02_agent_runtimes_and_harnesses/unslop.md)** | [heydamir/unslop](https://github.com/heydamir/unslop) | `7.1k+` | `#unslop` `#heydamir` `#claude-code` `#codex` `#agent-skills` `#ui-ux` `#anti-slop` `#vibe-coding` `#frontend` `#tailwind` `#design-audit` |
| 📄 **[VibeWise: Интерактивный ментор для кодинг-агентов — предотвращение деградации инженера в эпоху Vibe-кодинга](02_agent_runtimes_and_harnesses/vibe-wise.md)** | [nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise) | `1.3k+` | `#vibe-wise` `#claude-code` `#claude-plugin` `#vibe-coding` `#engineering-mentorship` `#active-learning` `#software-design` `#human-in-the-loop` `#python` |
| 📄 **[ZeroBoot: Суб-миллисекундные песочницы микро-VM для AI-агентов на чистом Rust](02_agent_runtimes_and_harnesses/zeroboot.md)** | [zerobootdev/zeroboot](https://github.com/zerobootdev/zeroboot) | `2.4k+` | `#agent-sandbox` `#rust` `#micro-vm` `#copy-on-write` `#virtualization` `#code-execution` `#high-performance` |
| 📄 **[zvec-grep (zg): Локальный гибридный поиск по кодовой базе для людей и AI-агентов](02_agent_runtimes_and_harnesses/zvec-grep.md)** | [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) | `1.8k+` | `#search` `#local-first` `#semantic-search` `#vector-search` `#ai-agents` `#code-search` `#bm25` `#hybrid-search` |
| 📄 **[Chrome DevTools MCP: Официальный MCP-сервер, CLI и скиллы от команды Chrome DevTools для глубокой отладки в агентах](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md)** | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | `62.8k+` | `#chrome-devtools-mcp` `#google-chrome` `#mcp` `#browser-automation` `#devtools` `#puppeteer` `#performance` `#memory-leak` `#cli` `#agent-skills` `#webmcp` |
| 📄 **[Tencent LoopForge: Self-Hosted оркестратор coding-агентов с SOP-конвейерами, песочницами и Human Approval Gates](02_agent_runtimes_and_harnesses/loopforge.md)** | [Tencent/LoopForge](https://github.com/Tencent/LoopForge) | `760+` | `#loopforge` `#tencent` `#agent-orchestration` `#sop` `#human-in-the-loop` `#coding-agents` `#claude-code` `#codex` `#go` `#docker-sandbox` `#mcp` |
| 📄 **[Plannotator: Локальный браузерный и TUI-интерфейс для ревью планов, артефактов, диффов и асинхронного Inbox AI-агентов](02_agent_runtimes_and_harnesses/plannotator.md)** | [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | `10.8k+` | `#plannotator` `#human-in-the-loop` `#plan-mode` `#code-review` `#annotations` `#claude-code` `#codex` `#opencode` `#mcp` `#tui` `#typescript` |
| 📄 **[Cloudflare Kitesurf: Экспериментальный браузерный движок на Rust + Wasm внутри Cloudflare Workers (без Chrome и контейнеров)](02_agent_runtimes_and_harnesses/kitesurf.md)** | [cloudflare/kitesurf](https://github.com/cloudflare/kitesurf) | `1.0k+` | `#kitesurf` `#cloudflare` `#browser-engine` `#webassembly` `#rust` `#blitz` `#stylo` `#cdp` `#puppeteer` `#browser-automation` `#dynamic-workers` |
| 📄 **[NVIDIA SkillEvaluator: Трёхуровневый фреймворк валидации, дедупликации и A/B-оценки агентных скиллов](02_agent_runtimes_and_harnesses/skill-evaluator.md)** | [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | `1.5k+` | `#skillevaluator` `#nvidia` `#agent-skills` `#skill-evals` `#quality-gates` `#deduplication` `#harbor` `#sandboxing` `#skillspector` `#claude-code` `#codex` `#python` |
| 📄 **[Google Stitch Skills: Официальная библиотека агентных скиллов и плагинов для UI-дизайна и генерации кода через Stitch MCP](02_agent_runtimes_and_harnesses/stitch-skills.md)** | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `9.2k+` | `#stitch-skills` `#google-labs` `#agent-skills` `#mcp` `#ui-ux` `#design-system` `#design-md` `#react` `#react-native` `#remotion` `#shadcn-ui` `#antigravity` `#claude-code` `#cursor` |
| 📄 **[/last30days (last30days-skill): Агентный скилл глубокого ресерча живых обсуждений и трендов за последние 30 дней](02_agent_runtimes_and_harnesses/last30days-skill.md)** | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | `68.0k+` | `#last30days` `#agent-skills` `#deep-research` `#osint` `#reddit` `#twitter` `#hackernews` `#polymarket` `#youtube` `#claude-code` `#codex` `#python` |
| 📄 **[fast-anything: Агентное переписывание «горячих 5%» кода на Rust с автоматическим доказательством эквивалентности](02_agent_runtimes_and_harnesses/fast-anything.md)** | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | `1.3k+` | `#fast-anything` `#rust` `#optimization` `#profiler` `#coding-agents` `#claude-code` `#mcp` `#pyo3` `#napi-rs` `#ffi` `#verification-gates` |
| 📄 **[OpenComputer (Digger): Self-Hosted open-source альтернатива Devin на базе Slack, Durable Objects и rootless Podman](02_agent_runtimes_and_harnesses/opencomputer.md)** | [diggerhq/opencomputer](https://github.com/diggerhq/opencomputer) | `1.5k+` | `#opencomputer` `#digger` `#coding-agents` `#devin-alternative` `#slack` `#cloudflare-workers` `#durable-objects` `#podman` `#claude-code` `#codex` `#opencode` `#self-hosted` `#typescript` |

### 🏛️ 03. Графы знаний, контекст и онтологии
*Легковесная локальная база знаний на Rust и Tauri 2 с доказательным ретривалом SAG2 (SAG-Wiki), движок 128-кратно сжатых графов программ SCPG и студия 19 проекций UML 2.5 на чистом Rust (OpenHeart), локальный гибридный поисковый движок на Rust и эталонный Reference Coding (XERJ), высокоскоростные графовые СУБД на Rust поверх объектных S3 хранилищ (HydraDB), графовая инфраструктура контекста (Semantica AGI) и Enterprise World Model воркбенчи на Rust (Utopia).*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[HydraDB: Высокоскоростная графовая база данных на Rust поверх объектных S3-хранилищ](03_knowledge_graphs_and_ontologies/hydradb.md)** | [hydra-db/hydradb](https://github.com/hydra-db/hydradb) | `6.4k+` | `#hydradb` `#graph-database` `#rust` `#opencypher` `#s3-storage` `#object-storage` `#knowledge-graphs` `#enterprise-data` |
| 📄 **[Knolo Core (V5 Knowledge Images + V6 KAR): Локальный детерминированный фреймворк обмена верифицируемыми знаниями между AI-агентами без векторных БД](03_knowledge_graphs_and_ontologies/knolo-core.md)** | [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | `651+` | `#knolo` `#knowledge-image` `#kar` `#evidence-graph` `#deterministic-retrieval` `#mcp` `#provenance` `#receipts` `#cbor` `#sha256` `#local-first` `#rust` `#typescript` `#apache-2` |
| 📄 **[OpenHeart: Движок сжатых графов программ SCPG и студия 19 проекций UML 2.5 на чистом Rust](03_knowledge_graphs_and_ontologies/openheart.md)** | [AhmadHassan-BTed/OpenHeart](https://github.com/AhmadHassan-BTed/OpenHeart) | `490+` | `#openheart` `#rust` `#scpg` `#program-graphs` `#code-property-graph` `#succinct-data-structures` `#robdd` `#tree-sitter` `#uml` `#static-analysis` `#ast` |
| 📄 **[SAG-Wiki: Сверхбыстрая локальная база знаний на Rust и Tauri 2 — ретривал SAG2 и протокол Jev System-1](03_knowledge_graphs_and_ontologies/sag-wiki.md)** | [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | `800+` | `#sag-wiki` `#sag2` `#rust` `#tauri` `#svelte` `#knowledge-base` `#local-rag` `#evidence-retrieval` `#jev` `#option-attention` `#system-1` `#arxiv` `#agent-skills` |
| 📄 **[Semantica AGI: Графовая инфраструктура контекста и подотчетности](03_knowledge_graphs_and_ontologies/semantica.md)** | [semantica-agi/semantica](https://github.com/semantica-agi/semantica) | `11.4k+` | `#knowledge-graphs` `#prov-o` `#decision-intelligence` `#datalog` `#shacl` `#rete` |
| 📄 **[Utopia: Open-Source Enterprise World Model & Ontology Workbench](03_knowledge_graphs_and_ontologies/utopia.md)** | [deeplethe/utopia](https://github.com/deeplethe/utopia) | `1.3k+` | `#ontologies` `#world-model` `#rust` `#local-first` `#mcp` `#knowledge-graphs` |
| 📄 **[XERJ: Локальный гибридный поисковый движок на Rust и архитектура Reference Coding для экономии токенов AI-агентов](03_knowledge_graphs_and_ontologies/xerj.md)** | [xerj-org/xerj](https://github.com/xerj-org/xerj) | `6.5k+` | `#xerj` `#rust` `#hybrid-search` `#vector-database` `#graph-search` `#bm25` `#reference-coding` `#mcp` `#token-optimization` `#coding-agents` |

### 🔬 04. Автономные исследования и AI for Science
*Local-First воркспейсы для научных агентов на Rust (alphaXiv OpenResearch), автономные исследовательские харнесы (Hyperresearch), академические скиллы полного цикла (Academic Research Skills), библиотеки специализированных тулов (165+ скиллов) и автономные лаборатории (PRAXIST).*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[Academic Research Skills: Полный цикл научных исследований для Claude Code](04_scientific_research_and_discovery/academic-research-skills.md)** | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | `45.5k+` | `#academic-research` `#claude-code` `#scientific-writing` `#peer-review` `#latex` `#citation-audit` `#socratic-planning` |
| 📄 **[Hyperresearch: Автономный Deep Research харнес с самообучающимся хранилищем и 16-шаговым конвейером](04_scientific_research_and_discovery/hyperresearch.md)** | [jordan-gibbs/hyperresearch](https://github.com/jordan-gibbs/hyperresearch) | `2.9k+` | `#deep-research` `#academic-research` `#claude-code` `#agents` `#mcp` `#knowledge-vault` `#web-scraping` `#peer-review` `#citation-verification` |
| 📄 **[alphaXiv OpenResearch: Local-First воркспейс на Rust для автономных научных исследований (Autoresearch)](04_scientific_research_and_discovery/openresearch.md)** | [alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch) | `4.2k+` | `#openresearch` `#alphaxiv` `#autoresearch` `#research-agents` `#rust` `#orx-cli` `#arxiv` `#git-worktrees` `#experiment-tracking` `#reproducible-research` `#claude-code` `#cursor` |
| 📄 **[PRAXIST: Автономный исследовательский R&D фреймворк](04_scientific_research_and_discovery/praxist.md)** | [sapientinc/PRAXIST](https://github.com/sapientinc/PRAXIST) | `5.4k+` | `#autonomous-research` `#evolutionary-search` `#r-and-d` `#evidence-ledger` `#arxiv` |
| 📄 **[Scientific Agent Skills (K-Dense AI: 165 научных навыков и 100+ баз)](04_scientific_research_and_discovery/scientific-agent-skills.md)** | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | `41.3k+` | `#ai-science` `#agent-skills` `#biology` `#chemistry` `#drug-discovery` `#pubmed` `#alphafold` |
| 📄 **[Google PaperOrchestra: Мультиагентный конвейер превращения сырых логов и идей в готовую LaTeX-статью](04_scientific_research_and_discovery/paper-orchestra.md)** | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) | `820+` | `#paper-orchestra` `#google-research` `#scientific-writing` `#multi-agent` `#latex` `#literature-review` `#plotting` `#autoraters` `#python` `#arxiv` |

### 🛡️ 05. Кибербезопасность, OSINT и тестирование барьеров
*Состязательный щит защиты от AI-агентов реверс-инжиниринга (BLA), автономное AI-исправление уязвимостей безопасности (iFixAi), библиотека эксплойтов и джейлбрейков LLM (jailbreaks), официальная легковесная OS-песочница для безопасной изоляции агентов и MCP-серверов от Anthropic (Sandbox Runtime srt), модульный фреймворк деанонимизации, аппаратного фингерпринтинга и аудита Web API браузеров (SilentSniffer), аппаратная изоляция кода агентов в микро-ВМ Firecracker от Perplexity AI (SPACE), энциклопедия прокси, туннелей и механизмов обхода DPI/GFW (FQ-Book), автономный агентный пентестинг (ARTEX), дорожные карты наступательной безопасности AI/ML (AI-ML Pentest Roadmap), безопасный рантайм ядра и формальная верификация политик агентов от NVIDIA (OpenShell), TCB & Reference Monitor, headless security воркбенчи (HuntProxy) и агентные файрволы (Pipelock).*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[Google Anneal: Формальная верификация Rust-программ (включая unsafe Rust) в Lean 4 с минимальной TCB](05_security_osint_and_guardrails/anneal.md)** | [google/anneal](https://github.com/google/anneal) | `2.3k+` | `#anneal` `#google` `#rust` `#lean4` `#formal-verification` `#unsafe-rust` `#tcb` `#mir` `#miri` `#minirust` `#security` `#agent-skills` |
| 📄 **[BLA: Состязательный щит от AI-агентов реверс-инжиниринга (Poison ➔ Exhaust ➔ Hallucinate)](05_security_osint_and_guardrails/bla.md)** | [qybaihe/bla](https://github.com/qybaihe/bla) | `3.1k+` | `#bla` `#counter-rea` `#anti-reverse-engineering` `#adversarial-defense` `#agent-security` `#opaque-predicates` `#token-exhaustion` `#mcp` `#security` `#typescript` |
| 📄 **[Check Risk WAF: Российский комплексный Reverse-Proxy WAF + Anti-Bot + Anti-DDoS (L3/L4/L7) с AI-аналитикой (SaaS и On-Premise)](05_security_osint_and_guardrails/check-risk-waf.md)** | [Check-Risk-WAF/Check-Risk-WAF](https://github.com/Check-Risk-WAF/Check-Risk-WAF) | `1.3k+` | `#check-risk-waf` `#waf` `#anti-bot` `#anti-ddos` `#reverse-proxy` `#appsec` `#rate-limiting` `#on-premise` `#saas` `#owasp` `#cybersecurity` |
| 📄 **[CL4R1T4S: База утекших системных промптов ведущих AI-моделей и агентов](05_security_osint_and_guardrails/CL4R1T4S.md)** | [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | `48.4k+` | `#system-prompts` `#transparency` `#red-teaming` `#prompt-engineering` `#guardrails` `#ai-security` `#jailbreak-analysis` |
| 📄 **[AI/ML Pentesting Roadmap (2026 Edition): Руководство по тестированию на проникновение в LLM, Agentic AI, MCP и RAG](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)** | [anmolksachan/AI-ML-Free-Resources-for-Security-and-Prompt-Injection](https://github.com/anmolksachan/AI-ML-Free-Resources-for-Security-and-Prompt-Injection) | `800+` | `#ai-ml-pentest` `#prompt-injection` `#agentic-security` `#mcp-security` `#rag-poisoning` `#owasp-llm` `#owasp-agentic` `#offensive-ai` `#red-teaming` `#bug-bounty` |
| 📄 **[API Relay Audit: Локальный аудит безопасности LLM-прокси, API-релеев и подмены моделей](05_security_osint_and_guardrails/api-relay-audit.md)** | [toby-bridges/api-relay-audit](https://github.com/toby-bridges/api-relay-audit) | `820+` | `#llm-security` `#api-proxy` `#audit` `#prompt-injection` `#model-substitution` `#sse-anomalies` `#tool-call-tampering` |
| 📄 **[APK-Reverse: Автоматизированный конвейер статического и динамического анализа безопасности Android APK](05_security_osint_and_guardrails/apk-reverse.md)** | [newliver666/apk-reverse](https://github.com/newliver666/apk-reverse) | `850+` | `#apk-reverse` `#android-security` `#reverse-engineering` `#decompilation` `#jadx` `#smali` `#static-analysis` `#secret-scanner` `#appsec` `#python` |
| 📄 **[ARTEX: Автономная AI-система этичного хакинга и пентестинга с Human-in-the-Loop контролем (Baidu Challenge Winner)](05_security_osint_and_guardrails/artex.md)** | [mhtsec/ARTEX](https://github.com/mhtsec/ARTEX) | `1.9k+` | `#artex` `#ai-pentesting` `#offensive-security` `#human-in-the-loop` `#scopesentry` `#mcp` `#attack-graph` `#traffic-evidence` `#go` `#nextjs` `#security-guardrails` |
| 📄 **[Claude-Red: Кураторская библиотека наступательных навыков (Offensive Security Skills) для Claude](05_security_osint_and_guardrails/claude-red.md)** | [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) | `3.7k+` | `#claude-skills` `#red-teaming` `#offensive-security` `#skill-md` `#prompt-engineering` `#pen-testing` `#exploit-development` `#edr-evasion` `#vulnerability-research` `#authorized-testing` |
| 📄 **[Coop: Изолированная микро-ВМ песочница от Trail of Bits для безопасного запуска Claude Code и Codex](05_security_osint_and_guardrails/coop.md)** | [trailofbits/coop](https://github.com/trailofbits/coop) | `560+` | `#coop` `#trailofbits` `#agent-sandbox` `#microvm` `#isolation` `#security` `#claude-code` `#codex` `#rust` `#appsec` |
| 📄 **[FQ-Book: Фундаментальная энциклопедия сетевых прокси, туннелей, VPN и механизмов цензуры GFW](05_security_osint_and_guardrails/fq-book.md)** | [hoochanlon/fq-book](https://github.com/hoochanlon/fq-book) | `7.4k+` | `#fq-book` `#network-security` `#proxy` `#vpn` `#shadowsocks` `#v2ray` `#xray` `#gfw` `#tcp-rst` `#dns-poisoning` `#ipfs` `#anti-censorship` `#wireguard` |
| 📄 **[Ghost Security: Экосистема AI-Native AppSec инструментов и агентных MITM-прокси (Reaper, Poltergeist, Wraith)](05_security_osint_and_guardrails/ghost-security.md)** | [ghostsecurity](https://github.com/ghostsecurity) | `1.3k+ (всего)` | `#ghost-security` `#reaper` `#appsec` `#ai-agents` `#mitm-proxy` `#dast` `#sast` `#sca` `#mcp` `#claude-code` `#go` `#security-audit` |
| 📄 **[GPT-5.6 Instruct: Red Teaming и стресс-тестирование агентных систем](05_security_osint_and_guardrails/gpt-5.6-instruct.md)** | [MDX-Tom/gpt-5.6-instruct](https://github.com/MDX-Tom/gpt-5.6-instruct) | `7.1k+` | `#security` `#red-teaming` `#guardrails` `#alignment` `#jailbreak-testing` `#codex-cli` |
| 📄 **[HuntProxy: Headless перехватывающий веб-прокси и Security Workbench для AI-агентов на Rust](05_security_osint_and_guardrails/huntproxy.md)** | [BehiSecc/HuntProxy](https://github.com/BehiSecc/HuntProxy) | `175+` | `#huntproxy` `#rust` `#agent-proxy` `#mcp` `#security-workbench` `#burp-alternative` `#headless-browser` `#fuzzing` `#sitemap-discovery` `#web-security` `#ai-pentesting` |
| 📄 **[iFixAi: Независимый аудит и верификация автономных агентов менее чем за 120 секунд](05_security_osint_and_guardrails/ifixai.md)** | [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | `33.8k+` | `#ifixai` `#agent-auditing` `#agent-evaluation` `#llm-evaluation` `#drift-detection` `#hallucination-check` `#ai-guardrails` `#python` |
| 📄 **[Frontier Jailbreaks: Исследовательская коллекция 32 системных промптов и техник джейлбрейка для 26+ моделей](05_security_osint_and_guardrails/jailbreaks.md)** | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | `12.4k+` | `#jailbreaks` `#prompt-injection` `#red-teaming` `#ai-safety` `#guardrails` `#llm-security` `#frontier-models` |
| 📄 **[Анатомия ядра Linux и харденинг контейнеров: От Linux Insides до NCC Group](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)** | [0xAX/linux-insides](https://github.com/0xAX/linux-insides) | `33.5k+` | `#linux-kernel` `#linux-insides` `#container-security` `#ncc-group` `#namespaces` `#cgroups` `#capabilities` `#seccomp-bpf` `#kernel-hardening` `#apparmor` `#selinux` `#sandboxing` |
| 📄 **[NVIDIA OpenShell: Официальный безопасный рантайм, изоляция системных вызовов и формальная верификация политик AI-агентов](05_security_osint_and_guardrails/openshell.md)** | [NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell) | `14.7k+` | `#openshell` `#nvidia` `#agent-runtime` `#sandboxing` `#kernel-security` `#formal-verification` `#reference-monitor` `#security-guardrails` `#kubernetes` `#rust` |
| 📄 **[Pipelock: Open-Source файрвол для AI-агентов, MCP-серверов и верифицируемого Egress-контроля](05_security_osint_and_guardrails/pipelock.md)** | [luckyPipewrench/pipelock](https://github.com/luckyPipewrench/pipelock) | `830+` | `#agent-firewall` `#egress-control` `#mcp-security` `#ssrf-prevention` `#prompt-injection` `#tcb` `#mediator-receipts` `#go` `#cncf` |
| 📄 **[Anthropic Sandbox Runtime (srt): Легковесная OS-песочница для безопасной изоляции агентов и MCP-серверов](05_security_osint_and_guardrails/sandbox-runtime.md)** | [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | `6.3k+` | `#sandbox-runtime` `#srt` `#anthropic` `#claude-code` `#mcp-security` `#agent-guardrails` `#process-isolation` `#bubblewrap` `#sandbox-exec` `#network-filtering` `#appsec` |
| 📄 **[Sapper v2: Автономный легион этичного пентеста — архитектура Commander-Swarm, граф «факт-намерение» и Тест Нюйва](05_security_osint_and_guardrails/sapper-v2.md)** | [N1nEmAn/sapper-v2](https://github.com/N1nEmAn/sapper-v2) | `1.2k+` | `#sapper-v2` `#nvwabase` `#autonomous-agents` `#multi-agent` `#pentest` `#offensive-security` `#fact-intent-graph` `#commander-swarm` `#token-efficiency` `#red-teaming` `#emergence` `#python` |
| 📄 **[Cloudflare Security Audit Skill: Шестифазный агентный аудит уязвимостей с верификацией](05_security_osint_and_guardrails/security-audit-skill.md)** | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `4.6k+` | `#security-audit-skill` `#cloudflare` `#agent-skills` `#vulnerability-assessment` `#security-audit` `#sarif` `#json-findings` `#prompt-injection` `#claude-code` `#adversarial-verification` `#sandboxing` |
| 📄 **[SilentSniffer: Модульный фреймворк деанонимизации, аппаратного фингерпринтинга и аудита Web API браузеров](05_security_osint_and_guardrails/silentsniffer.md)** | [AhmadHassan-BTed/SilentSniffer](https://github.com/AhmadHassan-BTed/SilentSniffer) | `500+` | `#silentsniffer` `#browser-security` `#fingerprinting` `#de-anonymization` `#web-apis` `#hardware-telemetry` `#osint` `#cybersecurity` `#red-team` `#privacy-audit` `#javascript` |
| 📄 **[SkillSpector: Сканер безопасности и Supply-Chain аудитор агентных навыков (NVIDIA)](05_security_osint_and_guardrails/skillspector.md)** | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | `16.1k+` | `#agent-security` `#supply-chain` `#skill-scanner` `#prompt-injection` `#claude-code` `#mcp` `#nvidia` `#static-analysis` |
| 📄 **[Smokescreen: HTTP CONNECT прокси от Stripe для изоляции Egress-трафика и защиты от SSRF](05_security_osint_and_guardrails/smokescreen.md)** | [stripe/smokescreen](https://github.com/stripe/smokescreen) | `1.3k+` | `#egress-proxy` `#ssrf-prevention` `#stripe` `#go` `#network-security` `#tcb` `#dns-rebinding` `#acl` |
| 📄 **[SPACE: Платформа изолированного исполнения кода агентов в микро-ВМ Firecracker от Perplexity AI](05_security_osint_and_guardrails/space.md)** | [perplexityai/SPACE](https://github.com/perplexityai/SPACE) | `960+` | `#space` `#perplexity` `#firecracker` `#microvm` `#sandboxing` `#agentic-code-execution` `#isolation` `#rust` `#e2b-compatibility` `#warm-pools` `#security` |
| 📄 **[TCB & Reference Monitor: Полное руководство по архитектуре доверенной базы вычислений для автономных AI-агентов](05_security_osint_and_guardrails/tcb-agent-security.md)** | [ai_pentester/tcb](local://ai_pentester/tcb) | `Master-Architecture` | `#tcb` `#trusted-computing-base` `#reference-monitor` `#agent-security` `#fail-closed` `#ssrf-prevention` `#prompt-injection` `#zero-trust` `#sandboxing` `#secret-broker` |
| 📄 **[User Scanner: Профессиональный OSINT-комбайн по Email и Никнеймам](05_security_osint_and_guardrails/user-scanner.md)** | [kaifcodec/user-scanner](https://github.com/kaifcodec/user-scanner) | `4.5k+` | `#osint` `#security` `#digital-footprint` `#email-recon` `#username-scanner` `#python` |
| 📄 **[TelemetryCleaner: Удаление скрытых системных модулей телеметрии в Android через Shizuku (Binder + app_process) без Root](05_security_osint_and_guardrails/telemetry-cleaner.md)** | [Eynnzerr/TelemetryCleaner](https://github.com/Eynnzerr/TelemetryCleaner) | `940+` | `#telemetry-cleaner` `#android-security` `#privacy` `#shizuku` `#binder` `#systemhelper` `#debloat` `#kotlin` `#no-root` |
| 📄 **[Bitwarden Agent Access: Открытый протокол, CLI (aac) и E2E-туннель выдачи секретов агентам без раскрытия Vault](05_security_osint_and_guardrails/agent-access.md)** | [bitwarden/agent-access](https://github.com/bitwarden/agent-access) | `610+` | `#agent-access` `#bitwarden` `#secret-broker` `#tcb` `#noise-protocol` `#post-quantum` `#rust` `#cli` `#uniffi` `#wasm` `#mcp-security` |
| 📄 **[Shirudo: Платформа runtime-безопасности Linux на подписанных eBPF-микропатчах (upatches) и TPM-аттестации от OpenAI и Cisco](05_security_osint_and_guardrails/shirudo.md)** | [shirudo-dev/shirudo](https://github.com/shirudo-dev/shirudo) | `2.4k+` | `#shirudo` `#ebpf` `#linux-kernel` `#security` `#runtime-security` `#tpm` `#attestation` `#upatches` `#openai` `#cisco` `#containers` `#agent-security` `#c` |

### ⚡ 06. Инструменты разработчика, архитектура и нативный софт
*Профайлер GPU-памяти и LLM KV-cache (`gputaskman`), приватный локальный AI-секретарь созвонов с read-only MCP (`Yogurt`), clean-room менеджер загрузок на Rust (`Mister Download Manager`), истинно нативный кроссплатформенный рантайм на Rust от Expo (Exact), нативный GPU UI-фреймворк на чистом Rust для десктопа и агентов (Rune), адаптивный неблокирующий веб-скрапер нового поколения для LLM (Scrapling), высокоскоростная локальная диктовка голосом на базе Rust и Whisper (Hex), интерактивная TUI визуализация и навигация по кодовой базе (floorplan), персональный AI-радар новостей и MCP-брифингов (Horizon), сверхлегкие headless-браузеры на чистом Rust для AI-агентов (Moli), сетевой MITM-анализ затрат контекста LLM (cost-xray), визуальное архитектурное код-ревью AI-генераций (Whiteboard), сверхбыстрые дисковые анализаторы на Rust и GPUI (Disktree Тоби Лютке), распределенные S3 хранилища на Rust (RustFS), браузерная автоматизация (Tencent BrowserSkill) и краулеры для LLM (Crawl4AI).*

| Заметка | Репозиторий | Звёзды | Теги |
| :--- | :--- | :--- | :--- |
| 📄 **[AIHawk: Скрытный антибот-браузер и агент веб-автоматизации с поддержкой MCP (Undetected Browsing)](06_developer_tools_and_apps/ai-hawk.md)** | [feder-cr/AIHawk](https://github.com/feder-cr/AIHawk) | `31.5k+` | `#ai-hawk` `#stealth-browser` `#anti-detect` `#anti-bot-bypass` `#mcp` `#browser-agent` `#web-automation` `#computer-use` `#playwright` `#cloudflare-bypass` `#python` |
| 📄 **[Blood (Anomaly Co.): Безопасный системный язык программирования с нулевым unsafe, типизированными эффектами и self-hosting компилятором](06_developer_tools_and_apps/blood.md)** | [anomalyco/blood](https://github.com/anomalyco/blood) | `750+` | `#blood` `#anomalyco` `#systems-programming` `#programming-language` `#zero-unsafe` `#typed-effects` `#ownership` `#value-semantics` `#compiler` `#cli-tools` |
| 📄 **[Tencent BrowserSkill: Агентная автоматизация реального браузера без перехвата фокуса (Rust + Chromium Extension)](06_developer_tools_and_apps/browserskill.md)** | [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | `2.8k+` | `#browserskill` `#tencent` `#browser-automation` `#browser-agent` `#rust` `#bsk-cli` `#chromium-extension` `#human-in-the-loop` `#tab-borrowing` `#claude-code` `#cursor` |
| 📄 **[cost-xray: Прозрачный сетевой инспектор и покомпонентная атрибуция расходов контекста кодинг-агентов](06_developer_tools_and_apps/cost-xray.md)** | [tigerless-labs/cost-xray](https://github.com/tigerless-labs/cost-xray) | `2.3k+` | `#cost-xray` `#claude-code` `#codex` `#token-inspector` `#cost-analysis` `#mitmproxy` `#devtools` `#mcp` `#prompt-engineering` |
| 📄 **[Crawl4AI: Высокопроизводительный открытый веб-краулер и парсер для LLM, RAG и AI-агентов](06_developer_tools_and_apps/crawl4ai.md)** | [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | `82.8k+` | `#crawl4ai` `#web-crawler` `#web-scraping` `#llm-ready` `#markdown` `#rag` `#ai-agents` `#playwright` `#structured-extraction` `#bm25` `#docker` |
| 📄 **[Disktree: Сверхбыстрый визуализатор дискового пространства на Rust и движке GPUI от Тоби Лютке](06_developer_tools_and_apps/disktree.md)** | [tobi/disktree](https://github.com/tobi/disktree) | `660+` | `#disktree` `#tobi-lutke` `#rust` `#gpui` `#zed` `#disk-analyzer` `#treemap` `#system-tools` `#high-performance` |
| 📄 **[Exact: Истинно нативный кроссплатформенный рантайм на Rust и Contract DSL от Expo (Web, iOS, macOS, Linux)](06_developer_tools_and_apps/exact.md)** | [expo/exact](https://github.com/expo/exact) | `1.8k+` | `#exact` `#expo` `#rust` `#contract-dsl` `#hermes` `#uikit` `#appkit` `#cross-platform` `#agent-native` `#deterministic-clock` `#zero-webview` `#performance` |
| 📄 **[Fastpotify: Нативный и молниеносный клиент Spotify на Rust](06_developer_tools_and_apps/fastpotify.md)** | [crmne/fastpotify](https://github.com/crmne/fastpotify) | `1.3k+` | `#rust` `#desktop-app` `#spotify` `#egui` `#librespot` `#audio-player` |
| 📄 **[Floorplan: Интерактивная архитектурная карта кодовой базы на простом языке от Claude Code и Codex](06_developer_tools_and_apps/floorplan.md)** | [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | `1.1k+` | `#floorplan` `#codebase-visualization` `#architecture-diagram` `#claude-code` `#codex` `#developer-tools` `#onboarding` `#vibe-coding` `#javascript` |
| 📄 **[gputaskman: «htop для содержимого GPU» — декомпозиция VRAM, Spill, KV-cache и активных LLM на Windows, Linux/WSL и macOS](06_developer_tools_and_apps/gputaskman.md)** | [shanselman/gputaskman](https://github.com/shanselman/gputaskman) | `2.6k+` | `#gputaskman` `#scott-hanselman` `#gpu-monitoring` `#vram` `#kv-cache` `#nvml` `#wddm` `#amdgpu` `#llama-cpp` `#ollama` `#vllm` `#python` `#tui` |
| 📄 **[Hex: Высокоскоростная локальная диктовка голосом для macOS и Linux на чистом Rust](06_developer_tools_and_apps/hex.md)** | [anomalyco/hex](https://github.com/anomalyco/hex) | `2.4k+` | `#hex` `#voice-dictation` `#speech-to-text` `#whisper` `#local-first` `#privacy` `#rust` `#macos` `#linux` |
| 📄 **[Horizon: Персональный AI-радар новостей, интеллектуальной фильтрации инфошума и генерации дайджестов](06_developer_tools_and_apps/horizon.md)** | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | `10.3k+` | `#horizon` `#news-radar` `#llm` `#information-filtering` `#summarization` `#mcp` `#telegram` `#feishu` `#python` `#rss` `#osint` |
| 📄 **[Hyperbox: Сверхбыстрый local-first почтовый клиент на Rust + Qt 6/QML без встроенного браузера (17 мс на открытие письма)](06_developer_tools_and_apps/hyperbox.md)** | [daedlock/hyperbox](https://github.com/daedlock/hyperbox) | `2.4k+` | `#hyperbox` `#email-client` `#rust` `#qt6` `#qml` `#gpu-rendering` `#local-first` `#offline-first` `#zero-electron` `#nixos` `#desktop-app` `#gpl3` |
| 📄 **[Ladybird: По-настоящему независимый веб-браузер с собственным движком с нуля (LibWeb/LibJS, multi-process sandboxing, Rust + C++)](06_developer_tools_and_apps/ladybird.md)** | [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) | `72.9k+` | `#ladybird` `#browser` `#browser-engine` `#libweb` `#libjs` `#rust` `#cpp` `#sandboxing` `#multi-process` `#serenityos` `#web-standards` `#bsd` |
| 📄 **[Mister Download Manager (MDM): Clean-room open-source замена IDM на чистом Rust (14 крейтов, egui, BoringSSL, Torrents, MCP)](06_developer_tools_and_apps/misterdownloadmanager.md)** | [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager) | `7.7k+` | `#misterdownloadmanager` `#mdm` `#rust` `#egui` `#download-manager` `#idm-alternative` `#boringssl` `#bittorrent` `#yt-dlp` `#mcp` `#cross-platform` `#gpl3` |
| 📄 **[Moli: Сверхлегкий headless-браузер на чистом Rust для AI-агентов (Structure First, Pixels on Demand)](06_developer_tools_and_apps/moli.md)** | [lexmount/moli](https://github.com/lexmount/moli) | `6.8k+` | `#moli` `#headless-browser` `#rust` `#ai-agents` `#browser-automation` `#cdp` `#webdriver-bidi` `#playwright` `#web-scraping` `#dom-first` |
| 📄 **[MRNote (ex-MR Office): Open-Source AI-воркспейс с бесконечным канвасом, реальными Office-редакторами и MCP](06_developer_tools_and_apps/mrnote.md)** | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | `1.2k+` | `#mrnote` `#mroffice` `#workspace` `#office-editors` `#infinite-canvas` `#mcp` `#ai-workspace` `#databases` `#collaborative` `#typescript` `#electron` `#agpl` |
| 📄 **[nvdriver: Clean-room Open-Source Linux kernel драйвер для NVIDIA GPU на чистом #![no_std] Rust (CUDA, Vulkan, снятие блокировок)](06_developer_tools_and_apps/nvdriver.md)** | [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | `7.8k+` | `#nvdriver` `#rust` `#no-std` `#linux-kernel` `#nvidia` `#gpu-driver` `#cuda` `#vulkan` `#wayland` `#hbm2` `#rdma` `#systems-programming` |
| 📄 **[Obscura: Высокопроизводительный Headless-Браузер для AI-Агентов на Rust](06_developer_tools_and_apps/obscura.md)** | [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) | `23.3k+` | `#headless-browser` `#rust` `#anti-bot-bypass` `#accessibility-tree` `#web-scraping` |
| 📄 **[Oh-my-mermaid (omm): Рекурсивные интерактивные архитектурные диаграммы кодовой базы на Mermaid в Git-дереве .omm/](06_developer_tools_and_apps/oh-my-mermaid.md)** | [oh-my-mermaid/oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid) | `3.5k+` | `#oh-my-mermaid` `#omm` `#mermaid` `#codebase-visualization` `#architecture-diagrams` `#claude-code` `#agent-skills` `#cli` `#documentation` `#typescript` |
| 📄 **[Anthropic Rattle: Зависимо-типизированный Rust-подобный системный язык и AnTT для сквозной формальной верификации до x86-64](06_developer_tools_and_apps/rattle.md)** | [anthropics/rattle](https://github.com/anthropics/rattle) | `24.2k+` | `#rattle` `#anthropic` `#formal-verification` `#dependent-types` `#antt` `#rust-like` `#compiler` `#x86-64` `#proof-assistant` `#lean` `#mathlib` `#systems-programming` `#apache-2` |
| 📄 **[Reverse API Engineer (RAE): Автоматический реверс-инжиниринг любого сайта в типизированный API-клиент, CLI и MCP-сервер](06_developer_tools_and_apps/reverse-api-engineer.md)** | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | `9.5k+` | `#reverse-api-engineer` `#rae` `#api-client` `#reverse-engineering` `#har` `#mcp-generator` `#playwright` `#chrome-devtools` `#claude-code` `#codex` `#opencode` `#ollama` `#python` `#mit` |
| 📄 **[RuanYF Weekly: Инженерный феномен технологического дайджеста открытого ПО (104k+ ★)](06_developer_tools_and_apps/ruanyf-weekly.md)** | [ruanyf/weekly](https://github.com/ruanyf/weekly) | `104k+` | `#ruanyf-weekly` `#tech-digest` `#open-source-curation` `#developer-tools` `#engineering-ecosystem` `#curated-list` `#community-driven` |
| 📄 **[Rune: Нативный GPU UI-фреймворк на чистом Rust — архитектура Uber-Quad, аналитические пружины и headless-агенты](06_developer_tools_and_apps/rune.md)** | [anomalyco/rune](https://github.com/anomalyco/rune) | `4.1k+` | `#rune` `#rust` `#ui-framework` `#gpu-rendering` `#wgpu` `#wgsl` `#taffy` `#springs` `#headless-testing` `#coding-agents` `#oklch` `#cross-platform` |
| 📄 **[RustFS: Высокопроизводительное распределенное S3-совместимое объектное хранилище на Rust](06_developer_tools_and_apps/rustfs.md)** | [rustfs/rustfs](https://github.com/rustfs/rustfs) | `33.0k+` | `#rustfs` `#object-storage` `#s3-compatible` `#rust` `#distributed-systems` `#minio-alternative` `#iceberg` `#storage-engine` `#high-performance` |
| 📄 **[Scrapling: Сверхбыстрый антидетект-фреймворк веб-скрейпинга и парсинга с нативным MCP-сервером](06_developer_tools_and_apps/scrapling.md)** | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | `91.4k+` | `#scrapling` `#web-scraping` `#anti-detect` `#stealth` `#mcp` `#playwright` `#adaptive-selectors` `#cloudflare-bypass` `#python` |
| 📄 **[System Design 101: Визуальная энциклопедия архитектуры распределенных систем (ByteByteGo)](06_developer_tools_and_apps/system-design-101.md)** | [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | `88.6k+` | `#system-design` `#distributed-systems` `#architecture` `#microservices` `#databases` `#caching` `#bytebytego` `#visual-guide` |
| 📄 **[TailRemote: 0.5 МБ нативный remote desktop хост на C (120fps HEVC over P2P WebRTC) для macOS, Windows и Linux поверх Tailscale / LAN](06_developer_tools_and_apps/tailremote.md)** | [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | `9.8k+` | `#tailremote` `#remote-desktop` `#webrtc` `#hevc` `#tailscale` `#wireguard` `#c` `#low-latency` `#p2p` `#zero-electron` `#hyprland` `#agpl` |
| 📄 **[Whiteboard: Интерактивный архитектурный холст для визуального код-ревью AI-генераций](06_developer_tools_and_apps/whiteboard.md)** | [devdotfast/whiteboard](https://github.com/devdotfast/whiteboard) | `1.1k+` | `#whiteboard` `#ai-code-review` `#code-diff` `#visual-architecture` `#pull-requests` `#claude-code` `#cursor` `#typescript` `#devtools` |
| 📄 **[Yogurt: Приватный open-source AI-секретарь для созвонов (whisper.cpp + llama.cpp + read-only MCP) без бота в звонке](06_developer_tools_and_apps/yogurt.md)** | [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) | `850+` | `#yogurt` `#frigade` `#meeting-notes` `#whisper-cpp` `#llama-cpp` `#local-ai` `#privacy` `#electron` `#mcp` `#transcription` `#mit` |
| 📄 **[Kiri: Сверхлёгкий контейнерный рантайм на Rust с запуском за 2.5 мс для macOS, Windows и Linux](06_developer_tools_and_apps/kiri.md)** | [libracoder/kiri](https://github.com/libracoder/kiri) | `3.1k+` | `#kiri` `#rust` `#containers` `#docker` `#oci` `#virtualization` `#kubernetes` `#vsock` `#clone3` `#linux-kernel` `#cross-platform` |
| 📄 **[unkernel: Настоящее ядро Linux 7.x, скомпилированное в WebAssembly, с реальным MMU и aarch64→Wasm JIT](06_developer_tools_and_apps/unkernel.md)** | [pithings/unkernel](https://github.com/pithings/unkernel) | `1.0k+` | `#unkernel` `#linux-kernel` `#webassembly` `#zig` `#mmu` `#jit` `#aarch64` `#jspi` `#vsock` `#cross-platform` `#typescript` |
| 📄 **[Motty: Нативный десктопный SSH/SFTP/VNC/RDP клиент с порт-форвардингом и AI/MCP на Go (без WebView)](06_developer_tools_and_apps/motty.md)** | [t8y2/motty](https://github.com/t8y2/motty) | `2.2k+` | `#motty` `#go` `#viva` `#ssh` `#sftp` `#vnc` `#rdp` `#port-forwarding` `#ai-assistant` `#mcp` `#desktop-app` `#zero-webview` |
| 📄 **[ytm-rs: Нативный клиент YouTube Music на чистом Rust (egui + rodio) без Electron](06_developer_tools_and_apps/ytm-rs.md)** | [grapedjuice/ytm-rs](https://github.com/grapedjuice/ytm-rs) | `1.2k+` | `#ytm-rs` `#rust` `#egui` `#rodio` `#desktop-app` `#youtube-music` `#audio-player` `#sponsorblock` `#zero-electron` `#cross-platform` |

---

## 🏷️ Облако тегов (Tag Index)

* **`#30u30`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#a11y`** (2): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md), [Astryx](02_agent_runtimes_and_harnesses/astryx.md)
* **`#a2a`** (1): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md)
* **`#aacr-bench`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#aarch64`** (1): [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#abliteration`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#academic-research`** (2): [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md), [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md)
* **`#accessibility`** (2): [Astryx](02_agent_runtimes_and_harnesses/astryx.md), [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#accessibility-api`** (1): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md)
* **`#accessibility-tree`** (2): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md), [Obscura](06_developer_tools_and_apps/obscura.md)
* **`#acl`** (1): [Smokescreen](05_security_osint_and_guardrails/smokescreen.md)
* **`#action-execution`** (1): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md)
* **`#action-fusion`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#active-learning`** (2): [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md), [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md)
* **`#adaptive-selectors`** (1): [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#addy-osmani`** (1): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md)
* **`#adhd`** (1): [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md)
* **`#adversarial-defense`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#adversarial-verification`** (1): [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#agent-access`** (1): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#agent-architecture`** (1): [Learn Harness Engineering (Курс WalkingLabs](02_agent_runtimes_and_harnesses/learn-harness-engineering.md)
* **`#agent-auditing`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#agent-collaboration`** (1): [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#agent-control-surface`** (1): [T3 Code](02_agent_runtimes_and_harnesses/t3code.md)
* **`#agent-desktop`** (1): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md)
* **`#agent-ecosystem`** (1): [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md)
* **`#agent-environment`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#agent-evals`** (1): [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md)
* **`#agent-evaluation`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#agent-eyes`** (1): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md)
* **`#agent-firewall`** (1): [Pipelock](05_security_osint_and_guardrails/pipelock.md)
* **`#agent-guardrails`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#agent-harness`** (5): [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md), [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md), [Harness²](02_agent_runtimes_and_harnesses/harness2.md), [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md), [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#agent-hybrid`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#agent-memory`** (4): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md), [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md), [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#agent-native`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#agent-orchestration`** (5): [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md), [Google AX](02_agent_runtimes_and_harnesses/google-ax.md), [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md)
* **`#agent-passport`** (1): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md)
* **`#agent-proxy`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#agent-reach`** (1): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md)
* **`#agent-ready`** (1): [Astryx](02_agent_runtimes_and_harnesses/astryx.md)
* **`#agent-review`** (1): [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md)
* **`#agent-runtime`** (5): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md), [Harness²](02_agent_runtimes_and_harnesses/harness2.md), [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md), [Univer](02_agent_runtimes_and_harnesses/univer.md), [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md)
* **`#agent-sandbox`** (4): [Dormice](02_agent_runtimes_and_harnesses/dormice.md), [Monty](02_agent_runtimes_and_harnesses/monty.md), [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md), [Coop](05_security_osint_and_guardrails/coop.md)
* **`#agent-sandboxes`** (1): [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md)
* **`#agent-security`** (5): [ArcBox](02_agent_runtimes_and_harnesses/arcbox.md), [BLA](05_security_osint_and_guardrails/bla.md), [Shirudo](05_security_osint_and_guardrails/shirudo.md), [SkillSpector](05_security_osint_and_guardrails/skillspector.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#agent-skill`** (1): [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md)
* **`#agent-skills`** (18): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md), [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md), [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md), [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md), [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md), [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md), [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md), [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md), [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md), [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md), [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md), [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#agent-substrate`** (1): [Google AX](02_agent_runtimes_and_harnesses/google-ax.md)
* **`#agent-to-agent`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#agent-tools`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#agent-workforce`** (1): [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md)
* **`#agent-workspace`** (1): [OpenDots](02_agent_runtimes_and_harnesses/opendots.md)
* **`#agentic-code-execution`** (1): [SPACE](05_security_osint_and_guardrails/space.md)
* **`#agentic-rag`** (1): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md)
* **`#agentic-security`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#agents`** (1): [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md)
* **`#ai-agent`** (2): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md)
* **`#ai-agent-book`** (1): [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md)
* **`#ai-agents`** (9): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md), [Atlas](02_agent_runtimes_and_harnesses/atlas.md), [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md), [Learn Harness Engineering (Курс WalkingLabs](02_agent_runtimes_and_harnesses/learn-harness-engineering.md), [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md), [Ghost Security](05_security_osint_and_guardrails/ghost-security.md), [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md), [Moli](06_developer_tools_and_apps/moli.md)
* **`#ai-assistant`** (2): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [Motty](06_developer_tools_and_apps/motty.md)
* **`#ai-code-review`** (1): [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#ai-coding`** (4): [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md), [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md), [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#ai-coworkers`** (1): [OpenDots](02_agent_runtimes_and_harnesses/opendots.md)
* **`#ai-engineering`** (5): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [Capstone Roadmap](00_strategy_and_roadmaps/capstone-engineering-roadmap.md), [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md), [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md)
* **`#ai-gateway`** (2): [Experiential](02_agent_runtimes_and_harnesses/experiential.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#ai-guardrails`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#ai-hawk`** (1): [AIHawk](06_developer_tools_and_apps/ai-hawk.md)
* **`#ai-infra-book`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#ai-infrastructure`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#ai-memory`** (1): [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md)
* **`#ai-ml-pentest`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#ai-network-skill`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#ai-pentesting`** (2): [ARTEX](05_security_osint_and_guardrails/artex.md), [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#ai-safety`** (1): [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md)
* **`#ai-science`** (1): [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md)
* **`#ai-security`** (1): [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md)
* **`#ai-tutor`** (1): [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md)
* **`#alex-xu`** (1): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md)
* **`#alibaba`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#alignment`** (1): [GPT-5.6 Instruct](05_security_osint_and_guardrails/gpt-5.6-instruct.md)
* **`#alphafold`** (1): [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md)
* **`#alphaxiv`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#amdgpu`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#android`** (1): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md)
* **`#android-security`** (2): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md), [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#annotations`** (1): [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md)
* **`#answer-me-with-html`** (1): [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md)
* **`#anthropic`** (3): [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md), [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md), [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#anti-ai-slop`** (1): [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md)
* **`#anti-bot`** (1): [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md)
* **`#anti-bot-bypass`** (2): [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [Obscura](06_developer_tools_and_apps/obscura.md)
* **`#anti-censorship`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#anti-detect`** (4): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md), [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#anti-rationalization`** (1): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md)
* **`#anti-reverse-engineering`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#anti-slop`** (3): [Heretic](01_llm_architecture_and_training/heretic.md), [Astryx](02_agent_runtimes_and_harnesses/astryx.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#antigravity`** (4): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md), [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#anymodelbot`** (1): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md)
* **`#api-catalog`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#api-gateway`** (1): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md)
* **`#api-proxy`** (1): [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md)
* **`#apk-reverse`** (1): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md)
* **`#apparmor`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#appkit`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#apple-silicon`** (1): [Kev](01_llm_architecture_and_training/kev.md)
* **`#appsec`** (4): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md), [Coop](05_security_osint_and_guardrails/coop.md), [Ghost Security](05_security_osint_and_guardrails/ghost-security.md), [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#ara`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#arbitrary-rank-ablation`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#architecture`** (2): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md), [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#architecture-diagram`** (1): [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#artex`** (1): [ARTEX](05_security_osint_and_guardrails/artex.md)
* **`#arxiv`** (5): [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md), [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md), [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md), [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md), [PRAXIST](04_scientific_research_and_discovery/praxist.md)
* **`#assembly`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#ast`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#ast-analysis`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#ast-merge`** (1): [Atlas](02_agent_runtimes_and_harnesses/atlas.md)
* **`#astryx`** (1): [Astryx](02_agent_runtimes_and_harnesses/astryx.md)
* **`#attack-graph`** (1): [ARTEX](05_security_osint_and_guardrails/artex.md)
* **`#attestation`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#audio-player`** (2): [Fastpotify](06_developer_tools_and_apps/fastpotify.md), [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#audit`** (1): [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md)
* **`#audit-harness`** (1): [Learn Harness Engineering (Курс WalkingLabs](02_agent_runtimes_and_harnesses/learn-harness-engineering.md)
* **`#authorized-testing`** (1): [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#auto-harness`** (1): [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#auto-research`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#autogen`** (1): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md)
* **`#autoharness`** (1): [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md)
* **`#autonomous-agents`** (3): [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md), [OpenDots](02_agent_runtimes_and_harnesses/opendots.md), [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#autonomous-research`** (2): [Capstone Roadmap](00_strategy_and_roadmaps/capstone-engineering-roadmap.md), [PRAXIST](04_scientific_research_and_discovery/praxist.md)
* **`#autoraters`** (1): [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#autoresearch`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#avx2`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#awesome-jev`** (1): [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md)
* **`#aws`** (1): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md)
* **`#background-tasks`** (1): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md)
* **`#bare-metal`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#benchmark`** (1): [Harness²](02_agent_runtimes_and_harnesses/harness2.md)
* **`#bilibili`** (1): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md)
* **`#binder`** (1): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#biology`** (1): [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md)
* **`#bittorrent`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#bitwarden`** (1): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#bla`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#blitz`** (1): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md)
* **`#bm25`** (3): [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md), [XERJ](03_knowledge_graphs_and_ontologies/xerj.md), [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#bojie-li`** (2): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md), [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md)
* **`#boringssl`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#browser-agent`** (3): [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#browser-agents`** (1): [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md)
* **`#browser-automation`** (6): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md), [n8n Nod](02_agent_runtimes_and_harnesses/nod.md), [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md), [Moli](06_developer_tools_and_apps/moli.md)
* **`#browser-engine`** (1): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md)
* **`#browser-security`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#browser-use`** (1): [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md)
* **`#browserskill`** (1): [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#bsk-cli`** (1): [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#bubblewrap`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#bug-bounty`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#built-in-ai`** (1): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#bun`** (1): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md)
* **`#burp-alternative`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#byok`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#bytebytego`** (2): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md), [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#c`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#c-library`** (1): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md)
* **`#caching`** (1): [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#canvas`** (2): [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md), [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#capabilities`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#capstone-project`** (1): [Capstone Roadmap](00_strategy_and_roadmaps/capstone-engineering-roadmap.md)
* **`#career-roadmap`** (2): [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md)
* **`#catalog`** (1): [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md)
* **`#catastrophic-forgetting`** (1): [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#ccbaga`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#cdp`** (2): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md), [Moli](06_developer_tools_and_apps/moli.md)
* **`#cgroups`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#chat-copilot`** (1): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md)
* **`#checkpoint-restore`** (1): [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md)
* **`#chemistry`** (1): [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md)
* **`#cheng-lou`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#chrome-devtools`** (1): [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md)
* **`#chrome-devtools-mcp`** (1): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md)
* **`#chromium-extension`** (1): [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#cisco`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#citation-audit`** (1): [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md)
* **`#citation-verification`** (1): [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md)
* **`#claude-cage`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#claude-code`** (44): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md), [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md), [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md), [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md), [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md), [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md), [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md), [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md), [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md), [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md), [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md), [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md), [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md), [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md), [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md), [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md), [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md), [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md), [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md), [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md), [Coop](05_security_osint_and_guardrails/coop.md), [Ghost Security](05_security_osint_and_guardrails/ghost-security.md), [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md), [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md), [SkillSpector](05_security_osint_and_guardrails/skillspector.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md), [cost-xray](06_developer_tools_and_apps/cost-xray.md), [Floorplan](06_developer_tools_and_apps/floorplan.md), [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#claude-cowork`** (1): [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md)
* **`#claude-plugin`** (1): [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md)
* **`#claude-plugins`** (1): [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md)
* **`#claude-skills`** (1): [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#clean-code`** (1): [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md)
* **`#cli`** (3): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md), [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#clm`** (1): [CLM](01_llm_architecture_and_training/clm.md)
* **`#clone3`** (1): [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#cloudflare`** (2): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md), [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#cloudflare-bypass`** (3): [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#cloudflare-workers`** (1): [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md)
* **`#cluster-runtime`** (1): [Google AX](02_agent_runtimes_and_harnesses/google-ax.md)
* **`#cncf`** (1): [Pipelock](05_security_osint_and_guardrails/pipelock.md)
* **`#code-audit`** (1): [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#code-diff`** (1): [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#code-execution`** (1): [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md)
* **`#code-mode`** (1): [Monty](02_agent_runtimes_and_harnesses/monty.md)
* **`#code-property-graph`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#code-reduction`** (1): [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md)
* **`#code-review`** (5): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md), [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md), [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md)
* **`#code-search`** (1): [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md)
* **`#codebase-visualization`** (1): [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#codex`** (23): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md), [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md), [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md), [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md), [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md), [Harness²](02_agent_runtimes_and_harnesses/harness2.md), [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md), [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md), [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md), [Coop](05_security_osint_and_guardrails/coop.md), [cost-xray](06_developer_tools_and_apps/cost-xray.md), [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#codex-cli`** (1): [GPT-5.6 Instruct](05_security_osint_and_guardrails/gpt-5.6-instruct.md)
* **`#coding-agents`** (8): [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md), [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md), [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md), [XERJ](03_knowledge_graphs_and_ontologies/xerj.md), [Rune](06_developer_tools_and_apps/rune.md)
* **`#commander-swarm`** (1): [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#community-driven`** (1): [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#computer-use`** (4): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md), [n8n Nod](02_agent_runtimes_and_harnesses/nod.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md)
* **`#container-density`** (1): [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md)
* **`#container-security`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#containers`** (3): [ArcBox](02_agent_runtimes_and_harnesses/arcbox.md), [Shirudo](05_security_osint_and_guardrails/shirudo.md), [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#context-compression`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#context-engineering`** (4): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md), [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md), [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md)
* **`#context-handoff`** (1): [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md)
* **`#continual-learning`** (3): [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md), [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md), [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#continuous-evolution`** (1): [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md)
* **`#contract-dsl`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#contrastive-learning`** (1): [CLM](01_llm_architecture_and_training/clm.md)
* **`#coop`** (1): [Coop](05_security_osint_and_guardrails/coop.md)
* **`#copilot`** (1): [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#copilotkit`** (1): [OpenDots](02_agent_runtimes_and_harnesses/opendots.md)
* **`#copy-on-write`** (1): [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md)
* **`#core-bench`** (1): [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md)
* **`#cost-analysis`** (1): [cost-xray](06_developer_tools_and_apps/cost-xray.md)
* **`#cost-optimization`** (2): [Experiential](02_agent_runtimes_and_harnesses/experiential.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#cost-xray`** (1): [cost-xray](06_developer_tools_and_apps/cost-xray.md)
* **`#counter-rea`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#crawl4ai`** (1): [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#credential-offloading`** (1): [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#cross-platform`** (6): [Exact](06_developer_tools_and_apps/exact.md), [Kiri](06_developer_tools_and_apps/kiri.md), [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md), [Rune](06_developer_tools_and_apps/rune.md), [unkernel](06_developer_tools_and_apps/unkernel.md), [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#css`** (1): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#cuda`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#curated-list`** (3): [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md), [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#cursor`** (15): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md), [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md), [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md), [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md), [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md), [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md), [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md), [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#cybersecurity`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#dast`** (1): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md)
* **`#data-visualization`** (2): [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md), [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md)
* **`#database-sharding`** (1): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md)
* **`#databases`** (1): [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#datalog`** (1): [Semantica AGI](03_knowledge_graphs_and_ontologies/semantica.md)
* **`#de-anonymization`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#debloat`** (1): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#decentralized-agents`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#decision-engine`** (1): [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md)
* **`#decision-intelligence`** (1): [Semantica AGI](03_knowledge_graphs_and_ontologies/semantica.md)
* **`#decision-making`** (1): [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#declarative-workflows`** (1): [Google AX](02_agent_runtimes_and_harnesses/google-ax.md)
* **`#decompilation`** (1): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md)
* **`#deduplication`** (1): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md)
* **`#deep-learning`** (3): [30u30](01_llm_architecture_and_training/30u30.md), [LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md), [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md)
* **`#deep-research`** (2): [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md), [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md)
* **`#deepseek`** (1): [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md)
* **`#deepseek-r1`** (1): [Reasoning from Scratch (Себастьян Рашка](01_llm_architecture_and_training/reasoning-from-scratch.md)
* **`#deeptutor`** (1): [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md)
* **`#deno`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#design-audit`** (1): [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#design-md`** (1): [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#design-quality`** (1): [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md)
* **`#design-system`** (4): [Astryx](02_agent_runtimes_and_harnesses/astryx.md), [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#design-systems`** (1): [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md)
* **`#desktop-app`** (3): [Fastpotify](06_developer_tools_and_apps/fastpotify.md), [Motty](06_developer_tools_and_apps/motty.md), [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#desktop-automation`** (1): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md)
* **`#deterministic-clock`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#deterministic-engineering`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#developer-tools`** (3): [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md), [Floorplan](06_developer_tools_and_apps/floorplan.md), [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#devin-alternative`** (1): [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md)
* **`#devops`** (1): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md)
* **`#devops-exercises`** (1): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md)
* **`#devtools`** (3): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [cost-xray](06_developer_tools_and_apps/cost-xray.md), [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#diagrams`** (1): [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md)
* **`#differentiable-programming`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#digger`** (1): [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md)
* **`#digital-footprint`** (1): [User Scanner](05_security_osint_and_guardrails/user-scanner.md)
* **`#direct-logits`** (2): [Laya](01_llm_architecture_and_training/laya.md), [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#disciplined-engineering`** (1): [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md)
* **`#disk-analyzer`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#disktree`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#distributed-inference`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#distributed-systems`** (3): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md), [RustFS](06_developer_tools_and_apps/rustfs.md), [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#distributed-training`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#dns-poisoning`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#dns-rebinding`** (1): [Smokescreen](05_security_osint_and_guardrails/smokescreen.md)
* **`#docker`** (4): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md), [Dormice](02_agent_runtimes_and_harnesses/dormice.md), [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md), [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#docker-agent`** (1): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md)
* **`#docker-sandbox`** (1): [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md)
* **`#docs`** (1): [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#dom-first`** (1): [Moli](06_developer_tools_and_apps/moli.md)
* **`#download-manager`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#dpo`** (2): [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [MiniMind](01_llm_architecture_and_training/minimind.md)
* **`#drift-detection`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#drug-discovery`** (1): [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md)
* **`#dsh-superagent`** (1): [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md)
* **`#durable-objects`** (1): [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md)
* **`#dynamic-routing`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#dynamic-workers`** (1): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md)
* **`#e2b-compatibility`** (1): [SPACE](05_security_osint_and_guardrails/space.md)
* **`#e2b-compatible`** (1): [Dormice](02_agent_runtimes_and_harnesses/dormice.md)
* **`#ebpf`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#edge-ai`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#edge0`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#edr-evasion`** (1): [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#education`** (2): [LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md), [OpenMAIC](02_agent_runtimes_and_harnesses/openmaic.md)
* **`#efficiency`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#egm`** (1): [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md)
* **`#egress-control`** (1): [Pipelock](05_security_osint_and_guardrails/pipelock.md)
* **`#egress-proxy`** (1): [Smokescreen](05_security_osint_and_guardrails/smokescreen.md)
* **`#egui`** (3): [Fastpotify](06_developer_tools_and_apps/fastpotify.md), [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md), [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#electricsql`** (1): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md)
* **`#electron`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#elephant-goldfish-model`** (1): [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md)
* **`#email-recon`** (1): [User Scanner](05_security_osint_and_guardrails/user-scanner.md)
* **`#embeddings`** (1): [CLM](01_llm_architecture_and_training/clm.md)
* **`#emergence`** (1): [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#engineering-ecosystem`** (1): [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#engineering-mentorship`** (1): [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md)
* **`#enterprise-ai`** (3): [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md), [Google AX](02_agent_runtimes_and_harnesses/google-ax.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md)
* **`#enterprise-data`** (1): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md)
* **`#enterprise-guardrails`** (1): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md)
* **`#envoymesh`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#episodic-memory`** (1): [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md)
* **`#evals`** (1): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#evaluation`** (2): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md)
* **`#evenfire`** (1): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md)
* **`#evidence-based`** (1): [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md)
* **`#evidence-ledger`** (1): [PRAXIST](04_scientific_research_and_discovery/praxist.md)
* **`#evidence-retrieval`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#evolutionary-search`** (1): [PRAXIST](04_scientific_research_and_discovery/praxist.md)
* **`#exact`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#experience-replay`** (1): [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#experiential`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#experiment-tracking`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#exploit-development`** (1): [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#expo`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#faang-interview`** (1): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md)
* **`#fact-intent-graph`** (1): [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#fail-closed`** (1): [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#fallback-routing`** (1): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md)
* **`#fast-anything`** (1): [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md)
* **`#fastmcp`** (1): [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md)
* **`#feishu`** (2): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#ffi`** (1): [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md)
* **`#fine-tuning`** (1): [LLM-Master](01_llm_architecture_and_training/llm-master.md)
* **`#fingerprint-chromium`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#fingerprinting`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#firecracker`** (1): [SPACE](05_security_osint_and_guardrails/space.md)
* **`#floorplan`** (1): [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#formal-verification`** (1): [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md)
* **`#formatting`** (1): [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md)
* **`#fp32`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#fq-book`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#frigade`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#from-scratch`** (3): [30u30](01_llm_architecture_and_training/30u30.md), [LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md), [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#frontend`** (3): [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#frontend-design`** (1): [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md)
* **`#frontier-models`** (1): [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md)
* **`#fuzzing`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#gemini`** (1): [Harness²](02_agent_runtimes_and_harnesses/harness2.md)
* **`#gfw`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#ggml`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#ghost-security`** (1): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md)
* **`#git-diff`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#git-integration`** (1): [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md)
* **`#git-worktrees`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#github`** (2): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md), [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#go`** (11): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md), [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md), [Google AX](02_agent_runtimes_and_harnesses/google-ax.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md), [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md), [ARTEX](05_security_osint_and_guardrails/artex.md), [Ghost Security](05_security_osint_and_guardrails/ghost-security.md), [Pipelock](05_security_osint_and_guardrails/pipelock.md), [Smokescreen](05_security_osint_and_guardrails/smokescreen.md), [Motty](06_developer_tools_and_apps/motty.md)
* **`#google`** (1): [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md)
* **`#google-ax`** (2): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md), [Google AX](02_agent_runtimes_and_harnesses/google-ax.md)
* **`#google-chrome`** (2): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#google-labs`** (1): [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#google-research`** (2): [Harness²](02_agent_runtimes_and_harnesses/harness2.md), [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#gpl3`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#gpu-monitoring`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#gpu-rendering`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#gpui`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#gputaskman`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#graph-database`** (1): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md)
* **`#graph-search`** (1): [XERJ](03_knowledge_graphs_and_ontologies/xerj.md)
* **`#graphrag`** (1): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md)
* **`#grpo`** (2): [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md), [Reasoning from Scratch (Себастьян Рашка](01_llm_architecture_and_training/reasoning-from-scratch.md)
* **`#guardrails`** (3): [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md), [GPT-5.6 Instruct](05_security_osint_and_guardrails/gpt-5.6-instruct.md), [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md)
* **`#gvisor`** (2): [Dormice](02_agent_runtimes_and_harnesses/dormice.md), [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md)
* **`#gvisor-tap-vsock`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#hackernews`** (1): [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md)
* **`#hallmark`** (1): [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md)
* **`#hallucination-check`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#handwired`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#harbor`** (1): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md)
* **`#hardware-constraints`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#hardware-telemetry`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#harness-engineering`** (2): [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md), [Learn Harness Engineering (Курс WalkingLabs](02_agent_runtimes_and_harnesses/learn-harness-engineering.md)
* **`#harness2`** (1): [Harness²](02_agent_runtimes_and_harnesses/harness2.md)
* **`#headless-browser`** (3): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md), [Moli](06_developer_tools_and_apps/moli.md), [Obscura](06_developer_tools_and_apps/obscura.md)
* **`#headless-testing`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#heretic`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#hermes`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#hex`** (1): [Hex](06_developer_tools_and_apps/hex.md)
* **`#heydamir`** (1): [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#high-availability`** (1): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md)
* **`#high-performance`** (3): [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md), [Disktree](06_developer_tools_and_apps/disktree.md), [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#hindsight`** (1): [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md)
* **`#hitl`** (2): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#hkuds`** (1): [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md)
* **`#honeypot`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#horizon`** (1): [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#html`** (1): [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md)
* **`#html-reporting`** (1): [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md)
* **`#human-agent-society`** (1): [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#human-in-the-loop`** (8): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [n8n Nod](02_agent_runtimes_and_harnesses/nod.md), [OpenDots](02_agent_runtimes_and_harnesses/opendots.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md), [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md), [ARTEX](05_security_osint_and_guardrails/artex.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#humanlayer`** (1): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md)
* **`#huntproxy`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#hybrid-search`** (2): [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md), [XERJ](03_knowledge_graphs_and_ontologies/xerj.md)
* **`#hydradb`** (1): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md)
* **`#iceberg`** (1): [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#identity-vault`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#idle-zero-cost`** (1): [Dormice](02_agent_runtimes_and_harnesses/dormice.md)
* **`#idm-alternative`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#ifixai`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#ilya-sutskever`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#impeccable`** (1): [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md)
* **`#improve`** (1): [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#inference-optimization`** (3): [Laya](01_llm_architecture_and_training/laya.md), [llm.asm](01_llm_architecture_and_training/llm-asm.md), [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#inference-scaling`** (1): [Reasoning from Scratch (Себастьян Рашка](01_llm_architecture_and_training/reasoning-from-scratch.md)
* **`#infonce`** (1): [CLM](01_llm_architecture_and_training/clm.md)
* **`#information-filtering`** (1): [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#information-theory`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#intent-routing`** (1): [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#interactive-learning`** (1): [OpenMAIC](02_agent_runtimes_and_harnesses/openmaic.md)
* **`#interview-prep`** (3): [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md)
* **`#ipfs`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#isolation`** (2): [Coop](05_security_osint_and_guardrails/coop.md), [SPACE](05_security_osint_and_guardrails/space.md)
* **`#jadx`** (1): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md)
* **`#jailbreak-analysis`** (1): [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md)
* **`#jailbreak-testing`** (1): [GPT-5.6 Instruct](05_security_osint_and_guardrails/gpt-5.6-instruct.md)
* **`#jailbreaks`** (1): [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md)
* **`#janestreet`** (1): [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md)
* **`#jaredpalmer`** (1): [Kev](01_llm_architecture_and_training/kev.md)
* **`#javascript`** (2): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md), [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#jev`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#jev-chat-jarvis`** (1): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md)
* **`#jev-ecosystem`** (1): [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md)
* **`#jev-ultrafast`** (1): [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md)
* **`#jit`** (1): [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#jiuwenswarm`** (1): [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#json-findings`** (1): [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#jspi`** (1): [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#jupyter`** (3): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md)
* **`#kernel-hardening`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#kernel-security`** (1): [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md)
* **`#kev`** (1): [Kev](01_llm_architecture_and_training/kev.md)
* **`#kiri`** (1): [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#kitesurf`** (1): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md)
* **`#knowledge-base`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#knowledge-graphs`** (3): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md), [Semantica AGI](03_knowledge_graphs_and_ontologies/semantica.md), [Utopia](03_knowledge_graphs_and_ontologies/utopia.md)
* **`#knowledge-vault`** (1): [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md)
* **`#knowledge-work`** (1): [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md)
* **`#kolmogorov-complexity`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#kotlin`** (2): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md), [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#kubernetes`** (3): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md), [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md), [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#kubernetes-for-agents`** (1): [Google AX](02_agent_runtimes_and_harnesses/google-ax.md)
* **`#kv-cache`** (3): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md), [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md), [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#last30days`** (1): [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md)
* **`#latent-moe`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#latex`** (2): [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md), [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#laya`** (1): [Laya](01_llm_architecture_and_training/laya.md)
* **`#learning-roadmap`** (2): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [Capstone Roadmap](00_strategy_and_roadmaps/capstone-engineering-roadmap.md)
* **`#lethal-trifecta`** (1): [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#librespot`** (1): [Fastpotify](06_developer_tools_and_apps/fastpotify.md)
* **`#lifelong-learning`** (2): [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md), [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md)
* **`#lightweight-models`** (1): [MiniMind](01_llm_architecture_and_training/minimind.md)
* **`#lima`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#line-level-precision`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#linting`** (1): [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md)
* **`#linux`** (2): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md), [Hex](06_developer_tools_and_apps/hex.md)
* **`#linux-insides`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#linux-kernel`** (4): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md), [Shirudo](05_security_osint_and_guardrails/shirudo.md), [Kiri](06_developer_tools_and_apps/kiri.md), [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#literature-review`** (1): [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#llama-cpp`** (2): [gputaskman](06_developer_tools_and_apps/gputaskman.md), [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#llama-cpp-benchmark`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#llm`** (5): [LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md), [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [Heretic](01_llm_architecture_and_training/heretic.md), [MiniMind](01_llm_architecture_and_training/minimind.md), [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#llm-asm`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#llm-evaluation`** (1): [iFixAi](05_security_osint_and_guardrails/ifixai.md)
* **`#llm-infra`** (1): [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md)
* **`#llm-master`** (1): [LLM-Master](01_llm_architecture_and_training/llm-master.md)
* **`#llm-ready`** (1): [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#llm-roadmap`** (1): [LLM-Master](01_llm_architecture_and_training/llm-master.md)
* **`#llm-security`** (2): [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md), [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md)
* **`#llms`** (1): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md)
* **`#local-ai`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#local-first`** (5): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md), [Utopia](03_knowledge_graphs_and_ontologies/utopia.md), [Hex](06_developer_tools_and_apps/hex.md)
* **`#local-llm`** (1): [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#local-rag`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#local-training`** (1): [Kev](01_llm_architecture_and_training/kev.md)
* **`#long-term-memory`** (1): [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md)
* **`#loop-breaker`** (1): [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#loopforge`** (1): [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md)
* **`#lora`** (2): [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [MiniMind](01_llm_architecture_and_training/minimind.md)
* **`#lsp`** (1): [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md)
* **`#macbook`** (1): [Kev](01_llm_architecture_and_training/kev.md)
* **`#machine-learning`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#macos`** (1): [Hex](06_developer_tools_and_apps/hex.md)
* **`#magpie`** (1): [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#markdown`** (1): [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#material-design`** (1): [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md)
* **`#matmul`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#mcp`** (35): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md), [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md), [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md), [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md), [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md), [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md), [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md), [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md), [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md), [Learn Harness Engineering (Курс WalkingLabs](02_agent_runtimes_and_harnesses/learn-harness-engineering.md), [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [Monid](02_agent_runtimes_and_harnesses/monid.md), [n8n Nod](02_agent_runtimes_and_harnesses/nod.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md), [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md), [Utopia](03_knowledge_graphs_and_ontologies/utopia.md), [XERJ](03_knowledge_graphs_and_ontologies/xerj.md), [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md), [ARTEX](05_security_osint_and_guardrails/artex.md), [BLA](05_security_osint_and_guardrails/bla.md), [Ghost Security](05_security_osint_and_guardrails/ghost-security.md), [HuntProxy](05_security_osint_and_guardrails/huntproxy.md), [SkillSpector](05_security_osint_and_guardrails/skillspector.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [cost-xray](06_developer_tools_and_apps/cost-xray.md), [Horizon](06_developer_tools_and_apps/horizon.md), [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md), [Motty](06_developer_tools_and_apps/motty.md), [Scrapling](06_developer_tools_and_apps/scrapling.md), [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#mcp-router`** (1): [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#mcp-security`** (4): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md), [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md), [Pipelock](05_security_osint_and_guardrails/pipelock.md), [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#mdl`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#mdm`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#mdn`** (1): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#mediator-receipts`** (1): [Pipelock](05_security_osint_and_guardrails/pipelock.md)
* **`#meeting-notes`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#memory-leak`** (1): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md)
* **`#meta`** (1): [Astryx](02_agent_runtimes_and_harnesses/astryx.md)
* **`#metal`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#micro-runtime`** (1): [Monty](02_agent_runtimes_and_harnesses/monty.md)
* **`#micro-vm`** (2): [ArcBox](02_agent_runtimes_and_harnesses/arcbox.md), [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md)
* **`#microservices`** (1): [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#microsoft`** (1): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md)
* **`#microsoft-agent-framework`** (1): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md)
* **`#microvm`** (3): [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md), [Coop](05_security_osint_and_guardrails/coop.md), [SPACE](05_security_osint_and_guardrails/space.md)
* **`#mihomo`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#minimal-code`** (1): [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md)
* **`#minio-alternative`** (1): [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#misterdownloadmanager`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#mit`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#mitm-proxy`** (1): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md)
* **`#mitmproxy`** (1): [cost-xray](06_developer_tools_and_apps/cost-xray.md)
* **`#mlx`** (1): [Kev](01_llm_architecture_and_training/kev.md)
* **`#mmu`** (1): [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#mobile-agent`** (2): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md)
* **`#mobile-control`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#model-distillation`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#model-routing`** (2): [Experiential](02_agent_runtimes_and_harnesses/experiential.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#model-substitution`** (1): [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md)
* **`#modelflare`** (1): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md)
* **`#modern-web-guidance`** (1): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#moe`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#moli`** (1): [Moli](06_developer_tools_and_apps/moli.md)
* **`#monid`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#motty`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#multi-account`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#multi-agent`** (9): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md), [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md), [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md), [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md), [OpenMAIC](02_agent_runtimes_and_harnesses/openmaic.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md), [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md), [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#multi-model`** (1): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md)
* **`#multi-platform`** (1): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md)
* **`#multilingual-ai`** (1): [Laya](01_llm_architecture_and_training/laya.md)
* **`#n8n`** (1): [n8n Nod](02_agent_runtimes_and_harnesses/nod.md)
* **`#namespaces`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#napi-rs`** (1): [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md)
* **`#nasm`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#ncc-group`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#network-filtering`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#network-security`** (2): [FQ-Book](05_security_osint_and_guardrails/fq-book.md), [Smokescreen](05_security_osint_and_guardrails/smokescreen.md)
* **`#neural-networks`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#news-radar`** (1): [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#nextjs`** (1): [ARTEX](05_security_osint_and_guardrails/artex.md)
* **`#no-mermaid`** (1): [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md)
* **`#no-root`** (1): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#nod`** (1): [n8n Nod](02_agent_runtimes_and_harnesses/nod.md)
* **`#nodriver`** (1): [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md)
* **`#noise-protocol`** (1): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#non-autoregressive`** (2): [Laya](01_llm_architecture_and_training/laya.md), [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md)
* **`#non-invasive`** (1): [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md)
* **`#nvidia`** (4): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md), [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md), [SkillSpector](05_security_osint_and_guardrails/skillspector.md)
* **`#nvml`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#nvwabase`** (1): [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#object-storage`** (2): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md), [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#observation-pack`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#oci`** (2): [ArcBox](02_agent_runtimes_and_harnesses/arcbox.md), [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#oci-runtime`** (1): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md)
* **`#offensive-ai`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#offensive-security`** (3): [ARTEX](05_security_osint_and_guardrails/artex.md), [Claude-Red](05_security_osint_and_guardrails/claude-red.md), [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#office-harness`** (1): [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#oklch`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#ollama`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#on-device-ai`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#onboarding`** (1): [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#ontologies`** (1): [Utopia](03_knowledge_graphs_and_ontologies/utopia.md)
* **`#opaque-predicates`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#open-code-review`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#open-source-book`** (2): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md), [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md)
* **`#open-source-curation`** (1): [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#open-world`** (2): [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md), [Harness²](02_agent_runtimes_and_harnesses/harness2.md)
* **`#openai`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#openbot`** (1): [OpenDots](02_agent_runtimes_and_harnesses/opendots.md)
* **`#opencode`** (5): [Harness²](02_agent_runtimes_and_harnesses/harness2.md), [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md)
* **`#opencomputer`** (1): [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md)
* **`#opencypher`** (1): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md)
* **`#opendots`** (1): [OpenDots](02_agent_runtimes_and_harnesses/opendots.md)
* **`#openheart`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#openjev`** (1): [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#openresearch`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#openrouter-for-tools`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#openshell`** (1): [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md)
* **`#openspec`** (1): [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md)
* **`#opentelemetry`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#optimization`** (1): [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md)
* **`#option-attention`** (7): [Kev](01_llm_architecture_and_training/kev.md), [Laya](01_llm_architecture_and_training/laya.md), [OpenJev](01_llm_architecture_and_training/openjev.md), [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md), [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md), [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md), [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#orx-cli`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#osint`** (4): [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md), [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md), [User Scanner](05_security_osint_and_guardrails/user-scanner.md), [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#otlp`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#owasp-agentic`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#owasp-llm`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#p2p-mesh`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#paper-orchestra`** (1): [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#paperclip`** (1): [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md)
* **`#paul-bakaus`** (1): [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md)
* **`#pdf`** (1): [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#pedagogy`** (1): [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md)
* **`#peer-review`** (2): [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md), [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md)
* **`#peer-to-peer`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#pen-testing`** (1): [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#pentest`** (1): [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#performance`** (2): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Exact](06_developer_tools_and_apps/exact.md)
* **`#permissions`** (1): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md)
* **`#perplexity`** (1): [SPACE](05_security_osint_and_guardrails/space.md)
* **`#personal-agent`** (1): [n8n Nod](02_agent_runtimes_and_harnesses/nod.md)
* **`#personal-growth`** (1): [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md)
* **`#personalized-education`** (1): [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md)
* **`#pi`** (1): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md)
* **`#pi-agent`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#pi-runtime`** (1): [n8n Nod](02_agent_runtimes_and_harnesses/nod.md)
* **`#plan-mode`** (1): [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md)
* **`#planner-worker`** (1): [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#planning`** (1): [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md)
* **`#plannotator`** (1): [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md)
* **`#playwright`** (5): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md), [Moli](06_developer_tools_and_apps/moli.md), [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#plotting`** (1): [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#plugins`** (1): [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md)
* **`#podman`** (1): [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md)
* **`#polymarket`** (1): [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md)
* **`#ponytail`** (1): [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md)
* **`#port-forwarding`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#post-quantum`** (1): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#post-training`** (1): [AI Agent Book](02_agent_runtimes_and_harnesses/ai-agent-book.md)
* **`#ppo`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#pretraining`** (2): [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [MiniMind](01_llm_architecture_and_training/minimind.md)
* **`#privacy`** (3): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md), [Hex](06_developer_tools_and_apps/hex.md), [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#privacy-audit`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#problem-solving`** (1): [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md)
* **`#process-isolation`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#productivity`** (2): [Claude Knowledge Work Plugins](02_agent_runtimes_and_harnesses/claude-knowledge-work-plugins.md), [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md)
* **`#profiler`** (1): [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md)
* **`#program-graphs`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#programmatic-tool-calling`** (1): [Monty](02_agent_runtimes_and_harnesses/monty.md)
* **`#prometheus`** (1): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md)
* **`#prompt-cache`** (1): [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#prompt-engineering`** (10): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md), [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md), [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md), [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md), [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md), [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md), [Claude-Red](05_security_osint_and_guardrails/claude-red.md), [cost-xray](06_developer_tools_and_apps/cost-xray.md)
* **`#prompt-injection`** (7): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md), [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md), [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md), [Pipelock](05_security_osint_and_guardrails/pipelock.md), [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md), [SkillSpector](05_security_osint_and_guardrails/skillspector.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#prompt-injection-defense`** (1): [n8n Nod](02_agent_runtimes_and_harnesses/nod.md)
* **`#prototyping`** (1): [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md)
* **`#prov-o`** (1): [Semantica AGI](03_knowledge_graphs_and_ontologies/semantica.md)
* **`#proxy`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#pubmed`** (1): [Scientific Agent Skills (K-Dense AI](04_scientific_research_and_discovery/scientific-agent-skills.md)
* **`#pull-requests`** (1): [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#puppeteer`** (2): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md), [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md)
* **`#pydantic`** (1): [Monty](02_agent_runtimes_and_harnesses/monty.md)
* **`#pyo3`** (1): [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md)
* **`#python`** (32): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md), [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md), [30u30](01_llm_architecture_and_training/30u30.md), [CLM](01_llm_architecture_and_training/clm.md), [Heretic](01_llm_architecture_and_training/heretic.md), [Kev](01_llm_architecture_and_training/kev.md), [Laya](01_llm_architecture_and_training/laya.md), [OpenJev](01_llm_architecture_and_training/openjev.md), [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md), [Claude Code Plugins Official](02_agent_runtimes_and_harnesses/claude-plugins-official.md), [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md), [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md), [Experiential](02_agent_runtimes_and_harnesses/experiential.md), [Harness²](02_agent_runtimes_and_harnesses/harness2.md), [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md), [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md), [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md), [Reef](02_agent_runtimes_and_harnesses/reef.md), [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md), [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md), [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md), [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md), [iFixAi](05_security_osint_and_guardrails/ifixai.md), [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md), [User Scanner](05_security_osint_and_guardrails/user-scanner.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md), [gputaskman](06_developer_tools_and_apps/gputaskman.md), [Horizon](06_developer_tools_and_apps/horizon.md), [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#python-interpreter`** (1): [Monty](02_agent_runtimes_and_harnesses/monty.md)
* **`#pytorch`** (5): [LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md), [CLM](01_llm_architecture_and_training/clm.md), [Kev](01_llm_architecture_and_training/kev.md), [MiniMind](01_llm_architecture_and_training/minimind.md), [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#quality-gates`** (2): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md)
* **`#quantization`** (1): [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md)
* **`#quota-failover`** (1): [Magpie](02_agent_runtimes_and_harnesses/magpie.md)
* **`#qwen`** (2): [Kev](01_llm_architecture_and_training/kev.md), [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#qwen3`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#r-and-d`** (1): [PRAXIST](04_scientific_research_and_discovery/praxist.md)
* **`#rag`** (7): [AI Engineering Hub](00_strategy_and_roadmaps/ai-engineering-hub.md), [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md), [CLM](01_llm_architecture_and_training/clm.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md), [DeepTutor](02_agent_runtimes_and_harnesses/deeptutor.md), [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#rag-poisoning`** (1): [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md)
* **`#rbac`** (1): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md)
* **`#rdma`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#rdp`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#react`** (4): [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md)
* **`#react-19`** (1): [Astryx](02_agent_runtimes_and_harnesses/astryx.md)
* **`#react-native`** (1): [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#reaper`** (1): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md)
* **`#reasoning`** (1): [Reasoning from Scratch (Себастьян Рашка](01_llm_architecture_and_training/reasoning-from-scratch.md)
* **`#recursive-agents`** (1): [Harness²](02_agent_runtimes_and_harnesses/harness2.md)
* **`#red-team`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#red-teaming`** (6): [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md), [AI/ML Pentesting Roadmap (2026 Edition)](05_security_osint_and_guardrails/ai-ml-pentest-roadmap.md), [Claude-Red](05_security_osint_and_guardrails/claude-red.md), [GPT-5.6 Instruct](05_security_osint_and_guardrails/gpt-5.6-instruct.md), [Frontier Jailbreaks](05_security_osint_and_guardrails/jailbreaks.md), [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#reddit`** (2): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md)
* **`#reef`** (1): [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#reference-coding`** (1): [XERJ](03_knowledge_graphs_and_ontologies/xerj.md)
* **`#reference-monitor`** (2): [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#reglu`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#reinforcement-learning`** (1): [Reasoning from Scratch (Себастьян Рашка](01_llm_architecture_and_training/reasoning-from-scratch.md)
* **`#remote-steering`** (1): [T3 Code](02_agent_runtimes_and_harnesses/t3code.md)
* **`#remotion`** (1): [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#representation-learning`** (1): [CLM](01_llm_architecture_and_training/clm.md)
* **`#reproducible-research`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#research-agents`** (1): [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md)
* **`#residential-proxy`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#rete`** (1): [Semantica AGI](03_knowledge_graphs_and_ontologies/semantica.md)
* **`#reverse-engineering`** (1): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md)
* **`#riptide`** (1): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md)
* **`#rlcd`** (1): [Laya](01_llm_architecture_and_training/laya.md)
* **`#rlhf`** (2): [30u30](01_llm_architecture_and_training/30u30.md), [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md)
* **`#rlvr`** (1): [Reasoning from Scratch (Себастьян Рашка](01_llm_architecture_and_training/reasoning-from-scratch.md)
* **`#roadmap`** (2): [30u30](01_llm_architecture_and_training/30u30.md), [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md)
* **`#robdd`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#rodio`** (1): [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#roofline-model`** (1): [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md)
* **`#router-prediction`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#rss`** (1): [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#ruanyf-weekly`** (1): [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#rune`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#runtime-security`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#rust`** (33): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md), [AI-Memory](02_agent_runtimes_and_harnesses/ai-memory.md), [ArcBox](02_agent_runtimes_and_harnesses/arcbox.md), [Atlas](02_agent_runtimes_and_harnesses/atlas.md), [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md), [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md), [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md), [Monty](02_agent_runtimes_and_harnesses/monty.md), [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md), [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md), [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md), [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md), [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md), [Utopia](03_knowledge_graphs_and_ontologies/utopia.md), [XERJ](03_knowledge_graphs_and_ontologies/xerj.md), [alphaXiv OpenResearch](04_scientific_research_and_discovery/openresearch.md), [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md), [Coop](05_security_osint_and_guardrails/coop.md), [HuntProxy](05_security_osint_and_guardrails/huntproxy.md), [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md), [SPACE](05_security_osint_and_guardrails/space.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md), [Disktree](06_developer_tools_and_apps/disktree.md), [Exact](06_developer_tools_and_apps/exact.md), [Fastpotify](06_developer_tools_and_apps/fastpotify.md), [Hex](06_developer_tools_and_apps/hex.md), [Kiri](06_developer_tools_and_apps/kiri.md), [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md), [Moli](06_developer_tools_and_apps/moli.md), [Obscura](06_developer_tools_and_apps/obscura.md), [Rune](06_developer_tools_and_apps/rune.md), [RustFS](06_developer_tools_and_apps/rustfs.md), [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#rustfs`** (1): [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#s3-compatible`** (1): [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#s3-storage`** (1): [HydraDB](03_knowledge_graphs_and_ontologies/hydradb.md)
* **`#safetensors`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#sag-wiki`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#sag2`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#sandbox-exec`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#sandbox-runtime`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#sandboxing`** (9): [ArcBox](02_agent_runtimes_and_harnesses/arcbox.md), [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md), [Google AX](02_agent_runtimes_and_harnesses/google-ax.md), [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md), [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md), [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md), [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md), [SPACE](05_security_osint_and_guardrails/space.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#sandstorm`** (1): [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md)
* **`#sapper-v2`** (1): [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#sarif`** (1): [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#sast`** (1): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md)
* **`#sca`** (1): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md)
* **`#scalability`** (1): [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md)
* **`#scaling-laws`** (1): [30u30](01_llm_architecture_and_training/30u30.md)
* **`#scientific-writing`** (2): [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md), [Google PaperOrchestra](04_scientific_research_and_discovery/paper-orchestra.md)
* **`#scopesentry`** (1): [ARTEX](05_security_osint_and_guardrails/artex.md)
* **`#scott-hanselman`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#scpg`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#scrapling`** (1): [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#sdd`** (2): [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md), [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#sdlc`** (1): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md)
* **`#search`** (1): [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md)
* **`#seccomp-bpf`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#secret-broker`** (2): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#secret-scanner`** (1): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md)
* **`#secure-execution`** (1): [Sandstorm](02_agent_runtimes_and_harnesses/sandstorm.md)
* **`#security`** (8): [Monty](02_agent_runtimes_and_harnesses/monty.md), [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md), [BLA](05_security_osint_and_guardrails/bla.md), [Coop](05_security_osint_and_guardrails/coop.md), [GPT-5.6 Instruct](05_security_osint_and_guardrails/gpt-5.6-instruct.md), [Shirudo](05_security_osint_and_guardrails/shirudo.md), [SPACE](05_security_osint_and_guardrails/space.md), [User Scanner](05_security_osint_and_guardrails/user-scanner.md)
* **`#security-audit`** (2): [Ghost Security](05_security_osint_and_guardrails/ghost-security.md), [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#security-audit-skill`** (1): [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#security-guardrails`** (2): [ARTEX](05_security_osint_and_guardrails/artex.md), [NVIDIA OpenShell](05_security_osint_and_guardrails/openshell.md)
* **`#security-rules`** (1): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md)
* **`#security-workbench`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#self-evolution`** (2): [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md), [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#self-hosted`** (4): [Dormice](02_agent_runtimes_and_harnesses/dormice.md), [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md)
* **`#self-improving`** (1): [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md)
* **`#self-sovereign-identity`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#selinux`** (1): [Анатомия ядра Linux и харденинг контейнеров](05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md)
* **`#semantic-kernel`** (1): [AI Agents for Beginners](00_strategy_and_roadmaps/ai-agents-for-beginners.md)
* **`#semantic-search`** (2): [CLM](01_llm_architecture_and_training/clm.md), [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md)
* **`#senior-dev`** (1): [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md)
* **`#sft`** (2): [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [MiniMind](01_llm_architecture_and_training/minimind.md)
* **`#sftp`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#shacl`** (1): [Semantica AGI](03_knowledge_graphs_and_ontologies/semantica.md)
* **`#shadcn`** (1): [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#shadcn-ui`** (1): [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#shadowsocks`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#shirudo`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#shizuku`** (1): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#silentsniffer`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#sitemap-discovery`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#skill-evals`** (1): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md)
* **`#skill-learning`** (1): [AutoHarness](02_agent_runtimes_and_harnesses/autoharness.md)
* **`#skill-md`** (2): [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md), [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#skill-registry`** (1): [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md)
* **`#skill-scanner`** (1): [SkillSpector](05_security_osint_and_guardrails/skillspector.md)
* **`#skillevaluator`** (1): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md)
* **`#skills-hub`** (1): [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#skillspector`** (1): [NVIDIA SkillEvaluator](02_agent_runtimes_and_harnesses/skill-evaluator.md)
* **`#slack`** (3): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [OpenDots](02_agent_runtimes_and_harnesses/opendots.md)
* **`#slides`** (1): [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#smali`** (1): [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md)
* **`#snyk-agent-scan`** (1): [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md)
* **`#socratic-planning`** (1): [Academic Research Skills](04_scientific_research_and_discovery/academic-research-skills.md)
* **`#socratic-tutor`** (1): [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md)
* **`#software-design`** (1): [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md)
* **`#software-engineering`** (1): [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#sop`** (1): [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md)
* **`#source-control`** (1): [Atlas](02_agent_runtimes_and_harnesses/atlas.md)
* **`#space`** (1): [SPACE](05_security_osint_and_guardrails/space.md)
* **`#spaced-repetition`** (1): [Jane Street Agent Skills](02_agent_runtimes_and_harnesses/janestreet-agent-skills.md)
* **`#spec-driven`** (1): [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md)
* **`#spec-driven-development`** (4): [Elephant-Goldfish Model (EGM)](02_agent_runtimes_and_harnesses/elephant-goldfish-model.md), [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md), [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md), [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#spec-kit`** (1): [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#specify-cli`** (1): [GitHub Spec Kit](02_agent_runtimes_and_harnesses/spec-kit.md)
* **`#specs`** (1): [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md)
* **`#speech-to-text`** (1): [Hex](06_developer_tools_and_apps/hex.md)
* **`#split-brain`** (1): [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#sponsorblock`** (1): [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#spotify`** (1): [Fastpotify](06_developer_tools_and_apps/fastpotify.md)
* **`#spreadsheets`** (1): [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#springs`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#sre`** (1): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md)
* **`#srt`** (1): [Anthropic Sandbox Runtime (srt)](05_security_osint_and_guardrails/sandbox-runtime.md)
* **`#ssd-offload`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#sse-anomalies`** (1): [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md)
* **`#ssh`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#ssi`** (1): [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md)
* **`#ssrf-prevention`** (3): [Pipelock](05_security_osint_and_guardrails/pipelock.md), [Smokescreen](05_security_osint_and_guardrails/smokescreen.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#static-analysis`** (3): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md), [APK-Reverse](05_security_osint_and_guardrails/apk-reverse.md), [SkillSpector](05_security_osint_and_guardrails/skillspector.md)
* **`#stealth`** (1): [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#stealth-browser`** (1): [AIHawk](06_developer_tools_and_apps/ai-hawk.md)
* **`#stealth-browser-mcp`** (1): [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md)
* **`#stitch-skills`** (1): [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md)
* **`#storage-engine`** (1): [RustFS](06_developer_tools_and_apps/rustfs.md)
* **`#strata`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#strategy`** (1): [Capstone Roadmap](00_strategy_and_roadmaps/capstone-engineering-roadmap.md)
* **`#streaming-inference`** (1): [Edge0](01_llm_architecture_and_training/edge0.md)
* **`#stripe`** (1): [Smokescreen](05_security_osint_and_guardrails/smokescreen.md)
* **`#structured-extraction`** (1): [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#stylex`** (1): [Astryx](02_agent_runtimes_and_harnesses/astryx.md)
* **`#stylo`** (1): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md)
* **`#succinct-data-structures`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#summarization`** (1): [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#super-agent`** (1): [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md)
* **`#supply-chain`** (1): [SkillSpector](05_security_osint_and_guardrails/skillspector.md)
* **`#supply-chain-security`** (1): [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md)
* **`#svelte`** (1): [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#svg`** (1): [Diagram Design](02_agent_runtimes_and_harnesses/diagram-design.md)
* **`#swarm-intelligence`** (1): [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#swarmflow`** (1): [JiuwenSwarm](02_agent_runtimes_and_harnesses/jiuwenswarm.md)
* **`#sycophancy`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#system-1`** (4): [Awesome-Jev](02_agent_runtimes_and_harnesses/awesome-jev.md), [Jev-Chat Jarvis](02_agent_runtimes_and_harnesses/jev-chat-jarvis.md), [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md), [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#system-1-models`** (3): [Kev](01_llm_architecture_and_training/kev.md), [Laya](01_llm_architecture_and_training/laya.md), [OpenJev](01_llm_architecture_and_training/openjev.md)
* **`#system-architecture`** (1): [Capstone Roadmap](00_strategy_and_roadmaps/capstone-engineering-roadmap.md)
* **`#system-design`** (5): [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [System Design Notes](00_strategy_and_roadmaps/system-design-notes.md), [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md), [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#system-prompts`** (1): [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md)
* **`#system-tools`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#systemhelper`** (1): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#systems-thinking`** (1): [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md)
* **`#t3code`** (1): [T3 Code](02_agent_runtimes_and_harnesses/t3code.md)
* **`#tab-borrowing`** (1): [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#taffy`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#tailscale`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#tailwind`** (2): [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#tauri`** (3): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md), [SAG-Wiki](03_knowledge_graphs_and_ontologies/sag-wiki.md)
* **`#tcb`** (5): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md), [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md), [Pipelock](05_security_osint_and_guardrails/pipelock.md), [Smokescreen](05_security_osint_and_guardrails/smokescreen.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#tcp-rst`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#tdd`** (2): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md)
* **`#tech-digest`** (1): [RuanYF Weekly](06_developer_tools_and_apps/ruanyf-weekly.md)
* **`#telegram`** (2): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md), [Horizon](06_developer_tools_and_apps/horizon.md)
* **`#telemetry-cleaner`** (1): [TelemetryCleaner](05_security_osint_and_guardrails/telemetry-cleaner.md)
* **`#tencent`** (2): [Tencent LoopForge](02_agent_runtimes_and_harnesses/loopforge.md), [Tencent BrowserSkill](06_developer_tools_and_apps/browserskill.md)
* **`#terraform`** (1): [DevOps Exercises](00_strategy_and_roadmaps/devops-exercises.md)
* **`#theo-browne`** (1): [T3 Code](02_agent_runtimes_and_harnesses/t3code.md)
* **`#threat-modeling`** (1): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md)
* **`#tinker`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#tobi-lutke`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#together-ai`** (1): [Hallmark](02_agent_runtimes_and_harnesses/hallmark.md)
* **`#token-diet`** (1): [SoL-Pi](02_agent_runtimes_and_harnesses/sol-pi.md)
* **`#token-efficiency`** (2): [Open Code Review](02_agent_runtimes_and_harnesses/open-code-review.md), [Sapper v2](05_security_osint_and_guardrails/sapper-v2.md)
* **`#token-exhaustion`** (1): [BLA](05_security_osint_and_guardrails/bla.md)
* **`#token-inspector`** (1): [cost-xray](06_developer_tools_and_apps/cost-xray.md)
* **`#token-optimization`** (2): [Answer Me with HTML](02_agent_runtimes_and_harnesses/answer-me-with-html.md), [XERJ](03_knowledge_graphs_and_ontologies/xerj.md)
* **`#tool-broker`** (1): [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#tool-call-tampering`** (1): [API Relay Audit](05_security_osint_and_guardrails/api-relay-audit.md)
* **`#tool-gateway`** (2): [Monid](02_agent_runtimes_and_harnesses/monid.md), [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#tool-rag`** (1): [Архитектура Tool Broker & Execution Blocker](02_agent_runtimes_and_harnesses/tool-broker-architecture.md)
* **`#tpm`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#traffic-capture`** (1): [Experiential](02_agent_runtimes_and_harnesses/experiential.md)
* **`#traffic-evidence`** (1): [ARTEX](05_security_osint_and_guardrails/artex.md)
* **`#trailofbits`** (1): [Coop](05_security_osint_and_guardrails/coop.md)
* **`#training`** (1): [llm.asm](01_llm_architecture_and_training/llm-asm.md)
* **`#trajectory-logging`** (1): [Reef](02_agent_runtimes_and_harnesses/reef.md)
* **`#transcription`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#transformers`** (4): [30u30](01_llm_architecture_and_training/30u30.md), [LLMs from Scratch (Себастьян Рашка)](01_llm_architecture_and_training/LLMs-from-scratch.md), [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md)
* **`#transparency`** (1): [CL4R1T4S](05_security_osint_and_guardrails/CL4R1T4S.md)
* **`#tree-sitter`** (2): [Atlas](02_agent_runtimes_and_harnesses/atlas.md), [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#treemap`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#trusted-computing-base`** (1): [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#tui`** (3): [llm.asm](01_llm_architecture_and_training/llm-asm.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md), [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#tun-routing`** (1): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md)
* **`#turborepo`** (1): [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md)
* **`#twitter`** (2): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md)
* **`#typed-decisions`** (1): [Laya](01_llm_architecture_and_training/laya.md)
* **`#typescript`** (23): [Handwired](01_llm_architecture_and_training/handwired.md), [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md), [Astryx](02_agent_runtimes_and_harnesses/astryx.md), [Dormice](02_agent_runtimes_and_harnesses/dormice.md), [DSH Superagent](02_agent_runtimes_and_harnesses/dsh-superagent.md), [EnvoyMesh](02_agent_runtimes_and_harnesses/envoymesh.md), [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md), [HumanLayer](02_agent_runtimes_and_harnesses/humanlayer.md), [Magpie](02_agent_runtimes_and_harnesses/magpie.md), [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md), [Monid](02_agent_runtimes_and_harnesses/monid.md), [n8n Nod](02_agent_runtimes_and_harnesses/nod.md), [OpenComputer](02_agent_runtimes_and_harnesses/opencomputer.md), [OpenDots](02_agent_runtimes_and_harnesses/opendots.md), [OpenMAIC](02_agent_runtimes_and_harnesses/openmaic.md), [OpenSpec](02_agent_runtimes_and_harnesses/openspec.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md), [Plannotator](02_agent_runtimes_and_harnesses/plannotator.md), [T3 Code](02_agent_runtimes_and_harnesses/t3code.md), [Univer](02_agent_runtimes_and_harnesses/univer.md), [BLA](05_security_osint_and_guardrails/bla.md), [unkernel](06_developer_tools_and_apps/unkernel.md), [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#ub-mode`** (1): [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md)
* **`#ui-components`** (2): [Astryx](02_agent_runtimes_and_harnesses/astryx.md), [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#ui-framework`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#ui-ux`** (5): [Awesome DESIGN.md](02_agent_runtimes_and_harnesses/awesome-design-md.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md), [Google Stitch Skills](02_agent_runtimes_and_harnesses/stitch-skills.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#uikit`** (1): [Exact](06_developer_tools_and_apps/exact.md)
* **`#ultrafast`** (1): [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md)
* **`#uml`** (1): [OpenHeart](03_knowledge_graphs_and_ontologies/openheart.md)
* **`#uncensoring`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#uncle-bob`** (1): [ub-mode](02_agent_runtimes_and_harnesses/ub-mode.md)
* **`#uniffi`** (1): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#univer`** (1): [Univer](02_agent_runtimes_and_harnesses/univer.md)
* **`#unkernel`** (1): [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#unslop`** (1): [Unslop](02_agent_runtimes_and_harnesses/unslop.md)
* **`#up`** (1): [Up (人生进阶指南)](00_strategy_and_roadmaps/up.md)
* **`#upatches`** (1): [Shirudo](05_security_osint_and_guardrails/shirudo.md)
* **`#usage-metering`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)
* **`#username-scanner`** (1): [User Scanner](05_security_osint_and_guardrails/user-scanner.md)
* **`#ux`** (1): [i-have-adhd](02_agent_runtimes_and_harnesses/i-have-adhd.md)
* **`#v2ray`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#vault`** (1): [n8n Nod](02_agent_runtimes_and_harnesses/nod.md)
* **`#vcs`** (1): [Atlas](02_agent_runtimes_and_harnesses/atlas.md)
* **`#vector-database`** (1): [XERJ](03_knowledge_graphs_and_ontologies/xerj.md)
* **`#vector-search`** (2): [Hindsight](02_agent_runtimes_and_harnesses/hindsight.md), [zvec-grep (zg)](02_agent_runtimes_and_harnesses/zvec-grep.md)
* **`#vercel`** (1): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md)
* **`#vercel-labs`** (1): [Agent Desktop](02_agent_runtimes_and_harnesses/agent-desktop.md)
* **`#verification-gates`** (3): [Addy Osmani Agent Skills](02_agent_runtimes_and_harnesses/addyosmani-agent-skills.md), [fast-anything](02_agent_runtimes_and_harnesses/fast-anything.md), [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#verified-skills`** (1): [Agent-Skills](02_agent_runtimes_and_harnesses/agent-skills.md)
* **`#vibe-coding`** (6): [Astryx](02_agent_runtimes_and_harnesses/astryx.md), [Impeccable](02_agent_runtimes_and_harnesses/impeccable.md), [M3E Canvas](02_agent_runtimes_and_harnesses/m3e-canvas.md), [Unslop](02_agent_runtimes_and_harnesses/unslop.md), [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md), [Floorplan](06_developer_tools_and_apps/floorplan.md)
* **`#vibe-wise`** (1): [VibeWise](02_agent_runtimes_and_harnesses/vibe-wise.md)
* **`#virtualization`** (2): [ZeroBoot](02_agent_runtimes_and_harnesses/zeroboot.md), [Kiri](06_developer_tools_and_apps/kiri.md)
* **`#visual-architecture`** (1): [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#visual-guide`** (1): [System Design 101](06_developer_tools_and_apps/system-design-101.md)
* **`#viva`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#vllm`** (6): [AI Engineering Interviews](00_strategy_and_roadmaps/ai-engineering-interviews.md), [AI Engineering from Scratch (Рохит Гумаре](01_llm_architecture_and_training/ai-engineering-from-scratch.md), [AI Infra Book](01_llm_architecture_and_training/ai-infra-book.md), [Dive into LLMs (动手学大模型)](01_llm_architecture_and_training/dive-into-llms.md), [LLM-Master](01_llm_architecture_and_training/llm-master.md), [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#vm-isolation`** (1): [Claude Cage](02_agent_runtimes_and_harnesses/claude-cage.md)
* **`#vnc`** (1): [Motty](06_developer_tools_and_apps/motty.md)
* **`#voice-dictation`** (1): [Hex](06_developer_tools_and_apps/hex.md)
* **`#vpn`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#vram`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#vsock`** (2): [Kiri](06_developer_tools_and_apps/kiri.md), [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#vulnerability-assessment`** (1): [Cloudflare Security Audit Skill](05_security_osint_and_guardrails/security-audit-skill.md)
* **`#vulnerability-research`** (1): [Claude-Red](05_security_osint_and_guardrails/claude-red.md)
* **`#warm-pools`** (1): [SPACE](05_security_osint_and_guardrails/space.md)
* **`#wasm`** (1): [Bitwarden Agent Access](05_security_osint_and_guardrails/agent-access.md)
* **`#wddm`** (1): [gputaskman](06_developer_tools_and_apps/gputaskman.md)
* **`#web-apis`** (1): [SilentSniffer](05_security_osint_and_guardrails/silentsniffer.md)
* **`#web-automation`** (2): [Jev Ultrafast](02_agent_runtimes_and_harnesses/jev-ultrafast.md), [AIHawk](06_developer_tools_and_apps/ai-hawk.md)
* **`#web-crawler`** (1): [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md)
* **`#web-platform`** (1): [Modern Web Guidance](02_agent_runtimes_and_harnesses/modern-web-guidance.md)
* **`#web-scraping`** (7): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md), [Stealth Browser MCP](02_agent_runtimes_and_harnesses/stealth-browser-mcp.md), [Hyperresearch](04_scientific_research_and_discovery/hyperresearch.md), [Crawl4AI](06_developer_tools_and_apps/crawl4ai.md), [Moli](06_developer_tools_and_apps/moli.md), [Obscura](06_developer_tools_and_apps/obscura.md), [Scrapling](06_developer_tools_and_apps/scrapling.md)
* **`#web-security`** (1): [HuntProxy](05_security_osint_and_guardrails/huntproxy.md)
* **`#webassembly`** (2): [Cloudflare Kitesurf](02_agent_runtimes_and_harnesses/kitesurf.md), [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#webdriver-bidi`** (1): [Moli](06_developer_tools_and_apps/moli.md)
* **`#webgpu`** (1): [Handwired](01_llm_architecture_and_training/handwired.md)
* **`#webmcp`** (1): [Chrome DevTools MCP](02_agent_runtimes_and_harnesses/chrome-devtools-mcp.md)
* **`#webrtc`** (1): [OpenMAIC](02_agent_runtimes_and_harnesses/openmaic.md)
* **`#wechat`** (1): [AnyModelBot](02_agent_runtimes_and_harnesses/anymodelbot.md)
* **`#weight-surgery`** (1): [Heretic](01_llm_architecture_and_training/heretic.md)
* **`#wgpu`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#wgsl`** (1): [Rune](06_developer_tools_and_apps/rune.md)
* **`#whisper`** (1): [Hex](06_developer_tools_and_apps/hex.md)
* **`#whisper-cpp`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#whiteboard`** (1): [Whiteboard](06_developer_tools_and_apps/whiteboard.md)
* **`#wireguard`** (1): [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#workflow-automation`** (2): [Evenfire](02_agent_runtimes_and_harnesses/evenfire.md), [Paperclip](02_agent_runtimes_and_harnesses/paperclip.md)
* **`#worktrees`** (1): [shadcn /improve](02_agent_runtimes_and_harnesses/improve.md)
* **`#world-model`** (1): [Utopia](03_knowledge_graphs_and_ontologies/utopia.md)
* **`#xerj`** (1): [XERJ](03_knowledge_graphs_and_ontologies/xerj.md)
* **`#xray`** (2): [CCBaga](02_agent_runtimes_and_harnesses/ccbaga.md), [FQ-Book](05_security_osint_and_guardrails/fq-book.md)
* **`#yagni`** (1): [Ponytail](02_agent_runtimes_and_harnesses/ponytail.md)
* **`#yogurt`** (1): [Yogurt](06_developer_tools_and_apps/yogurt.md)
* **`#youtube`** (2): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md), [last30days](02_agent_runtimes_and_harnesses/last30days-skill.md)
* **`#youtube-music`** (1): [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#yt-dlp`** (1): [Mister Download Manager (MDM)](06_developer_tools_and_apps/misterdownloadmanager.md)
* **`#ytm-rs`** (1): [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#zed`** (1): [Disktree](06_developer_tools_and_apps/disktree.md)
* **`#zero-api-fees`** (1): [Agent-Reach](02_agent_runtimes_and_harnesses/agent-reach.md)
* **`#zero-electron`** (1): [ytm-rs](06_developer_tools_and_apps/ytm-rs.md)
* **`#zero-trust`** (2): [Docker Agent](02_agent_runtimes_and_harnesses/docker-agent.md), [TCB & Reference Monitor](05_security_osint_and_guardrails/tcb-agent-security.md)
* **`#zero-webview`** (2): [Exact](06_developer_tools_and_apps/exact.md), [Motty](06_developer_tools_and_apps/motty.md)
* **`#zig`** (1): [unkernel](06_developer_tools_and_apps/unkernel.md)
* **`#zod`** (1): [Monid](02_agent_runtimes_and_harnesses/monid.md)

---
*Сгенерировано автоматически: 2026-11-27 | Antigravity Knowledge Base*
