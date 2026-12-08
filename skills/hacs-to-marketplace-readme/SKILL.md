---
name: hacs-to-marketplace-readme
description: "Rewrite the install, update and removal instructions in a Home Assistant community repository's README (custom integration, dashboard card/plugin, theme or template macro) from HACS wording to the built-in Home Assistant Marketplace that replaced HACS in Home Assistant 2026.11. Covers the My Home Assistant marketplace_repository button, Settings > Marketplace > Add from link steps, the ha-marketplace:exclude markers, a collapsed HACS section for older versions, the warning for custom integrations that replace a built-in one, and verifying the result. Use when a README, info.md or docs page still says HACS, Custom repositories, HACS > Integrations or hacs_repository, or when asked to migrate, modernize or fix Home Assistant install docs."
---

# Migrate a Home Assistant README from HACS to the Marketplace

Home Assistant 2026.11 replaced HACS (the Home Assistant Community Store, which was itself a custom integration) with the built-in **Marketplace**, under **Settings** → **Marketplace**. The catalog (`hacs/default`) and `hacs.json` stay the same. Content installed through HACS migrates on its own at startup. New users, though, follow READMEs that send them to a HACS sidebar entry and a *Custom repositories* dialog that no longer exist.

This skill rewrites those instructions so they match the current screens and still work for people on older versions. The result is a README diff, plus any other page in the repository that repeats the steps, checked against the live UI strings and links.

## Assumptions

- **Network access to GitHub and my.home-assistant.io.** You need it to fetch the facts below. Without it, write the change but report every label and link as unverified.
- **`curl` is enough.** Every source below is a plain HTTPS file. The `gh` CLI is a convenience, not a requirement.
- **What you commit, push or post follows the repository's own conventions** and the user's instructions. This skill only covers what the docs should say.

## Sources of truth

The facts in this skill are as of December 2026, and the Marketplace interface is still changing. Before you write anything, check what you quote against these sources:

| What | Where |
|---|---|
| User flow, and the "Coming from HACS" notes | https://www.home-assistant.io/integrations/marketplace/ |
| Publisher guidance: README, the link to your repository, the catalog | https://contributors.home-assistant.io/marketplace/ (guides → *Get into the catalog*; reference → *Repository structure*) |
| Exact UI labels | https://raw.githubusercontent.com/home-assistant/frontend/dev/src/translations/en.json, keys under `ui.panel.marketplace` (`dev` can run ahead of the released version) |
| My links and their fallbacks | https://raw.githubusercontent.com/home-assistant/my.home-assistant.io/main/redirect.json |
| HACS labels, for the legacy section | https://raw.githubusercontent.com/hacs/frontend/main/src/localize/languages/en.json |

Check every bolded label you write against these sources. Never write a button or field name from memory: install docs whose words don't match the screen are the problem this skill fixes.
- **Marketplace labels** are in the frontend file under key paths containing `marketplace`.
- **General labels** (**Add**, **Settings**, **Devices & services**, **Updates**) are elsewhere in the same file, so search its values, not only its keys.
- **The word "Marketplace"** is not a frontend string. The user docs confirm it.
- **Where a control sits** (a tab or an upper-right button, for example): the frontend strings don't show it. Follow the user docs.

## Workflow

### 1. Find everything that mentions HACS

Search the repository for `HACS`, `hacs.xyz`, `Custom repositories`, `hacs_repository` and `/hacsfiles/`. Look in `README.md`, `info.md`, `docs/`, issue templates and the integration's own strings.

Also look for scripts or CI that rewrite the README, for example a release script that `sed`s version numbers into it. Keep what those scripts match intact, or update them in the same change.

Sort what you find into two groups:
- **Install, update and removal steps.** These get rewritten.
- **Everything else.** For example, a shields.io *installs* badge or `hacs.json` itself. These stay.

### 2. Establish the repository's facts

Each fact changes what you write (see step 4):

- **Owner, repository and category.** Take owner and repository from the git remote. The category comes from the layout:
  - `custom_components/<domain>/` → `integration`
  - a dashboard `.js` card → `plugin`
  - `themes/` → `theme`
  - a `filename` ending in `.jinja` in `hacs.json` → `template`
- **Catalog membership.** `https://raw.githubusercontent.com/hacs/default/master/<category>` is a JSON array of `owner/repo` strings. Match it case-insensitively. In the catalog, users can find it by searching. Outside it, they add it from a link first.
- **Collision with a built-in integration** (integrations only). Read `domain` from `custom_components/<domain>/manifest.json`. Then check whether `homeassistant/components/<domain>` exists in `home-assistant/core` (branch `dev`). If it does, installing the custom one replaces the built-in one. The Marketplace then shows *This replaces the built-in {domain} integration* and asks the user to tick *I understand this replaces the built-in integration*. The catalog refuses such repositories, so users always add them from a link. A folder that exists on `dev` but in no release tag yet (check the latest tag too) means the collision is coming, not here: write for today's releases and tell the maintainer in the PR.
- **Minimum Home Assistant version.** Read `homeassistant` in `hacs.json`. If it is 2026.11 or later, nobody can still be on HACS, so leave the HACS section out entirely. A missing key means no minimum, so keep the section.
- **`hacs.json` present.** Without it, the Marketplace installs from a link but never updates the item. Add the file, or tell the maintainer it is missing.
- **Content the Marketplace no longer manages.** It doesn't support AppDaemon apps or `python_scripts`. Say so plainly instead of writing Marketplace steps for them.

### 3. Rewrite the install section

Start from the template below and adjust it with the table in step 4. It is for an integration outside the catalog, in an `OWNER/REPO` repository with domain `DOMAIN`.

````md
<!-- ha-marketplace:exclude-start -->
## Installation

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=OWNER&repository=REPO&category=integration)

The button opens this repository in your Home Assistant. On Home Assistant 2026.10 or older it opens HACS instead, if you have it installed.

### Marketplace (Home Assistant 2026.11 and newer)

1. Go to **Settings** → **Marketplace**. The first time, accept the community-content warning (**I understand the risks and agree** → **Continue**).
2. Select **Add from link** in the upper-right corner.
3. Enter `OWNER/REPO` under **GitHub link** and select **Add**. If you haven't connected GitHub yet, Home Assistant asks you to connect it first.
4. Open **NAME** and select **Install**.
5. Check the version and select **Install** again.
6. Continue with [Configuration](#configuration). If Home Assistant asks for a restart, restart first.

Already installed NAME through HACS? You don't need to do anything. Home Assistant moved it to the Marketplace when you updated to 2026.11, and it keeps receiving updates.

<details>
<summary>HACS (Home Assistant 2026.10 and older)</summary>

1. Open **HACS**.
2. Click the three-dot menu (⋮) in the top right corner and select **Custom repositories**.
3. Enter `https://github.com/OWNER/REPO` under _Add custom repository URL_, select **Integration** as the _Type_, and click **Add**.
4. Close the _Custom repositories_ window.
5. Search for **NAME**, open it, and click **Download**.
6. Restart Home Assistant, then continue with [Configuration](#configuration).

</details>
<!-- ha-marketplace:exclude-end -->
````

Fit the template to the README rather than the other way round:
- **Headings:** keep the README's own levels. If its sections are `#`, shift the template's headings up one level.
- **Label style:** if the README writes UI labels in italics, backticks or quotes rather than bold, use its style.
- **Existing structure:** a README that already splits installation into steps or options keeps that skeleton; put the Marketplace steps where its HACS option was.

Why the template looks like this:

- **One button covers every version.** `marketplace_repository` has `legacy_redirect: hacs_repository` in `redirect.json`, so instances on 2026.10 and older receive the HACS redirect and open HACS. Replace an existing `hacs_repository` button with this one rather than adding a second; the old one still works, but its image says HACS. Many old buttons also lack `category=` or use HACS's old `frontend` for cards (the Marketplace value is `plugin`), and the Marketplace needs to offer an unknown repository as a custom one. If the Marketplace doesn't know the repository and the link names a category, it offers to add it as a custom repository. The category in the link is lowercase.
- **The exclude markers hide only install content.** From Home Assistant 2026.12, the Marketplace hides everything between the markers on the repository's page, which already has its own **Install** button. GitHub doesn't render the comments, and older versions show the whole README. Keep configuration, usage, updating and removal *outside* the markers, because the people who just selected **Install** need them. If setup, updating or removal text sits under the install heading, put the start marker *below* that heading, so that text keeps a heading on the Marketplace page. Never put markers inside a list: they end it, and GitHub then renders the rest as a separate list. Formatters such as Prettier want a blank line after the start marker.
- **The manual-install section, if the README has one,** also goes inside the markers. Note there that a manual install gets no update notifications. A section that Marketplace users need too stays outside, for example adding a card's dashboard resource by hand in YAML mode.

Then fix the rest of the lifecycle, outside the markers. Rewrite the Updating and Removing sections where the README has them, and add them where it gives install steps but no way out:

- **Updating:** new versions appear under **Settings** → **Updates**. An integration needs a restart afterwards (the Marketplace raises a repair with a restart button). A card needs a browser reload.
- **Removing:** in the Marketplace, open the item → ⋮ → **Uninstall**. For an integration that is still set up, the Marketplace offers **Delete and uninstall**, which removes its entries, devices and entities as well. A user who deletes the last entry under **Settings** → **Devices & services** first is asked *Also uninstall {name}?* and can select **Uninstall** there. Keep the HACS ⋮ → **Remove** step, labeled for 2026.10 and older.

### 4. Adjust for the repository

| Situation | What changes |
|---|---|
| Integration with a config flow | On a first install it loads right away, so no restart is needed, and the setup page opens by itself. Otherwise the user goes to **Settings** → **Devices & services** → **+ Add integration**. Add a `config_flow_start` button outside the markers, unless the domain collides with a built-in integration: `[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=DOMAIN)` |
| Integration set up in YAML | Needs a restart after install. Say so in step 6. |
| Dashboard card (`plugin`) | No restart. Files go to `www/community`, and storage-mode dashboards get the resource automatically. Tell users to reload the browser. YAML-mode dashboards add the resource by hand at `/local/community/<repo>/<file>.js`. Old `/hacsfiles/` paths still work, but write new examples with `/local/community/`. In the HACS section the _Type_ is **Dashboard**. |
| Theme | No restart. It reloads automatically, and the user selects it in their profile. |
| Template macro | Installs to `custom_templates` and reloads automatically. Point to the usage docs. |
| Collides with a built-in integration | Add a short, visible note (a `> [!NOTE]` callout works) outside the markers. Say that installing replaces the built-in integration, that Home Assistant asks for confirmation, and who should *not* install it (anyone using the built-in one). In step 5, add the tick on **I understand this replaces the built-in integration**. Make step 6 a restart: the custom integration only takes over after one. Leave out the `config_flow_start` button, because clicked before the install it starts the built-in integration's setup. |
| In the catalog | Replace steps 2–3 with a search on the **Browse** tab. In the HACS block, replace the custom-repository steps with: open **HACS**, search for it, open it, **Download**. Keep the button. |
| `hacs.json` minimum ≥ 2026.11 | Drop the HACS `<details>` block and the "On 2026.10 or older" sentence. |
| No `hacs.json` | Add one, or flag it. Without it the Marketplace never updates the install. |

### 5. Verify

Run these before you hand the change back:

1. Check that the button image and the redirect both return HTTP 200. Then, separately, check that `https://github.com/OWNER/REPO` exists: my.home-assistant.io returns 200 for any owner and repository, so the first check only proves the redirect name is right.

   ```sh
   curl -s -o /dev/null -w '%{http_code}\n' URL
   ```

2. Render the README with GitHub's renderer, if `gh` is available, and check that callouts and `<details>` render. The output has no heading ids, so check each `#anchor` against GitHub's slug rules (lowercase, spaces to hyphens, punctuation dropped).

   ```sh
   jq -Rs '{text: ., mode: "gfm", context: "OWNER/REPO"}' README.md | gh api markdown --input -
   ```

3. Grep the result for `HACS`. Each remaining mention should be in one of these places: the button sentence, the legacy block, the migration sentence, or a step labeled for 2026.10 and older.
4. Check every bolded label against the frontend strings you fetched.

You can't run the flow on a live 2026.11+ instance from here. Report that as not verified, not as a pass.

### 6. Hand it back

A README-only change needs no version bump or release. If the change goes upstream as a pull request:

- In the body, link the contributor docs you followed.
- List what you verified and what you didn't.
- Read `CONTRIBUTING.md`, the PR template and any `AGENTS.md` first, and follow them: the base branch, title style, required template sections, AI-disclosure rules. Some repositories accept PRs only for an existing issue; open the issue first there.
- If the repository generates translated READMEs from the English one (an `i18n/` tool, for example), change only the English README and say why in the PR.
- Search the repository's issues for install confusion, including complaints about "replaces the core integration" warnings. Say *Fixes* only for an issue the change actually resolves.

## Traps

- **Don't tell HACS users to migrate.** It is automatic. Only a few things need attention, and you should mention each one only if the repository is affected:
  - custom repositories without `hacs.json`, which get no further updates
  - AppDaemon apps and `python_scripts`
  - `/hacsfiles/` resource paths in YAML dashboards
  - templates or tools that use `integration_entities('hacs')` or `hacs/` WebSocket commands
- **`render_readme` and `info.md` are ignored by the Marketplace**, which always shows the README. Leaving `render_readme` in `hacs.json` does no harm, so don't churn `hacs.json` in a docs change just to remove it.
- **Don't hide everything that is "GitHub-only."** Content inside the markers disappears for the people who just installed. Wrap only the install steps and install buttons.
