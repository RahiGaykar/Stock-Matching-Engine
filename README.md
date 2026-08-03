# Stock Matching Engine

A simple Java-based stock matching engine that simulates a limit/market order book and executes trades using price-time priority.

## Overview

This project models a basic stock exchange matching system with:
- order placement and cancellation
- limit and market orders
- price-time priority matching
- order book display
- trade history logging

It is implemented in plain Java across packages for models, engines, and data structures.

## Features

- Place `BUY` or `SELL` orders for a stock symbol
- Support `LIMIT` and `MARKET` orders
- Automatically match bids and asks when prices cross
- Keep a registry of active orders for cancellation
- Persist recent trade history (most recent first)
- Print current order book and executed trades

## Project Structure

- `main/` - entry point with a console menu (`Main.java`)
- `engines/` - core matching logic and exchange orchestration
  - `StockExchange.java`
  - `MatchingEngine.java`
- `datastructures/` - order book, registry, and trade history storage
  - `OrderBook.java`
  - `OrderRegistry.java`
  - `TradeHistory.java`
- `models/` - domain objects and enums
  - `Order.java`
  - `Trade.java`
  - `Side.java`
  - `OrderType.java`
  - `Status.java`

## How It Works

1. The user enters order details through a command-line menu.
2. `StockExchange.placeOrder(...)` validates orders, registers them, and adds them to the corresponding order book.
3. `MatchingEngine.match()` repeatedly matches the best bid and best ask while the highest buy price is greater than or equal to the lowest sell price.
4. Trades are recorded in `TradeHistory`.
5. Market orders use extreme prices to ensure execution, then any unfilled remainder is cancelled.

## Running the Project

From the project root directory, compile all Java files:

```bash
javac main/Main.java models/*.java engines/*.java datastructures/*.java
```

Then run the application:

```bash
java main.Main
```

## Usage

The console menu supports:

1. Place Order
2. Cancel Order
3. Show Order Book
4. Show Trade History
5. Exit

Order input details:
- Trader ID
- Stock symbol
- `BUY` or `SELL`
- `LIMIT` or `MARKET`
- Price (for limit orders)
- Quantity

## Notes

- Order IDs are generated as UUIDs.
- Limit orders remain in the book until fully filled or cancelled.
- Market orders are matched immediately and any leftover quantity is cancelled.
- Trade price is set to the resting sell order's price when a match occurs.

## License

This project is provided as-is for learning and experimentation.
