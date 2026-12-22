# Engineering highlights

Seven problems from this project, each with its context, the hard part, and what I built.

## 1. Decoding an undocumented binary machine format

**Context:** the pick-and-place machine stores each program as a binary file. The feeder setup the
operators needed could only be exported by hand, one side at a time, on the machine's own PC.

**Hard part:** the format has no documentation. Programs contain panels of many PCBs, skipped positions,
split programs (PART1 / PART2) and several feeder types (tape, stick, tray).

**What I built:** a decoder for the board, arrays, fiducials, parts, placements and feeders. It is checked
**byte for byte** against real exports from the machine. On top of it sits a search that finds the newest
TOP and BOTTOM program of a job across thousands of network folders in seconds. People can skip single
PCBs of a panel, and the totals update without touching the program file.

## 2. One layout for any bill of materials

**Context:** every customer sends BOMs in another layout: ERP text reports, CAD and PLM exports, Excel
files with title lines above the header, alternate parts on extra rows, references wrapped onto the next
row.

**What I built:** a normalizer that detects the layout, finds columns by name and by content (a column
called "Parts" full of `C1, C2` is the references), expands ranges and merges alternates. It also checks
quantity against references, references used twice, missing part numbers, and the chip size in the
description against the size in the MPN.

**Learning:** the first time a column layout appears, the page asks the user to confirm what each column
is. The answer is remembered for that layout and that customer, so the next BOM of the same kind needs no
question. It was checked against hand-made reference BOMs from production; most were identical.

## 3. Quoting against five distributor APIs

**Context:** pricing a BOM meant searching each part at several distributors by hand.

**Hard part:** five APIs, five data models: price breaks, packaging fees, stock spread over the US, abroad,
the factory and on order, lead times that say "0" when unknown, tariffs that only some vendors report,
currencies, marketplace offers that are not really in stock, and different terms on caching answers.

**What I built:**
- Every offer is normalized into one model, and each vendor is asked once per part for all quantities, in
  parallel.
- Per part and quantity, it chooses the **cheapest** or follows a **vendor priority**; both are shown side
  by side.
- It flags what needs a person: not found, obsolete, short, long lead time, moisture-sensitive, X-ray or
  no-wash parts.
- People can fix a line by hand without asking the vendors again, or re-quote only the parts they choose.
- A customer-price calculator sits on top.

## 4. An email that wins the quote

**Context:** after a quote, someone had to write the customer an email about problem parts. Saying too
little is risky; saying too much hurts the deal.

**What I built:** rules that sort every alert into three groups:
- **needs the customer's OK:** another part than the BOM's first one, obsolete, not found, parts they supply;
- **good to say:** hard-to-find parts sourced with inspection, shortages with the longest lead time;
- **keep for later:** costs, vendors, tariffs, minimum orders, never in the email.

The draft is editable, with copy and open-in-mail buttons.

## 5. Security for a shop-floor app

It began as an open tool on a trusted network. I added the security step by step, each change with tests:
- personal logins and sessions, and 14 activities in 4 roles with per-person overrides;
- prices hidden from people without "See prices";
- https and an Origin check;
- encrypted API keys;
- a folder allow-list, safe Excel and CSV exports;
- fair per-vendor API limits.

I also did a security review of my own app, from the side of someone trying to break it, ranked the
findings, and fixed them in priority order.

## 6. Never lose a result

- Every run is stored with its full result and keeps its link for a year.
- Every input file is copied and fingerprinted (SHA-256), so "which file did we use?" always has an
  answer.
- There are nightly backups with a restore script, and the app warns when the backup gets old.

## 7. What the machines were set to on that day

**Context:** when a defect shows up weeks later, the question is what the printer and the oven were set to
on that run. The answer used to be on the machines' own PCs, and it was overwritten by the next change.

**Hard part:** two undocumented formats. The stencil printer's program is a stream of numbered binary
records (numbers, text and embedded fiducial pictures). The oven's recipe is an Access database with one
row per channel. The meaning of each number had to be confirmed against the machines' own screens.

**What I built:** readers for both formats that work on a copy of the file. A machine master where every
number gets a name, unit and group, all editable in the app. And a run record per work order that copies
the settings in when the run starts. The record page shows the oven zones as a heat strip and lists
everything that changed since the run before, by name. Values that have no name yet can be named with
one click, and the name then applies to every recipe of that kind.

## 8. Help that stays in step with the app

- Every page has a help panel and a guided tour.
- The tour points at marked elements of the page.
- A test checks that every tour step still points at an element that exists, so renaming a button breaks
  the build, not the tour.
- The help never names a tool the person may not use.
