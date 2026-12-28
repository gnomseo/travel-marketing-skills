---
name: "travel-link-grader"
description: "Grade a website A++ to F before you pitch it, pay for a link on it or accept a link from it: authority (DR and traffic), niche, AI citation tier and fail checks. Use for one site or a whole list."
---

# Travel link grader

Grades any site a link or mention could come from. Use it before a site is pitched, priced or bought, when a vendor list or prospect list needs sorting, and when someone asks "is this site any good". Triggers: "grade this site", "grade this list", "what tier is X", "which of these are worth it".

The grade says how good the site is. It never sets a price.

## Rules that never bend

- **Live numbers only.** DR and monthly organic visits come from Ahrefs on the day of grading. Never use the figure on a seller's list or an old figure in a sheet. Seller lists often show far more traffic than a site has today.
- **No invented data.** A site with no DR or no traffic figure is "Ungraded", and the report says so.
- **A grade is a recommendation.** Never order, accept a price or pay.
- **Never write to a sheet a seller can open.**

## Where the numbers come from

- If the Ahrefs connector is available, pull DR and organic traffic for every domain with it.
- If it is not, ask the user to look up each site in Ahrefs' free tools and paste the numbers in: DR from https://ahrefs.com/website-authority-checker and monthly organic visits from https://ahrefs.com/traffic-checker.
- Never guess a number, and never take one from memory.

## What a grade looks like

Every site gets up to four parts, written like this: `B+ · Core · Cite 2`, or `F (not indexed)`.

| Part | What it measures | Source |
|---|---|---|
| Grade | Authority, capped by niche | Ahrefs DR and organic traffic, then the niche cap |
| Niche | How close the site is to your subject | The site's menu |
| Cite tier | How often AI answers cite the site for your niche | An AI visibility tracker, if you have one |
| Fail check | Whether the site should be avoided | The checks below |

DR and traffic are one signal, not two: they move together. AI citations are a separate signal and get their own tier. A site can be weak on one and strong on the other.

## 1. Authority grade

A site takes the highest grade where it clears both lines.

| Grade | DR | Monthly organic visits |
|---|---|---|
| A++ | 75+ | 50,000+ |
| A+ | 75+ | 25,000+ |
| A- | 75+ | 10,000+ |
| B+ | 50+ | 10,000+ |
| B | 50+ | 5,000+ |
| B- | 50+ | 2,500+ |
| C+ | 25+ | 5,000+ |
| C | 25+ | 2,500+ |
| C- | 25+ | 1,000+ |
| D+ | Any | 500 to 999 |
| D | Any | 100 to 499 |
| D- | Any | Under 100 |

A site under DR 25 with 5,000+ visits is C-. A site under DR 25 with fewer visits goes by the D lines.

## 2. Niche

Set the core niche once, before grading: it is the subject of the site you are building links to. For a tour operator or a hotel that is usually consumer travel. Ask the user if it is not clear, and say when you are assuming.

| Niche | Test | Cap on the grade |
|---|---|---|
| Core | Most menu items are your niche | None. A grades need Core |
| Adjacent | Your niche is one menu item among others | B+ |
| General | Your niche is not in the menu | B |
| Off-topic | The site has nothing to do with your business | Never bought or pitched |

How to judge, easiest first:
1. Fetch the homepage and read the main menu.
2. If the menu cannot be read, use the homepage title.
3. If the page is blocked, read the site's top pages by traffic in Ahrefs.

Say which of the three was used. A niche judged from what a site is known to be, with nothing read, is marked "not checked".

Niche only changes the grade of a site whose authority grade is B+ or higher, so judge it for those, and for any site about to be bought or pitched. Skip it for the rest of a long list.

## 3. Cite tier

Only for users who track AI answers for their niche with an AI visibility tool. Everyone else gets "Not tracked", and the grade still works without it.

Pull the sources report for the last 30 days and read each site's share of answers. Then pull the same report by week for the last 12 weeks and count the weeks each site was cited.

| Tier | Share of your niche's AI answers citing the site |
|---|---|
| Cite 1 | 10%+ |
| Cite 2 | 5 to 10% |
| Cite 3 | 2 to 5% |
| Cite 4 | 1 to 2%, or any higher share with under 8 of the last 12 weeks cited |
| None | Under 1% |

- Use the share, never the raw count.
- Only editorial and company sites that are not your competitors are places you can ask. Forums, reference sites, institutions and competitors are not prospects.
- With under 12 weeks of data, give the weeks cited out of the weeks tracked and leave the weeks test open.
- A heavy share with a short history is a warning, not a win.

## 4. Fail checks

Any one of these makes the site F for links.

1. Not indexed in Google.
2. Flagged as spam by your SEO tool.
3. DR 50+ with under 500 visits and no real business or publication behind it.
4. Traffic down 60% or more in six months.
5. Sells links to any niche: "write for us" or sponsored posts in the menu, plus links to gambling, CBD, essay or adult sites.
6. Recent posts link out mostly to unrelated commercial sites. Judge what three recent posts link to. Do not use a ratio of outgoing to incoming links: real news sites link out heavily.
7. No named authors: every post is by "admin" or a guest.

Run check 3 on every site, since it comes from the numbers already pulled. Write a hit as a flag to look at, not a fail: a real company can have a high DR and little search traffic. Run the other checks only on sites about to be bought or pitched personally.

An F is about link value. A site at Cite 1 to 3 that fails check 3 can still be worth a mention: write it as `F for links · Cite 1` and let the Cite tier decide.

One grade down, not a fail:
- Traffic down 30 to 60% in six months. Many real travel blogs lose traffic in a Google core update, so a drop alone is not a fail.
- Under a third of traffic from the countries your guests come from.
- The page the link would sit on gets no organic traffic of its own (A and B grades only).

The user can override any grade. Write the reason beside it.

## What each grade means

| Grade | What to do |
|---|---|
| A | Earn it: a personal pitch, PR or a piece you write for them. Rarely for sale |
| B | Pitch first. Pay only within the budget you set before you asked |
| C | Pay the opening price only. Prefer a link added to a page that already exists |
| D | Never paid. Free asks only: corrections, swaps, mentions |
| F | No contact and no link, even free. Note it as a site to avoid |

## How to grade

1. List the domains and remove duplicates.
2. Get DR and monthly organic visits for each one (see "Where the numbers come from").
3. Give each site its authority grade and run fail check 3.
4. Judge niche for sites at B+ or higher and for sites about to be bought or pitched. Apply the cap.
5. If the user tracks AI answers, add the Cite tier.
6. Run the remaining fail checks on the sites about to be bought or pitched.
7. Report: how many sites got each grade, the shortlist with each site's DR, visits and full grade, every F with its reason, and anything left Ungraded.

A grade is good for 90 days. Grade again before paying if it is older.
