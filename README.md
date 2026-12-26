# US Elections: The Midterm Effect

A beginner-friendly data story about how American elections work, what
midterm elections do to a president, and what the November 2026 midterms
did to the rest of the Trump administration, which ends on
January 20, 2029.

## Read this first: updated December 21, 2026, with the 2026 results

I first built this project on November 2, 2026, the day before the
midterm election, with forecasts, scenarios, and a results section
labeled as pending. I updated it on December 21, 2026, with the results
of the November 3, 2026 election. All races have been called. The last
House races, the Louisiana runoffs of December 12, 2026, were called by
the Associated Press for Republicans: Firment in LA-05 and Miguez in
LA-06, a Republican flip. State certification is largely complete. The
Federal Election Commission has not yet published certified national
vote totals, so the national House popular vote in this project is
labeled unofficial and turnout is labeled preliminary.

The headline: Democrats flipped both chambers. The 120th Congress starts
with a House of 260 Democrats and 175 Republicans and a Senate
Democratic caucus of 56 (54 Democrats plus 2 independents) to 44
Republicans. Republicans entered the midterm holding a trifecta and lost
it. The October 2026 forecasts and the pre election scenarios are kept
exactly as they were, so you can compare what was expected with what
actually happened. No scenario was presented as a prediction, and no
partisan position is taken.

## The story in one paragraph

Every four years, Americans elect a president. Every two years, halfway
through a president's term, they elect a new House of Representatives and
about a third of the Senate. Those midterm elections almost always cost
the president's party seats, and that loss changes what the president can
actually do: fewer of their bills pass, their nominees wait longer, and
the budget becomes a negotiation with the other party. In 2026 the
starting point was unusually tight, so I expected a small shift to decide
who controls each chamber. That is not what happened. Democrats needed a
net gain of 4 seats in each chamber and got far more in both, flipping
the House and the Senate at the same time. This project now tells that
story with the results in.

## What you will learn

- How the popular vote and the Electoral College can disagree, and why
  that happened in 2000 and 2016.
- What a swing state is, and how many states are actually close in each
  election.
- How often the president's party loses seats in a midterm, and by how
  much.
- What unified government and divided government mean, and why a trifecta
  rarely survives a midterm.
- How a midterm changes laws, money, confirmations, and oversight, and
  where the numbers stop proving cause.
- What was at stake in November 2026, what the October 2026 forecasts
  said, what actually happened, and how the forecasts scored.

## Key findings, with exact numbers

**Presidential elections, 1976 to 2024.** The popular vote winner lost
the presidency twice: in 2000, Al Gore won the popular vote by 519,208
votes but lost the Electoral College 271 to 266, and in 2016, Hillary
Clinton won the popular vote by 2,984,618 votes but lost the Electoral
College 304 to 227. Turnout of eligible voters rose from 51.73 percent in
1996 to 65.28 percent in 2020, with 2024 provisionally estimated at
64.30 percent. The number of states decided by under 5 points bounced
between 3 (1984) and 19 (1976), with 8 each in 2020 and 2024. There is no
steady decline in competitiveness in this measure.

**Midterms, 1978 to 2026.** Across 13 midterms, the president's party
lost House seats in 11, by an average change of minus 22.92 seats (an
average loss of 22.9) and a median change of minus 15 seats. The
exceptions are still 1998 (Democrats gained 5) and 2002 (Republicans
gained 8). The worst House losses are 2010 at minus 64, 1994 at minus
54, and 2026 at minus 44, the third worst. In the Senate, the
president's party gained seats in 3 midterms (1982, 2002, 2018), broke
even in 2 (1998, 2022), and lost seats in 8, for an average change of
minus 3.69 seats. Seven presidents entered a midterm holding a
trifecta, and six of the seven lost it. The only one who kept it was
Jimmy Carter in 1978. The only midterm that created a trifecta was 2002.
For the record, the historical 1978 to 2022 findings were 10 House
losses in 12 midterms, an average loss of 21.2 seats, a median loss of
14 seats, a Senate average loss of 3.25 seats, and six trifectas entered
with five lost.

**What a midterm changes.** Presidents veto more when Congress is
controlled by the other party: Ronald Reagan vetoed 78 bills and George
H. W. Bush 44, while George W. Bush and Barack Obama vetoed 12 each.
Executive orders are the workaround presidents use when Congress will
not act, but they can be reversed by the next president. Federal judges
need Senate confirmation, so losing the Senate slows confirmations.
There have been six major shutdowns since 1995, totaling 123 days, and
two of them happened under a unified government, which shows shutdowns
are not only a divided government phenomenon.

**November 2026, what actually happened.** Democrats flipped both
chambers. Final House: Democrats 260, Republicans 175. Final Senate:
Democratic caucus 56 (54 Democrats plus 2 independents caucusing with
them), Republicans 44. Republicans entered holding a trifecta and lost
it. Of the 35 Senate seats up, Democrats won 22 and Republicans won 13,
a net Democratic gain of 9, flipping North Carolina, South Carolina,
Ohio, Kansas, Maine, Alaska, Mississippi, Texas, and Iowa. Democrats
hold 30 governorships to 20 for Republicans, after winning 24 of the 36
races. The House popular vote on the unofficial Cook Political Report
tally is Democrats 56.3 percent (67,260,538 votes) and Republicans 42.1
percent (50,318,121 votes). That tally is unofficial because FEC
certified national totals are not yet available. Turnout is a
preliminary estimate of about 49.1 percent of the voting eligible
population, based on University of Florida Election Lab reporting, not
an official final figure.

Going in, Democrats needed a net gain of 4 seats in each chamber. They
got far more. The October 2026 forecasts, kept untouched in chapter 04,
understated the result: Cook House ratings as reported on October 30,
2026 (222 Democratic categories, 195 Republican categories, 18 toss-ups)
allowed for at most 240 Democrats if every toss-up went Democratic, and
the actual result was 260, which is 20 seats beyond that case. Cook
Senate ratings as reported on October 6, 2026 (47 Democratic aligned,
46 Republican, 7 toss-ups) allowed for at most 54 Democratic aligned
seats, and the actual Democratic caucus is 56, which is 2 seats beyond
that case.

## How to run it

You need Python 3.12 and the packages in `requirements.txt`. Each notebook
starts with a pip install cell, so each one also runs on its own in
Google Colab.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name us-elections --display-name "US Elections"
.venv/bin/python scripts/build_processed.py
.venv/bin/python scripts/build_notebooks.py
cd notebooks
../.venv/bin/python -m jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.kernel_name=us-elections *.ipynb
```

To rebuild from scratch, run `scripts/download_data.py` first. It fetches
the raw MIT files and the House mirror. See `data/raw/PROVENANCE.md` for
every source.

## Notebooks

| Notebook | What it covers |
|---|---|
| 00_setup | Project structure, tools, every dataset source, verification checks |
| 01_presidential_history | Presidential elections 1976 to 2024: popular vote, Electoral College, turnout, swing states, wrong winners |
| 02_midterm_history | Midterms 1978 to 2026: seat changes including 2026, the penalty pattern and its exceptions, divided vs unified government |
| 03_the_midterm_effect | How midterms change laws, money, confirmations, and oversight, with honest limits |
| 04_november_2026 | What was at stake, attributed October 2026 forecasts kept untouched, pre election scenarios, the actual results, and forecast versus actual |
| 05_what_to_watch | Conclusions with 2026 included, how I read the results, what I updated, and what to watch next |

Charts live in `charts/` (19 charts). Processed tables live in
`data/processed/`. The build scripts live in `scripts/`.

## Sources and honesty notes

Every number traces to a source listed in chapter 00 and in
`data/raw/PROVENANCE.md`. The 2026 results come from Cook Political
Report, December 15, 2026, the National Association of Counties analysis
following the Associated Press, and the Associated Press final calls of
December 12, 2026, as reported, with the unofficial popular vote and
preliminary turnout labeled as such. Where sources disagreed or a
dataset had a known gap, the project says so instead of smoothing it
over. See `BUILD_REPORT.md` for exactly what was used, what failed, what
was approximated, and what was cut, including the December 21, 2026
results update.
