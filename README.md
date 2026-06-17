# Labyrinx — Python Code Protection

**Turn Python projects into protected, self-contained application folders. Seven layers of obfuscation. Native x64 compilation via Cython. No Python install required on the target machine.**

[![Download](https://img.shields.io/badge/Download-Setup_(33_MB)-1e3a5f)](https://github.com/Labyrinx-dev/Labyrinx-dev.github.io/releases/download/v1.0/Labyrinx_setup.exe)
[![Website](https://img.shields.io/badge/Website-labyrinx--dev.github.io-3b82f6)](https://labyrinx-dev.github.io)
[![Pro](https://img.shields.io/badge/Subscribe-Pro_$9/mo-3b82f6)](https://labyrinx.lemonsqueezy.com/checkout/buy/d9731dc3-df7c-441c-b308-310696483a92)
[![Enterprise](https://img.shields.io/badge/Subscribe-Enterprise_$29/mo-7c3aed)](https://labyrinx.lemonsqueezy.com/checkout/buy/d97c655e-ebd8-4370-b868-158498d220d3)

---

## What Labyrinx Does

Labyrinx obfuscates your Python source code, compiles it to native x64 machine code via Cython, and assembles a self-contained folder your customers can run immediately. No EXE packing — just clean, AV-friendly distribution.

| Layer | Protection | Tier |
|-------|-----------|------|
| 1. Name Obfuscation | Variables, functions, classes renamed to random tokens | Freemium |
| 2. Control Flow Flattening | Function logic restructured into non-linear paths | Pro |
| 3. String Encryption | Every string literal encrypted — invisible to `strings.exe` | Pro |
| 4. Module Encryption | Entire source protected in a wrapped blob | Pro |
| 5. Module Encryption (AES-256) | AES-256 encrypted — decompilation yields opaque ciphertext | Enterprise |
| 6. Anti-Debug | Multiple detection techniques across multiple layers | Enterprise |
| 7. Code Virtualization | Custom VM with per-build randomized instruction set | Enterprise |

## Quick Start

1. **Download** Labyrinx Setup (33 MB) — runs in Freemium mode at no cost
2. **Open a Python project** — Labyrinx scans imports and discovers dependencies
3. **Click Build** — obfuscated `.pyd` files + embedded Python = self-contained folder
4. **Zip and ship** — customers double-click and run, no Python install needed

## Requirements

| | What |
|---|---|
| **Build machine** | Windows 10+ 64-bit, Python 3.13, Cython, VS Build Tools 2022 |
| **Target machine** | Windows 10+ 64-bit — no Python needed |

## Output Structure

```
MyApp/
├── MyApp.exe              ← click-to-run (~30 KB)
├── MyApp.bat              ← fallback launcher
├── python313.dll          ← embedded Python
├── python313.zip          ← compressed stdlib
├── *.pyd                  ← your code (Cython -> native x64)
├── Labyrinx runtime        ← protection modules
└── Lib/site-packages/     ← third-party deps
```

## Pricing

| | Freemium | Pro | Enterprise |
|---|---|---|---|
| **Price** | Free | $9/month | $29/month |
| **Max Level** | 2 | 4 | 7 |
| **String Encryption** | — | ✅ | ✅ |
| **Module Encryption** | — | ✅ | ✅ (AES-256) |
| **Code VM** | — | — | ✅ |
| **Anti-Debug** | — | — | ✅ |
| **License System** | — | ✅ | ✅ |

## Why Folders Instead of a Single EXE?

- **AV-friendly** — no EXE packing, no shellcode, no false positives
- **Starts instantly** — no temp extraction, no decryption overhead
- **Incremental updates** — replace individual `.pyd` files
- **Transparent** — customers see plain files, not an obfuscated packer

## Links

- 🌐 **Website:** [labyrinx-dev.github.io](https://labyrinx-dev.github.io)
- 📥 **Download:** [Labyrinx Setup](https://github.com/Labyrinx-dev/Labyrinx-dev.github.io/releases/download/v1.0/Labyrinx_setup.exe) (33 MB)
- 🛒 **Pro ($9/mo):** [Subscribe](https://labyrinx.lemonsqueezy.com/checkout/buy/d9731dc3-df7c-441c-b308-310696483a92)
- 🛒 **Enterprise ($29/mo):** [Subscribe](https://labyrinx.lemonsqueezy.com/checkout/buy/d97c655e-ebd8-4370-b868-158498d220d3)

---

(c) 2026 Labyrinx. All rights reserved.
