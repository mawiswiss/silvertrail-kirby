# Texts

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

Every word the banner, the placeholders and the floating button show is a text with a key, and a site changes them where its platform keeps them.

## Where texts come from

The banner speaks English and German. A translation for another language, or other words, goes into `site/silvertrail/texts-{language}.json`, else `site/silvertrail/texts.json` for every language. The Panel's Texts section and the config's `texts` option, keyed by language code such as `de`, change single texts, and the `silvertrail.translation` and `silvertrail.texts` hooks have the last word.

```json
{
	"title": "Datenschutz",
	"accept_all": "Alle akzeptieren",
	"embed_remember": "%s immer zulassen"
}
```

An empty text keeps the one below it. `embed_text` and `embed_remember` keep exactly one `%s`, where the service name goes.

`kirby silvertrail:validate` names a key that is not a Silvertrail text.

## Text keys

| Key | English source |
| --- | --- |
| `title` | Privacy settings |
| `intro` | We use cookies and similar technologies. Some are needed for this site to work. Everything else only runs if you agree. |
| `accept_all` | Accept all |
| `reject_all` | Only essential |
| `preferences` | Choose |
| `preferences_intro` | Choose what may run on this site. You can change it at any time. |
| `save` | Save choices |
| `close` | Close |
| `provider` | Provider |
| `purpose` | Purpose |
| `cookies` | Cookies |
| `expiry` | Lifetime |
| `privacy_url` | Privacy policy |
| `privacy_link` | Privacy policy |
| `imprint_link` | Imprint |
| `embed_text` | This content comes from %s. Loading it tells them about your visit. |
| `embed_load` | Load content |
| `embed_remember` | Always allow %s |
| `reopen` | Privacy settings |
| `gpc` | Your browser sends Global Privacy Control, so only essential services run unless you allow more here. |
| `trail_title` | Loaded on this page |
| `trail_held` | Held back on this page |
| `trail_unknown` | not listed here |
| `trail_none` | Nothing from other sites. |

`privacy_url` labels the link in a service's details, and `privacy_link` the site's own privacy policy under the banner. `reopen` is the floating button's label for screen readers.

The services' and groups' own names and descriptions are not texts. They come from the [config](services.md).
