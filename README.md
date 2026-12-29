# fuxiCore

**fuxiOS = fuxi & iOS**：在小米 13（fuxi，SM8550）上运行 iPhone 17（V57AP）iOS 27.3.1（24C101）的完整工程。

fuxiOS 由两仓组成：

| 仓 | 内容 |
|---|---|
| 核仓 [magisk317/fuxiCore](https://github.com/magisk317/fuxiCore) | UniXNU core：构建入口、XNU 补丁流水线、prelink fixtures 与重锚、移植文档 |
| 板仓 [magisk317/fuxiOS](https://github.com/magisk317/fuxiOS) | 设备侧：board.toml / 固件配置 / 补丁 / fixtures / 板侧胶合与观察工具 |

## 核仓内容

- **构建入口与打包链**：`unixnu` 命令编排 deps → patches → build → pack → verify；组件经 `components.toml` 声明管理。
- **XNU 补丁流水线**：内核源码补丁系列按世代注册；prelink fixtures 与重锚工具链（27.3.1/24C101 坐标与实测证据）。
- **UEFI 固件构建**：mu_basecore / Silicium / DarwinBoot 固件基座集成。
- **移植文档**：`docs/porting/`（arm64e、display、audio、bring-up 等）；通用移植与构建指南另见 [unixnu.com](https://unixnu.com)。

## 编译指南

前置：macOS（Apple Silicon）或 Linux + LLVM ≥19 主机（本地未验证），Python ≥3.12，可用磁盘 ≥150 GiB（含 IPSW 物料缓存），可直连 Apple CDN。

```bash
git clone --recursive https://github.com/magisk317/fuxiCore.git   # 核仓
git clone --recursive https://github.com/magisk317/fuxiOS.git     # 板仓（与核仓同级）
cd fuxiOS
./scripts/package.sh            # 打包入口在板仓；参数与 Actions 用法见板仓 README
```

## 物料与分发边界

两仓**不分发任何第三方二进制**：Apple 系统物料（IPSW 内容）构建时从 Apple 官方 CDN 自取；
厂商固件（Adreno zap、传感器校装包等）不入仓，CI 经 Secrets 注入，本地构建按脚本提示自备。
构建产物（boot.img 等）含 Apple 代码派生内容，**请勿上传到 Release 或任何公开渠道**——法律与账号风险由上传者承担。

## 交流群

- [Telegram Group](https://t.me/+NR2QaQ4dlEgxYmNl)
- [QQ 频道](https://pd.qq.com/s/bmleyy1mj)

## 许可证

BSD-2-Clause-Patent（见 [LICENSE](LICENSE)，与板仓一致）。macOS/iOS profile 的内核与 Data seed 思路参考 [macOS-DroidVM](https://github.com/Droid-VM/macOS-DroidVM)（上游声明）。

## 致谢

- [UniXNU](https://github.com/UniXNU/UniXNU) —— 本工程的基础框架，感谢
- [Mrioosts/UniXNU](https://github.com/Mrioosts/UniXNU) 与 [Mrioosts/UniXNU-fuxi](https://github.com/Mrioosts/UniXNU-fuxi) —— fuxi 线的主要参考，感谢

完整致谢名单见[板仓 README](https://github.com/magisk317/fuxiOS#致谢)。

## 免责声明

本项目非消费级成品：设备经历过解锁、分区与数据擦除操作，设备损坏与数据丢失风险自负。
