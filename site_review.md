# Site review: open items

From the design, writing, and up-to-date reviews of December 1, 2026. This file lists only unresolved items; delete each entry once it's done.

## Correctness

- **Publication dates use the working-paper dates, so lists sort wrongly.**
  - `green-pledges/index.md:6`: 2026-03-12 → published in RFS 39(9), Sept 2026.
  - `carbon-pricing/index.md:6`: 2026-03-30 → online Aug 2026 (CV). Not yet in an issue; consider "*The Econometrics Journal*, forthcoming". Add volume and pages to `cite.bib` once assigned.
  - `ira/index.md:6`: 2026-05-01 vs CV April 2026; pick one. `cite.bib` lacks `series = {Advances in Econometrics}`, `volume = {47A}`, and pages. The FRBSF WP URL (line 32) redirects; update it.
- **Abstract rendering bug:** `monetary-policy-uncertainty/index.md:13` shows LaTeX quotes ``` ``FOMC uncertainty cycle'' ``` literally. Use “FOMC uncertainty cycle,” and add the missing comma.
- **Abstract typos:**
  - `bauer-neely:17`: "large scale" → "large-scale".
  - `risk-prices-dtsm:12`: "Data … calls for" → "call for"; stray hyphen in "the risk-pricing".
  - `mps:15`: single quotes vs double quotes elsewhere.
- **Bio (`authors/admin/_index.md`):**
  - Line 59: "RePeC" → "RePEc".
  - Line 57: "Fed Website" link redirects to `https://www.frbsf.org/our-people/economists/michael-bauer/`.
  - Line 34: spell out "Quant." → "Quantitative".
- **Kansas City Fed Jackson Hole link** (`rules-jackson-hole/index.md:31`, also in the CV) timed out from here; check in a browser.

## Consistency

- **Author name forms:**
  - "Michael Bauer" appears on carbon-pricing, fed-mps, framework-uncertainty, ira, risk-appetite, and swedish-firms; elsewhere it's "Michael D. Bauer".
  - Replace your name with `admin` in each `authors:` list. That bolds your name (`highlight_name`) and merges your two author pages.
  - Coauthors vary too: Rudebusch, Offner.
- **Link labels:**
  - "Code and Data" (monetary-policy-uncertainty) and "Replication Package" (falling-stars, sdr) → "Code & Data".
  - "CEPR Discussion Paper" (rules) → "CEPR DP".
  - cpc: "Working Paper PDF" → "Working Paper", "Brookings Working Paper" → "Brookings WP".
  - Capitalize "Carbon policy surprises" (carbon-pricing) and "r\* estimates" / "SDR estimates" (sdr).
  - Align "SSRN WP" (green-pledges) with the CLAUDE.md convention.
- **`publication:` field:**
  - risk-appetite and swedish-firms say "Working Paper" → "FRBSF Working Paper".
  - fed-mps: "FRBSF Working Paper; revise and resubmit at *Journal of Monetary Economics*".
  - framework-uncertainty: "FEDS Paper" → "Finance and Economics Discussion Series".
  - rules-jackson-hole: add "the" before 2024.
  - carbon-pricing: "*The Econometrics Journal*".
  - JBES: "and" vs "&".
- **Title vs CV:**
  - brw2: "…Dataset: Comment" vs CV "Comment on 'Term Premia and Inflation Uncertainty'".
  - cpc: sentence case vs the CV's title case.

## Content gaps

- **Teaching:** the CV lists the SoFiE 2023 Summer School ("Monetary Policy and the Yield Curve", with Rudebusch) and "Topics in Macro-Finance" (Hamburg, Summer 2023). Neither is on `teaching.md`.
- **Orphaned files to link:**
  - `green.pdf` → PDF link on `green/index.md`.
  - `PhD239C_Syllabus_Part2_Fall2018.pdf` → 2018 syllabus on `teaching.md`.
  - `trends.pdf` (Falling Stars 2019 version): link or delete.
- **Orphaned files to delete** (duplicates or superseded):
  - `risk.pdf`, `risk_appendix.pdf` (= `bbm_appendix.pdf`), `jh_bps_conference_draft.pdf` (= `bps_jackson_hole_draft.pdf`).
  - `trends_replication.zip`, `br_trends_online_appendix.pdf`, `bauer_rudebusch_falling_stars_data.csv`.
  - Old snapshots `mpu.csv`, `isk.xlsx`, `FOMC_Bauer_Swanson.xlsx`. External sites may still link to these.
- **FRBSF WP links missing** on fed-info, mps, risk, skewness, sdr, monetary-policy-uncertainty, green, cpc, and carbon-pricing; check whether FRBSF versions exist.
- **External:** the SF Fed profile page still lists Green Pledges as a WP and IRA as forthcoming, and omits Carbon Pricing. Ask FRBSF web staff.

## Links

- **About 30 old `frbsf.org/economic-research/...` URLs** still work through 301 redirects.
  - Where: `other-pubs.md` Economic Letters 2011–2022, FRBSF WP links on older publications, the brw/rrp appendices, and the 2019 blog post.
  - Update them to the redirect targets.
- **Stale publisher URLs → DOIs:**
  - spanning-puzzle → doi.org/10.1093/rof/rfw044.
  - risk-prices-dtsm → doi.org/10.1080/07350015.2016.1164707.
  - robust-bond-risk-premia → doi.org/10.1093/rfs/hhx096.
  - signaling and inflation-news (old ijcb PDFs).
  - news, zlb, brw (old http:// Wiley and T&F links).
- **VoxEU link** `other-pubs.md:20` uses the old voxeu.org domain (now cepr.org/voxeu).

## Writing (proposed rewrites exist; review before applying)

- **Bio:**
  - The bio field and intro list 3 fields; interests list 4 (asset pricing). Drop "Welcome to my website!".
  - Line 55: "role of financial markets for" → "in"; consider mentioning risk appetite.
  - Associate editor line: italicize journal names.
- **Homepage "Current Work"** duplicates the research page's "Work in Progress"; keep only the linked working papers plus a pointer to /research/.
- **News:** the USMPD item (two paragraphs, repeats "high-frequency") and the CMR item (passive voice, tense mix) are long for a homepage.
- **Seminars:** the Macro-Finance Workshop heading says "SF Fed", the link says "CMR"; "please refer to" → "More events:".
- **Disclaimer:** use the standard wording "The views expressed on this website are my own and do not necessarily reflect those of…".
- **Teaching:** "2nd year" → "second-year", "together" appears twice, missing comma; "University of Hamburg" vs "Universität Hamburg"; season capitalization.
- **Other pubs:**
  - The Science letter lists 17 surnames; shorten to "with Howard, Sarinsky, and 15 coauthors".
  - "Long-term" vs "Long-Term".
  - Check that the titles "Macro Trends" and "Macro Variables" match the published Letters.
- **framework-uncertainty abstract** has two em-dash pairs in one paragraph.
- **Research page description** is "Michael Bauer's Research" (`content/research/index.md:3`).

## Design (can wait for the HugoBlox migration)

- **Research page order:** Work in Progress (weight 10) sits above Working Papers and Publications. Suggest Working Papers 10, Publications 20, WIP 30.
- **Homepage tie:** about.md and news.md are both weight 20; the order holds only by tie-break. Set News to 25.
- **Line length:** `custom.scss` sets `.container {max-width: 90%}`, which gives very long lines on wide screens. Use `min(90%, 1200px)`.
- **Leftovers:**
  - "Published with Wowchemy" footer line.
  - Unused `content/privacy.md` and `terms.md` (drafts).
  - Stale `copyright:` in `config.yaml:8` (ignored by the theme).
