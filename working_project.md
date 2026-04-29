# 🧙 How This Project Works (Vesting Wizard)

This document explains the step-by-step workflow for using the **ERC-20 + Vesting Deploy Wizard**.

## 1. 🦊 Login / Connecting Wallet
The application uses **MetaMask** for authentication and transactions. There are no traditional usernames or passwords.
- Ensure you have the [MetaMask browser extension](https://metamask.io/) installed.
- Click the **"Connect Wallet"** button in the top right corner of the application.
- MetaMask will prompt you to connect your account.
- The app requires the **Sepolia Testnet**. If your MetaMask is on a different network, the app will ask you to "Switch to Sepolia".

## 2. 🪙 How to Create a Token
Navigate to the **Create Token** (Wizard) page from the top navigation bar. The token creation process is broken down into easy steps:

### Step 1: Token Configuration
- **Token Name**: The full name of your token (e.g., *My Game Token*).
- **Symbol**: The ticker symbol for your token (e.g., *MGT*).
- **Total Supply**: The total number of tokens to mint (e.g., *1,000,000*).
- **Decimals**: Usually 18 (the Ethereum standard).
- **Owner Address**: Defaults to your connected wallet, but you can set another address to own the token if needed.

### Step 2: Vesting Setup
Here you set up how the tokens will be locked and gradually distributed over time to your recipients.
- **Start Date**: When the vesting schedule officially begins.
- **Cliff (days)**: The initial period where NO tokens are released (e.g., a 180-day cliff).
- **Vesting Duration (days)**: The total time it takes for all tokens to be released linearly.
- **Recipients**: Add the wallet addresses and the specific amount of tokens allocated to each person/entity. You can manually click **"+ Add"** or click **"📄 Import CSV"** to bulk-add a list of addresses.

## 3. 🚀 How to Deploy
Once your configuration is complete:

### Step 3: Review
- Double-check your Token Details, Vesting Schedule, and the Recipient List to ensure all allocations are correct.

### Step 4: Deploy
- Click the **"🚀 Deploy to Sepolia"** button.
- **Transaction 1**: MetaMask will pop up asking you to confirm the deployment. This creates your ERC-20 Token and Vesting smart contracts on the blockchain.
- **Transaction 2**: A second MetaMask prompt will ask you to confirm a transfer of the allocated tokens from your wallet into the secure Vesting contract.
- Once the transactions are confirmed on the blockchain, you will see a **🎉 Deployment Successful!** screen with your new Token Address, Vesting Contract Address, and Etherscan verification links.

## 4. 📊 Managing & Claiming
- **Dashboard**: As the creator, you can visit the Dashboard to see a history of all tokens and vesting contracts you have deployed.
- **Claim**: Recipients can visit the Claim page, connect their MetaMask wallet, and withdraw their vested tokens as they become available over time.
