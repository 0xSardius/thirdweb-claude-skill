# thirdweb API Reference

Complete API documentation for thirdweb's REST API.

## Base Configuration

**Base URL:** `https://api.thirdweb.com`

> **Note:** API versions are updated regularly. Fetch `https://api.thirdweb.com/llms.txt` for the latest endpoint specifications.

## Authentication

### Header-Based Authentication

```typescript
// Frontend applications
const headers = {
  "x-client-id": "your-client-id",
  "Content-Type": "application/json",
};

// Backend applications (NEVER expose in frontend)
const headers = {
  "x-secret-key": "your-secret-key",
  "Content-Type": "application/json",
};

// User session authentication
const headers = {
  Authorization: `Bearer ${jwt}`,
  "Content-Type": "application/json",
};
```

## Authentication Endpoints

### Initiate Authentication

Start any authentication flow in one unified endpoint.

```http
POST /v1/auth/initiate
```

**Request Body:**
```json
{
  "strategy": "email", // "email" | "sms" | "passkey" | "siwe" | "oauth"
  "email": "user@example.com", // for email strategy
  "phone": "+1234567890", // for sms strategy
  "provider": "google" // for oauth (google, apple, discord, etc.)
}
```

**Response:**
```json
{
  "result": {
    "sessionId": "session_123",
    "status": "pending",
    "expiresAt": "2024-01-01T00:00:00Z"
  }
}
```

**Supported OAuth Providers:**
- google, apple, discord, facebook, twitter
- telegram, farcaster, line, coinbase
- twitch, github, steam, and more (15+ providers)

### Complete Authentication

Finalize authentication and receive wallet credentials.

```http
POST /v1/auth/complete
```

**Request Body:**
```json
{
  "sessionId": "session_123",
  "code": "123456" // verification code for email/sms
}
```

**Response:**
```json
{
  "result": {
    "jwt": "eyJ...",
    "wallet": {
      "address": "0x...",
      "type": "smart" // or "eoa"
    }
  }
}
```

### Link Authentication Method

Connect additional authentication methods to existing wallet.

```http
POST /v1/auth/link
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Request Body:**
```json
{
  "strategy": "email",
  "email": "another@example.com"
}
```

### Unlink Authentication Method

Disconnect an authentication method from wallet.

```http
POST /v1/auth/unlink
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Request Body:**
```json
{
  "strategy": "email",
  "email": "old@example.com"
}
```

### Social OAuth Flow

```http
GET /v1/auth/social?provider=google&redirectUri=https://app.com/callback
```

Redirects to OAuth provider, returns to redirectUri with auth code.

## Wallet Endpoints

### Get Current User's Wallet

```http
GET /v1/wallets/me
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Response:**
```json
{
  "result": {
    "address": "0x...",
    "type": "smart",
    "profiles": [
      { "type": "email", "email": "user@example.com" },
      { "type": "google", "email": "user@gmail.com" }
    ]
  }
}
```

### Get Wallet Balance

```http
GET /v1/wallets/{address}/balance?chainId=1
```

**Query Parameters:**
- `chainId` (required): Chain ID to query
- `tokenAddress` (optional): ERC20 token address

**Response:**
```json
{
  "result": {
    "native": {
      "balance": "1000000000000000000",
      "displayValue": "1.0",
      "symbol": "ETH",
      "decimals": 18
    },
    "tokens": [
      {
        "address": "0x...",
        "balance": "1000000",
        "displayValue": "1.0",
        "symbol": "USDC",
        "decimals": 6
      }
    ]
  }
}
```

### Get Wallet Tokens

Get all ERC20 tokens with pricing information.

```http
GET /v1/wallets/{address}/tokens?chainId=1,137,42161
```

**Query Parameters:**
- `chainId`: Comma-separated chain IDs (up to 50)

**Response:**
```json
{
  "result": {
    "tokens": [
      {
        "chainId": 1,
        "address": "0x...",
        "name": "USD Coin",
        "symbol": "USDC",
        "balance": "1000000",
        "displayValue": "1.0",
        "priceUsd": "1.00",
        "valueUsd": "1.00"
      }
    ]
  }
}
```

### Get Wallet NFTs

```http
GET /v1/wallets/{address}/nfts?chainId=1
```

**Response:**
```json
{
  "result": {
    "nfts": [
      {
        "chainId": 1,
        "contractAddress": "0x...",
        "tokenId": "1",
        "tokenType": "ERC721",
        "name": "My NFT",
        "description": "...",
        "image": "ipfs://...",
        "attributes": [...]
      }
    ]
  }
}
```

### Get Wallet Transactions

```http
GET /v1/wallets/{address}/transactions?chainId=1&limit=20
```

**Query Parameters:**
- `chainId`: Chain ID
- `limit`: Number of transactions (default: 20)
- `cursor`: Pagination cursor

**Response:**
```json
{
  "result": {
    "transactions": [
      {
        "hash": "0x...",
        "blockNumber": 12345678,
        "timestamp": "2024-01-01T00:00:00Z",
        "from": "0x...",
        "to": "0x...",
        "value": "1000000000000000000",
        "status": "success"
      }
    ],
    "cursor": "next_page_cursor"
  }
}
```

## Signing Endpoints

### Sign Message

```http
POST /v1/wallets/sign-message
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Request Body:**
```json
{
  "message": "Hello, World!",
  "chainId": 1 // optional
}
```

**Response:**
```json
{
  "result": {
    "signature": "0x..."
  }
}
```

### Sign Typed Data (EIP-712)

```http
POST /v1/wallets/sign-typed-data
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Request Body:**
```json
{
  "domain": {
    "name": "My App",
    "version": "1",
    "chainId": 1,
    "verifyingContract": "0x..."
  },
  "types": {
    "Message": [
      { "name": "content", "type": "string" }
    ]
  },
  "primaryType": "Message",
  "message": {
    "content": "Hello"
  }
}
```

## Transaction Endpoints

### Send Tokens

Batch transfer tokens to multiple recipients (up to 100).

```http
POST /v1/wallets/send
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Request Body:**
```json
{
  "chainId": 1,
  "transfers": [
    {
      "to": "0x...",
      "tokenType": "native", // "native" | "erc20" | "erc721" | "erc1155"
      "amount": "1000000000000000000"
    },
    {
      "to": "0x...",
      "tokenType": "erc20",
      "tokenAddress": "0x...",
      "amount": "1000000"
    },
    {
      "to": "0x...",
      "tokenType": "erc721",
      "tokenAddress": "0x...",
      "tokenId": "1"
    }
  ]
}
```

**Response:**
```json
{
  "result": {
    "transactionHash": "0x...",
    "status": "pending"
  }
}
```

## Server Wallet Endpoints

These endpoints require `x-secret-key` authentication.

### List Server Wallets

```http
GET /v1/wallets/server
```

### Create Server Wallet

```http
POST /v1/wallets/server
```

**Request Body:**
```json
{
  "label": "Treasury Wallet"
}
```

### List User Wallets (Backend)

```http
GET /v1/wallets/user?email=user@example.com
```

### Create User Wallet (Pre-create)

```http
POST /v1/wallets/user
```

**Request Body:**
```json
{
  "email": "newuser@example.com"
}
```

## Session Keys (EIP-7702)

### Create Session Key

```http
POST /v1/wallets/create-session-key
```

**Headers:** Requires `Authorization: Bearer <jwt>`

**Request Body:**
```json
{
  "chainId": 1,
  "permissions": {
    "approvedTargets": ["0x..."],
    "nativeTokenLimitPerTransaction": "1000000000000000000",
    "permissionStartTimestamp": 0,
    "permissionEndTimestamp": 9999999999
  }
}
```

## Error Responses

All endpoints return consistent error format:

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Detailed error message",
    "details": {}
  }
}
```

**Common Error Codes:**
- `UNAUTHORIZED`: Missing or invalid authentication
- `INVALID_REQUEST`: Malformed request body
- `NOT_FOUND`: Resource not found
- `RATE_LIMITED`: Too many requests
- `INTERNAL_ERROR`: Server error

## Rate Limits

- Free tier: 100 requests/minute
- Growth tier: 1000 requests/minute
- Enterprise: Custom limits

## Pagination

Paginated endpoints return:
```json
{
  "result": {
    "data": [...],
    "cursor": "next_page_cursor",
    "hasMore": true
  }
}
```

Pass `cursor` as query parameter for next page.
