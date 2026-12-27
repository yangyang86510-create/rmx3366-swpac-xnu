# RMX3366 / pipa (SM8250) xnu-12377 通用补丁与 SW-PAC 源码

适用于 realme GT 大师探索版（RMX3366）与小米平板 6（pipa，SM8250 / ARMv8.2-A）的 xnu-12377 通用补丁、构建配置与软件 PAC（SW-PAC）参考源码。

## 包含

- `pipa-swpac-src/`：PipaSwPac.{cpp,h}、PipaSwPacPatcher.{cpp,h}（ARMv8.2-A 无硬件 PAC 平台的软件模拟与补丁实现）
- `uni-pipa-ref-patches/xnu-12377/`：SM8250 专属 XNU 补丁（含挂进 sleh_synchronous / sleh_synchronous_sp1 的 03-sw-pac-sleh-synchronous.patch 及 01/02/04/05/06/08/09/10/11）
- `UniXNU-patches/xnu-12377/`：UniXNU 通用 xnu-12377 补丁（91 个）
- `scripts/`：rewrite-arm64e-pac.py、seal-fileset-fips-hmacs.py、seal-source-crypto-kernel.py
- `config/`：MASTER.arm64.bcm2837 及 stage4 / stage5a 构建配置

## 说明

仅包含开源补丁、脚本与配置，不包含任何 GPU addon、Adreno 私有驱动、闭源固件或 Apple 二进制文件。

## English

Generic xnu-12377 patches, build configs, and SW-PAC source files (PipaSwPac.{cpp,h}, PipaSwPacPatcher.{cpp,h}, plus sleh synchronous exception hooks) for SM8250 (ARMv8.2-A) devices (RMX3366 / pipa). Excludes all GPU addons, private Adreno drivers, proprietary firmware, and Apple binaries.
