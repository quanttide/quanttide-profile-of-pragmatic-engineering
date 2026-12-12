# 量潮管理后台文档站的语用设定

## 参与者

首页（用户指南）写：「本仓用户指南已随领域迁移：asset、business、finance、human、qtrecruit 各域的使用说明归对应产品线仓库（见仓库根 README 的领域去向表）。qtadmin 自身的说明见仓库根 README 与 `AGENTS.md`。」

站上公开的下载区带仓库原文 `AGENTS.md` 与 `README.md`。`AGENTS.md` 写：「qtadmin 是量潮体系的对内监控面板——以各种数据指标和验收方式为准，回答『我们跑得怎么样』」，并列出四分边界与一条历史教训：仪表盘曾因「无数据活水源」被整体移除。

## 行为

首页做的是通报用户指南已迁走，并指向仓库根 `README`、`AGENTS.md` 与 `src/cli/docs/api-references/`。

命令行 API 设计页列 `entity`、`domain`、`adapter`、`category`、`activity` 五个命令与各自的取值示例，写明「以社区第二大脑的结构为基准做 API，以它为数据源。以名词为主」。

Go 服务端关键设计决策页记 provider 的取舍与踩坑，按 0.1.2（2026-12-12）写。

## 页面已交代的

命令面：五类命令与取值，`domain asset maintain` 从 `qtfounder asset maintain` 泛化，资产名、路径、布局与迁移边界读契约，各仓可写 `.quanttide/asset/contract.toml` 覆盖。

服务端：服务只有 `GET /healthz` 与 `GET /me` 两个端点；领域 handler 已迁出到各产品线仓的 `examples/`；目录与依赖方向；路由抽成 `buildRouter`；`/health` 于 2026-12-12 改为 `/healthz`；部署须注入 `QTADMIN_ADDR=:8080`，否则探不到端口。

## 页面未交代的

站上没有任何一页说明 qtadmin 是什么、给谁用。首句是用户指南已迁走。

`entity`、`domain`、`adapter`、`category`、`activity` 五个词只在页面列出与举例，没有一句解释各指什么。

页面出现的仓内位置：`src/cli/docs/api-references/`、`src/provider/`、`examples/`、仓库根 `README` 与 `AGENTS.md`。

## 各页写法

首页是搬迁说明加三处指路，没有产品介绍。

命令行页是提纲：一行一个命令，加一组取值示例，末尾给仓内路径。

Go 页按编号小节写取舍，每节先给结论再给理由，附目录表与代码片段。
