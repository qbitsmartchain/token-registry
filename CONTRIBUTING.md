# Contributing to the QBit Token Registry

Thank you for contributing to the QBit Token Registry! This guide covers how to submit a token or project listing.

## Quick Start

1. Fork this repository
2. Create `tokens/<your-address>/info.json` and `tokens/<your-address>/logo.png`
3. Submit a pull request

## Requirements

### info.json

- Must pass JSON Schema validation against `schema/token-info.schema.json`
- `address` must be lowercase with `0x` prefix (42 characters total)
- `symbol` must be uppercase alphanumeric, max 12 characters
- `type` must be one of: `QRC-20`, `QRC-721`, `QRC-1155`, `native`, `project`
- `chain_id` must be a valid QBit chain ID (0 for native chain)
- See the [template](tokens/.example/info.json) for a complete example

### logo.png

- Format: PNG
- Dimensions: 256x256 pixels
- File size: under 100 KB
- Transparent background preferred
- No text overlays (the logo should be recognizable at 32x32)

### Folder naming

- Token folders: `tokens/0x<40 lowercase hex chars>/`
- Project folders: `projects/<project-name>/` (lowercase, hyphens for spaces)

## Review Process

1. CI automatically validates your `info.json` against the schema and checks logo requirements
2. A maintainer reviews the listing for accuracy and appropriateness
3. Once approved and merged, the listing is live immediately via GitHub raw URLs

## Updating a Listing

Submit a PR modifying your existing `info.json` or `logo.png`. The same review process applies.

## Removing a Listing

If you are the verified owner of a listed token and wish to remove it, open an issue with proof of ownership (e.g., a signed message from the contract deployer address).

## Reporting Scams

If you believe a listed token is a scam or rug pull, open an issue with evidence. Confirmed scams will be removed and the address added to a blocklist.
