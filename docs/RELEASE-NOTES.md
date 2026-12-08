# Execution Cockpit 0.5.6 — Public Preview

Released 2026-12-08 · Windows 10 and 11 (64-bit)

| | |
|---|---|
| Installer | `ExecutionCockpit-0.5.6-staging-Setup.exe` |
| Size | 40,707,862 bytes (40.7 MB) |
| SHA-256 | `aeee8f6e08d86b3d614d78b6e3dd75bfda47a71067486aada01263ee25e371fa` |

> **This is a Public Preview for evaluation and free testing, not the commercial release.** Testing is free and
> **no payment is required**: use the **free 7-day trial** or a **promotional code**. The preview takes no
> payments and its website has no payment method open: **never send real Bitcoin, USDT or any other money.**
> Trials, promotional time and licenses from the preview do not carry over to the commercial release.

## What Execution Cockpit is

Order entry and trade management for your own Interactive Brokers account, through TWS or IB Gateway on the same
Windows computer: hotkeys, broker-side or client-side protective stops, take-profit targets, partial exits
(25 / 50 / 75 %), FLATTEN and EMERGENCY EXIT, account reconciliation, and session recovery after a restart.

It places and manages the orders you choose. It does not predict prices, give trading signals or advice, or make
trading more profitable. Every trading decision and its result are yours.

**Your positions are always yours to manage.** A missing, expired or unreadable license only stops new entries and
adding to a position. Closing, reducing, stops, targets, FLATTEN and EMERGENCY EXIT always work.

Updating from 0.5.0 or 0.5.1: install 0.5.6 over it. Your settings, hotkeys, safety records and license are kept.

## New in 0.5.6: hold one stock while you trade others

* Load another symbol while you hold a position, and the held position is **parked**: it stays at IBKR exactly as
  it is (nothing is sent, changed or cancelled), and the Cockpit stops managing it until you load its symbol again.
* A position is parked only when it can be picked up again cleanly:
  * **with a broker-side stop** confirmed working at IBKR. The Cockpit checks IBKR's own report of the position and
    the stop at the moment you switch. The stop keeps resting at IBKR while you trade other stocks.
  * **with no stop at all**, only after you confirm *Park without a stop?*. Nothing protects such a position while
    it is parked.
* A client-side stop, a take-profit target or any other open order for the symbol still blocks the switch, because
  they only work while the symbol is loaded. Broker stops protect long positions; a short position can be parked
  only with protection OFF.
* A **Parked** row under the position lists each parked position with its stop. Click one to load that symbol
  again: the position and its stop are picked back up the same way a restart does. If the stop fills or is
  cancelled at IBKR in the meantime, its button turns amber and says so.
* Parked positions are remembered until you close the Cockpit. After a restart, loading the symbol picks the
  position up as at any start.

## New in 0.5.5: trail the stop with one key

* A **Trail the stop** hotkey raises the stop of an open long position to a set distance below the current price
  (the live BID): in **% of the current price**, in **% of your average entry**, or in **$ per share**. Example: in
  at 1.00, the stock at 1.50, a distance of 10: % of the current price puts the stop at 1.35; % of your entry puts
  it at 1.40.
* Each press moves the stop once, to where the price is at that moment; it does not follow the price by itself. It
  only ever raises the stop, needs a fresh live BID, and is rounded down to a valid price.
* In Hotkeys the stop keys now sit together: move up / down, breakeven, trail.

## New in 0.5.4: breakeven and profit stops

* The stop of an open long position can be moved to your average entry (breakeven) and above it, to lock in a gain:
  with the stop-move keys, an exact stop price, the new **Move the stop to breakeven** hotkey or the **Breakeven**
  button in the protection panel. Such a stop is accepted only below a fresh live BID; the breakeven key never
  lowers a stop. The panel then shows "Planned loss: none — locks in about $X at the stop". New entries are
  unchanged: their stop is always below the entry price.
* The window title now names the installed version (it said "Build 0.4").

## New in 0.5.3: stop moves in percent

* A **Move the stop up / down** hotkey can step in **% of the current stop price** as well as in dollars per share,
  so one key fits a $0.45 and a $15 stock alike. Every move is rounded to the stock's price increment and checked
  like a dollar step; a step smaller than one increment is refused instead of being sent. These keys are off until
  you switch them on (Ctrl+Up / Ctrl+Down by default).

## New in 0.5.2: steady quotes count as fresh

* A BID or ASK whose price holds steady while its size changes now counts as fresh. Before, a busy stock pinned on
  one price could look seconds or minutes old, so a manual BUY at the ASK or SELL at the BID was refused and
  client-side protection reported a stale quote while the quote was live. The age limit, order checks, stops, exits,
  FLATTEN and EMERGENCY EXIT are unchanged.

## New in 0.5.1

* **The License window recognises promotional codes.** A promotional code (`ECP-…`) pasted where the activation
  key (`ECL-…`) belongs now gets an explanation that promotional codes are redeemed on the website
  (*Billing → Promotional code*) and an **Open Billing to redeem it** button. The code is never sent from the
  program. See [Licensing and activation](LICENSING.md), option B.

## New in 0.5

* The bundled Python runtime is 3.13.17 (security fixes until October 2029) instead of 3.10, which reached its end
  of life.
* User Guide: what the program is and is not, system requirements, receipts, cancelling and refunds, and a
  "Limitations and trading risk" section.
* Installer: a short License Agreement page. *View License Agreement* opens the complete agreement in your browser,
  and the *I have read and accept* box continues. The agreement is preliminary, pending professional legal review,
  and is also installed next to the User Guide.

## System requirements

* Windows 10 or 11, 64-bit; about 300 MB free disk space; a screen at least 1280 pixels wide.
* No administrator rights and nothing else to install: no Python, Git or other tools. The program brings its own
  runtime.
* An Interactive Brokers account with TWS or IB Gateway on the same computer (API socket clients enabled,
  Read-Only API off). Real-time market data for quote-based features is bought from Interactive Brokers.

## Getting started

1. [Install](INSTALL.md): download, check the SHA-256, run the installer.
2. [Licensing and activation](LICENSING.md): start the free trial or use a promotional code.
3. Read the User Guide (installed with the program: Start menu → Execution Cockpit → User Guide; also on the release
   page as an HTML file).
4. Practise with an IBKR **Paper** account first.

Problems or questions: [Support](SUPPORT.md).

## Known limitations

* **Not code-signed yet.** Windows SmartScreen shows "Windows protected your PC" on the first run. Check the
  SHA-256 first, then choose *More info → Run anyway* ([Install](INSTALL.md), step 3).
* The License Agreement is preliminary; the final agreement comes before the commercial release.
* While a position is parked, *Reconcile Account* lists its resting stop as an order the Cockpit does not track.
  Load the symbol again before you reconcile.
* Quote-priced orders, dollar or percent sizing of MARKET orders, breakeven and trailing stops, and client-side
  protection need real-time market data for the symbol in your IBKR account.
* Interactive Brokers triggers broker-side stop orders in regular trading hours only. A stop can fill below its
  price on gaps or fast moves.
* Client-side protection works only while the program runs and is connected.
* Creating a website account may need a manual e-mail confirmation while automatic e-mail is not set up. The free
  trial does not need an account.

## Build information

Version 0.5.6, built 2026-12-08 15:29 UTC (build 08dd4e0a1d4b) · publisher BrightSpan Digital · bundled Python 3.13.17, PySide6 6.10.1,
ib_insync 0.9.86, numpy 2.1.3, cryptography 50.0.2. Third-party licenses are installed in the program's
`licenses` folder.

Trading involves substantial risk of loss. Execution Cockpit is trading software, not investment advice.
