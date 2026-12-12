---
title: "nvdriver: Clean-room Open-Source Linux kernel драйвер для NVIDIA GPU на чистом #![no_std] Rust с поддержкой CUDA, Vulkan и снятием софтовых блокировок"
repo: "https://github.com/nvdriver/nvdriver"
category: "06_developer_tools_and_apps"
tags: [nvdriver, rust, no-std, linux-kernel, nvidia, gpu-driver, cuda, vulkan, wayland, hbm2, rdma, systems-programming]
stars: "7.8k+"
date: 2026-12-11
---

# 🖥️ nvdriver (`nvidia_rs.ko`): Clean-room Linux kernel драйвер для NVIDIA GPU на `#![no_std]` Rust

> **Ссылка на репозиторий:** [https://github.com/nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) (Windows-порт: [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows))  
> **Категория:** `06_developer_tools_and_apps`  
> **Звёзды GitHub:** 7,810+ ★ (#7 Monthly 9 декабря 2026, +6,212 ★ за месяц)  
> **Стек:** `#![no_std]` Rust, Linux Kernel Modules (`nvidia_rs.ko`, `nvidia_rs_modeset.ko`, `nvidia_rs_drm.ko`, `nvidia_rs_peermem.ko`), `CONFIG_MODVERSIONS` мосты, `x86_64` & `arm64`

---

## 🎯 1. В чём прорыв: полноценная drop-in замена закрытого драйвера NVIDIA без искусственных ограничений

Закрытый драйвер ядра NVIDIA годами страдал от двух проблем: жёсткого софтового сегментирования (искусственные запреты на PCIe P2P, число сессий NVENC, вычисления на майнинг-картах, лицензирование vGPU, закрытый доступ к профилировщикам без root) и огромной унаследованной C-кодовой базы.

**`nvdriver` (`nvidia_rs.ko`)** — это написанный с нуля (clean-room) открытый драйвер ядра Linux на **`#![no_std]` Rust**, работающий как **drop-in замена** с **немодифицированным userspace NVIDIA**:
* Стандартные `libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, `NVENC`/`NVDEC`, PyTorch, cuDNN, NCCL, `llama.cpp`, Vulkan и OpenGL работают без пересборки.
* Единая кодовая база покрывает все поколения GPU: от **pre-GSP** (Maxwell, Pascal, Volta) до **GSP-RM** (Turing, Ampere, Hopper, Ada Lovelace, Blackwell и Rubin) на `x86_64` и `arm64`.

```mermaid
flowchart TD
    subgraph Userspace["Немодифицированный Userspace NVIDIA & Linux"]
        CUDA["libcuda.so · PyTorch · cuDNN · NCCL · llama.cpp"]
        GFX["Vulkan · OpenGL · Wayland / X11 (KMS)"]
        Tools["nvidia-smi · NVML · ncu/nsys · btop / nvtop / Prometheus"]
    end

    subgraph Kernel["nvdriver — #![no_std] Rust Kernel Stack"]
        Core["nvidia_rs.ko<br/>PCI / MMU / Pre-GSP & GSP-RM boot<br/>P2P / NVLink / dma-buf / GPUDirect RDMA"]
        DRM["nvidia_rs_modeset.ko & nvidia_rs_drm.ko<br/>KMS CRTC, DP/HDMI/eDP, EDID, VRR/G-Sync"]
        Bridges["CONFIG_MODVERSIONS мосты<br/>(совместимость со стоковыми nvidia-uvm.ko / nvidia-drm.ko)"]
        Hwmon["Нативный /sys/class/hwmon<br/>(температура, ватты, частоты, утилизация)"]
    end

    Userspace --> Core & DRM & Hwmon
    Core <--> Bridges
```

---

## 🔓 2. Снятие искусственных софтовых блокировок и аппаратный тюнинг

Главное отличие `nvdriver` для ML-инженеров и владельцев локальных ферм — **отсутствие искусственных ограничений драйвера**:

* **Multi-GPU P2P и RDMA:** включены PCIe и Dynamic BAR1 P2P (`RMDynBar1P2PEnable=1`, `RMDisableFeatureDisablement=1`, опциональные PCIe P2P Atomics), Resizable BAR1 по умолчанию, нативный Linux `dma-buf` + `P2PDMA` / GPUDirect RDMA.
* **Снятие лимитов на вычисления и кодирование:** неограниченные сессии NVENC, полноценный compute и PRIME render offload на майнинг- и датацентровых картах (`CMP 100-210`, `170HX`, `90HX`–`30HX`, `P102-100`), vGPU/SR-IOV без CPUID и GRID-таймеров.
* **Тонкие флаги для ML и профилирования:**
  * `unlock_tensor_fp32_acc=1` — opt-in разблокировка SM Speed-Select FP32-accumulate Tensor;
  * `unpriv_profiling=1` (включено по умолчанию) — запуск `ncu`/`nsys`/CUPTI без прав `root`;
  * `disable_ecc=1` — переключение ECC без перезагрузки.
* **Разгон памяти HBM2 / HBM2e / GDDR5X в рантайме:**
  * На **Tesla V100 (`GV100`)** флаг `v100_hbm_ndiv=82` поднимает HBM2 до заводских 1107 MHz (уровень V100S, **+26.2% пропускной способности — 1,041.7 GB/s на карту / 8.33 TB/s на 8×V100**) + динамический P0 boost (`1290–1425 MHz`) с 1 Hz термозащитой и автоматическим откатом при ошибке.
  * Аналогичные профили для P100 (`p100_hbm_ndiv`), A100 (`ga100_hbm_ndiv`) и таймингов GDDR5X на Pascal (`gddr5x_timing_profile`).
* **Нативная Linux-телеметрия:** экспорт датчиков прямо в `/sys/class/hwmon` (`temp1_input`, `power1_average`, `gpc_clock_mhz`, `mem_clock_mhz`, `gpu_util_pct`) — работает с `lm-sensors`, `btop`, `nvtop` и `Prometheus node_exporter`.

---

## 💡 3. Главные инженерные выводы

1. **Rust в ядре Linux вышел на уровень тяжелых GPU-драйверов:** `#![no_std]` драйвер, способный поднять PyTorch, NCCL, Vulkan и Wayland поверх одного кода от Maxwell до Rubin, — историческая веха для открытой экосистемы.
2. **Вторая жизнь для серверных и б/у ML-карт:** Разблокировка PCIe P2P, HBM2 до 1 TB/s на V100 и полноценного compute на CMP-картах радикально снижает порог входа для домашних и исследовательских GPU-кластеров.
3. **Связь с базой знаний:** Логично дополняет [Linux Kernel & Container Hardening](file:///home/blackzeshi/Documents/Notes/05_security_osint_and_guardrails/linux-kernel-and-container-hardening.md), [gputaskman](file:///home/blackzeshi/Documents/Notes/06_developer_tools_and_apps/gputaskman.md) и [AI Infra Book](file:///home/blackzeshi/Documents/Notes/01_llm_architecture_and_training/ai-infra-book.md).
