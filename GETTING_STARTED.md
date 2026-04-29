# ▶️ Getting Started — Run This Project in VS Code

---

## 🔧 PART 1 — One-Time Setup (Do This Only Once)

---

### Step 1 — Install Required Software

Download and install all of these:

```
1. Node.js     → https://nodejs.org            (choose LTS version)
2. VS Code     → https://code.visualstudio.com
3. Git         → https://git-scm.com
4. MetaMask    → https://metamask.io/download  (browser extension)
```

After installing Node.js, open **Command Prompt** and verify:
```
node -v
npm -v
```
Both should show version numbers.

---

### Step 2 — Open Project in VS Code

```
1. Open VS Code
2. Click: File → Open Folder
3. Navigate to: D:\webnew
4. Click "Select Folder"
```

---

### Step 3 — Open Terminal Inside VS Code

```
Press:  Ctrl + `  (the backtick key, top-left of keyboard)
```

A terminal panel opens at the bottom of VS Code.

---

### Step 4 — Install Project Packages

In the terminal, type this and press Enter:

```bash
cmd /c "npm install"
```

⏳ Wait 1–2 minutes. You will see:
```
added 687 packages in 1m
```

---

### Step 5 — Compile Smart Contracts

```bash
cmd /c "npx hardhat compile"
```

✅ You should see:
```
Compiled 17 Solidity files successfully
```

---

### Step 6 — Set Up Your Environment File

In VS Code, open the file: **`.env.local`** (it's in the `D:\webnew` folder)

Fill it in like this:

```
NEXT_PUBLIC_FACTORY_ADDRESS=        ← fill in AFTER Step 9 below
NEXT_PUBLIC_SEPOLIA_RPC_URL=https://rpc.sepolia.org
NEXT_PUBLIC_ETHERSCAN_API_KEY=      ← from https://etherscan.io/myapikey

PRIVATE_KEY=                        ← your MetaMask wallet private key
SEPOLIA_RPC_URL=https://rpc.sepolia.org
ETHERSCAN_API_KEY=                  ← same as above
```

> ⚠️  Keep your PRIVATE_KEY secret. Never share it with anyone.

---

### Step 7 — Get Free Test ETH (Sepolia)

```
1. Open MetaMask in your browser
2. Switch network to "Sepolia Testnet"
3. Copy your wallet address
4. Go to: https://sepoliafaucet.com
5. Paste your address → click "Send Me ETH"
6. Wait 2 minutes
```

---

### Step 8 — Run the Tests (Optional but Recommended)

```bash
cmd /c "npx hardhat test"
```

✅ You should see:
```
20 passing
```

---

### Step 9 — Deploy Contracts to Sepolia

```bash
cmd /c "npx hardhat run scripts/deploy.js --network sepolia"
```

✅ You will see something like:
```
✅ TokenFactory deployed to: 0xAbCd1234...
✅ Contract verified on Etherscan!

📋 Add this to your .env file:
NEXT_PUBLIC_FACTORY_ADDRESS=0xAbCd1234...
```

**Copy the address shown** and paste it into `.env.local`:
```
NEXT_PUBLIC_FACTORY_ADDRESS=0xAbCd1234...
```

Then save the file (Ctrl + S).

---

## ▶️ PART 2 — Run the App (Do This Every Time)

---

### Step 10 — Start the App

```bash
cmd /c "npm run dev"
```

✅ You will see:
```
▲ Next.js 14.2.35
- Local: http://localhost:3000
✓ Ready in 1480ms
```

---

### Step 11 — Open in Browser

Open **Google Chrome** and go to:

```
http://localhost:3000
```

The app is now running! 🎉

---

### Step 12 — Connect MetaMask

```
1. Click "Connect Wallet" in the top-right of the app
2. MetaMask will pop up → click "Connect"
3. If it says "Switch to Sepolia" → click it
4. You are now ready to deploy tokens!
```

---

## 🛑 How to Stop the App

Press **Ctrl + C** in the VS Code terminal.

---

## 🔄 Every Day After That

```
1. Open VS Code
2. Open Folder: D:\webnew
3. Press Ctrl + `  to open terminal
4. Type:  cmd /c "npm run dev"
5. Open browser: http://localhost:3000
```

That's it!

---

## 🌐 App Pages

| Page        | Link                           | What It Does               |
|-------------|--------------------------------|----------------------------|
| Home        | http://localhost:3000          | Landing page               |
| Create Token| http://localhost:3000/wizard   | Deploy ERC-20 + vesting    |
| Dashboard   | http://localhost:3000/dashboard| View all your deployments  |
| Claim       | http://localhost:3000/claim    | Claim vested tokens        |

---

## ❌ Something Not Working?

| Problem | Solution |
|---------|----------|
| `npm` command not found | Reinstall Node.js from nodejs.org |
| MetaMask not showing | Install MetaMask browser extension |
| Wrong network warning | Click "Switch to Sepolia" in the app |
| No ETH for gas | Visit sepoliafaucet.com |
| Port 3000 busy | Use `cmd /c "npm run dev -- -p 3001"` |
| Contracts not compiling | Run `cmd /c "npx hardhat compile"` again |
