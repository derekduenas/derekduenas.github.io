# Innait GitHub Pages

- The production site is https://innait.ai. The root homepage is the DOPPEL landing page in index.html: one
  self-contained file with no images. og-image.png is its share card. The WebP art and innait-editorial.css
  in assets/ belong to the older pages. field-sheet/index.html is the public printable wallet worksheet. check/index.html and assessment/index.html
  are separate legacy entry points with their own audiences and navigation.
- Pull the latest main before editing. The homepage has inline HTML, CSS, and
  JavaScript and needs no dependencies or build step. Coordinate ownership of
  index.html with other editors and inspect any newer remote commits before
  integrating. A push to main publishes through GitHub Pages.
- Keep the homepage's visual system in its CSS variables: a dark violet-black ground (--ink), brand lime
  #C8F060 (--yes) as the only accent at rest, pink (--no) only for a wrong call and amber (--wait) only for
  missing data. Headlines use Syne, body text and all numerals use Hanken Grotesk. The INNAIT wordmark is
  inline SVG (Syne 800, lime "AI"); do not redraw or replace it. Keep the page calm: one background glow,
  panels only for the game and the calculator, no extra accent colors, cards, or decorative motion.
  Use native HTML for form, navigation, and disclosure controls. Check mobile and desktop keyboard focus,
  layouts, and reduced-motion behavior.
- The hero game replays three illustrative cases (trigger, near miss, missing data) and scores whether the
  visitor read the rule correctly. It must never score, imply, or celebrate money made or lost.
- Show observations, hypotheses, and measured results as distinct claims.
  Clearly label illustrative data. Publish only approved research status,
  dates, and receipts. A paper result is hypothetical. Keep the registry
  inclusive of published failures and abstentions. No trading or return claims
  without supporting evidence.
- Use the one-email signup forms (hero, game result, footer) and their existing FormSubmit destinations.
  The page only calls FormSubmit when served from innait.ai; on any other host it shows a labeled preview
  confirmation and sends nothing.
  Confirm receipt only on an explicit success response. Optional preferences
  are submitted after signup and have an independent success state. Keep email
  addresses and other personal data out of analytics. The event queue and
  local counters do not implement hosted reporting.
- Test submissions by intercepting the FormSubmit URL in a browser test. Payloads
  should be checked for recipient flow, validation, retry, and confirmation.
  Avoid using visitor data or sending unsolicited production test emails.
- Before publishing, verify at 320, 390, 768, 1024, and 1440 CSS pixels.
  Check the three game cases and the result screen, calculator bounds, sticky CTA, keyboard
  access, confirmation and failures, and link targets. After authorized
  publication, verify the deployed HTML, visual flow, and asset links.
