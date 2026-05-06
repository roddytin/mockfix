<p align="center">
  <img src="screenshots/app-main-blotter.png" alt="MockFIX - FIX Protocol Simulator" width="800">
</p>

<h1 align="center">MockFIX</h1>

<p align="center">
  <strong>FIX Protocol Simulator for Capital Markets Testing</strong><br>
  Compose FIX messages in plain English. Test order routing, execution reports, and auto-response scenarios — without waiting for exchange access.
</p>

<p align="center">
  <a href="https://mockfix.com/download">Download Free Trial</a> &nbsp;|&nbsp;
  <a href="https://mockfix.com/features">Features</a> &nbsp;|&nbsp;
  <a href="https://mockfix.com/pricing">Pricing</a> &nbsp;|&nbsp;
  <a href="https://mockfix.com">Website</a>
</p>

---

## What is MockFIX?

MockFIX is a **desktop FIX protocol simulator** purpose-built for capital markets BAs, QA teams, and developers who need to test FIX 4.4 order flows without live exchange access.

Instead of spending weeks setting up QuickFIX, writing custom scripts, or waiting for UAT environments, MockFIX lets you **create a FIX session, send a message, and see the response in under 5 minutes**.

### Who is it for?

- **QA Engineers** testing OMS integrations (Fidessa, Bloomberg, FlexTrade, Charles River)
- **Business Analysts** validating order workflows and execution report flows
- **Developers** building FIX clients who need a mock counterparty
- **Support Teams** debugging FIX message issues in production

## Key Features

### FIX Session Manager
Create and manage multiple FIX 4.4 sessions with full control over connection settings. Run in **simulated mode** (offline, no server needed) or **TCP initiator mode** (connect to a real FIX acceptor).

<p align="center">
  <img src="screenshots/feat-session-config.png" alt="FIX Session Configuration" width="700">
</p>

### AI Assistant — Compose FIX Messages in Plain English
Describe your order in natural language and the AI composes the correct FIX message with all the right tags and values. No tag memorisation required.

**Examples:**
- `"Buy 1000 AAPL at 150 limit, day order"` → Correct NewOrderSingle (35=D) with Side=1, OrdType=2, TimeInForce=0
- `"Explain this execution report"` → Tag-by-tag breakdown in plain English
- `"Reject all orders for symbol TEST"` → Auto-response rule created

<p align="center">
  <img src="screenshots/feat-ai-assistant.png" alt="MockFIX AI Assistant" width="700">
</p>

### Order Blotter
Real-time order tracking across all sessions. Filter by status, search by ClOrdID, and drill into the full FIX message trail for any order.

### Message Templates
Start with built-in templates for common FIX message types — NewOrderSingle, Cancel Request, Cancel/Replace, Execution Report. Create and save custom templates for repetitive testing.

<p align="center">
  <img src="screenshots/feat-templates.png" alt="FIX Message Templates" width="700">
</p>

### Message Diff Tool
Paste two FIX messages side by side and compare them field by field. Differences are highlighted instantly — useful for debugging rejects or verifying amend changes.

<p align="center">
  <img src="screenshots/feat-message-diff.png" alt="FIX Message Diff Comparison" width="700">
</p>

### Auto-Response Rules / Execution Engine
Configure automatic responses to incoming FIX orders: acknowledge, fill, partial fill, reject — with conditional logic based on symbol, side, order type, or any FIX tag value.

Deploy the **Execution Engine** as a standalone server so your entire team connects to the same mock exchange.

<p align="center">
  <img src="screenshots/feat-engine.png" alt="FIX Execution Engine" width="700">
</p>

### Test Scenarios
Build multi-step automated test flows: send an order, expect an execution report, amend, cancel — then run the entire scenario with one click.

<p align="center">
  <img src="screenshots/feat-test-scenarios.png" alt="FIX Test Scenarios" width="700">
</p>

### Log Replay
Import FIX log files from production or UAT (QuickFIX, pipe-delimited, SOH-delimited formats). Browse parsed messages and replay them into a live session.

## Supported FIX Message Types

| Message Type | Tag 35 | Description |
|---|---|---|
| NewOrderSingle | D | Submit a new order |
| OrderCancelRequest | F | Cancel an existing order |
| OrderCancelReplaceRequest | G | Amend an existing order |
| ExecutionReport | 8 | Order status and fill updates |
| OrderCancelReject | 9 | Rejection of cancel/replace |
| Logon | A | Session authentication |
| Heartbeat | 0 | Session keepalive |
| ResendRequest | 2 | Sequence gap recovery |

## MockFIX vs. Building Your Own FIX Simulator

| | MockFIX | Build Your Own |
|---|---|---|
| **Time to first test** | 5 minutes | 2-4 weeks |
| **GUI for non-developers** | Full desktop app with visual editor | Usually CLI-only |
| **AI message composition** | Built-in — plain English to FIX | None |
| **FIX session management** | Built-in logon, heartbeat, sequence numbers | Must implement yourself |
| **Auto-response rules** | Configurable, no code | Custom code for every scenario |
| **Template library** | Pre-built + custom templates | Build your own catalog |
| **Team sharing** | Deploy engine server, whole team connects | Build multi-user support |
| **Maintenance** | Updates delivered automatically | You own every bug |

## System Requirements

- **OS:** Windows 10 or 11 (64-bit)
- **RAM:** 4 GB minimum
- **Disk:** 500 MB available
- **Network:** Internet for sign-in and AI features

## Getting Started

1. **Download** — [Get MockFIX](https://mockfix.com/download) (free 14-day trial, no credit card)
2. **Extract** — Unzip to any folder, double-click `MockFIX.exe`
3. **Create account** — Sign up when the app launches (or sign in if you have an account)
4. **Create a session** — Go to FIX Sim → New Session → Choose Simulated mode
5. **Send a message** — Pick a template or use the AI assistant: `"Buy 500 MSFT at 420 limit"`

## Engine Server Deployment

The MockFIX Execution Engine can run as a standalone server for team-wide testing:

```bash
# Docker
docker pull mockfix/engine-server:latest
docker run -p 8090:8090 -p 9880:9880 mockfix/engine-server

# Or download the standalone package
# https://mockfix.com/download (Pro + Engine plan)
```

The engine server accepts incoming FIX connections and responds based on your configured auto-response rules.

## FIX Protocol Resources

- [FIX Protocol Guide](https://mockfix.com/resources/fix-protocol-guide) — Introduction to FIX for beginners
- [FIX Tag Reference](https://mockfix.com/resources/fix-tags) — Searchable FIX 4.4 tag database
- [Sample FIX Messages](https://mockfix.com/resources/sample-messages) — Common FIX message examples
- [Blog](https://mockfix.com/blog) — FIX testing tutorials and best practices

## Pricing

| Plan | Price | Includes |
|---|---|---|
| **Starter** | $49/mo | FIX Simulator, Templates, Message Diff |
| **Professional** | $99/mo | + AI Assistant, Test Scenarios, Log Replay |
| **Pro + Engine** | $199/mo | + Execution Engine, Server Deployment |

All plans include a **14-day free trial** with full access. No credit card required.

[View full pricing →](https://mockfix.com/pricing)

## Links

- **Website:** [mockfix.com](https://mockfix.com)
- **Download:** [mockfix.com/download](https://mockfix.com/download)
- **Contact:** admin@mockfix.com

## Keywords

FIX protocol simulator, FIX 4.4 testing tool, FIX message composer, QuickFIX alternative, FIX protocol testing, capital markets testing, OMS testing tool, order management system simulator, FIX acceptor simulator, FIX initiator testing, execution report simulator, trading simulator, FIX session manager, mock exchange, FIX auto-response engine, financial protocol testing
