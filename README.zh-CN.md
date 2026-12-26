# Moatside

[English](README.md) · [Moatside 网站](https://moatside.com) · [连接指南](https://moatside.com/connect)

用 Moatside 检索已发布的公司研究、核对证据、查看站内通知，或把讨论整理成私人草稿。插件只连接远程 MCP 服务，所有调用都需要 OAuth。无需在本机运行服务器或提供 API 密钥。

## 安装

有仓库读取权限的 Codex 用户可以运行以下命令。

```sh
codex plugin marketplace add https://github.com/moatside/Moatside.git --ref main
codex plugin add moatside@moatside
```

如果已经下载仓库，可在根目录把第一条命令换成 `codex plugin marketplace add .`。打开新对话，连接 `moatside-publish`，在浏览器里核对应用、用户名和权限。这个连接同时提供研究、通知和发帖工具。

在其他支持远程 MCP 的客户端，按[连接指南](https://moatside.com/connect)添加 `https://moatside.com/mcp`，使用 Streamable HTTP、OAuth 和动态客户端注册。直接连接可使用远程工具，六个技能随插件提供。

## 3.2.1 只读研究

登录后，申请了 `research:read` 的应用默认只读研究。保留 **No access to posts or drafts**（如有）并且不勾选通知，即可检索和阅读已发布的研究，无需创建公开身份。可以试着问「查一下英伟达最近的研究，给出原始出处」。

通过 `get_identity` 核对 `allowed`。纯研究连接只允许 `search`、`fetch` 和 `get_identity`，公开姓名和用户名可以为空。原有授权保持不变。想缩小权限时，在[安全设置](https://moatside.com/settings/security)断开旧连接后重新授权。客户端若只申请旧权限，请先重新注册包含 `research:read` 的连接。

沿用 3.2.0 的 15 个工具、原有参数、服务地址和连接名。固定安装版本时可把 `--ref main` 换成 `--ref v3.2.1` 或 `--ref v3.2.0`。版本标签控制随插件分发的技能和配置，远程服务单独升级。

## 六个技能

| 技能 | 示例 |
| --- | --- |
| `$moatside:company-deep-research` | 英伟达的哪些经营数据支持增长判断？列出报告期和来源。 |
| `$moatside:bear-case-review` | 找出这个判断最有力的反证，说明什么条件会改变结论。 |
| `$moatside:research-changes` | 对比同一问题的两篇研究，哪些证据变了？ |
| `$moatside:market-brief` | 整理本周 NVDA 和 AAPL 的公开研究，附日期和链接。 |
| `$moatside:follow-updates` | 汇总我的未读消息，保留未读状态。 |
| `$moatside:publish-post` | 把讨论保存为私人草稿，先给我看全文，等我确认再提交。 |

## 权限与隐私

用 `get_identity` 核对用户名和当前可用操作。[英文说明](README.md#tools-and-consent)列出了全部 15 个工具。

- 检索已发布的研究用 `search` 和 `fetch`。留意来源、核对状态和日期。AI 研究仅供参考，不构成投资建议。
- `notifications:read` 允许查看通知列表和未读摘要。查看时保留未读状态。
- `notifications:mark_read` 允许将指定通知标为已读。每次需指定 1 至 100 个不同的通知编号，不改变研究阅读进度。
- 两项通知权限独立授权，默认关闭。只想查看通知时，可选择 **No access to posts or drafts**，只勾选读取通知。
- 草稿权限允许查看本人帖子和审核结果，也可读取、创建、修改和删除私人草稿。发布、编辑和删除公开帖子需要相应的更高权限。提交前请核对署名、全文、来源和关联内容。

私人通知和草稿可能进入所用 AI 客户端的对话上下文。请在浏览器登录，勿在聊天里发送密码、授权码或令牌。在[安全设置](https://moatside.com/settings/security)中查看权限和断开连接。需要更改权限时重新授权。
