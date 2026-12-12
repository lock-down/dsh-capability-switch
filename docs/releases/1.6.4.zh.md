# dsh-capability-switch 1.6.4

兼容 DSH 0.3.0-alpha.1。

## 修复

- 扩展 `engines.dsh` 为 `^0.2.3-alpha.2 || ^0.3.0-alpha.1`，DSH 0.3.0-alpha.1 不再提示插件不兼容。
- 已对照 DSH 0.3.0-alpha.1 的升级指南和运行中源码核对面板使用的 Host 服务、Web 路由与客户端槽位；Skills、MCP、同步、批量删除和版本说明无需改动运行代码。
- 继续兼容 DSH 0.2.3-alpha.2。

## 安装

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

也可以下载 Release 中的 `dsh-capability-switch-1.6.4.tgz`，解压后在 DSH 的“插件”页面选择“添加插件”。
