# Personal projects

I build these in my spare time out of curiosity, to automate my own daily tasks and learn by doing.

<table width="100%">
<tr>
<td width="50%" valign="top">

### 💳 [crypto-payment-implementation](https://github.com/Philippeh5/crypto-payment-implementation)
**Copy-Paste Ready: Non-Custodial Crypto Payment Foundation**
* Chain-watcher → validator → creditor → withdrawal queue (clean architecture)
* BIP-44 HD wallet derivation per user, reorg protection, multi-confirmation crediting
* No production secrets, no casino logic — drop into your config and extend
* **Stack**: `TypeScript`, `Node.js`, `Viem`, `PostgreSQL`, `Docker`

</td>
<td width="50%" valign="top">

### 🏝️ [windows-dynamic-island](https://github.com/Philippeh5/windows-dynamic-island)
**Dynamic Island for Windows, adapted from [HeyyCzer's app](https://github.com/HeyyCzer/windows-dynamic-island)**
* Agent sessions and their questions, answered from the top of the screen
* Plan usage limits with the estimated time they run out
* Sticky notes, calendar and tasks from the command post
* **Stack**: `Tauri`, `Rust`, `TypeScript`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧰 [claude-skills](https://github.com/Philippeh5/claude-skills)
**Native Claude Code Skills for Autonomous Engineering**
* `autopilot` — Zero-confirmation batch execution with foreman delegation & watchdog recovery
* `night` — Overnight autonomous loop: backlog → execute → verify → discover → repeat
* `improve-system` — Analyzes history → proposes CLAUDE.md/skills/hooks upgrades
* `paseo-poste` — Command post control: agents, terminals, tasks, bots, services via MCP
* **Stack**: `Markdown`, `JavaScript`, `MCP`, `Claude Code`

</td>
<td width="50%" valign="top">

### 🖥️ [paseo-poste](https://github.com/Philippeh5/paseo-poste)
**Self-Hosted Command Post for Multi-Machine AI Orchestration**
* Web dashboard (port 7070) — real-time agents, terminals, tasks, services
* MCP server for Claude Code / Cursor / Windsurf integration
* Telegram bot (`/poste` menu) — remote control from phone
* Systemd deployment, Tailscale support, multi-machine (Oracle, Mini PC)
* **Stack**: `TypeScript`, `Node.js`, `WebSocket`, `MCP`, `SQLite`, `systemd`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 [quant-projects](https://github.com/Philippeh5/quant-projects)
**Quantitative finance projects, measured honestly**
* Black-Scholes, Monte Carlo and a BTC implied volatility surface
* Event-driven backtester, overfitting tests, market regimes and pairs trading
* FreqAI models compared with random entries, and an audit of trading strategies
* **Stack**: `Python`, `NumPy`, `pandas`, `SciPy`, `Freqtrade`

</td>
<td width="50%" valign="top">

### 🔍 [backproof](https://github.com/Philippeh5/backproof)
**Backtest a strategy, then try hard to prove the result wrong**
* Catches look-ahead, cost sensitivity, luck and overfitting from one command
* Walk-forward optimisation, option pricing, pairs, Value at Risk and market regimes
* Command line with JSON output; no account, no order placed
* **Stack**: `Python`, `NumPy`, `pandas`, `SciPy`

</td>
</tr>
</table>
