# Saga: Initial Payment Processing & Credit Management

## Overview

The **Initial Payment Processing & Credit Management** saga is responsible for handling user payments, managing their credit balance, and deducting fees from their gains. The system ensures that users pay the required initial fee, tracks their available credit, and automatically deducts 10% of their profits after each successful trade.

## Actions

The following actions are part of this saga:

1. **Initial Payment Processing:**
   - Facilitate the payment of the initial €1000 fee required to activate the user's trading account. €100 of this payment is allocated as credit for transaction fees.

2. **Credit Management:**
   - Track the user's available credit. The credit starts at €100 and is reduced with each transaction until it reaches €0, at which point the user's account is temporarily blocked until they replenish their credit.

3. **Transaction Fee Deduction:**
   - Automatically deduct 10% of the profits from each completed trade. This amount is subtracted from the user's available credit balance.

## Domain Events

The following domain events will be published externally for other sagas or services to consume:

- **Initial Payment Completed:** Indicates that the user has successfully paid the initial €1000 fee.
- **Credit Balance Updated:** Notifies the system when a user's available credit has changed.
- **Transaction Fee Deducted:** Indicates that a 10% fee has been deducted from the user's gains.

## Internal Events

The following internal events will be triggered during the execution of the saga:

- **Payment Processed:** Confirms that the initial payment has been successfully processed.
- **Credit Decreased:** Triggers when the user's credit balance is reduced due to fee deductions.
- **Account Blocked:** Internal event triggered when the user's available credit reaches €0 and their account is temporarily blocked until credit is replenished.

## Proposed Database Architecture

The following database architecture supports the **Initial Payment Processing & Credit Management** saga:

### Tables

1. **Payments**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `Amount`: The amount paid by the user (initial €1000 fee)
   - `PaymentDate`: Timestamp when the payment was processed
   - `PaymentStatus`: Status of the payment (Pending, Completed, Failed)

2. **CreditAccounts**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `InitialCredit`: The initial credit amount (usually €100)
   - `AvailableCredit`: The remaining credit available for fees
   - `LastUpdated`: Timestamp of the last credit update
   - `IsBlocked`: Boolean indicating whether the user's account is blocked due to insufficient credit

3. **Transactions**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `TradeId`: Foreign Key to Trades table
   - `Profit`: The profit from the completed trade
   - `FeeDeducted`: The 10% transaction fee deducted from the profit
   - `TransactionDate`: Timestamp of the transaction

### Proposed Saga Flow

1. **Initial Payment Processing:**
   - When a user activates their account, the system processes their initial €1000 payment.
   - Once the payment is confirmed, €100 is credited to their account for transaction fees.
   - The **Payment Processed** internal event is triggered, followed by the **Initial Payment Completed** domain event.

2. **Credit Management:**
   - The system keeps track of the user's available credit through the `CreditAccounts` table.
   - Every time a transaction fee is deducted, the **Credit Decreased** internal event is triggered, updating the `AvailableCredit` field.
   - If the user's credit reaches €0, the **Account Blocked** internal event is triggered, preventing further trading until they replenish their credit.

3. **Transaction Fee Deduction:**
   - For each completed trade, 10% of the user's profit is automatically deducted as a fee.
   - This fee is subtracted from the user's available credit.
   - The system logs this deduction in the `Transactions` table and triggers the **Transaction Fee Deducted** domain event.

## Conclusion

The **Initial Payment Processing & Credit Management** saga ensures the smooth onboarding of users through initial payment, manages their available credit for transaction fees, and deducts fees from their trading profits. This system ensures fair and automated fee management while keeping the platform's operations transparent and secure for users.
