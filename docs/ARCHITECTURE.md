# Architecture

One Python process serves the whole shop over the local network. It is small to run (one PC, no
database server, no cloud) but is built so that results, files and decisions are never lost.

```mermaid
flowchart LR
  subgraph Browser["Browser (shop floor, engineering, purchasing)"]
    UI["Pages: Jinja + plain JS<br/>tables, dialogs, guided tour"]
  end
  subgraph Server["SMT Portal (Python, Flask, Waitress / Cheroot https)"]
    Auth["Sign-in, roles,<br/>14 activities, Origin check"]
    Routes["Routes per tool"]
    Jobs["Background jobs<br/>progress, cancel"]
    subgraph Core["Core libraries"]
      OPT["Binary program decoder"]
      BOM["BOM normalizer<br/>3 layouts, column learning"]
      Q["Quote engine<br/>cheapest / vendor priority"]
      Plan["Changeover + common parts"]
      Rec["Recipe readers<br/>printer binary, oven Access DB"]
    end
    Store[("SQLite: results, activity log,<br/>quotes, users, parts library,<br/>machines and run records")]
    Files[("Copies of every input and output<br/>with SHA-256")]
  end
  Net["Network shares:<br/>machine programs, customer folders"]
  APIs["Distributor APIs:<br/>Mouser, DigiKey, Newark, TTI, Arrow"]
  UI --> Auth --> Routes --> Jobs --> Core
  Core --> Store
  Jobs --> Files
  OPT --> Net
  Rec --> Net
  Q --> APIs
```

## Main pieces

| Piece | What it does |
|---|---|
| **Jobs** | Every tool run is a background job with live progress (folders searched, programs seen, matches) and a Cancel button, so a 10,000-folder search never times out the browser. A finished job is stored with its full result, so its page and downloads open again after a restart, by link, for a year. |
| **Program decoder** | Reads the machine's binary program: board, arrays (panels), fiducials, parts, placements and feeders. It merges split programs (PART1 / PART2) and finds TOP / BOTTOM from the file name or the board inside. Its output is compared with real machine exports in the tests. |
| **Folder search** | Searches thousands of network folders in parallel and skips folders not changed lately. A cache of folder listings makes repeat searches fast. |
| **BOM normalizer** | Detects the layout (ERP report, table with a header row, reference list), finds the columns by name or by content, expands reference ranges (`R5-R7`), merges alternate rows, and classifies the mount type and footprint. Nothing is dropped: lines that are not parts are kept with their row numbers. |
| **Parts library** | Learns the mount type and footprint of each part from every BOM and quote. A person's choice always wins over what was learned. |
| **Quote engine** | Asks each vendor once per part for all quantities, in parallel. It normalizes the answers (stock, factory stock, warehouses abroad, on-order dates, price breaks, packaging fees, tariffs, life cycle, MSL), then chooses per part and quantity. It reuses earlier answers for a few days where the vendor's terms allow it, and never where they forbid it. |
| **Activity log** | Who did what, from which computer, with which files (copied and fingerprinted) and which files were made. Any input can be downloaded again or re-run. |
| **Machines and run records** | A database with a schema version and foreign keys holds lines, machines, their recipe folders and the names of the settings. Each run record copies the settings of the recipes used into its own rows, so a later change on a machine never changes history. Comparing two records gives the differences by name. The machine folders are only ever read. |
| **Stencil list** | A two-way sync with the shop's Excel file: a three-way merge against the last state both agreed on, and a retry when the file is open in Excel. |

## Security

- **People:** personal logins and sessions that end everywhere on a password change. 14 activities grouped
  in 4 roles, with per-person overrides. Pages and API calls check the activity, and prices are hidden from
  people without "See prices".
- **Connection and requests:** https with a self-signed certificate the browsers are taught to trust, and
  an Origin check on every form sent over plain http.
- **Secrets:** vendor API keys are stored encrypted and never shown again.
- **Files:** the server reads only folders on an allow-list. Excel and CSV exports cannot carry formulas
  (formula injection).
- **Fair use:** API calls are counted per vendor per day, against each vendor's limits.

## Running it

- **On site:** one Windows PC on the shop network. A scheduled task starts it at boot.
- **Releases:** `update_live.bat` pulls the tested version into the live folder and restarts it. A second
  copy on another port is for testing.
- **Backups:** a nightly copy, one folder per weekday, so the last 7 days are kept. The Settings page turns
  red when the last backup is more than 2 days old, and a restore script puts a backup back.
