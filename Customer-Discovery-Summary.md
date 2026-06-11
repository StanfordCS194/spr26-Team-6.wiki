<html><head></head><body><h1>Customer Discovery Summary</h1>
<p><em>Last updated: 2026-06-10</em></p>
<p>This page is our team's synopsis for the Customer Discovery Summary assignment. It captures who our desperate user is, how we built expertise on them, who we talked to, what prototypes we tested, the data we collected, and the resulting PRD updates.</p>
<hr>
<h2>1. Target Audience Rationale — Who Is the Desperate User?</h2>
<p>We determined our target audience by first determining the broader population that this idea could serve. Our original idea included all government contracting agencies across the United States and all industries. However, upon conducting more research into the types of Requests for Proposals (RFPs) and contracts available on SAM.gov or Cal eProcure, we realized that our scope was far too broad for a 10-week project. After speaking with Jen about rescoping, we conducted a landscape assessment into which regions and industries were the best target audience. We found that the top two states receiving federal dollars were Virginia and California, with California receiving major aerospace, defense, and technology contracts. Additionally, California is the most frequently cited state for RFPs in the United States. With regards to industries, the top two most frequently cited RFP categories are construction and IT/tech/telecommunications. Therefore, some combination of these two states and industries made the most sense for our target audience.</p>
<p>We landed upon our final combination of <strong>California IT, technology, and telecommunications</strong> for several reasons. First, our team's location in California means that we are able to reach and understand Californian customers easier than Virginia contractors. Our regional location allows us to hone in on the specific needs of California contractors, turning them into our desperate users. Additionally, our team has more background knowledge in IT, technology, and telecommunications, allowing us to establish more credibility by serving this industry. As our customers would trust our backgrounds more, we would be able to establish stronger relationships with our customers more quickly. Thus, the California IT, technology, and telecommunications space would serve as the best foothold for building this project, with the opportunity to expand into other industries or states should our initial product go well. Finally, we were also incentivized to choose IT, technology, and telecommunications as our industry area as we were not aware of any other team who has previously chosen this subcategory. We know that a team chose to focus specifically on construction last quarter. In the spirit of building something which addresses a pain point for an underserved group of people, we believe that choosing a different area of industry would be more beneficial for the contractors we aim to help.</p>
<p>Our interviews further sharpened this framing. Our conversation with <strong>Lauren from Kiefer Consulting</strong>, a firm with well-established state and local agency relationships, helped confirm that large, mature, established contractors are not our desperate user. Lauren noted that smaller to medium sized firms without institutional procurement knowledge are the ones who struggle most with RFP evaluation, describing the process as "overwhelming" for those who don't already know how government procurement works.</p>
<p>Our second practitioner interview, with <strong>Shobha at Anvaya Solutions</strong> — a firm that has done cybersecurity work for Caltrans, the Franchise Tax Board, CA DOJ, and other state agencies for nearly 20 years — reinforced this from the opposite direction. Like Lauren, Shobha represents a mature, experienced contractor rather than our desperate user. But her interview was valuable for two reasons. First, it gave us ground-truth on the actual end-to-end evaluation workflow inside an established shop. Second, the frictions she still deals with after 20 years — RFP opportunities scattered across many different portals, no visibility into whether an incumbent already exists, and critical details missing from the posting itself — are exactly the frictions that overwhelm a smaller firm without a dedicated bid team. In other words, both expert interviews triangulate to the same conclusion: a 20-year incumbent like Anvaya has built the internal muscle to absorb these pain points, while our <strong>desperate user — the small-to-mid CA IT/tech/telecom contractor without a dedicated business development or proposal-writing team — has not</strong>, and that gap is where GovBid creates value.</p>
<hr>
<h2>2. Becoming Experts on the Target Audience</h2>
<p>We became more of an expert on this target audience by combining (a) hands-on exploration of the public RFP marketplaces our users live in every day, (b) a quantitative landscape assessment of where federal contracting dollars and RFP volume actually concentrate, and (c) targeted conversations with course staff, prior CS194W teams, and two practicing California contractors.</p>
<p><strong>Secondary sources we reviewed:</strong></p>
<ul>
<li><strong>SAM.gov</strong> — the federal government's primary contract-opportunity portal. We browsed live RFP postings to understand the format, length, and density of typical solicitations, and to characterize how postings are categorized by NAICS code, place of performance, and set-aside type.</li>
<li><strong>Cal eProcure</strong> — California's state-level procurement portal. We examined CA-specific RFP listings to understand how state and local opportunities differ from federal ones (shorter cycle times, different compliance language, different competitive set).</li>
<li><strong>Federal-spending-by-state data</strong> and <strong>RFP-frequency-by-category data</strong> — public datasets (federal spending is reported through USAspending.gov; RFP-category frequency from public procurement reporting) that surfaced the two facts we leaned on most heavily: that <strong>Virginia and California are the top two states for federal contract dollars</strong>, and that <strong>construction and IT/technology/telecommunications are the top two RFP categories nationwide</strong>. <em>(Open item: drop in exact citations/links for the two datasets so the page is self-sourcing.)</em></li>
</ul>
<p><strong>Specific landscape findings that shaped our scoping:</strong></p>
<ul>
<li>California consistently ranks as the <strong>most frequently cited state for RFPs</strong> in the United States, and receives a disproportionate share of aerospace, defense, and technology contract dollars. This made CA the highest-volume hunting ground available to a CA-based team.</li>
<li>The two largest RFP categories nationwide are <strong>construction</strong> and <strong>IT/tech/telecommunications</strong>. Combining this with the state-level concentration above gave us a 2x2 matrix (CA vs. VA × construction vs. IT/tech/telecom) from which to pick.</li>
<li>Construction was already being explored by a prior CS194W team last quarter, which removed it from contention and left <strong>CA × IT/tech/telecom</strong> as the highest-value underserved cell of that matrix.</li>
<li>We further <strong>operationalized "IT/tech/telecom"</strong> into the concrete sub-domains we expect contractors to actually search by: <strong>Data Center, Cloud Computing, Software Development, Cybersecurity, AI, IT Infrastructure Modernization</strong>. These are the seed keywords driving our prototype's match logic and our interview keyword-elicitation question.</li>
</ul>
<p><strong>Practitioner expertise gained from the interviews:</strong></p>
<p>The two contractor interviews materially changed our mental model of <em>where</em> RFPs are discovered and <em>what</em> makes evaluation hard:</p>
<ul>
<li><strong>Discovery is far more fragmented than Cal eProcure + SAM.gov.</strong> Anvaya finds opportunities across a wide set of channels — <strong>CMAS (California Multiple Award Schedules), RMSA, supply.io, Authorium, Public Purchase</strong>, and <strong>direct department postings</strong> — not just the two portals we built around. Shobha was explicit that RFPs are published across many sites (some behind paid APIs, some free), and that a tool covering only Cal eProcure and SAM.gov would miss a large share of relevant opportunities. This is the single biggest scope correction to come out of customer discovery.</li>
<li><strong>Incumbency is a hidden, decisive variable.</strong> Most agencies favor an existing incumbent, and contractors usually can't tell from the posting whether one exists. Knowing this up front would change a lot of bid/no-bid decisions — and contractors currently have no good way to get that signal.</li>
<li><strong>Critical information is missing from the posting and only resolved in Q&amp;A.</strong> Agencies sometimes don't fully know their own scope, the RFP doesn't match its own Q&amp;A, and gaps get filled only through the official question-and-answer process. Both Lauren (details buried in attachments and addenda) and Shobha (gaps resolved in Q&amp;A) independently pointed at this.</li>
<li><strong>Evaluation is a team decision built around fit and win-probability.</strong> At Anvaya, one person is responsible for surfacing and presenting all RFPs, and the team decides together. The first questions are always: do we fit the required experience/ability, and do we meet <em>all</em> the requirements (e.g., 5 years of experience, specific certifications, 24/7 support)? Smaller contracts are still worth pursuing when the firm has a real chance of winning.</li>
</ul>
<p><strong>Conversations with domain experts and advisors:</strong></p>
<ul>
<li><strong>Jen</strong> (course staff) — we walked Jen through our original "all government contracting, all industries" framing and used her feedback to <strong>rescope</strong> to a region-and-industry slice we could realistically serve in 10 weeks. This conversation is the direct cause of the CA × IT/tech/telecom narrowing.</li>
<li><strong>Prior CS194W teams</strong> — we cross-checked which slices of the gov-contracting space had already been worked on. Knowing previous teams had focused on construction was a deciding factor in choosing IT/tech/telecom.</li>
<li><strong>Lauren, Senior Project Manager at Kiefer Consulting (April 23, 2026)</strong> — confirmed that important RFP details are frequently buried in attachments, addenda, and compliance forms rather than up-front in the main document, and that evaluating an unfamiliar opportunity can take a couple of hours before a team even decides whether to pursue it.</li>
<li><strong>Shobha, Anvaya Solutions (April 25, 2026)</strong> — gave us the discovery-channel landscape, the incumbency dynamic, the team-based evaluation workflow, and the strongest signal that our ingestion scope is too narrow.</li>
</ul>
<p><strong>Key insights and how they changed our assumptions:</strong></p>

Before | After
-- | --
"Government contracting" is one homogeneous market we can build a single product for. | The market is sharply segmented by state (different portals, different procurement laws) and by industry NAICS (radically different language, compliance, and competitive sets) — picking one cell is a prerequisite to a useful product.
Cal eProcure and SAM.gov are the two sources contractors use to find RFPs. | Contractors pull from many channels (CMAS, RMSA, supply.io, Authorium, Public Purchase, direct department postings, paid + free APIs). Covering only Cal eProcure and SAM.gov would miss a large share of real opportunities — multi-source ingestion is now a core requirement.
Bid/no-bid is mostly about whether the work matches the contractor's domain. | Bid/no-bid also turns on incumbency (most agencies favor an incumbent, and contractors can't see this today) and on hard requirement gates (certifications, years of experience, 24/7 support, remote vs. onsite).
Our target user is a generic "small business owner who wants government work." | Our desperate user is much narrower: a CA-based small-to-mid IT/tech/telecom contractor without a dedicated bid-writing team, who is losing hours triaging postings spread across many portals that often turn out to be poor fits or incumbent-locked.
Picking the largest industry by RFP volume (construction) is the obvious move. | Choosing the underserved slice — IT/tech/telecom, where no prior team has built — is more aligned with the assignment's "address a pain point for an underserved group" principle and plays to our team's technical credibility with that audience.


<p><em>(Reply-rate and stage-by-stage conversion percentages will be filled from the outreach tracker.)</em></p>
<hr>
<h2>6. PRD Updates from Customer Discovery</h2>
<p>With two practitioner interviews complete (Lauren, Shobha) plus secondary research and course-staff input, we have enough cross-source signal to update the PRD. The changes below are ordered roughly by priority; items confirmed by both interviews are weighted highest.</p>
<p><strong>P0 — Coverage and data model</strong></p>
<ol>
<li><strong>Multi-source RFP ingestion.</strong> Expand ingestion well beyond Cal eProcure and SAM.gov to include the channels contractors actually use: CMAS, RMSA, supply.io, Authorium, Public Purchase, and direct department postings (some via paid APIs, some free). This was the strongest correction from customer discovery — a two-source tool misses a large share of relevant opportunities. <em>(Shobha)</em></li>
<li><strong>Graceful handling of missing fields.</strong> Contract value (and other fields) are not always present in a posting. Model them as nullable and display "not specified" rather than defaulting to 0, which would corrupt matching and sorting. <em>(Shobha)</em></li>
</ol>
<p><strong>P1 — Matching and evaluation</strong></p>
<ol start="3">
<li><strong>Explainable compatibility score.</strong> Surface <em>why</em> a contract matched — positive fit signals and disqualification risks shown separately — rather than a single opaque number. <em>(Lauren + Shobha)</em></li>
<li><strong>User-defined matching parameters.</strong> Let users define and weight their own match parameters instead of only consuming a fixed recommendation set. <em>(Shobha)</em></li>
<li><strong>Incumbency signal.</strong> Where derivable, flag whether an opportunity likely has an incumbent — a decisive bid/no-bid input that contractors have no visibility into today. <em>(Shobha)</em></li>
<li><strong>Certification matching.</strong> Match required certifications against what the firm holds, and flag gaps (hire vs. internal staff). <em>(Shobha)</em></li>
<li><strong>Granular past-project matching.</strong> Match against specific past projects, not just broad categories. <em>(Shobha)</em></li>
<li><strong>Code- and requirement-based filters.</strong> Add NAICS/UNSPSC code filtering, plus remote vs. onsite and certification filters — the primitives experienced contractors actually narrow by. <em>(Shobha)</em></li>
</ol>
<p><strong>P1 — Summaries, proposals, and pipeline</strong></p>
<ol start="9">
<li><strong>Summaries with citations.</strong> Include page references and source citations inside generated summaries so they're trustworthy for compliance review. <em>(Lauren)</em></li>
<li><strong>Agency Q&amp;A surface.</strong> Surface the official Q&amp;A (where missing details get resolved), and consider letting users draft/track questions to the agency. <em>(Shobha)</em></li>
<li><strong>Deprioritize automated proposal generation for MVP.</strong> It's seen as too generic to be useful without heavy editing; if it stays in scope, add competitor analysis to the draft. <em>(Lauren + Shobha)</em></li>
<li><strong>Pipeline status tracking.</strong> Add status management (reviewing / pursuing / passed / submitted / awaiting partner input) with multi-user visibility. <em>(Lauren)</em></li>
</ol>
<p><strong>P2 — Trust, security, and pricing</strong></p>
<ol start="13">
<li><strong>Data storage and access controls.</strong> Provide clear answers on storage and access before firms will upload internal data; start with sanitized capability profiles before requesting full proposal uploads. <em>(Lauren)</em></li>
<li><strong>Pricing model for small/mid firms.</strong> Adoption depends on cost — the pricing tier has to make sense for the small-to-mid CA IT/tech/telecom contractor who is our desperate user. <em>(Shobha)</em></li>
</ol>
<p>We'll administer the 0–100 factor-ranking and "would pay" instruments explicitly in upcoming interviews so we have an aggregable quantitative dataset to sit alongside these qualitative updates, and fold any further interviews into a follow-up revision.</p></body></html># Customer Discovery Summary

_Last updated: 2026-04-25_

This page is our team's synopsis for the Customer Discovery Summary assignment. It captures who our desperate user is, how we built expertise on them, who we talked to, what prototypes we tested, the data we collected, and the resulting PRD updates.

---

## 1. Target Audience Rationale — Who Is the Desperate User?

We determined our target audience by first determining the broader population that this idea could serve. Our original idea included all government contracting agencies across the United States and all industries. However, upon conducting more research into the types of Requests for Proposals (RFPs) and contracts available on SAM.gov or Cal eProcure, we realized that our scope was far too broad for a 10-week project. After speaking with Jen about rescoping, we conducted a landscape assessment into which regions and industries were the best target audience. We found that the top two states receiving federal dollars were Virginia and California, with California receiving major aerospace, defense, and technology contracts. Additionally, California is the most frequently cited state for RFPs in the United States. With regards to industries, the top two most frequently cited RFP categories are construction and IT/tech/telecommunications. Therefore, some combination of these two states and industries made the most sense for our target audience.

We landed upon our final combination of **California IT, technology, and telecommunications** for several reasons. First, our team's location in California means that we are able to reach and understand Californian customers easier than Virginia contractors. Our regional location allows us to hone in on the specific needs of California contractors, turning them into our desperate users. Additionally, our team has more background knowledge in IT, technology, and telecommunications, allowing us to establish more credibility by serving this industry. As our customers would trust our backgrounds more, we would be able to establish stronger relationships with our customers more quickly. Thus, the California IT, technology, and telecommunications space would serve as the best foothold for building this project, with the opportunity to expand into other industries or states should our initial product go well. Finally, we were also incentivized to choose IT, technology, and telecommunications as our industry area as we were not aware of any other team who has previously chosen this subcategory. We know that a team chose to focus specifically on construction last quarter. In the spirit of building something which addresses a pain point for an underserved group of people, we believe that choosing a different area of industry would be more beneficial for the contractors we aim to help.

Our interviews further sharpened this framing. Our conversation with **Lauren from Kiefer Consulting**, a firm with well-established state and local agency relationships, helped confirm that large, mature, established contractors are not our desperate user. Lauren noted that smaller to medium sized firms without institutional procurement knowledge are the ones who struggle most with RFP evaluation, describing the process as "overwhelming" for those who don't already know how government procurement works.

Our second practitioner interview, with **Shobha at Anvaya Solutions** — a firm that has done cybersecurity work for Caltrans, the Franchise Tax Board, CA DOJ, and other state agencies for nearly 20 years — reinforced this from the opposite direction. Like Lauren, Shobha represents a mature, experienced contractor rather than our desperate user. But her interview was valuable for two reasons. First, it gave us ground-truth on the actual end-to-end evaluation workflow inside an established shop. Second, the frictions she still deals with after 20 years — RFP opportunities scattered across many different portals, no visibility into whether an incumbent already exists, and critical details missing from the posting itself — are exactly the frictions that overwhelm a smaller firm without a dedicated bid team. In other words, both expert interviews triangulate to the same conclusion: a 20-year incumbent like Anvaya has built the internal muscle to absorb these pain points, while our **desperate user — the small-to-mid CA IT/tech/telecom contractor without a dedicated business development or proposal-writing team — has not**, and that gap is where GovBid creates value.

---

## 2. Becoming Experts on the Target Audience

We became more of an expert on this target audience by combining (a) hands-on exploration of the public RFP marketplaces our users live in every day, (b) a quantitative landscape assessment of where federal contracting dollars and RFP volume actually concentrate, and (c) targeted conversations with course staff, prior CS194W teams, and two practicing California contractors.

**Secondary sources we reviewed:**

- **SAM.gov** — the federal government's primary contract-opportunity portal. We browsed live RFP postings to understand the format, length, and density of typical solicitations, and to characterize how postings are categorized by NAICS code, place of performance, and set-aside type.
- **Cal eProcure** — California's state-level procurement portal. We examined CA-specific RFP listings to understand how state and local opportunities differ from federal ones (shorter cycle times, different compliance language, different competitive set).
- **Federal-spending-by-state data** and **RFP-frequency-by-category data** — public datasets (federal spending is reported through USAspending.gov; RFP-category frequency from public procurement reporting) that surfaced the two facts we leaned on most heavily: that **Virginia and California are the top two states for federal contract dollars**, and that **construction and IT/technology/telecommunications are the top two RFP categories nationwide**. _(Open item: drop in exact citations/links for the two datasets so the page is self-sourcing.)_

**Specific landscape findings that shaped our scoping:**

- California consistently ranks as the **most frequently cited state for RFPs** in the United States, and receives a disproportionate share of aerospace, defense, and technology contract dollars. This made CA the highest-volume hunting ground available to a CA-based team.
- The two largest RFP categories nationwide are **construction** and **IT/tech/telecommunications**. Combining this with the state-level concentration above gave us a 2x2 matrix (CA vs. VA × construction vs. IT/tech/telecom) from which to pick.
- Construction was already being explored by a prior CS194W team last quarter, which removed it from contention and left **CA × IT/tech/telecom** as the highest-value underserved cell of that matrix.
- We further **operationalized "IT/tech/telecom"** into the concrete sub-domains we expect contractors to actually search by: **Data Center, Cloud Computing, Software Development, Cybersecurity, AI, IT Infrastructure Modernization**. These are the seed keywords driving our prototype's match logic and our interview keyword-elicitation question.

**Practitioner expertise gained from the interviews:**

The two contractor interviews materially changed our mental model of *where* RFPs are discovered and *what* makes evaluation hard:

- **Discovery is far more fragmented than Cal eProcure + SAM.gov.** Anvaya finds opportunities across a wide set of channels — **CMAS (California Multiple Award Schedules), RMSA, supply.io, Authorium, Public Purchase**, and **direct department postings** — not just the two portals we built around. Shobha was explicit that RFPs are published across many sites (some behind paid APIs, some free), and that a tool covering only Cal eProcure and SAM.gov would miss a large share of relevant opportunities. This is the single biggest scope correction to come out of customer discovery.
- **Incumbency is a hidden, decisive variable.** Most agencies favor an existing incumbent, and contractors usually can't tell from the posting whether one exists. Knowing this up front would change a lot of bid/no-bid decisions — and contractors currently have no good way to get that signal.
- **Critical information is missing from the posting and only resolved in Q&A.** Agencies sometimes don't fully know their own scope, the RFP doesn't match its own Q&A, and gaps get filled only through the official question-and-answer process. Both Lauren (details buried in attachments and addenda) and Shobha (gaps resolved in Q&A) independently pointed at this.
- **Evaluation is a team decision built around fit and win-probability.** At Anvaya, one person is responsible for surfacing and presenting all RFPs, and the team decides together. The first questions are always: do we fit the required experience/ability, and do we meet *all* the requirements (e.g., 5 years of experience, specific certifications, 24/7 support)? Smaller contracts are still worth pursuing when the firm has a real chance of winning.

**Conversations with domain experts and advisors:**

- **Jen** (course staff) — we walked Jen through our original "all government contracting, all industries" framing and used her feedback to **rescope** to a region-and-industry slice we could realistically serve in 10 weeks. This conversation is the direct cause of the CA × IT/tech/telecom narrowing.
- **Prior CS194W teams** — we cross-checked which slices of the gov-contracting space had already been worked on. Knowing previous teams had focused on construction was a deciding factor in choosing IT/tech/telecom.
- **Lauren, Senior Project Manager at Kiefer Consulting (April 23, 2026)** — confirmed that important RFP details are frequently buried in attachments, addenda, and compliance forms rather than up-front in the main document, and that evaluating an unfamiliar opportunity can take a couple of hours before a team even decides whether to pursue it.
- **Shobha, Anvaya Solutions (April 25, 2026)** — gave us the discovery-channel landscape, the incumbency dynamic, the team-based evaluation workflow, and the strongest signal that our ingestion scope is too narrow.

**Key insights and how they changed our assumptions:**

| Before | After |
|---|---|
| "Government contracting" is one homogeneous market we can build a single product for. | The market is sharply segmented by **state** (different portals, different procurement laws) and by **industry NAICS** (radically different language, compliance, and competitive sets) — picking one cell is a prerequisite to a useful product. |
| Cal eProcure and SAM.gov are the two sources contractors use to find RFPs. | Contractors pull from **many** channels (CMAS, RMSA, supply.io, Authorium, Public Purchase, direct department postings, paid + free APIs). Covering only Cal eProcure and SAM.gov would miss a large share of real opportunities — multi-source ingestion is now a core requirement. |
| Bid/no-bid is mostly about whether the work matches the contractor's domain. | Bid/no-bid also turns on **incumbency** (most agencies favor an incumbent, and contractors can't see this today) and on **hard requirement gates** (certifications, years of experience, 24/7 support, remote vs. onsite). |
| Our target user is a generic "small business owner who wants government work." | Our **desperate user** is much narrower: a **CA-based small-to-mid IT/tech/telecom contractor** without a dedicated bid-writing team, who is losing hours triaging postings spread across many portals that often turn out to be poor fits or incumbent-locked. |
| Picking the largest industry by RFP volume (construction) is the obvious move. | Choosing the **underserved** slice — IT/tech/telecom, where no prior team has built — is more aligned with the assignment's "address a pain point for an underserved group" principle and plays to our team's technical credibility with that audience. |

---

## 3. Real-Time Interactions with the Target Audience

As of April 25, we have completed interviews with two members of the target audience.

- On **Thursday, April 23**, we interviewed **Lauren Smalley** of **Kiefer Consulting**, a Senior Project Manager with 12 years of experience.
- On **Friday, April 25**, we interviewed **Shobha** at **Anvaya Solutions**, a firm with ~20 years of cybersecurity contracting experience across Caltrans, the Franchise Tax Board, CA DOJ, and other state agencies.

We also sent emails to **32 different companies** — full outreach tracker **[[here](https://docs.google.com/spreadsheets/d/1Jj0yOaa6jxJrSd4sOAHvrZMFav3zCrqCoXEyUnwnI4o/edit?usp=sharing)](https://docs.google.com/spreadsheets/d/1Jj0yOaa6jxJrSd4sOAHvrZMFav3zCrqCoXEyUnwnI4o/edit?usp=sharing)**. We plan to continue sending emails and scheduling interviews through next week as additional responses come in.

**Running interaction count (as of 2026-04-25):**

| Metric | Count |
|---|---|
| Outreach emails sent | 32 |
| Interviews scheduled | 2 |
| Interviews completed | 2 |
| Interviews this coming week (planned) | Follow-ups with respondents from the 32-company outreach |

---

## 4. Prototypes and Measuring Response

### What we put in front of users

We shared a front-end prototype with the target audience with partial functionality. This prototype displays what the client dashboard would look like:

- The dashboard shows examples of RFP matches. When a **"Recommended RFP"** card is selected from the right-hand menu, a detail window appears with more information about the RFP. This detail window includes buttons for **generating a summary**, **generating a proposal template**, and **saving the RFP** to the user profile.
- The prototype also includes a **profile** button, which allows users to see their saved RFPs. The profile window also allows for ingestion of client capability data, which will eventually feed our matching algorithm to generate client–RFP compatibility scores. Though our databases are not yet fully wired in, this data ingestion will eventually feed the client database and allow us to persist user data.

**Prototype Link:** **[[mock](https://spr26-team-6-mock.vercel.app/)](https://spr26-team-6-mock.vercel.app/)**

We also shared our proposed technical architecture with our clients, showing how each component would feed into the front-end prototype and what they could expect out of the functionality.
**Technical Summary Link:** **[[Document](https://docs.google.com/document/d/1V5Vs0wRscXEMJV1E5elJMjeA0yhDqNzVu3URiEINa-k/edit?tab=t.0)](https://docs.google.com/document/d/1V5Vs0wRscXEMJV1E5elJMjeA0yhDqNzVu3URiEINa-k/edit?tab=t.0)**

### Hypotheses we are testing

Our interviews and prototype walkthroughs are structured around four hypotheses about how CA IT/tech/telecom contractors discover and respond to RFPs. Each hypothesis maps to specific elicitation questions and to specific surfaces of the prototype, so a single interview can return signal on multiple hypotheses.

| ID | Hypothesis | What we test it against | What disconfirms it |
|---|---|---|---|
| **H1** | State and local CA contractors will benefit from a dashboard that **narrows the universe of RFPs** down to ones relevant to their area of work and past expertise. | The "Recommended RFP" dashboard view on the [[prototype](https://spr26-team-6-mock.vercel.app/)](https://spr26-team-6-mock.vercel.app/). | Interviewees say they prefer a raw firehose / are already happy with their current filtering; or they ignore the recommendations and re-search from scratch. |
| **H2** | Contractors will **search by domain keywords** (Data Center, Cloud Computing, Software Development, Cybersecurity, AI, IT Infrastructure Modernization) **plus structured filters** (RFP deadline, timeline, cost, grant amount, government agency). | Keyword-elicitation question ("what terms do you actually use today?") + filter affordances on the dashboard. | Interviewees rely on entirely different vocabulary than our seed list, or filter primarily by something we don't surface (e.g., set-aside type, NAICS/UNSPSC code, remote vs. onsite). |
| **H3** | Contractors will **trust a "Compatibility Score"** based on similarity between project specifications and their own previous work and stated goals. | Direct question on the score's perceived trustworthiness + a forced-ranking task on the 8 factors below. | Interviewees say they would not act on the score, or rank semantic-similarity factors well below structured factors (suggesting an opaque score is less useful than transparent filters). |
| **H4** | Contractors will use a **generated summary and rough proposal draft** based on the hundreds of pages of RFP documentation, and prefer the **short summary on the dashboard with click-through** to deeper summary + proposal generation (preserving dashboard cleanliness). | "Generate Summary" and "Generate Proposal Template" buttons on the RFP detail view. | Interviewees prefer the long summary up-front, prefer no summary at all (don't trust LLM output for compliance), or want the proposal draft surfaced before the summary. |

The 8-factor ranking instrument used to test **H3** asks each interviewee to rank — or assign an importance score out of 100 to — the following compatibility-score inputs:

1. Project category (e.g., data centers, cloud computing, cybersecurity)
2. Government Agency match
3. Government Level match (State / Local / Federal, with a CA focus)
4. Timeline match
5. Project Grant Amount and overall pay
6. Project distance from client headquarters
7. Project Description semantic similarity to **client stated goals**
8. Project Description semantic similarity to **client past projects**

The full source instrument lives in our **[[Hypothesis Document](https://docs.google.com/document/d/1gPhUZhes5RaExsT8kO_iatGe0guwdGa-rwMv7tH2UgE/edit?tab=t.o43spoo4eb3u)](https://docs.google.com/document/d/1gPhUZhes5RaExsT8kO_iatGe0guwdGa-rwMv7tH2UgE/edit?tab=t.o43spoo4eb3u)**.

### What the interviews told us about each hypothesis

- **H1 (narrow the universe / matching):** Supported. Shobha explicitly liked the matching concept, and Anvaya's workflow — one person surfacing opportunities for a team to evaluate — is exactly the triage step a narrowing dashboard would speed up. **Refinement:** she wants to **enter her own parameters** and have the system match against those, not just consume a fixed recommendation set.
- **H2 (keywords + filters):** Partially disconfirmed in its original form. Shobha filters primarily by **codes** (NAICS/UNSPSC), and wants additional structured filters we hadn't surfaced — **remote vs. onsite** and **required certifications**. Our seed keyword list (Data Center / Cloud / Software Dev / Cybersecurity / AI / IT Infra) is useful but is not how an experienced contractor actually narrows; codes and hard-requirement filters matter more.
- **H3 (compatibility score):** Supported with conditions. She likes matching but wants the score to be driven by **custom, user-defined parameters** and to reflect **finer-grained past-project history** (specific projects, not just broad categories) and certifications held vs. required. This echoes Lauren's point that a score is not trusted without an explanation of how it was derived.
- **H4 (summary / proposal):** Mixed. Shobha did not put strong weight on summary trust in this session, but flagged that any **proposal draft should include competitor analysis**, and Lauren previously found the proposal generation too generic to be useful without heavy editing. Direction: keep the short summary + click-through, deprioritize automated proposal generation for MVP.

### How we measured response

- **Methodology — structured hypothesis-driven interview** combining (a) open-ended elicitation tied to H1–H4, (b) a **keyword/channel-elicitation task** ("what do you use today to find RFPs?"), and (c) an active prototype walkthrough with verbal reaction capture. The 0–100 forced-ranking task on the 8 compatibility-score factors is part of the instrument but was not completed numerically in either of the two interviews to date (see Section 5).
- **Active prototype walkthrough** of the [[hosted mock](https://spr26-team-6-mock.vercel.app/)](https://spr26-team-6-mock.vercel.app/) — interviewees navigate the dashboard, open an RFP detail view, and react to "Generate Summary" / "Generate Proposal Template" / "Save RFP" affordances while we capture verbal reactions and observed friction points. We let the customer look through the dashboard with no input from us for ~60 seconds, then walked through specific features from our hypothesis document.
- **[Open item — Passive instrumentation]** click tracking, time-per-screen, scroll depth, drop-off on the compatibility-score card, and click-through rate on "Generate Summary" vs. "Generate Proposal Template" are not yet wired up. The Next.js dashboard (`web/` on `main`) has ready-to-instrument controls — sidebar RFP card select, header search, detail tab switch (Overview vs. AI analysis), Save to profile, Generate summary, Draft proposal (toast stubs), profile drawer open/close, and opening a saved RFP from the profile list — that we'll wire to analytics once tooling is chosen.

### Data we collected beyond subjective observations

- **Discovery-channel lists per interviewee** — Anvaya named CMAS, RMSA, supply.io, Authorium, Public Purchase, and direct department postings, which directly expands our ingestion scope beyond Cal eProcure + SAM.gov.
- **Filter-vocabulary signal** — codes (NAICS/UNSPSC), remote vs. onsite, and certifications surfaced as the real filtering primitives, versus our seed keyword list.
- **Feature-level value reactions** — tracked hypothesis-by-hypothesis across both interviews (where interviewees pushed back, asked clarifying questions, or showed unprompted enthusiasm). This surfaced new requirements we hadn't scoped: source citations in summaries, explainability behind compatibility scores, pipeline status tracking, incumbency visibility, and multi-source ingestion.
- **[Open item]** The 0–100 importance scores for the 8 compatibility factors and a 1–5 "would pay for this" Likert were not captured numerically in either session — we'll administer these explicitly in upcoming interviews so we have an aggregable quantitative output.

---

## 5. Data Collected — Tabular Display

| Date | Interviewee | Hypotheses Tested | Quantitative Signals | Qualitative Observations | Implications for PRD |
|---|---|---|---|---|---|
| 2026-04-23 | **Lauren Smalley**, Kiefer Consulting — Senior Project Manager (Zoom) | H1, H2, H3, H4 | 8-factor importance scores: not captured numerically. Keyword list: not captured. | • Key RFP details are frequently buried in attachments and addenda, not the main document • A compatibility score alone is not trusted without explanation of how it was derived • Generate Summary was the most immediately valuable feature • Proposal generation seen as too generic to be useful without heavy editing • Smaller firms without established relationships face significantly higher friction • Saving opportunities is only useful with status tracking and multi-user visibility • Uploading internal data requires clear storage/access-control answers first | • Add source citations and page references inside generated summaries • Add explainability layer to the compatibility score — surface positive fit signals and disqualification risks separately • Deprioritize proposal generation for MVP • Add pipeline status management (reviewing / pursuing / passed / submitted / awaiting partner input) • Start ingestion with sanitized capability profiles before full proposal uploads • Primary buyer is leadership / BD lead; security and data handling are prerequisites for buy-in |
| 2026-04-25 | **Shobha**, Anvaya Solutions — ~20 yrs state cybersecurity contracting (Zoom) | H1, H2, H3, H4 | 8-factor importance scores: not captured numerically. Discovery channels named: CMAS, RMSA, supply.io, Authorium, Public Purchase, direct department postings. | • RFPs are spread across many portals beyond Cal eProcure + SAM.gov (paid and free APIs) — covering only two sources misses real opportunities • Contract value is not always listed and must be handled as missing, not 0 • Incumbency is a hidden, decisive factor — most agencies favor an incumbent and contractors can't see this today • Critical info is often missing from the posting and only resolved through agency Q&A • Evaluation is a team decision; first gates are fit/ability and meeting *all* hard requirements (5 yrs experience, certifications, 24/7 support) • Likes the matching, but wants to enter her own parameters • Adoption depends on cost • Wants remote vs. onsite, certifications (hire vs. internal staff), and granular past-project history | • Multi-source ingestion is the top priority — expand well beyond Cal eProcure + SAM.gov • Model contract value (and other fields) as nullable; display "not specified," never 0 • Surface an incumbency signal where possible • Add an agency-Q&A surface (and consider a "submit a question" feature) • Add filters for NAICS/UNSPSC codes, remote vs. onsite, and certifications • Match required vs. held certifications and flag gaps • Support user-defined matching parameters • Match on specific past projects, not just categories • If a proposal draft stays in scope, include competitor analysis • Pricing must work for small/mid firms |

### Outreach funnel

| Stage | Count |
|---|---|
| Emails sent | 32 |
| Interviews scheduled | 2 |
| Interviews completed | 2 |
| Prototype-test completed | 2 |

_(Reply-rate and stage-by-stage conversion percentages will be filled from the outreach tracker.)_

---

## 6. PRD Updates from Customer Discovery

With two practitioner interviews complete (Lauren, Shobha) plus secondary research and course-staff input, we have enough cross-source signal to update the PRD. The changes below are ordered roughly by priority; items confirmed by both interviews are weighted highest.

**P0 — Coverage and data model**

1. **Multi-source RFP ingestion.** Expand ingestion well beyond Cal eProcure and SAM.gov to include the channels contractors actually use: CMAS, RMSA, supply.io, Authorium, Public Purchase, and direct department postings (some via paid APIs, some free). This was the strongest correction from customer discovery — a two-source tool misses a large share of relevant opportunities. *(Shobha)*
2. **Graceful handling of missing fields.** Contract value (and other fields) are not always present in a posting. Model them as nullable and display "not specified" rather than defaulting to 0, which would corrupt matching and sorting. *(Shobha)*

**P1 — Matching and evaluation**

3. **Explainable compatibility score.** Surface *why* a contract matched — positive fit signals and disqualification risks shown separately — rather than a single opaque number. *(Lauren + Shobha)*
4. **User-defined matching parameters.** Let users define and weight their own match parameters instead of only consuming a fixed recommendation set. *(Shobha)*
5. **Incumbency signal.** Where derivable, flag whether an opportunity likely has an incumbent — a decisive bid/no-bid input that contractors have no visibility into today. *(Shobha)*
6. **Certification matching.** Match required certifications against what the firm holds, and flag gaps (hire vs. internal staff). *(Shobha)*
7. **Granular past-project matching.** Match against specific past projects, not just broad categories. *(Shobha)*
8. **Code- and requirement-based filters.** Add NAICS/UNSPSC code filtering, plus remote vs. onsite and certification filters — the primitives experienced contractors actually narrow by. *(Shobha)*

**P1 — Summaries, proposals, and pipeline**

9. **Summaries with citations.** Include page references and source citations inside generated summaries so they're trustworthy for compliance review. *(Lauren)*
10. **Agency Q&A surface.** Surface the official Q&A (where missing details get resolved), and consider letting users draft/track questions to the agency. *(Shobha)*
11. **Deprioritize automated proposal generation for MVP.** It's seen as too generic to be useful without heavy editing; if it stays in scope, add competitor analysis to the draft. *(Lauren + Shobha)*
12. **Pipeline status tracking.** Add status management (reviewing / pursuing / passed / submitted / awaiting partner input) with multi-user visibility. *(Lauren)*

**P2 — Trust, security, and pricing**

13. **Data storage and access controls.** Provide clear answers on storage and access before firms will upload internal data; start with sanitized capability profiles before requesting full proposal uploads. *(Lauren)*
14. **Pricing model for small/mid firms.** Adoption depends on cost — the pricing tier has to make sense for the small-to-mid CA IT/tech/telecom contractor who is our desperate user. *(Shobha)*

We'll administer the 0–100 factor-ranking and "would pay" instruments explicitly in upcoming interviews so we have an aggregable quantitative dataset to sit alongside these qualitative updates, and fold any further interviews into a follow-up revision.