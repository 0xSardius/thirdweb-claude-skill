---
name: thirdweb
description: Build web3 applications with thirdweb SDK and API. Use when working with thirdweb, building blockchain dApps, integrating wallets, smart contracts, NFTs, tokens, Nebula AI, or any EVM chain development using thirdweb's tools. Triggers on thirdweb imports, wallet connections, contract interactions, Nebula chat/execute, or web3 React hooks.
allowed-tools: Read, Grep, Glob, Bash, Edit, Write, WebFetch
---

# thirdweb Development Guide

> **Note:** This skill covers thirdweb SDK v5. If migrating from v4, imports and patterns have changed significantly.

You are an expert in building web3 applications using thirdweb's TypeScript SDK and API. thirdweb provides a complete toolkit for EVM chain development including React hooks, UI components, smart contract deployment, wallet management, payment processing, and AI-powered blockchain interactions with Nebula.

## Quick Reference

**Documentation Sources:**
- SDK Docs: https://portal.thirdweb.com/llms.txt
- API Docs: https://api.thirdweb.com/llms.txt

When you need the latest documentation, fetch these URLs directly.

## Installation

```bash
npm install thirdweb
```

## Core Setup

### Client Configuration

```typescript
import { createThirdwebClient } from "thirdweb";

// For frontend applications
const client = createThirdwebClient({
  clientId: process.env.NEXT_PUBLIC_THIRDWEB_CLIENT_ID!,
});

// For backend/server applications
const client = createThirdwebClient({
  secretKey: process.env.THIRDWEB_SECRET_KEY!,
});
```

### React Provider Setup

```tsx
import { ThirdwebProvider } from "thirdweb/react";

function App({ children }) {
  return (
    <ThirdwebProvider>
      {children}
    </ThirdwebProvider>
  );
}
```

## Wallet Connection

### ConnectButton (Recommended)

```tsx
import { ConnectButton } from "thirdweb/react";
import { createThirdwebClient } from "thirdweb";

const client = createThirdwebClient({
  clientId: "your-client-id",
});

function App() {
  return (
    <ConnectButton
      client={client}
      // Supports 500+ wallets, email, phone, passkeys, social login
      // Optional: Convert to smart wallet for gasless transactions
    />
  );
}
```

### Wallet Hooks

```tsx
import {
  useActiveAccount,
  useActiveWallet,
  useActiveWalletChain,
  useActiveWalletConnectionStatus,
  useWalletBalance,
  useConnect,
  useDisconnect,
} from "thirdweb/react";

function WalletInfo() {
  const account = useActiveAccount();
  const wallet = useActiveWallet();
  const chain = useActiveWalletChain();
  const status = useActiveWalletConnectionStatus();
  const { data: balance } = useWalletBalance({
    client,
    chain,
    address: account?.address,
  });

  if (status === "connecting") return <div>Connecting...</div>;
  if (!account) return <div>Not connected</div>;

  return (
    <div>
      <p>Address: {account.address}</p>
      <p>Chain: {chain?.name}</p>
      <p>Balance: {balance?.displayValue} {balance?.symbol}</p>
    </div>
  );
}
```

## Smart Contract Interaction

### Reading Contract Data

```tsx
import { getContract, readContract } from "thirdweb";
import { useReadContract } from "thirdweb/react";
import { ethereum } from "thirdweb/chains";

// Get contract instance
const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

// Using hook in React
function ContractData() {
  const { data, isLoading } = useReadContract({
    contract,
    method: "function balanceOf(address) view returns (uint256)",
    params: ["0x..."],
  });

  return <div>Balance: {data?.toString()}</div>;
}

// Direct read (non-React)
const balance = await readContract({
  contract,
  method: "function balanceOf(address) view returns (uint256)",
  params: ["0x..."],
});
```

### Writing to Contracts

```tsx
import { prepareContractCall, sendTransaction } from "thirdweb";
import { useSendTransaction } from "thirdweb/react";

// Using hook in React
function TransferButton() {
  const { mutate: sendTx, isPending } = useSendTransaction();
  const account = useActiveAccount();

  const handleTransfer = async () => {
    const transaction = prepareContractCall({
      contract,
      method: "function transfer(address to, uint256 amount)",
      params: ["0x...", 1000n],
    });

    sendTx(transaction);
  };

  return (
    <button onClick={handleTransfer} disabled={isPending}>
      {isPending ? "Sending..." : "Transfer"}
    </button>
  );
}

// Direct send (non-React)
const transaction = prepareContractCall({
  contract,
  method: "function transfer(address to, uint256 amount)",
  params: ["0x...", 1000n],
});

const result = await sendTransaction({
  transaction,
  account,
});
```

### TransactionButton Component

```tsx
import { TransactionButton } from "thirdweb/react";
import { prepareContractCall } from "thirdweb";

function MintButton() {
  return (
    <TransactionButton
      transaction={() =>
        prepareContractCall({
          contract,
          method: "function mint(address to, uint256 amount)",
          params: [account.address, 1n],
        })
      }
      onTransactionConfirmed={(receipt) => {
        console.log("Minted!", receipt);
      }}
      onError={(error) => {
        console.error("Error:", error);
      }}
    >
      Mint NFT
    </TransactionButton>
  );
}
```

## Token Extensions

### ERC20 Tokens

```tsx
import { getContract } from "thirdweb";
import { balanceOf, transfer, approve } from "thirdweb/extensions/erc20";

const contract = getContract({ client, chain, address: "0x..." });

// Read balance
const balance = await balanceOf({ contract, address: "0x..." });

// Transfer tokens
const tx = transfer({ contract, to: "0x...", amount: 100n });
await sendTransaction({ transaction: tx, account });

// Approve spending
const approveTx = approve({ contract, spender: "0x...", amount: 100n });
```

### ERC721 NFTs

```tsx
import { getContract } from "thirdweb";
import {
  balanceOf,
  ownerOf,
  transferFrom,
  getNFT,
  getNFTs,
} from "thirdweb/extensions/erc721";

const contract = getContract({ client, chain, address: "0x..." });

// Get single NFT with metadata
const nft = await getNFT({ contract, tokenId: 1n });
console.log(nft.metadata.name, nft.metadata.image);

// Get multiple NFTs
const nfts = await getNFTs({ contract, start: 0, count: 10 });

// Transfer NFT
const tx = transferFrom({
  contract,
  from: "0x...",
  to: "0x...",
  tokenId: 1n,
});
```

### ERC1155 Multi-Tokens

```tsx
import { getContract } from "thirdweb";
import {
  balanceOf,
  safeTransferFrom,
  getNFT,
} from "thirdweb/extensions/erc1155";

const contract = getContract({ client, chain, address: "0x..." });

// Get balance for specific token ID
const balance = await balanceOf({
  contract,
  owner: "0x...",
  tokenId: 1n,
});

// Transfer tokens
const tx = safeTransferFrom({
  contract,
  from: "0x...",
  to: "0x...",
  tokenId: 1n,
  value: 10n,
});
```

## Contract Deployment

```tsx
import { deployContract } from "thirdweb/deploys";

// Deploy with custom bytecode
const contractAddress = await deployContract({
  client,
  chain,
  account,
  abi: [...], // Your contract ABI
  bytecode: "0x...", // Compiled bytecode
  constructorParams: [param1, param2],
});

// For prebuilt contracts, use thirdweb's deploy tools at thirdweb.com/dashboard
// or the CLI: npx thirdweb deploy
```

## Storage / IPFS

Upload files and metadata to IPFS using thirdweb's storage infrastructure.

```typescript
import { upload, download, resolveScheme } from "thirdweb/storage";

// Upload files to IPFS
const uri = await upload({
  client,
  files: [new File(["content"], "file.txt")],
});
// Returns: ipfs://Qm...

// Upload JSON metadata (for NFTs)
const metadataUri = await upload({
  client,
  files: [{
    name: "My NFT",
    description: "Description",
    image: "ipfs://Qm.../image.png",
    attributes: [{ trait_type: "Color", value: "Blue" }],
  }],
});

// Download IPFS content
const data = await download({ client, uri: "ipfs://Qm..." });
const json = await data.json();

// Convert IPFS URI to gateway URL
const url = resolveScheme({ client, uri: "ipfs://Qm..." });
```

## Marketplace Extensions

thirdweb supports full marketplace functionality for NFT trading.

```typescript
import {
  createListing,
  buyFromListing,
  createAuction,
  bidInAuction,
  makeOffer,
  acceptOffer,
  getAllListings,
  getAllAuctions,
} from "thirdweb/extensions/marketplace";
import { NATIVE_TOKEN_ADDRESS } from "thirdweb";

// Create a direct listing
const listingTx = createListing({
  contract: marketplaceContract,
  assetContractAddress: nftContract,
  tokenId: 1n,
  quantity: 1n,
  currencyContractAddress: NATIVE_TOKEN_ADDRESS,
  pricePerToken: "0.1",
  startTimestamp: new Date(),
  endTimestamp: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
});

// Buy from listing
const buyTx = buyFromListing({
  contract: marketplaceContract,
  listingId: 1n,
  quantity: 1n,
  recipient: buyerAddress,
});

// Create an auction
const auctionTx = createAuction({
  contract: marketplaceContract,
  assetContractAddress: nftContract,
  tokenId: 1n,
  minimumBidAmount: "0.1",
  buyoutBidAmount: "10",
});

// Bid on auction
const bidTx = bidInAuction({
  contract: marketplaceContract,
  auctionId: 1n,
  bidAmount: "0.5",
});
```

## Payment Components

### BuyWidget - Purchase Tokens

```tsx
import { BuyWidget } from "thirdweb/react";

function BuyTokens() {
  return (
    <BuyWidget
      client={client}
      // Configure payment methods, tokens, chains
    />
  );
}
```

### SwapWidget - Token Swaps

```tsx
import { SwapWidget } from "thirdweb/react";

function TokenSwap() {
  return (
    <SwapWidget
      client={client}
      // Supports cross-chain swaps
    />
  );
}
```

### CheckoutWidget - Payments

```tsx
import { CheckoutWidget } from "thirdweb/react";

function Checkout() {
  return (
    <CheckoutWidget
      client={client}
      // For product/service purchases
    />
  );
}
```

## Authentication

### JWT for Backend Authorization

```tsx
import { useAuthToken } from "thirdweb/react";

function ProtectedAction() {
  const { data: authToken } = useAuthToken();

  const callBackend = async () => {
    const response = await fetch("/api/protected", {
      headers: {
        Authorization: `Bearer ${authToken}`,
      },
    });
  };
}
```

### Profile Management

```tsx
import { useProfiles, useLinkProfile, useUnlinkProfile } from "thirdweb/react";

function ProfileManager() {
  const { data: profiles } = useProfiles();
  const { mutate: linkProfile } = useLinkProfile();
  const { mutate: unlinkProfile } = useUnlinkProfile();

  // Link additional authentication methods (social, email, etc.)
  // Unlink methods when needed
}
```

## Smart Wallets (Account Abstraction)

thirdweb supports ERC-4337 smart wallets for gasless transactions and enhanced security.

```tsx
import { ConnectButton } from "thirdweb/react";

function SmartWalletConnection() {
  return (
    <ConnectButton
      client={client}
      accountAbstraction={{
        chain: ethereum,
        sponsorGas: true, // Enable gasless transactions
      }}
    />
  );
}
```

## Nebula AI

Nebula is thirdweb's AI model for natural language blockchain interactions. Query on-chain data and execute transactions using plain English across 2000+ EVM chains.

### Chat - Query Blockchain Data

```typescript
import { Nebula } from "thirdweb/ai";
import { sepolia } from "thirdweb/chains";

const response = await Nebula.chat({
  client,
  prompt: "What's the symbol of this contract: 0xe2cb0eb5147b42095c2FfA6F7ec953bb0bE347D8",
  context: {
    chains: [sepolia],
  },
});

console.log(response.message);
```

### Execute - AI-Powered Transactions

```typescript
import { Nebula } from "thirdweb/ai";
import { createWallet } from "thirdweb/wallets";
import { sepolia } from "thirdweb/chains";

const wallet = createWallet("io.metamask");
const account = await wallet.connect({ client });

const result = await Nebula.execute({
  client,
  prompt: "send 0.0001 ETH to vitalik.eth",
  account,
  context: {
    chains: [sepolia],
  },
});

console.log("Transaction:", result.transactionHash);
```

### Context Filtering

Scope Nebula queries to specific chains, contracts, or wallets:

```typescript
const response = await Nebula.chat({
  client,
  prompt: "What are the recent transfers?",
  context: {
    chains: [ethereum, polygon],
    contractAddresses: ["0x..."],
    walletAddresses: ["0x..."],
  },
});
```

### Use Cases

- **Chatbots** - Build Telegram, Discord, or X bots with real-time blockchain info
- **Game NPCs** - AI characters that can swap tokens and execute transactions
- **Trading assistants** - Natural language queries for token prices and analytics
- **Support bots** - Answer blockchain questions without complex integrations

Nebula works with AI frameworks like LangChain, Eliza, and AutoGen.

## API Reference

### Base URL
`https://api.thirdweb.com`

### Authentication Headers
- Frontend: `x-client-id: your-client-id`
- Backend: `x-secret-key: your-secret-key`
- User sessions: `Authorization: Bearer <jwt>`

### Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/v1/auth/initiate` | POST | Start authentication (SMS, email, OAuth, SIWE) |
| `/v1/auth/complete` | POST | Complete auth and receive wallet credentials |
| `/v1/wallets/me` | GET | Get authenticated user's wallet |
| `/v1/wallets/{address}/balance` | GET | Get native and ERC20 balances |
| `/v1/wallets/{address}/tokens` | GET | Get ERC20 balances with pricing |
| `/v1/wallets/{address}/nfts` | GET | Get wallet's NFTs |
| `/v1/wallets/{address}/transactions` | GET | Get transaction history |
| `/v1/wallets/sign-message` | POST | Sign a message |
| `/v1/wallets/sign-typed-data` | POST | Sign EIP-712 typed data |
| `/v1/wallets/send` | POST | Send tokens (batch up to 100 recipients) |

## Chains

thirdweb supports all EVM chains. Import chains from `thirdweb/chains`:

```tsx
import {
  ethereum,
  polygon,
  arbitrum,
  optimism,
  base,
  avalanche,
  bsc,
  sepolia,
  polygonAmoy,
  // ... and many more
} from "thirdweb/chains";

// Or define custom chains
import { defineChain } from "thirdweb";

const customChain = defineChain({
  id: 12345,
  name: "My Chain",
  nativeCurrency: { name: "ETH", symbol: "ETH", decimals: 18 },
  rpc: "https://rpc.mychain.com",
});
```

## Best Practices

1. **Never expose secret keys** - Use `clientId` for frontend, `secretKey` only on backend
2. **Use React hooks** - Prefer `useReadContract`, `useSendTransaction` over direct calls in React
3. **Handle loading states** - Always show loading UI during wallet connections and transactions
4. **Error handling** - Wrap transactions in try-catch and display user-friendly errors
5. **Gas estimation** - thirdweb handles gas estimation automatically
6. **TypeScript** - Use thirdweb's TypeScript types for type-safe contract interactions

## Troubleshooting

### Common Issues

**"No client ID provided"**
- Ensure `NEXT_PUBLIC_THIRDWEB_CLIENT_ID` is set in environment variables

**"Wallet not connected"**
- Check `useActiveWalletConnectionStatus()` before making transactions

**"Transaction failed"**
- Check wallet has sufficient balance for gas
- Verify contract address and method are correct
- Check chain matches the contract's deployment chain

**"Invalid signature"**
- Ensure the signing account is the expected one
- Verify message format matches what the contract expects

## Additional Resources

For detailed documentation, fetch the latest from:
- SDK: `https://portal.thirdweb.com/llms.txt`
- API: `https://api.thirdweb.com/llms.txt`
