# Settings

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

Settings decide how the banner looks and behaves and what Silvertrail keeps, and code can set every one of them.

## Set in code

The settings go into the config under their own names, and the config wins over the Panel. The Panel locks a field that the config sets and shows the value from code.

```php
'mawiswiss.silvertrail' => [
	'expiry_months' => 12,
	'records'       => true,
],
```

| Key | Values | Default |
| --- | --- | --- |
| `enabled` | bool. Turned off, Silvertrail adds nothing to the site: no banner, no blocking, none of its tags. | `true` |
| `layout` | `'modal'` (a dialog in the middle), `'box'` (the bottom right corner) or `'bar'` (across the page) | `'modal'` |
| `bar_position` | `'top'` or `'bottom'`, the edge the bar sits on | `'top'` |
| `require_choice` | bool. Turned on, the banner stays until the visitor chooses. Turned off, the close button, a click outside or Escape closes it without storing anything. `'modal'` always dims the page, and so does `'bar'` while it shows the preferences as the same centred dialog. `'box'` and the bar itself dim it only while a choice is required. `null` requires a choice for `'modal'` only. | `null` |
| `trail` | bool. The preferences list what the page held back and loaded. | `true` |
| `records` | bool. Keeps a [record](records.md) of each decision. | `false` |
| `expiry_months` | 1 to 13, how long the choice lasts in the browser | `6` |
| `gpc` | bool. [Global Privacy Control](consent-signals.md#global-privacy-control) counts as "only essential". | `true` |
| `webmcp` | bool. Offers agents the [WebMCP](agents.md#webmcp) tools in browsers that support WebMCP. | `true` |

| Key | Values | Default |
| --- | --- | --- |
| `appearance` | `'light'` or `'dark'`. The default `'theme'` follows the site's own colours. | `'theme'` |
| `floating_button` | `'never'`, `'auto'` for pages without a link to `#silvertrail`, or `'always'` | `'never'` |
| `floating_position` | `'left'` or `'right'`, the bottom corner of the floating button | `'left'` |
| `load_css` | bool. Turned off, [your own stylesheet](styling.md#your-own-stylesheet) is the whole stylesheet. | `true` |
| `retention_days` | 30 to 3650, how long records are kept | `365` |
| `webmcp_tokens` | list of WebMCP origin trial tokens, printed in the page head until they expire | `[]` |

An unknown key or an invalid value is reported, and an invalid value falls back to the nearest valid one, or to the default.

`kirby silvertrail:validate` names them. A setting the Panel left at its default follows a new default in a later version. `kirby silvertrail:settings` lists every value and whether it comes from `code`, `panel` or `default`. `appearance` also takes any other value, which then follows the `design` option's background.

## In the admin

The Panel gets a Privacy tab once the site's blueprint, `site/blueprints/site.yml`, adds it:

```yaml
tabs:
  content:
    sections:
      pages:
        type: pages
  silvertrail:
    extends: silvertrail/tab
```

The tab holds the decisions, in five sections that each start with a short introduction:

- **Banner:** whether Silvertrail runs, light or dark, the layout, whether a visitor must choose first, the floating button, and the privacy and imprint pages.
- **Trackers:** one field per tracker preset. Its ID turns the tracker on, and an empty field leaves it off.
- **Embeds:** a switch each for YouTube, Vimeo and Google Maps, on until an editor turns it off. A service the config adds to their group, External media, is listed with them and locked.
- **Consent:** the revision with **Ask everyone again**, how long a choice lasts, Global Privacy Control, the trail, consent records and WebMCP.
- **Texts:** every text of the banner, in each language.

A field left empty keeps its default, which its help names. No field shows or hides another, so nothing moves while an editor works. Saving the tab keeps what the Panel had stored for a field the config sets, so that returns once the config lets go. Cards at the top count the services, say whether and how the banner shows, count the mistakes in the config and link to the Leak check. The side column lists those mistakes, the services by group and the honour licence. Kirby empties its page cache when the tab is saved, so the next visitor gets the change.

## Keys of this platform only

| Key | Default | What it does |
| --- | --- | --- |
| `privacy` | empty | The privacy policy, as a page ID or a URL. The banner links it, and Silvertrail's own service names it. Without it, the page picked in the Panel counts. |
| `imprint` | empty | The imprint, as a page ID or a URL. Without it, the page picked in the Panel counts. |
| `locale` | `'en'` | The language of a site without Kirby languages. A multi-language site uses the current language. |
| `revision` | `0` | The lowest consent revision. Silvertrail counts the revision itself, so set it only when `data_root` was lost, to the last revision the Panel showed. See [Asking again](api.md#asking-again). |
| `texts` | empty | Texts by language code, such as `de`, with the keys from [Texts](texts.md). |
| `gpc_since` | none | The date Global Privacy Control applies from, as `YYYY-MM-DD`, for `/.well-known/gpc.json`. |
| `data_root` | `site/logs/silvertrail` | The folder that keeps the consent records and the revision counter. Keep it across deploys. |
| `design` | empty | The site's design tokens by name, such as `['background' => '#101820', 'text' => '#f5f5f5', 'accent' => '#ffcc00']`. See [Style the banner](styling.md). |

