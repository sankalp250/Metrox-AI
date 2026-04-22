# Metrox AI — The Complete Project Guide
### *Everything you need to know, from Blockchain to Machine Learning*

Hello! If you are new to Blockchain or Machine Learning, this guide is for you. This document explains **Metrox AI** in the simplest way possible so you can explain it to your mentor with confidence.

---

## 🌎 1. The Big Picture: Why does this project exist?
In the traditional world, if you want to send money to someone, a bank verifies their identity. In the **Blockchain world**, there are no banks. Everyone is just a "Wallet Address" (a long string of numbers and letters like `0x123...`).

**The Problem**: Because people are anonymous, it is very easy for scammers to hide. 
**The Solution**: Metrox AI acts like a **Digital Detective**. It looks at a wallet's past behavior and gives it a "Risk Score." If the wallet looks suspicious, Metrox AI warns you before you lose your money.

---

## 🏛️ 2. The "3 Pillars" of the Project

Metrox AI works because of three main technologies working together:

### Pillar A: The Frontend (The User Interface)
- **Tech used**: **React & Next.js 15**
- **What it does**: This is the website you see. It’s where you enter a wallet address and see the beautiful charts and the AI chatbot.
- **Database**: It uses a cloud database called **Neon (PostgreSQL)**. This database remembers who you are, if you have a Pro account, and which wallets you have saved to your "Watchlist."

### Pillar B: The Backend (The Brain's Processor)
- **Tech used**: **FastAPI (Python)**
- **What it does**: This is the engine under the hood. When you click "Scan," the frontend asks the backend to go out to the internet, fetch thousands of transactions for that wallet, and analyze them.
- **Database**: It also uses **Neon (PostgreSQL)** but has a backup folder called **SQLite (`metrox.db`)**. If the internet is slow, the backend uses this local file to keep working.

### Pillar C: Machine Learning (The Brain's Intelligence)
- **Tech used**: **Scikit-learn (Isolation Forest & Random Forest)**
- **What it does**: This is the "Artificial Intelligence" part. 
    - It doesn't just "guess." It uses math to look for patterns. 
    - For example: "This wallet received 10,000 small payments in 1 minute and then sent everything to a known scammer." The ML sees this and says: **"High Risk!"**

---

## ⛓️ 3. What is "Blockchain" in this project?
For a newbie, think of a Blockchain like a **Giant Public Excel Sheet** that nobody can ever delete or edit.

- **How we use it**: When Metrox AI finds a "Scammer," we don't just put it on our website. We "Register" that report on the **Base Sepolia Blockchain**.
- **The Benefit**: Because it's on the blockchain, that report is **permanent**. Even if our website goes down tomorrow, the proof that the wallet is a scammer stays on the blockchain forever. This is called **Transparency**.

---

## 🤖 4. How the Chatbot works (AI Identity)
Our chatbot, **Metrox AI**, is powered by **Google's Gemini Pro**.

- **It's not just a generic bot**: We gave it "System Instructions." We told it: *"You are an expert blockchain security analyst. Your name is Metrox AI."*
- **Live Knowledge**: It doesn't just talk about the weather. It actually "reads" the risk report of the wallet you are looking at and explains it to you like a human would.

---

## 🗄️ 5. The Databases — Simplified
You asked what databases we use. Here is the breakdown:

| Role | Database Name | Why? |
| :--- | :--- | :--- |
| **Cloud Storage** | **Neon (PostgreSQL)** | Stores your user account, your email, and your "Watchlist." This is shared between frontend and backend. |
| **Local Backup** | **SQLite (`metrox.db`)** | This is a small file on your computer. It stores "Shared Reports" and acts as a safety net if the cloud is offline. |
| **Proof Storage** | **Blockchain (Base)** | This is the "Third Database." It doesn't store your name, but it stores the "Proof" that a wallet was analyzed and found risky. |

---

## 🚦 6. How to Demo this to your Mentor
If you want to impress your mentor, show them these 4 steps:

1.  **Safety**: Show the **Master `.gitignore`** and explain: *"We never push private keys or passwords to GitHub. Safety first."*
2.  **Analysis**: Search for a wallet and show the **Risk Gauge**. Explain: *"Our Machine Learning (Isolation Forest) found these anomalies automatically."*
3.  **Visualization**: Show the **Moving Graph**. Explain: *"This shows every person this wallet has talked to. It’s like a criminal map."*
4.  **Blockchain Proof**: Click on the "View On-Chain" button. Explain: *"We sent this report to the Base Blockchain so it can never be changed."*

---

**You now have a full-stack, AI-powered Security platform renamed and ready for the world!**
