# Agentic Trading Floor using MCP and OpenAI Agents SDK

## Overview

This repository implements an **agentic multi-agent trading simulation system** powered by the **OpenAI Agents SDK** and **MCP (Model Context Protocol)**.

Each trader is an autonomous AI agent with:

- A distinct investment philosophy
- Independent portfolio management
- Tool access via MCP servers
- Structured tracing and observability
- Recurring execution cycles

The system models a live trading floor where differentiated AI investors analyze market data, execute trades, log their reasoning, and update portfolio performance over time.

Rather than a single trading bot, this project demonstrates a coordinated **agentic economic ecosystem** built on top of OpenAI’s Agent runtime and MCP-based tool infrastructure.

---

## Key Features

* Multi-agent trading ecosystem  
* MCP-based tool integration  
* OpenAI Agents SDK orchestration  
* Distinct strategy-driven AI traders  
* Automated periodic trading cycles  
* Market integration via Polygon API  
* Real-time portfolio tracking  
* Structured trace-level logging  
* Live Gradio trading dashboard  

---

## Tech Stack

* Python  
* OpenAI Agents SDK  
* MCP (Model Context Protocol)  
* Polygon API  
* Gradio  
* Plotly  
* Asyncio  
* Structured tracing  

---

## How It Works

The system operates as a continuously running trading floor simulation.

At a high level:

1. Traders are initialized with predefined investment philosophies  
2. MCP servers provide tool access (market data, memory, logging)  
3. A scheduler runs trading cycles at fixed intervals  
4. Each trader agent reasons using the OpenAI Agents SDK  
5. Traders execute buy/sell decisions  
6. Portfolio values are recalculated  
7. Traces and spans are recorded  
8. The UI reflects holdings, performance, and activity in real time  

This architecture emphasizes transparency, modularity, and tool-driven reasoning.

---

## Code Architecture

### 1. Trading Orchestration (`trading_floor.py`)

This file brings everything together.

It:

* Creates all traders  
* Registers MCP-backed tools  
* Attaches trace processors  
* Checks market open/close conditions  
* Runs all traders asynchronously at defined intervals  

This is the execution engine of the trading floor.

---

### 2. Trading Dashboard (`app.py`)

Defines the **Gradio-based trading floor UI**.

It:

* Displays trader identities and strategies  
* Shows live portfolio valuation  
* Renders performance charts  
* Displays holdings and transactions  
* Streams structured trace logs  
* Auto-refreshes on a timer  

This file provides full visibility into agent behavior.

---

### 3. Strategy Reset (`reset.py`)

Initializes and resets trader strategies.

It assigns each trader a distinct investment personality:

* Warren – Value investing  
* George – Aggressive macro trading  
* Ray – Systematic macro diversification  
* Cathie – Disruptive crypto ETF strategy  

This ensures reproducible starting conditions.

---

### 4. Market Layer (`market.py`)

Handles market price retrieval via Polygon API.

It:

* Detects market open status  
* Retrieves EOD or real-time prices  
* Caches market snapshots  
* Falls back to simulated pricing when needed  

This abstracts external data dependencies behind a clean interface.

---

### 5. Trace Logging (`tracers.py`)

Implements structured tracing for agent activity.

It:

* Hooks into agent traces and spans  
* Captures lifecycle events  
* Writes structured logs  
* Enables real-time UI log streaming  

This makes the system transparent and inspectable.

---

### 6. Trader Logic (`traders.py`)

Defines the MCP-enabled trading agents.

Each trader:

* Uses OpenAI Agents SDK for reasoning  
* Accesses tools through MCP  
* Evaluates portfolio state  
* Executes buy/sell decisions  
* Records reasoning and transactions  

This is where agent intelligence resides.

---

### 7. Account Management (`accounts.py`)

Manages portfolio state per trader.

It:

* Tracks holdings  
* Records transactions  
* Calculates portfolio value  
* Computes profit and loss  
* Maintains historical performance  

Each trader operates through its own Account instance.

---

### 8. Persistence Layer (`database.py`)

Handles structured storage.

It:

* Stores logs and traces  
* Stores transactions  
* Stores cached market data  
* Provides read/write APIs for UI  

This enables persistent simulation state.

---

### 9. Agent Infrastructure (`agents.py`)

Connects traders to the OpenAI Agents SDK runtime.

It:

* Registers trace processors  
* Manages spans and tool calls  
* Integrates MCP servers  
* Coordinates agent lifecycle  

This links trading intelligence with tool execution and observability.

---

### 10. UI Utilities (`util.py`)

Provides styling and UI helpers.

It:

* Defines CSS  
* Defines JavaScript enhancements  
* Standardizes UI color themes  

Improves dashboard consistency and appearance.

---

## Example Output

Below is an example of the trading dashboard in action.

![Trading Output](res/op1.png)

The dashboard displays:

* Portfolio valuation  
* Performance over time  
* Holdings and transaction history  
* Real-time trace logs  
* Strategy-specific agent behavior  
