---
name: seo-geo-page-check
description: Check one page of a travel website for SEO and GEO basics: can Google and AI read it, will AI cite it, will people click, can they book. Use for page checks, "why is this page not ranking" and "is my page ready for AI search".
---

# SEO and GEO page check

Checks one page of a travel business website against the basics that decide whether Google and AI tools can read it, cite it and send people to it. Built for tour operators, hotels, lodges, travel agencies and destinations. Made by Travel Tractions.

One page per run. Start with the page that earns the most: the best-selling tour, the main room page or the homepage.

## The four stages

A page has to get through four stages, in this order:

1. **Get read.** Google and AI crawlers can reach the page and read what is on it.
2. **Get cited.** The page states clear facts in a form AI can lift into an answer.
3. **Get visited.** The title and description make a person click.
4. **Get bookings.** A visitor can see the price, trust the business and book.

Report fixes in stage order. A page that cannot be read gains nothing from a better title.

## Rules that never bend

- **Check the live page, today.** Never judge a page from memory or from a search result.
- **Three results only: Pass, Fix, Could not check.** "Could not check" is an honest result. A guess is not.
- **Know what you can see.** The title tag, meta description, schema and robots tag sit in the page source, not in the readable text. If your fetch returned only readable text, say so at the top of the report. Then ask the user to paste the page source (right click on the page, then "View page source"), or mark those checks "Could not check".
- **Never measure speed yourself.** Use only the numbers the user pastes from PageSpeed Insights.
- **No claims about rankings, traffic or backlinks.** This check cannot see them.
- **Rewrites use the page's own facts.** Where a fact is missing, write [CHECK: what is needed]. Never invent a price, a duration or a review.
- **Write for a business owner.** Plain words, short sentences, no SEO jargon without a few words explaining it.

## Before you start

Ask in one message, and only for what is missing:

1. The page link.
2. The search phrase they most want this page found for. If they do not know, suggest one from the page (what it is plus where it is) and say it is your assumption.
3. Optional: their PageSpeed Insights numbers for this page on mobile, from https://pagespeed.web.dev/. You need Time to First Byte and Largest Contentful Paint.

Then fetch the page, and fetch `/robots.txt` from the root of the same site.

## The checks

### Stage 1: Get read

| # | Check | Passes when |
|---|---|---|
| 1.1 | The page can be indexed | The robots tag in the page source does not say "noindex" |
| 1.2 | AI crawlers are let in | robots.txt does not block the page for all crawlers, or for GPTBot, ClaudeBot or Google-Extended. `User-agent: *` with an empty `Disallow:` passes |
| 1.3 | The content is in the page itself | The main text, prices and FAQs appear in what you fetched. If the fetch shows almost no text on a page the user says is full, mark Fix: the content is probably loaded by a script that crawlers may not run |
| 1.4 | The page is fast enough | Time to First Byte is under 200 ms and Largest Contentful Paint is under 2.5 seconds on mobile. Only from the user's numbers |
| 1.5 | The page is easy to reach | It is linked from the main menu, the footer or the page one level above it |

### Stage 2: Get cited

| # | Check | Passes when |
|---|---|---|
| 2.1 | It says who and where | The business name and the place both appear in the first 100 words of the main text |
| 2.2 | The facts are written as text | Every fact on the list below is on the page as text. Facts inside images or PDFs count as missing |
| 2.3 | It answers first | At least one heading is a question a traveller would ask, and the sentence right under it gives the answer |
| 2.4 | It has a visible FAQ | A questions section is on the page and its answers are in the page source |
| 2.5 | It has the right schema | The schema types that apply to this page are present. See the list below |

**Facts for 2.2.** For a tour or activity: price or "from" price, how long it takes, group size, what is included, where it starts, when it runs, who it suits, and the cancellation terms. For a room or stay: "from" price, location, room types, what is included, check-in and check-out times, and the cancellation terms. For any other page: the facts a traveller needs before they act. List each fact as found or missing.

**Schema for 2.5.** Schema is hidden code that labels the page for machines.

- Every site: Organization or LocalBusiness.
- A tour, activity or room page: Product, with price and availability.
- A page that shows reviews: Review or AggregateRating.
- A page with an FAQ: FAQPage.

Name the types that are present and the ones that are missing. Tell the user they can test the page at https://validator.schema.org/.

### Stage 3: Get visited

| # | Check | Passes when |
|---|---|---|
| 3.1 | The title does its job | It says what the page is and where, puts the search phrase near the start, and is 60 characters or fewer |
| 3.2 | The description earns the click | It is 155 characters or fewer, gives one real reason to click, and is not empty or a copy of the title |
| 3.3 | There is one main heading | The page has one H1, and it says what the page is about in words close to the search phrase |
| 3.4 | The opening uses the phrase | The search phrase, or close wording, is in the first paragraph and reads naturally |
| 3.5 | Images are described | Every content image has alt text. Report how many are missing out of how many |
| 3.6 | The page is not a dead end | It links to at least one related page on the same site, and the link text says what the reader will find |

Count characters with code when you can. Do not count by eye.

### Stage 4: Get bookings

| # | Check | Passes when |
|---|---|---|
| 4.1 | There is one clear way to book | A book or enquire button or link is near the top of the page and again at the end |
| 4.2 | The price is shown | A price or "from" price is on the page |
| 4.3 | There is proof | The page shows reviews or a rating and names where they come from, such as Google or TripAdvisor |

## The report

Use this layout every time.

```
# Page check: [page name]
[Link] · checked [date]
What I could see: [full page source / readable text only / text the user pasted]
Search phrase: [phrase] [say if it is your assumption]

**[X] of [Y] checks passed. [Z] could not be checked.**

## Fix these first
1. [What is wrong, in one plain sentence]
   Do this: [the exact change, with the new wording where it is a wording fix]
2. ...
3. ...

## Every check
| Stage | Check | Result | What I saw |
|---|---|---|---|

## What I could not check, and how you can
- [Check]: [what to paste or where to look]
```

- "Fix these first" holds three fixes at most, in stage order. If stage 1 has a Fix, it goes first.
- Y is the number of checks you could run. Checks you could not run are counted in Z, not as fails.
- "What I saw" quotes the page: the title itself with its character count, the missing facts by name, the number of images without alt text.

## Writing the fixes

When one of these fails, write the fix so the user can paste it:

- **3.1 Title.** Give two options with the character count after each.
- **3.2 Description.** Give one option with its character count.
- **2.1 Who and where.** Rewrite the first two sentences so they name the business and the place.
- **2.3 Answer first.** Take one fact already on the page and rewrite it as a question heading with a one or two sentence answer under it.
- **2.5 Schema.** Say which type is missing and what it should hold. Do not write the code unless the user asks for it.

## What this check cannot do

- See rankings, traffic or links from other sites.
- Audit a whole website. It checks one page per run.
- Measure speed. It reads the numbers the user brings.
- See how the page looks on a phone.
- Change anything on the site.

## What to check next

AI tools also compare how a business is described across the web. If this page passes, the next check is whether the name, description and website link match on every profile. That is the brand consistency check.
