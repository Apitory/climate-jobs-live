# Climate Jobs Scraper — Live Pack (26 Climate Boards)

Every **open role** at **26 climate and clean-energy companies**, pulled **live, at run time**, straight from the companies' own ATS boards (Greenhouse, Ashby, Lever) through their official public APIs:

- **Live at runtime.** Every record is fetched from the company's own board seconds before it lands in your dataset. No pre-built index, no scraped snapshots, no postings that closed last week.
- **A curated climate pack, not a generic board list.** The default input ships with **26 boards, each one verified live at build time — 1,387 open jobs**. Every slug was probed against the live ATS API and identity-checked; boards with no live postings and name collisions were dropped.
- **Full description text** on Greenhouse, Ashby and Lever records — no second pass, no per-job detail calls.
- **One normalized schema** across every board: title, company, location, department, team, employment type, posted date, apply URL, description text.

Built to power climate job boards and clean-energy career newsletters, and for talent-intelligence tools, market mappers and recruiting-tool builders who need to know who is hiring in climate — today, not last quarter.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Job Result** | **$0.003 / job** | For every job record in the dataset |

No subscriptions, no monthly minimums. The run summary is stored in the key-value store, never in the dataset — you are never charged for a non-job record.

## Quickstart

Run it with the default input and you get up to 500 current climate openings sampled across the 26-board pack. To pull specific companies, set `companies` to their boards — the `companyId` is the slug in the company's careers URL (`boards.greenhouse.io/<slug>`, `jobs.ashbyhq.com/<slug>`, `jobs.lever.co/<slug>`):

```json
{
  "companies": [
    { "ats": "greenhouse", "companyId": "lucidmotors" },
    { "ats": "ashby", "companyId": "formenergy" },
    { "ats": "lever", "companyId": "arcadia" }
  ],
  "maxResults": 2000
}
```

Want only engineering roles across the whole pack? Add `"keywordFilter": "engineer"`. Want roles in a region? Set the location filter to e.g. `California` or `Remote` — or leave it empty to pull every open role from the pack.

**Run it on a schedule:** schedule a daily run and diff each day's dataset against yesterday's to surface new and closed climate roles — that diff is the product for a climate job board or newsletter.

## The preloaded climate pack

26 boards, verified one by one against the live ATS APIs at build time (2026-12-04): **20 Greenhouse boards, 5 Ashby boards, 1 Lever board — 1,387 open jobs**. The pack is ordered by open-job count ascending, so a capped run samples broadly across many companies before it reaches the mega-boards (Lucid Motors 518, Form Energy 191, Valar Atomics 125). A taste:

- **EVs and charging:** Lucid Motors, ChargePoint
- **Batteries and storage:** Form Energy, Redwood Materials, Group14 Technologies, Solid Power
- **Geothermal and nuclear:** Fervo Energy, Quaise Energy, Oklo, Kairos Power, Valar Atomics
- **Solar and community energy:** Nexamp, Sunnova, LevelTen Energy
- **Carbon-management software:** Watershed, Sweep, Sylvera, Carbon Direct
- **Home electrification:** SPAN
- **Ag and food:** Pivot Bio, Indigo
- **Micromobility and climate risk:** Bird, Kettle

Two honest notes on composition: the climate hiring pond on the public ATSs is genuinely thinner than fintech's — most big energy names (Tesla, Rivian, Ørsted, Vestas, NextEra, Shell, BP) run Workday or in-house systems and returned no live board on any of the five ATSs, so they are not in the pack; the README says so plainly rather than implying full-market coverage. And one name collision was probed and dropped at build time: the Greenhouse board `watershed` belongs to Watershed Informatics, not the climate company Watershed (whose real board is the Ashby one in the pack). One board needs a footnote: the Lever board `arcadia` is Arcadia, the clean-energy company — kept, 13 open roles.

Boards change ATS and slugs go stale; the pack is re-verified at every version build, and any board that fails is reported in the run summary rather than silently dropped.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `companies` | array of `{ats, companyId}` | the 26-board climate pack | `ats` ∈ greenhouse / ashby / lever / smartrecruiters / workable; `companyId` is the board slug. |
| `keywordFilter` | string | *(none)* | Keep only jobs whose title, department or team contains the text. Climate-role presets: `engineer`, `scientist`, `operations`, `technician`, `project manager`, `sales`, `policy`, `data`, `research`, `software`. |
| `locationFilter` | string | *(none)* | Keep only jobs whose location contains the text. Leave empty to pull every open role, or set a region such as `California` or `Remote`. |
| `maxResults` | integer | 500 | Cap on job records across all companies. Boards are pulled in list order. |

## Output — one record per job

| Field | Description |
|---|---|
| `jobTitle` | Job title. |
| `company` | Company display name, when the source provides it (Greenhouse, SmartRecruiters, Workable). Null for Ashby and Lever boards — use `companyId` there. |
| `companyId` | The board slug, as given in the input. |
| `ats` | Source ATS: `greenhouse`, `ashby` or `lever` in the default pack. |
| `jobId` | The job's ID on the ATS, as a string. |
| `url` / `applyUrl` | The posting URL on the company's board. |
| `location` / `city` / `region` / `country` | Location as the board states it; Ashby boards also carry structured city/region/country. |
| `remote` / `workplace` | Remote flag and workplace type (Remote / Hybrid / On-site) when the source declares them. |
| `department` / `team` | Department and team, when the source provides them. |
| `employmentType` | Employment type as the source states it (e.g. `FullTime`, `Full-Time / Permanent`). |
| `postedAt` | Posted / first-published timestamp from the ATS. |
| `descriptionText` | The full job description as plain text (Greenhouse, Ashby, Lever). Null for Workable list feeds, which carry no description text. |
| `fetchedAt` | When this record was pulled live from the board. |

A per-company run summary (boards pulled, jobs found/kept, any board errors) is saved to the key-value store under `OUTPUT`.

### Sample record (real output)

From a live run of this Actor (Lucid Motors board, pulled 2026-12-04; description shown truncated for display — the dataset record carries the full 9,775 characters):

```json
{
  "ats": "greenhouse",
  "companyId": "lucidmotors",
  "company": "Lucid Motors",
  "jobId": "5279403007",
  "jobTitle": "Airbag Engineer II",
  "url": "https://lucidmotors.com/careers/search/5279403007?gh_jid=5279403007",
  "applyUrl": "https://lucidmotors.com/careers/search/5279403007?gh_jid=5279403007",
  "location": "Phoenix, AZ",
  "city": null,
  "region": null,
  "country": null,
  "remote": null,
  "workplace": null,
  "department": "Vehicle Engineering, Engineering & Software",
  "team": null,
  "employmentType": null,
  "experienceLevel": null,
  "postedAt": "2026-11-20T09:40:33-05:00",
  "language": "en",
  "descriptionText": "About Lucid At Lucid, we are creating exceptional mobility experiences through innovation to drive the world forward. Built on Lucid's proprietary technology and software-defined vehicle architecture, our award-winning vehicles bring our “Compromise Nothing™” approach to the global automotive market. That means refusing to choose between performance and sustainability, design and engineering, ambi …[full text in the dataset — every record carries the complete description]",
  "fetchedAt": "2026-12-03T20:41:15.357Z"
}
```

## Use cases

- **Power a climate job board or newsletter** — schedule daily runs over the pack and diff against yesterday to surface new and closed climate roles.
- **Talent intelligence / market mapping** — track which climate and clean-energy companies are hiring, in which functions, as it happens.
- **Lead generation for recruiting tools** — climate companies hiring at pace are companies buying recruiting, HR and compliance tooling; a hiring spike is a buying signal.
- **Climate hiring research** — aggregate live postings with full text for role, skill and hiring-trend analysis across the climate sector.

## Limitations (stated plainly)

- **ATS-covered climate, not the whole market.** The pack covers climate and clean-energy companies on the three supported ATSs in the pack. Companies on Workday or in-house systems (Tesla, Rivian, Ørsted, Vestas, NextEra and others) are not in the pack — do not expect their roles from this Actor.
- **Curated, not exhaustive.** The pack is 26 hand-verified climate boards, not every climate employer on Earth. Add your own boards via `companies` — any board on the five supported ATSs works.
- **Cap behaviour.** With the full pack, a run stops at `maxResults` (default 500) partway down the list. Trim the list or raise the cap to exhaust specific boards.
- **Ashby and Lever carry no company display name.** Their public feeds do not include one, so `company` is `null` on Ashby and Lever records; `companyId` identifies the board.
- **Workable records have no description text** — the Workable list feed does not carry it.
- **Board slugs change.** A company that renames its board or leaves its ATS returns an error entry in the run summary; the rest of the run is unaffected.
- **Mixed-vertical boards.** A few pack members hire across verticals — Bird is micromobility (its own hiring, not a climate pure-play) and Kettle is climate-risk insurance. The pack keeps them because their climate-adjacent hiring is real and current; filter by keyword if you need a single vertical.
- **Public data only.** Everything comes from the public ATS APIs — the same data each company's own careers page shows.

## Support

Questions, a board you want added to the pack, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor helped you find climate roles or power your board, please leave a short review — it helps other climate job hunters discover it.*

---

## More from Apitory

Same family, different cut:

- [Career Site Jobs — Live ATS API](https://github.com/Apitory/career-site-jobs-live) — run it on Apify: https://apify.com/apitory/career-site-jobs-live
- [Greenhouse Jobs — Live API](https://github.com/Apitory/greenhouse-jobs-live-api) — run it on Apify: https://apify.com/apitory/greenhouse-jobs-live-api
- [Ashby Jobs — Live API](https://github.com/Apitory/ashby-jobs-live-api) — run it on Apify: https://apify.com/apitory/ashby-jobs-live-api
- [AI Startup Jobs — Live Pack](https://github.com/Apitory/ai-startup-jobs-live) — run it on Apify: https://apify.com/apitory/ai-startup-jobs-live
- [Remote Tech Jobs — Live Pack](https://github.com/Apitory/remote-tech-jobs-live) — run it on Apify: https://apify.com/apitory/remote-tech-jobs-live
- [LinkedIn Jobs — Live API (No Silent Empty Results)](https://github.com/Apitory/linkedin-jobs-live-api) — run it on Apify: https://apify.com/apitory/linkedin-jobs-live-api
- [Healthcare Jobs — Live Pack](https://github.com/Apitory/healthcare-jobs-live) — run it on Apify: https://apify.com/apitory/healthcare-jobs-live
- [Fintech Jobs — Live Pack](https://github.com/Apitory/fintech-jobs-live) — run it on Apify: https://apify.com/apitory/fintech-jobs-live

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
