[中文](README.md) | **English**

# rooted-modules

Buliugu's Android root modules — **a catalog / index**.

> This repo holds no code; it is just an index. Each module has its own repo, issues, and releases — follow the links.
> Scope: Magisk / KernelSU / Xposed (Vector) modules in the HyperOS / MIUI ecosystem.

## Modules

| Module | Description | Repo | License |
|---|---|---|---|
| **island-redirect**<br>岛·浏览器重定向 | Redirects the HyperOS Super Island / clipboard-URL pill's "open" action to the system default browser instead of forcing the Mi Browser. Hooks all of aicr's launch convergence points plus a resolve-side gate, piercing unknown paths across OS generations. | [buliugu-labs/island-redirect](https://github.com/buliugu-labs/island-redirect) | [MITNC-1.1](https://github.com/buliugu-labs/island-redirect/blob/master/LICENSE) (source-available) |
| **sys_logger**<br>系统黑匣子 | KernelSU low-level telemetry blackbox: dual-tier JSONL (fast sysfs/proc + medium dumpsys) + events (boot / foreground switch / crash·ANR) + accordion WebUI. | [buliugu-labs/sys_logger](https://github.com/buliugu-labs/sys_logger) | AGPL-3.0 |
| **kernelsu-battery-care**<br>电池养护 | KernelSU battery-care module set: current-limited charging to cut heat & battery wear (learn mode / SOC tiers / thermal guard) + read-only charging log with level alerts. | [buliugu-labs/kernelsu-battery-care](https://github.com/buliugu-labs/kernelsu-battery-care) | AGPL-3.0 |

## General install prerequisites

- Android 8.0+, rooted (Magisk / KernelSU both fine)
- **Magisk / KernelSU modules** (sys_logger, kernelsu-battery-care): flash / enable per each repo's instructions
- **Xposed / Vector module** (island-redirect): needs the Vector (zygisk_vector) or LSPosed framework; scope `com.xiaomi.aicr`

## About the licenses

Each module carries its own license — see each repo:

- `island-redirect` uses **MITNC-1.1** (MIT + No Capture): grants MIT-style rights (including commercial use) to everyone **except "Excluded Parties"** — AI labs that train general-purpose models on publicly available works while asymmetrically restricting public research, or VIP-gating frontier models to hand-picked partners. It is **source-available, not OSI open source** (`NC` = No Capture, NOT NonCommercial).
- `sys_logger` / `kernelsu-battery-care` use **AGPL-3.0** (strong copyleft, open source).

---

Attribution: buliugu-labs × Qwen4-35B