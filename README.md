# thirdweb Skill for Claude Code

A Claude Code skill for building web3 applications with [thirdweb](https://thirdweb.com). This skill provides comprehensive guidance for using thirdweb's TypeScript SDK and REST API to build blockchain applications on any EVM chain.

## Features

- **Wallet Integration** - Connect 500+ wallets, email, phone, social login, and passkeys
- **Smart Contracts** - Read, write, and deploy ERC20, ERC721, ERC1155 contracts
- **Account Abstraction** - Gasless transactions with ERC-4337 smart wallets
- **Payments** - Token swaps, purchases, and checkout flows
- **Marketplace** - Create listings, auctions, and offers for NFT trading
- **Storage** - Upload files and metadata to IPFS
- **Nebula AI** - Natural language blockchain queries and transactions
- **Multi-Chain** - Support for all EVM-compatible blockchains
- **TypeScript** - Full type safety with React hooks and components

## Installation

### Option 1: Clone to Personal Skills (All Projects)

```bash
# Clone to your personal Claude Code skills directory
git clone https://github.com/0xSardius/thirdweb-claude-skill.git ~/.claude/skills/thirdweb
```

### Option 2: Clone to Project Skills (Single Project)

```bash
# In your project root
mkdir -p .claude/skills
git clone https://github.com/0xSardius/thirdweb-claude-skill.git .claude/skills/thirdweb
```

### Option 3: Copy Files Manually

Copy the `.claude/skills/thirdweb` directory from this repository to either:
- `~/.claude/skills/thirdweb` (personal, all projects)
- `.claude/skills/thirdweb` (project-specific)

## Usage

Once installed, the skill activates automatically when you:

- Ask about thirdweb SDK or API
- Work with wallet connections in React
- Build smart contract interactions
- Develop NFT or token functionality
- Use thirdweb imports in your code

### Example Prompts

```
"Help me set up thirdweb in my Next.js app"

"Create a component to mint NFTs from my collection"

"How do I read data from a smart contract using thirdweb?"

"Set up gasless transactions with smart wallets"

"Add a token swap widget to my app"
```

### Manual Invocation

You can also invoke the skill directly:

```
/thirdweb
```

## Skill Contents

| File | Description |
|------|-------------|
| `SKILL.md` | Main skill file with core documentation |
| `api-reference.md` | Complete REST API endpoints reference |
| `sdk-reference.md` | React hooks and components reference |
| `examples.md` | Working code examples for common use cases |

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)
- A thirdweb account with Client ID (get one free at [thirdweb.com](https://thirdweb.com))

## thirdweb Resources

- [thirdweb Documentation](https://portal.thirdweb.com)
- [SDK Reference](https://portal.thirdweb.com/llms.txt)
- [API Reference](https://api.thirdweb.com/llms.txt)
- [Dashboard](https://thirdweb.com/dashboard)

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

### Updating Documentation

The skill references live documentation from:
- `https://portal.thirdweb.com/llms.txt` (SDK docs)
- `https://api.thirdweb.com/llms.txt` (API docs)

Claude can fetch these URLs directly for the latest information.

## License

MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- [thirdweb](https://thirdweb.com) for their excellent web3 development platform
- [Anthropic](https://anthropic.com) for Claude Code
