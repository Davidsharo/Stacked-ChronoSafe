

# 💰 Stacked-ChronoSafe - Time-Locked & Multi-Functional Stacks Vault

This smart contract is a **comprehensive savings and payments system** built in Clarity for the Stacks blockchain. It features **time-locked savings**, **emergency withdrawals**, **recurring payments**, **split payments**, **allowances**, and **multi-signature support** — all designed to enhance user financial sovereignty and programmable asset control.

---

## 📌 Features Overview

| Feature                         | Description                                                                |
| ------------------------------- | -------------------------------------------------------------------------- |
| ⏳ Time-Locked Savings           | Lock STX for a minimum number of blocks and unlock after the time expires. |
| 🆘 Emergency Withdrawals        | Early withdrawal with a penalty fee.                                       |
| 🔄 Recurring Payments           | Automate regular STX payments on a block-based schedule.                   |
| 🤝 Split Payments               | Divide funds between multiple recipients.                                  |
| 🎁 Allowances                   | Grant spending limits to third parties.                                    |
| 🔐 Multi-Signature Transactions | Require multiple approvals for high-value transactions.                    |

---

## 🔧 Constants

```clarity
(define-constant CONTRACT_OWNER tx-sender)
(define-constant ERR_NOT_AUTHORIZED (err u100))
(define-constant ERR_INVALID_TIME (err u101))
(define-constant ERR_INSUFFICIENT_BALANCE (err u102))
(define-constant ERR_INVALID_RECIPIENT (err u103))
(define-constant ERR_INVALID_AMOUNT (err u104))
(define-constant ERR_EMERGENCY_NOT_ACTIVE (err u105))
(define-constant ERR_ALLOWANCE_EXCEEDED (err u106))
(define-constant ERR_INSUFFICIENT_SIGNATURES (err u107))
(define-constant ERR_ALREADY_EXECUTED (err u108))
(define-constant ERR_PAYMENT_INACTIVE (err u109))
(define-constant ERR_INVALID_FREQUENCY (err u110))
```

---

## 📊 Data Structures

### 🧷 Time-Locked Savings

```clarity
(define-map time-locked-savings 
    principal 
    {
        amount: uint,
        unlock-height: uint,
        is-active: bool,
        emergency-contact: (optional principal)
    })
```

### 💸 Split Payment Settings

```clarity
(define-map split-payment-settings
    principal
    {
        recipients: (list 10 principal),
        percentages: (list 10 uint),
        is-active: bool
    })
```

### 🔁 Recurring Payments

```clarity
(define-map recurring-payments
    { owner: principal, payment-id: uint }
    {
        recipient: principal,
        amount: uint,
        frequency: uint,
        last-payment-height: uint,
        end-height: (optional uint),
        is-active: bool
    })
```

### 🎫 Allowance System

```clarity
(define-map allowances
    { owner: principal, spender: principal }
    {
        amount: uint,
        expiry-height: (optional uint)
    })
```

### 🧾 Multi-Signature Transactions

```clarity
(define-map multi-sig-transactions
    { tx-id: uint }
    {
        owner: principal,
        required-signatures: uint,
        signers: (list 10 principal),
        signatures: (list 10 principal),
        recipient: principal,
        amount: uint,
        memo: (optional (buff 34)),
        expiry-height: uint,
        executed: bool
    })
```

### 🔐 Multi-Sig Settings

```clarity
(define-map multi-sig-settings
    principal
    {
        signers: (list 10 principal),
        required-signatures: uint,
        is-active: bool
    })
```

---

## 📤 Public Functions

### `create-time-lock`

Creates a new locked savings account.

```clarity
(define-public (create-time-lock (amount uint) (lock-blocks uint) (emergency-contact (optional principal))))
```

* **Conditions**:

  * `amount > 0`
  * `lock-blocks >= minimum-lock-period`
  * User must have sufficient balance

---

### `withdraw`

Withdraw funds after the unlock block has passed.

```clarity
(define-public (withdraw))
```

* **Only possible** after the unlock height is reached.

---

### `emergency-withdraw`

Withdraw funds **before** the unlock height, with a fee.

```clarity
(define-public (emergency-withdraw))
```

* **Penalty**: 5% of the amount goes to the contract owner.
* **Only possible** before the unlock height.

---

## 🔍 Read-Only Functions

### Time Lock Info

* `(get-balance (user principal))`
* `(get-unlock-height (user principal))`
* `(get-emergency-contact (user principal))`

### Split Payments

* `(get-split-payment-info (user principal))`

### Recurring Payments

* `(get-recurring-payment (owner principal) (payment-id uint))`

### Allowances

* `(get-allowance (owner principal) (spender principal))`

### Multi-Sig

* `(get-multi-sig-transaction (tx-id uint))`
* `(get-multi-sig-settings (owner principal))`

### General

* `(get-current-block-height)`

---

## ⚙️ Contract Configuration Variables

| Variable                   | Description                                                                |
| -------------------------- | -------------------------------------------------------------------------- |
| `minimum-lock-period`      | Minimum number of blocks funds must be locked (default: `u1440` \~10 days) |
| `emergency-withdrawal-fee` | Fee percentage for emergency withdrawals (default: `u5` or 5%)             |
| `current-block-height`     | Tracks the simulated current block height                                  |
| `transaction-counter`      | Counter for multi-sig transactions                                         |

---

## ✅ Requirements & Checks

Each function includes appropriate validation checks to ensure:

* Users are authorized
* Funds are available
* Contract rules are respected
* Multi-signature actions meet required thresholds

---
