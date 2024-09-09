# Saga: Open Position Tracking

## Overview

The **Open Position Tracking** saga focuses on monitoring open positions, providing real-time profit/loss updates, and allowing users to manually close positions. This functionality is crucial for active traders who need real-time updates and control over their trades.

## Actions

The following actions are part of this saga:

1. **Display Open Positions:**
   - Show all currently open positions along with basic performance metrics like entry price, current price, and percentage change.

2. **Real-Time Profit/Loss Calculation:**
   - Continuously update users on the current profit or loss for their open positions based on real-time price changes.

3. **Close Position Functionality:**
   - Allow users to manually close their open positions through the interface, triggering the necessary actions to execute the trade on the exchange.

## Domain Events

The following domain events will be published externally for other sagas or services to consume:

- **Position Opened:** Notification that a new position has been opened.
- **Position Closed:** Notification that a position has been manually or automatically closed.
- **Profit/Loss Updated:** Real-time updates indicating changes in the profit or loss of open positions.

## Internal Events

The following internal events will be triggered during the execution of the saga:

- **Open Positions Loaded:** Confirmation that all open positions have been loaded and displayed.
- **Price Updated:** Internal event that triggers profit/loss recalculations when there is a price change.
- **Close Position Requested:** Internal event that triggers the closing of a specific position.

## Proposed Database Architecture

The following database architecture supports the **Open Position Tracking** saga:

### Tables

1. **Positions**
   - `Id`: Primary Key
   - `Symbol`: Trading symbol (e.g., BTCUSDT)
   - `Quantity`: Quantity of the asset held
   - `EntryPrice`: Price at which the position was opened
   - `CurrentPrice`: Latest market price for the asset
   - `ProfitLoss`: Current profit or loss for the position
   - `IsOpen`: Boolean indicating whether the position is still open
   - `OpenedAt`: Timestamp of when the position was opened
   - `ClosedAt`: Timestamp of when the position was closed (if applicable)

2. **ProfitLossHistory**
   - `Id`: Primary Key
   - `PositionId`: Foreign Key to Positions table
   - `ProfitLoss`: Recorded profit or loss at a given time
   - `RecordedAt`: Timestamp when the profit/loss was calculated

3. **Trades**
   - `Id`: Primary Key
   - `PositionId`: Foreign Key to Positions table
   - `Action`: Buy or Sell action
   - `Price`: Price at which the trade was executed
   - `Quantity`: Quantity traded
   - `ExecutedAt`: Timestamp when the trade was executed

### Proposed Saga Flow

1. **Loading Open Positions:**
   - When the user accesses the interface, the system fetches all open positions from the `Positions` table and loads them with real-time prices.

2. **Updating Profit/Loss:**
   - When a price change is detected for any open position, the **Price Updated** internal event is triggered, recalculating the current profit or loss using the latest market price.

3. **Closing a Position:**
   - When the user requests to close a position, the **Close Position Requested** event is triggered. This triggers the trade execution, updates the `Positions` table to mark the position as closed, and records the trade in the `Trades` table.

## Conclusion

The **Open Position Tracking** saga provides essential functionality for monitoring and managing open trades. By ensuring real-time updates and the ability to manually close positions, this saga delivers critical control to traders while maintaining accurate performance metrics and profit/loss data.
