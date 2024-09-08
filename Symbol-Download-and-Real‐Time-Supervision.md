# Saga: Symbol Download and Real-Time Supervision

## Overview

The "Symbol Download and Real-Time Supervision" saga is designed to download symbol data from Binance, analyze price and volume anomalies, and provide real-time updates for the top 50 symbols. This saga plays a crucial role in ensuring accurate monitoring and decision-making in trading activities.

## Actions

The following actions are performed within this saga:

1. **Download Symbols from Binance:**
   - Retrieve symbols, historical klines, and tickers from the Binance API.

2. **Rank the Top 50 Symbols:**
   - Classify and rank the top 50 symbols based on specific criteria (e.g., trading volume, price changes).

3. **Listen for Price Changes:**
   - Set up a real-time listener to detect price changes for the top 50 symbols.

4. **Analyze and Detect Volume Anomalies:**
   - Implement analysis logic to detect any anomalies in trading volumes for the selected symbols.

5. **Analyze and Detect Price Anomalies:**
   - Implement analysis logic to detect anomalies in prices for the top symbols.

6. **Analyze and Detect Bid-Ask Spread Anomalies:**
   - Analyze and detect anomalies in the bid-ask spread for the monitored symbols.

7. **Publish Events for the Analysis Saga:**
   - Emit domain events that can be consumed by the subsequent analysis saga.

## Domain Events

The following domain events will be published externally for use in other sagas or services:

- **Detected Volume Anomalies:** Notifications regarding detected anomalies in trading volumes.
- **Detected Price Anomalies:** Notifications regarding detected anomalies in prices.
- **Detected Bid-Ask Spread Anomalies:** Notifications regarding detected anomalies in bid-ask spreads.
- **Price Changed:** Notifications indicating a price change for a symbol.

## Internal Events

The following internal events will be triggered during the execution of the saga:

- **Downloaded Symbols, Historical Klines, and Tickers:** Confirmation that the initial data download from Binance is complete.
- **Top 50 Symbols Ranked:** Confirmation that the top 50 symbols have been classified.
- **Price Changes Detected for Top 50 Symbols:** Notifications regarding any detected price changes for the top symbols.

## Proposed Database Architecture

To support the functionality of this saga, the following database architecture is proposed:

### Tables

. **Symbols**
   - `Id`: Primary Key
   - `Symbol`: Symbol identifier (e.g., BTCUSDT)
   - `LastPrice`: Latest price of the symbol
   - `Volume`: Current trading volume
   - `BestBidPrice`: Best bid price
   - `BestAskPrice`: Best ask price
   - `BestBidQuantity`: Best bid quantity
   - `BestAskQuantity`: Best ask quantity
   - `CreatedAt`: Timestamp of the symbol entry

2. **Klines**
   - `Id`: Primary Key
   - `SymbolId`: Foreign Key to Symbols table
   - `OpenPrice`: Opening price
   - `ClosePrice`: Closing price
   - `HighPrice`: Highest price in the interval
   - `LowPrice`: Lowest price in the interval
   - `Volume`: Volume during the interval
   - `Timestamp`: Timestamp of the kline

3. **VolumeAnomalies**
   - `Id`: Primary Key
   - `SymbolId`: Foreign Key to Symbols table
   - `AnomalyType`: Type of volume anomaly detected
   - `DetectedAt`: Timestamp of detection

4. **PriceAnomalies**
   - `Id`: Primary Key
   - `SymbolId`: Foreign Key to Symbols table
   - `AnomalyType`: Type of price anomaly detected
   - `DetectedAt`: Timestamp of detection

5. **SpreadAnomalies**
   - `Id`: Primary Key
   - `SymbolId`: Foreign Key to Symbols table
   - `AnomalyType`: Type of spread anomaly detected
   - `DetectedAt`: Timestamp of detection

6. **PriceChanges**
   - `Id`: Primary Key
   - `SymbolId`: Foreign Key to Symbols table
   - `OldPrice`: Price before the change
   - `NewPrice`: Price after the change
   - `ChangedAt`: Timestamp of the change

## Conclusion

The "Symbol Download and Real-Time Supervision" saga provides a structured approach to monitor trading symbols from Binance. By downloading data, analyzing anomalies, and publishing relevant events, this saga enhances the decision-making process in trading activities. The proposed database architecture supports the storage and retrieval of necessary data for efficient processing.