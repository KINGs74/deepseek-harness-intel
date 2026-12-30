# DeepSeek Harness for Intel Mac

适用于 **Intel Mac（x86_64）** 的 DeepSeek Harness 桌面版。应用声明的最低系统版本为 macOS 13。此仓库分发社区构建，未经 DeepSeek 官方签名或 Apple 公证。

[下载 DMG 和 SHA-256 校验文件](https://github.com/KINGs74/deepseek-harness-intel/releases) · [上游源码](https://github.com/deepseek-ai/deepseek-harness/tree/29eacede0b60be1d4943f53ab40854d55a207ffd)

## 安装

1. 从同一个 Release 下载 `.dmg` 和 `SHA256SUMS.txt`，放在同一目录。
2. 在该目录打开终端，运行 `shasum -a 256 -c SHA256SUMS.txt`。若结果与预期不符，请勿安装。
3. 退出已运行的 DeepSeek Harness。双击 DMG，将 **DeepSeek Harness** 拖入 **Applications**，再推出磁盘映像。
4. 从「应用程序」启动。macOS 可能会拦截未公证应用，请自行评估来源和风险。首次使用需要自己的账号或配置。

升级前请备份 `~/.dsh`。本构建不提供自动更新，请在 Releases 手动获取新版本。

## 构建信息

- 上游版本为 `dsh-v0.4.0-rc.2`，属于预发布版本。
- 使用上游的 `pnpm --dir apps/desktop run package mac-x64 --unsigned --dir` 本地构建，采用 ad-hoc 签名。
- 发布时清理了编译路径、调试符号和含本机路径的 Python 缓存，更新资源完整性信息后重新签名并制作 DMG。
- 上游 MIT 许可证及第三方声明随磁盘映像提供。项目与 DeepSeek 官方无隶属关系。
