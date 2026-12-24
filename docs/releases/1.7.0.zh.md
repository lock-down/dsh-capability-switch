# dsh-capability-switch 1.7.0

适配 DSH 0.4.0-alpha.1，并移除 MCP 管理。

## 变更

- 适配 DSH 0.4 工作区环境 API，项目级技能可继续读取每个已注册工作区的默认目录。
- `engines.dsh` 更新为 `^0.4.0-alpha.1`。
- 移除插件内的 MCP 标签页、列表、编辑、连接测试、重新连接、批量删除、导入及相关路由和工具动作。MCP 管理请使用 DSH 自带的连接器插件。
- 插件界面和元数据聚焦 Skills 管理，保留 8 种语言、自动更新与 Release 说明。

## 安装

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

也可以下载 Release 中的 `dsh-capability-switch-1.7.0.tgz`，解压后在 DSH 的“插件”页面选择“添加插件”。
