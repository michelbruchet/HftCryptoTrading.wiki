# Saga: Basic Client Dashboard & Performance Summary

## Overview

The **Basic Client Dashboard & Performance Summary** saga is responsible for providing users with a simple interface to view key trading metrics, receive daily performance summaries, and access their transaction history. This saga aims to keep users informed about their current trading status and past performance.

## Actions

The following actions are part of this saga:

1. **Basic Client Dashboard:**
   - Displays a summary of the user's key trading metrics, such as current gains/losses and open positions.

2. **Daily Performance Summary:**
   - Sends users an automated summary of their daily trading performance, including metrics such as total gains/losses and trades executed.

3. **Transaction History Access:**
   - Allows users to view a log of their recent transactions, including profits, losses, and fees deducted.

## Domain Events

The following domain events will be published externally for other sagas or services to consume:

- **Daily Performance Summary Sent:** Indicates that the user has received a daily summary of their trading performance.
- **Transaction History Updated:** Notifies the system when a user's transaction history is updated (e.g., a new trade is completed).

## Internal Events

The following internal events will be triggered during the execution of the saga:

- **Key Metrics Updated:** Occurs when the user's key trading metrics (gains, losses, positions) are updated.
- **Performance Summary Generated:** Triggers when the system generates the user's daily performance summary.

## Proposed Database Architecture

The following database architecture supports the **Basic Client Dashboard & Performance Summary** saga:

### Tables

1. **ClientMetrics**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `CurrentGains`: The user's current total gains or losses
   - `OpenPositions`: Number of currently open trading positions
   - `LastUpdated`: Timestamp of the last metrics update

2. **PerformanceSummaries**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `DailyGains`: Total gains or losses for the day
   - `TradesExecuted`: Number of trades executed on that day
   - `SummaryDate`: Date of the performance summary
   - `SentAt`: Timestamp when the summary was sent to the user

3. **TransactionHistory**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `TransactionId`: Foreign Key to Transactions table
