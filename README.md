# ERC-20 + Vesting Deploy Wizard 🧙

A no-code platform for creating, configuring, and deploying ERC-20 tokens with built-in linear vesting schedules on Ethereum testnets.

## ✨ Features

- **Token Creation Wizard** — Configure name, symbol, supply, decimals
- **Vesting Schedules** — Linear vesting with optional cliff periods
- **Factory Pattern** — Gas-efficient deployment via smart contract factory
- **Auto Verification** — Automatic Etherscan contract verification
- **Dashboard** — Track deployments, contract addresses, and vesting details
- **Claim Interface** — Recipients connect wallet and claim vested tokens
- **CSV Import** — Bulk upload recipients via CSV
- **PDF Export** — Export deployment summaries
- **Dark Mode** — Premium glassmorphism UI

## 🧱 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js, React, Tailwind CSS, Framer Motion |
| Web3 | ethers.js, MetaMask |
| Smart Contracts | Solidity 0.8.24, OpenZeppelin v5 |
| Development | Hardhat, Chai |
| Network | Ethereum Sepolia Testnet |

## 🚀 Quick Start

### Prerequisites
- Node.js >= 18
- MetaMask browser extension
- Sepolia ETH (from a [faucet](https://sepoliafaucet.com))

### Installation

```bash
npm install
```

### Smart Contract Development

```bash
# Compile contracts
npx hardhat compile

# Run tests
npx hardhat test

# Deploy to Sepolia
cp .env.example .env
# Fill in PRIVATE_KEY, SEPOLIA_RPC_URL, ETHERSCAN_API_KEY
npx hardhat run scripts/deploy.js --network sepolia
```

### Frontend Development

```bash
# Add factory address to .env
# NEXT_PUBLIC_FACTORY_ADDRESS=0x...

npm run dev
# Open http://localhost:3000
```

## 📁 Project Structure

```
├── contracts/
│   ├── WizardERC20.sol      # ERC-20 token (OpenZeppelin)
│   ├── LinearVesting.sol     # Linear vesting with cliff
│   └── TokenFactory.sol      # Factory deploying token + vesting
├── scripts/
│   └── deploy.js             # Hardhat deployment + verification
├── test/
│   └── VestingWizard.test.js # Comprehensive test suite
├── src/
│   ├── components/Layout.jsx # App shell with nav + wallet
│   ├── context/Web3Context.jsx # MetaMask provider
│   ├── lib/contracts.js      # ABIs and constants
│   ├── pages/
│   │   ├── index.jsx         # Landing page
│   │   ├── wizard.jsx        # 4-step deployment wizard
│   │   ├── dashboard.jsx     # Deployment tracker
│   │   └── claim.jsx         # Token claim interface
│   └── styles/globals.css    # Tailwind + custom styles
```

## 🔒 Security

- OpenZeppelin ERC20 standard
- ReentrancyGuard on claim function
- SafeERC20 for token transfers
- Solidity 0.8.24 (built-in overflow protection)
- Ownable access control
- Input validation on all contract functions

## 📋 Environment Variables

```
NEXT_PUBLIC_FACTORY_ADDRESS=   # Deployed factory address
NEXT_PUBLIC_SEPOLIA_RPC_URL=   # Sepolia RPC endpoint
NEXT_PUBLIC_ETHERSCAN_API_KEY= # For verification links
PRIVATE_KEY=                   # Deployer private key
SEPOLIA_RPC_URL=               # Hardhat network config
ETHERSCAN_API_KEY=             # Contract verification
```


