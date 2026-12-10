# Support

## Contact

* **E-mail:** brightspan.digital@gmail.com. We answer within two business days. For anything about a payment,
  include your **customer reference** (shown in your account on the website) and the **transaction ID**.
* **Problem reports:** you can also open an issue on this page's **Issues** tab (a free GitHub account is needed).

Please include:

* your Windows version (Settings → System → About) and whether you use TWS or IB Gateway, with its version;
* Paper or Live;
* what you did, what you expected and what happened, with the time and your time zone;
* a screenshot of any message.

## Keep private things private

Issues on GitHub are **public**. Do not post account numbers, e-mail addresses, passwords, recovery phrases, your
activation key, anything from `%LOCALAPPDATA%\ExecutionCockpit\license`, or log files. If logs would help, we will
ask you to send them by e-mail. They are in `%LOCALAPPDATA%\ExecutionCockpit\logs`.

Nobody from Execution Cockpit will ever ask for your passwords, wallet recovery phrase, private keys, identity
documents or the license folder.

## Security problems

If you find a security problem, do not describe it in a public issue: e-mail us.

## Before you report

* **Connect fails:** is TWS or IB Gateway running and logged in, with API socket clients enabled? Does Paper/Live
  in the Cockpit match the port (7497 / 7496)? Is another program using client ID 73?
* **Orders refused as read-only:** untick *Read-Only API* in the TWS API settings.
* **No prices, or quote-priced orders refuse:** the symbol needs a real-time market-data subscription in your
  IBKR account.
* **"No valid license on this computer":** start the trial or activate a key ([Licensing](LICENSING.md)). Exits
  keep working meanwhile.
* **A payment seems slow:** Bitcoin payments are credited after network confirmation. Do not send a second payment;
  e-mail us with your customer reference and the transaction ID.

More in the User Guide, section 12 "Troubleshooting" (Start menu → Execution Cockpit → User Guide).
