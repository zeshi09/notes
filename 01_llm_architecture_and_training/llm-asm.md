---
title: "llm.asm: Инференс Qwen3-0.6B (14.7 KB), bare-metal ОС (24 KB) и обучение Mini-GPT целиком на чистом x86-64 NASM"
repo: "https://github.com/alesha-pro/llm.asm"
category: "01_llm_architecture_and_training"
tags: [llm-asm, assembly, nasm, qwen3, llama-cpp-benchmark, avx2, bare-metal, from-scratch, inference-optimization, training, tui]
stars: "2.0k+"
date: 2026-11-27
---

# ⚙️ llm.asm: Три полных LLM-проекта на 100% чистом x86-64 ассемблере, обгоняющие `llama.cpp` на CPU

> **Ссылка на репозиторий:** [https://github.com/alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)  
> **Категория:** `01_llm_architecture_and_training`  
> **Звёзды GitHub:** 1,979+ ★ (Trendshift #15, 2026-11-27)  
> **Стек:** 100% чистый x86-64 NASM (`17,252` строк, линковка напрямую `ld`), AVX2 + FMA + F16C, Linux syscalls (`clone()`/`futex()`), Multiboot 1 + ACPI/APIC SMP  
> **Зависимости в рантайме:** **0** (ноль C, ноль Rust, ноль `libc`, ноль `libm`)

---

## 🎯 1. В чём суть: трилогия без единой строчки C

**llm.asm** — три полноценных проекта, написанных вручную на ассемблере x86-64 (`nasm` + `ld`): от математических ядер (`expf`, `sincosf`, `RMSNorm`, `RoPE`, `SiLU`, `Softmax`) и движка AVX2+FMA+F16C GEMM/GEMV до BPE-токенизатора, многопоточного пула на `clone()`/`futex()`, аналитического backward pass, оптимизатора AdamW и live Braille TUI.

| Проект | Бинарник | Размер | Что внутри |
| :--- | :--- | :---: | :--- |
| **`01-qwen3-inference/`** | `build/asm-llm` | **14,712 B** | Статический Linux ELF для `Qwen/Qwen3-0.6B` (`Q8_0`): встроенный BPE, GQA + QK-Norm + RoPE + SwiGLU, single-shot и `--chat` REPL с KV-кэшем. Точность: **`0.99965`** cosine и **64/64** точных greedy-токенов против PyTorch FP32. |
| **`02-baremetal-os/`** | `build/asm-llm-os.elf` | **24,252 B** | Загрузочная bare-metal ОС (без Linux и Windows): Multiboot 1 → Long Mode → AVX2/FMA/F16C → ACPI/APIC SMP → чат на VGA + PS/2 + COM1 (`/clear`, `/think`, `/bench`). Старт за **74–94 ms**, работает даже на Proxmox с **0 GB диска**. |
| **`03-minigpt-train/`** | `build/asm-gpt-train` | **32,944 B** | Обучение Mini-GPT (FP32) с нуля: регистрово-блочный `6x16` AVX2+FMA SGEMM, полный аналитический backward pass (**`1.0000000000`** cosine по всем 21 тензорам градиентов против PyTorch CPU), AdamW, **27,662 train tok/s**, live 80×24 Unicode Braille TUI (`val_loss 4.19 → 1.51` на TinyShakespeare за 4 мин). |

---

## 📊 2. Сравнение скорости декодирования на CPU: `llm.asm` vs `llama.cpp` (`Qwen3-0.6B Q8_0`)

Замеры на одной машине (**AMD EPYC 7642**, DDR4, только CPU `-ngl 0`, `34` токена промпта / `64` сгенерированных токена, среднее по 3 запускам):

| Потоки | `llama.cpp` (`Q8_0`, `-ngl 0`) | **`llm.asm` (`FAST_Q8=1`, 14.7 KB)** | Разница | **Bare-Metal OS KVM (`FAST_Q8=1`)** |
| :---: | :---: | :---: | :---: | :---: |
| **1** | 16.63 tok/s | **20.70 tok/s** | **+24.5%** | **23.67 tok/s** |
| **4** | 51.08 tok/s | **69.24 tok/s** | **+35.6%** | **78.89 tok/s** |
| **8** | 80.79 tok/s | **103.64 tok/s** | **+28.3%** | **118.08 tok/s** |
| **16** | 103.03 tok/s | **121.86 tok/s** | **+18.3%** | **134.94 tok/s** |
| **40** | 105.08 tok/s | **125.86 tok/s** *(пик 126.81)* | **+19.8%** | — |

**За счёт чего быстрее на декоде (`tg64`):** комбинация `INT8×INT8` на AVX2 (`vpmaddubsw`/`vpmaddwd`), формат `.asmbin` v2 со scale в FP16 (`vcvtph2ps`), монотонный prefetch следующей строки, непрерывный head-major KV-кэш и параллельный GQA attention (при этом bare-metal ОС выигрывает ещё ~10% за счёт identity-маппинга страницами по 2 MiB; prefill `pp34` при этом у `llm.asm` идёт через GEMV токен-за-токеном, а у `llama.cpp` — через batched GEMM).

---

## 🔗 3. Синергия с базой знаний

* **Связка с [MiniMind](file:///home/blackzeshi/Documents/Notes/01_llm_architecture_and_training/minimind.md) и [LLMs from Scratch](file:///home/blackzeshi/Documents/Notes/01_llm_architecture_and_training/LLMs-from-scratch.md):** идеальное учебное продолжение темы «LLM с нуля» — после понимания математики на PyTorch здесь видно, как буквально те же трансформер, backward pass и квантизация Q8_0 ложатся в 15–33 КБ машинного кода и AVX2-инструкции без ОС и библиотек.
* **Связка с [Edge0](file:///home/blackzeshi/Documents/Notes/01_llm_architecture_and_training/edge0.md) и [AI Infra Book](file:///home/blackzeshi/Documents/Notes/01_llm_architecture_and_training/ai-infra-book.md):** наглядная демонстрация цены memory bandwidth, 2 MiB huge pages и плотной раскладки KV-кэша в CPU-инференсе.
