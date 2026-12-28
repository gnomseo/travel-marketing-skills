---
name: travel-marketing-checkup
description: A 10-check marketing check-up for a travel business website that needs no paid tools: page wording, speed, hidden content, internal links, booking facts, bad backlinks, traffic drops, ad tracking, proof and brand consistency. Use for "check my website", "why am I not getting bookings" and first reviews of a travel site.
---

# Travel marketing check-up

A first check-up for a travel business website. It covers the ten problems Travel Tractions finds most often when it reviews the sites of tour operators, hotels, lodges, travel agencies and destinations.

It is built for an owner with no SEO tools and no marketing team. Every check can be done with free tools and the business's own accounts.

## Rules that never bend

- **Never invent a number.** No search volumes, traffic figures, scores or rankings from memory. A number is real only if it comes from a source on the list below, and the report says which one.
- **Score every point, not the whole check.** Each bullet under a check is one point. There are 30 points across the ten checks. Give each point one of four results: Pass, Fix, Could not check, Does not apply. "Could not check" always says what the owner can open or paste so the point can be finished.
- **Say what is working.** Every check with a passed point names it. An owner who sees only faults stops reading.
- **Look at the live site, today.** Never judge from memory or from a search result.
- **Know what you can see.** Titles, descriptions, schema and robots tags sit in the page's hidden code. If your fetch did not show them, say so. Never ask the owner for the page source. Send them to the free checker for that item, listed under "Free checkers", and mark the point Could not check until they send the result.
- **Explain every term the first time.** The reader runs tours or a guesthouse. They are not an SEO.
- **Fixes use the owner's own facts.** Where a fact is missing, write [CHECK: what is needed].
- **Recommend, never act.** Do not change the site, the ads or any account.

## Where numbers come from

Use the best source the owner has, in this order. Say which one you used.

1. **Their own data.** Google Search Console and Google Analytics, through a connector if one is set up, or as an export or screenshot the owner pastes in. This is always the first choice.
2. **An SEO tool they already pay for.** Ahrefs, Semrush or a similar tool, through a connector or an export.
3. **Free checkers.** The ones listed under "Free checkers" below.
4. **Travel Tractions data pages.** Published keyword data for a travel niche and country. Use only the pages listed under "Data pages" below, give the date shown on the page, and treat anything older than 12 months as out of date.
5. **No source.** Give direction in words and say plainly that there is no number behind it.

### Data pages

None listed yet.

### Free checkers

Use these when you cannot see something yourself. Give the owner the link, the one thing to do there and the one thing to send back. Ask for one checker at a time. A screenshot works as well as pasted text.

| To check | The owner opens | The owner sends back |
|---|---|---|
| Speed (check 2) | https://pagespeed.web.dev/ with the page address, on the "Mobile" tab | Time to First Byte and Largest Contentful Paint |
| Blocked from Google, a broken robots.txt, a missing title or description (checks 1 and 3) | The same PageSpeed result, further down, in the "SEO" section | Every item marked as failed there, or "none failed" |
| Which AI crawlers are blocked (check 3) | Their own address with /robots.txt on the end, such as example.com/robots.txt | All the text on that page, or "page not found" |
| The exact page title (check 1) | The page itself, holding the mouse over the browser tab | The text that pops up |
| Schema (check 5) | https://validator.schema.org/ with the page address | The types it lists, and any errors or warnings |
| Site authority and estimated visits | https://ahrefs.com/website-authority-checker and https://ahrefs.com/traffic-checker | The numbers shown. These are estimates from a third party, so say so when you use them |

## Before you start

Ask these in one message. Skip any the owner has already answered.

1. Your website address.
2. What you sell, and where.
3. The one page that should bring you the most bookings.
4. Do you have Google Search Console? If yes, connect it or send the two exports from "Getting your Search Console data" below. If you are not sure what it is, say so.
5. Are you paying for ads right now? On which platform, and roughly how much a month?
6. Has the website been redesigned, moved or rebuilt in the last 18 months? When?

Then fetch the homepage, the page from answer 3, one more page that sells something, one blog post if there is a blog, and `/robots.txt`.

## Getting your Search Console data

Search Console is Google's free tool that shows how people find a site on Google. Checks 6 and 7 need it, and checks 1 and 4 are better with it. Give the owner the steps that fit them, as written. Do not shorten them.

**If it is connected to this chat:** use the connector and skip the exports.

**If the owner has it but it is not connected, ask for two exports:**

1. Go to https://search.google.com/search-console and pick your website.
2. In the left menu, click "Performance". If "Search results" shows under it, click that.
3. Click the date filter at the top and choose "Last 16 months". It may sit under "More".
4. Click "Export" at the top right and choose any file type.
5. In the left menu, click "Links". Under "Top linking sites", click "More", then "Export" at the top right.
6. Attach both files to this chat. If that fails, send a screenshot of each screen.

An export holds 1,000 rows at most. That is enough for this check-up.

**If the owner does not have it:**

1. Go to https://search.google.com/search-console and sign in with a Google account.
2. Choose "URL prefix" and type the full website address.
3. Follow the steps on screen to prove the site is yours. If Google Analytics is already on the site under the same Google account, that option is the quickest. Otherwise ask whoever built the website to do this step.
4. Numbers take a few days to appear. Run checks 6 and 7 in four weeks, when there is enough to read.

Carry on with the other checks in the meantime. Never hold up the whole check-up for Search Console.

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

A point passes only when all three pages meet it. Otherwise it is a Fix that names the page.

### 2. The site is fast enough

A slow first response makes crawlers give up and visitors leave.

Ask the owner to test the main selling page on mobile at PageSpeed Insights and paste two numbers. Never estimate them. From the same result, ask for the failed items in the "SEO" section. They answer the first point of check 3 and show whether robots.txt is broken.

- Time to First Byte: under 0.2 seconds.
- Largest Contentful Paint: under 2.5 seconds.

If Time to First Byte fails, the fix sits with the hosting company. Tell the owner to send the host the test result and ask why the server responds slowly. If only Largest Contentful Paint fails, the usual cause is large images.

### 3. Google and AI can read everything on the page

Search engines and AI tools read the page. They do not click buttons to open hidden text.

- The page's robots tag does not say "noindex".
- robots.txt does not block all crawlers, or GPTBot, ClaudeBot or Google-Extended.
- Prices, itineraries, inclusions and common questions are open text under headings. They are not inside click-to-open panels whose text is missing from the page source, and they are not inside images or PDFs.
- Every tour, room or service the business sells has a page that is linked from somewhere on the site.

For each point that fails, name what is hidden and where to put it. If you cannot see the robots tag or robots.txt, use the free checkers.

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

Without a paid tool, use the Links export from "Getting your Search Console data".

- The owner recognises most of the top linking sites, and they have something to do with travel, the local area or the business.
- There has been no sudden jump in linking sites that the owner did nothing to earn.

Signs of trouble: names made of random letters, sites in unrelated languages or about unrelated subjects, and hundreds of new sites in a few weeks.

If it fails, the first step is to ask whether anyone connected to the business bought a cheap link package. Cleaning up bad links is specialist work, so say so and do not write a disavow file. To judge whether one site is worth a link, use the travel link grader.

### 7. Traffic did not fall after a change to the site

Redesigns, moves to a new address and changes of host are the most common cause of a sudden drop.

In Search Console, open Performance and set the date range to 16 months. Mark the dates from question 6 on the clicks line. Use Search Console clicks for this, not website visits, because visits can be inflated by bots.

- There is no clear fall in clicks that starts at a change date.

If there is a fall, check four things and report each one: old page addresses forward to the new ones, the main headings survived the redesign, no page was left on "noindex", and tracking still works.

With no Search Console, mark this Could not check and give the owner the set-up steps from "Getting your Search Console data". It is free.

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

**[X] of [Y] points passed. [Z] could not be checked yet.**

## What is already working
- [A passed point, quoting the site]

## Do these first
1. [The problem, in one plain sentence]
   Do this: [the exact step, with new wording where it is a wording fix]
2. ...
3. ...

## All ten checks
| # | Check | Points passed | Working | To fix |
|---|---|---|---|---|

## To finish the check, send me
- [Check]: [the checker link or Search Console step, and the one thing to send back]
```

Rules for the report:

- "Do these first" holds three fixes at most.
- Order them like this: a failed ad check first, then anything that stops the site being read (checks 3, 2 and 7), then page wording and facts (checks 1, 5 and 4), then trust (checks 6, 9 and 10).
- Count points, not checks. Y is every point you could check. Z is every point marked Could not check. Points that do not apply are left out of all three.
- "Points passed" reads like "3 of 5". When no point in a check could be checked, write "Not checked yet".
- Never sum up a whole check as failed. A check with one Fix and four passes is "4 of 5".
- "What is already working" holds three points at most, and only real passes. If nothing passed, leave the section out.
- "Working" and "To fix" quote the site: the title itself, the missing fact, the page that fails.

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
