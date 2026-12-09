<p align="center"><img src="plugins/meu-caixa-ai/.claude-plugin/icon.png" alt="Meu Caixa AI" width="160"></p>

# Meu Caixa AI plugin for Claude

Use your [Meu Caixa](https://meucaixa.ai) account from Claude.

- **Finance MCP server** (`meu-caixa`, `https://mcp.meucaixa.ai/mcp`): record, edit, search and report transactions, manage the catalog and import statements. Claude signs you in with your WhatsApp number on first use.
- **`registrar-transacao` skill**: tell Claude about a sale or an expense ("vendi 3 bolos no pix") and it records it the same way the WhatsApp agent does, using your catalog prices and saved defaults.
- **`importar-fatura` skill**: share a credit card invoice from any bank and Claude reads its lines and imports them.

## Install

```
/plugin marketplace add Meu-caixa-AI/claude-plugin
/plugin install meu-caixa-ai@meu-caixa-ai
```

## Layout

```
.claude-plugin/marketplace.json
plugins/meu-caixa-ai/
├── .claude-plugin/{plugin.json, icon.png}
├── .mcp.json
└── skills/
    ├── importar-fatura/SKILL.md
    └── registrar-transacao/SKILL.md
```

## License

MIT, see [LICENSE](LICENSE).
