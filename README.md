# QBit Token Registry

The official metadata registry for tokens, contracts, and projects on QBit SmartChain.

Wallets, explorers, and dApps use this registry to display logos, names, descriptions, and other metadata for on-chain assets. The registry is community-maintained — anyone can submit a listing via pull request.

## How to List Your Token

### 1. Fork this repository

### 2. Create a folder for your token

```
tokens/<your-contract-address>/
├── info.json     # Token metadata (required)
└── logo.png      # Token logo (required)
```

The contract address must be **lowercase** with the `0x` prefix (e.g., `tokens/0x1a2b3c...def/`).

### 3. Fill in `info.json`

Use the [token template](tokens/.example/info.json) as a starting point:

```json
{
  "name": "My Token",
  "symbol": "MTK",
  "decimals": 18,
  "type": "QRC-20",
  "address": "0x1a2b3c4d5e6f...",
  "chain_id": 0,
  "description": "A brief description of what this token does.",
  "website": "https://mytoken.xyz",
  "logo": "logo.png",
  "social": {
    "twitter": "https://twitter.com/mytoken",
    "discord": "",
    "telegram": "",
    "github": ""
  },
  "tags": ["defi", "utility"]
}
```

All fields are documented in the [schema](schema/token-info.schema.json).

### 4. Add your logo

Requirements:
- **Format:** PNG (transparent background preferred)
- **Size:** 256x256 pixels
- **File size:** Under 100 KB
- **File name:** `logo.png`

### 5. Submit a pull request

Title format: `Add <TOKEN_SYMBOL> (<contract address>)`

The CI will automatically validate your `info.json` against the schema and check your logo dimensions.

---

## How to List a Project (DEX, Lending Protocol, etc.)

For non-token projects (DEXes, lending protocols, NFT marketplaces, etc.):

```
projects/<project-name>/
├── info.json     # Project metadata
└── logo.png      # Project logo
```

Use the [project template](projects/.example/info.json).

---

## Directory Structure

```
token-registry/
├── schema/
│   └── token-info.schema.json     # JSON Schema for CI validation
├── tokens/
│   ├── .example/                  # Template (do not modify)
│   │   ├── info.json
│   │   └── logo.png
│   └── 0x1234...abcd/             # Real token listing
│       ├── info.json
│       └── logo.png
├── projects/
│   ├── .example/                  # Template (do not modify)
│   │   └── info.json
│   └── my-dex/                    # Real project listing
│       ├── info.json
│       └── logo.png
└── .github/
    └── workflows/
        └── validate.yml           # CI: schema validation + image checks
```

---

## For Wallet & Explorer Developers

### Fetching Token Metadata

Token metadata can be fetched directly from GitHub's raw content CDN:

```
https://raw.githubusercontent.com/Qbitsmartchain/token-registry/main/tokens/<address>/info.json
https://raw.githubusercontent.com/Qbitsmartchain/token-registry/main/tokens/<address>/logo.png
```

Example:
```bash
curl -s https://raw.githubusercontent.com/Qbitsmartchain/token-registry/main/tokens/0x1234...abcd/info.json | jq .
```

### Listing All Tokens

Clone the repo or fetch the directory listing via the GitHub API:

```bash
gh api repos/Qbitsmartchain/token-registry/contents/tokens --jq '.[].name'
```

### Caching

For production use, mirror the registry to a CDN (e.g., Cloudflare R2, AWS S3) with a cron job that syncs on every push via GitHub Actions.

---

## Schema

All `info.json` files are validated against [`schema/token-info.schema.json`](schema/token-info.schema.json) in CI.

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Full token/project name (max 64 characters) |
| `symbol` | string | Ticker symbol (max 12 characters, uppercase) |
| `address` | string | Contract address (0x-prefixed, lowercase, 42 characters) |
| `chain_id` | integer | QBit chain ID (0 = native, >0 = QChain) |
| `type` | string | Token standard: `QRC-20`, `QRC-721`, `QRC-1155`, or `native` |
| `logo` | string | Logo filename (must be `logo.png`) |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `decimals` | integer | Token decimals (default: 18) |
| `description` | string | Brief description (max 256 characters) |
| `website` | string | Project website URL |
| `social` | object | Social links (twitter, discord, telegram, github) |
| `tags` | array | Categorization tags (e.g., `defi`, `gaming`, `nft`, `stablecoin`) |
| `total_supply` | string | Total supply as a decimal string |
| `audit` | string | URL to audit report |
| `coingecko_id` | string | CoinGecko listing ID (for price data) |

---

## Review Criteria

Pull requests are reviewed against these criteria:

1. **Contract is deployed** — the address must exist on QBit mainnet or testnet
2. **Logo is appropriate** — no offensive content, correct dimensions
3. **Info is accurate** — name and symbol match on-chain data, website is live
4. **No duplicates** — one listing per contract address
5. **No scams** — listings for known scam/rug-pull tokens will be rejected and the address added to a blocklist

---

## License

This repository and all contributed metadata are licensed under [CC0 1.0 Universal](LICENSE) — public domain dedication.

Logo images remain the property of their respective projects and are included here under fair use for identification purposes. If you are the owner of a logo and wish it removed, open an issue.
