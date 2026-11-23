# erdostack.com

Source for [erdostack.com](https://erdostack.com), the landing page for
[erdostack](https://github.com/usergraphtheory/erdostack): graph skills for coding agents.

- `public/index.html` is the whole site. One file, fonts embedded, no build step.
- `public/_headers` sets a content security policy that blocks every third-party load.
- `wrangler.jsonc` deploys `public/` to Cloudflare Workers as static assets.

The page makes no network requests. If you find one, open an issue.

The skills live in [the main repository](https://github.com/usergraphtheory/erdostack), not here.
