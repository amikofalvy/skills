# Changelog

## 2026-12-02 — first version
Built while migrating the README of `theOrakle/mill` (theOrakle/mill#14) to the Marketplace. Andrew Mikofalvy made the request in a Claude Code session, 2026-12-02. The session is machine-local and kept in no repository.

Facts drawn, read 2026-12-02/03:
- home-assistant.io/integrations/marketplace
- contributors.home-assistant.io/marketplace: the integrations and catalog guides, the repository-structure and hacs-json references, and the 2026-11-25 blog post on README exclude markers
- `home-assistant/frontend` `src/translations/en.json` (`ui.panel.marketplace`)
- `home-assistant/my.home-assistant.io` `redirect.json`
- `hacs/frontend` `src/localize/languages/en.json`

Community practice was sampled from READMEs that already use the markers and link, for example `andrew-codechimp/HA-Battery-Notes` and `bramstroker/homeassistant-powercalc`.

Before release, an agent with no prior context tested it on two READMEs: the pre-migration `theOrakle/mill` (an integration outside the catalog whose domain collides with a built-in one) and `kalkih/mini-graph-card` (a card in the catalog). Its findings revised the restart, `config_flow_start`, catalog, lifecycle and verification guidance. The report is machine-local and kept in no repository.
