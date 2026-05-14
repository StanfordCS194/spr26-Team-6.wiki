See documentation for the setup, goals, expected outcomes, and user feedback/analysis [here](https://docs.google.com/document/d/11PyKX88wRkR8_N8xbnzHxkTHryiIDkpkXtGigpYBRqI/edit?usp=sharing).

**PostHog:** [PostHog midpoint analysis](https://github.com/StanfordCS194/spr26-Team-6/wiki/PostHog-Midpoint-Analysis) (personaa / personab / personac; data files `posthog-midpoint.csv` and `posthog-personas.json` in this wiki).

## CONCLUSIONS + ANALYSIS

### What we did well

- Recruited a diverse set of testers (6 personas across desktop and mobile) and got meaningful coverage of both workflows
- Sequenced the tests carefully: we waited until after both workflows were complete before prompting for comparison questions, which kept users from being biased toward GovBid early on
- Captured both implicit observations (where users hesitated, what they clicked first, and what they seemed to get stuck on) and explicit form responses, which let us cross-check what users said against what they actually did
- Built enough of the product that users could meaningfully engage with it, multiple testers commented on the polish of the UI for a Demo Day 2 build

### What we'll do differently next time

- Standardize the ranking scale and explain it upfront: some rankings (especially 1-5 across three dimensions) were hard to interpret consistently across users
- Test mobile separately and with a plan. Lianne's session surfaced real issues (broken search button, layout problems) but we weren't set up to dig into them
- Prep a short script for prompting users when they get stuck, so we don't accidentally bias them by over-helping

### What we learned

#### Validated:

- Users overwhelmingly preferred GovBid to SAM.gov and CaleProcure on navigation and clarity. Almost every tester called CaleProcure "confusing," "outdated," or "unintuitive"
- The matching / compatibility score is a real differentiator (when we can get it working)
- Clean filter functionality is a meaningful improvement over the status quo
- Specifically, the latency and speed of the search were a major improvement over the current standard

#### Surprises / things we got wrong:

- The walkthrough was a near-universal pain point. We expected it to enhance the experience, but 4 of 6 users explicitly said it was too long. Our expected outcome here was wrong, the walkthrough as-is is necessary context but not a positive experience
- Gwen actually preferred CaleProcure's task display density to ours. We've been optimizing for minimalism, but at least some users want more information on the detail page, not less. And specifically maybe a little change in aesthetics.
- We didn't get very much feedback on Detail Panel Variant A vs. B. We need a more deliberate test for this
- "Saved" vs. "History" confusion came up from multiple users

### Actions we'll take

#### Walkthrough (highest priority):

- Split into a shorter "walkthrough" and perhaps an optional in-depth "tutorial"
- Make sure every slide's target element is actually on screen (14/19 referenced the source PDF button when it wasn't visible)
- Add a "project overview" section (currently missing on slide 11, although it was mentioned in the walkthrough)
- Let users jump to specific pages

#### Search and filter:

- Add sort options (date, match score, alphabetical)
- Add advanced search criteria (UNSPSC codes, location within CA)
- Convert price filter from numeric input to tags (low / mid / high)
- Either auto-apply filters or require the Apply button, pick one and be consistent

#### Detail panel and dashboard:

- Add collapsible dropdowns so power users can access the depth of information CaleProcure offers without overwhelming casual users
- Expand the main description area in Variant A
- Resolve the Saved vs. History distinction (rename, merge, or visually differentiate)

#### Bugs/Features Not Yet Implemented (But Were Commented On): 

- Dashboard close behavior
- Notifications not clickable
- Mobile search button
- Filter auto-apply inconsistency

#### Onboarding language:

- Define terms like RFP, NAICS, and UNSPSC on first encounter, since two different users both flagged questions
 - Perhaps not a concern with our actual target market.

### How we'll use these insights

The biggest reframe from this round is that our walkthrough hypothesis was wrong in its current form, and we need to rebuild it as a layered experience (quick orientation + opt-in depth) before the next round of testing. Beyond that, the dashboard and detail-panel work has a clear backlog now, and we have enough specific UX feedback to prioritize before our next demo day. We'll plan to re-test the revised walkthrough and perhaps the Variant A vs. B detail panel with fresh users at the next checkpoint.
