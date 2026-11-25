# Cola PLM：每个 Bot 使用独立 Token

每个 Bot 添加一条独立的 Streamable HTTP MCP 连接，连接可以指向同一个 Cola MCP 地址。凭据由 Cola Bot 加密保存，MCP 服务端只配置 PLM 地址。不同 Bot 的 Token 可以暂时由同一个 PLM 管理员生成；日后换成不同用户的 Token，无需调整连接架构。

## 配置

1. 在 PLM 为这个 Bot 生成单独 Token。当前业务 API 使用“所有仓库”类型以及 `write:user` scope；实际数据权限仍取决于对应 PLM 用户。
2. 在「连接 → 添加 MCP」的配置导入中使用下面的 JSON。把 `auth.botId` 替换为这个 Bot 的实际 ID（不能填显示名称），并给每个 Bot 使用不同连接名。Token 仅在连接凭据输入框填写；下面示例使用安全引用，不包含真实 Token。
3. 在「连接 → 访问令牌」创建 `COLA_PLM_BOT_A`，填写 Token，并仅分配给这个 Bot。也可通过既有导入流程输入 Authorization，导入器会把真实值迁移到加密凭据库，配置只保留引用。
4. 在「给 Bot 用」中只选择对应 Bot，然后启用连接。另一个 Bot 再导入一条连接，使用自己的 `botId`、凭据名和 Token。

```json
{
  "mcpServers": {
    "cola-plm-bot-a": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:5000/mcp",
      "headers": {
        "Authorization": "Bearer ${secret:COLA_PLM_BOT_A}"
      },
      "auth": {
        "kind": "bearer",
        "botId": "替换为实际的 Bot ID",
        "secretNames": ["COLA_PLM_BOT_A"]
      },
      "networkDomains": ["127.0.0.1"]
    }
  }
}
```

`auth.botId` 是专属连接的归属限制。启动时按照归属 Bot 检查凭据分配；每次业务调用仍核对实际调用 Bot、凭据分配/版本、连接访问和工具权限，即使误把连接分配给其他 Bot，也不能借用归属 Bot 的凭据。每条连接独占现有连接池条目；不同 Bot 使用不同连接，不会复用携带另一 Token 的 Transport。

安全引用属于配置，不是工具参数。解析后的 Token 只交给网络 Transport，不交给 Skill、对话或模型。连接建立、通知、后续 POST、重连 GET 和 DELETE 均携带认证头。携带认证的连接不接受重定向或跨源发送。其他 MCP 连接没有设置 `auth.botId` 时继续沿用原有行为。

## 修改、清除与撤销

- 修改：在「连接 → 访问令牌」找到对应条目更换值；沿用已有凭据修改/重新连接流程。必要时在该连接执行「重新启动」，让新连接使用新值。
- 清除：在访问令牌管理中删除该 Bot 的凭据，并断开对应连接；缺少凭据的后续调用会要求重新配置。需要更换引用时更新连接来源配置，不能把 Token 写入 Skill。
- 撤销：在 PLM 撤销对应 Token。MCP 每个 HTTP 请求都重新调用 PLM 验证，旧的初始化或会话不能继续授权业务操作。
- 401：更新该 Bot 的凭据；503：PLM 身份验证暂时不可用；403/404：查询用户当前可见记录，检查业务权限。

连接配置只在可信设置界面输入；不要把含真实 Token 的 JSON 保存为普通文件、粘贴进聊天或提交到 Git。配置示例应保留 `${secret:...}`。

本次未新增 Bot 管理平台或权限体系，复用现有连接、加密凭据、令牌编辑及审批流程。MCP 工具由服务端动态列出；完整 18 个 PLM 工具及后端参数规则见 `cola_mcp/examples/cola-plm/README.md`。本次交付仅包含源码与文档，未运行测试或构建。
