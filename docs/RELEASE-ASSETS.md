# Release 资产索引（QemuGuest 运行时）

`QemuGuest/` 的大二进制不入 git（主仓库 `.gitignore` 的 `/QemuGuest/`），全部通过本仓库的 GitHub Release 附件分发。

- **机器可读索引**：`tools/assets.json`（每条资产带 `tag` / `size` / `sha256`；运行时 zip 与 build-inputs 可分属不同 tag）
- **取件**：`tools/fetch-assets.ps1`（按索引下载 → SHA-256 校验 → 解压；缓存 `%LOCALAPPDATA%\CatClawQemuAssets`）
- **打包**：`tools/pack-assets.ps1`（从主仓库 `QemuGuest/` 重打 zip；自动排除 `*.bak` / `*.pre-*` / 退役件）

## 1. 当前资产：`vm-assets-v2`（2026-12-18）

Release：<https://github.com/kankejiang/CatClaw.Qemu/releases/tag/vm-assets-v2>

| 附件 | 字节 | SHA-256 | 用途 |
|---|---:|---|---|
| `qemu-guest-win64.zip` | 278,668,891（265.8 MB） | `40764493e656ccb50fb42d7c3e7879f651ec5911876c49366b021dd07edfcc0b` | QemuGuest 运行时；解压到 `<主仓库>/QemuGuest/` |

解压后：**155 个文件 / 362,636,125 字节（345.85 MB）**

| 内容 | 说明 | SHA-256（前 16 位） |
|---|---|---|
| `qemu-system-x86_64.exe` + 110 个 DLL + `share/`（43 件） | QEMU win64 运行时（图形栈已裁剪，`-nographic` 无头运行） | `47d57a6072e0bb3b`（exe） |
| `x86guest/vmlinuz-6.1.0-50-amd64` | Debian 6.1 内核（含 `binder_linux.ko`） | `653421d9774c0de2` |
| `x86guest/art_initrd_x64.gz` | **slim2** initrd：211.32 MB（221,587,614 B）/ 解压 518,880,860 B | `09d461aa4af27aae` |
| `PROVENANCE.md` | 随包来源说明（同主仓库 `QemuGuest/PROVENANCE.md`） | — |

排除：`*.bak` / `*.pre-*`（例如本机 12-14 之前的 `art_initrd_x64.gz.bak` 211.32 MB 不入包）。

## 2. 历史资产：`vm-assets-v1`（2026-10-03 建立 / 10-05 更新）

Release：<https://github.com/kankejiang/CatClaw.Qemu/releases/tag/vm-assets-v1>

| 附件 | 字节 | SHA-256（前 16 位） | 状态 |
|---|---:|---|---|
| `qemu-guest-win64.zip` | 465,031,310（443.5 MB） | `18e2e8552ff0cc3c` | **已被 v2 取代**；原版 initrd 416.15 MB，仅留作回滚 |
| `guest-build-inputs.tar.gz` | 29,797,398（28.4 MB） | `15405edac95dab84` | 仍在用：guest 重建构建输入（`assets.json` 中 tag=`vm-assets-v1`） |
| `x86guest-build-inputs.tar.gz` | 646,409,681（616.5 MB） | `4573db356ad280ad` | 仍在用：x86 guest 重建输入（`assets.json` 中 tag=`vm-assets-v1`） |

## 3. initrd 版本演进

| 时间 | 版本 | initrd | 说明 |
|---|---|---|---|
| 2026-10-05 | `vm-assets-v1` | 416.15 MB（解压 839,156,804 B） | 2026-10-03 起只剩 x86 线；10-05 重打，guest initrd **含崩溃现场常开**（信号哨兵默认开，现场写 `/data/catclaw/sig-crash.log`，`/data` 为持久 ext4 盘）。 |
| 2026-11-29 | slim1 | 211.3 MB | initrd 瘦身 −46%；冷启 11.5 s → 7.5 s（主仓库 `docs/PLAN-20261129-art-guest-slimming.md`）。 |
| 2026-12-14 | **slim2**（当前 v2） | 211.32 MB | 重打 `/init`：持久盘首启格式化兜底、去固定 `sleep 1`、多桥错峰 `bdelay` 2 s、逐桥 `CATCLAW_GUARD_PORT`；`-Ximage` / verifier 补丁在内。三桥冷启约 29 s → 11 s（主仓库 `docs/ART-VM-性能优化.md`）。slim3/4/5 的 gb.dex 重建实验不可用、未部署。 |
| 2026-12-18 | `vm-assets-v2` | slim2 | 打包上传 `vm-assets-v2`，`tools/assets.json` 指向它；主仓库 `QemuGuest/PROVENANCE.md` 同步。 |

> 旁注：同日发布的主仓库 0.3.7 安装包记录用 initrd 为 389.63 MB（旧原版 416.15 MB 经 gzip -9 重压，解压 839,156,804 B）；
> 本仓库 v2 用的是更新的 slim2，两者不是同一份，详见主仓库 `docs/ART-VM-性能优化.md`。

## 4. 取件

```powershell
# 主仓库根目录
pwsh tools/fetch-assets.ps1              # mpv-2.dll + QemuGuest（转调本仓库 tools/fetch-assets.ps1）
pwsh tools/fetch-assets.ps1 -SkipMpv     # 只取 QemuGuest → <主仓库>/QemuGuest/

# 本仓库
pwsh tools/fetch-assets.ps1 -Dest ..\CatClawVideo
```

- 缓存：`%LOCALAPPDATA%\CatClawQemuAssets`；命中且 SHA-256 一致直接用，不符重下；校验失败即删，不会解出半个包。
- 当前主程序取件位置：`<主仓库>/QemuGuest/`（MAUI 版移除后，旧 `CatClawVideo.Maui\QemuGuest` 路径已废止）。

## 5. 发新版（vm-assets-vN）

```powershell
# 1) 重打 zip（默认输出 .\_assets\qemu-guest-win64.zip 与 .\_assets\assets.json）
pwsh tools/pack-assets.ps1 -QemuGuestDir ..\CatClawVideo\QemuGuest -OutDir .\_assets -Tag vm-assets-v3
# 2) 写 release notes 并发布（附件 = zip）
gh release create vm-assets-v3 --repo kankejiang/CatClaw.Qemu --title "VM assets v3 — ..." --notes-file notes.md .\_assets\qemu-guest-win64.zip
# 3) 更新 tools/assets.json：qemu-guest-win64.zip 条目的 tag / size / sha256（build-inputs 条目保持 vm-assets-v1）
# 4) 同步主仓库 QemuGuest/PROVENANCE.md、.gitignore 注释与本文件，再提交两个仓库
```
