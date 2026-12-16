# Alchemy for Antigravity

Connects Antigravity to Alchemy's hosted MCP server (https://mcp.alchemy.com/mcp) for blockchain data across 100+ chains.

## What you get

- Balances, token prices and metadata, NFT ownership and floor prices, multi-chain portfolios, asset transfers and receipts
- Transaction simulation and EVM tracing
- Solana RPC and DAS queries
- Management of your own Alchemy apps, API-key allowlists, webhooks, Gas Manager policies and usage reports

## What it does not do

It does not hold wallet keys and has no tool that signs, sends or broadcasts transactions. It cannot move funds.

The plugin bundles an always-on rule (`rules/AGENTS.md`). Before the agent creates, changes or deletes an app, allowlist, webhook or Gas Manager policy, or sends feedback to Alchemy, the rule makes it show you the action, its parameters and the plan impact, and wait for your confirmation.

## Setup

1. Install the plugin: `agy plugin install https://github.com/alchemyplatform/alchemy-agent-plugins/tree/main/plugins/alchemy-antigravity`, or install it from the Antigravity Marketplace once it is listed.
2. On first use, Antigravity opens an Alchemy sign-in page (OAuth). No API key is needed.
3. Ask: "Show me my Alchemy apps", then pick one with `select_app`. RPC and data tools need an app selected.
4. Try: "What is the ETH and USDC price right now?" or "List the NFTs owned by <address> on Ethereum, excluding spam."

## Cost

Installing and connecting is free. Usage counts against your Alchemy plan; a free plan is available.

## Attribution

Requests from this plugin send the header `x-alchemy-source: antigravity-plugin`, an install-source tag. It carries no user data.

## Links

Docs: https://www.alchemy.com/docs/alchemy-mcp-server. Privacy: https://www.alchemy.com/policies/privacy-policy. Terms: https://www.alchemy.com/policies/terms. Support: https://www.alchemy.com/support
