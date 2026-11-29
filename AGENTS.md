# Innait GitHub Pages

- The production site is https://innait.ai. Innait is the company; DOPPEL is the product. The root homepage
  (index.html) is the DOPPEL storefront: one self-contained file, no build step. Its art is
  assets/doppel/print.svg, its fonts are self-hosted in assets/fonts/ (OFL licenses alongside), and
  og-image.png is its share card. field-sheet/index.html is the public printable wallet worksheet.
  check/index.html and assessment/index.html are separate legacy entry points with their own audiences and
  navigation; assets/innait-editorial.css and the WebP art in assets/ belong to those older pages.
- The design source is the DOPPEL design study and brief in derekduenas/doppel under docs/design/. Read them
  before changing the homepage's structure or visual system.
- Pull the latest main before editing. Coordinate ownership of index.html with other editors and inspect any
  newer remote commits before integrating. A push to main publishes through GitHub Pages.
- Keep the visual system in the homepage's CSS variables: gallery black (--bg), bone-white type (--ink),
  graphite rules (--line) and one burnt-orange accent (--accent). Instrument Sans for the wordmark, headlines
  and text; IBM Plex Mono only for market data, prices, times, addresses and small labels. Square corners,
  thin rules, no extra accent colors, gradients, cards or decorative motion. Motion runs once on page load
  and briefly on selection, and respects reduced motion. The DOPPEL mark is the two-stroke D (bone and
  accent); the INNAIT wordmark appears as the maker credit in the footer and must not be redrawn.
- Show observations, inferences, unknowns and measured results as distinct claims. Label synthetic and
  historical examples. The Threshold entry playbook and its paper replay are synthetic; never show P&L or
  performance for them. Publish only approved research status, dates and receipts, and keep the registry
  inclusive of failures and abstentions. No trading or return claims without supporting evidence. DOPPEL is a
  research tool: no investment advice, and plans are labeled proposed until pricing is approved.
- Plans have no checkout. Every plan button joins the waitlist with its tier preselected. Use the one-email
  waitlist forms (hero and #join) and their existing FormSubmit destination. The page calls FormSubmit only
  when served from innait.ai; on any other host it shows a labeled preview confirmation and sends nothing.
  Confirm receipt only on an explicit success response. Keep email addresses and other personal data out of
  analytics. The event queue and local counters do not implement hosted reporting.
- Test submissions by intercepting the FormSubmit URL in a browser test. Payloads should be checked for
  recipient flow, validation, retry, tier and confirmation. Avoid using visitor data or sending unsolicited
  production test emails.
- Before publishing, verify at 320, 390, 768, 1024 and 1440 CSS pixels. Check the four replay quotes and the
  result screen, the rules download, plan buttons preselecting the tier, the sticky CTA, keyboard access,
  confirmation and failures, and link targets. After authorized publication, verify the deployed HTML,
  visual flow and asset links.
