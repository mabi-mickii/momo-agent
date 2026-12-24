# Not exported or requiring manual recreation

- Credentials, OAuth grants, API keys, tokens, cookies, and secrets: intentionally excluded.
- Live account connections and identities: reconnect manually on the destination platform.
- Platform-internal agent, version, file, skill, connection, and review identifiers: excluded as non-portable.
- Draft/live version history and analytics: not portable.
- Runtime Memory contents: platform-managed and not exposed as attached agent files; enable new Memory manually.
- App action schemas and provider-specific consent screens: recreate from destination-platform integrations.
- No configured Slack channel, API channel, or schedules existed in the exported draft.
- No configured sub-agents existed. The source instructions allow runtime delegation to generic subagents, but no portable named sub-agent configuration was present.
- The source draft included an app connection with no authentication requirement. This is documented as AI Workflow Planner; verify availability on the destination platform.
- Custom MCP publication warning: no unpublished Custom MCP was identifiable in the visible attached-tool configuration. If the destination detects one, configure it with an agent-owned account before publishing.
- The portable instructions file normalizes source-platform entity references and tool labels. The attached knowledge and skill files are copied byte-for-byte.
