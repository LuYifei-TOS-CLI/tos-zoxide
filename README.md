# zoxide for TerraMaster TOS

在终端使用 zoxide 根据访问记录快速跳转到目录。上游开发者为 Ajeet D’Souza and the zoxide contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-zoxide/releases)

把示例路径替换成已有目录。先记录该目录，再用名称片段查询对应路径。

```sh
zoxide add "$HOME/projects/notes"
zoxide query notes
```

要在 Bash 中使用 `z` 快速切换目录，可以在当前终端运行 `eval "$(zoxide init bash)"`。

## 隐私与来源

目录访问记录保存在当前用户的本地数据目录，可能反映项目路径和使用频率。在共享账号上使用时留意这些记录。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/ajeetdsouza/zoxide) · [对应版本源码](https://github.com/ajeetdsouza/zoxide/tree/v0.10.0)
