---
title: "chonk.cpp: CUDA-расширения к llama.cpp с VRAM-кэшем MoE-экспертов и перекрытием PCIe (108+ tok/s на 95B модели на одной RTX 3090)"
repo: "https://github.com/V3sr/chonk.cpp"
category: "01_llm_architecture_and_training"
tags: [chonk-cpp, llama-cpp, moe, cuda, vram-cache, pcie-overlap, speculative-decoding, mtp-2, local-llm, qwen4, nemochonk, inference, mit]
stars: "276+"
date: 2026-12-20
---

# ⚡ chonk.cpp: Быстрый инференс огромных MoE-моделей на одной видеокарте поверх `llama.cpp`

> **Ссылка на репозиторий:** [https://github.com/V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp)  
> **Веса (HF):** [V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF](https://huggingface.co/V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF)  
> **Категория:** `01_llm_architecture_and_training`  
> **Звёзды GitHub:** 276+ ★ *(Show HN — 369 pts, релиз `v1.2.1` от декабря 2026)*  
> **Стек:** CUDA 12.8 / Vulkan, C++ (3 модульных патча к `llama.cpp`), Python (`chonk_launch.py`)  
> **Лицензия:** MIT

---

## 🎯 1. Какую проблему решает `chonk.cpp`

Разреженные **Mixture-of-Experts (MoE)** модели (например, 35B–95B параметров при 3B–7B активных) отлично работают по качеству, но не помещаются целиком в 12–24 ГБ VRAM обычной GPU. Стандартный offload экспертов в RAM (`-cmoe`) в `llama.cpp` упирается в узкую шину PCIe и просаживает генерацию до 20–35 tok/s.

**`chonk.cpp`** — это набор из трёх модульных патчей поверх pinned upstream `llama.cpp`, который ускоряет именно такие **oversubscribed MoE-модели** (плотные dense-модели не затрагиваются):
1. **VRAM-кэш горячих экспертов (`Core MoE Cache & Overlap`):** держит самые частые эксперты в свободной видеопамяти (hit rate до **80–88%**).
2. **Router-ahead PCIe prefetch:** заранее подгружает нужных экспертов по PCIe **параллельно** с вычислением attention/mixer/shared FFN, перекрывая задержки шины (в `v2` — per-bank split-join синхронизация и prefill lookahead `--experimental-sniper`).
3. **Спекулятивный декодинг `MTP-2` с компактным откатом:** хранит компактный (`24 MiB`) буфер отката рекуррентного состояния (GDP3) для 2-токенного драфта.

---

## 📊 2. Бенчмарки (подтверждены JSON-квитанциями в репо)

### A. `NemoChonk-Nano-95B-A7B` (`49.7 GiB` `Q8_0-MXFP4` + `1.8 GiB` MTP-2 draft) на одной GPU
*(требуется 64 GB+ системной RAM для PCIe-оффлоада)*

| GPU (VRAM) | Diverse 4K Decode | Warm Short Code | Diverse 4K Prefill |
| :--- | ---: | ---: | ---: |
| RTX 3060 (12 GB) | 18.3 tok/s | 19.2 tok/s | 389 tok/s |
| RTX A4000 (16 GB) | 54.4 tok/s | 64.3 tok/s | 1,185 tok/s |
| **RTX 3090 (24 GB)** | **108.2 tok/s** | **119.3 tok/s** | **1,661 tok/s** |
| RTX 4090 (24 GB) | 112.2 tok/s | 134.3 tok/s | 2,187 tok/s |
| RTX 5090 (32 GB) | 122.0 tok/s | 171.4 tok/s | 1,883 tok/s |
| RTX PRO 6000 (96 GB, resident) | — | **266.3 tok/s** | — |

- **Против стокового `llama.cpp` на той же RTX 3090:** ускорение **2.26–2.45×** по decode (с ~35–37 до ~79–91 tok/s без prompt-cache) и ~**2×** по prefill.
- **Батчинг на одной RTX 3090 (8 параллельных запросов):** суммарный throughput вырастает до **209.1 tok/s**, а PCIe-трафик падает с `161.5` до `47.8 MiB/tok`.
- **Качество `NemoChonk-Nano-95B`:** LiveCodeBench v6 **89.1%** (`156/175`), GPQA Diamond **82.3%**, WikiText-2 KLD на `Q8_0-MXFP4` всего `0.00211`.

### B. `Qwen4-35B-A3B` (`Q4_K_M` + MTP-2, 16K контекст) на RTX A4000 16 GB

| Конфигурация | Cold Decode | Warm Decode | vs `-cmoe` | Точность токенов |
| :--- | ---: | ---: | ---: | :--- |
| **`chonk.cpp` (`LLAMA_CHONK_MOE_PREFETCH=1`)** | — | **137.4 tok/s** | **4.56×** | **6/6 exact parity** |
| **`chonk.cpp` (prefetch off)** | **115.9 tok/s** | **131.9 tok/s** | **4.39×** | **6/6 exact parity** |
| Stock `llama.cpp --moe-cache-fit` | 111.5 tok/s | 125.4 tok/s | 4.17× | Baseline |
| Stock manual split (`-ot`) | 42.9 tok/s | 50.4 tok/s | 1.68× | — |
| Stock `llama.cpp -cmoe` | 23.2 tok/s | 30.1 tok/s | 1.00× | — |

---

## 🚀 3. Установка и запуск

```bash
# Linux: предсобранные бинарники CUDA 12.8 / Vulkan (или сборка: ./scripts/build_linux_cuda.sh --v1.2)
curl -fsSL https://raw.githubusercontent.com/V3sr/chonk.cpp/main/scripts/install.sh | bash

# Автодетект VRAM, RAM, ядер CPU и архитектуры GGUF
chonk --model /path/to/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \
      --draft /path/to/mtp-NemoChonk-Nano-Q3Kout-Q2Kexp.gguf

# Для других MoE (включая Qwen4-35B-A3B) обобщённый prefetch включается флагом:
LLAMA_CHONK_MOE_PREFETCH=1 chonk --model /path/to/qwen4-35b-a3b.gguf --experimental-prefetch
```

---

## 🔗 4. Практическая ценность

- Прямой кандидат для ускорения локальных MoE-моделей вроде **`Qwen4-35B-A3B`** или **`NemoChonk-Nano-95B`** на консьюмерских GPU с 16–24 ГБ VRAM без потери точности (`exact token parity` подтверждена).
- Показывает, что `llama.cpp` уже получил `--moe-cache-fit`, а `chonk.cpp` выжимает сверху перекрытие PCIe-трансферов, lookahead-престейджинг и компактный откат для `MTP-2`.
