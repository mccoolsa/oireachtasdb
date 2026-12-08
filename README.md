# OireachtasDB

**[Index.HTML](https://mccoolsa.github.io/oireachtasdb/)** **HTML Homepage**

Search over the Official Report of the Houses of the Oireachtas — every Dáil and Seanad debate
from 2020 onward, and every recorded vote. From the use of the Oireachtas API.

Live at **[oireachtas.site](https://oireachtas.site)**. Updated weekly Monday 01:00 GMT.

`index.html` in this repo is a **working demonstration** — search, votes, debates and members
all function, running on a real sample of the corpus held in the browser. No server or
database needed. Open it from GitHub Pages, or locally:

```bash
python -m http.server
```

then visit `http://localhost:8000`. Opening the file directly with `file://` won't work, as the
browser blocks it from loading the data.

## What it does

Every speaker carries the party they belonged to on the day
they spoke. Members change party, and most archives quietly relabel their old speeches with
their current one. A contribution from 2020 here keeps its 2020 party, resolved by a dated
join and written onto the record when it is parsed.

**Search.** Full text of 318,530 contributions. Words are combined with AND by default, with
quoted phrases, `OR`, exclusion and prefix matching. Filter by party, chamber and date; sort by
relevance or date; page through the whole result set.

**Votes.** All 2,470 divisions with the complete Tá/Níl roll — 186,260 individual votes —
grouped by the party each member held that day, with tellers and the other divisions taken in
the same debate.

**Debates.** 18,237 debates, each stored with a bag-of-words / TF-IDF profile so the terms
surfaced are the ones distinguishing that debate rather than the vocabulary common to all
parliamentary language. Each carries a short summary and, where it went to a division, the
result.

**Members.** A page per member: everything they said, how they voted, and their party history.
Each also shows how often they voted with the side that prevailed — read that as a
government-or-opposition indicator, not as influence, since it sits near 100% for members
supporting the government of the day and near 0% for those opposing it.

**Rhetoric and votes** *(experimental)*. A per-member view comparing the position a member
expressed in a debate with how they voted in the division that debate produced. It is
deliberately narrow. The measure only exists where a member spoke in the section their vote
belongs to (15,312 of 186,260 votes), where that vote can be tied to a specific question
(7,348 — most divisions record only "Amendment put:" with no amendment number), and where a
method that has passed validation can read the position (1,101, or **0.6% of votes cast**).

That last cut is the honest one. Three scorers were built and two were rejected on measurement:

| Scorer | Accuracy on cases whose label is known by construction | 95% CI |
|---|---|---|
| DistilRoBERTa MNLI, zero-shot | 11.5% | [7.7%, 15.8%] |
| DeBERTa-v3-base MNLI, zero-shot | 35.9% | [29.5%, 41.9%] |
| Embedding classifier, distant supervision | 71.1% *(baseline 65.3%)* | [68.4%, 73.8%] |
| Rule cascade — shipped | 85.8% | — |

The gold labels cost nothing: a member who says "I move amendment No. 5" supports it by
construction, which yields several hundred known cases from the record itself. Sentiment is
scored too, but as a separate layer — valence is not stance, and "the Minister has been asleep
at the wheel" is strongly negative while saying nothing about a vote.

Corpus alignment is **73.4% [70.7%, 75.9%]**, and the comparison is more informative than the
level: members of government parties align stated position with vote **9.4 points less often**
than Independents (bootstrap CI [+2.7, +16.0]), while Independents and opposition members are
indistinguishable (−0.0, CI [−6.3, +6.2]). The gap is not about having no party — it is about
being in government, which is what a whip effect should look like.

**Citations.** Every result downloads with the record URI and the timestamp it was fetched. The
Official Report is revised after publication, so a citation without a timestamp cannot be
checked later.

## What's in the demonstration

150 recent debates, 2,726 contributions, 150 divisions with their full rolls, and every member
appearing in them — about 1.4 MB compressed. Every word of it is real Official Report text.
The demo says so on each page rather than implying it is the whole archive.

## Scale (for demonstration)

| | |
|---|---:|
| Sittings | 1,190 |
| Contributions | 318,530 |
| Recorded votes | 2,470 |
| Individual votes cast | 186,260 |
| Members | 318 |
| Speakers resolved to a named member | 99.6% |

## Caveats of note

**Written answers are not included.** They are not in the debate record at all — the Oireachtas
publishes them separately, with a different attribution model (an asking member and an
answering minister). Adding them means a separate ingest.

**Committee transcripts are not included.** Committee votes are; their debates are not.

**Coverage starts in 2020.** The source archive goes back to 1919 and the pipeline is
date-parameterized, so widening it is configuration rather than a rewrite. Earlier material is
also poorer: sampling the whole 1919–2026 archive, speaker-to-member linkage runs from 84% in
the 1920s to 99.8% in the 2020s.

**Summaries are extractive, not written.** Sentences are scored on how distinctive their
wording is and the best few are quoted back verbatim, in the order spoken. Every word in a
summary was said in the chamber. For a record people may want to cite, that is the safer
trade: a generated summary can smooth over or invent detail.

**Some vote outcomes are calculated, not published.** For a small number of divisions the
Oireachtas recorded no result but the tallies survived. Where those differ the outcome follows
arithmetically and is shown, labelled as derived.

**No age or gender breakdowns.** The source API publishes no date of birth and returns an empty
gender field for every member in this period. Showing such a breakdown would mean inventing it.

**Party colours are not official branding.** They are chosen so parties stay distinguishable in
greyscale and to colour-blind readers. Several parties genuinely share a colour family — Fianna
Fáil, Sinn Féin, the Greens and Aontú are all shades of green — so the abbreviation on each chip, not the
colour, identifies the party.


## Keeping it current

A Windows Task Scheduler job, **OireachtasDB Weekly Refresh**, runs every Monday at 01:00 UTC and
folds whatever the API has published or revised into the corpus.

```bash
python -m src.pipeline.refresh            # the weekly job; safe to run by hand
python -m src.pipeline.refresh --dry-run  # report what would change, write nothing
python -m src.pipeline.refresh --deep     # monthly: re-hash every record
```

It sweeps the **whole corpus** each week rather than a recent window, because the Official Report
is revised long after publication — the median lag from sitting to `lastUpdated` is 691 days. A
recent-window crawl would find new sittings and miss almost every revision. That is affordable
because enumeration returns metadata only and XML is fetched just for records whose `lastUpdated`
has moved: on the first run, 1,152 of 1,190 records were skipped and 37 revisions found.

Every stage is incremental. A revised record has its old sitting and everything derived from it
removed and rebuilt; nothing else is touched, so the 400k-vector embedding index survives and only
genuinely new chunks are embedded — 60 seconds rather than hours. Each run writes a row to
`refresh_run` and a full log under `data/refresh/`.

The job does **not** refit the topic model. LDA topic ids are only meaningful relative to the fit
that produced them, so refitting weekly would renumber every topic and invalidate stored
assignments. New speeches arrive without a topic and the run report counts them, making that
backlog visible rather than silent.

To change the corpus window — the backfill toward the 1998 Good Friday Agreement boundary — edit
`DATE_START` in `src/pipeline/refresh.py`. It is a config change by design.

## Source and licence

Data is the Official Report of the Houses of the Oireachtas, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), retrieved from their open data API.

`data.json` contains the demonstration sample — real Official Report text, redistributed here
under that licence, with the Houses of the Oireachtas credited as the source. It is a subset;
the full archive is at [data.oireachtas.ie](https://data.oireachtas.ie).
