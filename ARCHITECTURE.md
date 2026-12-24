# Job Scraper: Architecture

A daily pipeline that finds working-student (Werkstudent) jobs in GIS, geospatial, remote
sensing, computer vision, surveying and related fields within ~30 km of Karlsruhe. It reads six
job sources, keeps only relevant postings, removes duplicates, and appends new matches to a
Google Sheet.

```
Python 3.12 · requests · BeautifulSoup + lxml · JSON-LD parsing · gspread (Google Sheets API)
YAML configuration · pytest · GitHub Actions (daily cron)
```

---

## 1. Pipeline

```mermaid
flowchart LR
    CRON["GitHub Actions<br/>06:00 UTC daily"] --> MAIN["main.py"]

    subgraph Sources["sources/: one module per platform"]
        BA["arbeitsagentur<br/>Tier A: public JSON API"]
        FH["fraunhofer_iosb<br/>Tier C: schema.org microdata"]
        KIT["kit_karriere<br/>Tier C: static HTML"]
        LI["linkedin<br/>Tier D: guest pages"]
        XI["xing<br/>Tier D: JSON-LD"]
        IN["indeed<br/>Tier D: guest pages"]
    end

    MAIN --> Sources
    Sources -->|"list of Job"| FILTER["matching.py<br/>job type AND topic<br/>AND within 30 km"]
    FILTER --> DEDUP["dedup.py<br/>hash not in sheet<br/>and not seen this run"]
    SHEET[("Google Sheet<br/>Jobs worksheet")] -->|"column A: existing hashes"| DEDUP
    DEDUP -->|"append_rows"| SHEET
```

`main.py` is the composition root. It runs each source, collects the results, reads the hashes
already in the sheet, filters out known jobs, and appends the rest in one batch.

---

## 2. Source modules

Every source is a module with a `run() -> list[Job]` function. The orchestrator only knows that
contract, so adding a platform is one new module and one line in `SOURCES`.

| Source | Tier | Access | Notes |
|---|---|---|---|
| Bundesagentur für Arbeit (Jobsuche) | A | public JSON API | server-side radius filter, coordinates for every listing, full details; queried first |
| Fraunhofer careers (IOSB) | C | static HTML | schema.org `JobPosting` microdata |
| KIT Career Service | C | static HTML | all KIT institutes' student jobs |
| LinkedIn (guest search) | D | static HTML | no login; ToS risk accepted; may block |
| Xing (guest search) | D | static HTML + JSON-LD | ToS risk accepted |
| Indeed.de (guest search) | D | static HTML / JSON | Cloudflare can block after volume |

The tiers describe reliability: A is a stable API, C is stable HTML, and D is HTML that can
block or change at any time. Sources that were tested and rejected are listed in the README
with the reason: the location filter works only through JavaScript, bot protection (Akamai,
Cloudflare, DataDome), or descriptions loaded by a third-party widget.

**Arbeitsagentur strategy**: search once for "Werkstudent" within the radius (the server
filters by location), page through all results (100 per page, 0.3 s between requests), then
fetch the full detail record of each candidate. The title alone is rarely enough to decide
relevance, so the full description goes through the matcher.

**Politeness and failure isolation**: guest pages only, no stored sessions, fixed delays
between requests, 20 s timeouts. Each source runs inside `try/except`: a blocked or broken
source is logged with its stack trace, and the others still run.

### The `Job` record

`sources/base.py` defines one dataclass for every source: title, company, location, URL,
description, employment type, hours, salary, requirements, posting date, deadline,
coordinates, postcode, matched categories and scrape date. `to_row()` and `SHEET_HEADER` define
the sheet's column order in one place.

---

## 3. Relevance matching

`matching.py` applies three gates. A posting is kept only if all three pass:

1. **Job type**: a working-student term (`job_type_terms` in `config/keywords.yaml`).
2. **Topic**: at least one category matches (GIS, geospatial, GeoAI, remote sensing, surveying
   and geodesy, photogrammetry, cartography, computer vision, earth observation, GNSS, drone
   mapping, spatial data science, ...). Each category has English and German terms. The
   matched categories are stored with the job.
3. **Location**: within the radius.

### German compound words

German joins words: "Vermessung" appears inside "Vermessungsingenieur", and "Fernerkundung"
inside "Fernerkundungsdaten". A plain whole-word match would miss these. A plain substring
match would find "GIS" inside "Registrierung". The pattern builder handles both cases:

```python
_BOUNDARY_CLASS = r"[\wäöüßÄÖÜ]"

def _bounded_term(term):
    if core_len(term) <= 4:      # acronyms: GIS, GPS, UAV
        return rf"(?<!{B}){re.escape(term)}(?!{B})"   # strict on both sides
    return rf"(?<!{B}){re.escape(term)}"              # start boundary only: allows compounds
```

Terms are sorted longest first, so a multi-word term is not shadowed by a shorter one.
Lookarounds are used instead of `\b`, because terms can start or end with a hyphen or a space,
where `\b` behaves differently.

### Location scope

The preferred check is the **haversine distance** from the Karlsruhe centre to the job's
coordinates (≤ 30 km). Arbeitsagentur gives coordinates for every listing. Without
coordinates, the matcher falls back to a list of known towns in the radius
(`config/locations.yaml`).

Keywords and locations are YAML files loaded once (`functools.lru_cache`), so the search can
be tuned without code changes.

---

## 4. Deduplication and storage

**The Google Sheet is the database.** It is the output the user reads, and it also holds the
state that makes the pipeline idempotent.

- `Job.dedup_hash()` is the first 16 hex characters of SHA-256 over the canonical URL in lower
  case. If a source gives no stable URL, the key is company + title + location.
- Before writing, the pipeline reads column A (all existing hashes) once.
- `filter_new()` skips hashes already in the sheet **and** hashes seen earlier in the same
  run, because one job can appear in several searches.
- New rows are written with one `append_rows` call (`value_input_option="RAW"`, so text such as
  "1/2" is never turned into a date).

Re-running the job never creates duplicate rows. A failed run can be retried safely.

**Self-healing sheet**: if the worksheet does not exist it is created. If the header row does
not match `SHEET_HEADER`, it is rewritten.

**Credentials**: a Google service account. The JSON key comes from the
`GOOGLE_SERVICE_ACCOUNT_JSON` secret, and the sheet is shared with the service account as
Editor. Secrets are `.strip()`ed, because a trailing newline from a secrets UI made a padded
sheet ID fail with a misleading 404. The error message names the exact sharing step to fix.

---

## 5. Testing and CI

- `tests/test_matching.py`: relevant and irrelevant postings, the German compound case,
  "GIS" not matching inside a longer word, "GIS" as a whole word, location by town name and by
  coordinates.
- `tests/test_kit_karriere.py`: parsing against a saved HTML page
  (`tests/fixtures/kit_detail.html`), so a parser change is tested without the network.
- `.github/workflows/scrape.yml`: daily at 06:00 UTC and on manual dispatch, 20-minute limit,
  secrets from the repository.

---

## 6. Design decisions and trade-offs

| Decision | Alternative | Why | Cost |
|---|---|---|---|
| Google Sheet as output and state | database + UI | zero hosting; the user filters and annotates in the sheet | sheet limits; whole hash column read per run |
| One module per source, `run()` contract | one generic scraper | each site has its own quirks; isolated failures | some repeated HTTP code |
| Regex rules from YAML | ML classifier | transparent, testable, no training data | rules need tuning by hand |
| Haversine + town-name fallback | geocode every location | no geocoding API needed | town list must be maintained |
| URL-based dedup hash | content similarity | simple and exact within one source | the same job on two platforms appears twice |
| Tier D sources (LinkedIn, Xing, Indeed) | official sources only | more coverage | ToS risk, blocks, selector maintenance |

---

## 7. Next steps

- **Cross-source duplicates**: a second key from the normalised company and title, so the same
  job on LinkedIn and Arbeitsagentur becomes one row.
- **Retries with backoff** in a shared HTTP helper, and a per-source health summary in the run
  log.
- **Run sources in parallel** (a thread pool), keeping per-host delays.
- **Notifications**: a short email or Telegram message when new matches are appended.
- **Broader scope**: student assistant (HiWi) and part-time roles through extra job-type terms.
- **Parser contract tests** on a schedule, to detect a site redesign when a source returns zero
  jobs for several days.

---

## 8. Repository map

```
main.py              orchestration: sources, filter, dedup, write
sources/
  base.py            Job dataclass, sheet header, text cleaning
  arbeitsagentur.py  Tier A API source
  fraunhofer_iosb.py, kit_karriere.py            Tier C HTML sources
  linkedin.py, xing.py, indeed.py                Tier D guest-page sources
  http_utils.py      shared request headers
matching.py          job-type, topic and location gates
dedup.py             filter against existing and same-run hashes
sheets_writer.py     service-account auth, worksheet setup, append
config.py            cached YAML loaders
config/keywords.yaml, config/locations.yaml
tests/               matcher tests and an HTML fixture test
```
