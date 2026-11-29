# EverMe for Antigravity

One memory for all your AI tools. This plugin connects Antigravity to your EverMe account, so it can use the same decisions, fixes and preferences as the other AI tools you use with EverMe.

## What it does

- Searches your EverMe memory when you refer to earlier conversations, decisions or solved problems.
- Reads your profile.
- Saves a fact or part of a conversation when you ask.
- Forgets what the current conversation saved when you ask.

It does not save your conversations by itself.

## Install

Install EverMe from the Antigravity Plugin Marketplace, or from this folder:

```
agy plugin install ./plugins/antigravity
```

Then sign in to your EverMe account in the browser window that opens. You need an EverMe account. Create one at https://everme.evermind.ai.

## Sign in

The plugin connects to `https://api.everme.evermind.ai/mcp` and signs you in with OAuth (Dynamic Client Registration, PKCE `S256`). It requests `mem:read`, `mem:search` and `mem:write` for memory access, and `openid` and `email` for account identity. It stores no credential.

## Files

- `plugin.json`: plugin manifest.
- `mcp_config.json`: the remote MCP server.
- `skills/everme-memory/SKILL.md`: when and how to read and write memory.
- `assets/everme-logo.png`: logo.

## Privacy

Your memory stays in your EverMe account. Review, edit or delete any of it at https://everme.evermind.ai. Privacy policy: https://everme.evermind.ai/legal/privacy

## Support

support@evermind.ai
