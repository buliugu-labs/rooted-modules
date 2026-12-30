**中文** | [English](README.en.md)

# rooted-modules

步六孤程 的 Android root 模块合集 —— **索引门面 / catalog**。

> 本仓库不存放代码，只做目录：每个模块有自己独立的仓库、issue 与 release，点链接过去即可。
> 收录范围：HyperOS / MIUI 生态下的 Magisk / KernelSU / Xposed(Vector) 模块。

## 模块一览

| 模块 | 简介 | 仓库 | 许可 |
|---|---|---|---|
| **island-redirect**<br>岛·浏览器重定向 | HyperOS 超级岛 / 剪贴板网址药丸的"打开"动作改走系统默认浏览器，不再强塞小米浏览器。钩住 aicr 全部启动收口点 + resolve 侧闸门，击穿各代 OS 的未知路径。 | [buliugu-labs/island-redirect](https://github.com/buliugu-labs/island-redirect) | [MITNC-1.1](https://github.com/buliugu-labs/island-redirect/blob/master/LICENSE)（source-available） |
| **installer-unblock**<br>安装拦截抹除 | 去掉 HyperOS/MIUI 安装器"检测到涉诈风险应用……已禁止安装！"的硬拦截（安装按钮被移除只留取消）。钩住安装器全部 Gson 反序列化入口，递归清洗 CloudParams 风险字段；13P / P7P 双机实测通过（13P UI 安装端到端装完）。 | [buliugu-labs/installer-unblock](https://github.com/buliugu-labs/installer-unblock) | [MITNC-1.1](https://github.com/buliugu-labs/installer-unblock/blob/main/LICENSE)（source-available） |
| **sys_logger**<br>系统黑匣子 | KernelSU 底层遥测黑匣子：双层 JSONL（快档 sysfs/proc + 中档 dumpsys）+ 事件（boot / 前台切换 / 崩溃·ANR）+ 手风琴 WebUI。 | [buliugu-labs/sys_logger](https://github.com/buliugu-labs/sys_logger) | AGPL-3.0 |
| **kernelsu-battery-care**<br>电池养护 | KernelSU 电池养护模块组：限流充电降温减磨损（学习模式 / SOC 分层 / 热守护）+ 只读充电日志与告警。 | [buliugu-labs/kernelsu-battery-care](https://github.com/buliugu-labs/kernelsu-battery-care) | AGPL-3.0 |

## 安装通用前提

- Android 8.0+，已 Root（Magisk / KernelSU 均可）
- **Magisk / KernelSU 模块**（sys_logger、kernelsu-battery-care）：按各自仓库说明刷入 / 启用
- **Xposed / Vector 模块**（island-redirect、installer-unblock）：需 Vector（zygisk_vector）或 LSPosed 框架，作用域分别勾 `com.xiaomi.aicr` / `com.miui.packageinstaller`

## 关于许可

各模块许可不同，以各自仓库为准：

- `island-redirect` / `installer-unblock` 用 **MITNC-1.1**（MIT + No Capture）：对"被排除方"——即拿公开作品训练通用 AI 模型、却又不对称地限制公众研究或把前沿模型 VIP 门控给手挑伙伴的实验室——以外，向所有人授予 MIT 式宽松权利（含商业）。属 **source-available，非 OSI 开源**（`NC` = No Capture，不是 NonCommercial）。
- `sys_logger` / `kernelsu-battery-care` 用 **AGPL-3.0**（强 copyleft 开源）。

---

署名：buliugu-labs × Qwen4-35B