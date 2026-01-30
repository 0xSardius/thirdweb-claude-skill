# thirdweb SDK Reference

Complete reference for thirdweb TypeScript SDK React hooks and components.

## React Hooks

### Wallet Hooks

#### useActiveAccount
Returns the currently active account.

```tsx
import { useActiveAccount } from "thirdweb/react";

function Component() {
  const account = useActiveAccount();
  // account?.address, account?.sendTransaction, etc.
}
```

#### useActiveWallet
Returns the active wallet instance.

```tsx
import { useActiveWallet } from "thirdweb/react";

function Component() {
  const wallet = useActiveWallet();
  // wallet?.id, wallet?.getChain(), etc.
}
```

#### useActiveWalletChain
Returns the chain the wallet is connected to.

```tsx
import { useActiveWalletChain } from "thirdweb/react";

function Component() {
  const chain = useActiveWalletChain();
  // chain?.id, chain?.name, chain?.nativeCurrency
}
```

#### useActiveWalletConnectionStatus
Returns connection status.

```tsx
import { useActiveWalletConnectionStatus } from "thirdweb/react";

function Component() {
  const status = useActiveWalletConnectionStatus();
  // "connected" | "connecting" | "disconnected"
}
```

#### useWalletBalance
Fetches wallet balance.

```tsx
import { useWalletBalance } from "thirdweb/react";

function Component() {
  const { data, isLoading, error } = useWalletBalance({
    client,
    chain,
    address: "0x...",
    tokenAddress: "0x...", // optional, for ERC20
  });
  // data?.value (bigint), data?.displayValue, data?.symbol
}
```

#### useConnect
Hook to connect wallets programmatically.

```tsx
import { useConnect } from "thirdweb/react";
import { createWallet } from "thirdweb/wallets";

function Component() {
  const { connect, isConnecting, error } = useConnect();

  const handleConnect = async () => {
    const wallet = createWallet("io.metamask");
    await connect(async () => {
      await wallet.connect({ client });
      return wallet;
    });
  };
}
```

#### useDisconnect
Disconnect the active wallet.

```tsx
import { useDisconnect } from "thirdweb/react";

function Component() {
  const { disconnect } = useDisconnect();
  // disconnect() to disconnect active wallet
}
```

#### useSwitchActiveWalletChain
Switch the connected chain.

```tsx
import { useSwitchActiveWalletChain } from "thirdweb/react";
import { polygon } from "thirdweb/chains";

function Component() {
  const switchChain = useSwitchActiveWalletChain();

  const handleSwitch = async () => {
    await switchChain(polygon);
  };
}
```

### Contract Hooks

#### useReadContract
Read data from a smart contract.

```tsx
import { useReadContract } from "thirdweb/react";
import { getContract } from "thirdweb";

const contract = getContract({ client, chain, address: "0x..." });

function Component() {
  const { data, isLoading, error, refetch } = useReadContract({
    contract,
    method: "function balanceOf(address owner) view returns (uint256)",
    params: ["0x..."],
  });
}
```

#### useSendTransaction
Send a transaction.

```tsx
import { useSendTransaction } from "thirdweb/react";
import { prepareContractCall } from "thirdweb";

function Component() {
  const { mutate: sendTx, isPending, error, data } = useSendTransaction();

  const handleSend = () => {
    const tx = prepareContractCall({
      contract,
      method: "function transfer(address to, uint256 amount)",
      params: ["0x...", 100n],
    });
    sendTx(tx);
  };
}
```

#### useContractEvents
Listen to contract events.

```tsx
import { useContractEvents } from "thirdweb/react";
import { prepareEvent } from "thirdweb";

const transferEvent = prepareEvent({
  signature: "event Transfer(address indexed from, address indexed to, uint256 value)",
});

function Component() {
  const { data: events } = useContractEvents({
    contract,
    events: [transferEvent],
  });
}
```

#### useWaitForReceipt
Wait for transaction confirmation.

```tsx
import { useWaitForReceipt } from "thirdweb/react";

function Component() {
  const { data: receipt, isLoading } = useWaitForReceipt({
    client,
    chain,
    transactionHash: "0x...",
  });
}
```

### Payment Hooks

#### useBuyWithCrypto
Purchase tokens with cryptocurrency.

```tsx
import { useBuyWithCrypto } from "thirdweb/react";

function Component() {
  const { mutate: buy, isPending, data } = useBuyWithCrypto();

  const handleBuy = () => {
    buy({
      client,
      fromChain: ethereum,
      toChain: polygon,
      fromToken: "0x...",
      toToken: "0x...",
      amount: "100",
    });
  };
}
```

#### useBuyWithFiat
Purchase tokens with fiat currency.

```tsx
import { useBuyWithFiat } from "thirdweb/react";

function Component() {
  const { mutate: buy, isPending } = useBuyWithFiat();

  const handleBuy = () => {
    buy({
      client,
      chain,
      tokenAddress: "0x...",
      amount: "100",
      currency: "USD",
    });
  };
}
```

### Authentication Hooks

#### useAuthToken
Get JWT for backend authorization.

```tsx
import { useAuthToken } from "thirdweb/react";

function Component() {
  const { data: token, isLoading } = useAuthToken();
  // Use token in Authorization header
}
```

#### useProfiles
Get linked authentication profiles.

```tsx
import { useProfiles } from "thirdweb/react";

function Component() {
  const { data: profiles } = useProfiles();
  // profiles: [{ type: "email", email: "..." }, { type: "google", ... }]
}
```

#### useLinkProfile
Link new authentication method.

```tsx
import { useLinkProfile } from "thirdweb/react";

function Component() {
  const { mutate: link, isPending } = useLinkProfile();

  const handleLink = () => {
    link({
      strategy: "email",
      email: "new@example.com",
    });
  };
}
```

#### useUnlinkProfile
Unlink authentication method.

```tsx
import { useUnlinkProfile } from "thirdweb/react";

function Component() {
  const { mutate: unlink, isPending } = useUnlinkProfile();

  const handleUnlink = () => {
    unlink({
      strategy: "email",
      email: "old@example.com",
    });
  };
}
```

### EIP-5792 Hooks

#### useCapabilities
Check wallet EIP-5792 support.

```tsx
import { useCapabilities } from "thirdweb/react";

function Component() {
  const { data: capabilities } = useCapabilities();
  // Check supported features
}
```

#### useSendCalls
Send batched transactions.

```tsx
import { useSendCalls } from "thirdweb/react";

function Component() {
  const { mutate: sendCalls, isPending } = useSendCalls();

  const handleBatch = () => {
    sendCalls({
      calls: [
        { to: "0x...", value: 100n },
        { to: "0x...", data: "0x..." },
      ],
    });
  };
}
```

### ENS Hooks

#### useEnsName
Resolve ENS name for address.

```tsx
import { useEnsName } from "thirdweb/react";

function Component() {
  const { data: ensName } = useEnsName({
    client,
    address: "0x...",
  });
  // ensName: "vitalik.eth"
}
```

#### useEnsAvatar
Get ENS avatar.

```tsx
import { useEnsAvatar } from "thirdweb/react";

function Component() {
  const { data: avatar } = useEnsAvatar({
    client,
    name: "vitalik.eth",
  });
  // avatar: URL string
}
```

### Modal Hooks

#### useNetworkSwitcherModal
Open network selection modal.

```tsx
import { useNetworkSwitcherModal } from "thirdweb/react";

function Component() {
  const networkSwitcher = useNetworkSwitcherModal();

  const handleOpen = () => {
    networkSwitcher.open({
      client,
      chains: [ethereum, polygon, arbitrum],
    });
  };
}
```

#### useWalletDetailsModal
Open wallet details modal.

```tsx
import { useWalletDetailsModal } from "thirdweb/react";

function Component() {
  const detailsModal = useWalletDetailsModal();

  const handleOpen = () => {
    detailsModal.open({ client });
  };
}
```

## React Components

### Connection Components

#### ConnectButton
Full-featured wallet connection button.

```tsx
import { ConnectButton } from "thirdweb/react";

<ConnectButton
  client={client}
  wallets={[...]} // optional: specific wallets
  theme="dark" // or "light" or custom theme
  connectModal={{
    size: "wide", // or "compact"
    title: "Connect",
    showThirdwebBranding: false,
  }}
  accountAbstraction={{
    chain: ethereum,
    sponsorGas: true,
  }}
  appMetadata={{
    name: "My App",
    url: "https://myapp.com",
    logoUrl: "https://myapp.com/logo.png",
  }}
/>
```

#### ConnectEmbed
Inline connection component.

```tsx
import { ConnectEmbed } from "thirdweb/react";

<ConnectEmbed
  client={client}
  modalSize="wide"
  showThirdwebBranding={false}
/>
```

### Transaction Components

#### TransactionButton
Execute transactions with built-in UX.

```tsx
import { TransactionButton } from "thirdweb/react";

<TransactionButton
  transaction={() => prepareContractCall({
    contract,
    method: "function mint()",
    params: [],
  })}
  onTransactionSent={(tx) => console.log("Sent:", tx.transactionHash)}
  onTransactionConfirmed={(receipt) => console.log("Confirmed:", receipt)}
  onError={(error) => console.error(error)}
  unstyled={false}
  disabled={false}
>
  Mint NFT
</TransactionButton>
```

#### ClaimButton
Claim from thirdweb Drop contracts.

```tsx
import { ClaimButton } from "thirdweb/react";

<ClaimButton
  contractAddress="0x..."
  chain={ethereum}
  client={client}
  claimParams={{
    type: "ERC721",
    quantity: 1n,
  }}
>
  Claim NFT
</ClaimButton>
```

### Payment Components

#### BuyWidget
Purchase tokens with crypto or fiat.

```tsx
import { BuyWidget } from "thirdweb/react";

<BuyWidget
  client={client}
  toChain={ethereum}
  toToken="0x..."
  toAmount="100"
/>
```

#### SwapWidget
Swap tokens including cross-chain.

```tsx
import { SwapWidget } from "thirdweb/react";

<SwapWidget
  client={client}
  fromChain={ethereum}
  toChain={polygon}
/>
```

#### CheckoutWidget
Payment checkout flow.

```tsx
import { CheckoutWidget } from "thirdweb/react";

<CheckoutWidget
  client={client}
  sellerAddress="0x..."
  amount="100"
  token="0x..."
/>
```

#### TransactionWidget
Execute transaction with funding options.

```tsx
import { TransactionWidget } from "thirdweb/react";

<TransactionWidget
  client={client}
  transaction={prepareContractCall({...})}
/>
```

### Display Components

#### Blobbie
Gradient avatar from address.

```tsx
import { Blobbie } from "thirdweb/react";

<Blobbie address="0x..." size={40} />
```

#### AccountAddress
Display formatted address.

```tsx
import { AccountProvider, AccountAddress } from "thirdweb/react";

<AccountProvider address="0x..." client={client}>
  <AccountAddress />
</AccountProvider>
```

#### AccountBlobbie
Account avatar with context.

```tsx
import { AccountProvider, AccountBlobbie } from "thirdweb/react";

<AccountProvider address="0x..." client={client}>
  <AccountBlobbie size={40} />
</AccountProvider>
```

### Provider Components

#### ThirdwebProvider
Root provider for thirdweb hooks.

```tsx
import { ThirdwebProvider } from "thirdweb/react";

<ThirdwebProvider>
  <App />
</ThirdwebProvider>
```

#### AccountProvider
Context for account data.

```tsx
import { AccountProvider, AccountAddress, AccountBlobbie } from "thirdweb/react";

<AccountProvider address="0x..." client={client}>
  <AccountBlobbie />
  <AccountAddress />
</AccountProvider>
```

#### WalletProvider
Context for wallet data.

```tsx
import { WalletProvider } from "thirdweb/react";

<WalletProvider id="io.metamask">
  {/* Access wallet info */}
</WalletProvider>
```

#### NFTProvider
Context for NFT data.

```tsx
import { NFTProvider, NFTMedia, NFTName } from "thirdweb/react";

<NFTProvider contract={contract} tokenId={1n}>
  <NFTMedia />
  <NFTName />
</NFTProvider>
```

#### TokenProvider
Context for token data.

```tsx
import { TokenProvider, TokenSymbol, TokenIcon } from "thirdweb/react";

<TokenProvider address="0x..." chain={ethereum} client={client}>
  <TokenIcon />
  <TokenSymbol />
</TokenProvider>
```

#### ChainProvider
Context for chain data.

```tsx
import { ChainProvider, ChainName, ChainIcon } from "thirdweb/react";

<ChainProvider chain={ethereum}>
  <ChainIcon />
  <ChainName />
</ChainProvider>
```

## Core Functions

### Client

```typescript
import { createThirdwebClient } from "thirdweb";

// Frontend
const client = createThirdwebClient({
  clientId: "your-client-id",
});

// Backend
const client = createThirdwebClient({
  secretKey: "your-secret-key",
});
```

### Contracts

```typescript
import { getContract, readContract, prepareContractCall, sendTransaction } from "thirdweb";

// Get contract instance
const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
  abi: [...], // optional if using method string
});

// Read
const result = await readContract({
  contract,
  method: "function balanceOf(address) view returns (uint256)",
  params: ["0x..."],
});

// Write
const tx = prepareContractCall({
  contract,
  method: "function transfer(address, uint256)",
  params: ["0x...", 100n],
});

const receipt = await sendTransaction({
  transaction: tx,
  account,
});
```

### Wallets

```typescript
import { createWallet, inAppWallet, smartWallet } from "thirdweb/wallets";

// External wallet
const metamask = createWallet("io.metamask");

// In-app wallet (email, phone, social)
const embedded = inAppWallet();

// Smart wallet (account abstraction)
const smart = smartWallet({
  chain: ethereum,
  sponsorGas: true,
});
```

### Chains

```typescript
import { ethereum, polygon, defineChain } from "thirdweb/chains";

// Use predefined chains
const chain = ethereum;

// Define custom chain
const custom = defineChain({
  id: 12345,
  name: "My Chain",
  nativeCurrency: { name: "ETH", symbol: "ETH", decimals: 18 },
  rpc: "https://rpc.mychain.com",
  blockExplorers: [
    { name: "Explorer", url: "https://explorer.mychain.com" },
  ],
});
```

## Marketplace Extensions

### Direct Listings

```typescript
import {
  createListing,
  buyFromListing,
  cancelListing,
  getAllListings,
  getListing,
  totalListings,
} from "thirdweb/extensions/marketplace";

// Create a direct listing
const tx = createListing({
  contract: marketplaceContract,
  assetContractAddress: "0x...", // NFT contract
  tokenId: 1n,
  quantity: 1n,
  currencyContractAddress: NATIVE_TOKEN_ADDRESS, // or ERC20 address
  pricePerToken: "0.1", // in ETH or token units
  startTimestamp: new Date(),
  endTimestamp: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000), // 7 days
  isReservedListing: false,
});

// Buy from listing
const buyTx = buyFromListing({
  contract: marketplaceContract,
  listingId: 1n,
  quantity: 1n,
  recipient: buyerAddress,
});

// Get all listings
const listings = await getAllListings({
  contract: marketplaceContract,
  start: 0,
  count: 100,
});

// Get single listing
const listing = await getListing({
  contract: marketplaceContract,
  listingId: 1n,
});
```

### Auctions

```typescript
import {
  createAuction,
  bidInAuction,
  cancelAuction,
  collectAuctionPayout,
  collectAuctionTokens,
  getAllAuctions,
  getAuction,
  getWinningBid,
} from "thirdweb/extensions/marketplace";

// Create an auction
const auctionTx = createAuction({
  contract: marketplaceContract,
  assetContractAddress: "0x...",
  tokenId: 1n,
  quantity: 1n,
  currencyContractAddress: NATIVE_TOKEN_ADDRESS,
  minimumBidAmount: "0.1",
  buyoutBidAmount: "10", // optional instant buy price
  startTimestamp: new Date(),
  endTimestamp: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
});

// Place a bid
const bidTx = bidInAuction({
  contract: marketplaceContract,
  auctionId: 1n,
  bidAmount: "0.5",
});

// Get winning bid
const winningBid = await getWinningBid({
  contract: marketplaceContract,
  auctionId: 1n,
});

// Collect payout (seller) after auction ends
const payoutTx = collectAuctionPayout({
  contract: marketplaceContract,
  auctionId: 1n,
});

// Collect tokens (winner) after auction ends
const collectTx = collectAuctionTokens({
  contract: marketplaceContract,
  auctionId: 1n,
});
```

### Offers

```typescript
import {
  makeOffer,
  acceptOffer,
  cancelOffer,
  getAllOffers,
  getOffer,
} from "thirdweb/extensions/marketplace";

// Make an offer on an NFT
const offerTx = makeOffer({
  contract: marketplaceContract,
  assetContractAddress: "0x...",
  tokenId: 1n,
  quantity: 1n,
  currencyContractAddress: NATIVE_TOKEN_ADDRESS,
  totalPrice: "0.5",
  expirationTimestamp: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
});

// Accept an offer (as NFT owner)
const acceptTx = acceptOffer({
  contract: marketplaceContract,
  offerId: 1n,
});

// Get all offers for a token
const offers = await getAllOffers({
  contract: marketplaceContract,
  start: 0,
  count: 100,
});
```

## Storage Extensions

### IPFS Upload

```typescript
import { upload, download } from "thirdweb/storage";

// Upload a single file
const uri = await upload({
  client,
  files: [new File(["Hello World"], "hello.txt")],
});
// Returns: ipfs://Qm...

// Upload multiple files
const uris = await upload({
  client,
  files: [
    new File(["file1"], "file1.txt"),
    new File(["file2"], "file2.txt"),
  ],
});

// Upload JSON metadata
const metadataUri = await upload({
  client,
  files: [
    {
      name: "My NFT",
      description: "An awesome NFT",
      image: "ipfs://Qm.../image.png",
      attributes: [
        { trait_type: "Color", value: "Blue" },
      ],
    },
  ],
});

// Download/resolve IPFS content
const data = await download({
  client,
  uri: "ipfs://Qm...",
});
const text = await data.text();
// or: const json = await data.json();
// or: const blob = await data.blob();
```

### Resolve IPFS URLs

```typescript
import { resolveScheme } from "thirdweb/storage";

// Convert IPFS URI to gateway URL
const url = resolveScheme({
  client,
  uri: "ipfs://Qm.../image.png",
});
// Returns: https://[clientId].ipfscdn.io/ipfs/Qm.../image.png
```
