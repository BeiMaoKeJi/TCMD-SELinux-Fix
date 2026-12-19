# TCMD SELinux Fix

修复 ColorOS（一加/OPPO）上 `system_server` 连接 `/dev/socket/tcmd` 被 SELinux 拒绝，导致内核日志每秒产生一条 `avc: denied` 的问题。

作者：北猫

## 现象

刷入或提权后，`dmesg` 中持续刷屏：

```
avc: denied { connectto } for comm="TcmReceiver" path="/dev/socket/tcmd"
scontext=u:r:system_server:s0 tcontext=u:r:vendor_tcmd:s0 tclass=unix_stream_socket permissive=0
```

每秒一条，长期累积会污染日志、增加无谓的 I/O 与耗电。功能上通常不缺失（通话、网络、截屏、相机不走该 socket），属于纯噪声型问题。

## 原理

模块向 SELinux 策略追加一条允许规则：

```
allow system_server vendor_tcmd unix_stream_socket connectto
```

KernelSU / Magisk 会在开机早期（`post-fs-data` 阶段）把模块目录下的 `sepolicy.rule` 注入系统策略，规则生效后拒绝日志立即停止。

## 适用环境

- 一加 11（PHB110）/ ColorOS 17（测试环境）
- 其他 ColorOS / OxygenOS 上出现同类 `tcmd` 拒绝的机型同样适用
- KernelSU、Magisk、APatch 均可安装

## 安装

**KernelSU / APatch**

在管理器内选择「安装模块」，选中本 zip 即可。

**Magisk**

Magisk App → 模块 → 从本地安装，选中本 zip。

**命令行（KernelSU）**

```sh
ksud module install tcmd_selinux_fix.zip
```

安装完成后**重启一次**，规则由开机流程加载。验证方式：

```sh
su -c "ksud sepolicy check 'allow system_server vendor_tcmd unix_stream_socket connectto'"
su -c "dmesg | grep -c tcmd"
```

重启后等待 10 秒再查一次计数，数字不再增长即生效。

## 临时 root（LKM late-load）说明

若设备使用 `ksud late-load` 临时加载 KernelSU，重启后 KSU 不处于激活状态，模块不会被加载。此场景下请在每次提权后手动执行：

```sh
su -c "ksud sepolicy patch 'allow system_server vendor_tcmd unix_stream_socket connectto'"
```

成功时输出：

```
NormalPerm(NormalPerm { op: "allow", source: ["system_server"], target: ["vendor_tcmd"], class: ["unix_stream_socket"], perm: ["connectto"] })
```

该补丁仅在内核内存生效，重启失效，属预期行为。

## 卸载

管理器内卸载模块并重启，或删除 `/data/adb/modules/tcmd_selinux_fix` 后重启。

## 免责

修改 SELinux 策略属于系统级改动，请在了解风险的前提下使用。规则仅放行 `system_server` 对 `vendor_tcmd` 的 `unix_stream_socket connectto`，不涉及其他权限，作用面已尽量收窄。

## 许可与署名

Copyright (C) 2026 北猫

本项目以 GNU General Public License v3.0 发布，完整条款见 [LICENSE](LICENSE)。

任何二次分发、修改或衍生作品，必须保留原作者署名「北猫」及本仓库地址，并以相同许可（GPL-3.0）开源。