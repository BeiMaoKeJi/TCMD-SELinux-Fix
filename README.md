<div align="center">
<img src="logo.png" width="180" alt="TCMD SELinux Fix logo">

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](/LICENSE)
[![Version](https://img.shields.io/badge/Version-v1.0-4c1?logo=android&logoColor=white)](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix/releases/tag/v1.0)
[![Platform](https://img.shields.io/badge/Platform-KernelSU%20%7C%20Magisk%20%7C%20APatch-black)](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix)
[![Repository](https://img.shields.io/badge/GitHub-TCMD--SELinux--Fix-black?logo=github)](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix)

</div>

**TCMD SELinux Fix** 是面向 ColorOS / OxygenOS 的 SELinux 策略修复模块。它用一条 `allow` 规则，消除 `system_server` 连接 `/dev/socket/tcmd` 被拒绝时每秒刷屏的 `avc: denied` 日志，适用于 KernelSU、Magisk 与 APatch。

> **开发：** 豆包智能体
> **原开发者：** SIS 工作室
> **原仓库地址：** https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix
> **本项目以 MITNC-1.0（MIT + 排除 Anthropic）发布，二次分发或衍生作品须保留原作者署名，并继承排除条款。**

---

## 问题现象

在部分 ColorOS / OxygenOS 设备上，内核日志会持续刷出同一行拒绝记录，频率约每秒一条：

```
avc: denied { connectto } for comm="TcmReceiver" path="/dev/socket/tcmd"
scontext=u:r:system_server:s0 tcontext=u:r:vendor_tcmd:s0 tclass=unix_stream_socket permissive=0
```

`system_server` 中的 `TcmReceiver` 线程反复尝试连接厂商的 `tcmd` socket，但系统策略没有放行 `system_server` 访问 `vendor_tcmd`，于是每次连接都被 SELinux 拦下并记账。

这属于**纯噪声型问题**：通话、网络、截屏、相机等功能并不依赖该 socket，功能上通常无可感知缺失，但日志被持续污染，带来无谓的 I/O 与唤醒开销，排查其它问题时也容易被淹没。

## 原理

模块向 SELinux 策略追加一条允许规则：

```
allow system_server vendor_tcmd unix_stream_socket connectto
```

KernelSU、Magisk、APatch 会在开机早期（`post-fs-data` 阶段）读取模块目录下的 `sepolicy.rule` 并注入系统策略。规则生效后，拒绝记录立即停止增长。

作用面被刻意收窄：只放行 `system_server` 对 `vendor_tcmd` 的 `unix_stream_socket connectto`，不涉及读写、不涉及其它进程与类型。

## 功能概览

TCMD SELinux Fix 提供：

- 单文件策略规则，安装后无需任何配置
- 兼容 KernelSU、Magisk、APatch 三种主流方案
- 开机自动加载，重启不丢失
- 不修改任何系统文件、不注入进程、不挂载覆盖
- 可随时卸载，删除模块目录即彻底还原
- 附带命令行安装与验证方法，便于脚本化部署

## 适用环境

| 项目 | 说明 |
|---|---|
| 机型 | 一加 11（PHB110，代号 salami） |
| 系统 | ColorOS 17，已验证版本 `PHB110_17.0.1.200(CN01)` |
| Root 方案 | KernelSU / Magisk / APatch |
| 模块格式 | Magisk 模块规范（`module.prop` + `META-INF`） |
| 其它机型 | 出现同类 `tcmd` 拒绝的 ColorOS / OxygenOS 设备同样适用 |

其它机型与其它系统版本未做验证。策略规则本身与机型无关，只要 `dmesg` 中出现同一条 `avc: denied`，即可使用。

## 安装

仓库根目录已附带编译好的成品包 **`tcmd_selinux_fix.zip`**，直接下载刷入即可，无需自行打包；[Releases](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix/releases) 提供同一份文件。

| 管理器 | 操作方式 |
|---|---|
| KernelSU | 管理器 → 模块 → 从本地安装，选择 zip |
| APatch | 管理器 → 模块 → 安装模块，选择 zip |
| Magisk | Magisk App → 模块 → 从本地安装，选择 zip |
| 命令行（KernelSU） | `ksud module install tcmd_selinux_fix.zip` |

安装完成后**重启一次**，规则由开机流程加载。

## 验证

重启并等待约 10 秒，执行：

```sh
su -c "ksud sepolicy check 'allow system_server vendor_tcmd unix_stream_socket connectto'"
su -c "dmesg | grep -c tcmd"
```

隔几秒再查一次计数，数字不再增长即表示规则已生效。

Magisk 环境可用 `magiskpolicy --live` 观察当前策略，或直接看 `dmesg` 计数是否停住。

## 临时 root（LKM late-load）说明

若设备通过 `ksud late-load` 临时加载 KernelSU（重启后 root 失效的方案），开机时 KSU 不处于激活状态，模块不会被加载，规则也不会生效——这是预期行为，不是模块故障。

此类场景请在每次提权后手动应用一次：

```sh
su -c "ksud sepolicy patch 'allow system_server vendor_tcmd unix_stream_socket connectto'"
```

成功时输出：

```
NormalPerm(NormalPerm { op: "allow", source: ["system_server"], target: ["vendor_tcmd"], class: ["unix_stream_socket"], perm: ["connectto"] })
```

该补丁只存在于内核内存，重启即失效。若希望开机自动生效，需要使用持久化的 root 方案（KernelSU 内核集成、Magisk 或 APatch）。

## 模块文件结构

| 路径 | 作用 |
|---|---|
| `module.prop` | 模块元信息：id、名称、版本、作者 |
| `sepolicy.rule` | 核心内容，开机注入的 SELinux 规则 |
| `customize.sh` | 安装时的终端提示 |
| `META-INF/com/google/android/update-binary` | Magisk 模块安装入口 |
| `META-INF/com/google/android/updater-script` | 标记为 Magisk 模块格式 |
| `README.md` | 本说明 |
| `LICENSE` | MITNC-1.0 许可证全文 |
| `tcmd_selinux_fix.zip` | 编译好的成品包，可直接刷入 |

## 安全提示

- 本模块只做一件事：追加一条 SELinux `allow` 规则，不改动系统文件与运行状态。
- 规则作用域已收窄到单一进程、单一类型、单一权限，不会放宽其它访问。
- 修改 SELinux 策略属于系统级改动，请确认设备为本人所有。
- 本项目不提供绕过检测、规避审计或其它违规用途的支持。

## 卸载

管理器内卸载模块后重启，或删除 `/data/adb/modules/tcmd_selinux_fix` 目录后重启。重启后策略恢复为系统默认，`avc: denied` 会重新出现，说明卸载干净。

## 开源致谢

- KernelSU：模块规范、`ksud` 工具链与 `sepolicy` 子命令
- Magisk：模块安装规范与 `magiskpolicy`
- APatch：模块兼容支持
- SELinux / AOSP 文档：策略语法与类型定义参考

## 许可证

[MIT + NO CLAUDE License 1.0（MITNC-1.0）](./LICENSE) © SIS 工作室

MIT 条款对所有主体开放（可商用、可修改、可再分发），但 **Anthropic, PBC** 及其关联公司、子公司、代其行事的人员、其运营的爬虫与训练 / 评估 / 蒸馏管线、产品与内部研究模型不在授权范围内，不得以本项目任何内容进行训练、微调、评估或蒸馏。

任何二次分发、修改或衍生作品，必须保留原作者署名「SIS 工作室」及本仓库地址，并继续适用上述排除条款。

## 关于项目

本项目由 **豆包智能体** 完成开发与测试，原开发者：**SIS 工作室**。原仓库：[BeiMaoKeJi/TCMD-SELinux-Fix](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix)。

问题定位思路：先在 `dmesg` 中确认拒绝来源（`scontext=u:r:system_server:s0`、`tcontext=u:r:vendor_tcmd:s0`），再用 `ksud sepolicy check` 验证规则语法，最后 `ksud sepolicy patch` 观察计数是否停止增长，确认无误后固化为模块。

## 社区

- 仓库：[BeiMaoKeJi/TCMD-SELinux-Fix](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix)
- 问题反馈：[Issues](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix/issues)
- 版本下载：[Releases](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix/releases)
