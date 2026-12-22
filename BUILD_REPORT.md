# Build report

Project: US Elections: The Midterm Effect.
Built: November 2, 2026 (local build only, nothing published, pushed,
posted, or signed into).
Folder: ~/workspace/us-elections-midterm-effect/

## December 21, 2026 update: November 2026 results added

This section records the results update. The sections below it describe
the original November 2, 2026 build and are kept as the build record.
Where a number below says 12 midterms, 1978 to 2022, or results pending,
that was true of the original build. The current project includes 2026.

What I changed:

- `data/processed/midterm_history.csv` now has 13 midterms, 1978 to
  2026. The new row is exactly: 2026, Donald Trump, R, 219, 175, -44,
  53, 44, -9, True, False, 49.1.
- `data/processed/house_division.csv` gained the 120th Congress row:
  120, 2027-2029, 260, 175, 0, 0, D.
- `data/processed/senate_division.csv` gained the 120th Congress row:
  120, 2027-2029, 54, 44, 2, 0, D. The dem column excludes independents,
  matching the existing convention, so the Democratic caucus is 54 plus
  2 independents, which is 56.
- `scripts/build_processed.py` now generates those rows, so the data
  rebuilds from the script. Rerunning it changed only the three CSVs
  above. `forecasts_2026.csv`, `stakes_2026.csv`, and `polls_2026.csv`
  are byte identical to the pre election versions. The October 2026
  forecasts and scenarios were kept untouched and labeled as the pre
  election record.
- `scripts/build_notebooks.py` was edited and the notebooks were
  regenerated from it, so script and notebooks stay in sync. Notebooks
  00, 02, 04, and 05 carry new text. Notebooks 01 and 03 are unchanged
  in content. Presidential history findings, including the wrong winner
  elections of 2000 and 2016, were not changed.
- Charts regenerated with 2026 in the data: c02_house_change,
  c02_senate_change, c02_house_seats_time, c02_senate_seats_time, and
  c05_history_vs_2026, in both `charts/` and `docs/charts/`. The c05
  chart now shows, for both chambers, the majority line, the October
  2026 forecast categories, the all toss-ups Democratic case, and the
  actual result. The c04 charts stay as the pre election record.
- `README.md`, `docs/index.html`, and `data/raw/PROVENANCE.md` were
  updated with the results, the recomputed headlines, and the sources.

The verified 2026 results used, exactly:

- All races called. Last House races: Louisiana runoffs, December 12,
  2026, called by the Associated Press for Republicans, Firment in
  LA-05 and Miguez in LA-06, a Republican flip.
- Final House: Democrats 260, Republicans 175.
- Final Senate: Democratic caucus 56 (54 Democrats plus 2 independents
  caucusing with them), Republicans 44.
- Democrats flipped both chambers. Republicans entered holding a
  trifecta and lost it.
- Senate: 35 seats up, Democrats won 22, Republicans won 13, net
  Democratic gain of 9, flipping North Carolina, South Carolina, Ohio,
  Kansas, Maine, Alaska, Mississippi, Texas, and Iowa.
- House popular vote, unofficial Cook Political Report tally: Democrats
  56.3 percent (67,260,538 votes), Republicans 42.1 percent (50,318,121
  votes). FEC certified national totals were not yet available as of
  December 21, 2026, so this is labeled unofficial everywhere.
- Turnout: preliminary estimate of about 49.1 percent of the voting
  eligible population, based on University of Florida Election Lab
  reporting. Labeled preliminary, not official.
- Governors: Democrats 30, Republicans 20. Democrats won 24 of 36 races.
- Status stated plainly in the project: all races called, state
  certification largely complete, FEC certified national vote totals
  not yet published.

Counting definition, documented so the numbers reconcile:
house_before and senate_before are the president party seats in the
Congress before the midterm, per the division tables. The 119th
Congress table shows House Republicans 219, Democrats 215, and 1 vacant,
and Senate Republicans 53, Democrats 45, and 2 other. The 2024 election
result was Republicans 220, Democrats 215, with one vacancy at convening
in the division table. So the president party House change is 175 minus
219, which is minus 44, while Democrats net plus 45, from 215 to 260.
In the Senate the Democratic caucus went from 47 to 56, a gain of 9,
matching the Republican change of minus 9.

Recomputed headlines, 1978 to 2026, 13 midterms: president party lost
House seats in 11 of 13, average change minus 22.92 (average loss 22.9),
median change minus 15. Senate: gained 3, even 2, lost 8, average
change minus 3.69. Trifectas: 7 entered, 6 lost, only Carter in 1978
kept his, and only 2002 created one. Worst House losses: 2010 minus 64,
1994 minus 54, 2026 minus 44, third worst. The old 1978 to 2022
findings are preserved in the project labeled as historical.

Forecast versus actual, with forecasts untouched: Cook House ratings as
reported October 30, 2026, were 222 Democratic categories, 195
Republican categories, and 18 toss-ups. Even if all toss-ups had gone
Democratic, the total would have been 240. The actual 260 Democrats
exceeded that case by 20 seats. Cook Senate ratings as reported October
6, 2026, were 47 Democratic aligned, 46 Republican, and 7 toss-ups. Even
if all toss-ups had gone Democratic, the total would have been 54. The
actual Democratic caucus of 56 exceeded that case by 2 seats. Democrats
needed a net gain of 4 in each chamber and got far more in both.

Sources cited in `data/raw/PROVENANCE.md`: Cook Political Report,
December 15, 2026; National Association of Counties analysis following
the Associated Press; Associated Press final calls of December 12, 2026,
as reported; and the turnout and popular vote caveat sources listed
there, with full URLs.

Uncertainty that remains: the House popular vote is an unofficial tally
until the FEC publishes certified national totals. Turnout at about 49.1
percent is a preliminary estimate and may be revised. Seat counts are
final as calls, with state certification largely complete, and the
120th Congress composition can still move with vacancies, special
elections, or party switches after convening.

Verification for this update: `scripts/build_processed.py` reran clean
and changed only the three intended CSVs. `scripts/build_notebooks.py`
regenerated the notebooks, and notebooks 00, 02, 04, and 05 were
re-executed end to end with the `us-elections` kernel with zero cell
errors. Notebooks 01 and 03 kept their executed outputs and also show
zero cell errors, so all 6 notebooks have zero errors. Notebook outputs
print the recomputed averages (House minus 22.9, Senate minus 3.69) and
the forecast versus actual gaps (20 House seats and 2 Senate seats
beyond the all toss-ups Democratic cases). Only the five intended chart
files changed in `charts/`, and copies were placed in `docs/charts/`.
The em-dash check across project files returned zero matches.

## What was delivered in the original November 2, 2026 build

- 6 Jupyter notebooks in `notebooks/`, each with a top pip install cell,
  each executed end to end with zero cell errors, using the `us-elections`
  kernel (project virtual environment, Python 3.12, pandas, matplotlib,
  nbconvert, ipykernel).
- 19 charts in `charts/` (requirement was at least 10).
- 16 processed CSVs in `data/processed/`.
- `README.md`, this file, `requirements.txt`, `.gitignore`,
  `data/raw/PROVENANCE.md`, `scripts/build_processed.py`,
  `scripts/build_notebooks.py`, `scripts/download_data.py`.

## Files used

Raw inputs (see `data/raw/PROVENANCE.md` for full details):

- `data/raw/president_1976_2024.csv`, MIT Election Lab, 514,108 bytes.
- `data/raw/senate_1976_2024.tab`, MIT Election Lab, 632,787 bytes,
  3,945 rows.
- `data/raw/house_1976_2024_mirror.csv`, keithpotz mirror, 4,229,898
  bytes, 33,805 rows.

Processed outputs:

- `presidential_national.csv` (13 elections), `presidential_state.csv`
  (663 state-years), `swing_states.csv` (13 rows).
- `house_winners.csv`, `house_seats.csv` (mirror cross check),
  `house_division.csv`, `senate_winners.csv` (841 state-years),
  `senate_division.csv`.
- `midterm_history.csv` (12 midterms, 1978 to 2022).
- `vetoes.csv`, `executive_orders.csv`, `judicial_confirmations.csv`,
  `shutdowns.csv`.
- `stakes_2026.csv`, `forecasts_2026.csv`, `polls_2026.csv`.

Charts (19): c01_popular_share, c01_popular_margin, c01_ev_vs_pop,
c01_turnout, c01_swing_states, c02_house_change, c02_senate_change,
c02_house_seats_time, c02_senate_seats_time, c03_vetoes,
c03_executive_orders, c03_judges, c03_shutdowns, c04_house_now,
c04_senate_up, c04_governors, c04_cook_house, c04_cook_senate,
c05_history_vs_2026.

## What ran

1. `scripts/build_processed.py` ran clean and printed verification
   output (MIT vs published gaps, mirror vs division table gaps,
   wrong winner check).
2. `scripts/build_notebooks.py` generated 6 notebooks (13, 16, 13, 13,
   17, and 5 cells).
3. `jupyter nbconvert --execute --inplace` ran all 6 notebooks with the
   `us-elections` kernel. Error scan after execution: zero cell errors
   in all 6 notebooks.
4. A final grep for the em-dash character across all project files
   (excluding the virtual environment) returned zero matches.

## What failed or was approximated

1. **MIT House file download blocked.** The Dataverse API refused
   file 13592823 with a guestbook response requirement. The partially
   saved 122 byte error file was deleted. Fallback used: the
   keithpotz/Election-Prediction mirror, verified against the official
   party division table (see next item).
2. **House mirror parsing.** The mirror wraps every data line in double
   quotes with backslash escaped inner quotes, which breaks normal CSV
   parsing. The build script parses it by position instead. Only the
   candidate field can contain commas or quotes, so the parse is safe
   for seat counts.
3. **House mirror gaps.** Mirror seat counts differ from the official
   division table by 0 to 4 seats in most years, by 9 Republican seats
   in 1996, and by 4 seats in 2010. The 1996 gap is fully explained: the
   mirror holds only 20 of 30 Texas districts in 1996, because a court
   ordered redistricting moved 10 Texas races into a special process
   the mirror codes separately. Consequence: the midterm series uses
   the official division table, not the mirror. The mirror file is kept
   as a cross check.
4. **House Clerk page blocked.** clerk.house.gov/member_info/partyDiv.aspx
   returned HTTP 403. It was not retried. The Wikipedia party divisions
   table (which compiles Clerk data) was used instead for House seats.
5. **MIT totals vs published totals.** MIT national totals differ from
   published candidate totals by under 0.1 percent (2020 Democrat
   -14,593 votes, Republican -7,829 votes; 2024 Democrat -1,617 votes,
   Republican -988 votes). Cause: write in handling and certification
   vintages. The analysis uses MIT totals consistently.
6. **2020 turnout vintage.** The Wikipedia table gives 65.28 percent
   for 2020, its state table implies 65.99 percent, and another
   University of Florida series gives 66.4 percent. The project uses
   65.28 percent (the Wikipedia table value) consistently and does not
   mix vintages. The 2024 figure (64.30 percent) is a provisional
   University of Florida estimate dated March 2, 2026, and is labeled
   as provisional.
7. **Forecast attribution.** Cook and Sabato ratings are paywalled at
   the source. All Cook and Sabato numbers in this project come from
   secondary reports of those ratings and are attributed that way, with
   dates, in the notebooks. They are never presented as directly
   observed Cook or Sabato pages.
8. **Governor toss-ups.** Sources conflict (5 vs 3 Cook toss-ups). No
   single governor toss-up number is presented.
9. **Shutdown day count.** The December 2018 to January 2019 shutdown is
   charted as 35 days (the commonly reported figure). CRS counts 34
   full days without budget authority. The difference is noted in the
   provenance file.
10. **February 2018 lapse.** The February 9, 2018 funding lapse lasted
    under 1 day. It is mentioned in chapter 03 but not charted as a
    full day shutdown.
11. **Trump second term indicators.** Vetoes (2 so far), executive
    orders (about 130 or more through May 2026, provisional), and
    judicial confirmations (34 as of late March 2026) are in progress.
    They are noted in text and excluded from the completed term charts.

## What was cut, and why

1. **Bills enacted (public laws) per Congress.** Planned as the
   cleanest measure of legislative output for chapter 03. No clean,
   verified per Congress table was secured during the build. Cut rather
   than guessed. Chapter 03 uses vetoes, executive orders,
   confirmations, and shutdowns instead, and names the cut.
2. **House seat map.** No map is included. A map would need district
   shapefiles and would add little to the seat count story. The
   project never fakes a map.
3. **District level 2026 race ratings.** Chapter 04 presents aggregate
   forecast categories (for example, 18 House toss-ups) rather than a
   district by district list, because individual race ratings change
   frequently and the aggregate is what the secondary reports verified.
4. **Governor toss-up count.** Cut for the reason in item 8 above.
5. **A single 2026 prediction.** Cut by design. In the original build
   the project presented scenarios neutrally and labeled the results
   section as pending. In the December 21, 2026 update the results were
   filled in and the scenarios were kept as the pre election record.

## What could not be verified

- The exact Cook and Sabato rating pages (paywalled; secondary reports
  used instead, attributed as such).
- The current House composition snapshot beyond November 2, 2026
  trackers (218 Republicans seated, 214 Democrats seated, 1 independent,
  2 vacant). Later vacancies or special election results would change
  these numbers.
- Whether the 2026 Senate toss-up races named in some secondary
  summaries match Cook's own list (the project therefore reports the
  count, 7, not a definitive race list).

## Em-dash check

The em-dash character is banned from this project. Every project file
was checked before finishing the original build. Result: zero matches
(excluding the virtual environment directory, which is not project
content). The check was run again for the December 21, 2026 update,
including README.md and docs/index.html, with the same result. See the
verification line in the update section above.
