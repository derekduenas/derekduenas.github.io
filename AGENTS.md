# Innait GitHub Pages

- The production site is https://innait.ai. The root homepage is the DOPPEL landing page in index.html, with responsive WebP art in assets/.
  field-sheet/index.html is the public printable wallet worksheet. check/index.html and assessment/index.html
  are separate legacy entry points with their own audiences and navigation.
- Pull the latest main before editing. The homepage has inline HTML, CSS, and
  JavaScript and needs no dependencies or build step. Coordinate ownership of
  index.html with other editors and inspect any newer remote commits before
  integrating. A push to main publishes through GitHub Pages.
- Keep the visual system in the existing CSS variables. Use the dark research
  interface, lime for actions and meaningful data, light paper for the report,
  and native HTML for form, navigation, and disclosure controls. Check mobile
  and desktop keyboard focus, layouts, and reduced-motion behavior.
- Show observations, hypotheses, and measured results as distinct claims.
  Clearly label illustrative data. Publish only approved research status,
  dates, and receipts. A paper result is hypothetical. Keep the registry
  inclusive of published failures and abstentions. No trading or return claims
  without supporting evidence.
- Use the one-email early-access form and its existing FormSubmit destinations.
  Confirm receipt only on an explicit success response. Optional preferences
  are submitted after signup and have an independent success state. Keep email
  addresses and other personal data out of analytics. The event queue and
  local counters do not implement hosted reporting.
- Test submissions by intercepting the FormSubmit URL in a browser test. Payloads
  should be checked for recipient flow, validation, retry, and confirmation.
  Avoid using visitor data or sending unsolicited production test emails.
- Before publishing, verify at 320, 390, 768, 1024, and 1440 CSS pixels.
  Check the three example verdicts, calculator bounds, sticky CTA, keyboard
  access, confirmation and failures, and link targets. After authorized
  publication, verify the deployed HTML, visual flow, and asset links.
