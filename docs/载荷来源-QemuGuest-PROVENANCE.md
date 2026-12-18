> **2026-12-18 更新（当前，`vm-assets-v2`）**：运行时载荷 `qemu-guest-win64.zip` 已重打上传到
> Release `vm-assets-v2` —— **278,668,891 字节（265.8 MB）**，sha256
> `40764493e656ccb50fb42d7c3e7879f651ec5911876c49366b021dd07edfcc0b`；解压 **155 个文件 /
> 362,636,125 字节（345.85 MB）**。本版 initrd 换成 **slim2**：`x86guest/art_initrd_x64.gz`
> 211.32 MB（221,587,614 B），解压 518,880,860 B，sha256 `09d461aa4af27aaeca9e2aadcd0ce52fa02fa1e1ff6fe24ff0d800b40edf391f`
> —— 2026-11-29 瘦身（390.9 → 211.3 MB）与 2026-12-14 `/init` 优化之后重打的版本（主仓库
> `docs/ART-VM-性能优化.md`）。取件：主仓库根 `pwsh tools/fetch-assets.ps1`；索引 `tools/assets.json`
> （tag=`vm-assets-v2`）。旧 `vm-assets-v1` 的 443.5 MB zip（原版 initrd 416.15 MB）已被取代，仅留作回滚；
> v1 的两个 build-inputs 附件（`guest-build-inputs.tar.gz` / `x86guest-build-inputs.tar.gz`）仍在使用。
>
> **2026-10-05（历史，`vm-assets-v1`）**：v1 重打并覆盖上传 —— 465,031,310 B，sha256 `18e2e8552ff0cc3c…`；
> 该版起 guest initrd 含**崩溃现场常开**（信号哨兵默认开，现场写 `/data/catclaw/sig-crash.log`，`/data`
> 为持久 ext4 数据盘），详见主仓库 `docs/调试报告-崩溃现场常开-20261005.md`。
> **2026-10-03（历史）**：aarch64/TCG 旧线（`qemu-system-aarch64.exe`、`pkg_kernel`、`pkg_initrd.gz`、
> `art_initrd.gz`、`art_initrd_merged.gz`）与 x86 构建中间件退役删除，运行时只剩 x86_64 线。

# QemuGuest（QEMU ART guest 运行时）

Windows 上承载 **x86_64 Android 13 ART guest**（爬虫桥 / TVBox jar 壳解壳 / 直播源）的 QEMU 运行时，
随应用分发到 `<app>/QemuGuest/`。载荷从 `AppContext.BaseDirectory/QemuGuest` 加载，宿主侧实现见
`src/CatClaw.Qemu/`（`QemuArtGuest.cs` / `QemuHostRuntime.cs` 等），guest 侧构建工具链见 `guest/qemu-src/`。
（随包副本即主仓库根 `QemuGuest/PROVENANCE.md`，两者同源。）

⚠️ **必须有硬件虚拟化（WHPX）**：x86 线只认 WHPX，不可用直接判引擎不可用，**无软件模拟兜底**
（见 `QemuHostRuntime.StartLocked`；排障可用 `CATCLAW_QEMU_ACCEL=tcg` 强制）。

| 文件 | 说明 | sha256（前 16 位） |
|---|---|---|
| `qemu-system-x86_64.exe` | QEMU win64（x86_64 系统模拟） | `47d57a6072e0bb3b` |
| `share/` | 43 个 QEMU 运行时件（PC BIOS 等；x86 直启必需，aarch64 不需要） | — |
| 其余 110 个 DLL | QEMU 依赖（**图形栈已裁剪**：libGLESv2×3 / libEGL×2 / libvk_swiftshader 共 6 个 DLL 已移除，`-nographic` 无头运行不需要；其余硬依赖经存活探测确认保留） | — |
| `x86guest/vmlinuz-6.1.0-50-amd64` | Debian 6.1 内核（含 binder_linux.ko，init 负责 insmod） | `653421d9774c0de2` |
| `x86guest/art_initrd_x64.gz` | **slim2** initrd（2026-12-14）：busybox 基座 + Android 13 子集 + ART 13 + ndk_translation + 桥（`gb.dex`/`ui_stub.dex`）+ `artlaunch`；`/init` 用主仓库 `tools/initrd/art_init_20261214.sh` 重打（`tools/initrd/repack_art_init.py`） | `09d461aa4af27aae` |

slim2 里的 `/init` 修了：持久盘首启 `mke2fs` 兜底 / `resize2fs`、去掉固定 `sleep 1`（改轮询 `logdw`）、
多桥错峰 `bdelay` 默认 2 s、逐桥 `CATCLAW_GUARD_PORT`；`-Ximage` / ART verifier 补丁也在内。
⚠️ 当前 `gb.dex` 仍是 11 月 8 日前的旧版（294 KB / 253 类），**不要直接拿当前 `bridge.jar` 重打 gb.dex**
（会报 `NoSuchMethodError` / `dlopen EM_AARCH64`）；`CATCLAW_GUARD_PORT` 要等 gb.dex 更新后才生效。
细节见主仓库 `docs/ART-VM-性能优化.md`「发现但未在本轮实施的问题」。

### 改 initrd 时的两条硬规矩（都踩过）

1. **`artlaunch` 与 `system/bin/artlaunch` 是两条独立条目**，init 起的是**后者**。
   只换一条 = 换了个寂寞（2026-10-05 现场）。必须用 `replace_initrd_entries.py` 一次换多条。
2. **部署包里的 `/init` 曾比仓库脚本多 crc16 修复**（持久盘挂载前提）。照仓库脚本重新生成
   `/init` 就等于把别人的修复倒回去 ⇒ 注入前一律先 `dump_initrd_entry.py --check` 比对。
   （slim2 的 `/init` 已含 crc16 修复与 `mke2fs` 兜底。）

### 其它约定

- **端口**：桥监听 `18600`（TCP 行协议），guest 以 `10.0.2.2` 回连宿主控制/媒体口。
  改端口需重新组装 initrd，并同步宿主 `QemuArtGuest` 的对应常量。
- **崩溃现场**：`artlaunch` 信号哨兵默认开，崩溃写 `/data/catclaw/sig-crash.log`；`CATCLAW_SIGTEST=<秒>` 仅实验用。
- **进程生命周期**：QEMU 只由应用按需启动（懒启动），空闲自动回收；子进程挂在 KillOnClose 的
  Job Object 上，应用退出/崩溃不会留下孤儿 VM。桥进程 139 死由 **guest 内 init 监督器**
  原地重启（VM 与 `/data` 不动），宿主无需重启 VM。
