# Metrox AI — Dataset Guide

This guide explains the dataset used to train the Metrox AI risk scoring models. You can use this information to explain the "Machine Learning" part of the project to your mentor.

## 📊 Dataset Overview
The model was trained on a high-fidelity dataset of **51,000+ blockchain wallets**.

*   **Positive Samples (Scams)**: ~14,000 wallets identified as phishers, scammers, or exploiters.
*   **Negative Samples (Healthy)**: ~37,000 active, legitimate wallets (traders, users, contracts).
*   **Source**: Data was extracted from the **BigQuery Ethereum Public Dataset**, covering over 12 months of transaction history.

## 🧪 Key Features (The "Signals")
The model analyzes **23 distinct behavioral features** for every wallet. These are grouped into three categories:

### 1. Behavioral Features (63.8% Importance)
These look at *how* the wallet moves money:
*   **`counterparty_ratio`**: Percentage of unique people the wallet interacts with. Scammers often have high volume with only 1 or 2 accounts.
*   **`tx_frequency`**: How fast the wallet performs transactions. Bots and automated drainers have much higher frequency than humans.
*   **`pass_through_ratio`**: How much money immediately leaves the wallet after entering? (Classic "Washer" behavior).

### 2. GNN (Graph) Features (22.3% Importance)
These look at *who* the wallet knows:
*   **`scam_neighbor_ratio`**: What percentage of this wallet's friends are known scammers?
*   **`max_neighbor_risk`**: What is the highest risk score of any account this wallet has touched?

### 3. Anomaly Features (12.6% Importance)
These use the **Isolation Forest** model to find "weird" wallets:
*   **`anomaly_score`**: A statistical measure of how "unique" or "strange" this wallet's structure is compared to 50,000 normal wallets.

## 📁 File Structure in `backend/data/`
*   `wallet_features_labeled.csv`: The main training set with feature columns and the `label` (1 = Scam, 0 = Healthy).
*   `wallet_features_graph_hard.csv`: A specialized dataset focused on difficult-to-detect "stealth" scams.

---

### How to explain this to a Mentor:
> "We didn't just look at balance. We trained a 2-stage model using **Random Forest** and **Graph Neural Networks**. It combines raw behavioral data (how fast money moves) with relationship data (who is sending more to whom). This allowed us to reach a **99.36% accuracy** in detecting known scam patterns."
