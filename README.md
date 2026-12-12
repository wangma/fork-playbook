# wangma Fork 仓库规则

适用范围：`wangma` 账号下所有从上游fork的仓库。

目标：任何朋友只依靠我们自己的 GitHub 仓库，就能复现本地实现并获取可运行产物，**不需要拉取上游主分支，也不需要使用上游 release**。

## 核心模式

```text
fork → 本地实现 → 建立自己的发布线 → 发布脱离上游的 release
```

1. **Fork**：保留上游引用用于偶尔同步，但不在构建或发布时依赖它。
2. **本地实现**：把我们需要的功能、补丁、构建脚本全部落在自己仓库里。
3. **建立自己的发布线**：fork 的 `master`（或明确的 `local`/`wangma` 分支）是唯一权威主线；所有本地提交和 tag 都基于它。
4. **发布脱离上游的 release**：用附注 tag 发布，产物和校验文件作为 release asset，下载方无需访问上游。

## 强制规则

### 1. 源码自包含

- 构建所需的上游源码、构建引擎、工具链脚本必须内嵌到仓库，或在文档中固定到可校验的版本。
- 构建脚本中禁止出现 `git clone <上游仓库>`、`git pull <上游仓库>` 或依赖上游 `master`/`main` 的拉取动作。
- 如果上游包来自软件源而不是 Git，必须在文档里写明镜像地址和失败回退方案。

### 2. 本地实现必须可复现

- 仓库中必须有一键构建入口（脚本或明确的 `make` 命令）。
- 文档必须包含：环境要求、依赖安装、构建命令、产物路径、校验命令、常见问题。
- 所有相对上游的修改必须列成清单，说明“改了什么、为什么改”。
- 保留上游 LICENSE 和来源说明；修改处需要能被识别。

### 3. 发布线独立于上游

- 不要直接把上游 master 当作我们的发布分支。
- 使用 fork 自己的 `master` 或专门的本地分支承载改动。
- 发布使用附注 tag：`git tag -a <tag> -m "<说明>"`。
- tag 名称建议包含项目、目标平台和日期：`<project>-<target>-<YYYYMMDD>`。

### 4. Release 必须脱离上游

- 二进制产物、固件、镜像等大文件只作为 GitHub release asset，**不提交到 Git**。
- 每个 release 至少包含：
  - 产物本体；
  - 校验文件（`.sha1` 或 `.sha256`）；
  - 简要说明，包含来源仓库、构建日期、适用硬件/平台和校验值。
- release 必须是正式发布，不要长期停留在 draft 或 prerelease。
- README 或文档中必须给出 release 下载链接。

### 5. 同步上游但不被上游替代

- 可以定期把上游更新合并到本地发布线。
- 合并后必须重新验证本地补丁和一键构建仍然通过。
- 禁止用 `reset --hard upstream/master` 覆盖本地实现。
- 上游 release 只作参考，不能替代我们自己的 release。

## 发布前检查清单

- [ ] 仓库是从上游 fork 而来，且本地发布线明确。
- [ ] 构建脚本不包含拉取上游主分支的 `git clone`/`git pull`。
- [ ] 构建所需源码或固定版本全部在本仓库内。
- [ ] 有本地实现与修改清单文档。
- [ ] 有一键构建脚本或明确构建命令。
- [ ] 已从本地发布线创建附注 tag。
- [ ] release 包含产物、校验文件和说明。
- [ ] README/文档链接到该 release。
- [ ] 已登记到本仓库的 `adopters.json`。

## 已采用本规则的仓库

| 仓库 | 上游 | 本地发布线 | Release | 主要产物 |
| --- | --- | --- | --- | --- |
| [wangma/pikvm](https://github.com/wangma/pikvm) | `pikvm/pikvm` | `master` | [v2-hdmi-zero2w-arm-20261129](https://github.com/wangma/pikvm/releases/tag/v2-hdmi-zero2w-arm-20261129) | `v2-hdmi-zero2w-arm-20261129.img.xz` + `.sha1` |
| [wangma/orangepi-build](https://github.com/wangma/orangepi-build) | `orangepi-xunlong/orangepi-build` | `next` | [orangepi-build-orangepi4pro-jammy-20261212](https://github.com/wangma/orangepi-build/releases/tag/orangepi-build-orangepi4pro-jammy-20261212) | `Orangepi4pro_1.1.0_ubuntu_jammy_server_linux6.6.98.img.xz` + `.sha256`、`orangepi4pro-jammy-6.6.98-debs.tar.gz` + `.sha256` |
| [wangma/orangepi-batch-flash](https://github.com/wangma/orangepi-batch-flash) | `balena-io/etcher` | `main` | [orangepi-batch-flash-aarch64-linux-20261129](https://github.com/wangma/orangepi-batch-flash/releases/tag/orangepi-batch-flash-aarch64-linux-20261129) | `orangepi-batch-flash-aarch64-linux-20261129.tar.gz` + `.sha256` |
| [wangma/cline](https://github.com/wangma/cline) | `cline/cline` | `internal-build` | [cline-vscode-4.1.28-20261212](https://github.com/wangma/cline/releases/tag/cline-vscode-4.1.28-20261212) | `cline-vscode-4.1.28-20261212.vsix` + `.sha256` |
| [wangma/cline](https://github.com/wangma/cline) | `cline/cline` | `internal-build` | [cline-cli-windows-x64-20261212](https://github.com/wangma/cline/releases/tag/cline-cli-windows-x64-20261212) | `cline-cli-windows-x64-3.0.76.exe` + `.sha256`、`RELEASE-NOTES.md` |
| [wangma/crossdesk](https://github.com/wangma/crossdesk) | `kunkundi/crossdesk` | `linux-arm64-v1.7.10` | [crossdesk-linux-arm64-20261212](https://github.com/wangma/crossdesk/releases/tag/crossdesk-linux-arm64-20261212) | `crossdesk-linux-arm64-1.7.10.deb`、`crossdesk-virtual-desktop-xfce-linux-arm64-1.7.10.deb` + `SHA256SUMS` |
| [wangma/crossdesk](https://github.com/wangma/crossdesk) | `kunkundi/crossdesk` | `android-v1.7.10` | [crossdesk-android-arm64-20261212](https://github.com/wangma/crossdesk/releases/tag/crossdesk-android-arm64-20261212) | `crossdesk-android-arm64-{unsigned,debug}-1.7.10.apk` + `SHA256SUMS` |
| [wangma/crossdesk](https://github.com/wangma/crossdesk) | `kunkundi/crossdesk` | `win-amd64-v1.7.10` | [crossdesk-win-amd64-20261212](https://github.com/wangma/crossdesk/releases/tag/crossdesk-win-amd64-20261212) | `crossdesk-win-amd64-1.7.10.exe` + `SHA256SUMS` |

未登记的仓库视为尚未采用本规则。完成迁移后，请更新 `adopters.json` 和上面的表格，或提交 PR。

结构化记录见 [`adopters.json`](adopters.json)。
