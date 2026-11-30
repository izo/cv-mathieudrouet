---
name: site-search
description: Full-text search over every public page of Mathieu Drouet — CV, served by Cloudflare Search for Agents at /.well-known/search. Returns the most relevant passages as Markdown, not a generated answer.
version: 1.0.0
---

# Mathieu Drouet — CV — Site Search

Use this skill to find the pages of https://cv.drouet.io that answer a question, then read
them. The endpoint retrieves passages; it does not write an answer for you.

## Endpoint

```
GET https://cv.drouet.io/.well-known/search?q={query}
```

`q` is required (a request without it returns 400). Keywords or a
natural-language question both work.

The same endpoint accepts the HTTP `QUERY` method, with the search in the
body as `text/plain`, or as `application/json` with a `q` field:

```sh
curl --get "https://cv.drouet.io/.well-known/search" --data-urlencode "q=your question"
curl -X QUERY "https://cv.drouet.io/.well-known/search" \
  -H "Content-Type: application/json" -d '{"q":"your question"}'
```

## Response

Markdown, not a generated answer: a `# Search results for: "…"` heading,
then one `## <indexed document path> (score: …)` section per match, holding the
retrieved passage. The path is the document as indexed, not a page URL.

The CV itself is also published whole as Markdown: `/cv.md` (French) and
`/en/cv.md` (English).

## Scope

The index is built by Cloudflare's crawler from the public site. Access to the
endpoint follows the site's bot management, AI Crawl Control and WAF settings.

## Reference

https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
