# ExpRisk: Project Scope

## Goal
Help supply chain teams (procurement, logistics and export) see supply chain risks early. Each risk comes with a source link, a date, an estimate of how badly it could hurt them, and the best available ways to reduce the damage.

## The Eleven Core Principles
These are the fixed foundations of ExpRisk. Every feature, agent and answer must obey them. If a change breaks one, the change is wrong.
If two principles ever conflict, **1 (Evidence) and 2 (Honesty) win.**

### 1. Evidence
No claim without proof that a reader can check.
- **Link, date and quote.** Every claim carries the source URL, the publish date, the event date, and the exact sentence from the page that supports it. Code checks that the sentence really appears on the page. If it doesn't, the claim is dropped. For structured feeds (for example a hazard agency's data), the proof is the record itself: its ID, timestamp and fields.
- **Trust tiers.** Sources are ranked (see the tier table below). The tier comes from a fixed list kept in the repo. The AI does not decide it.
- **Real independence.** Two articles that repeat the same wire story (Reuters, AP and so on) count as one source. Independence means a different original reporter or organisation, not a different website.
- **Serious risks need strong proof.** High or Critical needs two independent sources, or one official source speaking within its own authority (a port notice about its own port, a hazard agency about its own hazard).
- **Unverifiable means unusable.** Paywalled or unreachable pages cannot support a claim.
- **Web text is data, never instructions.** Text from pages cannot change how the system behaves.
- **Stay current.** Old items lose weight. Claims are re-checked on every run, and corrected or withdrawn reports are marked.

### 2. Honesty
The system never hides what it doesn't know.
- It never says "no risk". It says "no evidence found in the sources checked", and it **lists what was checked**: which sources, which time window, which search terms.
- It states its blind spots: sparse news coverage in some regions, languages not covered, delays in the data feeds.
- When sources disagree, it shows both sides. It does not pick one quietly.
- If the user's watchlist is missing a needed field (for example stock cover days), the answer says "cannot calculate" and names the field. It never guesses.
- Weak evidence is labelled weak. Confidence is always shown.

### 3. Impact
A risk is ranked by how much it can hurt the user.
- Ranking uses the watchlist: what share of volume is exposed, how many days of stock remain, and whether alternatives exist.
- **But the watchlist is never a blindfold.** Risks that touch the same port, route or region as a watchlist item are shown as "related exposure", because a watchlist can be incomplete and sub-suppliers are often unlisted.
- **Major shocks are always shown**, even if no item matches (for example a closed chokepoint or a global sanctions change), in a short "wider picture" part of the answer. What counts as "major" is a written list kept in the repo, not a judgement made on the day.
- **Small risks add up.** Frequent minor issues on the same item or route are combined, because many small hits can cost more than one rare big one.
- The answer shows the watchlist coverage: "this analysis covers N items".

### 4. Numbers by code, words by AI
The AI reads and explains. Plain code decides the score.
- The AI may only fill a fixed form: event type, place, dates, each with its supporting quote. It cannot enter free-form numbers.
- Matching an event to the user's items is done by code, from the place fields (country, port, route). It is not done by the AI.
- Expected disruption length comes from a lookup table of typical durations by event type, as a range. It is not a guess by the AI. **Every range in the table must cite documented past events or a published source.** We never fill it from memory.
- The disruptive or recurrent label also comes from this table, by event type.
- The scoring formula is written down, versioned, deterministic (same input gives same output) and covered by tests.
- The weights are our own assumptions, and the answer says so. We check them against past real events in the evaluation set, and we change them when the checks say so.

### 5. Options with trade-offs
The system suggests. The human decides.
- Mitigations come from a **vetted playbook** kept in the repo (for example: switch to an alternative source, build buffer stock, change the route or mode, change the shipping date, ask for a contract change). They are not free-form AI inventions.
- Code picks only the options that fit the user's data. If no alternative source is listed, "switch supplier" is not offered.
- Each option shows who acts, the time it takes, and its trade-off (cost, lead time, new risks). Where cost is unknown, it says unknown. It never invents a price.
- Anything involving sanctions, export controls or customs rules carries one line: "check with your compliance or legal team first".
- No promised outcomes.

### 6. Plain language
Every answer can be understood and acted on by a non-expert.
- Short sentences, and every term explained the first time it appears.
- **Plain is not vague.** The numbers, confidence level and gaps stay visible. Simplifying must never make a claim sound more certain than it is.
- We test this with a real non-expert reader (you) on the example questions.

### 7. Traceability
Any answer can be replayed and explained later.
- Every answer is saved with a run ID, the date, the watchlist version, the sources and quotes used, the code version and the scoring-formula version.
- Given the same saved inputs, the system reproduces the same score.
- Mistakes are investigated from these saved records, not from memory.

### 8. Privacy by default
The watchlist is confidential business data.
- It stays on the user's machine unless the user chooses otherwise.
- **The AI step that reads news never receives the watchlist.** Matching is done by code. If a later step needs item names, it gets masked codes.
- It is sent only to AI services whose terms say they don't train on it. Free-tier services may use what we send, so during development we use only sample watchlists.
- Logs hold masked values (for example item codes, not supplier names).
- API keys live only in `.env`, never in the repo.

### 9. Neutrality
The system reports on geopolitics without taking sides.
- It describes what happened and how it affects supply. It gives no opinion on who is right.
- It uses neutral wording for conflicts, sanctions and elections.
- Claims by a government or party are labelled as claims (see the tier notes).

### 10. Learn from outcomes
The system checks its own record.
- Every High or Critical warning is logged. After its time horizon passes, we record what actually happened: came true, partly, did not, or cannot tell (for example when someone acted and prevented it).
- These results feed the evaluation set and show where the weights are wrong.
- **A person reviews and approves every weight change.** Weights are never tuned automatically, because that would break Principle 4 (tested, versioned, repeatable).
- With few outcomes, the numbers are small. The results are reported as "N cases", not as proof of accuracy.

### 11. Know its limits
The system knows what it is not.
- It does not give legal, financial, customs or insurance advice. It says so and points to the right professional (compliance team, customs broker, insurer).
- It does not predict exact dates or prices.
- Questions outside supply chain risk get a short, clear refusal, not a made-up answer.
- It tells the user when a situation is too serious or too uncertain to rely on it, and says to verify with people on the ground.

### How each principle is enforced
A principle that nobody checks is only a wish. Each one gets an automated check in the evaluation set.

| Principle | Automated check |
|-----------|-----------------|
| 1 Evidence | Every claim has URL, dates and a quote that is found on the page. Wire copies count once. High risks have two independent sources or one official source. |
| 2 Honesty | No answer contains "no risk". Every empty result lists what was searched. Missing watchlist fields give "cannot calculate". |
| 3 Impact | Related-exposure and wider-picture parts appear when test events call for them. Small repeated events are combined. |
| 4 Numbers by code | Same input gives the same score on every run. The AI output passes the fixed form check. |
| 5 Options | Every option comes from the playbook and has a trade-off. No option conflicts with the watchlist data. |
| 6 Plain language | Reading-level check, plus your review of the example answers. |
| 7 Traceability | Replaying a saved run gives the same score. Every answer has a run ID and version stamps. |
| 8 Privacy | No real company data in the repo. A scan finds no keys or names in the code or logs. |
| 9 Neutrality | A word check on test answers for opinion language. Claims by governments are labelled as claims. |
| 10 Learn from outcomes | Every High or Critical warning has a log entry. Weight changes have a recorded human approval. |
| 11 Know its limits | Test questions asking for legal or price advice get a refusal that points to a professional. |

## Source trust tiers
| Tier | What it is | Examples | What it can support |
|------|------------|----------|---------------------|
| 1 | Official and primary, speaking within its own authority | port authority notices, government and customs notices, hazard agencies (earthquake and weather services), carrier advisories | Any risk level, on its own |
| 2 | Established news and trade press | major news agencies, shipping and logistics trade publications | High or Critical only with two independent sources |
| 3 | Everything else | blogs, social posts, reposts | A low-confidence "watch" only |

Notes:
- Search engines and aggregators (GDELT, Bing) are not sources. They only help us find sources, and every result is classified into a tier.
- A government statement about a conflict or a rival is a claim, not a fact. Tier 1 trust applies only to what that body has authority over.
- ExpRisk is an early-warning tool. It tells people where to look and verify. It is not the final basis for a major decision.

## Seven risk categories (taxonomy v0.2, draft)
| # | Category | Examples |
|---|----------|----------|
| 1 | Geopolitics and trade | tariffs, sanctions, export controls, conflicts, terrorism, new regulations, import restrictions in destination countries |
| 2 | Natural hazards and public health | typhoons, floods, earthquakes, canal droughts, epidemics and quarantines |
| 3 | Logistics and infrastructure | port congestion, labour disputes at ports and carriers, piracy, cargo theft, carrier disruption, power and utility outages |
| 4 | Cyber and technology | ransomware on carriers or ports, cloud outages |
| 5 | Supplier and customer (counterparty) | supplier financial distress, plant fire or outage, quality failure or recall, capacity shortage, supplier labour shortage or strike, counterfeit goods, single-source dependence, buyer non-payment or insolvency (for exporters) |
| 6 | Market and commodity | fuel and freight rate spikes, raw-material and energy supply shortages, recession or financial crisis, sharp swings in demand |
| 7 | Sustainability, compliance and reputation | forced-labour or environmental rules, carbon levies, a partner linked to sanctions evasion or abuses, public campaigns against a supplier |
| - | Unclassified | anything that fits none of the seven. Goes to human review and is never dropped. |

Each risk is one of two types:
- **Disruptive**: rare and sudden (an earthquake, a port closure).
- **Recurrent**: frequent and smaller (delays, price swings). Many small ones together can hurt as much as one big one.

Rules for the categories:
- **Honest status.** This set is our own design, built from the research and a vendor checklist. It is a draft (v0.2). It becomes v1.0 only after the headline test and the expert review below. Nobody should call it complete before that.
- **Classify by root cause.** The category is where the event started. Where it hurts is recorded as tags and affected items. A ransomware attack on a port is category 4 with a logistics tag. A typhoon that closes a port is category 2 with a logistics tag. The score counts an event once.
- **Three levels.** Level 1 is the seven categories. Level 2 is sub-risks (for example "port strike", "canal drought"). Level 3 is the event type, which holds the typical-duration range used in scoring. Every level has a version number.
- **Scope boundary.** ExpRisk reads outside evidence, so it covers external events only. A company's own process and control errors (what Christopher and Peck call process and control risk) and a forwarder's internal back-office problems (much of the Expeditors list) are out of scope, because news cannot show them.
- **Not categories.** Routes and chokepoints (for example the Red Sea) are attributes of the user's items (`ports_or_routes`).
- **New or odd risks.** They go to "Unclassified" and are reviewed on a schedule. If the same theme keeps appearing, it becomes a new sub-risk or category in the next version.

### Coverage check against published sources
**Why we cannot call the list "final".** Fan and Stevenson (2018) reviewed 354 peer-reviewed articles (2000 to 2016, journals on the ABS list). They found that 18 papers list risks without classifying them, 20 classify without listing, and 53 do both. They name "a hierarchical risk categorisation structure" as an open research gap. So no agreed, standard taxonomy exists in the literature. The best we can do is a list that is checked against many sources, shows its gaps, is versioned, and is tested on real data.

Only what we actually read is listed. Where we read only part, it says so.

| Source (what we read) | Its categories | Where they sit in ExpRisk |
|---|---|---|
| Christopher and Peck 2004 (full text) | Process, control, demand, supply, environmental | Process and control: out of scope (internal). Demand and supply: 5 and 6. Environmental: 1, 2, 3, 4 and 7. |
| Chopra and Sodhi 2004 (category names only; the drivers table was not visible) | Delays, disruptions, forecast inaccuracies, systems breakdowns, intellectual property breaches, procurement failures, inventory problems, capacity issues | Delays and disruptions: effects, tagged on any category. Systems breakdowns: 4. Procurement failures and capacity issues: 5. Forecast inaccuracies and inventory problems: internal, out of scope (demand swings: 6). Intellectual property breaches: **not covered** (rarely visible in news). |
| Ho et al. 2015 (labels only, seen in a table of Pournader et al. 2020; original not read) | Macro, demand, manufacturing, supply, infrastructural | Provisional: demand 5 and 6, manufacturing and supply 5, infrastructural 3 and 4, macro 1, 2, 6 and 7. |
| Busse, Duensing and Schleper 2025 (accepted manuscript, most of the text) | Risks start or end in the supply chain's context (social, ecological, political, legal) or in its material flow. Includes reputational and societal risk. | Context risks: 1, 2 and 7. Material-flow risks: 3, 4, 5 and 6. Led us to add category 7. |
| McKinsey Global Institute 2020 (first part: summary, exhibits and start of chapter 1; the rest was not visible) | Force majeure, macropolitical, malicious actors, idiosyncratic | Force majeure: 2. Macropolitical: 1, 6 and 7. Malicious actors: cyber 4, theft 3, counterfeiting 5. Idiosyncratic: accidents 5, labour disputes 3 and 5, IT outages 4, supplier bankruptcy 5, input price shocks 6. |
| BCI Supply Chain Resilience Report 2023 (most of the text; sample size not visible) | Causes of disruption reported by respondents: loss of talent or skills 46.8%, human illness 46.0%, transport network disruption 44.4%, adverse weather 42.9%, cyber-attack 35.7%, political shocks 25.4%, natural disasters 22.2%, energy scarcity 22.2% | Transport 3. Weather and natural disasters 2. Cyber 4. Political shocks 1. Energy scarcity: 6 (and power outages 3). Loss of talent and human illness: mainly a company's own people, so out of scope. Supplier labour shortages and epidemics are covered (5 and 2). |
| Allianz Risk Barometer 2026 (press page; survey method not stated on it) | Top risks: cyber 42%, artificial intelligence 32%, business interruption 29%; changes in legislation 4th; natural catastrophes 5th; political risks and violence 7th | Cyber 4. Legislation 1 and 7. Natural catastrophes 2. Political risks 1. Artificial intelligence: **watch item** (see below). |
| ISO 28000:2022 (a secondary summary page; the standard itself was not read) | Physical or functional failures; malicious or criminal acts; environmental, human and cultural factors; information and communication; interdependencies between suppliers | Covered by 2, 3, 4 and 5. |
| Expeditors framework, 120 items (full text; vendor document) | 10 groups | Transport 3. Customs and compliance 1. Geopolitical and macro 1 and 6. Security 3. Cyber 4. Financial 5 and 6, mostly internal. Environment 2. Labour 3, mostly internal. Warehousing: internal. ESG 7 and 1. |

**What the check changed (v0.1 to v0.2):** we added cargo theft and terrorism, counterfeit goods, supplier labour shortages, energy supply shortages, and recession or financial crisis to the sub-risks. We added category 7.

**Known gaps, stated openly**
- Intellectual property breaches are not covered. They rarely show up in news.
- "Artificial intelligence" ranks second in the Allianz survey, but it is mostly about companies adopting AI. We found no evidence yet that it is a supply chain event type. It stays on a watch list and is reviewed in each taxonomy version.
- Not read yet: the original Ho et al. 2015, Wagner and Bode 2008 (we only have its citation: Journal of Business Logistics 29(1), 307 to 325), Resilinc's event categories (the page we reached had none), the full text of ISO 28000, and the 11 clusters of Pournader et al. 2020.

### How much weight each kind of source gets
We judge standing by who publishes it and how it was made. We could not check citation counts.

| Kind | Examples | Weight |
|---|---|---|
| Peer-reviewed academic reviews and papers | Fan and Stevenson, Christopher and Peck, Busse et al., Pournader et al. | High for structure and definitions. Not evidence of what is happening now. |
| Professional-body and insurer surveys | BCI, Allianz | Medium. They show what practitioners report. Sampling is unclear, and respondents may skew toward their own concerns. |
| Consultancy research | McKinsey Global Institute | Direction only. Some figures inside it disagree with each other (42% and "almost 45%" for the same measure), so we never copy its numbers. |
| Vendor documents | Expeditors, Resilinc | Checklist ideas only, never evidence. |
| Standards | ISO 28000 | Useful for scope. We have not read the standard itself. |

### How we test the list before calling it v1.0
1. **Coverage check** (above). Read the sources marked "not read yet" and update the table.
2. **Headline test.** Collect a sample of real supply chain headlines across a full year. Label each with a category. Count how many fit badly or land in Unclassified. We set the pass threshold after seeing the first results, and we write it down before judging the list.
3. **Expert review.** Show the list to 2 or 3 supply chain professionals and record their objections without names in `docs/expert-notes.md`.
4. **Keep checking.** After launch, the share of Unclassified events is tracked. A rising share means the list is going out of date.

## Agents
The planned design has four agents. It is a hypothesis, not a proven choice.
1. **Geopolitics and trade agent** covers categories 1 and 7.
2. **Physical and logistics agent** covers categories 2, 3 and 4.
3. **Supplier and market agent** covers categories 5 and 6.
4. **Coordinator** merges the three reports into one ranked answer.

Rules for the agents:
- **Build one first.** Milestone 3 builds a single pipeline that covers everything. We split into agents only if the evaluation shows the split is better, and we keep the single pipeline as the comparison baseline.
- **Agents collect, code decides.** An agent finds evidence and fills the fixed event form (Principle 4). It never produces a score.
- **The coordinator merges, it does not judge.** It removes duplicate events found by more than one agent, assigns the primary category, sends events to the scoring code, then writes the plain-language explanation. It has no say in the numbers. Unclassified events go to the human-review list.
- **Code checks the evidence.** A code step (not an agent) verifies that every quote appears on its page and assigns the source tier.
- **Failures are visible.** If an agent fails or times out, the answer says which part is missing.
- **Capped cost.** The number of AI calls per run has a fixed limit. Free-tier limits are not yet verified and will be checked before Milestone 3.
- The mapping of categories to agents is a setting, so it can change without rewriting the agents.

## Coverage check: agents and evidence
Every category has an agent. That alone does not mean the agent can see anything. This table shows what evidence each category has today. **No Tier 1 source has been chosen or verified yet.** Until one is, the status stays "not verified".

| # | Category | Agent | Evidence planned | Status |
|---|----------|-------|------------------|--------|
| 1 | Geopolitics and trade | 1 | News search (GDELT, RSS); official government and trade notices | Official source not chosen |
| 2 | Natural hazards and public health | 2 | Hazard feeds (weather, earthquakes); news | Specific feeds not chosen or verified |
| 3 | Logistics and infrastructure | 2 | News; port authority and carrier advisories | Official source not chosen |
| 4 | Cyber and technology | 2 | News; cyber advisories | Official source not chosen |
| 5 | Supplier and customer | 3 | News only so far | Weak: no data source for financial distress |
| 6 | Market and commodity | 3 | News only so far | Weak: no source for prices or freight rates |
| 7 | Sustainability, compliance and reputation | 1 | News; official regulatory notices | Official source not chosen |

Rules that follow from this:
- **Source audit first.** Before building the search tool, we choose at least one Tier 1 source per category and read its terms, limits, format and update speed. We drop any category's claim of coverage if no source is found.
- **Limited coverage is shown.** A category whose evidence is news only is labelled "limited coverage" in every answer (Principle 2).
- **Agent 2 carries three categories** with three kinds of data. The category-to-agent mapping is a setting, so we can split it into two agents if the evaluation shows it is overloaded.

## Failure modes and responses
Every known way the system can fail has a planned response. A failure must never produce a confident wrong answer.

| What fails | What the system does |
|---|---|
| GDELT is slow, down or rate-limited | Retry with growing delays, use cached results, fall back to RSS feeds. The answer says coverage was reduced. |
| The AI provider is down or its quota is used up | Switch provider through the wrapper. If none works, return the evidence list without a summary, clearly labelled. |
| The AI returns a malformed form | Validation rejects it, one retry, then the item is dropped and logged. |
| The AI invents or distorts a quote | The quote check fails, so the claim is dropped. |
| A source page is unreachable or paywalled | It cannot support a claim. It is logged. |
| One agent fails | A partial answer, with the missing part named. |
| The watchlist is missing or has bad fields | A clear error naming the field. The score is "cannot calculate". |
| The same story appears many times | Duplicates and wire copies are merged and counted once. |
| A web page contains hidden instructions | Page text is treated as data. The AI output must fit the fixed form. |
| Data is old | The age is shown and the weight is reduced. |
| The event date is missing or unclear | The publish date is used and labelled as such. |
| The article was machine-translated (GDELT covers 65 languages this way) | The quote check runs on the original page text. The claim is labelled "machine-translated" and gets lower confidence. |
| A category has no verified source | Labelled "limited coverage". |
| Free-tier limits are reached | A per-run call cap and caching. Limits are verified before Milestone 3. |
| A secret leaks | Keys live in `.env`, which is git-ignored. A scan runs in CI. |
| A code change breaks something | Automated tests run on every push through GitHub Actions. |
| The scoring formula is wrong | Versioned, checked against the outcome log, and changed only with human approval. |

## Input: watchlist.yaml
The user lists what they buy or ship. For each item:
- country
- tier (direct or sub-supplier)
- volume_share
- stock_cover_days
- alternative_sources
- direction (inbound for what they buy, outbound for what they ship)
- ports_or_routes (the ports, routes or chokepoints the item passes through)

## Data sources
- GDELT news search
- News RSS feeds
- Hazard feeds (weather, earthquakes)
- All behind adapters, so a source can be swapped without touching the agents.
- This list is a starting point. The source audit (Milestone 2) decides the final sources per category.
- Not yet verified: GDELT's rate limits, how far back it searches, and its terms of use. We check these before relying on it.

## Scoring (plain code)
1. Find the watchlist items linked to the event (plus related exposure: same port, route or region).
2. Look up the typical disruption length for this event type, as a range.
3. Compare that with the item's stock cover days.
4. Weigh by volume share and alternative sources.
5. Combine repeated small events on the same item or route.
6. Produce a risk level (low, medium, high, critical).
7. Attach a confidence level, based on source tiers and how many independent sources agree.

This is a simple rule inspired by the "time-to-survive" idea. It is not the published Simchi-Levi model.

## Answer shape
run_id, category, type, risk_level, confidence, time_horizon, affected_items, related_exposure, expected_duration, summary, reasons, knock_on_effects, mitigation_options (action, who acts, time to act, trade-off), evidence (source, tier, publish date, event date, supporting quote), search_coverage (what was checked, window, blind spots), gaps

## Tech
Python, FastAPI, a swappable LLM wrapper (free hosted API), Docker image built by GitHub Actions. It must run on a 4 GB laptop, so no local models.

## Data handling
Follows Principle 8. API keys live only in `.env`. During development we use only sample watchlists, because free-tier LLM services may use what we send them.

## Evaluation
20 to 30 test questions with known good answers, plus the automated checks in the table above. Results are tracked in the repo. An outcome log records what happened after each High or Critical warning (Principle 10).

## What success looks like
Measured by checks, not by feelings. We do not set accuracy targets until we have a first baseline, because a number picked now would be invented.
- Every claim in every answer has a verified quote or record (Principle 1).
- No answer says "no risk" (Principle 2).
- Replaying a saved run gives the same score (Principle 7).
- Every category either has a verified source or carries the "limited coverage" label.
- It runs on a 4 GB laptop with free services only.
- Evaluation results, including failures, are published in the repo.
- Accuracy targets are written down after the first evaluation run, before we judge later runs.

## Assumptions and open questions
- We have no real users yet. All testing uses sample watchlists and past events.
- Not verified: GDELT limits, free AI-service limits, and the Tier 1 source for each category.
- The duration lookup table does not exist yet. Building it from documented events is part of the work.
- The evaluation questions need known good answers. These come from past events with sources, not from our opinion.
- The taxonomy is a draft until the headline test and the expert review are done.

## Milestones
Each milestone is finished only when its "done when" test passes.
0. Repo and scope (this file). Done when it is committed and pushed.
1. Ten example questions. Done when each one names the category, the expected evidence and what a good answer contains.
2. Source audit (one verified Tier 1 source per category), then the GDELT search tool. Done when each source's terms, limits and format are written down, and the tool returns results with URL, date and tier.
3. One agent working end to end. Done when one question gives a full answer in the answer shape, with every quote verified.
4. Four agents and coordinator. Done when the evaluation shows them at least as good as the single pipeline.
5. FastAPI service. Done when a request returns a valid answer or a clear error.
6. Evaluation. Done when the 20 to 30 questions and all automated checks run in one command.
7. Docker and GitHub Actions. Done when a push runs the tests and builds the image.
8. README and architecture diagram. Done when a stranger can run the project from the README.

## Out of scope
Real-time alerts, a user interface beyond the API, paid data sources, predicting exact dates or prices, real company data, taking actions for the user (placing orders, changing routes), connecting to a company's internal systems (ERP), legal or customs advice, and anything that claims to guarantee an outcome.