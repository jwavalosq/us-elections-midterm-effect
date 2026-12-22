# Data provenance

Every raw file used by this project, where it came from, and what was
done with it. Accessed November 2, 2026, unless noted otherwise. The
November 2026 results section at the end of this file was added in the
December 21, 2026 update.

## Downloaded files

### president_1976_2024.csv (514,108 bytes)

MIT Election Data and Science Lab, Harvard Dataverse, DOI
10.7910/DVN/42MVDX, file ID 13887042, license CC0 1.0. State level
presidential votes, 1976 to 2024. Columns include year, state, candidate,
party_detailed, party_simplified, candidatevotes, totalvotes.

Used for: national popular vote totals by party, state margins, swing
state counts, and the wrong winner check (2000 and 2016).

Verification: MIT national totals differ from published candidate totals
by under 0.1 percent (2020: Democrat gap -14,593 votes, Republican gap
-7,829 votes; 2024: Democrat gap -1,617 votes, Republican gap -988
votes). The gaps come from write in handling and certification vintages.
The analysis uses MIT totals consistently.

### senate_1976_2024.tab (632,787 bytes, 3,945 rows)

MIT Election Data and Science Lab, Harvard Dataverse, DOI
10.7910/DVN/PEJ5QU, file ID 13887039, license CC0 1.0. State level Senate
votes, 1976 to 2024, including special elections and runoffs.

Used for: Senate race winners by state and year (senate_winners.csv).
Chamber totals come from the Senate party division table below, not from
this file, because the file has no winner flag and runoff timing
complicates aggregation.

### house_1976_2024_mirror.csv (4,229,898 bytes, 33,805 rows)

Mirror of the MIT House file, from the keithpotz/Election-Prediction
GitHub repository, path src/data/polling_data/house_1976_2024.csv.
The MIT House file itself (Harvard Dataverse DOI 10.7910/DVN/IG0UN2,
file ID 13592823) could not be downloaded directly because the Dataverse
API refused the request with a guestbook response requirement (guestbook
ID 458). The partially saved error file (122 bytes) was deleted.

Quirk: every data line in the mirror is wrapped in double quotes, and
candidate names carry backslash escaped quotes and commas. Normal CSV
parsing fails on it. The build script therefore parses it by position:
fields 0 to 10 are fixed, the candidate is everything between field 11
and the last 8 fields, and the last 8 fields are fixed. Only the
candidate field can contain commas or quotes.

Used for: House seat counts by election (house_seats.csv) as a cross
check. The midterm series itself uses the official party division table
below, because the mirror misses 10 Texas districts in 1996 (a court
ordered redistricting moved those races into a special process the
mirror codes separately) and differs by up to 4 seats in 2010. Mirror vs
division table gaps are 0 to 4 seats in all other years.

## Hand verified tables (entered in scripts/build_processed.py)

### Senate party divisions

Source: senate.gov, history party divisions page
(senate.gov/history/partydiv.htm). Start of Congress counts, 95th to
119th Congress. Used for Senate before and after every midterm. The
120th Congress row (54 Democrats, 44 Republicans, 2 other, 0 vacant,
majority D) comes from the November 2026 results section below. The dem
column counts Democrats only and excludes the 2 independents, matching
the existing column convention, so the Democratic caucus is 54 plus 2,
which is 56.

### House party divisions

Source: Wikipedia, "Party divisions of United States Congresses", which
compiles Clerk of the House data. Snapshot per Congress, 95th to 119th.
Used for House before and after every midterm. The House Clerk's own
party division page returned HTTP 403 during the build and was not
retried. The 120th Congress row (260 Democrats, 175 Republicans, 0
other, 0 vacant, majority D) comes from the November 2026 results
section below.

Note on the 119th Congress: the division table snapshot shows 215
Democrats, 219 Republicans, 1 vacant. The current composition used in
chapter 04 (218 seated Republicans, 214 seated Democrats, 1 independent,
2 vacant, as of November 2, 2026) comes from House trackers and reflects
later vacancies and the independent member. The two snapshots differ
because they are taken at different dates.

### Electoral College votes

Source: Federal Election Commission, official presidential general
election results, 1976 to 2024. Totals: 1976 Carter 297, Ford 240, 1
faithless; 1980 Reagan 489, Carter 49; 1984 Reagan 525, Mondale 13; 1988
Bush 426, Dukakis 111, 1 faithless; 1992 Clinton 370, Bush 168; 1996
Clinton 379, Dole 159; 2000 Bush 271, Gore 266, 1 abstention; 2004 Bush
286, Kerry 251, 1 faithless; 2008 Obama 365, McCain 173; 2012 Obama 332,
Romney 206; 2016 Trump 304, Clinton 227, 7 faithless; 2020 Biden 306,
Trump 232; 2024 Trump 312, Harris 226.

### Turnout

Source: University of Florida Election Lab (Michael McDonald), voting
eligible population turnout, via Wikipedia, "Voter turnout in United
States presidential elections". Presidential: 1980 58.49, 1984 55.25,
1988 52.76, 1992 58.22, 1996 51.73, 2000 54.24, 2004 60.13, 2008 61.60,
2012 58.05, 2016 59.18, 2020 65.28, 2024 64.30 (provisional estimate,
March 2, 2026). Midterm: 2014 36.7, 2018 50.1, 2022 46.1 (Election Lab
version 1.4 series), and 2026 about 49.1, a preliminary estimate based
on University of Florida Election Lab reporting, added December 21,
2026. The 2026 figure is preliminary, not an official final figure, and
is labeled that way in the project. Vintage note: other versions of the 2020 series
report 65.99 or 66.4 percent. This project uses one series (the Wikipedia
table values) consistently and does not mix vintages.

### Presidential vetoes

Source: American Presidency Project, presidential vetoes table, data
through January 8, 2026. Totals (regular plus pocket, overrides in
parentheses): Carter 31 (2), Reagan 78 (9), George H. W. Bush 44 (1),
Clinton 37 (2), George W. Bush 12 (4), Obama 12 (1), Trump first term 10
(1), Biden 13 (0). Trump second term: 2 so far in the 119th Congress,
not charted as a final total.

### Executive orders

Source: Federal Register disposition tables, via Competitive Enterprise
Institute tables. Totals: Carter 320, Reagan 381, George H. W. Bush 166,
Clinton 364, George W. Bush 291, Obama 276, Trump first term 220, Biden
162 (77 in 2021, 29 in 2022, 24 in 2023, 19 in 2024, 13 in 2025). Trump
second term: about 130 or more through May 2026, provisional only, not
charted as a final total.

### Judicial confirmations

Source: Wikipedia, list of presidents by judicial appointments, Article
III judges only (Supreme Court, circuit, district). Totals: Carter 262,
Reagan 383, George H. W. Bush 193, Clinton 378, George W. Bush 327,
Obama 329, Trump first term 234, Biden 235. Counting rule note:
Ballotpedia counts differ (for example Reagan 402, Clinton 387) because
it includes some specialty courts. This project uses the Wikipedia
Article III list consistently. Trump second term: 34 confirmed as of
late March 2026, not charted as a final total.

### Federal shutdowns

Source: Congressional Research Service based lists of major shutdowns.
Episodes: November 13 to 19, 1995, 5 days, Clinton; December 15, 1995 to
January 6, 1996, 21 days, Clinton; October 1 to 16, 2013, 16 days, Obama;
January 20 to 22, 2018, 3 days, Trump first term; December 22, 2018 to
January 25, 2019, 35 days, Trump first term; October 1 to November 12,
2025, 43 days, Trump second term. The February 9, 2018 lapse (under 1
day) is noted in chapter 03 but not charted as a full day shutdown. The
December 2018 to January 2019 shutdown is commonly reported as 35 days;
CRS counts 34 full days without budget authority. This project uses 35,
the commonly reported figure, and says so.

## November 2026 stakes and forecasts (pre election record, kept untouched)

### Current composition, as of November 2, 2026

House: 218 seated Republicans, 214 seated Democrats, 1 independent
(Kevin Kiley of California, left the Republican Party in 2026, caucuses
with Republicans), 2 vacant. Working margin 219 to 214. Majority 218.
Senate: 53 Republicans, 45 Democrats, 2 independents caucusing with
Democrats, reported as 53 to 47. Majority 51, or 50 plus the vice
president (JD Vance, Republican). Senate seats up: 35 (33 Class II plus
special elections in Florida and Ohio). Republicans hold 22 of the 35,
Democrats hold 13. Governorships up: 36 (18 Republican held, 18
Democratic held). Nationally: 26 Republican governors, 24 Democratic
governors. Term limited incumbents among the 36: 15 (6 Democrats, 9
Republicans), per Ballotpedia reporting of October 28, 2026.

### Forecasts (all labeled as forecasts, not results)

Cook Political Report House ratings, as reported October 30, 2026:
222 Democratic categories, 195 Republican categories, 18 toss-ups.
Earlier Cook House snapshots: October 23, 2026: 220, 198, 17; October 16,
2026: 214, 200, 21; October 9, 2026: 213, 201, 21. Cook Senate ratings, as
reported October 6, 2026: 47 Democratic aligned, 46 Republican, 7
toss-ups. Sabato's Crystal Ball House ratings, as reported October 8,
2026: 214 at least Lean Democratic, 219 at least Lean Republican, 2
toss-ups. Attribution caution: Cook and Sabato ratings are paywalled at
the source, so these numbers come from secondary reports of those
ratings and are attributed that way in the notebooks.

Governor toss-ups: sources conflict (one summary reports 5 Cook
toss-ups, another reports 3). No single governor toss-up number is
presented.

### Polls (context, not predictions)

Silver Bulletin generic ballot average, October 28, 2026: Democrats
ahead by 8.7 points (likely voter version 9.2 points). RealClearPolling
average through October 30, 2026: Democrats 52.0 percent, Republicans
43.1 percent. NBC News poll, October 28 to 30, 2026: Democrats 52
percent, Republicans 45 percent. NPR/PBS News/Marist poll, October 19
to 20, 2026, likely voters: Democrats 52 percent, Republicans 44
percent. Trump job approval, RealClearPolitics average, October 26,
2026: 38.4 percent approve, 60.1 percent disapprove. Early voting: about
51 million early ballots cast as of November 2, 2026, per a tracker
covering 47 states.

## November 2026 results (added December 21, 2026)

Status, stated plainly: all races have been called. State certification
is largely complete. The Federal Election Commission has not yet
published certified national vote totals as of December 21, 2026. The
national House popular vote below is therefore an unofficial tally, and
turnout is a preliminary estimate. Both are labeled that way everywhere
they appear in this project.

### Final seat counts

- House: Democrats 260, Republicans 175. Democrats flipped the chamber.
- Senate: Democratic caucus 56, made up of 54 Democrats plus 2
  independents caucusing with them, Republicans 44. Democrats flipped
  the chamber. In `senate_division.csv` the 120th Congress row is
  54, 44, 2, 0, D, because the dem column excludes independents. In
  `house_division.csv` the 120th Congress row is 260, 175, 0, 0, D.
- Republicans entered the midterm holding a trifecta (presidency, House,
  and Senate) and lost it.
- Senate seats up: 35. Democrats won 22, Republicans won 13. Net
  Democratic gain of 9. The seats that flipped to Democrats were North
  Carolina, South Carolina, Ohio, Kansas, Maine, Alaska, Mississippi,
  Texas, and Iowa.
- Governorships: Democrats 30, Republicans 20. Democrats won 24 of the
  36 races.
- Last races called: the Louisiana House runoffs of December 12, 2026,
  called by the Associated Press for Republicans. Firment won LA-05 and
  Miguez won LA-06, a Republican flip.

### Popular vote and turnout, with caveats

- House popular vote, unofficial Cook Political Report tally: Democrats
  56.3 percent (67,260,538 votes), Republicans 42.1 percent (50,318,121
  votes). FEC certified national totals are not yet available as of
  December 21, 2026. Label: unofficial.
- Turnout: preliminary estimate of about 49.1 percent of the voting
  eligible population, based on University of Florida Election Lab
  reporting. Label: preliminary, not official. This is the 2026 value in
  the `vep_turnout_pct` column of `midterm_history.csv`.

### Counting convention for the 2026 midterm row

`midterm_history.csv` defines house_before and senate_before as the
president party seats in the Congress before the midterm, per the
division tables. The 119th Congress division table shows House
Republicans 219, Democrats 215, and 1 vacant, and Senate Republicans 53,
Democrats 45, and 2 other. The 2026 row is therefore: 2026, Donald
Trump, R, 219, 175, -44, 53, 44, -9, True, False, 49.1. Note the two
ways to state the House change: the president party change is minus 44
(219 to 175), while Democrats net plus 45 (215 to 260). The 2024
election result itself was Republicans 220, Democrats 215, with one
vacancy at convening in the division table. In the Senate, the
Democratic caucus went from 47 (45 plus 2) to 56 (54 plus 2), a gain of
9, matching the Republican change of minus 9.

### Forecast versus actual (forecasts kept untouched)

The October 2026 forecasts in `forecasts_2026.csv` were not changed in
this update. For comparison: Cook Political Report House ratings as
reported October 30, 2026, were 222 Democratic categories, 195
Republican categories, and 18 toss-ups. Even if all 18 toss-ups had gone
Democratic, the total would have been 240. The actual result, 260
Democrats, exceeded that case by 20 seats. Cook Political Report Senate
ratings as reported October 6, 2026, were 47 Democratic aligned, 46
Republican, and 7 toss-ups. Even if all 7 toss-ups had gone Democratic,
the total would have been 54. The actual Democratic caucus, 56,
exceeded that case by 2 seats. Democrats needed a net gain of 4 in each
chamber and got far more in both.

### Sources for the 2026 results

- Cook Political Report, December 15, 2026:
  https://www.cookpolitical.com/analysis/national/national-politics/how-far-will-democratic-waters-recede-next-cycle
- National Association of Counties (NACo) 2026 midterm elections
  analysis, following the Associated Press:
  https://www.naco.org/news/naco-2026-midterm-elections-analysis
- Associated Press final calls of December 12, 2026, as reported:
  https://political.org/explained/2026-midterm-elections/
- Turnout and popular vote caveats:
  https://www.realinstitutoelcano.org/en/analyses/the-2026-us-midterms-a-political-rejection-of-trump-but-not-a-permanent-realignment/
  and
  https://candiddragon.com/2026-blue-wave-what-it-tells-us-about-2028/

## What was not used

- The House Clerk's own party division page: HTTP 403, not retried.
- Bills enacted (public laws) per Congress: no clean verified table was
  secured. Cut, and documented in BUILD_REPORT.md.
- Any November 2026 result in the original November 2, 2026 build: none
  existed then, and none was presented. Results were added only in the
  December 21, 2026 update documented above.
- FEC certified national vote totals for 2026: not yet published as of
  December 21, 2026. The unofficial Cook tally is used and labeled
  unofficial until certified totals exist.
