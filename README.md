<div align="center">

# ⚡ Dhan Pine Script v6 Algo Converter Prompt

### Turn Any TradingView Index Strategy into a Production-Ready Dhan Intraday Option-Buying Algo in Seconds

[![Pine Script](https://img.shields.io/badge/Pine%20Script-v6-2962FF?style=for-the-badge&logo=tradingview&logoColor=white)](https://www.tradingview.com/)
[![Broker](https://img.shields.io/badge/Broker-Dhan%20Webhook-00C853?style=for-the-badge&logo=rocket&logoColor=white)](https://dhan.co/)
[![Markets](https://img.shields.io/badge/Markets-NSE%20%7C%20BSE%20Options-FF6D00?style=for-the-badge)](https://github.com/passiontrader/dhan-pinescript-prompt)
[![Workflow](https://img.shields.io/badge/Prompt-main__prompt.md-8E24AA?style=for-the-badge&logo=markdown&logoColor=white)](./main_prompt.md)

<p align="center">
  <strong>Zero manual webhook plumbing.</strong> Keep your chart logic untouched—let AI wire your Pine Script v5/v6 strategy directly to <code>Shivam_Mandrai/Dhan_lib/1</code> with battle-tested live-trading safeguards.
</p>

[🚀 Open Main Prompt](./main_prompt.md) • [⚙️ Workflow](#-how-the-workflow-works) • [📋 Requirements](#-requirements--prerequisites) • [🔔 Alert Setup](#-step-by-step-quick-start)

</div>

---

## 🎯 Why This Exists

Automating Indian index options (NIFTY, BANKNIFTY, FINNIFTY, SENSEX) from TradingView to Dhan usually fails in the same five places: squaring off the wrong strike after spot moves, broken same-bar reversals, unprotected entry candles, silent margin rejections in Pine v6, and missed MIS square-offs.

**[`main_prompt.md`](./main_prompt.md)** is a drop-in AI system prompt that acts as a senior Pine Script v6 developer. Paste the prompt + your existing TradingView strategy into any LLM (ChatGPT, Claude, Gemini), and it outputs a **single, ready-to-compile Pine v6 file** wired for Dhan webhooks—without altering your indicator math or entry signals.

---

## 🔄 How the Workflow Works

The algo runs on the **spot index chart** and never trades the index itself. Every order emits a Dhan JSON/syntax string via `alert_message` to buy or square off the corresponding Call (CE) or Put (PE).

```mermaid
flowchart LR
    A[📈 Index Strategy<br/>Pine v5 / v6] --> B[🤖 AI + main_prompt.md]
    B --> C[⚡ Pine v6 Dhan Algo<br/>+ Dhan_lib/1]
    C --> D{Signal Fired}
    D -->|Long| E[🟢 BUY CE<br/>Lock SELL CE Strike]
    D -->|Short| F[🟢 BUY PE<br/>Lock SELL PE Strike]
    E -->|Exit / Flip / Time| G[🔴 SELL Locked CE]
    F -->|Exit / Flip / Time| H[🔴 SELL Locked PE]
    G --> I[🚀 Dhan Webhook]
    H --> I
```

---

## 🛡️ Built-In Live-Trading Safeguards

| Safeguard | What Breaks Without It | How `main_prompt.md` Solves It |
| :--- | :--- | :--- |
| **🎯 Lock-at-Entry Exit Syntax** | Building the sell string at exit resolves ATM/ITM/OTM against the *new* spot price and squares off the wrong strike. | Generates the `sell_CE` / `sell_PE` string **inside the entry block**, stores it in a `var string`, and reuses it on every exit. |
| **🔁 Clean Same-Bar Flips** | `strategy.entry()` sends one netted reversal order carrying only the new buy alert—leaving the old option open. | Splits reversals into two sequential orders on the same bar: `strategy.close()` (Sell old) → `strategy.order()` (Buy new). |
| **🧱 Mutual Exclusion Guard** | `strategy.order()` ignores `pyramiding = 0`; an outside bar can trigger both CE and PE buys simultaneously. | Wraps long/short entries in a strict `if / else if` block so only one leg can ever fire per bar. |
| **🛡️ Zero-Gap Entry-Bar SL/TP** | Guarded `strategy.exit()` waits for `position_size != 0`, leaving the entire entry candle unprotected. | Attaches initial entry-bar SL/TP inside the entry block (`close ± SL/TARGET`), then locks onto `strategy.position_avg_price` once active. |
| **⏰ IST Session & MIS Safety** | Omitting timezone shifts sessions on non-IST feeds; late exit sessions queue for 09:15 the next day. | Enforces explicit `"Asia/Kolkata"` in `time()`, uses `time >= start_date`, and flags exits before Dhan's 15:20 MIS cutoff. |
| **🔧 Pine v5 → v6 Migration** | v6 silently breaks short-circuited `ta.*` calls, `int / int` division, `na(bool)`, and 100% margin defaults. | Automatically hoists `ta.*` calls, sets `margin_long = 0, margin_short = 0`, and patches v6 compile errors. |

---

## 📋 Requirements & Prerequisites

Before running the workflow, make sure you have:

1. **TradingView Account (Essential / Plus / Premium)** — Required for **Webhook URL** support in alerts.
2. **Active Dhan Account** — With TradingView Webhook enabled and your **Secret Key** handy.
3. **Published Pine Library** — Automatically imported by the generated code:
   ```pine
   import Shivam_Mandrai/Dhan_lib/1 as dhan
   ```
   Supported functions: `buy_CE_option`, `sell_CE_option`, `buy_PE_option`, `sell_PE_option`.
4. **Any Capable AI Assistant** — ChatGPT, Claude, or Gemini to execute [`main_prompt.md`](./main_prompt.md).
5. **A TradingView Strategy Script** — Standard Pine v5 or v6 `strategy(...)` code.

---

## 🚦 Scope & Safety Gates (`STOP and Ask`)

To prevent broken live algos, the prompt enforces strict pre-flight gates.

| ✅ Automatically Converted | 🛑 Prompt Stops & Asks First |
| :--- | :--- |
| Intraday **Index Option Buying** (Long = Buy CE, Short = Buy PE) | Equity, Futures, or **Option Selling** legs |
| **Reversing** strategies (same-bar flip) | **Indicator scripts** (`indicator()` / `study()`) without order logic |
| **Flat-only** strategies (`position_size == 0`) | **Pyramiding / scaling in** (`pyramiding > 1`) |
| **One-sided** strategies (Long-only or Short-only) | **Partial exits / multi-target scaling** (`qty_percent < 100`) |
| Market entries, indicator exits, time exits, SL/TP/trailing exits | **Limit or Stop entry orders** (`stop =`, `limit =` on entry) |

---

## 🚀 Step-by-Step Quick Start

### 1. Copy the Prompt
Open **[`main_prompt.md`](./main_prompt.md)**, click **Raw** (or the Copy icon), and copy the entire file.

### 2. Paste Your Strategy
Paste `main_prompt.md` into your AI chat, replace `<<< PASTE YOUR STRATEGY CODE HERE >>>` at the bottom with your Pine Script strategy, and hit send.
> **Optional:** Add a one-line override right above your code if you want custom defaults (e.g., `Symbol: BANKNIFTY, Strike Base: 100, Lots: 2, Session: 0920-1505`).

### 3. Add to TradingView & Configure Inputs
Paste the generated Pine v6 script into TradingView's Pine Editor, save, and add it to your **Index Spot Chart**. Configure the **Dhan Webhook** input group:

| Index | Exchange (`my_exchange`) | Strike Price Base (`my_strike_price_base`) |
| :--- | :---: | :---: |
| **NIFTY** | `NSE` | `50` |
| **BANKNIFTY** | `NSE` | `100` |
| **FINNIFTY** | `NSE` | `50` |
| **MIDCPNIFTY** | `NSE` | `25` |
| **SENSEX / BANKEX** | `BSE` | `100` |

> [!TIP]
> Turn on **Show Syntax Label** temporarily on the chart to visually inspect the exact `BUY` and `SELL` webhook payloads before going live.

### 4. Create the TradingView Alert
1. Click **Create Alert** on the chart.
2. **Condition:** Select your **Strategy name** (*Order fills only*).
3. **Message:** Paste the exact placeholder (also available to copy right inside the script's settings dialog):
   ```text
   {{strategy.order.alert_message}}
   ```
4. **Notifications:** Enable **Webhook URL** and paste your Dhan Webhook URL.

---

## ⚠️ Critical Live-Trading Checklist

> [!IMPORTANT]
> **Start Alerts Only When Flat:** Set `Algo Start Date` to today (or wait until the strategy has no open position) before enabling the alert. Starting an alert mid-trade will fire an orphan `SELL` webhook on the next exit.

> [!WARNING]
> **2x Margin for Flipping Strategies:** On a same-bar reversal, TradingView fires `SELL` and `BUY` webhooks milliseconds apart. Over HTTP, the `BUY` can reach Dhan before the `SELL` releases margin—keep **2x required capital** for reversing algos.

- **Index Points ≠ Option Premium:** Point-based stops and targets (e.g., `SL = 15`) are measured on the **index chart**, not option premium (a 15-point NIFTY move is roughly 7–10 points of ATM premium depending on delta).
- **Update Expiry Weekly:** Always update `Expiry Date (YYYY-MM-DD)` before each new expiry cycle.
- **MIS Square-Off Buffer:** Ensure your `Exit Session` triggers at least **one full candle before Dhan's 15:20 MIS cutoff** (unless `process_orders_on_close = true` is enabled).

---

## 📂 Repository Structure

```text
dhan-pinescript-prompt/
├── README.md          # Overview, workflow architecture, and setup guide
└── main_prompt.md     # Complete Pine v6 → Dhan webhook AI conversion prompt (with Reference A & B)
```

---

## 📜 Disclaimer

This repository provides an automation workflow and prompt template for educational and development purposes only. Algorithmic trading in derivatives involves significant financial risk. Always verify generated Pine Script code, inspect webhook labels, and test thoroughly with small quantities before deploying live capital.

---

<div align="center">

Built for Indian retail algo traders by **[passiontrader](https://github.com/passiontrader)** (`Shivam_Mandrai`)  
⭐ **Star this repo** if it saves you hours of Pine Script debugging!

</div>
