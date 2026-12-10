# Execution Cockpit 1.0.1

## New in 1.0.1

* **Promotional codes in the program.** Paste a code (`ECP-…`) into the License window and click **Redeem code**:
  its time is added to this computer's license at once. Redeeming on the website (Billing → Promotional code) still
  works.
* **Plans:** Execution Cockpit, 39.99 USD for 30 days, or 104.97 USD for 90 days (34.99 USD a month). The plan for
  both programs, **Execution Cockpit + Momentum Radar** (the real-time momentum scanner): 149.99 USD for 30 days, or
  389.97 USD for 90 days (129.99 USD a month). A plan unlocks only the programs it names; one activation key then
  activates each of them. Each license works on up to 2 computers. Nothing renews or is charged automatically.
* **A new program icon.**

Upgrading from 1.0.0: close Execution Cockpit, run the new installer. Your license, settings and logs are kept.

---

# Execution Cockpit 1.0.0

Order entry and trade management for Interactive Brokers TWS / IB Gateway on Windows 10/11 (64-bit). It places and
manages the orders you choose; it does not predict prices, give advice or promise better results.

## New in 1.0.0

* **The commercial release.** Licenses are bought on [executioncockpit.pages.dev](https://executioncockpit.pages.dev)
  and paid with Bitcoin. A free 7-day trial is included (one per account and per computer).
* **Plans:** Monthly, 39.99 USD for 30 days; 3 months, 99.99 USD for 90 days. Each license works on up to 2
  computers. Nothing renews or is charged automatically: buying early adds the new time after the current time ends.
* **Legal documents:** the License Agreement is final (version of 2026-12-08) and the same as on the website, beside
  the [Terms of Service](https://executioncockpit.pages.dev/terms), the
  [Refund Policy](https://executioncockpit.pages.dev/refunds) (7 days after a first purchase), the
  [Privacy Notice](https://executioncockpit.pages.dev/privacy) and the
  [Risk Disclosure](https://executioncockpit.pages.dev/risk).
* **New licensing service.** Trials and licenses from earlier versions do not carry over: start the trial again,
  or activate the key from your website account.
* **Every readout explains itself.** Hover over a price, a status line, a button or a field for a plain-words
  description of what it shows or does.

## What it does

* Hotkey and on-screen entries with position sizing (shares, dollars or percent), LIMIT, MARKET and quote-priced
  (ASK / BID) orders.
* Protection: a broker-side stop at IBKR (the default) or a client-side stop watched by the program; take-profit
  targets; moving the stop by hotkey in dollars or percent; breakeven and profit stops; trailing the stop with one key.
* Exits: 25 / 50 / 75 % partial exits, exits by share count, FLATTEN and EMERGENCY EXIT.
* Holding one stock while you trade others: loading another symbol parks the held position at IBKR (with its working
  broker stop, or with no stop after you confirm it) until you load it again.
* Account reconciliation, adoption of positions opened elsewhere, and recovery after a restart or a lost connection.

Licensing never blocks managing a position: an expired, missing or unreadable license refuses only new entries and
adding to a position. Closing, reducing, stops, targets, FLATTEN and EMERGENCY EXIT always work.

## System requirements

* Windows 10 or 11, 64-bit; about 300 MB free disk space; no administrator rights needed.
* An Interactive Brokers account with TWS or IB Gateway on the same computer (API socket clients enabled, Read-Only
  API off). Market-data subscriptions for quote-based features are bought from IBKR.

## Known limitations

* Not code-signed: Windows SmartScreen warns on first run ([Installation](INSTALL.md), step 3).
* Quote-priced orders, dollar/percent sizing of MARKET orders and client-side protection need real-time market data
  for the symbol in your IBKR account.
* IBKR triggers broker stop orders in regular trading hours only.
* Client-side protection works only while the program runs and is connected.
* Confirming a new website account can take one e-mail to support; the website says so after you sign in.
