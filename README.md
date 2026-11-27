# dyff for TerraMaster TOS

使用 `dyff` 比较 YAML、JSON 的结构和值。上游开发者为 The Homeport Team，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-dyff/releases)

在更新前比较两份本地 Compose 配置，查看变更的字段。

```sh
dyff between compose-before.yaml compose-after.yaml
```

## 隐私与来源

示例在 TNAS 上读取两份配置，差异输出可能包含配置值。分享输出前可按需要删去敏感字段。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/homeport/dyff) · [二进制发行](https://github.com/homeport/dyff/releases/tag/v1.12.0)
