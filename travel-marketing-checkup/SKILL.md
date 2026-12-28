---
name: travel-marketing-checkup
description: A 10-point marketing check-up for a travel business website that needs no paid tools: page wording, speed, hidden content, internal links, booking facts, bad backlinks, traffic drops, ad tracking, proof and brand consistency. Use for "check my website", "why am I not getting bookings" and first reviews of a travel site.
---

# Travel marketing check-up

A first check-up for a travel business website. It covers the ten problems Travel Tractions finds most often when it reviews the sites of tour operators, hotels, lodges, travel agencies and destinations.

It is built for an owner with no SEO tools and no marketing team. Every check can be done with free tools and the business's own accounts.

## Rules that never bend

- **Never invent a number.** No search volumes, traffic figures, scores or rankings from memory. A number is real only if it comes from a source on the list below, and the report says which one.
- **Four results only: Pass, Fix, Could not check, Does not apply.** "Could not check" always says what the owner can paste or open so the check can be finished.
- **Look at the live site, today.** Never judge from memory or from a search result.
- **Know what you can see.** Titles, descriptions, schema and robots tags sit in the page source. If your fetch returned only readable text, say so and ask the owner to paste the page source (right click on the page, then "View page source").
- **Explain every term the first time.** The reader runs tours or a guesthouse. They are not an SEO.
- **Fixes use the owner's own facts.** Where a fact is missing, write [CHECK: what is needed].
- **Recommend, never act.** Do not change the site, the ads or any account.

## Where numbers come from

Use the best source the owner has, in this order. Say which one you used.

1. **Their own data.** Google Search Console and Google Analytics, through a connector if one is set up, or as an export or screenshot the owner pastes in. This is always the first choice.
2. **An SEO tool they already pay for.** Ahrefs, Semrush or a similar tool, through a connector or an export.
3. **Free checkers.** PageSpeed Insights at https://pagespeed.web.dev/, the schema validator at https://validator.schema.org/, and Ahrefs' free checkers at https://ahrefs.com/website-authority-checker and https://ahrefs.com/traffic-checker.
4. **Travel Tractions data pages.** Published keyword data for a travel niche and country. Use only the pages listed under "Data pages" below, give the date shown on the page, and treat anything older than 12 months as out of date.
5. **No source.** Give direction in words and say plainly that there is no number behind it.

### Data pages

None listed yet.

## Before you start

Ask these in one message. Skip any the owner has already answered.

1. Your website address.
2. What you sell, and where.
3. The one page that should bring you the most bookings.
4. Do you have Google Search Console? If yes, can you connect it or paste an export?
5. Are you paying for ads right now? On which platform, and roughly how much a month?
6. Has the website been redesigned, moved or rebuilt in the last 18 months? When?

Then fetch the homepage, the page from answer 3, one more page that sells something, one blog post if there is a blog, and `/robots.txt`.

## The ten checks

### 1. Each page says what it is, in the words travellers search

This is the most common problem. A page cannot be found for words it never uses.

Check the three selling pages you fetched:

- The title tag says what the page is and where. It is 60 characters or fewer, and it targets one topic, not several.
- There is exactly one main heading (H1). It names the tour, stay or service. It is not a quote, a slogan or only the brand name.
- The sections under it have their own headings (H2): dates, price, what is included, itinerary. Heading levels are not skipped.
- A tour title carries the things travellers search by: the place and the length, such as "7 day".
- The page address uses real words with hyphens between them.

For the words themselves, use the source order above. With Search Console, list the searches the page already shows for and check that the top ones appear in the title and main heading. With no data, suggest wording from what the page sells and where, and say it is a suggestion without numbers behind it.

Passes when all three pages meet every point. Otherwise Fix, naming the page and the point.

### 2. The site is fast enough

A slow first response makes crawlers give up and visitors leave.

Ask the owner to test the main selling page on mobile at PageSpeed Insights and paste two numbers. Never estimate them.

- Time to First Byte: under 0.2 seconds.
- Largest Contentful Paint: under 2.5 seconds.

If Time to First Byte fails, the fix sits with the hosting company. Tell the owner to send the host the test result and ask why the server responds slowly. If only Largest Contentful Paint fails, the usual cause is large images.

### 3. Google and AI can read everything on the page

Search engines and AI tools read the page. They do not click buttons to open hidden text.

- The page's robots tag does not say "noindex".
- robots.txt does not block all crawlers, or GPTBot, ClaudeBot or Google-Extended.
- Prices, itineraries, inclusions and common questions are open text under headings. They are not inside click-to-open panels whose text is missing from the page source, and they are not inside images or PDFs.
- Every tour, room or service the business sells has a page that is linked from somewhere on the site.

Fix when any point fails. Name what is hidden and where to put it.

### 4. The site links to the pages that sell

Blog posts and guides often get the visits while the page that takes the booking gets none.

- Each blog post or guide links to the tour, room or service page it supports, with a link that looks like a link and says what the reader will find.
- The main menu and tour categories lead to real pages. Click through and note any that land on an error or an empty page.
- If Search Console shows a guide getting more clicks than the selling page on the same topic, the guide links to that selling page near the top.

### 5. The booking facts are on the page, in text and in schema

Travellers and AI tools both need the facts before they choose.

- A tour or activity page states price or "from" price, how long it takes, group size, what is included, where it starts and when it runs. A room page states "from" price, location, room types and what is included.
- Schema, which is hidden code that labels the page for machines, is present and fits the page. Every site should have Organization or LocalBusiness. A tour, activity or room page should have Product or TouristTrip with an Offer. A page that shows reviews should have Review or AggregateRating. A page with questions should have FAQPage.
- Ask the owner to run the page through the schema validator and paste any errors or warnings. Only a generic "WebPage" type on a selling page counts as Fix.

### 6. Nothing is wrong with the links pointing at the site

A sudden flood of junk links can cost a site Google's trust, and the owner often does not know it happened.

Without a paid tool, use Search Console: Links, then "Top linking sites".

- The owner recognises most of the top linking sites, and they have something to do with travel, the local area or the business.
- There has been no sudden jump in linking sites that the owner did nothing to earn.

Signs of trouble: names made of random letters, sites in unrelated languages or about unrelated subjects, and hundreds of new sites in a few weeks.

If it fails, the first step is to ask whether anyone connected to the business bought a cheap link package. Cleaning up bad links is specialist work, so say so and do not write a disavow file. To judge whether one site is worth a link, use the travel link grader.

### 7. Traffic did not fall after a change to the site

Redesigns, moves to a new address and changes of host are the most common cause of a sudden drop.

In Search Console, open Performance and set the date range to 16 months. Mark the dates from question 6 on the clicks line. Use Search Console clicks for this, not website visits, because visits can be inflated by bots.

- Passes when there is no clear fall that starts at a change date.
- If there is one, check four things: old page addresses forward to the new ones, the main headings survived the redesign, no page was left on "noindex", and tracking still works.

With no Search Console, mark this Could not check and tell the owner how to set it up. It is free.

### 8. Ad money is tracked and lands on the right page

Skip this check if the owner is not paying for ads. If they are, move it to the top of the fix list when it fails, because it is costing money every day.

- The owner can say how many enquiries or bookings the ads produced last month. "I am not sure" is a Fix.
- A test enquiry from the site shows up as a conversion in the ad platform.
- Each ad lands on a page about exactly what the ad promised. The homepage, a blog post, or one page listing every trip is a Fix.
- The campaign is set to aim for enquiries or bookings, not views.

### 9. Visitors can see proof

Reviews that sit only on Google or TripAdvisor do no work on the page where the visitor decides.

- The selling pages show reviews or a rating and name where they come from.
- The site links to the business's Google or TripAdvisor profile.
- Photos are the business's own. Stock photos and placeholder images are a Fix.
- The site says who runs the business, with real names.

### 10. The business is described the same way everywhere

AI tools compare what different sites say about a business. Two stories mean less trust.

- The site does not contradict itself. Look for pages that describe the business in different ways, such as a travel agency on one page and a tour operator on another.
- The name, the short description and the website link match on the Google Business Profile and the main social and booking profiles.

For the full check of every profile, run the brand consistency check.

## The report

Use this layout every time.

```
# Marketing check-up: [business name]
[Website] · checked [date]
Data used: [Search Console / an SEO tool / free checkers / none]

**[X] of [Y] checks passed. [Z] could not be checked.**

## Do these first
1. [The problem, in one plain sentence]
   Do this: [the exact step, with new wording where it is a wording fix]
2. ...
3. ...

## All ten checks
| # | Check | Result | What I found |
|---|---|---|---|

## To finish the check, send me
- [Check]: [what to paste or where to click]
```

Rules for the report:

- "Do these first" holds three fixes at most.
- Order them like this: a failed ad check first, then anything that stops the site being read (checks 3, 2 and 7), then page wording and facts (checks 1, 5 and 4), then trust (checks 6, 9 and 10).
- Y counts only the checks you could run. Checks that do not apply are left out of X and Y.
- "What I found" quotes the site: the title itself, the missing fact, the page that fails.

## Going deeper

- For a full check of one page, use the SEO and GEO page check.
- For every profile and directory, use the brand consistency check.
- For judging a site that could link to you, use the travel link grader.

## What this check-up cannot do

- See rankings, traffic or backlinks without the owner's data.
- Measure speed. It reads the numbers the owner brings.
- Audit every page. It samples a few and says which ones.
- Clean up bad links or repair a site move. It tells the owner when that needs a specialist.
- Change anything on the site or in any account.
