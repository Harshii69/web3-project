# 🚀 How to Run the Project in VS Code (From Scratch)

## ✅ Prerequisites — Install These First

| Tool | Download Link | Check Installation |
|------|--------------|-------------------|
| Node.js (v18+) | https://nodejs.org | `node -v` |
| Git | https://git-scm.com | `git --version` |
| VS Code | https://code.visualstudio.com | — |
| MetaMask Extension | https://metamask.io/download | (browser) |

---

## 🗂️ Step 1 — Open the Project in VS Code

1. Open **VS Code**
2. Click **File → Open Folder**
3. Select the folder: `D:\webnew`
4. VS Code will open the project

---

## 💻 Step 2 — Open the Terminal in VS Code

Press `` Ctrl + ` `` (backtick) **or** go to:
> **Terminal → New Terminal**

This opens a terminal at the bottom of VS Code.

---

## 📦 Step 3 — Install Dependencies

In the VS Code terminal, type:

```bash
npm install
```

Wait for it to finish. You'll see:
```
added 687 packages in 1m
```

---

## 🔨 Step 4 — Compile Smart Contracts

```bash
npx hardhat compile
```

Expected output:
```
Compiled 17 Solidity files successfully
```

---

## 🧪 Step 5 — Run Smart Contract Tests

```bash
npx hardhat test
```

Expected output:
```
20 passing
```

---

## ⚙️ Step 6 — Set Up Environment Variables

1. Open the file `.env.local` in VS Code
2. Fill in your details:

```env
NEXT_PUBLIC_FACTORY_ADDRESS=    ← Leave empty for now (fill after Step 8)
NEXT_PUBLIC_SEPOLIA_RPC_URL=https://rpc.sepolia.org
NEXT_PUBLIC_ETHERSCAN_API_KEY=  ← Get from https://etherscan.io/myapikey

PRIVATE_KEY=                    ← Your MetaMask wallet private key
SEPOLIA_RPC_URL=https://rpc.sepolia.org
ETHERSCAN_API_KEY=              ← Same as above
```

> ⚠️ **NEVER share your PRIVATE_KEY with anyone!**

---

## 🌐 Step 7 — Get Free Sepolia ETH (Testnet)

1. Open MetaMask and switch to **Sepolia Testnet**
2. Copy your wallet address
3. Visit https://sepoliafaucet.com
4. Paste your address and request ETH
5. Wait 1-2 minutes

---

## 🚀 Step 8 — Deploy Smart Contracts to Sepolia

In the VS Code terminal:

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

You'll see output like:
```
✅ TokenFactory deployed to: 0xAbCd1234...
✅ Contract verified on Etherscan!

📋 Add this to your .env file:
NEXT_PUBLIC_FACTORY_ADDRESS=0xAbCd1234...
```

**Copy that address** and paste it into `.env.local`:
```env
NEXT_PUBLIC_FACTORY_ADDRESS=0xAbCd1234...
```

---

## 🖥️ Step 9 — Start the Frontend

```bash
npm run dev
```

You'll see:
```
▲ Next.js 14.2.35
- Local: http://localhost:3000
✓ Ready in 1480ms
```

---

## 🌍 Step 10 — Open in Browser

Open your browser and go to:
```
http://localhost:3000
```

---

## 🎮 Using the App

| Page | URL | Description |
|------|-----|-------------|
| Home | `http://localhost:3000` | Landing page |
| Create Token | `http://localhost:3000/wizard` | Deploy a new token |
| Dashboard | `http://localhost:3000/dashboard` | View all deployments |
| Claim Tokens | `http://localhost:3000/claim` | Claim vested tokens |

---

## 🔄 Daily Workflow (After First Setup)

Every time you want to work on the project:

1. Open VS Code → Open Folder → `D:\webnew`
2. Open terminal: `` Ctrl + ` ``
3. Start the app:
   ```bash
   npm run dev
   ```
4. Open browser: `http://localhost:3000`
5. To stop the server: press `Ctrl + C` in the terminal

---

## ❓ Common Errors & Fixes

| Error | Fix |
|-------|-----|
| `npm: cannot be loaded, scripts disabled` | Run `cmd /c "npm install"` instead |
| `MetaMask not found` | Install MetaMask browser extension |
| `wrong network` | Click "Switch to Sepolia" in the app |
| `insufficient funds` | Get Sepolia ETH from the faucet |
| `NEXT_PUBLIC_FACTORY_ADDRESS not set` | Deploy contracts first (Step 8) |
| Port 3000 already in use | Run `npm run dev -- -p 3001` |

---

## 🧰 Useful VS Code Shortcuts

| Shortcut | Action |
|----------|--------|
| `` Ctrl + ` `` | Open/close terminal |
| `Ctrl + Shift + P` | Command palette |
| `Ctrl + P` | Quick open file |
| `Ctrl + B` | Toggle sidebar |
| `Ctrl + S` | Save file |

---

## 📋 Quick Commands Reference

```bash
npm install                                          # Install packages
npx hardhat compile                                  # Compile contracts
npx hardhat test                                     # Run tests
npx hardhat run scripts/deploy.js --network sepolia  # Deploy to Sepolia
npm run dev                                          # Start frontend
npm run build                                        # Build for production
```
