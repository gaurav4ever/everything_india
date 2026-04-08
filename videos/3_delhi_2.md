# Delhi — city video spec (playbook 2.2.1)

**Playbook:** [`../business/2.2.1_playbook_updated.md`](../business/2.2.1_playbook_updated.md)  
**Visitor-origin priority (ads / playlists):** [`cities_plan_priority.md`](cities_plan_priority.md) § Delhi — domestic: UP → Haryana → Punjab → Rajasthan → Maharashtra → Gujarat → Karnataka → MP → Bihar; international gateway mix (USA, UK, Canada, Australia, Gulf, then broader Asia).

---

## A. Versioning

| Field | Value |
|-------|--------|
| `playbook_version` | 2.2.1 |
| `methodology_version` | 1.0.0 |
| `changelog_row` | `2026-04-03 \| delhi \| 2.2.1 \| 1.0.0 \| full \| Initial spec from playbook apply` |

**Methodology lock (summary):** Place rankings use **Google Maps** listing signals (rating, review volume, recency of reviews) as of `last_verified_date`, combined with editorial fit for **narrative order** (not a second hidden sort). Scam copy is **pattern-first**; no named businesses unless `names_entity: true` + legal clearance.

---

## B. Machine-readable city spec (single source of truth)

```yaml
meta:
  city_slug: delhi
  city_display: Delhi
  playbook_version: "2.2.1"
  methodology_version: "1.0.0"
  last_verified_date: "2026-04-03"
  production_profile: full                    # flagship NCR hub; lite OK for velocity MVP
  vo_framing: honest_compile

compliance:
  scam_disclaimer_in_description: true
  ranking_attribution_line: "Rankings use Google Maps as of 2026-04-03; local lens = reviews primarily in Hindi/Hinglish where available."

hooks:
  hook1: "Delhi gets sold as a monument checklist—locals actually win on metro timing, neighbourhood order, and where not to queue."
  hook2_most_people_miss: "The same Old Delhi morning hits different if you start at the eastern edge and let the lane density thin out—most vlogs do the reverse and wonder why it's only chaos."
  agenda_bullets:
    - "Best months vs pollution + heat reality (no fairy tales)"
    - "Metro-first days: how many nights, which corridor to book near"
    - "10 stops in one story order—tourist vs local tags only on the end card"
    - "Breakfast / lunch / dinner pins with addresses"
    - "Scam patterns at stations, monuments, and cabs—end of video"
  retention_line_scams_at_end: "Last section: the repeat patterns Delhi travellers report at rail, airport, and Old Delhi—stay for the avoid list."

seasons:
  peak_summary: "Oct–Mar: clearest travel window for walking; big spikes Diwali–New Year and school holidays—expect queues at Red Fort, India Gate weekends, and higher hotel rates."
  off_peak_summary: "Apr–Jun: intense heat—schedule outdoor blocks early/late. Jul–Sep: humid monsoon—carry umbrella; some outdoor sites muddier."
  best_window: "Late Sept–early Oct shoulder; mid-Jan–mid-Feb weekdays after holiday peak; avoid only major festival evenings if you hate crowds."
  peak_pain: "Central Delhi hotel premiums Dec–Jan; weekend monument tickets sell out faster—book timed slots early."

transport:
  rows:
    - { mode: flight, from_city: "Any major Indian city / international", note: "IGI (DEL) primary; Aerocity metro link or app cab; prepaid taxi counters exist—compare with app fare band." }
    - { mode: train, from_city: "Mumbai / Kolkata / Bengaluru / Chennai / Lucknow", note: "New Delhi / NDLS / Hazrat Nizamuddin—use station metro signage; avoid unsolicited porter/cab touts inside the flow." }
    - { mode: bus, from_city: "UP / Haryana / Punjab / Rajasthan (interstate)", note: "ISBT Kashmere Gate / Anand Vihar; connect to metro for last mile." }
    - { mode: metro, from_city: "Within NCR", note: "DMRC is the spine—Yellow for Old Delhi/CP spine, Violet for IIT/Hazrat side, Airport Express for quick IGI transfer." }
  suggested_days: "3–4 for core Delhi only; 5–6 if adding slow days or a controlled Agra/Mathura day trip (separate video slug recommended)."

hotel:
  areas_proximity: "First-timers: near **Yellow/Blue/Violet** interchange comfort (e.g. CP / Rajiv Chowk orbit, Karol Bagh, South Delhi GK/Nehru Place corridor) beats a pretty name far from metro. **Paharganj** = budget + hustle. **Aerocity** = flight-heavy short stays. **Noida/Gurugram** = cheaper beds but daily NCR commute cost in time."
  booking_channel_pattern: "OTA + maps review triangulation; check **exact pin** distance to metro—listings say 'CP' loosely."
  comfortable_stay_price_band_inr: "Budget pockets ₹1,800–3,500 off-peak dorm/private; mid ₹3,500–7,500; premium central ₹8,000–18,000+ peaks Dec–Jan."

places:
  methodology_note: "Ordered for **one VO pass** (Act 4): flow minimizes backtracking from a typical **Old Delhi morning → south heritage → evening monument/lighting** arc. Maps scores inform inclusion, not on-screen re-sort. Full dual-column table lives in PDF/description."
  list:
    - name: "Jama Masjid + Old Delhi lanes (start east, exit west)"
      why: "Iconic start when light and stomach are empty; sets food + etiquette context for the rest."
      hook_two_lines: "Non-negotiable: shoulders/knees modesty inside; footwear plan. The lane energy is the scene—don't only chase the dome photo."
      tourist_score_tag: "High"
      local_score_tag: "High (lifeline, not theme park)"
      maps_ref_or_id: "Jama Masjid Delhi — verify hours/non-Muslim visitor windows on official/boards."
    - name: "Chandni Chowk (food + wholesale chaos)"
      why: "Densest 'Delhi is India compressed' block—pair with specific dish pins, not random wandering."
      hook_two_lines: "Pick **two** fixed dishes max in one visit; alley depth beats main-road photo ops."
      tourist_score_tag: "High"
      local_score_tag: "High"
      maps_ref_or_id: "Chandni Chowk — use named stall pins in food table below."
    - name: "Red Fort (timed entry)"
      why: "National narrative anchor; better with pre-booked slot and hydration plan."
      hook_two_lines: "Weekend slots go first—book before you book the hotel if dates are fixed."
      tourist_score_tag: "Very high"
      local_score_tag: "Medium"
      maps_ref_or_id: "Red Fort Delhi — ASI/official ticketing path only."
    - name: "Rajghat"
      why: "Short, calm contrast after Old Delhi intensity."
      hook_two_lines: "Go for silence, not selfies—security tone is stricter."
      tourist_score_tag: "Medium"
      local_score_tag: "Medium"
      maps_ref_or_id: "Rajghat"
    - name: "Humayun's Tomb"
      why: "Scale + garden pacing; photography-friendly before noon heat."
      hook_two_lines: "Arrive at open for empty frames—locals use it as park rhythm."
      tourist_score_tag: "High"
      local_score_tag: "High"
      maps_ref_or_id: "Humayun's Tomb"
    - name: "Qutub Minar complex"
      why: "Medieval stack + Mehrauli foot context in one ticketed cluster."
      hook_two_lines: "Don't skip the surrounding ruins—most groups hug only the minar base."
      tourist_score_tag: "Very high"
      local_score_tag: "Medium"
      maps_ref_or_id: "Qutub Minar"
    - name: "Mehrauli Archaeological Park"
      why: "Underrated walkable layers—pairs with Qutub same half-day if feet allow."
      hook_two_lines: "Sunset here beats another India Gate loop for repeat visitors."
      tourist_score_tag: "Rising"
      local_score_tag: "High"
      maps_ref_or_id: "Mehrauli Archaeological Park"
    - name: "India Gate + Kartavya Path (evening)"
      why: "Open, symbolic, low friction—good after a heavy monument day."
      hook_two_lines: "Weekend crowds explode—go late weekday if you want breathing room."
      tourist_score_tag: "Very high"
      local_score_tag: "Medium"
      maps_ref_or_id: "India Gate"
    - name: "Lodhi Garden"
      why: "Green reset; joggers + tombs—local tempo without leaving central south."
      hook_two_lines: "Morning light + coffee nearby beats another mall evening."
      tourist_score_tag: "Medium"
      local_score_tag: "Very high"
      maps_ref_or_id: "Lodhi Garden"
    - name: "Akshardham (Noida side) OR Lotus Temple"
      why: "Pick **one** for a disciplined half-day—both reward calm behaviour and security patience."
      hook_two_lines: "Akshardham: bag/phone rules strict—read same-day notices. Lotus: closed Mondays—verify before you metro."
      tourist_score_tag: "High"
      local_score_tag: "Medium"
      maps_ref_or_id: "Swaminarayan Akshardham Delhi / Lotus Temple — choose one in edit."
  full_dual_table_in_pdf_or_description: true

food:
  source_platform: "google_maps"
  scraped_or_verified_date: "2026-04-03"
  spots:
    - name: "Natraj Dahi Bhalle Wala"
      meal: lunch
      dishes: ["Dahi bhalla", "Aloo tikki"]
      address: "Near Central Bank, Chandni Chowk, Old Delhi (confirm pin on Maps before shoot)"
    - name: "Karim's (Jama Masjid area)"
      meal: lunch
      dishes: ["Mutton korma", "Roomali roti"]
      address: "Jama Masjid vicinity — use Maps pin; peak = queue discipline"
    - name: "Indian Coffee House (CP)"
      meal: breakfast
      dishes: ["Filter coffee", "Uttapam/masala dosa"]
      address: "Mohandas Karamchand Gandhi Marg, Connaught Place"
    - name: "Andhra Bhavan canteen"
      meal: lunch
      dishes: ["Meals thali", "Hyderabadi biryani (slot dependent)"]
      address: "1, Ashoka Road, Chanakyapuri"
    - name: "Wenger's (CP)"
      meal: breakfast
      dishes: ["Pastries", "Delhi-style patties"]
      address: "A Block, Inner Circle, Connaught Place"

scams:
  patterns:
    - pattern_id: "station_hotel_burned_down_taxi"
      behaviour_summary: "On exit from rail or ISBT, unsolicited helpers claim your booked hotel closed, burned, or overbooked—to reroute you to a commission hotel."
      how_to_avoid:
        - "Do not follow offline 'helpers' to transport desks."
        - "Call hotel directly; use app cab or prepaid counter with printed rate."
        - "If pressured, step back inside station concourse security line."
      names_entity: false
      sources:
        - { type: forum, url: "https://www.reddit.com/r/delhi/search/?q=hotel+scam+station", date_seen: "2026-04" }
        - { type: travel_advisory_pattern, url: "https://www.gov.uk/foreign-travel-advice/india/safety-and-security", date_seen: "2026-04" }
      triangulation_ok: true

    - pattern_id: "unofficial_monument_guide"
      behaviour_summary: "Outside ticketed ASI/monument zones, individuals pose as 'official' guides and quote inflated bundled rates or fast-pass lies."
      how_to_avoid:
        - "Buy tickets only from official counters/apps; ignore 'skip line' without verifying board signage."
        - "Use ASI-approved guide desks inside venue where available."
      names_entity: false
      sources:
        - { type: forum, url: "https://www.reddit.com/r/india/search/?q=delhi+guide+scam", date_seen: "2026-04" }
        - { type: news, url: "https://indianexpress.com/search/?q=tourist+guide+delhi+ASI", date_seen: "2026-04" }
      triangulation_ok: true

    - pattern_id: "airport_unlicensed_cab_tout"
      behaviour_summary: "Touts inside/arrival curve solicit cab rides at above-app rates or 'fixed Delhi rate' stories."
      how_to_avoid:
        - "Uber/Ola or airport prepaid with printed slip; ignore walk-up inside terminal flow."
        - "Know approximate band to central Delhi from live app quote before you exit."
      names_entity: false
      sources:
        - { type: forum, url: "https://www.reddit.com/r/delhi/search/?q=airport+cab", date_seen: "2026-04" }
        - { type: news, url: "https://www.hindustantimes.com/delhi/", date_seen: "2026-04" }
      triangulation_ok: true

    - pattern_id: "rickshaw_parked_shop_commission"
      behaviour_summary: "Cycle/auto drivers offer 'cheap' tour then insist on emporium stops with hard sell (textiles, gems, 'export surplus')."
      how_to_avoid:
        - "Agree route only; refuse unscheduled stops."
        - "Pay per meter/app where mandated; walk away if guilt-tripped."
      names_entity: false
      sources:
        - { type: forum, url: "https://www.reddit.com/r/delhi/search/?q=auto+rickshaw+shopping", date_seen: "2026-04" }
        - { type: news, url: "https://indianexpress.com/search/?q=delhi+tourist+rickshaw", date_seen: "2026-04" }
      triangulation_ok: true

carry_list:
  - "Metro card or NFC payment habit; small bills for walled-city micro-vendors."
  - "Reusable water + ORS summer; umbrella monsoon."
  - "N95/surgical mask stash Nov–Jan pollution weeks—check AQI same morning."
  - "Modest layer for Jama Masjid / active shrine visits."
  - "Power bank; monuments may restrict bags—pack light."

cta:
  primary:
    type: form_or_store
    url: "https://example.com/ei-delhi-pdf"   # replace with live form/Stan/Kit
    offer_label: "Detailed itinerary PDF"
  secondary_instagram_dm: true
  pinned_comment_duplicate_link: true

packaging:
  title_options:
    - "Delhi in 4 Days — Metro-First Route (Not the Usual Chaos)"
    - "Delhi Travel Guide 2026 — Old Delhi Order + Scams to Skip"
    - "Delhi Itinerary — 10 Stops, Food Pins, Station/Airport Patterns"
  description_body: |
    One honest compile: when to visit, where to stay on metro, 10 stops in narrative order,
    food pins with addresses, and pattern-first scam avoids (stations, monuments, airport).
    Rankings use Google Maps as of 2026-04-03; verify tickets/hours locally.
    Traveller reports only—not legal advice. Primary PDF link in first comment + description.
  tags:
    - "Delhi travel guide"
    - "Delhi itinerary"
    - "Old Delhi"
    - "Delhi metro trip"
    - "Delhi scams"
    - "India travel 2026"
    - "Qutub Minar"
    - "Chandni Chowk food"
  seed_comments:
    - "PDF + map layer: {cta.primary.url} — comment DELHI if you want a 1-page checklist."
    - "Which half-day did you skip—Akshardham or Lotus? Vote below."

long_tail:
  intent_tags: ["family", "first_india_trip", "budget_metro", "golden_triangle_addon", "solo_female_basics"]
  segment_hook_act0: "If Delhi is your first India city, book 2 nights before you commit to five—jet lag + pollution + heat punish overplanning."

ads:
  enabled: false                                 # set true when conversion + creative ready
  primary_goal: subscribed_to_channel
  tier_a_search_keywords:
    - "Delhi trip"
    - "Delhi itinerary"
    - "दिल्ली घूमने की जगह"
    - "Delhi travel guide 2026"
    - "Old Delhi food tour"
    - "Delhi metro tourist"
    - "Delhi station scam avoid"
  tier_a_placement_video_ids: []                 # hand-pick 20–40 competing Delhi guides/vlogs; refresh quarterly
  negative_keywords: ["delhi job", "delhi police exam", "delhi song", "delhi movie", "news live"]
  feeder_geos:
    - "Uttar Pradesh"
    - "Haryana"
    - "Punjab"
    - "Rajasthan"
    - "Maharashtra"
    - "Gujarat"
    - "Karnataka"
    - "Madhya Pradesh"
    - "Bihar"
    - "United States"
    - "United Kingdom"
    - "Canada"
    - "United Arab Emirates"
  ad_cut_duration_sec: 30
  campaign_name_prefix: "EI"
  utm_campaign_template: "utm_source=youtube&utm_medium=paid&utm_campaign=ei_delhi_{objective}"

assets:
  b_roll_notes:
    - "DMRC interior/exterior stock-safe; crowd establishing Old Delhi morning"
    - "Ticket QR on phone; Humayun's garden wide; Qutub iron pillar non-touch frame"
    - "India Gate evening wide; Lodhi morning joggers"
  proof_shot_slugs:
    - "metro_line_map_screenshot"
    - "app_cab_fare_quote_screenshot"
    - "monument_ticket_qr"
    - "street_food_bill_or_menu_board"
```

---

## Consolidated video script (NotebookLM-ready)

**Use:** Paste the block from **FULL SCRIPT — START** through **FULL SCRIPT — END** into NotebookLM (or any VO tool).  
**Framing:** `honest_compile` — facts compiled from Maps-style listings, official ticketing patterns, and what travellers report online; verify same-day rules, hours, and prices yourself.  
**B-roll:** Lines in `[square brackets]` are visual cues, not spoken.

---

### Chapter / lower-third labels (optional on-screen)

| Act | Label |
|-----|--------|
| 0 | Delhi — Metro first, not monument bingo |
| 1 | When to visit |
| 2 | Getting in — air, rail, bus |
| 3 | Where to stay |
| 4 | Ten stops — one walking story |
| 5 | Food pins |
| 6 | Patterns to avoid |
| 7 | Carry |
| 8 | PDF + next step |

---

### FULL SCRIPT — START

**ACT 0 — ENTRY**

Delhi gets sold as a monument checklist. Locals actually win on metro timing, neighbourhood order, and knowing where not to queue.

Here is what most people miss: the same Old Delhi morning feels totally different if you start at the eastern edge and let the lane density thin out. A lot of vlogs do the reverse—and then wonder why it is only chaos.

Quick agenda: best months without fairy tales about the air; how many days and which metro corridor to sleep near; ten stops in one clean story order—I will only spell out the tourist-versus-local lens once, on the end card; breakfast, lunch, and dinner pins with addresses; and at the end, scam patterns travellers report at stations, monuments, and the airport—stay for that avoid list.

**Honest frame:** This is a compile from public listings, routes that repeat across trip reports, and forum-style traveller chatter—not a “I live every lane” claim. Double-check tickets, monument hours, and security rules the week you travel.

*[B-roll: metro map overlay, Old Delhi lane wide, title card]*

**Optional first-India line:** If Delhi is your first city in India, book two nights before you lock five—jet lag, heat, and bad-air days punish overplanning.

---

**ACT 1 — SEASONS**

October through March is the clearest window for walking Delhi—but it is not magic. Late autumn and winter can still bring harsh air days; check AQI the same morning you head out.

Expect big spikes around Diwali through New Year and school holidays: longer queues at Red Fort, packed India Gate weekends, and higher hotel rates in central Delhi.

April through June is brutal heat—do outdoor blocks early or late. July through September is humid monsoon; carry an umbrella and assume some paths get muddier.

Sweet spots if you want fewer fireworks: late September into early October shoulder, or mid-January through mid-February on weekdays after the holiday crush. If you hate crowds, avoid stacking your only Old Delhi morning on a major festival evening.

*[B-roll: seasonal skyline, AQI widget stock, calendar graphic]*

---

**ACT 2 — TRANSPORT**

Flights land at IGI—Indira Gandhi International. Aerocity connects toward metro; app cab or prepaid taxi counters exist—glance at an app quote so you know the band before someone quotes “fixed Delhi price.”

Trains hit New Delhi, other NDLS-area terminals, or Hazrat Nizamuddin. Follow station metro signage; do not let unsolicited “helpers” steer you to a mystery cab stand.

Interstate buses often terminate at ISBT Kashmere Gate or Anand Vihar—metro is your spine for last mile.

Inside NCR, DMRC is the cheat code: Yellow line for the Old Delhi and Connaught spine, Violet toward the Hazrat side, Airport Express when you want a fast IGI transfer.

Plan three to four days for core Delhi only; give yourself five or six if you want slower days or a controlled Agra or Mathura add-on—treat that as its own trip plan, not a footnote.

*[B-roll: airport arrivals hall stock, train board, metro interior/exterior, ISBT sign]*

---

**ACT 3 — HOTEL**

First-timers: proximity to Yellow, Blue, or Violet interchange comfort beats a pretty hotel name twenty minutes from a station. Think Connaught Place and Rajiv Chowk orbit, Karol Bagh, or a South Delhi pocket like Greater Kailash or Nehru Place corridor—always verify the pin on a map.

Paharganj is budget and hustle. Aerocity works for flight-heavy short stays. Noida and Gurugram can be cheaper on paper; you pay it back in daily NCR commute time.

Book through your usual OTA but triangulate reviews on maps—and read distance-to-metro literally; “near CP” is a flexible phrase.

Rough bands: budget pockets off-season around eighteen hundred to thirty-five hundred rupees; mid three thousand five to seven thousand five; premium central eight thousand to eighteen thousand plus in December and January peaks.

*[B-roll: metro station exit, map pin zoom, hotel generic exterior stock]*

---

**ACT 4 — TEN STOPS (ONE PASS)**

One story order—Old Delhi morning, then south heritage, then open evening light.

One: **Jama Masjid and Old Delhi lanes**—start east, exit west when you can. Go modest on shoulders and knees inside; plan footwear. The lane energy is the point, not only the dome photo. Verify visitor hours and non-Muslim entry rules on the board the day you go.

Two: **Chandni Chowk**—wholesale chaos and food density. Pick two fixed dishes max per visit; alley depth beats standing on the main road for photos only.

Three: **Red Fort**—timed entry is real. Weekend slots disappear first; if your dates are fixed, book the fort before you romanticise the hotel.

Four: **Rajghat**—short, quiet contrast after Old Delhi intensity. Respect the silence; security is stricter than a casual park.

Five: **Humayun’s Tomb**—garden scale and photography-friendly light. At opening you get emptier frames; locals treat it like rhythm, not a sprint.

Six: **Qutub Minar complex**—medieval stack plus surrounding ruins in one ticket cluster. Do not skip the ruins—most tour blobs only hug the minar base.

Seven: **Mehrauli Archaeological Park**—underrated layers on foot; pairs with Qutub the same half-day if your feet still agree. Sunset here often beats another generic India Gate lap for repeat visitors.

Eight: **India Gate and Kartavya Path**—open, symbolic, low friction after a heavy monument day. Weekends explode; a late weekday visit breathes easier.

Nine: **Lodhi Garden**—green reset, tombs, joggers. Morning light plus coffee nearby beats defaulting to another mall evening.

Ten: **Pick one disciplined half-day—Akshardham on the Noida side, or Lotus Temple.** Akshardham: strict bag and phone rules—read same-day notices. Lotus: closed Mondays—verify before you metro. Do not try to “do both” on the same tired afternoon unless you enjoy security queues.

*[B-roll: each location establishing shot; ticket QR on phone; crowd density contrast]*

**ACT 4 — END CARD (SECOND LENS, ~30–40 seconds, on-screen columns OK)**

Quick lens—tourist heat versus local love, not a second full list.

**Very high on the tourist meter:** Red Fort, Qutub, India Gate.

**High on both tourist and local life:** Jama Masjid lanes, Chandni Chowk, Humayun’s Tomb, Lodhi Garden.

**Rising tourist attention, strong local use:** Mehrauli Archaeological Park.

**Pick-one half-day icons:** Akshardham or Lotus.

Full dual table—every stop with notes—is in the PDF linked below, not in this voiceover.

---

**ACT 5 — FOOD**

Pins are from Google Maps-style verification dated April 2026—reconfirm the pin before you shoot or publish.

**Breakfast:** Indian Coffee House on Mohandas Karamchand Gandhi Marg, Connaught Place—filter coffee, uttapam or masala dosa. **Also breakfast:** Wenger’s, A Block Inner Circle, Connaught—pastries and Delhi-style patties.

**Lunch:** Natraj Dahi Bhalle Wala near Central Bank in Chandni Chowk—dahi bhalla and aloo tikki. **Lunch:** Karim’s in the Jama Masjid vicinity—mutton korma, roomali roti; peak hours mean queue discipline, not improvisation. **Lunch:** Andhra Bhavan canteen, One Ashoka Road, Chanakyapuri—meals thali and Hyderabadi biryani when the slot allows.

Swap dinner in your edit if you add a dedicated dinner pin later; this block keeps lunch heavy near the Old Delhi arc.

*[B-roll: thali close-up, dahi bhalla, coffee pour, street stall queue]*

---

**ACT 6 — SCAMS (PATTERNS ONLY)**

Pattern one—**station or ISBT exit lie:** someone intercepts you claiming your booked hotel burned down, closed, or “never existed,” to reroute you to a commission hotel. Do not follow offline helpers to mystery transport desks. Call the hotel on your phone, use an app cab or a prepaid counter with a printed rate, and if pressure builds, step back inside the concourse security line.

Pattern two—**fake “official” monument guides** outside ticketed zones: inflated bundles or fake skip-the-line stories. Buy tickets only from official counters or apps; if someone promises a fast pass, verify against actual board signage; inside venues, use approved guide desks when available.

Pattern three—**airport cab touts** on the arrival curve quoting above-app fares. Use rideshare or airport prepaid with a printed slip; know your live app band to central Delhi before you exit the secure area.

Pattern four—**rickshaw or auto “cheap tour”** that becomes forced emporium stops—textiles, gems, export surplus stories. Agree the route only, refuse unscheduled stops, pay by meter or app where the law expects it, and walk away if the guilt trip starts.

These are repeat behaviours reported across traveller forums and news—not a verdict on one shop name.

*[B-roll: simple icon pack per pattern; wide shot station exit; prepaid taxi counter]*

---

**ACT 7 — CARRY**

Metro card or tap-to-pay habit; small notes for walled-city vendors. Reusable water and ORS in summer; umbrella in monsoon. Keep a mask handy November through January for bad-air weeks—check AQI that morning. Modest layer for Jama Masjid or active shrines. Power bank; many monuments punish big bags—pack light.

*[B-roll: flat lay pack shot, metro card, mask]*

---

**ACT 8 — CTA**

If you want the full dual table for all ten stops, the food sheet, carry checklist, and map layer, grab the detailed itinerary PDF—link in the description and pinned comment. Follow for the next city in this series. If you want a one-page checklist, comment **Delhi** and we will use that to prioritise replies.

This is traveller-sourced practical intel, not legal advice. Rankings leaned on Google Maps signals as of April 2026; rules, prices, and hours change—verify locally.

**FULL SCRIPT — END**

---

### NotebookLM paste variant (single paragraph, minimal stage directions)

If your tool prefers one continuous block, use this compressed version (same content, fewer cues):

Delhi gets sold as a monument checklist; locals win on metro timing and neighbourhood order. Start Old Delhi from the eastern edge so lanes thin out—most vlogs reverse it and only see chaos. Agenda: honest months for heat, pollution, and crowds; three to four days core Delhi, metro-corridor hotel logic; ten stops in one pass—Jama Masjid lanes east-to-west, Chandni Chowk with two dishes max, Red Fort on timed tickets, quiet Rajghat, Humayun’s Tomb at open, Qutub plus ruins, Mehrauli Archaeological Park same half-day if feet allow, India Gate weekday evening, Lodhi Garden morning, then pick only Akshardham or Lotus with security rules checked. End card: tourist-heavy equals Red Fort, Qutub, India Gate; high on both tourist and local equals Jama Masjid area, Chandni Chowk, Humayun’s, Lodhi; Mehrauli park rising; Akshardham or Lotus as half-day. Food: Indian Coffee House and Wenger’s Connaught for breakfast; Natraj Dahi Bhalle Chandni Chowk, Karim’s Jama Masjid area, Andhra Bhavan Chanakyapuri for lunch—verify Maps pins April 2026. Scams at end: fake hotel-closure story at rail or bus exits—call hotel, app or prepaid cab; fake official guides—ticket only official paths; airport touts—app or prepaid slip; rickshaw forced shops—route only, meter or app. Carry: metro tap, small cash, water, monsoon umbrella, mask on bad AQI days, modest clothes for mosque, light bags. Honest compile from listings and traveller reports—not on-ground biography. CTA: PDF itinerary in description and pin; comment Delhi for checklist. Verify everything the week you travel.

---

## C. Gates checklist (§C) — pre-publish

| Gate | Delhi spec status |
|------|-------------------|
| Freshness | `last_verified_date` set; refresh ≤90d or before major rule/ticket change |
| Ranking methodology | `methodology_version` + `places.methodology_note` + food `scraped_or_verified_date` |
| Scam triangulation | Four patterns marked `triangulation_ok: true` (≥2 source types each) |
| Scam entity names | All `names_entity: false` |
| Disclaimer | Bake `compliance.ranking_attribution_line` + traveller-verify line into description |
| VO honesty | `honest_compile` — Act 0 states compile from Maps + traveller reports |
| CTA resilience | Replace `cta.primary.url` placeholder before `publish_ready` |

---

## D–H. Production notes (Delhi)

- **Profile `full`:** Use 2.5D chapter frames only (Old Delhi, Metro, South tombs, India Gate)—not fake room interiors.
- **Act 4:** One VO pass through `places.list`; **one** end card comparing `tourist_score_tag` vs `local_score_tag`; full dual table in PDF only.
- **Act 6:** VO reads only `scams.patterns` rows—icons from shared scam pack.
- **§M ads:** When `ads.enabled: true`, clone `EI_Delhi_Search_IF` / `EI_Delhi_Placement_IF`, attach conversion, cap in-stream at 30s cut.

---

*End of Delhi spec — YAML block is machine source; **Consolidated video script** section is NotebookLM / VO paste; human QC uses §C table above.*
