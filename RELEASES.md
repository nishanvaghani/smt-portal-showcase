# Release history

A short, public version of the project's changelog (40+ releases). Newest first.

| Version | Date | What shipped |
|---|---|---|
| 3.21.4 | 2026-12-24 | **Jobs placed in parts:** one print, PART1 on one pick and place machine, PART2 on the next. The part is read from the file names however it is written, each machine gets its own part's program, and the run shows Part 1 / Part 2. The run list shows the machine under each recipe, a click away from every run on it. |
| 3.21.3 | 2026-12-24 | **Forgot-password help** on the sign-in page, and a form sent after being signed out returns to its own page after signing in, instead of an error. |
| 3.21.1–3.21.2 | 2026-12-23 | **Two code reviews, 35 fixes, each with a test written first:** file reads limited to what a search found (key files and databases never), saving to shared folders behind its own permission, sign-in lockout per PC. Quote money: decimal commas and odd quantities refused, partial vendor answers kept, a warning before a customer quote with unpriced parts goes out. Stencil list copied before every write. A silent network connection no longer stalls the server. Start-up task with no time limit and restart on crash; the update script stops safely when a step fails. |
| 3.21 | 2026-12-22 | **Trace search and problem history:** find every work order by stencil, recipe, program, machine, days or note words, and download it as CSV. Notes can be tagged with a problem type and how it was fixed, and the next run of the job shows its past problems up front. A warning when a recipe was saved again on the machine since the last run. The pick-and-place machines' own production logs show what each run made, and which runs still have no record. |
| 3.20 | 2026-12-22 | **Run records:** one record per work order, with the printer and oven settings copied in at that moment, the pick-and-place programs, stencil and notes. Machines from any line. The page shows what changed since the run before. Customer and project come from the machines' folders. |
| 3.19 | 2026-12-22 | **Recipe viewer:** find a machine's recipe and read its settings by name (oven zones as a heat strip, printer speeds and pressures). Unknown values can be named with one click. |
| 3.18 | 2026-12-22 | **Machines page:** lines, machines, their recipe folders and the names of their settings, in a versioned database with foreign keys. |
| 3.17 | 2026-12-22 | **Tariff from checkout:** a distributor that shows the tariff only at checkout gets a cart button and a way to spread the checkout total over the lines that carry it. |
| 3.16 | 2026-12-21 | Plain http on the https port redirected to https (old bookmarks keep working). **Help on every page:** a ? panel and a guided tour offered on the first visit. "Keep for later" in the customer email regrouped by topic and part, with part numbers. |
| 3.15 | 2026-12-21 | **Customer email from the quote** (only what wins or protects the deal). **Wider market:** find parts nobody stocks, with approved substitutes. Quote or skip single lines. |
| 3.14 | 2026-12-18 | **Permissions per activity:** 13 activities, 4 roles, per-person overrides; prices hidden without "See prices". One look on every page. Obsolete parts flagged with a replacement. |
| 3.13 | 2026-12-18 | **Personal logins**, https, encrypted vendor API keys, fair per-vendor API limits. |
| 3.12 | 2026-12-18 | **Compare two machine programs** before choosing one. Excel and CSV exports protected against formula injection. |
| 3.11 | 2026-12-16/17 | **Quote home page** in sections. Origin check on forms over http. Nightly backups with a restore script; the app warns when the last backup is old. |
| 3.10 | 2026-12-16 | **Cheapest vs. vendor priority** quoting, compared side by side. Part data: X-ray, no wash, moisture (MSL), pins. Ships-from per offer. Column-layout learning for BOMs. |
| 3.9 | 2026-12-10/12 | One-click distributor cart. Choose a vendor or tariff per line by hand. Date format and time zone for the whole app. |
| 3.8 | 2026-12-10 | **Customer price** (markup, assembly rates, setup, margin). Exact tariffs from a vendor cart. API use counted per vendor. |
| 3.5 - 3.7 | 2026-12-09/10 | **Quoting** grows to Mouser, DigiKey, Newark, Arrow and TTI. Several quantities in one quote, price-break tips, cheaper alternates. |
| 3.0 - 3.4 | 2026-12-07/09 | **Portal redesign:** a tool per page in the order of the work, a dashboard, project pages, stored results with links that keep working, the activity log with file fingerprints, the parts library, AOI files, the stencil list in sync with Excel. |
| 2.x and before | to 2026-12-05 | Feeder setup from binary machine programs, project search over network folders, BOM normalizing, SMT program files (scrubbed BOM and XY), next-job changeover, common parts. |
