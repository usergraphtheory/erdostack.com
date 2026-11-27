# erdostack.com

Source for [erdostack.com](https://erdostack.com), the landing page for
[erdostack](https://github.com/usergraphtheory/erdostack): graph skills for coding agents.

- `public/index.html` is the page. One file, fonts embedded, no build step.
- `public/zh/index.html` is the same page in Simplified Chinese, kept as its own file. It is a translation: when the English page changes, change this one too. Chinese text uses the reader's system fonts (Song for text, Kai where the English page uses italics), so no Chinese font is embedded.
- `public/og.png` is the social share image. The favicon files, `robots.txt` and `sitemap.xml` sit beside it.
- `public/llms.txt` is the same facts in plain text for language models: status, official sources, install commands.
- `public/404.html` is served for any path that does not exist.
- `public/_redirects` holds three short links: `/github`, `/npm` and `/pypi`.
- `public/1390f292dcfb5f2738a41b16c2c456dc.txt` is the [IndexNow](https://www.indexnow.org) key. It is public by design. It proves to Bing, Yandex, Naver, Seznam and Yep that a change notice for this site came from the site.
- `public/_headers` sets a content security policy that blocks every third-party load.
- `wrangler.jsonc` deploys `public/` to Cloudflare Workers as static assets.

The page loads nothing from any other server. Its only extra request is its own favicon. If you find another, open an issue.

## Telling search engines about a change

Google and Bing read `sitemap.xml`; update its `lastmod` dates. For the IndexNow engines, open this address once after a deploy, with the changed page in `url`:

```text
https://api.indexnow.org/indexnow?url=https://erdostack.com/&key=1390f292dcfb5f2738a41b16c2c456dc
```

The skills live in [the main repository](https://github.com/usergraphtheory/erdostack), not here.
