# BiometricDerivs

Tokenized biometric authentication derivatives enabling on-chain exposure to identity verification and cryptographic security advancement metrics.

## Overview

BiometricDerivs is a decentralized derivatives platform built on the Stacks blockchain using Clarity smart contracts. The protocol enables users to create, trade, and settle derivative contracts based on biometric security metrics, providing financial exposure to advancements in identity verification and cryptographic security technologies.

## Features

### Core Capabilities

- **BIOD Token**: SIP-010 compliant fungible token serving as the platform's native currency
- **Biometric Metric Tracking**: On-chain tracking of various biometric security metrics including:
  - Fingerprint recognition accuracy
  - Facial recognition performance
  - Iris scanning reliability
  - Voice authentication metrics
  - Behavioral biometrics
  - Cryptographic strength indicators
- **Derivative Contracts**: Create call or put options on biometric metric performance
- **Position Management**: Buy, hold, and settle derivative positions
- **Staking System**: Stake BIOD tokens for governance participation and rewards
- **Oracle Integration**: Authorized oracles provide real-time metric updates

### Key Functionalities

- Collateralized derivative creation with configurable parameters
- Automated settlement based on metric values at expiry
- Protocol fee collection (0.5% on collateral)
- Emergency pause functionality for security
- Comprehensive position and payout calculations

## Technical Specifications

| Parameter | Value |
|-----------|-------|
| Blockchain | Stacks |
| Language | Clarity |
| Token Name | BiometricDerivs |
| Token Symbol | BIOD |
| Decimals | 6 |
| Initial Supply | 1,000,000 BIOD |
| Minimum Stake | 1 BIOD |
| Protocol Fee | 0.5% (50 basis points) |
| Max Duration | 52,560 blocks (~1 year) |
| Multiplier Range | 1x - 10x (100-1000) |

### Supported Metric Types

| Type ID | Metric Category |
|---------|-----------------|
| 1 | Fingerprint Recognition |
| 2 | Facial Recognition |
| 3 | Iris Scanning |
| 4 | Voice Authentication |
| 5 | Behavioral Biometrics |
| 6 | Cryptographic Strength |

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v1.0.0 or higher
- [Stacks CLI](https://docs.stacks.co/references/stacks-cli) (optional)
- Node.js v16+ (for testing)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/your-org/BiometricDerivs.git
cd BiometricDerivs
```

2. Navigate to the contract directory:
```bash
cd BiometricDerivs_contract
```

3. Install dependencies and check the contract:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

## Usage Examples

### Minting Initial Token Supply

The contract owner must mint the initial supply before any operations:

```clarity
(contract-call? .BiometricDerivs mint-initial-supply)
```

### Registering a Biometric Metric

Only the contract owner can register new metrics:

```clarity
(contract-call? .BiometricDerivs register-metric
  u1                                    ;; metric-type: fingerprint
  "fingerprint-accuracy-global"         ;; name
  u"Global fingerprint recognition accuracy rate across major providers"  ;; description
  u950000                               ;; initial-value (95% scaled by 10000)
  0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef  ;; oracle-feed-id
)
```

### Creating a Derivative Contract

Create a call option betting on metric increase:

```clarity
(contract-call? .BiometricDerivs create-derivative
  u1          ;; metric-id
  u960000     ;; strike-value (96%)
  true        ;; is-call (betting on increase)
  u10000000   ;; collateral-amount (10 BIOD)
  u100000     ;; premium-per-token (0.1 BIOD)
  u100        ;; total-supply (100 tokens)
  u4320       ;; duration-blocks (~30 days)
  u200        ;; multiplier (2x payout)
)
```

### Buying Derivative Tokens

Take a position in an existing derivative:

```clarity
(contract-call? .BiometricDerivs buy-derivative-tokens
  u1          ;; derivative-id
  u10         ;; token-amount
)
```

### Settling and Claiming Payouts

After expiry, anyone can trigger settlement:

```clarity
;; Settle the derivative
(contract-call? .BiometricDerivs settle-derivative u1)

;; Claim payout (called by position holder)
(contract-call? .BiometricDerivs claim-payout u1)
```

### Staking Tokens

Stake BIOD tokens for governance:

```clarity
;; Stake tokens
(contract-call? .BiometricDerivs stake-tokens u5000000)  ;; 5 BIOD

;; Unstake tokens
(contract-call? .BiometricDerivs unstake-tokens u2000000)  ;; 2 BIOD
```

## Contract Functions Documentation

### Token Operations

| Function | Access | Description |
|----------|--------|-------------|
| `transfer` | Public | Transfer BIOD tokens between accounts |
| `mint-initial-supply` | Owner | One-time minting of initial token supply |

### Metric Management

| Function | Access | Description |
|----------|--------|-------------|
| `register-metric` | Owner | Register a new biometric metric for tracking |
| `update-metric-value` | Oracle | Update the current value of a metric |
| `deactivate-metric` | Owner | Deactivate a metric (prevents new derivatives) |

### Derivative Operations

| Function | Access | Description |
|----------|--------|-------------|
| `create-derivative` | Public | Create a new derivative contract with collateral |
| `buy-derivative-tokens` | Public | Purchase tokens in an active derivative |
| `settle-derivative` | Public | Settle an expired derivative with current metric value |
| `claim-payout` | Public | Claim payout for a settled derivative position |

### Staking

| Function | Access | Description |
|----------|--------|-------------|
| `stake-tokens` | Public | Stake BIOD tokens |
| `unstake-tokens` | Public | Withdraw staked BIOD tokens |

### Administration

| Function | Access | Description |
|----------|--------|-------------|
| `set-oracle-authorization` | Owner | Authorize or revoke oracle permissions |
| `set-paused` | Owner | Pause or unpause the contract |
| `withdraw-protocol-fees` | Owner | Withdraw accumulated protocol fees |

### Read-Only Functions

| Function | Description |
|----------|-------------|
| `get-name` | Returns token name |
| `get-symbol` | Returns token symbol |
| `get-decimals` | Returns token decimals |
| `get-balance` | Returns BIOD balance for an account |
| `get-total-supply` | Returns total BIOD supply |
| `get-token-uri` | Returns token metadata URI |
| `get-metric` | Returns metric details by ID |
| `get-derivative` | Returns derivative contract details |
| `get-position` | Returns position details for holder |
| `get-staking-balance` | Returns staking balance for account |
| `get-protocol-stats` | Returns protocol statistics |
| `is-contract-paused` | Returns pause status |
| `get-next-metric-id` | Returns next available metric ID |
| `get-next-derivative-id` | Returns next available derivative ID |
| `calculate-potential-payout` | Calculates potential payout for a position |
| `is-derivative-expired` | Checks if derivative has expired |
| `is-oracle-authorized` | Checks oracle authorization status |

## Deployment Guide

### Local Development

1. Start the Clarinet console:
```bash
clarinet console
```

2. Deploy and interact with the contract in the REPL environment.

### Testnet Deployment

1. Configure your Stacks testnet wallet in `Clarinet.toml`:
```toml
[network]
name = "testnet"
deployment_fee_rate = 10
```

2. Deploy to testnet:
```bash
clarinet deploy --testnet
```

3. Verify deployment on the [Stacks Explorer](https://explorer.stacks.co/?chain=testnet).

### Mainnet Deployment

1. Ensure thorough testing on testnet
2. Update network configuration for mainnet
3. Deploy with appropriate fee settings:
```bash
clarinet deploy --mainnet
```

4. Post-deployment steps:
   - Call `mint-initial-supply` to initialize token supply
   - Set up authorized oracles using `set-oracle-authorization`
   - Register initial biometric metrics

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u1001 | ERR-NOT-AUTHORIZED | Caller lacks required permissions |
| u1002 | ERR-INVALID-AMOUNT | Invalid amount specified |
| u1003 | ERR-INSUFFICIENT-BALANCE | Insufficient token balance |
| u1004 | ERR-METRIC-NOT-FOUND | Metric ID does not exist |
| u1005 | ERR-DERIVATIVE-NOT-FOUND | Derivative ID does not exist |
| u1006 | ERR-POSITION-NOT-FOUND | Position does not exist |
| u1007 | ERR-DERIVATIVE-EXPIRED | Derivative has expired |
| u1008 | ERR-INVALID-METRIC-VALUE | Invalid metric value provided |
| u1009 | ERR-ORACLE-NOT-SET | Oracle not configured |
| u1010 | ERR-ALREADY-SETTLED | Derivative already settled |
| u1011 | ERR-NOT-EXPIRED | Derivative not yet expired |
| u1012 | ERR-MIN-STAKE-NOT-MET | Below minimum stake requirement |
| u1013 | ERR-INVALID-DURATION | Duration exceeds maximum |
| u1014 | ERR-PAUSED | Contract is paused |
| u1015 | ERR-INVALID-MULTIPLIER | Multiplier outside valid range |

## Security Notes

### Access Control

- **Contract Owner**: Has exclusive access to administrative functions including metric registration, oracle authorization, and fee withdrawal
- **Authorized Oracles**: Can only update metric values; must be explicitly authorized by the owner
- **General Users**: Can create derivatives, buy positions, stake tokens, and claim payouts

### Risk Considerations

1. **Oracle Dependency**: The protocol relies on authorized oracles for accurate metric data. Oracle manipulation could affect derivative settlements.

2. **Collateral Risk**: Derivative creators must provide sufficient collateral. Payouts are capped at the collateral amount.

3. **Smart Contract Risk**: As with all smart contracts, there is inherent risk in the code execution. Users should review the contract and understand the mechanisms.

4. **Market Risk**: Derivative positions can result in total loss of premium if the metric moves against the position.

### Security Features

- Emergency pause functionality allows the owner to halt operations if vulnerabilities are discovered
- Minimum stake requirements prevent dust attacks
- Collateral requirements ensure derivative solvency
- Block-based expiry prevents timestamp manipulation

### Audit Status

This contract should undergo a professional security audit before mainnet deployment. Users should verify audit status before interacting with deployed contracts.

## License

This project is open source. See the LICENSE file for details.

## Contributing

Contributions are welcome. Please submit issues and pull requests to the project repository.

## Resources

- [Stacks Documentation](https://docs.stacks.co/)
- [Clarity Language Reference](https://docs.stacks.co/clarity/language-overview)
- [Clarinet Documentation](https://github.com/hirosystems/clarinet)
