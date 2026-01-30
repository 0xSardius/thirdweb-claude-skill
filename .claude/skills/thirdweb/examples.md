# thirdweb Examples

Complete working examples for common thirdweb use cases.

## Basic Setup

### Next.js App Router Setup

```tsx
// app/providers.tsx
"use client";

import { ThirdwebProvider } from "thirdweb/react";

export function Providers({ children }: { children: React.ReactNode }) {
  return <ThirdwebProvider>{children}</ThirdwebProvider>;
}

// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}

// lib/client.ts
import { createThirdwebClient } from "thirdweb";

export const client = createThirdwebClient({
  clientId: process.env.NEXT_PUBLIC_THIRDWEB_CLIENT_ID!,
});
```

### Vite React Setup

```tsx
// src/main.tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { ThirdwebProvider } from "thirdweb/react";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <ThirdwebProvider>
      <App />
    </ThirdwebProvider>
  </React.StrictMode>
);

// src/client.ts
import { createThirdwebClient } from "thirdweb";

export const client = createThirdwebClient({
  clientId: import.meta.env.VITE_THIRDWEB_CLIENT_ID,
});
```

## Wallet Connection Examples

### Simple Connect Button

```tsx
import { ConnectButton } from "thirdweb/react";
import { client } from "./client";

export function WalletConnect() {
  return (
    <ConnectButton
      client={client}
      theme="dark"
      connectModal={{
        size: "compact",
      }}
    />
  );
}
```

### Custom Wallet Connection UI

```tsx
import {
  useActiveAccount,
  useActiveWalletConnectionStatus,
  useConnect,
  useDisconnect,
  useWalletBalance,
} from "thirdweb/react";
import { createWallet } from "thirdweb/wallets";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

export function CustomWalletUI() {
  const account = useActiveAccount();
  const status = useActiveWalletConnectionStatus();
  const { connect, isConnecting } = useConnect();
  const { disconnect } = useDisconnect();
  const { data: balance } = useWalletBalance({
    client,
    chain: ethereum,
    address: account?.address,
  });

  const handleConnect = async () => {
    const wallet = createWallet("io.metamask");
    await connect(async () => {
      await wallet.connect({ client });
      return wallet;
    });
  };

  if (status === "connecting" || isConnecting) {
    return <button disabled>Connecting...</button>;
  }

  if (!account) {
    return <button onClick={handleConnect}>Connect Wallet</button>;
  }

  return (
    <div>
      <p>Connected: {account.address.slice(0, 6)}...{account.address.slice(-4)}</p>
      <p>Balance: {balance?.displayValue} {balance?.symbol}</p>
      <button onClick={() => disconnect(account)}>Disconnect</button>
    </div>
  );
}
```

### Smart Wallet with Gasless Transactions

```tsx
import { ConnectButton } from "thirdweb/react";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

export function SmartWalletConnect() {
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

## NFT Examples

### Display NFT Collection

```tsx
import { useReadContract } from "thirdweb/react";
import { getContract } from "thirdweb";
import { getNFTs, totalSupply } from "thirdweb/extensions/erc721";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...", // NFT contract address
});

export function NFTGallery() {
  const { data: supply } = useReadContract(totalSupply, { contract });
  const { data: nfts, isLoading } = useReadContract(getNFTs, {
    contract,
    start: 0,
    count: 20,
  });

  if (isLoading) return <div>Loading NFTs...</div>;

  return (
    <div>
      <h2>Collection ({supply?.toString()} total)</h2>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: "1rem" }}>
        {nfts?.map((nft) => (
          <div key={nft.id.toString()}>
            <img src={nft.metadata.image} alt={nft.metadata.name} />
            <p>{nft.metadata.name}</p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Mint NFT

```tsx
import { TransactionButton } from "thirdweb/react";
import { getContract, prepareContractCall } from "thirdweb";
import { claimTo } from "thirdweb/extensions/erc721";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...", // Drop contract address
});

export function MintNFT({ recipientAddress }: { recipientAddress: string }) {
  return (
    <TransactionButton
      transaction={() =>
        claimTo({
          contract,
          to: recipientAddress,
          quantity: 1n,
        })
      }
      onTransactionConfirmed={(receipt) => {
        console.log("NFT Minted!", receipt.transactionHash);
      }}
      onError={(error) => {
        console.error("Mint failed:", error);
      }}
    >
      Mint NFT
    </TransactionButton>
  );
}
```

### Transfer NFT

```tsx
import { useState } from "react";
import { TransactionButton, useActiveAccount } from "thirdweb/react";
import { getContract } from "thirdweb";
import { transferFrom } from "thirdweb/extensions/erc721";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export function TransferNFT({ tokenId }: { tokenId: bigint }) {
  const [recipient, setRecipient] = useState("");
  const account = useActiveAccount();

  if (!account) return <div>Connect wallet to transfer</div>;

  return (
    <div>
      <input
        type="text"
        placeholder="Recipient address"
        value={recipient}
        onChange={(e) => setRecipient(e.target.value)}
      />
      <TransactionButton
        transaction={() =>
          transferFrom({
            contract,
            from: account.address,
            to: recipient,
            tokenId,
          })
        }
        onTransactionConfirmed={() => {
          alert("NFT transferred!");
          setRecipient("");
        }}
      >
        Transfer NFT
      </TransactionButton>
    </div>
  );
}
```

## Token Examples

### Display Token Balance

```tsx
import { useWalletBalance, useActiveAccount } from "thirdweb/react";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const USDC_ADDRESS = "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48";

export function TokenBalance() {
  const account = useActiveAccount();

  const { data: ethBalance } = useWalletBalance({
    client,
    chain: ethereum,
    address: account?.address,
  });

  const { data: usdcBalance } = useWalletBalance({
    client,
    chain: ethereum,
    address: account?.address,
    tokenAddress: USDC_ADDRESS,
  });

  if (!account) return <div>Connect wallet</div>;

  return (
    <div>
      <p>ETH: {ethBalance?.displayValue} {ethBalance?.symbol}</p>
      <p>USDC: {usdcBalance?.displayValue} {usdcBalance?.symbol}</p>
    </div>
  );
}
```

### Transfer ERC20 Tokens

```tsx
import { useState } from "react";
import { TransactionButton } from "thirdweb/react";
import { getContract, toUnits } from "thirdweb";
import { transfer } from "thirdweb/extensions/erc20";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...", // Token address
});

export function TransferTokens() {
  const [recipient, setRecipient] = useState("");
  const [amount, setAmount] = useState("");

  return (
    <div>
      <input
        placeholder="Recipient"
        value={recipient}
        onChange={(e) => setRecipient(e.target.value)}
      />
      <input
        placeholder="Amount"
        type="number"
        value={amount}
        onChange={(e) => setAmount(e.target.value)}
      />
      <TransactionButton
        transaction={() =>
          transfer({
            contract,
            to: recipient,
            amount: toUnits(amount, 18), // thirdweb's built-in unit conversion
          })
        }
        onTransactionConfirmed={() => {
          alert("Tokens sent!");
        }}
      >
        Send Tokens
      </TransactionButton>
    </div>
  );
}
```

## Contract Interaction Examples

### Read Contract Data

```tsx
import { useReadContract } from "thirdweb/react";
import { getContract } from "thirdweb";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export function ContractReader() {
  const { data: owner, isLoading } = useReadContract({
    contract,
    method: "function owner() view returns (address)",
    params: [],
  });

  const { data: totalSupply } = useReadContract({
    contract,
    method: "function totalSupply() view returns (uint256)",
    params: [],
  });

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      <p>Owner: {owner}</p>
      <p>Total Supply: {totalSupply?.toString()}</p>
    </div>
  );
}
```

### Write to Contract

```tsx
import { useState } from "react";
import { useSendTransaction, useActiveAccount } from "thirdweb/react";
import { getContract, prepareContractCall } from "thirdweb";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export function ContractWriter() {
  const [value, setValue] = useState("");
  const account = useActiveAccount();
  const { mutate: sendTx, isPending } = useSendTransaction();

  const handleSubmit = () => {
    const tx = prepareContractCall({
      contract,
      method: "function setValue(uint256 newValue)",
      params: [BigInt(value)],
    });
    sendTx(tx);
  };

  if (!account) return <div>Connect wallet</div>;

  return (
    <div>
      <input
        type="number"
        value={value}
        onChange={(e) => setValue(e.target.value)}
        placeholder="Enter value"
      />
      <button onClick={handleSubmit} disabled={isPending}>
        {isPending ? "Sending..." : "Set Value"}
      </button>
    </div>
  );
}
```

## Payment Examples

### Token Purchase Widget

```tsx
import { BuyWidget } from "thirdweb/react";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

export function BuyTokens() {
  return (
    <BuyWidget
      client={client}
      toChain={ethereum}
      toToken="0x..." // Token to purchase
      toAmount="100"
    />
  );
}
```

### Token Swap

```tsx
import { SwapWidget } from "thirdweb/react";
import { ethereum, polygon } from "thirdweb/chains";
import { client } from "./client";

export function TokenSwap() {
  return (
    <SwapWidget
      client={client}
      fromChain={ethereum}
      toChain={polygon}
    />
  );
}
```

## Backend API Examples

### Node.js API Route

```typescript
// app/api/mint/route.ts (Next.js App Router)
import { createThirdwebClient, getContract, prepareContractCall, sendTransaction } from "thirdweb";
import { privateKeyToAccount } from "thirdweb/wallets";
import { ethereum } from "thirdweb/chains";

const client = createThirdwebClient({
  secretKey: process.env.THIRDWEB_SECRET_KEY!,
});

const account = privateKeyToAccount({
  client,
  privateKey: process.env.PRIVATE_KEY!,
});

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export async function POST(request: Request) {
  const { recipient } = await request.json();

  const tx = prepareContractCall({
    contract,
    method: "function mint(address to)",
    params: [recipient],
  });

  const receipt = await sendTransaction({
    transaction: tx,
    account,
  });

  return Response.json({
    success: true,
    transactionHash: receipt.transactionHash,
  });
}
```

### Verify User Wallet

```typescript
// app/api/verify/route.ts
import { verifySignature } from "thirdweb/auth";

export async function POST(request: Request) {
  const { message, signature, address } = await request.json();

  const isValid = await verifySignature({
    message,
    signature,
    address,
  });

  if (!isValid) {
    return Response.json({ error: "Invalid signature" }, { status: 401 });
  }

  // User verified, create session, etc.
  return Response.json({ verified: true });
}
```

## Deploy Contract Example

```typescript
import { deployContract } from "thirdweb/deploys";
import { createThirdwebClient, getContract } from "thirdweb";
import { privateKeyToAccount } from "thirdweb/wallets";
import { sepolia } from "thirdweb/chains";

const client = createThirdwebClient({
  secretKey: process.env.THIRDWEB_SECRET_KEY!,
});

const account = privateKeyToAccount({
  client,
  privateKey: process.env.PRIVATE_KEY!,
});

async function deployMyContract() {
  const contractAddress = await deployContract({
    client,
    chain: sepolia,
    account,
    abi: [...], // Your contract ABI
    bytecode: "0x...", // Your contract bytecode
    constructorParams: [param1, param2],
  });

  console.log("Deployed to:", contractAddress);

  // Get contract instance
  const contract = getContract({
    client,
    chain: sepolia,
    address: contractAddress,
  });

  return contract;
}
```

## Event Listening Example

```tsx
import { useContractEvents } from "thirdweb/react";
import { getContract, prepareEvent } from "thirdweb";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const contract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

const transferEvent = prepareEvent({
  signature: "event Transfer(address indexed from, address indexed to, uint256 value)",
});

export function EventListener() {
  const { data: events, isLoading } = useContractEvents({
    contract,
    events: [transferEvent],
    blockRange: 1000, // Last 1000 blocks
  });

  if (isLoading) return <div>Loading events...</div>;

  return (
    <div>
      <h3>Recent Transfers</h3>
      {events?.map((event, i) => (
        <div key={i}>
          <p>From: {event.args.from}</p>
          <p>To: {event.args.to}</p>
          <p>Amount: {event.args.value.toString()}</p>
        </div>
      ))}
    </div>
  );
}
```

## Multi-Chain Example

```tsx
import { useState } from "react";
import { useWalletBalance, useActiveAccount, useSwitchActiveWalletChain } from "thirdweb/react";
import { ethereum, polygon, arbitrum, base } from "thirdweb/chains";
import { client } from "./client";

const chains = [ethereum, polygon, arbitrum, base];

export function MultiChainBalance() {
  const account = useActiveAccount();
  const switchChain = useSwitchActiveWalletChain();

  return (
    <div>
      {chains.map((chain) => (
        <ChainBalance
          key={chain.id}
          chain={chain}
          address={account?.address}
          onSwitch={() => switchChain(chain)}
        />
      ))}
    </div>
  );
}

function ChainBalance({
  chain,
  address,
  onSwitch,
}: {
  chain: typeof ethereum;
  address?: string;
  onSwitch: () => void;
}) {
  const { data: balance } = useWalletBalance({
    client,
    chain,
    address,
  });

  return (
    <div>
      <h4>{chain.name}</h4>
      <p>{balance?.displayValue} {balance?.symbol}</p>
      <button onClick={onSwitch}>Switch to {chain.name}</button>
    </div>
  );
}
```

## Marketplace Examples

### Create NFT Listing

```tsx
import { TransactionButton, useActiveAccount } from "thirdweb/react";
import { getContract, NATIVE_TOKEN_ADDRESS } from "thirdweb";
import { createListing } from "thirdweb/extensions/marketplace";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const marketplaceContract = getContract({
  client,
  chain: ethereum,
  address: "0x...", // Marketplace contract address
});

export function CreateListing({ nftContract, tokenId }: { nftContract: string; tokenId: bigint }) {
  const account = useActiveAccount();

  if (!account) return <div>Connect wallet to list</div>;

  return (
    <TransactionButton
      transaction={() =>
        createListing({
          contract: marketplaceContract,
          assetContractAddress: nftContract,
          tokenId,
          quantity: 1n,
          currencyContractAddress: NATIVE_TOKEN_ADDRESS,
          pricePerToken: "0.1",
          startTimestamp: new Date(),
          endTimestamp: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
          isReservedListing: false,
        })
      }
      onTransactionConfirmed={(receipt) => {
        console.log("Listed!", receipt.transactionHash);
      }}
    >
      List for 0.1 ETH
    </TransactionButton>
  );
}
```

### Buy from Marketplace

```tsx
import { TransactionButton } from "thirdweb/react";
import { getContract } from "thirdweb";
import { buyFromListing } from "thirdweb/extensions/marketplace";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const marketplaceContract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export function BuyListing({ listingId, buyerAddress }: { listingId: bigint; buyerAddress: string }) {
  return (
    <TransactionButton
      transaction={() =>
        buyFromListing({
          contract: marketplaceContract,
          listingId,
          quantity: 1n,
          recipient: buyerAddress,
        })
      }
      onTransactionConfirmed={(receipt) => {
        console.log("Purchased!", receipt.transactionHash);
      }}
    >
      Buy Now
    </TransactionButton>
  );
}
```

### Display Marketplace Listings

```tsx
import { useReadContract } from "thirdweb/react";
import { getContract } from "thirdweb";
import { getAllListings } from "thirdweb/extensions/marketplace";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const marketplaceContract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export function MarketplaceListings() {
  const { data: listings, isLoading } = useReadContract(getAllListings, {
    contract: marketplaceContract,
    start: 0,
    count: 20,
  });

  if (isLoading) return <div>Loading listings...</div>;

  return (
    <div>
      <h2>Marketplace</h2>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: "1rem" }}>
        {listings?.map((listing) => (
          <div key={listing.id.toString()} style={{ border: "1px solid #ccc", padding: "1rem" }}>
            <p>Token ID: {listing.tokenId.toString()}</p>
            <p>Price: {listing.pricePerToken} {listing.currencyContractAddress}</p>
            <p>Seller: {listing.creatorAddress.slice(0, 6)}...</p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Bid on Auction

```tsx
import { useState } from "react";
import { TransactionButton } from "thirdweb/react";
import { getContract } from "thirdweb";
import { bidInAuction, getWinningBid } from "thirdweb/extensions/marketplace";
import { useReadContract } from "thirdweb/react";
import { ethereum } from "thirdweb/chains";
import { client } from "./client";

const marketplaceContract = getContract({
  client,
  chain: ethereum,
  address: "0x...",
});

export function AuctionBid({ auctionId }: { auctionId: bigint }) {
  const [bidAmount, setBidAmount] = useState("");

  const { data: winningBid } = useReadContract(getWinningBid, {
    contract: marketplaceContract,
    auctionId,
  });

  return (
    <div>
      {winningBid && (
        <p>Current winning bid: {winningBid.bidAmount} by {winningBid.bidderAddress.slice(0, 6)}...</p>
      )}
      <input
        type="text"
        placeholder="Your bid amount"
        value={bidAmount}
        onChange={(e) => setBidAmount(e.target.value)}
      />
      <TransactionButton
        transaction={() =>
          bidInAuction({
            contract: marketplaceContract,
            auctionId,
            bidAmount,
          })
        }
        onTransactionConfirmed={() => {
          alert("Bid placed!");
          setBidAmount("");
        }}
      >
        Place Bid
      </TransactionButton>
    </div>
  );
}
```

## Storage/IPFS Examples

### Upload File to IPFS

```tsx
import { useState } from "react";
import { upload } from "thirdweb/storage";
import { client } from "./client";

export function FileUploader() {
  const [file, setFile] = useState<File | null>(null);
  const [ipfsUri, setIpfsUri] = useState("");
  const [uploading, setUploading] = useState(false);

  const handleUpload = async () => {
    if (!file) return;

    setUploading(true);
    try {
      const uri = await upload({
        client,
        files: [file],
      });
      setIpfsUri(uri);
    } catch (error) {
      console.error("Upload failed:", error);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        onChange={(e) => setFile(e.target.files?.[0] || null)}
      />
      <button onClick={handleUpload} disabled={!file || uploading}>
        {uploading ? "Uploading..." : "Upload to IPFS"}
      </button>
      {ipfsUri && (
        <p>
          Uploaded: <code>{ipfsUri}</code>
        </p>
      )}
    </div>
  );
}
```

### Upload NFT Metadata

```typescript
import { upload } from "thirdweb/storage";
import { client } from "./client";

async function uploadNFTMetadata(
  name: string,
  description: string,
  imageFile: File,
  attributes: { trait_type: string; value: string }[]
) {
  // First upload the image
  const imageUri = await upload({
    client,
    files: [imageFile],
  });

  // Then upload the metadata with the image URI
  const metadataUri = await upload({
    client,
    files: [
      {
        name,
        description,
        image: imageUri,
        attributes,
      },
    ],
  });

  return metadataUri;
}

// Usage
const metadataUri = await uploadNFTMetadata(
  "Cool NFT #1",
  "An awesome NFT",
  imageFile,
  [
    { trait_type: "Background", value: "Blue" },
    { trait_type: "Rarity", value: "Legendary" },
  ]
);
console.log("Metadata URI:", metadataUri);
```

### Display IPFS Content

```tsx
import { useState, useEffect } from "react";
import { download, resolveScheme } from "thirdweb/storage";
import { client } from "./client";

export function IPFSImage({ uri }: { uri: string }) {
  const [imageUrl, setImageUrl] = useState("");

  useEffect(() => {
    // Convert IPFS URI to gateway URL
    const url = resolveScheme({
      client,
      uri,
    });
    setImageUrl(url);
  }, [uri]);

  return imageUrl ? <img src={imageUrl} alt="IPFS content" /> : <div>Loading...</div>;
}

export function IPFSJsonViewer({ uri }: { uri: string }) {
  const [data, setData] = useState<any>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchData() {
      try {
        const response = await download({
          client,
          uri,
        });
        const json = await response.json();
        setData(json);
      } catch (error) {
        console.error("Failed to fetch:", error);
      } finally {
        setLoading(false);
      }
    }
    fetchData();
  }, [uri]);

  if (loading) return <div>Loading...</div>;

  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}
```

### Batch Upload Files

```typescript
import { upload } from "thirdweb/storage";
import { client } from "./client";

async function uploadMultipleFiles(files: File[]) {
  // Upload all files in a single request
  const uris = await upload({
    client,
    files,
  });

  // Returns array of IPFS URIs
  return uris;
}

// Upload a folder structure
async function uploadFolder(files: File[]) {
  const uri = await upload({
    client,
    files,
    // Files will be uploaded to same IPFS directory
  });

  // Access individual files: uri + "/filename.ext"
  return uri;
}
```
