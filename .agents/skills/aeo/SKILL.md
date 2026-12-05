---
name: aeo
description: Writes the answer in plain sentences on the page, using the words the person searched, and allows the OpenAI, Claude, and Perplexity search crawlers in robots.txt. Use when the user asks for AEO, answer-engine optimization, AI search citations, ChatGPT or Perplexity visibility, or a robots.txt change for those crawlers. After the site is public, Bing Webmaster Tools AI Performance is the free citation check. Does not call Treg, Ahrefs, or Semrush.
metadata:
  author: Permit Automation Suite
  version: 1.0.0
  sources:
    - https://x.com/ShenyuanNext/status/2128661841849299290
    - https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
    - https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers
    - https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
    - https://developers.openai.com/api/docs/bots
    - https://support.claude.com/en/articles/8896518
    - https://docs.perplexity.ai/guides/bots
    - https://developers.google.com/search/docs/fundamentals/seo-starter-guide
---

# AEO

Write the answer in plain sentences on the page, using the words the person searched, and allow the OpenAI, Claude, and Perplexity crawlers in robots.txt. Bing AI Performance is the free citation check after the site is public.

Do not call Treg, Ahrefs, or Semrush. Do not buy a mention index.

## Write the page

One phrase, one page. Put the phrase in the title and the H1 in ordinary language, then answer it in the first sentences. Those sentences have to make sense if someone reads only them.

Use the words the person searched. Write for that person, not a keyword list. A second heading may add a fact the phrase needs. Do not invent a new URL for every small rewording of the same question.

Keep the answer in the HTML, not only in an image, a PDF, or a collapsed tab. A heading should say what the next sentences answer.

The page still has to be a page Google can index. An answer nobody can crawl cannot be cited.

## robots.txt

Search crawlers and training crawlers are separate switches. Allow the search crawlers. Do not block them with a blanket `Disallow: /`.

```
User-agent: OAI-SearchBot
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: Claude-User
Allow: /

User-agent: PerplexityBot
Allow: /
```

- `OAI-SearchBot` is the OpenAI crawler for ChatGPT search. `GPTBot` is the training crawler. Leaving `GPTBot` disallowed does not by itself remove a page from ChatGPT search.
- `Claude-SearchBot` indexes for Claude search. `Claude-User` is the fetch Claude makes when a person asks. `ClaudeBot` is the training crawler.
- `PerplexityBot` is the crawler for Perplexity search results. `Perplexity-User` is a user fetch and generally ignores robots.txt, so this file cannot block it.

If `User-agent: *` already disallows the site, the groups above have to name those agents and allow the public pages. Do not remove a disallow that protects a private path. Google's own crawl still has to be allowed for the pages you want in Google.

## Check citations for free

After the site is public and verified in Bing Webmaster Tools, open AI Performance. That report is the free citation check: total citations, which of your URLs were cited, and the grounding queries those answers used. It does not rank you, and it is not a backlink index.

Use it to see whether the page you wrote is being cited, and whether the grounding query matches the phrase on the page. If a page is indexed and rarely cited, rewrite the sentences so the answer is clearer. Do not add a paid mention tool.

Google's generative AI report in Search Console is the matching check on the Google side, once the property is verified. Google does not read an `llms.txt` file for this. Do not spend the task creating one.

## Do not

- Call Treg, Ahrefs, or Semrush
- Treat an AI chat transcript as a citation report
- Hide the answer behind a login
- Copy an official guide or a competitor page onto the site
- Publish a pile of near-duplicate pages to chase every wording of one question
