# CatClaw.Qemu（猫爪影视 · 虚拟机套件）

猫爪影视（[CatClawVideo](https://github.com/kankejiang/CatClawVideo)）的 **虚拟机套件**：
把 TVBox 生态里“必须跑在真 Android + ARM native”的爬虫 / 壳 / 下载引擎，装进 QEMU 里的 ART guest。

## 三仓库

| 仓库 | 职责 |
|---|---|
| [CatClaw.Shared](https://github.com/kankejiang/CatClaw.Shared) | 猫爪家族共用基础库（与猫爪音乐共用） |
| [CatClawVideo](https://github.com/kankejiang/CatClawVideo) | 主程序：Windows = WinUI 3（C#）+ Rust 核心 + libmpv；Android = Kotlin / Jetpack Compose 原生实现（旧 .NET MAUI 版本已移除） |
| **CatClaw.Qemu**（本仓库） | 虚拟机套件：QEMU / ART guest 运行时 + 宿主侧引擎 + Java 桥与构建工具链 |

主仓库 `CatClawVideo.Core` 以 `ProjectReference` 引用本仓库 `src/CatClaw.Qemu/CatClaw.Qemu.csproj`；
Windows 应用的 `QemuGuest/` 运行时由主仓库根目录的 `tools/fetch-assets.ps1` 从本仓库 Release 资产取件。

## 目录

| 路径 | 说明 |
|---|---|
| `src/CatClaw.Qemu/` | 宿主侧引擎类库（C#，net11.0）：QEMU 进程管理、ART guest 桥、迅雷引擎控制、流代理、稀疏块设备、WHPX 探测、守卫解壳 VM |
| `guest/java/` | Java 桥源码（android stub + bridge server）与构建脚本（`build.cmd`） |
| `guest/qemu-src/` | guest 侧构建工具链（x86 mini guest 等）与 blobs |
| `tools/` | 资产打包 / 取件：`pack-assets.ps1`、`fetch-assets.ps1`、`assets.json` |
| `docs/` | 文档索引 [docs/README.md](docs/README.md)；资产索引与 initrd 演进 [docs/RELEASE-ASSETS.md](docs/RELEASE-ASSETS.md) |

## Release 资产（大二进制不进 git）

initrd、QEMU 运行时、随包 JRE 等大件不入 git，由本仓库的 GitHub Release 附件分发。
`tools/assets.json` 是机器可读索引（每条带 tag / size / SHA256），`tools/fetch-assets.ps1` 按它下载、校验、解压。

### 当前：`vm-assets-v2`（2026-12-18）

| 附件 | 大小 | SHA-256 | 说明 |
|---|---|---|---|
| `qemu-guest-win64.zip` | 265.8 MB（278,668,891 B） | `40764493e656ccb50fb42d7c3e7879f651ec5911876c49366b021dd07edfcc0b` | 解压到 `<主仓库>/QemuGuest/`：**155 个文件 / 345.85 MB**；initrd = **slim2**（211.32 MB，SHA-256 `09d461aa…`） |

zip 根即 `QemuGuest/` 内容：`qemu-system-x86_64.exe`、110 个依赖 DLL、`share/`（43 个 QEMU 运行时件）、
`x86guest/vmlinuz-6.1.0-50-amd64`、`x86guest/art_initrd_x64.gz`（slim2）、`PROVENANCE.md`。
不含任何 `*.bak` / `*.pre-*` 备份。

取件（主仓库根目录）：

```powershell
pwsh tools/fetch-assets.ps1              # mpv-2.dll + QemuGuest（后者转调本仓库 fetch-assets.ps1）
pwsh tools/fetch-assets.ps1 -SkipMpv     # 只取 QemuGuest → <主仓库>/QemuGuest/
```

或在本仓库：`pwsh tools/fetch-assets.ps1 -Dest ..\CatClawVideo`。
缓存 `%LOCALAPPDATA%\CatClawQemuAssets`；命中且 SHA-256 一致直接用，不符会自动重下，校验失败即删。

> 旧 `vm-assets-v1`（2026-10-03/05）的 `qemu-guest-win64.zip`（443.5 MB；原版 initrd 416.15 MB）已被 v2 取代，仅留作回滚；
> 它的 `guest-build-inputs.tar.gz` / `x86guest-build-inputs.tar.gz` 仍在使用（`assets.json` 中 tag 仍为 `vm-assets-v1`）。
> 完整资产表、initrd 演进与发新版流程见 **[docs/RELEASE-ASSETS.md](docs/RELEASE-ASSETS.md)**。

### initrd 为什么是 slim2

- 2026-11-29 瘦身：initrd 390.9 MB → **211.3 MB**，冷启 11.5 s → 7.5 s（`PLAN-20261129-art-guest-slimming.md`）。
- 2026-12-14 的 **slim2**：重打 `/init`——持久盘首启格式化兜底、去固定 `sleep 1`、多桥错峰 `bdelay` 2 s、
  逐桥 `CATCLAW_GUARD_PORT`；`-Ximage` / verifier 补丁在内。脚本见主仓库
  `tools/initrd/art_init_20261214.sh` 与 `tools/initrd/repack_art_init.py`（slim3/4/5 的 gb.dex 重建实验不可用，未部署）。
- 随包校验与细节：主仓库 `QemuGuest/PROVENANCE.md`（本仓库 `docs/载荷来源-QemuGuest-PROVENANCE.md`）。

### 发新版（打包上传）

```powershell
# 1) 用主仓库当前的 QemuGuest/ 重打 zip（自动排除 *.bak / *.pre-*；默认输出 .\_assets）
pwsh tools/pack-assets.ps1 -QemuGuestDir ..\CatClawVideo\QemuGuest -OutDir .\_assets -Tag vm-assets-v3
# 2) 发 Release（--notes-file 写明变更与 SHA；附件为 .\_assets\qemu-guest-win64.zip）
gh release create vm-assets-v3 --repo kankejiang/CatClaw.Qemu --title "VM assets v3 — ..." --notes-file notes.md .\_assets\qemu-guest-win64.zip
# 3) 更新 tools/assets.json 里 qemu-guest-win64.zip 条目的 tag / size / sha256 并提交
#    同步更新主仓库 QemuGuest/PROVENANCE.md、.gitignore 注释与 docs/RELEASE-ASSETS.md
```

## 构建

```powershell
dotnet build src/CatClaw.Qemu/CatClaw.Qemu.csproj
```

## 许可与合规

- 套件内含/依赖的第三方件（QEMU、Android/LineageOS 抽取件、OpenJDK 精简运行时 等）**只随 Release 分发**，不入 git。
- 迅雷 SDK 相关二进制与 appKey 属商业闭源 SDK 的未授权使用，用户已知情并选择打包，见主仓库 `THIRD-PARTY-NOTICES.md`。
