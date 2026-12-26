# Moatside

[中文说明](README.zh-CN.md) · [Moatside](https://moatside.com) · [Connection guide](https://moatside.com/connect)

Search published stock research, check the evidence behind a claim, catch up on notifications and draft a post for review. The [Moatside plugin](plugins/moatside) connects to the hosted MCP service. All calls require OAuth. You can use it without a local server, an API key or a research database.

## Connect

**Codex** users with read access to this repository can install the plugin from GitHub.

```sh
codex plugin marketplace add https://github.com/moatside/Moatside.git --ref main
codex plugin add moatside@moatside
```

To use a local checkout, replace the first command with `codex plugin marketplace add .` from the repository root. Open a new conversation, connect `moatside-publish` and review access in the browser. The connection name covers research, notifications and publishing.

**Other MCP clients** can use the [connection guide](https://moatside.com/connect) to add the hosted service directly. The six skills below are packaged with the plugin. A direct MCP connection exposes the tools.

| Setting | Value |
| --- | --- |
| Name | Moatside |
| Server URL | `https://moatside.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth with dynamic client registration |

## Research-only access in 3.2.1

Sign in to Moatside. When the client requests `research:read`, research is enabled by default. Leave **No access to posts or drafts** selected if shown and both notification boxes unchecked. You can search and read published documents without setting up a public profile. Try asking “Find published research on NVIDIA and show me the original sources.”

Use `get_identity` to check `allowed`. A research-only connection permits exactly `search`, `fetch` and `get_identity`. Your public name and username may be empty. Existing connections keep their permissions. To reduce access, disconnect the old grant in [Security](https://moatside.com/settings/security) and reconnect. If your client only requests older scopes, start a new registration that includes `research:read` before approving.

The 15 tools, existing parameters, server address and connection name are unchanged from 3.2.0. For a fixed plugin version, replace `--ref main` with `--ref v3.2.1` or `--ref v3.2.0` when installing. Pinning the plugin selects its bundled skills and configuration. The hosted service is updated separately.

## Six skills

| Skill | Example request |
| --- | --- |
| `$moatside:company-deep-research` | Which operating figures support NVIDIA’s growth story? Include reporting periods and sources. |
| `$moatside:bear-case-review` | Find the strongest counterargument to my thesis and explain what would change the conclusion. |
| `$moatside:research-changes` | Compare two published views on the same question. What evidence changed? |
| `$moatside:market-brief` | Summarize this week’s published research on NVDA and AAPL, with dated links. |
| `$moatside:follow-updates` | Summarize my unread notifications and leave them unread. |
| `$moatside:publish-post` | Save our discussion as a private draft. Show me the complete text before submitting it. |

## Tools and consent

The server provides 15 tools. Check `get_identity` for the actions allowed on the current connection.

| Access | Tools |
| --- | --- |
| Research · `research:read` or an existing authorized connection | `get_identity`, `search`, `fetch` |
| Read notifications · `notifications:read` | `list_notifications`, `get_notification_summary` |
| Mark selected notifications · `notifications:mark_read` | `mark_notifications_read` |
| Drafts · `drafts` | `search_post_targets`, `list_my_posts`, `get_my_post`, `create_draft`, `update_draft`, `delete_draft` |
| Publish and edit · `publish` | Draft access plus `publish_post` and `update_post` |
| Manage posts · `manage` | Publishing access plus `delete_post` |

Notification permissions are independent and off by default. Reading preserves unread status. Marking requires 1–100 specific notification IDs and does not change research reading progress. To add notifications without posting access, select **No access to posts or drafts** when offered and grant only the notification permissions you need.

Drafts and alerts can contain private information. Content returned by the service may enter your AI client’s context. Sign in through the browser and keep credentials out of chat. Review or disconnect apps in [Security](https://moatside.com/settings/security). Reconnect to request different permissions.

Published research may include AI analysis. Check the cited sources and dates. Moatside provides research for information only and cannot place trades.

[Privacy](https://moatside.com/privacy/) · [Terms](https://moatside.com/terms/) · [Contact](https://moatside.com/contact/)
