# CPSC 482 — Team 13 Final Project

Media consumption dataset, Tableau-ready wrangled workbook, and starter Tableau workbook for **CPSC 482 Team 13**.

## Repository Contents

* **`CPSC 482 Final Team 13 Project Data - Tableau Ready.xlsx`** — Main data source for Tableau:
  * **`Formatted Final Data`** (309 rows): Cleaned `Date`, `Time`, combined `DateTime`, `Duration (min)`, standardized `Media Category` (9 categories), `Media Detail` (genre/title/platform), `Time of Day` (6 equal 4-hour blocks), `Focus Level`, `# of People Present`, `Change in Mood`, and `Ads Present?`.
  * **`Date Scaffold`** (230 rows): Every date (`2026-10-05` to `2026-11-19`) × all 5 group members.
  * **`Time Block Scaffold`** (1,380 rows): Every date × all 5 group members × all 6 4-hour `Time of Day` blocks, with `Block Order` (`1`–`6`) and `In Member Logging Window` (`Yes`/`No`).
  * Individual raw member sheets (`Milan`, `Aria`, `Anya`, `Amir`, `Jacob`).
* **`CPSC 482 Final Team 13 Project Data.xlsx`** — Original unmodified workbook.
* **`final  project.twb`** — Starter Tableau workbook with calculated fields and calendar/time-block views.

---

## Getting Started in Tableau

1. Clone this repository:
   ```bash
   git clone https://github.com/tandanya/cpsc482-team13-final-project.git
   ```
2. Open `final  project.twb` in **Tableau Public** or **Tableau Desktop**.
3. If Tableau prompts for the data file location, point it to your local copy of `CPSC 482 Final Team 13 Project Data - Tableau Ready.xlsx`.

### Recommended Relationship (for Gap / Calendar Analysis)
Relate **`Time Block Scaffold`** (left) → **`Formatted Final Data`** (right) on all 3 fields:
* `Scaffold Date` = `Date`
* `Scaffold Member` = `Group Member`
* `Scaffold Time of Day` = `Time of Day`

### Key Calculated Fields
* **Day of Week:** `DATENAME('weekday', [Date])`
* **Group Size:** `<= 1` → `Solo`, `2–4` → `Small Group (2–4)`, `5+` → `Large Group (5+)`, `NULL` → `Unknown`
* **Activity Status:** `IF COUNT([DateTime]) = 0 THEN "No Media Logged" ELSE "Media Logged" END`

---

## How to Contribute (Group Workflow)

Because `.xlsx` and `.twb` files are hard to auto-merge in Git, follow this workflow to avoid overwriting each other's work:

1. **Create your own branch** (or fork the repo and open a Pull Request):
   ```bash
   git checkout -b <your-name>/<feature-or-chart>
   ```
2. **Save your Tableau work as a separate workbook** while iterating (e.g., `charts_<your-name>.twb`) so we can combine sheets cleanly without merge conflicts.
3. **Commit and push** your changes:
   ```bash
   git add .
   git commit -m "Add <chart/analysis description>"
   git push -u origin <your-name>/<feature-or-chart>
   ```
4. **Open a Pull Request** on GitHub to merge into `main`.
