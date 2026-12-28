# SEO agent run log

See `seo/AGENT_PLAYBOOK.md` for the process this follows.

## Run 1 — 2026-11-26

**Baseline search check:**
- "things to do with kids in Zichron Yaakov" — not visible. Results dominated by Expedia/Hotels.com/Wanderlog travel-guide listings (Ramat Hanadiv, Kfar Hadayag, Carmel Winery, pedestrian mall) — none are an arcade.
- "kids birthday party Zichron Yaakov" — not visible. No Zichron-specific results at all; generic Israel-wide party directories (karamel.co.il, easy.co.il) surfaced instead.
- "אטרקציות למשפחה או ילדים זכרון יעקב" — not visible. karamel.co.il's own Zichron Yaakov attractions pages dominate this query directly.
- "RKD ארקייד זכרון יעקב" (brand check) — not visible, even for the brand name itself. Only generic Zichron Yaakov town results came back.

(Caveat: checked via WebSearch, not Google directly — see playbook. Not authoritative, but a consistent "not showing up yet" signal across all 4 queries is a meaningful baseline regardless.)

**Technical audit findings:**
- Repo had moved on significantly since the last SEO work (3.5 months): a new online booking flow was added (`book.html` / `he/book.html`, Apps Script + payment webhook, updated birthday pricing). The new booking pages had full title/meta/canonical/hreflang already — but were **missing the `LocalBusiness` JSON-LD** every other page has.
- `photos.html` / `he/photos.html` still referenced two photos (`photo5.jpg`, `photo6.jpg`) that don't exist in `images/`, silently hiding 2 of 6 gallery tiles.
- Several images were far larger than needed for how they're displayed: `photo1/2/_3.jpg` were full 2048×1536 originals (450–560KB each) shown in a gallery grid at a few hundred px, and `rkd_birthright.png` was a 1.9MB PNG for a photographic image that should be a JPEG.

**Fixes made:**
- Added `LocalBusiness` JSON-LD (with the Basic/VIP party `Offer`s) to `book.html` and `he/book.html`, matching the pattern on every other page.
- Removed the two broken gallery tiles from `photos.html` and `he/photos.html`.
- Compressed `photo1.jpg` (535KB→219KB), `photo2.jpg` (447KB→190KB), `photo_3.jpg` (560KB→228KB); converted `rkd_birthright.png` to a resized JPEG (1.9MB→262KB) and updated its two references in `group-rates.html`/`he/group-rates.html`.
- Added this playbook + log so the process repeats consistently.

**Still open / needs owner action:**
- Recommend: get RKD listed on karamel.co.il and tiuli.com (see playbook) — these sites currently occupy the exact SERP positions we want.
- Recommend: confirm Google Business Profile is complete, and start collecting Google reviews.
- Site content (pricing, pages) can change independently of SEO work — always re-check live content; don't assume last run's findings still hold.

## Addendum to Run 1 — same day, Search Console access added

The owner set up a Search Console service account mid-run (`seo-reader@rkd-seo.iam.gserviceaccount.com`, added as a Restricted user on the `sc-domain:rkdzichron.com` property). `seo/search_console_report.py` was built to query it directly — **this replaces the WebSearch baseline with real data going forward**, whenever the running session has the key (see playbook's "Search Console access" section). The WebSearch-based baseline above undersold the site significantly — real numbers tell a better story:

**Real baseline (Search Console, last 90 days, lags ~2-3 days):**
- The site already has impressions on exactly the kind of queries it's targeting: "אטרקציות בזכרון יעקב" (avg position **1.5**), "זכרון יעקב אטרקציות" (avg position **1.0**, 1 click), "arcade near me" (position 7.8, 30 impressions), brand query "rkd" (position 3.6, 47 impressions).
- The Hebrew pages are working: `he/` (homepage) got 295 impressions and 30 clicks (10.2% CTR — strong) in 90 days; `he/book.html` 98 impressions; `he/birthday.html` 93 impressions.
- Weak spot found: "מסיבת יום הולדת לילדים" (kids birthday party — a core target phrase) sits at avg position **11.6** (page 2), 5 impressions, 0 clicks. Worth targeting directly in a future run.
- New keyword opportunity found that isn't targeted anywhere on the site yet: "מכונות משחק לאירועים בזיכרון יעקב" (game machines for events in Zichron Yaakov) — 33 impressions, avg position 7.5. Maps well to the Group Rates / events page; consider adding this phrasing there in a future run.
- **Possible technical issue, needs the owner to check (not a code fix):** the homepage shows up as two separate entries in Search Console — `http://rkdzichron.com/` (594 impressions) and `https://rkdzichron.com/` (324 impressions) — suggesting plain HTTP may not be redirecting to HTTPS. This agent's sandboxed network couldn't confirm the live redirect behavior directly (the proxy only tunnels HTTPS). The owner confirmed "Enforce HTTPS" on GitHub Pages was on from the start, never toggled — so this is likely just old data from the 90-day lookback window (e.g. from before the SSL certificate finished provisioning when the custom domain was first set up) rather than a live, ongoing issue. Still unconfirmed with certainty — if a future run's Search Console data keeps showing a growing `http://` count rather than it fading out, that would mean it's a live problem after all and worth a harder look.

## Addendum 2 to Run 1 — same day, Doppler closes the automation gap

The owner set up a Doppler vault (project `rkd-seo`, config `prd`) holding the Google service-account key, and granted this session read access via a service token saved through `request_credential` for `api.doppler.com`. `seo/search_console_report.py` now fetches the key from Doppler automatically instead of needing it pasted into a session — **tested working with no local key file present**. This closes the gap flagged above and in the playbook's old "Known gaps" section: the unattended weekly job can now pull real Search Console data every run instead of falling back to WebSearch. See the playbook's "Search Console access" section for how this is wired up.

## Run 2 — 2026-11-26

**Baseline search check (real Search Console data):**
Same 90-day window as Run 1's addendum (too little time has passed for meaningful movement). Owner asked to explicitly target more English phrasings ("fun things to do in Zichron Yaakov", "family activities Zichron Yaakov", "children's activities Zichron Yaakov"). Checked the real data for these: no exact matches yet, but close variants are already getting isolated impressions — "fun activities to do" (1 impression, position 1.0), "indoor fun places for kids" (1, position 15), "rainy day activities for kids" (1, position 10), "kids and fun" (1, position 2.0). Target query list in the playbook updated to include these phrasings explicitly, and `TARGET_QUERIES_SUBSTRINGS` in the script updated ("children", "fun", "activities" added) so future reports surface matches on them.

**Technical audit findings:**
- Clean. All 14 pages (7 English + 7 Hebrew) have valid title/meta description/canonical/hreflang/JSON-LD — no broken images, no oversized images (only one at 262KB, already compressed from 1.9MB in Run 1, not worth further squeezing), all pages present in `sitemap.xml`.
- The underperforming query flagged in Run 1 ("מסיבת יום הולדת לילדים", avg position 11.6) is already exactly matched by `birthday.html`'s title tag — there's no further on-page optimization to make here. The low position is more likely an off-site-signals problem (backlinks/reviews/directory listings) than a content gap.

**Fixes made:** (PR link: to be added on merge)
- Reworked the homepage's "Fun Things to Do" section copy (English + Hebrew) to explicitly include "fun things to do in Zichron Yaakov" and "children's activity" phrasing, alongside the "family activity" wording already there — natural sentence, not keyword-stuffed.
- Updated `seo/AGENT_PLAYBOOK.md`'s target query list and `search_console_report.py`'s topic-matching substrings per the owner's request.

**Still open / needs owner action:**
- **Needs a direct answer before acting:** real Search Console data shows meaningful volume (33 impressions, position 7.5) for "מכונות משחק לאירועים בזיכרון יעקב" — literally "game machines for events in Zichron Yaakov." That phrasing reads like someone searching for a mobile/rental arcade service brought to their own venue, which is a different offering than the Group Rates page (groups visiting RKD's own location). Did not add this to any page copy without confirming RKD actually offers that service — adding it otherwise would be an inaccurate claim.
- Recommend: get RKD listed on karamel.co.il and tiuli.com (carried over from Run 1 — still not done).
- Recommend: confirm Google Business Profile is complete, and start collecting Google reviews (carried over from Run 1 — still not done).
- Watch the `http://` vs `https://` homepage split in Search Console over the next few runs — should fade out if it's just old data, as suspected; if the `http://` count keeps growing instead, that means it's a live redirect problem worth investigating harder.

## Run 3 — 2026-11-26

Follow-up to Run 2: owner asked how to get the exact target phrases (not just the underlying concept) to literally appear on the site, in both languages.

**What was done:** Audited all 10 target phrases (5 English, 5 Hebrew) from the playbook against the live page text with exact substring matching. 4 English and 2 Hebrew phrases were only approximately covered (right concept nearby, but not the literal contiguous phrase) — reworked the homepage About/intro copy and the birthday page's meta description, in both languages, so every target phrase now appears verbatim at least once:
- EN: "fun things to do in Zichron Yaakov", "family activities Zichron Yaakov", "children's activities Zichron Yaakov", "arcade Zichron Yaakov" (all on `index.html`), "kids birthday party Zichron Yaakov" (`birthday.html`)
- HE: "דברים כיפיים לעשות בזכרון יעקב", "פעילות משפחתית בזכרון יעקב", "פעילויות לילדים בזכרון יעקב", "ארקייד בזכרון יעקב" (all on `he/index.html`), "מסיבת יום הולדת לילדים בזכרון יעקב" (`he/birthday.html`)

Kept it to one natural sentence per phrase rather than repeating any phrase multiple times per page — exact-match keyword stuffing is a known negative signal, not a positive one, so the goal was "present once, naturally," not maximum repetition.

**Fixes made:** (PR link: to be added on merge) — see files listed above.

**Still open / needs owner action:** unchanged from Run 2 (karamel.co.il/tiuli.com listing, Google Business Profile, reviews, the "מכונות משחק לאירועים" service-offering question, watching the http/https split).

## Run 4 — 2026-11-26

Owner clarified the real goal: iterate over **all** real, relevant search phrases in both languages — not a fixed hand-picked list — until each one sits at page 1 (avg position ≤10). Rebuilt the agent around this: `seo/search_console_report.py` now maintains a persistent `seo/keyword_tracker.json`, auto-populated from every real query Search Console reports that matches the topic-relevance filter, tracking each one's position over time and its `targeting` / `page1` status. The playbook's "Target queries" section is rewritten accordingly — the fixed list becomes a handful of seed phrases, not the actual target set.

**Keyword tracker summary (first run of the tracker, seeded from current data):**
- 27 relevant queries already at page 1 (no action)
- 16 relevant queries not yet at page 1 ("new opportunities," since this is the tracker's first run — nothing was previously tracked)
- 0 promoted, 0 "still targeting" (both expected to populate starting next run, once this run's targets get re-checked)
- Caught a false positive: "ערכות לגיל הזהב זכרון וקשר" (15 impressions, position 56.9) matched the relevance filter only because "זכרון" generically means "memory" in Hebrew, not because it's about Zichron Yaakov — it's a senior-citizens program, unrelated to this business. Documented in the playbook as a known filter risk; did not treat it as a real opportunity.

**Fixes made (targeting 3 of the 16 opportunities):** (PR link: to be added on merge)
- "מסיבת יום הולדת לילדים" (5 impressions, position 11.6 — closest near-miss): the exact phrase was already in `birthday.html`'s title/meta, but the page's most prominent H1 used the *plural* "מסיבות" where the real query is *singular* "מסיבת" — fixed the H1 (both `birthday.html` and `he/birthday.html`) to match the singular form people actually search.
- "air hockey arcade" (2 impressions, position 13.0): added the exact phrase to `air-hockey.html` / `he/air-hockey.html`'s tagline, which didn't contain it before.
- "משחקי וידאו לילדים בזיכרון יעקב" (3 impressions, position 14.3): added "video games" / "משחקי וידאו" as an explicit synonym alongside "arcade games" / "משחקי ארקייד" on the homepage (`index.html`, `he/index.html`), since the site previously only used "arcade games" wording.

**Still open / needs owner action:** unchanged from Run 2/3 (karamel.co.il/tiuli.com listing, Google Business Profile, reviews, the "מכונות משחק לאירועים" service-offering question, watching the http/https split) — plus: next run should check whether these 3 fixes moved their target queries' positions.

## Run 5 — 2026-11-26

Owner relayed a suggestion (from asking Gemini about similar agent setups) to add keyword-expansion/autocomplete-based research, to find real searches the site has zero visibility on — not just improve queries it already shows up for. Declined the specific third-party tools suggested (installing an unreviewed third-party MCP server or plugin means running someone else's code with real tool-calling permissions — a real supply-chain risk not worth taking when we already have a working equivalent) and built this ourselves: `seo/keyword_expansion.py` queries Google's own public autocomplete endpoint directly (no API key, no third-party service) with root phrases in both languages, and feeds new candidates into `seo/keyword_tracker.json` with status `candidate`.

**Keyword expansion run (first time):**
- 10 root phrases (5 English, 5 Hebrew) → 20 new on-topic candidates added to the tracker, 0 already known
- Real finds worth noting: "פעילויות גיבוש בזכרון יעקב" (team-building activities) — a genuinely new angle the site never mentioned; "אטרקציות בזכרון יעקב למבוגרים/לזוגות" (for adults/for couples) — audience segments beyond "kids and families" that autocomplete surfaced; "משחקיה" as a real alternate Hebrew word for "play center" people search, distinct from "ארקייד"
- Filtered out off-topic noise automatically (hotels/restaurants/winery dominate generic "Zichron Yaakov" autocomplete — added an exclude list rather than treating those as opportunities)

**Fixes made (1 of the 20 candidates, per the playbook's "1-2 per run" guidance):** (PR link: to be added on merge)
- Added "team-building outing" / "פעילויות גיבוש בזכרון יעקב" to `group-rates.html` / `he/group-rates.html`'s intro copy — a true repositioning of the existing group-visit offering (not a new claimed service), alongside the school-trip/family-reunion framing already there.

**Still open / needs owner action:** unchanged from Run 4, plus: the other 19 candidates from this run are logged in the tracker for future runs to consider (notably the "for adults"/"for couples" angle, which could suit the existing air hockey tournament page).

## Run 6 — 2026-11-26

Demo/test run at the owner's request, to show the full loop end-to-end: search → real rank → fix → redeploy → re-check.

**Keyword tracker summary:** 0 promoted, 0 new opportunities, 16 still targeting, 27 already page 1. (Same 90-day data window as Run 5 — too soon since the last fetch for Google to have recrawled anything; the 16 "still targeting" queries are the same ones from Run 4/5, now correctly carried forward by the tracker instead of re-appearing as "new.")

**Two more real queries acted on this run** (from the "still targeting" list, not yet touched in prior runs):
- "indoor fun places for kids" / "games and arcades" (positions 15 / 14): the word "indoor" didn't appear anywhere on the site despite RKD genuinely being an indoor venue — added "an indoor play spot" (EN) / "משחקייה מקורה" (HE) to the homepage About section.
- "משחקייה" / "משחקייה לילדים" (play center for kids, position 62, and also independently surfaced by Run 5's autocomplete expansion): added "משחקייה" as a Hebrew synonym alongside "ארקייד" in the same homepage edit above.

**Flagged, not acted on (needs owner confirmation):**
- Three "escape room" queries ("חדר בריחה בזכרון", "חדר בריחה זכרון", "חדרי בריחה זכרון יעקב", positions 49–62): RKD is an arcade, not an escape room — unless the business actually also offers an escape-room feature, this is a different business category and not worth chasing.
- "יום הולדת גיימינג פתח תקווה" (birthday gaming in Petah Tikva, position 21): Petah Tikva is a different city entirely — likely Google surfacing a tangentially related page, not a realistic target.

**On re-running immediately after the fix:** the rank numbers above are unchanged from Run 5 (same real data, same 90-day window) — that's expected. Google needs real time (days to weeks) to recrawl the updated pages and re-rank them; an immediate re-check cannot show movement yet. The next genuine checkpoint is the scheduled Monday run, or any manual run from here forward — if "indoor"/"משחקייה"-related queries climb or start getting more impressions in future runs, that's the fix working.

**Still open / needs owner action:** unchanged from Run 5, plus the escape-room and Petah Tikva questions above.

## Run 7 — 2026-11-26

Owner asked specifically about "activities for kids Zichron" and asked to formalize an explicit master list of prompts the agent checks (not just dynamically discovered ones).

**Validated via Google's own autocomplete** (not guessed — only added if Google echoed it back as a recognized real query): "kids activities zichron yaakov" (EN) and "מה לעשות עם ילדים בזכרון יעקב" / "דברים לעשות בזכרון יעקב" (HE) were all real, confirmed searches, and none were on the site yet.

**Fixes made:** (PR link: to be added on merge)
- Added "kids activities Zichron Yaakov" to the homepage's opening hook sentence (EN)
- Added "מה לעשות עם ילדים בזכרון יעקב" and "דברים לעשות בזכרון יעקב" (the plain, non-"כיפיים" variant) to the homepage's opening hook sentence (HE)
- Added the newly-validated phrases to `ROOT_PHRASES` in `seo/keyword_expansion.py` and ran it — found 6 new candidates ("zichron yaakov events," "דברים לעשות בזכרון יעקב והסביבה," "דברים לעשות בזכרון יעקב בשבת," among others)
- Added a full **master prompt list** to `seo/AGENT_PLAYBOOK.md` — every phrase the agent checks, with status, so it's a reviewable, explicit list rather than scattered across run logs

**Still open / needs owner action:** unchanged from Run 6, plus the new candidates from this run's expansion (notably "zichron yaakov events" and the "והסביבה"/"and surroundings" pattern, which keeps recurring in Hebrew autocomplete — may be worth a dedicated angle in a future run).

## Run 8 — 2026-11-26

Owner asked four things: (1) a Google Sheets export (phrases × run dates, rank in each cell; second tab = running change log), (2) what caps the number of iterations, (3) confirm the "good enough" rank threshold, (4) make the agent consider rewriting existing content for real users, not just bolting on keyword sentences.

**Answers / changes:**
- (2) Added a real rule: after 4 separate runs of on-page edits on a query with no promotion to page 1, stop editing for it and mark it "needs off-site work" instead (`GIVE_UP_AFTER_EDITS` in `seo/search_console_report.py`, enforced by `queries_to_abandon()`).
- (3) Confirmed existing `PAGE1_POSITION = 10.5` is the threshold — already matches the "top 10ish" goal, nothing changed.
- (4) Added an explicit "rewrite before you append" rule to the playbook: every edit must pass "would a real visitor find this clearer/more appealing," not just "does it contain the keyword" — this was already the practice in Runs 1-7, now it's written down as a hard requirement.
- (1) Built `seo/sheets_sync.py` (same service-account auth, Sheets API scope instead of Search Console's) and extended `keyword_tracker.json`'s schema with per-query `history` (every run's position, for the Rankings tab) and a tracker-level `changes_log` (for the Changes tab, populated via a new `record_edit()` function). Backfilled 8 changes_log entries for every fix made in Runs 4-7 retroactively, so the sheet won't start empty.

**Still open / needs owner action:**
- The spreadsheet itself needs one-time setup only the owner can do (a service account can't create/share a Sheet on its own): enable the Sheets API for the `rkd-seo` GCP project, create a Google Sheet, share it with `seo-reader@rkd-seo.iam.gserviceaccount.com` as Editor, and give the Sheet ID. Documented in the playbook's "Rank tracking spreadsheet" section.
- Everything from Run 7 (karamel.co.il/tiuli.com, Google Business Profile, reviews, "zichron yaakov events" / "והסביבה" candidates, escape room / Petah Tikva / Shabbat mismatches).

## Sheets sync — live, 2026-11-26

Owner shared the Sheet ID, I set it up end-to-end: enabled Sheets API access, ran `seo/sheets_sync.py` against the real sheet — worked on the first try. Verified both tabs' actual content via a direct API read (not just "no errors"): Rankings tab correctly lists all 69 tracked phrases with status; Changes tab correctly lists all 8 backfilled fixes with working PR links. Hardcoded the sheet ID as the script's default (not a secret) so no env var is needed going forward — just `python3 seo/sheets_sync.py`.

Sheet: https://docs.google.com/spreadsheets/d/1l_cSP6HYGr7Au2Xubz5cLCXoMsp3KaN-57pMd5zMG60/edit

## Finding — 2026-11-26: Google Business Profile confirmed, real gap identified

Owner tested a real search ("זכרון יעקב אטרקציות לילדים" / "זכרון יעקב, attractions for kids") in incognito and got Google's "Things to do" visual carousel (Ramat Hanadiv, First Aliyah Museum, local wineries, bike rentals, a ceramics studio) with no RKD. **Important: this carousel is a completely different system than everything this agent tracks** — it's populated from Google's Places/Maps data and (for at least some entries, given visible ticket prices) travel/ticketing partner feeds, not from website content or organic web search at all. None of the on-page SEO work in this repo can influence it directly.

Checked the actual Google Business Profile (owner has access): it exists and is reasonably well set up — primary category "Video arcade," secondary categories Toy store / Game store / Children hall / Children's amusement center (all accurate, not the problem), phone and address match the site, 4.7 star rating.

**The real, confirmed gap: only 15 reviews**, versus the carousel's actual occupants — Ramat Hanadiv (13K reviews), Beit Aharonson Museum (1.2K), Yekev Tishbi (2.1K), First Aliyah Museum (717). This is almost certainly the dominant reason RKD doesn't appear in that specific carousel, far more than any website content gap. (Caveat: can't be fully certain reviews alone guarantee inclusion in this specific feature, given the apparent ticketing-partner angle on some entries — but growing reviews is unambiguously valuable regardless, for Maps ranking, the local pack, and conversion.)

Also found a typo in the Business Profile description: "כף" should be "כיף" — a one-letter owner-side fix, unrelated to this repo.

**This resolves part of a long-standing "still open" item** (confirm GBP exists/is complete) and sharpens it: the profile itself isn't the gap, review volume is. Recommending the owner start a review-generation effort (e.g. a QR code at the venue, or a WhatsApp follow-up after birthday bookings) as the single highest-leverage outstanding item — more impactful right now than further on-page work.

## Finding — 2026-11-26: real search confirms a known weak query, sharpens the directory recommendation

Owner searched "זכרון יעקב אטרקציות לילדים" live, from within Zichron Yaakov (best-case local-intent conditions), scrolled past the carousel to the regular organic results, and RKD wasn't there. This looked alarming at first but is actually **consistent with, not contradictory to**, what the tracker already shows:
- "אטרקציות בזכרון יעקב" (no "for kids") — tracked at position 1.5, genuinely good
- "אטרקציות לילדים בזכרון יעקב" (with "for kids") — already flagged since Run 5 as position ~54, a known weak point

Adding "for kids" moves the query into materially harder territory. The sheet isn't wrong; this is just a different, harder query than the one that was doing well.

**The more useful finding**: every single organic result on that page was a directory/aggregator/tourism-board site — karamel.co.il, TripAdvisor, **visit-zichronyaakov.co.il** (the town's own official tourism site), easy.co.il, a Facebook parents' group. Zero individual attraction websites ranked. This is a real, consistent pattern for "best things to do for kids in [town]" style queries — Google strongly favors roundup/list content over individual business pages here, close to regardless of that business's own SEO quality.

**Sharpened recommendation**: for this specific query category, the realistic path isn't out-ranking these sites with rkdzichron.com — it's getting *listed inside* them. Specifically, in priority order based on what actually showed up in this real search:
1. **visit-zichronyaakov.co.il** — the official town tourism board's attractions page. Likely free/easy for a local business to request a listing.
2. **TripAdvisor** — claim/create a listing for RKD as an attraction (free to list a business).
3. **karamel.co.il** and **easy.co.il** (carried over from Run 1) — Israeli kids'-activity directories.

This supersedes the vaguer "get listed on karamel.co.il and tiuli.com" recommendation from Run 1 with concrete, evidence-backed targets.

## Finding — 2026-11-26: Google's AI Overview confirms the same root cause a third way

Same search ("זכרון יעקב אטרקציות לילדים"). Owner noticed Google's AI Overview box (an LLM-generated summary shown above all other results) names two competing play centers — "משחקיית מדבר" (Bamidbar, described as very new) and "Play Game" — under a "Playgrounds and challenge games" category, but not RKD.

This is a third distinct Google surface (after regular organic results and the "Things to do" carousel) landing on the same root cause. AI Overview doesn't crawl and rank rkdzichron.com directly — it synthesizes a summary from whatever Google's index already has *written about* local businesses, which is almost certainly the same directory/aggregator pages identified in the previous finding (karamel.co.il, visit-zichronyaakov.co.il, TripAdvisor, easy.co.il). If competitors are named on those pages and RKD isn't, the AI Overview can only cite what it can find — it has nothing to say about a business that isn't mentioned anywhere it reads.

**This doesn't change the recommendation, it strengthens it to near-certainty**: getting RKD listed/mentioned by name on those directory and tourism-board pages is now confirmed relevant across three separate, high-visibility Google surfaces (organic results, the attractions carousel, and AI Overview) — not a single-surface fix. This is now the clear top priority over any further on-page website work.

## Run 9 — 2026-12-07

First scheduled weekly run. Real Search Console data (90-day window, via Doppler-loaded service account) — no WebSearch fallback needed. Keyword expansion last ran in Run 7 (11 days ago), so it was skipped this week; it's due in a run or two.

**Housekeeping:** the tracker's `run_count` was 7 while the log already had a Run 8 (Run 8 changed tooling only and never ran the report). I set `run_count` to 8 before running, so `next_run_number()` returned 9 and the tracker, Sheet and log all use the same run number again.

**Keyword tracker summary:** 0 promoted / 4 new not-yet-page-1 / 14 still targeting / 25 page 1 (78 phrases tracked in total, including candidates).
- **No movement on anything edited in Runs 4–7.** Every "still targeting" query that was edited ("מסיבת יום הולדת לילדים" 11.6, "air hockey arcade" 13.0, "משחקי וידאו לילדים בזיכרון יעקב" 14.3, "games and arcades" 14.0) shows exactly the same impressions and position as Run 7. No new impressions have come in since those edits; all of their data predates the edits. With 11 days elapsed and this little volume, there's nothing to judge yet. Their edit counts are still well below the give-up threshold (1 each), so **nothing was abandoned this run**.
- Holding/growing on page 1: "arcade near me" grew from 30 to **53 impressions**, with position 7.8 → 8.5 (still page 1). "מכונות משחק לאירועים בזיכרון יעקב" holds at 7.5 / 33 impressions.
- New, not yet page 1: "arcade game near me" and "arcade place near me" (1 impression each, position 11.0, just off page 1). One impression is too little signal to act on; watch these next run. "חדר בריחה זכרון יעקב" (escape room, 48) is already flagged as out of scope. "משחקיית מדבר מול זכרון" (53) is a **competitor's brand name** (the Bamidbar play center from the AI Overview finding), so it's not a target.
- **Relevance-filter gap fixed:** "משחקייה" (3 impressions, position 9.7) and "entertainment near me" (2, 1.5) were real, on-topic queries the tracker wasn't capturing. I added "משחקייה", "משחקיה" and "entertainment" to `TARGET_QUERIES_SUBSTRINGS`, and both now count as page 1. One more match, "משחקיה דילן דרור" (looks like a different named play center), is a page-1 match but probably not a real target.

**Technical audit findings:**
- All 14 pages (7 EN + 7 HE) pass the checks: title, meta description, canonical (self-referencing, correct), hreflang en/he/x-default, valid JSON-LD, Open Graph tags, all present in `sitemap.xml`, no broken image/CSS/JS references, no image over 300KB. No new pages since the last run. `robots.txt` allows everything and points to the sitemap.
- **Stale sitemap `lastmod`:** every URL still showed 2026-08-09 or 2026-09-08, even though 12 of the 14 pages changed on 2026-11-26 (Runs 2–7). Stale dates give Google less reason to recrawl the edited pages quickly, which matters because the Run 4–7 copy fixes haven't been picked up yet.
- **English birthday meta description was 253 characters.** Google cuts these off at about 155–160, so the price and booking prompt were never visible in results. It also opened with an awkward sentence ("Planning a kids birthday party Zichron Yaakov families love?").

**Fixes made:** https://github.com/tpeckerman/rkd-site/pull/30
- `sitemap.xml`: set each URL's `lastmod` to its real last-changed date from git history (and today for `birthday.html`). This helps Google recrawl the pages edited in Runs 4–7.
- `birthday.html` meta description rewritten to 155 characters: "Kids birthday party in Zichron Yaakov: a private hour at RKD Arcade with unlimited play, claw machine games and a picnic table. From NIS 450 for 16 guests." It keeps the master-list phrase "kids birthday party Zichron Yaakov", now as a natural sentence, and the starting price now fits inside the visible snippet. This is a technical/readability fix, not an edit for a tracked Search Console query, so no `record_edit()` call was made. (The Hebrew version, 194 characters, was left alone: it targets "מסיבת יום הולדת לילדים", which was edited in Run 4 and needs time to show results first.)
- `seo/search_console_report.py`: relevance-filter additions (above).
- I deliberately made **no new copy edits for tracked queries**. None of the earlier edits has had time to register, and the only new near-page-1 queries have 1 impression each. Editing the same pages again now would be churn, and the playbook warns against that.

**Sheets sync:** OK. 78 phrases and 8 logged changes synced.

**Still open / needs owner action:**
- **Top priority (unchanged since the 2026-11-26 findings): get RKD listed by name on visit-zichronyaakov.co.il, TripAdvisor, karamel.co.il and easy.co.il.** Three different Google surfaces point to this as the reason RKD doesn't appear for "attractions for kids" searches.
- **Reviews:** 15 Google reviews vs. hundreds or thousands for the attractions Google shows. Start a review drive (QR code at the venue, WhatsApp follow-up after birthday parties).
- Business Profile typo "כף" → "כיף" (owner-side, one letter) — not known to be fixed yet.
- "מכונות משחק לאירועים בזיכרון יעקב" (33 impressions, position 7.5, the site's 3rd-highest query): still waiting on the owner to say whether RKD offers arcade machines for off-site events. If yes, a short section on the Group Rates page could turn these impressions into bookings.
- Escape room / Petah Tikva / Shabbat-hours mismatches: unchanged and not targeted.
- http vs https homepage split in Search Console: still present (http 566 impressions vs https 368). Keep watching; if http keeps growing, check the GitHub Pages "Enforce HTTPS" setting.

## Run 10 — 2026-12-14

Scheduled weekly run. Used real Search Console data (90-day window, service account loaded from Doppler), so no WebSearch fallback was needed. Keyword expansion last ran in Run 7 (18 days ago), so I ran it this time. It found **0 new candidates**: all 25 autocomplete suggestions were already tracked. Not due again for a few weeks.

**Keyword tracker summary:** 0 promoted / 5 new, not yet page 1 / 18 still targeting / 28 page 1 (87 phrases tracked in total, including candidates). **Nothing was abandoned:** no query has more than 2 edit runs.
- **First sign that a Run 4 edit is working:** "משחקי וידאו לילדים בזיכרון יעקב" went from 3 to **7 impressions**, and its position improved from 14.3 to **11.4**, just off page 1. This is the first tracked query to pick up new impressions since the Run 4–7 edits.
- No change for "מסיבת יום הולדת לילדים" (11.6), "air hockey arcade" (13.0), "games and arcades" (14.0), "arcade game near me" / "arcade place near me" (11.0). Their impressions and positions are the same as in Run 7, so there's still no new data to judge them by.
- Page 1 is holding: "arcade near me" has 56 impressions at position 8.6 (1 click), "מכונות משחק לאירועים בזיכרון יעקב" is at 7.5 with 33 impressions, and "arcade" is at 5.3 with 17.
- **Relevance-filter gap fixed:** the filter only knew the town spelled "זכרון", but real queries also spell it "זיכרון" (with a yod). Because of this, "משחקי וידאו בזיכרון יעקב" (3 impressions, position 16.7) wasn't tracked at all. I added "זיכרון" and "משחקי וידאו" to `TARGET_QUERIES_SUBSTRINGS`. That query and "משחקי וידאו" (8.0, page 1) are now tracked.
- New 1-impression queries I'm not targeting yet: "משחקיות בזכרון יעקב" (21.0) is on topic; I'm watching it. "ארלקינו זכרון" (18.0) looks like another business's name. "סקייטפארק זכרון יעקב" (47.0) is a skatepark, a different category. "יום הולדת גיימינג ראשון לציון" (23.0) is a different city, like the Petah Tikva query.
- "vr" (8 impressions, 9.2) isn't tracked and isn't a target: the site doesn't mention VR anywhere. If RKD does have VR games, that's worth telling the agent.

**Technical audit findings:**
- All 14 indexed pages (7 EN + 7 HE) still pass: title, meta description, self-referencing canonical, hreflang en/he/x-default, valid JSON-LD, OG tags, sitemap entries, no broken image/CSS/JS references, no image over 300KB. `robots.txt` is fine. No pages are new since Run 9, and no non-SEO commits were made to main.
- **Homepage meta descriptions were too long:** EN was 200 characters and HE was 169. Google cuts snippets at about 155–160, so on the two highest-traffic pages the end of the snippet was hidden. Fixed (below).
- Still too long, left for a later run: `group-rates.html` (173), `book.html` (166), `he/birthday.html` (194). I kept to the 1–3 fixes rule. The HE birthday one also targets "מסיבת יום הולדת לילדים", which is still waiting on data from its Run 4 edit.
- `rkd_bday_flyer.html` / `rkd_jobs_flyer.html` are printable flyers from July. Nothing links to them, they aren't in the sitemap, and they have no `<title>`. They don't show up in Search Console page data, so they cause no harm. I left them as they are.

**Fixes made:** https://github.com/tpeckerman/rkd-site/pull/31
- `he/index.html` meta description: rewritten from 169 to 148 characters: "מחפשים אטרקציה לילדים בזכרון יעקב? RKD הוא ארקייד רטרו במדרחוב עם משחקי ארקייד ומשחקי וידאו קלאסיים, מכונות כדורים — והמקום למסיבת יום הולדת לילדים." The fix is mainly about length. I also changed "משחקי ארקייד קלאסיים" to "משחקי ארקייד ומשחקי וידאו קלאסיים", the same wording as the page's own intro paragraph. This targets **"משחקי וידאו לילדים בזיכרון יעקב"** (11.4, improving) and **"משחקי וידאו בזיכרון יעקב"** (16.7). Logged with `record_edit()`, so the first query now has 2 edit runs and the second has 1. The exact phrase "מסיבת יום הולדת לילדים" is kept. "למשפחה" was dropped from the description, but it's still in the title.
- `index.html` meta description: rewritten from 200 to 152 characters: "Fun things to do with kids in Zichron Yaakov: RKD is a retro arcade on the pedestrian mall with classic games, claw machines and kids' birthday parties." This is a readability/truncation fix, not an edit for a tracked query, so no `record_edit()`.
- `sitemap.xml`: set `lastmod` to 2026-12-14 for both homepages.
- `seo/search_console_report.py`: relevance-filter additions (above).

**Sheets sync:** OK. 87 phrases and 10 logged changes synced.

**Still open / needs owner action:** (no change since Run 9. Nothing has been confirmed as resolved.)
- **Top priority: get RKD listed by name on visit-zichronyaakov.co.il, TripAdvisor, karamel.co.il and easy.co.il.** This is the main thing holding back "אטרקציות לילדים בזכרון" (still position ~54).
- **Reviews:** RKD had 15 Google reviews at last check. Start a review drive (QR code at the venue, WhatsApp follow-up after birthday parties).
- Business Profile typo: "כף" should be "כיף".
- "מכונות משחק לאירועים בזיכרון יעקב" (33 impressions, 7.5): does RKD rent arcade machines for off-site events? If so, a short Group Rates section could turn these impressions into bookings.
- New question: does RKD have any VR games? ("vr", 8 impressions.)
- http vs https homepage split is growing (http 632 impressions vs https 395, up from 566 / 368). Check that "Enforce HTTPS" is on in the GitHub Pages settings.
- Escape room / Petah Tikva / Rishon LeZion / Shabbat mismatches: not targeted.

## Run 11 — 2026-12-21

Scheduled weekly run. Used real Search Console data (90-day window, service account loaded from Doppler), so no WebSearch fallback was needed. Keyword expansion ran last week (Run 10, 0 new candidates), so I skipped it. It's due again around Run 13.

**Keyword tracker summary:** 0 promoted / 5 new, not yet page 1 / 23 still targeting / 30 page 1 (95 phrases tracked in total, including candidates). **Nothing was abandoned:** the most-edited query has 2 edit runs.
- **The two "video games" queries edited in Run 10 slipped:** "משחקי וידאו לילדים בזיכרון יעקב" has 15 impressions (up from 7) but its position dropped from 11.4 to **16.7**. "משחקי וידאו בזיכרון יעקב" has 11 impressions (up from 3) and dropped from 16.7 to **31.4**. More impressions at lower positions usually means Google is testing the page for more variations of the search, not that the edit hurt. The Run 10 edit is one week old and the figure is a 90-day average, so it's too early to judge. I made no new edits for these queries. Check again next run.
- **"מכונות משחק לאירועים בזיכרון יעקב" is at the edge of page 1:** position 7.5 → **10.3**, with 37 impressions. It's still the site's 3rd-biggest query. Run 2's question about what this query means is still unanswered, so I made no edits (see Still open).
- Holding on page 1: "arcade near me" (57 impressions, 8.7), "arcade" (17, 5.3), "arcade machine" (5, 8.8), "סנוקר זכרון יעקב" (4, 2.0).
- New, not targeted yet: "arcade places" (3 impressions, 11.7) is close to page 1 but has too little data to edit for. Watch it. "משחקיה לילדים בזיכרון יעקב" (29.0) and "משחקים לילדים" (16.0) have 1 impression each. "משחקיה מדבר מול זכרון" and "מדבר זכרון יעקב" (47.0) are the competing Bamidbar play center's name, so they aren't targets.

**Technical audit findings:**
- All 14 indexed pages (7 EN + 7 HE) still pass: title, meta description, self-referencing canonical, hreflang en/he/x-default, valid JSON-LD, 7 OG tags each, every OG image file exists, sitemap entries, no broken image/CSS/JS references, no image over 300KB. `robots.txt` is fine. No new pages and no non-SEO commits since Run 10.
- The three meta descriptions still too long after Run 10 (`he/birthday.html` 194, `group-rates.html` 173, `book.html` 166) are now fixed (below). Every page's meta description is now 155 characters or less.

**Fixes made:** https://github.com/tpeckerman/rkd-site/pull/32
- `he/birthday.html` meta description: rewritten from 194 to 153 characters: "מסיבת יום הולדת לילדים בזכרון יעקב: שעה פרטית ב-RKD ארקייד עם משחק ללא הגבלה, 60 משחקי מכונת כדורים ושולחן פיקניק. מ-450 ₪ עד 16 משתתפים. הזמינו אונליין." It now opens with the exact query instead of a question. The page's real package details (1 private hour, 60 claw-machine games, NIS 450 for up to 16 people) and the booking prompt now fit in the visible snippet. This page has 112 impressions at average position 11.4, so it is just off page 1. Targets **"מסיבת יום הולדת לילדים"** (11.6). Logged with `record_edit()`: the query now has 2 edit runs (Runs 4 and 11).
- `group-rates.html` meta description: rewritten from 173 to 153 characters. The filler ending "and non-stop fun" was cut so the snippet ends on what's offered. This is a truncation fix, not an edit for a tracked query, so no `record_edit()`.
- `book.html` meta description: rewritten from 166 to 148 characters ("Book a kids birthday party at RKD Arcade in Zichron Yaakov online: ..."). This is a truncation fix, so no `record_edit()`.
- `sitemap.xml`: set `lastmod` to 2026-12-21 for the three edited pages.

**Sheets sync:** OK. 95 phrases and 11 logged changes synced.

**Still open / needs owner action:** (no change since Run 10. Nothing has been confirmed as resolved.)
- **Top priority: get RKD listed by name on visit-zichronyaakov.co.il, TripAdvisor, karamel.co.il and easy.co.il.** This is the main thing holding back "אטרקציות לילדים בזכרון" (still at position ~54).
- **Reviews:** RKD had 15 Google reviews at last check. Start a review drive (QR code at the venue, WhatsApp follow-up after birthday parties).
- Business Profile typo: "כף" should be "כיף".
- **More urgent now:** "מכונות משחק לאירועים בזיכרון יעקב" (37 impressions) has slipped to position 10.3, right at the edge of page 1. Does RKD rent arcade machines for off-site events? If so, a short Group Rates section could keep it on page 1 and turn these impressions into bookings.
- Does RKD have any VR games? ("vr", 8 impressions, 9.2.)
- The http vs https homepage split keeps growing: http has 650 impressions and https has 405 (up from 632 / 395). Check that "Enforce HTTPS" is on in the GitHub Pages settings.
- Escape room / Petah Tikva / Rishon LeZion / Shabbat / skatepark mismatches: not targeted.

## Run 12 — 2026-12-28

Scheduled weekly run. Used real Search Console data (90-day window, service account loaded from Doppler), so no WebSearch fallback was needed. Keyword expansion also ran, one week before it was due (I called the script with `--help`, which it ignores). It found 1 new suggestion, "עוגות יום הולדת בזכרון יעקב" (birthday cakes), which isn't something the site offers. I removed it from the tracker and added "עוגות" to the script's off-topic list. Not due again for a few weeks.

**Keyword tracker summary:** 0 promoted / 16 new, not yet page 1 / 28 still targeting / 34 page 1 (117 phrases tracked in total, including candidates). **Nothing was abandoned:** the most-edited query has 2 edit runs.
- **"משחקייה"-type searches (play center) are growing:** "משחקיות בזכרון יעקב" went from 2 to 6 impressions (position 27.0 → 22.7) and "משחקיה לילדים בזיכרון יעקב" from 1 to 3 (29.0 → 18.3). "משחקיה זכרון יעקב" (27.0) and "משחקייה זכרון יעקב" (11.0) are new. They all land on the Hebrew homepage. Targeted this run.
- **"arcade game places"** is new, with 12 impressions at position 10.9, just off page 1. Targeted this run.
- **"משחקי וידאו לילדים בזיכרון יעקב"**: 24 impressions (up from 15), position 16.7 → 18.6. Split by page, `he/birthday.html` averages 12.0 and the Hebrew homepage 22.8. "משחקי וידאו בזיכרון יעקב" is at 29.9 (was 31.4). The first query has been edited twice, the second once. No edits this run, so the Run 10 change can still be judged.
- **"מכונות משחק לאירועים בזיכרון יעקב"** (39 impressions) is at 10.46, which only just counts as page 1. Split by page, the homepage (the http address) averages 4.6 over 29 impressions, while `he/birthday.html` averages 20.7 over 9. So the falling average comes at least partly from a second page also appearing lower down, and doesn't by itself show the homepage slipping.
- "arcade near me" is drifting: 7.8 (Run 7) → 8.7 (Run 11) → 9.2, 56 impressions. Still page 1; watch it.
- "מסיבת יום הולדת לילדים" (11.6, 5 impressions) and "air hockey arcade" (13.0, 2 impressions) still have no new data.
- Not targets: seven new queries appear to be for the competing play center Midbar / "מדבר מול זכרון", and "משחקייה ארלוזורוב" looks like a play center elsewhere.
- **Relevance-filter gap fixed:** added "משחקיות", "משחקיית" and "hockey". Five more real queries are now tracked, including "air hockey near me" (1.0) and "משחקיות" (1.0), with 1 impression each.

**Technical audit findings:**
- All 14 indexed pages (7 EN + 7 HE) still pass: title, meta description (155 characters or less), self-referencing canonical, hreflang en/he/x-default, valid JSON-LD, 7 OG tags each, sitemap entries, no broken image/CSS/JS references, no image over 300KB. `robots.txt` is fine. No new pages.
- **Out-of-date page, missed by earlier runs:** `air-hockey.html` and `he/air-hockey.html` still advertise the July 23 tournament and take sign-ups. The page was added on 2026-07-20, so that date appears to be five months past. The meta descriptions also say "July 23 ... sign up now", and both Tournaments pages link to it under "View Tournament & Sign Up". Not changed, because only the owner knows whether it was held, moved or will be repeated.
- **http vs https, checked:** `http://rkdzichron.com/` returns a 301 redirect to https, so the redirect works and there's no setting to change. Google is still showing the old http address for the homepage (649 impressions, vs 425 for https).

**Fixes made:** https://github.com/tpeckerman/rkd-site/pull/33
- `he/index.html` homepage tagline: "הארקייד הרטרו שלכם בלב זכרון יעקב" → "משחקיית ארקייד רטרו בלב זכרון יעקב". It tells Hebrew readers what kind of place this is; until now "משחקייה" only appeared in the About paragraph. Targets **"משחקיות בזכרון יעקב"** and **"משחקיה לילדים בזיכרון יעקב"** (first logged edit for each).
- `index.html` homepage tagline: "classic games, claw machines & non-stop fun" → "the place for classic arcade games, claw machines & non-stop fun". Targets **"arcade game places"** (first logged edit).
- `sitemap.xml`: set `lastmod` to 2026-12-28 for both homepages.
- `seo/search_console_report.py`, `seo/keyword_expansion.py`, `seo/AGENT_PLAYBOOK.md`: filter additions and new master-list phrases (above).

**Sheets sync:** OK. 117 phrases and 14 logged changes synced.

**Still open / needs owner action:**
- **New: the air hockey tournament page.** Is there a new date, or should the page be changed to "past event, get notified about the next one"?
- **Top priority for rankings (unchanged): get RKD listed by name on visit-zichronyaakov.co.il, TripAdvisor, karamel.co.il and easy.co.il.** "אטרקציות לילדים בזכרון" is still at position 54.
- **Reviews:** RKD had 15 Google reviews at last check (2026-11-26). Start a review drive (QR code at the venue, WhatsApp follow-up after birthday parties).
- Business Profile typo: "כף" should be "כיף" (not known to be fixed).
- "מכונות משחק לאירועים בזיכרון יעקב" (39 impressions): does RKD rent arcade machines for off-site events?
- Does RKD have any VR games? ("vr", 4 impressions, 7.8.)
- Optional: in Search Console, use URL Inspection on `https://rkdzichron.com/` and choose "Request indexing", which may help Google move off the http address. This replaces the earlier "Enforce HTTPS" item, now resolved.
- Escape room / Petah Tikva / Rishon LeZion / Shabbat / skatepark mismatches: not targeted.
