# TapPay Agent

AI-powered Solana payment dApp with seedless onboarding via MetaMask Embedded Wallets (Web3Auth).
Built for the MetaMask Embedded Wallets & Solana Dev Cook-Off Hackathon.

![Logo](assets/logo.png)

---

## Overview

TapPay Agent is a seedless, consumer-friendly payment application on Solana that combines AI-powered chat commands with Solana Pay and SNS integration for an effortless Web3 payment experience. Users can sign in with social or email login, instantly create a secure non-custodial wallet, and execute transactions through natural language commands in a chat-style interface.

**Key Features:**

* Seedless onboarding with MetaMask Embedded Wallets (Web3Auth Plug & Play)
* Chat-style AI agent for payments, requests, splits, and donations
* Solana Pay QR code generation and scanning
* SNS `.sol` name resolution
* Transaction simulation and human-readable confirmations
* Optional cross-chain top-up from Linea

---

## Tech Stack

* **Frontend**: Next.js / React
* **Wallet Integration**: Web3Auth Plug & Play SDK
* **Blockchain**: Solana (Devnet / Mainnet)
* **Payments**: @solana/pay, @bonfida/sns
* **AI Parsing**: Local rules + LLM API
* **Hosting**: Vercel / Cloudflare Workers

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/yourusername/TapPay-Agent.git
cd TapPay-Agent
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set environment variables

Create a `.env.local` file:

```
NEXT_PUBLIC_WEB3AUTH_CLIENT_ID=your_client_id
NEXT_PUBLIC_SOLANA_RPC=https://api.devnet.solana.com
```

### 4. Run the app

```bash
npm run dev
```

---

## Demo

* **Live App**: \[link here]
* **Demo Video**: \[link here]

---

## License

MIT
