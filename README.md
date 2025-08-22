# VaultFi - Decentralized Collateralized Lending Protocol

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Clarity](https://img.shields.io/badge/Clarity-v3-blue.svg)](https://clarity-lang.org/)
[![Stacks](https://img.shields.io/badge/Stacks-2.0-purple.svg)](https://stacks.org/)

## Overview

VaultFi is an advanced decentralized finance (DeFi) lending platform built on the Stacks blockchain that enables secure Bitcoin collateralization with dynamic risk management and automated liquidation mechanisms. The protocol provides a robust infrastructure for collateral-backed lending, allowing users to leverage their Bitcoin holdings to access instant liquidity while maintaining exposure to their digital assets.

## Key Features

- **🔐 Bitcoin Collateralization**: Secure lending backed by Bitcoin collateral
- **📊 Dynamic Risk Management**: Real-time collateral monitoring and risk assessment
- **🤖 Automated Liquidation**: Smart liquidation protection to ensure market stability
- **⚡ Instant Liquidity**: Quick access to funds without selling crypto assets
- **🏛️ Enterprise-Grade Security**: Built with institutional security standards
- **📈 Scalable Architecture**: Optimized for high-volume transactions

## Architecture

### Core Components

1. **Collateral Management**: Secure deposit and management of Bitcoin collateral
2. **Loan Engine**: Automated loan issuance with intelligent risk assessment
3. **Interest Calculation**: Compound interest calculations based on block height
4. **Liquidation System**: Automated liquidation triggers and execution
5. **Oracle Integration**: Real-time price feeds for accurate collateral valuation
6. **Governance Module**: Administrative controls for protocol parameters

### Risk Management

- **Minimum Collateral Ratio**: 150% (configurable)
- **Liquidation Threshold**: 120% (configurable)
- **Interest Rate**: 5% annual (block-based calculation)
- **Platform Fee**: 1% (configurable)

## Smart Contract Functions

### Core Operations

#### `initialize-platform`

Initializes the VaultFi lending platform (owner-only).

#### `deposit-collateral (amount: uint)`

Deposits Bitcoin collateral into the vault.

#### `request-loan (collateral: uint, loan-amount: uint)`

Requests a collateralized loan with automatic risk assessment.

#### `repay-loan (loan-id: uint, amount: uint)`

Repays a loan with interest and reclaims collateral.

### Administration

#### `update-collateral-ratio (new-ratio: uint)`

Updates the minimum collateral ratio for risk management.

#### `update-liquidation-threshold (new-threshold: uint)`

Adjusts the liquidation threshold for market conditions.

#### `update-price-feed (asset: string-ascii, new-price: uint)`

Updates oracle price feeds with validation.

### Read-Only Functions

#### `get-loan-details (loan-id: uint)`

Retrieves detailed information about a specific loan.

#### `get-user-loans (user: principal)`

Returns a user's active loan portfolio.

#### `get-platform-stats`

Provides platform statistics and health metrics.

#### `get-valid-assets`

Lists supported collateral assets.

## Error Codes

| Code | Description |
|------|-------------|
| u100 | Not authorized |
| u101 | Insufficient collateral |
| u102 | Below minimum amount |
| u103 | Invalid amount |
| u104 | Already initialized |
| u105 | Not initialized |
| u106 | Invalid liquidation |
| u107 | Loan not found |
| u108 | Loan not active |
| u109 | Invalid loan ID |
| u110 | Invalid price |
| u111 | Invalid asset |

## Installation & Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/yetunde-adebayo/VaultFi.git
   cd VaultFi
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify Clarinet installation**

   ```bash
   clarinet --version
   ```

## Development

### Project Structure

```text
VaultFi/
├── contracts/
│   └── VaultFi.clar          # Main lending protocol contract
├── tests/
│   └── VaultFi.test.ts       # Comprehensive test suite
├── settings/
│   ├── Devnet.toml           # Development network configuration
│   ├── Testnet.toml          # Testnet configuration
│   └── Mainnet.toml          # Mainnet configuration
├── Clarinet.toml             # Project configuration
├── package.json              # Node.js dependencies
├── tsconfig.json             # TypeScript configuration
└── vitest.config.js          # Testing configuration
```

### Testing

Run the comprehensive test suite:

```bash
# Run all tests
npm test

# Run tests with coverage and cost analysis
npm run test:report

# Watch mode for development
npm run test:watch
```

### Contract Verification

Check contract syntax and analyze potential issues:

```bash
# Check contract syntax
clarinet check

# Format contract code
clarinet fmt --in-place
```

### Deployment

Deploy to different networks:

```bash
# Deploy to devnet
clarinet deploy --devnet

# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet (production)
clarinet deploy --mainnet
```

## Usage Examples

### Basic Lending Flow

1. **Initialize the platform** (admin only):

   ```clarity
   (contract-call? .VaultFi initialize-platform)
   ```

2. **Deposit collateral**:

   ```clarity
   (contract-call? .VaultFi deposit-collateral u1000000) ;; 1 BTC in satoshis
   ```

3. **Request a loan**:

   ```clarity
   (contract-call? .VaultFi request-loan u1000000 u50000) ;; 1 BTC collateral, 50k STX loan
   ```

4. **Repay the loan**:

   ```clarity
   (contract-call? .VaultFi repay-loan u1 u52500) ;; Loan ID 1, amount with interest
   ```

### Administrative Operations

1. **Update collateral ratio**:

   ```clarity
   (contract-call? .VaultFi update-collateral-ratio u175) ;; 175% minimum ratio
   ```

2. **Update price feed**:

   ```clarity
   (contract-call? .VaultFi update-price-feed "BTC" u50000000000) ;; $50k per BTC
   ```

## Security Considerations

### Security Practices

- **Access Control**: Owner-only functions for critical operations
- **Input Validation**: Comprehensive validation of all user inputs
- **Overflow Protection**: Safe arithmetic operations
- **State Management**: Consistent state updates across all operations

### Risk Controls

- **Collateralization**: Over-collateralized loans to protect against market volatility
- **Liquidation Mechanism**: Automated liquidation to maintain protocol solvency
- **Price Oracle**: Real-time price feeds for accurate collateral valuation
- **Interest Calculation**: Block-based interest to ensure fair pricing

## Contributing

We welcome contributions to VaultFi! Please follow these guidelines:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/new-feature`
3. **Write tests** for your changes
4. **Ensure all tests pass**: `npm test`
5. **Follow Clarity best practices**
6. **Submit a pull request**

### Development Guidelines

- Follow [Clarity coding standards](https://book.clarity-lang.org/)
- Write comprehensive tests for all new features
- Document all public functions
- Use meaningful variable and function names
- Add appropriate error handling

## Roadmap

### Phase 1: Core Protocol ✅

- [x] Basic lending functionality
- [x] Collateral management
- [x] Interest calculation
- [x] Liquidation mechanism

### Phase 2: Enhanced Features 🚧

- [ ] Multi-asset collateral support
- [ ] Flash loans
- [ ] Governance token integration
- [ ] Advanced liquidation strategies

### Phase 3: Ecosystem Integration 📋

- [ ] DEX integration for automated liquidations
- [ ] Cross-chain collateral support
- [ ] Institutional features
- [ ] Mobile application

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Stacks Foundation** for the robust blockchain infrastructure
- **Clarity Language** for secure smart contract development
- **Bitcoin** for providing the world's most secure collateral asset
