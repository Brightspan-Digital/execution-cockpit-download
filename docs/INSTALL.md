# Installing Execution Cockpit 1.0.1

About 5 minutes. No administrator rights, and nothing else to install: no Python, Git or other tools.

## Before you start

* Windows 10 or 11, 64-bit, about 300 MB free disk space, a screen at least 1280 pixels wide.
* An Interactive Brokers account, and TWS or IB Gateway on the same computer. We recommend practising with an
  IBKR **Paper** account first.

## 1. Download

Download `ExecutionCockpit-1.0.1-Setup.exe` (40.9 MB) with **Download for Windows** on
[executioncockpit.pages.dev](https://executioncockpit.pages.dev), or from the
[release page](https://github.com/Brightspan-Digital/execution-cockpit-download/releases/tag/v1.0.1). Do not run copies from anywhere else.

## 2. Check the download (recommended)

Open PowerShell (Start menu → type *PowerShell*) and run:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\ExecutionCockpit-1.0.1-Setup.exe"
```

The `Hash` value must be exactly:

```
0D730A91A5EDC99DD454666F6C4ED7979CCB7C77FF17D26D231BB0291C5A81BA
```

(PowerShell shows it in capitals; the website and `SHA256SUMS.txt` show the same value in lower case.) If it
differs, do not run the file: download it again from the official page.

## 3. Run the installer

1. Double-click the installer.
2. Windows may show **"Windows protected your PC"** (SmartScreen), because the installer is not code-signed yet
   and its publisher shows as unknown. **If the checksum in step 2 matched**, click **More info → Run anyway**.
   Never do this for a file you have not checked.
3. The installer's pages:
   * **Welcome**: close Execution Cockpit first if it is running.
   * **License Agreement**: a short summary. **View License Agreement** opens the complete agreement in your web
     browser. Tick **I have read and accept the License Agreement**, then click **Next**. The same agreement is
     published on the website and [here](LICENSE-AGREEMENT.md).
   * **Choose Components**: the program (always) and a desktop shortcut (untick it if you do not want one).
   * **Choose Install Location**: keep `%LOCALAPPDATA%\Programs\Execution Cockpit`, your own user folder, so no
     administrator rights are needed.
   * **Completing**: *Start Execution Cockpit* and *Open the User Guide*.

The Start menu then has an **Execution Cockpit** folder with *Execution Cockpit*, *User Guide* and
*Uninstall Execution Cockpit*. Installing is for your Windows user only.

If your antivirus program blocks the installer, first check the SHA-256 (step 2). New programs without a code
signature are sometimes flagged by mistake. Please tell us ([Support](SUPPORT.md)) and do not turn off your
antivirus.

## 4. Prepare TWS or IB Gateway (once)

In TWS: **File (or Edit) → Global Configuration → API → Settings**:

* tick **Enable ActiveX and Socket Clients**;
* untick **Read-Only API** (the Cockpit places orders);
* socket port **7497** for Paper or **7496** for Live (the TWS defaults);
* keep **Allow connections from localhost only** ticked. Apply and OK.

IB Gateway uses ports 4002 / 4001 by default. Set them to 7497 (Paper) or 7496 (Live) in **Configure → Settings →
API → Settings**. Execution Cockpit connects with API client ID **73**, so give any other API program a different ID.

## 5. First start

1. Start Execution Cockpit from the Start menu or the desktop shortcut.
2. Choose **Paper** or **Live** to match the TWS you logged in to, then click **Connect**.
3. If it asks for your trading account, use **SET UP ACCOUNT…** and pick the account it should trade.
4. Start the free trial or activate your license: [Licensing and activation](LICENSING.md).

## Updating

Close Execution Cockpit (make sure no order is in flight), run the new installer and keep the same install location.
Your settings, accounts, hotkeys, safety records and license stay as they were.

## Uninstalling

**Settings → Apps → Installed apps → Execution Cockpit → Uninstall**, or Start menu → Execution Cockpit →
*Uninstall Execution Cockpit*. This removes the program and its shortcuts. It keeps your data in
`%LOCALAPPDATA%\ExecutionCockpit` (settings, safety records, logs and this computer's license), so a reinstall
continues where you left off. Delete that folder by hand only if you want to remove everything, and only when you
have no open positions.

The full User Guide is installed with the program (Start menu → Execution Cockpit → User Guide).
