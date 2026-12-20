# dsh-go-root

这是 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 的个人衍生项目，不是官方 DSH Go 构建，与上游项目没有隶属关系。

## 上游

当前同步到上游 `main` 的这一版：

- 仓库：https://github.com/ccch1mneyyy/dsh-Go
- 提交：[`62c448e5f49c4d25db57c56f0d6e303fe0852655`](https://github.com/ccch1mneyyy/dsh-Go/commit/62c448e5f49c4d25db57c56f0d6e303fe0852655)
- 说明：fix(workspace): fall back to system folder picker and typed path on pickerUnavailable (#4070)
- 上游发布基准：[v2.1.2](https://github.com/ccch1mneyyy/dsh-Go/releases/tag/v2.1.2)（`f5fd6e51f`）及后续两个修复提交（`#4067`、`#4070`），共计同步 `c38c48e1` 之后的 74 个官方 main 提交。
- **刻意跳过**：未合入 `#4065`（`5bde5690a` 插件门控 Android Root 基建）及依赖它的 `#4075`（NA v1.5），以完整保留本仓库无需安装插件即可直接使用 KernelSU / su Root 的机制。

本仓库应用版本名跟随上游，是 `2.1.2`（`v2.1.2.1`）。

此前导入过的 [`efa70c152128dfdc03e17441f3b4848ed41fbffe`](https://github.com/ccch1mneyyy/dsh-Go/commit/efa70c152128dfdc03e17441f3b4848ed41fbffe) 已不在上游当前 `main` 历史上。这次同步以现在的上游 `main` 为准。

版权仍归原作者。本仓库保留上游的 [`LICENSE`](LICENSE) 与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。本仓库的修改同样采用 GNU Affero General Public License v3.0（AGPL-3.0）。

## 安装包

安装包发布在本仓库的 [GitHub Releases](https://github.com/thousand-winds/dsh-go-root/releases)。已有的构建包括 [v1.0.18 arm64](https://github.com/thousand-winds/dsh-go-root/releases/tag/v1.0.18)。

`applicationId` 是 `io.github.thousandwinds.dshgo`。Kotlin 命名空间仍是 `io.github.ccch1mneyyy.dsh_app`，因此可以和官方 DSH Go 同时安装，不会覆盖官方应用。桌面快捷方式指向这个新的 application id。`dshgo://` 链接和 `.dshgo` 文件仍用上游的 scheme；两套应用都装上时，Android 可能会询问用哪一个打开。FileProvider 的 authority 跟随新的 application id，不会和官方应用冲突。

本仓库的 APK 用自己的签名，签名材料不进入 git。包名和签名都与 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 不同，官方应用内更新不会应用到这个安装包。自 `v2.1.2.1` 起更换了新的签名密钥（原签名材料已遗失），新证书 SHA-256 为 `6fcab6e35a27f3298464bd2136274ba4aeaa84e1ec8221e79edf1847a6accdc6`；无法直接覆盖安装 `v1.0.16`–`v1.8.2.3`，需先卸载旧包（后续使用同一把新签名且更高的 versionCode 可直接覆盖安装）。不要把这里的发布包当作官方 DSH Go，也不要使用上游的签名密钥。KernelSU 会将重装后的包视为新 UID，需要重新授权。

## Android Shell：Root

入口是：设置 → 手机操控 → Android Shell。Root 后端默认关闭。需要先选择 **Root（KernelSU / su）**，阅读高风险说明，打开开关，再点 **连接 Root（su）**。这一步才是本应用第一次调用 `su`。连上之后会核对真实 UID，不是 UID 0 就拒绝执行命令。

每条命令默认仍会确认，并显示完整命令和身份 root、UID 0。上游现在的 Android Shell 卡片还有「允许一次」和「本轮允许」。同一页的 **始终免确认** 只作用于 Root，默认关闭，保存在本机。屏幕操控的免确认不适用。ADB 和 Shizuku 仍走原来的确认卡片。`su` 辅助进程在连接后可以保持运行。

已经打开 Android Shell 且后端选的是 Root 时，应用进程启动、或某条命令发现 su 进程不在，会再连一次并核对 UID 0。KernelSU 本身没在运行时，页面显示 su 不可用，不会停在「已连接」。不会自动改走 ADB 或 Shizuku，也不会在这里持久化临时 root，或替你重新拉起 KernelSU。

## 构建说明

运行时里的 `proot` 与上游一致，是 Termux `proot` 5.1.107.105。libtalloc 2.5.0 与 libandroid-shmem 0.7 未改。默认 Android 运行时（`r17`）使用 DSH `0.3.0-rc.2` 和 Node.js `24.22.3`，版本入口在 `runtime/build-runtime.sh`。

## English

This repository is a personal derivative of [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go). It is not an official DSH Go build and is not affiliated with the upstream project.

Synced upstream `main`: [`62c448e5f49c4d25db57c56f0d6e303fe0852655`](https://github.com/ccch1mneyyy/dsh-Go/commit/62c448e5f49c4d25db57c56f0d6e303fe0852655) (74 commits after `c38c48e1`, covering [v2.1.2](https://github.com/ccch1mneyyy/dsh-Go/releases/tag/v2.1.2) plus `#4067` and `#4070`). Deliberately skipped `#4065` (`5bde5690a`, plugin-gated Android Root) and `#4075` (NA v1.5, coupled to `host-root`), keeping the fork's built-in plugin-free KernelSU / su Root backend intact. App version name is `2.1.2` (`v2.1.2.1`), runtime `r17` uses DSH `0.3.0-rc.2` and Node.js `24.22.3`. `LICENSE` and `THIRD_PARTY_NOTICES.md` from upstream are kept. Modifications here are also under AGPL-3.0.

`applicationId` is `io.github.thousandwinds.dshgo`. The Kotlin namespace stays `io.github.ccch1mneyyy.dsh_app`. Starting with `v2.1.2.1`, APKs are signed with a new fork signing key (cert SHA-256 `6fcab6e35a27f3298464bd2136274ba4aeaa84e1ec8221e79edf1847a6accdc6`) because the previous keystore was lost; it cannot overwrite-install `v1.0.16`–`v1.8.2.3`. Official in-app updates do not apply. Download APKs from this repository’s [GitHub Releases](https://github.com/thousand-winds/dsh-go-root/releases). KernelSU Root Android Shell is opt-in, requires UID 0, has a Root-only “始终免确认” switch, and reconnects only after Root was already enabled. It does not persist a temporary root.
