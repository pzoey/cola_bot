# Cola PLM: a separate Token for each Bot

Create one dedicated Streamable HTTP connection per Bot. Connections may use the same Cola MCP URL, but each stores its own PLM Token in Cola Bot's encrypted credential store. Tokens may initially belong to the same PLM administrator and later be replaced with Tokens from different users.

In Connections, import the configuration below. Replace `auth.botId` with the actual Bot ID, not its display name. Create `COLA_PLM_BOT_A` in Connections → Access tokens, enter the Token there, and assign it only to the owning Bot. Give the connection only to that Bot. Repeat with a different connection name, Bot ID, secret name and Token for each Bot. PLM Tokens require the all-repositories type and `write:user` for writes; PLM business permissions still apply.

```json
{
  "mcpServers": {
    "cola-plm-bot-a": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:5000/mcp",
      "headers": {"Authorization": "Bearer ${secret:COLA_PLM_BOT_A}"},
      "auth": {
        "kind": "bearer",
        "botId": "REPLACE_WITH_ACTUAL_BOT_ID",
        "secretNames": ["COLA_PLM_BOT_A"]
      },
      "networkDomains": ["127.0.0.1"]
    }
  }
}
```

The existing importer can also migrate an Authorization value entered in trusted connection settings into encrypted storage, replacing the value with a secret reference. Never put real Tokens in files, Skills, chat, model context, or Git.

`auth.botId` binds the dedicated connection to its owner. Startup checks that Bot's secret assignment. Every dispatch checks the calling Bot, secret revision/assignment, connector access and tool policy. Separate connection IDs own separate pool entries and transports, preventing cross-Bot credential reuse. Connections without `auth.botId` keep their existing behavior.

Transport headers persist on initialization, notifications, later POST requests, reconnect GETs and DELETE requests. Authenticated transports reject redirects and cross-origin requests. Resolved credentials go only to the transport, never tool arguments or model context. Existing policy and approval checks remain active.

To change a Token, replace its value in Connections → Access tokens, using the existing reconnect flow; restart that connection when needed. To clear it, delete the credential and disconnect the connection. Missing credentials block subsequent dispatch. To revoke it, revoke the Token in PLM: MCP verifies each HTTP request through PLM, so an old handshake cannot authorize new business requests. HTTP 401 means missing/invalid credentials; 503 means validation is temporarily unavailable; 403/404 require checking current PLM permissions and visible records.

The MCP server only stores the PLM URL, never a process-wide Token. It uses the verified PLM user and credential fingerprint as caller identity, rather than trusting a client-supplied Bot name. No extra gateway, Bot management platform or permission system is introduced. See `cola_mcp/examples/cola-plm/README.md` for all 18 tools and backend parameter rules. This delivery contains source and documentation only; no tests or builds were run.
