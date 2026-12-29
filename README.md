# Preboot skills

[دليل التثبيت بالعربية](README.ar.md) · [أمثلة عربية لكل مهارة](START-AR.md)

Use 16 Preboot workflows in Claude Code or Codex. Each skill has one set of English instructions and asks the assistant to reply in your language. The Preboot plugin includes the skills and a connection to the hosted [Preboot](https://preboot.ai) MCP server. The standalone installer adds only the skills.

**This repository is private.** First make sure Git on this machine has read access to `prebootai/skills`. Your GitHub account controls installation. Your Preboot account controls the projects and actions available to the assistant.

## Install

Choose one option per agent. If Preboot already appears in `/mcp`, use the standalone option to keep your connection and avoid duplicate tools.

### Claude Code

```sh
claude plugin marketplace add prebootai/skills
claude plugin install preboot@preboot
```

Restart Claude Code. Open `/mcp`, select the Preboot server and authenticate.

### Codex

```sh
codex plugin marketplace add prebootai/skills
codex plugin add preboot@preboot
```

Follow the browser sign-in prompt. Start a new session and check `/mcp`. If the server still needs authorization, run `codex mcp login preboot`.

### Standalone skills

With Node.js installed, run the [skills CLI](https://github.com/vercel-labs/skills) and select the skills, agent and installation scope you want.

Optional privacy setting — Set `DISABLE_TELEMETRY=1` in your shell to opt out of CLI telemetry. This also turns off the CLI's online security audit.

```sh
npx skills add prebootai/skills
```

Keep each skill's `references/` folder with its `SKILL.md`. For live access without the plugin, follow **Settings → MCP** in Preboot. The CLI installs files for supported local agents. It does not add skills to ChatGPT or Claude web chats.

## Verify access

Check the projects and permissions on Preboot's consent screen before approving. The server is `https://api.preboot.ai/mcp`. Never paste tokens or authorization codes into chat.

> List the Preboot projects I approved and my role in each. Make no changes.

For a store-specific request, use its name. If multiple stores match, the assistant should ask which one you mean. Try a read-only question first.

> Why did some customers miss my last WhatsApp campaign in North Store? Group the recorded reasons and don't retry any sends.

The account may have permission to send messages, publish flows or run paid tests. Be specific about whether you want a review, a draft or a live change.

## Update

Use the commands for your original installation, then start a fresh session.

| Installation | Update |
| --- | --- |
| Claude Code | `claude plugin marketplace update preboot` then `claude plugin update preboot@preboot` |
| Codex | `codex plugin marketplace upgrade preboot` then `codex plugin add preboot@preboot` |
| Standalone | `npx skills update --project --source prebootai/skills` in the original project, or `npx skills update --global --source prebootai/skills` for user-level installs. |

## Explore the workflows

- **Get started** · [Workspace check](skills/preboot-workspace-check/SKILL.md) · [Flow ideas](skills/preboot-flows-ideas/SKILL.md) · [AI agent ideas](skills/preboot-ai-agent-ideas/SKILL.md)
- **Automate** · [Flow builder](skills/preboot-flow-builder/SKILL.md) · [Flow audit](skills/preboot-flow-audit/SKILL.md) · [Website popup](skills/preboot-popup/SKILL.md)
- **Reach customers** · [WhatsApp templates](skills/preboot-whatsapp-template-builder/SKILL.md) · [Campaigns](skills/preboot-campaign-strategist/SKILL.md) · [Audiences](skills/preboot-customer-audiences/SKILL.md)
- **Support customers** · [Agent builder](skills/preboot-ecommerce-agent-builder/SKILL.md) · [Troubleshooting](skills/preboot-agent-troubleshooting/SKILL.md) · [Knowledge](skills/preboot-knowledge/SKILL.md) · [Inbox](skills/preboot-inbox-operations/SKILL.md)
- **Measure and diagnose** · [Reporting](skills/preboot-custom-reporting/SKILL.md) · [Commerce](skills/preboot-commerce-diagnostics/SKILL.md) · [CSAT survey](skills/preboot-csat/SKILL.md)

[Skill catalog](catalog.json) · [Privacy](https://preboot.ai/privacy) · [Terms](https://preboot.ai/terms)
