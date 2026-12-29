# 设备

按机型代号查看各仓库的设备说明与适配记录。

## 快速安装

遵循标准打包流程的设备仓库（例如 [UniXNU/UniXNU-sheng](https://github.com/UniXNU/UniXNU-sheng)）无需配置任何 Secret，即可通过 GitHub Actions 构建并安装：

1. **Fork 并运行 CI**：Fork 设备仓库，打开 **Actions → `package` → Run workflow**，按需选择下表参数：

| 选项 | 说明 |
| --- | --- |
| `os` | 目标系统：`macos`（macOS 27.3）、`27`（iPadOS 27）、`26`（iPadOS 26）或 `17`（iPadOS 17） |
| `page_size` | `16k`（`macos` / `27` 默认）或 `4k`（可选；`26` / `17` 仅 `4k`） |
| `ram` | `all`（生成全部内存规格）、`8gb`、`12gb` 或 `16gb` |
| `data_size_gib` | 可选：新建 Data 镜像大小（GiB）；留空使用 `board.toml` 默认值 |
| `init_data` | 默认 `true`：无缓存时自动新建并跳过 OOBE，已有缓存则保留数据 |
| `unique_chip_id` | 可选：8 位 hex 平台 seed；留空读取 Secret `UNIXNU_UNIQUE_CHIP_ID`，再留空默认 `00000001`（macOS 首次启动由 `aks-data-identity=2` 生成每机独立身份） |
| `UNIXNU_LAB_PASSWORD` | 可选 Secret：手动指定 `unixnu` 账户密码；留空默认 `password` |
| `data_seed_url` / `data_seed_sha256` | 可选：导入已有 `data.dbr` 及其 SHA-256 |

2. **下载产物**：在完成的运行页面下载 `images-<os>-<page_size>-all`（或 `-<ram>`），选择与内存匹配的镜像（`boot-8gb.img`、`boot-12gb.img` 或 `boot-16gb.img`）。
3. **准备分区**：按[双系统分区](/zh/porting/dual-system-partition)完成一次分区布局。
4. **启动或刷写**：重启进入 `fastboot` 后执行：

```sh
# 临时测试启动（不修改 boot 分区）
fastboot boot boot-8gb.img

# 或刷入当前活动槽位（按需将 boot_a 替换为 boot_b）
fastboot flash boot_a boot-8gb.img
```

5. **首次登录**：默认跳过初始化向导并自动登录 `unixnu`（未配置 Secret 时默认密码 `password`），登录后请立即修改密码。

本地构建见[构建与启动](/zh/building)，移植与调试见[移植步骤](/zh/porting/steps)和[日志抓取](/zh/porting/log-capture)。

## 社区设备

| 设备 | 机型代号 | SoC | 来源数量 |
| --- | --- | --- | --- |
| [小米 13](/zh/devices/models/fuxi) | fuxi | SM8550 | 22 |

## 维护设备记录 {#adding-a-device}

按[记录指南](/zh/porting/records#publishing-and-reuse)发布设备配置与适配记录。
