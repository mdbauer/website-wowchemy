# Site review: open items

From the design, writing, and up-to-date reviews of December 1, 2026. This file lists only unresolved items; delete each entry once it's done.

## Correctness

- **Publication metadata:**
  - `carbon-pricing`: not yet in an issue; consider "*The Econometrics Journal*, forthcoming". Add volume and pages to `cite.bib` once assigned.
- **Abstracts not yet checked against the published versions.** Publishers block automated access and the abstracts aren't in Crossref, OpenAlex or Semantic Scholar:
  - bauer-neely (JIMF), cpc (Climate Policy), green (J. Climate Finance), green-mps (EER), robust-bond-risk-premia (RFS), rules-jackson-hole (KC Fed).
  - Compare by hand. All other published abstracts match the journal versions as of Dec 1, 2026, apart from typography (curly quotes, dashes) and appended JEL codes.
- **Kansas City Fed Jackson Hole link** (`rules-jackson-hole/index.md:31`, also in the CV) timed out from here; check in a browser.

## Consistency

- **Link labels:** align "SSRN WP" (green-pledges) with the CLAUDE.md convention ("SSRN Working Paper"), or update CLAUDE.md. sdr keeps "Replication Package" (Dataverse) next to "Code & Data" (zip) on purpose.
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
- **Orphaned file:** `trends.pdf` (Falling Stars 2019 version): link or delete.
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
