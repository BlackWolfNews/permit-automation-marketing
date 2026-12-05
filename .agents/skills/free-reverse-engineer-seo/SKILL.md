---
name: free-reverse-engineer-seo
description: Reverse-engineers one search phrase for free. Search the phrase, open the competitor page Google lists first, and record that page's title and the answer written on it. Use when the user asks to reverse engineer a ranking page, see what Google puts first for a phrase, or run the free half of reverse-engineer SEO. Does not call Treg, Ahrefs, or Semrush, and does not collect historical traffic, backlinks, or AI-mention indexes.
metadata:
  author: Permit Automation Suite
  version: 1.0.0
  sources:
    - https://x.com/treg_ai/status/2128807264320696621
    - https://treg.to/rea-seo
---

# Free reverse-engineer SEO

The free check is one phrase, one search, and the page Google puts first. Record that page's title and the answer written on it. Stop there.

Historical traffic, backlink maps, and AI-mention indexes are the paid half. Do not collect them. Do not call Treg, Ahrefs, or Semrush, and do not open those products to fill the gap.

## When to run it

The user has a phrase a person would type, or a page they want to rank for that phrase. One phrase per run. If they hand you a domain and ask what "works," ask which phrase. A domain is not a phrase.

## Steps

1. Search the phrase on Google the way a person would. Use ordinary web search. Ignore ads, map packs, and the AI overview as the result. The result is the first organic web page.
2. If that page is ours, say so, then take the next organic page that is a competitor.
3. Open the page. Read it. Do not skim a search-result snippet and call that the answer.
4. Record four fields, and nothing else:
   - the phrase
   - the page URL
   - the title (the result title, and the page's `<title>` if it differs)
   - the answer written on the page: the sentences on that page that respond to the phrase, copied into the note and attributed to the URL

Write the note to `seo/reverse-engineer/<phrase-slug>.md`:

```markdown
# [phrase]

Searched: YYYY-MM-DD
URL: https://...
Title: ...
Answer on the page:
> ...

Not collected: historical traffic, backlinks, AI-mention indexes.
```

## After the note

The note is research. It is not our page. Do not paste the competitor's answer onto our site. When the user wants a page of our own, use the `aeo` skill: plain sentences, the words they searched, written by us.

## Do not

- Call Treg, Ahrefs, or Semrush
- Estimate visits, keyword difficulty, or backlinks
- Ask an assistant which brands it "mentions" and treat that as data
- Copy the competitor page onto our site
- Run a second phrase in the same note
