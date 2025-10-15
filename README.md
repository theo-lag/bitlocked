# 🟧 BitLocked Protocol

**Transform idle Bitcoin into productive capital through trustless collateralization.**
BitLocked enables users to **access liquidity without selling Bitcoin**, using **Stacks smart contracts** to create secure, algorithmically managed loan positions fully anchored to Bitcoin’s base layer.

---

## 🔶 System Overview

BitLocked bridges **Bitcoin’s store-of-value** characteristics with **DeFi utility** on **Stacks Layer-2**.
Through on-chain collateralization and transparent risk controls, it allows BTC holders to lock assets, mint stablecoin loans, and retain exposure to BTC price appreciation.

### Core Objectives

* **Unlock Bitcoin’s liquidity** without losing custody or exposure.
* **Trustless collateralization** enforced via Clarity smart contracts.
* **Dynamic risk management** through collateral ratio thresholds and oracle-fed price feeds.
* **Deterministic settlement** — every state transition ultimately settles to Bitcoin via the Stacks consensus anchor.

---

## 🧱 Contract Architecture

| Component                                   | Type              | Description                                                                                  |
| ------------------------------------------- | ----------------- | -------------------------------------------------------------------------------------------- |
| **Platform Configuration**                  | Global state vars | Tracks initialization status, collateral ratios, liquidation thresholds, and platform fees.  |
| **Loan Registry (`loans`)**                 | Data map          | Maintains per-loan records including borrower, collateral, loan value, interest, and status. |
| **User Loans (`user-loans`)**               | Data map          | Indexes all active loans per borrower.                                                       |
| **Collateral Prices (`collateral-prices`)** | Oracle map        | Stores on-chain BTC and STX price feeds set by the contract owner.                           |
| **Protocol Metrics**                        | Global vars       | Tracks total BTC locked and total loans issued for system transparency.                      |

---

## ⚙️ Core Functions

### 🧩 Administrative

| Function                       | Description                                       |
| ------------------------------ | ------------------------------------------------- |
| `initialize-platform`          | One-time initialization by the contract owner.    |
| `update-collateral-ratio`      | Adjusts the minimum collateral ratio requirement. |
| `update-liquidation-threshold` | Updates the liquidation threshold ratio.          |
| `update-price-feed`            | Owner updates oracle price for supported assets.  |

---

### 💰 Collateral & Loan Operations

| Function                                | Description                                                          |
| --------------------------------------- | -------------------------------------------------------------------- |
| `deposit-collateral(amount)`            | Locks BTC into the protocol accounting system.                       |
| `request-loan(collateral, loan-amount)` | Opens a new loan position backed by BTC collateral.                  |
| `repay-loan(loan-id, amount)`           | Repays an active loan with accrued interest and releases collateral. |

---

### 🔐 Risk Management

| Mechanism                        | Description                                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Collateral Ratio Enforcement** | Ensures loan issuance only occurs above a system-defined collateralization ratio.                             |
| **Price Oracle Validation**      | BTC/STX prices are verified for valid ranges before being accepted.                                           |
| **Automatic Liquidation**        | Positions falling below the liquidation threshold are programmatically liquidated to protect system solvency. |

---

## 📊 Key Constants & Error Codes

| Category          | Constant                                                        | Description                         |
| ----------------- | --------------------------------------------------------------- | ----------------------------------- |
| Access Control    | `ERR-NOT-AUTHORIZED (u100)`                                     | Caller is not permitted.            |
| Collateralization | `ERR-INSUFFICIENT-COLLATERAL (u101)`                            | Collateral value below requirement. |
| Validation        | `ERR-INVALID-AMOUNT (u103)`                                     | Invalid or zero amount.             |
| Initialization    | `ERR-ALREADY-INITIALIZED (u104)` / `ERR-NOT-INITIALIZED (u105)` | Platform setup state errors.        |
| Loan Logic        | `ERR-LOAN-NOT-FOUND (u107)` / `ERR-LOAN-NOT-ACTIVE (u108)`      | Invalid loan references.            |
| Price Feeds       | `ERR-INVALID-ASSET (u111)` / `ERR-INVALID-PRICE (u110)`         | Invalid or missing price data.      |

---

## 🧠 Data Flow (Conceptual)

```mermaid
flowchart TD

User[User Wallet] -->|Deposit BTC| Deposit[deposit-collateral()]
Deposit --> Ledger[total-btc-locked +1]

User -->|Request Loan| LoanReq[request-loan()]
LoanReq -->|Validate Collateral Ratio| Risk[Risk Engine]
Risk -->|Approve| LoanMap[Create Loan Record]
LoanMap --> UserLoans[Update user-loans Index]

User -->|Repay Loan| Repay[repay-loan()]
Repay --> Ledger[Update totals & release collateral]
Repay --> LoanMap[Mark loan as repaid]

Oracle[Price Feed Admin] -->|Update Prices| OracleMap[collateral-prices]
Risk -->|Check Ratios| Liquidation[liquidate-position()]
```

---

## 🧩 Read-Only Utilities

| Function                    | Description                                      |
| --------------------------- | ------------------------------------------------ |
| `get-loan-details(loan-id)` | Fetches all fields for a given loan.             |
| `get-user-loans(user)`      | Lists all active loan IDs for a borrower.        |
| `get-platform-stats()`      | Returns aggregate metrics and system parameters. |
| `get-valid-assets()`        | Returns supported assets (BTC, STX).             |

---

## 🔒 Security Considerations

* **Immutable Authorization:** Only `CONTRACT-OWNER` can alter protocol parameters.
* **On-Chain Validation:** All ratio, amount, and state checks are enforced at runtime via `asserts!`.
* **Deterministic State Changes:** No off-chain logic — all transitions occur within Clarity's predictable execution model.
* **Oracle Trust Boundary:** While the owner currently provides price feeds, this can evolve toward a DAO-controlled or multi-sig oracle in future versions.

---

## 🧭 Deployment Notes

* Contract is designed for deployment on **Stacks mainnet** or **testnet**.
* Ensure that price feed initialization occurs **before any loan requests**.
* Recommended initial ratios:

  * **Minimum Collateral Ratio:** `u150` (150%)
  * **Liquidation Threshold:** `u120` (120%)

---

## 📄 License

This repository is licensed under the **MIT License**.
© 2025 BitLocked Protocol Contributors. All rights reserved.
