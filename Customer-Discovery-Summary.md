# Customer Discovery Summary

_Last updated: 2026-04-23_

This page is our team's synopsis for the Customer Discovery Summary assignment. It captures who our desperate user is, how we built expertise on them, who we talked to, what prototypes we tested, the data we collected, and the resulting PRD updates.

---

## 1. Target Audience Rationale — Who Is the Desperate User?

We determined our target audience by first determining the broader population that this idea could serve. Our original idea included all government contracting agencies across the United States and all industries. However, upon conducting more research into the types of Requests for Proposals (RFPs) and contracts available on SAM.gov or eCal Procure, we realized that our scope was far too broad for a 10-week project. After speaking with Jen about rescoping, we conducted a landscape assessment into which regions and industries were the best target audience. We found that the top two states receiving federal dollars were Virginia and California, with California receiving major aerospace, defense, and technology contracts. Additionally, California is the most frequently cited state for RFPs in the United States. With regards to industries, the top two most frequently cited RFP categories are construction and IT/tech/telecommunications. Therefore, some combination of these two states and industries made the most sense for our target audience.

We landed upon our final combination of **California IT, technology, and telecommunications** for several reasons. First, our team's location in California means that we are able to reach and understand Californian customers easier than Virginia contractors. Our regional location allows us to hone in on the specific needs of California contractors, turning them into our desperate users. Additionally, our team has more background knowledge in IT, technology, and telecommunications, allowing us to establish more credibility by serving this industry. As our customers would trust our backgrounds more, we would be able to establish stronger relationships with our customers more quickly. Thus, the California IT, technology, and telecommunications space would serve as the best foothold for building this project, with the opportunity to expand into other industries or states should our initial product go well. Finally, we were also incentivized to choose IT, technology, and telecommunications as our industry area as we were not aware of any other team who has previously chosen this subcategory. We know that a team chose to focus specifically on construction last quarter. In the spirit of building something which addresses a pain point for an underserved group of people, we believe that choosing a different area of industry would be more beneficial for the contractors we aim to help.

Our interviews further sharpened this framing. Our conversation with Lauren from Kiefer Consulting, a firm with well-established state and local agency relationships, helped confirm that large, mature, established contractors are not our desperate user. Lauren noted that smaller to medium sized firms without institutional procurement knowledge are the ones who struggle most with RFP evaluation, describing the process as "overwhelming" for those who don't already know how government procurement works. This validated our hypothesis that the most acute pain belongs to smaller or newer California IT/tech/telecom contractors who are trying to compete for public-sector work without a dedicated business development or proposal writing team behind them.


---

## 2. Becoming Experts on the Target Audience

We became more of an expert on this target audience by combining (a) hands-on exploration of the public RFP marketplaces our users live in every day, (b) a quantitative landscape assessment of where federal contracting dollars and RFP volume actually concentrate, and (c) targeted conversations with course staff and prior CS194W teams who had already explored adjacent slices of this problem.

**Secondary sources we reviewed:**

- **SAM.gov** — the federal government's primary contract-opportunity portal. We browsed live RFP postings to understand the format, length, and density of typical solicitations, and to characterize how postings are categorized by NAICS code, place of performance, and set-aside type.
- **Cal eProcure** — California's state-level procurement portal. We examined CA-specific RFP listings to understand how state and local opportunities differ from federal ones (shorter cycle times, different compliance language, different competitive set).
- **Federal-spending-by-state data** and **RFP-frequency-by-category data** — the public datasets that surfaced the two facts we leaned on most heavily: that **Virginia and California are the top two states for federal contract dollars**, and that **construction and IT/technology/telecommunications are the top two RFP categories nationwide**.
- _[TODO]_ Add direct links/citations for the federal-spending and RFP-category datasets we referenced (USAspending.gov? GAO? a specific industry report?), so the page is self-sourcing.

**Specific landscape findings that shaped our scoping:**

- California consistently ranks as the **most frequently cited state for RFPs** in the United States, and receives a disproportionate share of aerospace, defense, and technology contract dollars. This made CA the highest-volume hunting ground available to a CA-based team.
- The two largest RFP categories nationwide are **construction** and **IT/tech/telecommunications**. Combining this with the state-level concentration above gave us a 2x2 matrix (CA vs. VA × construction vs. IT/tech/telecom) from which to pick.
- Construction was already being explored by a prior CS194W team last quarter, which removed it from contention and left **CA × IT/tech/telecom** as the highest-value underserved cell of that matrix.
- We further **operationalized "IT/tech/telecom"** into the concrete sub-domains we expect contractors to actually search by: **Data Center, Cloud Computing, Software Development, Cybersecurity, AI, IT Infrastructure Modernization**. These are the seed keywords driving our prototype's match logic and our interview keyword-elicitation question.
- _[TODO]_ Add any additional quantitative findings as we collect them from interviews — e.g., typical RFP page count, hours/week a small CA IT shop spends scanning opportunities, current win-rate baselines.

**Conversations with domain experts and advisors:**

- **Jen** (course staff) — we walked Jen through our original "all government contracting, all industries" framing and used her feedback to **rescope** to a region-and-industry slice we could realistically serve in 10 weeks. This conversation is the direct cause of the CA × IT/tech/telecom narrowing.
- **Prior CS194W teams** — we cross-checked which slices of the gov-contracting space had already been worked on. Knowing previous teams had focused on construction was a deciding factor in choosing IT/tech/telecom (the underserved-population principle the assignment rewards).
- Lauren, Senior Project Manager at Kiefer Consulting (April 23, 2026) — our first practitioner interview gave us ground-level validation of the core pain points. Lauren confirmed that important RFP details are frequently buried in attachments, addenda, and compliance forms rather than up-front in the main document, and that evaluating an unfamiliar opportunity can take a couple of hours before a team even decides whether to pursue it. 
- _[TODO]_ Once we complete the April 23 and April 24 interviews (and any follow-ups), summarize here the **practitioner-side** expertise we gained from CA IT contractors themselves — separate from the secondary-research and course-staff conversations above.

**Key insights and how they changed our assumptions:**

| Before | After |
|---|---|
| "Government contracting" is one homogeneous market we can build a single product for. | The market is sharply segmented by **state** (different portals, different procurement laws) and by **industry NAICS** (radically different language, compliance, and competitive sets) — picking one cell is a prerequisite to a useful product. |
| Federal (SAM.gov) is the obvious starting point because it's the biggest and most visible. | CA-specific opportunities (Cal eProcure + CA-place-of-performance federal RFPs) are a higher-leverage starting point for us — same-region access to interviewees, faster feedback loops, and a competitive set that small CA IT shops actually live in. |
| Our target user is a generic "small business owner who wants government work." | Our **desperate user** is much narrower: a **CA-based small-to-mid IT/tech/telecom contractor** without a dedicated bid-writing team, who is currently losing hours per week manually triaging SAM.gov / Cal eProcure postings that turn out to be poor fits. |
| Picking the largest industry by RFP volume (construction) is the obvious move. | Choosing the **underserved** slice — IT/tech/telecom, where no prior team has built — is more aligned with the assignment's "address a pain point for an underserved group" principle and plays to our team's existing technical credibility with that audience. |

---

## 3. Real-Time Interactions with the Target Audience

As of April 23, we will have interacted with (at minimum) two members of the target audience.

- On **Thursday, April 23**, we interacted with **Lauren Smalley** from Kiefer Consulting. She is a Senior Project Manager with 12 years of experience. 
- On **Friday, April 24**, we have an interview scheduled with **Edda Bouslog**, Vice President of Quality at **Cynergy Professional Systems**.

We also sent emails to **32 different companies** — full outreach tracker **[here](https://docs.google.com/spreadsheets/d/1Jj0yOaa6jxJrSd4sOAHvrZMFav3zCrqCoXEyUnwnI4o/edit?usp=sharing)**. If we continue to receive additional responses from our target audience, we plan to continue sending emails and scheduling interviews through next week.

**Running interaction count (as of 2026-04-23):**

| Metric | Count |
|---|---|
| Outreach emails sent | 32 |
| Interviews scheduled | 2 |
| Interviews completed | 1 |
| Interviews this coming week (planned) | **[TODO]** |

---

## 4. Prototypes and Measuring Response

### What we put in front of users

We shared a front-end prototype with the target audience with partial functionality. This prototype displays what the client dashboard would look like:

- The dashboard shows examples of RFP matches. When a **"Recommended RFP"** card is selected from the right-hand menu, a detail window appears with more information about the RFP. This detail window includes buttons for **generating a summary**, **generating a proposal template**, and **saving the RFP** to the user profile.
- The prototype also includes a **profile** button, which allows users to see their saved RFPs. The profile window also allows for ingestion of client capability data, which will eventually feed our matching algorithm to generate client–RFP compatibility scores. Though our databases are not yet set up, this data ingestion will eventually feed the client database and allow us to persist user data.

**Prototype Link:** **[mock](https://spr26-team-6-mock.vercel.app/)**

We also shared our proposed technical architecture with our clients, sharing with them how each component would feed into the front-end prototype and what they could expect out of the functionality.
**Technical Summary Link:** **[Document](https://docs.google.com/document/d/1V5Vs0wRscXEMJV1E5elJMjeA0yhDqNzVu3URiEINa-k/edit?tab=t.0)**

### Hypotheses we are testing

Our interviews and prototype walkthroughs are structured around four hypotheses about how CA IT/tech/telecom contractors discover and respond to RFPs. Each hypothesis maps to specific elicitation questions and to specific surfaces of the prototype, so a single interview can return signal on multiple hypotheses.

| ID | Hypothesis | What we test it against | What disconfirms it |
|---|---|---|---|
| **H1** | State and local CA contractors will benefit from a dashboard that **narrows the universe of RFPs** down to ones relevant to their area of work and past expertise. | The "Recommended RFP" dashboard view on the [prototype](https://spr26-team-6-mock.vercel.app/). | Interviewees say they prefer a raw firehose / are already happy with their current filtering; or they ignore the recommendations and re-search from scratch. |
| **H2** | Contractors will **search by domain keywords** (Data Center, Cloud Computing, Software Development, Cybersecurity, AI, IT Infrastructure Modernization) **plus structured filters** (RFP deadline, timeline, cost, grant amount, government agency). | Keyword-elicitation question ("what terms do you actually use today?") + filter affordances on the dashboard. | Interviewees rely on entirely different vocabulary than our seed list, or filter primarily by something we don't surface (e.g., set-aside type, NAICS code, primes vs. subs). |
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

The full source instrument lives in our **[Hypothesis Document](https://docs.google.com/document/d/1gPhUZhes5RaExsT8kO_iatGe0guwdGa-rwMv7tH2UgE/edit?tab=t.o43spoo4eb3u)**.

### How we measured response

- **Methodology — structured hypothesis-driven interview** combining (a) open-ended elicitation tied to H1–H4, (b) a **keyword-elicitation task** ("what terms do you use today to find RFPs?") that produces a comparable list per interviewee, and (c) the **0–100 forced-ranking task** on the 8 compatibility-score factors above, which yields per-factor importance scores we can aggregate across interviews.
- **Active prototype walkthrough** of the [hosted mock](https://spr26-team-6-mock.vercel.app/) — interviewees navigate the dashboard, open an RFP detail view, and react to "Generate Summary" / "Generate Proposal Template" / "Save RFP" affordances while we capture verbal reactions and observed friction points.
- **[TODO — Passive instrumentation]** click tracking, time-per-screen, scroll depth, drop-off on the compatibility-score card, click-through rate on "Generate Summary" vs. "Generate Proposal Template."
- **Next.js dashboard (`web/` on `main`):** ready-to-instrument controls include **sidebar RFP card select**, **header search** (filters list client-side), **detail tab switch** (Overview vs. AI analysis), **Save to profile**, **Generate summary**, **Draft proposal** (toast stubs), **profile drawer open/close**, and **opening a saved RFP from the profile list** (selects RFP + closes drawer). Wire events to analytics when tooling is chosen.

### Data we collected beyond subjective observations

Summary:
- **Per-interviewee importance scores (0–100) for the 8 compatibility-score factors** — directly aggregable across interviews into a ranked, weighted view of what the score should actually weight (this is the cleanest quantitative output of the current interview design).
- **Keyword lists elicited per interviewee** — comparable across interviews (overlap vs. our seed list of Data Center / Cloud / Software Dev / Cybersecurity / AI / IT Infra Modernization).
- **[TODO]** Add post-session quantitative signals as we collect them — task-success rate on prototype walkthrough, count of clarifying questions, count of unprompted feature requests, 1–5 Likert on "would pay for this."

We measured the response to the prototype by allowing our customer to look through the dashboard without any input from us for about 60 seconds and then asking them for their input to questions from our hypothesis document about specific features: the compatibility score, the summary generator, the proposal generator, and the pipeline/save functionality. We paid close attention to which features generated immediate recognition of value versus skepticism or confusion.

In addition to subjective observations, we collected data by tracking hypothesis-by-hypothesis reactions across interviews, noting where interviewees pushed back, where they asked clarifying questions, and where they expressed unprompted enthusiasm. This allowed us to understand features by perceived value, identify which user assumptions held up, and surface new requirements, like source citations in summaries, explainability behind compatibility scores, and pipeline status tracking, that we had not originally scoped. Or issues of where we needed additional context/information, specifically regarding the compatibility scores and why the contract matched with the company.

---

## 5. Data Collected — Tabular Display

| Date | Interviewee | Hypotheses Tested | Quantitative Signals | Qualitative Observations | Implications for PRD |
|---|---|---|---|---|---|
| 2026-04-23 | **Lauren** Kiefer Consulting — Senior Project Manager (Zoom) | H1, H2, H3, H4 | - 8-factor importance scores (Did not discuss) - Keyword list (Did not discuss) | - Key RFP details are frequently buried in attachments and addenda, not the main document - A compatibility score alone is not trusted without explanation of how it was derived - Generate Summary was identified as the most immediately valuable feature - Proposal generation seen as too generic to be useful without heavy editing - Smaller firms without established relationships face significantly higher friction in the evaluation process - Saving opportunities is only useful if accompanied by status tracking and multi-user visibility - Uploading internal data requires clear answers on storage and access controls before teams will opt in | - Add source citations and page references inside generated summaries - Add explainability layer to compatibility score — surface positive fit signals and disqualification risks separately - Deprioritize proposal generation for MVP - Add pipeline status management (reviewing / pursuing / passed / submitted / awaiting partner input) - Start data ingestion with sanitized capability profiles before requesting full proposal uploads - Primary buyer is leadership or BD lead; security and data handling are prerequisites for buy-in |
| 2026-04-24 | **Edda Bouslog** Cynergy Professional Systems — VP of Quality (TBD) | H1, H2, H3, H4 | - 8-factor importance scores (pending) - Keyword list (pending) | — pending interview — | — pending interview — |
| TBD | — | — | — | — | — |


### Outreach funnel

| Stage | Count | Conversion from prior stage |
|---|---|---|
| Emails sent | 32 | — |
| Replied | [TODO] | [TODO] % |
| Interview scheduled | [TODO] | [TODO] % |
| Interview completed | [TODO] | [TODO] % |
| Prototype-test completed | [TODO] | [TODO] % |

---

## 6. PRD Updates from Customer Discovery

Our PRD will be updated following our interview with Edda Bouslog on April 24. We want to gather feedback from multiple sources before making changes to our requirements, so that our updates reflect a broader set of perspectives rather than a single conversation.