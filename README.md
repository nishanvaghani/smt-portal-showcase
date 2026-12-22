# SMT Portal: a production web app for an electronics factory

I designed and built **SMT Portal**, the internal web app a surface-mount (SMT) electronics assembly
shop uses every day. It turns customer files and machine programs into what the shop floor, engineering
and purchasing need. Before it, people did this by hand in Excel and in the machine software, and that
took hours per job.

> **The source code is private** (it belongs to the company I built it for, which stays unnamed here).
> This repository describes what the system does and how it is built. Every screenshot uses **made-up
> data**: an invented customer, a fake distributor and common public part numbers.
> Code walkthrough on request.
> Private repository: `nishanvaghani/smt-portal`.

![Quote result](screenshots/quote.png)

## What it does

| Area | What the tool does |
|---|---|
| **Machine programs** | Decodes the pick-and-place machine's **binary program files** (.OPT / .PCB) and writes the feeder setup for each side of a board. Finds the newest TOP and BOTTOM program of a job across thousands of folders on the network. |
| **BOM normalizing** | Reads **any** customer bill of materials (ERP reports, CAD and PLM exports, Excel, CSV, pasted cells) and gives it one clean layout. Checks quantities against references, duplicates, missing part numbers and size mismatches. It **learns** each new column layout after one confirmation. |
| **Quoting** | Asks **five distributor APIs** (Mouser, DigiKey, Newark, TTI, Arrow) for stock, price breaks, lead time and tariffs. Picks the cheapest or the preferred vendor per part, and works out the price per board and the customer price. |
| **Customer email** | Writes the customer email from the quote. It includes only what wins the deal or protects the company: obsolete parts, substitutes that need the customer's OK, parts the customer supplies. Costs and vendors stay internal. |
| **Line planning** | Next-job changeover lists (unload / keep / load), and the parts that several jobs share so their feeders can stay on the machine. |
| **Production files** | Scrubbed BOM, XY placement files and AOI inspection files, written straight into the customer's project folder. |
| **Machine traceability** | Reads the stencil printer's **binary programs** and the reflow oven's recipes (an Access database) straight from the machines' folders. Each work order gets a **run record**: the settings copied in at that moment, the pick-and-place programs, the stencil and notes. The page then shows what changed since the run before (oven zones, print speed, recipe, machines). A trace search finds every work order by stencil, recipe, machine, days or problem type, and notes record each problem with how it was fixed, shown again when the job next runs. |
| **Records** | Every run is logged: who, which input files (SHA-256 fingerprints), which files were made. Each result has a link that keeps working, plus dashboards, a project history and a stencil inventory kept the same as the shop's Excel file in both directions. |
| **Access** | Personal logins, 14 activities in 4 roles with per-person overrides, prices hidden from people without "See prices", https, and encrypted API keys. |
| **Onboarding** | A **?** help panel and a guided tour on every page, offered on the first visit. |

<table>
<tr><td><img src="screenshots/bom-result.png" alt="BOM result"></td><td><img src="screenshots/customer-notes.png" alt="Customer notes"></td></tr>
<tr><td align="center">A BOM read into one layout. A new column layout is confirmed once.</td><td align="center">The customer email, written from the quote.</td></tr>
<tr><td><img src="screenshots/users-permissions.png" alt="Users and permissions"></td><td><img src="screenshots/guided-tour.png" alt="Guided tour"></td></tr>
<tr><td align="center">Roles and per-person activities.</td><td align="center">The guided tour on a quote.</td></tr>
<tr><td colspan="2"><img src="screenshots/run-record.png" alt="Run record"></td></tr>
<tr><td colspan="2" align="center">A run record: the machines used and what changed since the run before (made-up customer).</td></tr>
</table>

## How it is built

- **Backend:** Python, Flask, Waitress / Cheroot (https), SQLite (results, quotes, users, parts library,
  activity log), background jobs with live progress and cancel.
- **Frontend:** server-rendered Jinja templates and plain JavaScript and CSS, with no frameworks. Sortable
  and filterable tables, dialogs, the guided-tour engine, print layouts.
- **Integrations:** five distributor REST APIs (OAuth and API keys, retries, rate limits per vendor, answer
  caching where the terms allow it), Excel in and out (openpyxl / xlrd), network shares.
- **Size:** about 13,800 lines of Python, 4,200 lines of templates, 2,100 lines of JavaScript and CSS.
- **Quality:** 360+ automated tests (pytest). Each feature is written test-first, and the machine-file
  decoder is checked against real machine exports.
- **Operations:** runs on a Windows PC on the shop network, with one-click releases, nightly backups with a
  restore script, an auto-start task, and a separate test instance next to the live one.

More detail: [Architecture](docs/ARCHITECTURE.md) · [Engineering highlights](docs/ENGINEERING.md) ·
[How I build with AI agents](docs/AI-WORKFLOW.md) · [Release history](RELEASES.md)

## What this project shows

- **Learning a new field fast and building for it:** SMT assembly, BOMs, distributor pricing, tariffs and
  moisture-sensitive parts, turned into software that the people doing the work use every day.
- **Hard parsing:** an undocumented binary format; BOMs in dozens of layouts.
- **Integrating with outside systems:** five vendor APIs, each with its own data model and limits.
- **Security in a real setting:** logins, permissions, https, encrypted secrets, path allow-lists,
  safe Excel export (formula injection), CSRF / Origin checks.
- **AI-assisted engineering with discipline:** coding agents work under written rules, test-first, with
  screenshot design reviews and release notes for every change.

## About me

**Nishan Vaghani**, software developer and AI engineer. I build tools that people use in their daily work,
and I use AI coding agents to ship them fast without lowering quality.

[LinkedIn](https://www.linkedin.com/in/nishan-vaghani)
