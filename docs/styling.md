# Style the banner

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

The banner takes its colours, corners and buttons from the `design` option. For anything beyond that, change single values in the `silvertrail.design` hook, or let an AI assistant write `site/silvertrail/silvertrail.css`. The layers stack up in this order, and the later one wins.

The last section of this file is the brief for that assistant.

## From the theme

Kirby has no `theme.json`, so the `design` option takes its place, with the token names below, such as `['background' => '#101820', 'text' => '#f5f5f5', 'accent' => '#ffcc00']`. A dark background makes the banner dark, and Silvertrail picks a readable text colour for an accent without one. When `appearance` is set against the option's background, Silvertrail puts the option's lightest or darkest colour behind and swaps the accent with its text when the buttons would be hard to see.

## Single values

Set your own values with the `silvertrail.design` hook. It receives the values for the chosen appearance and the appearance itself, `light` or `dark`, and its result is final:

```php
'hooks' => [
	'silvertrail.design' => function (array $design, string $mode) {
		$design['accent'] = $mode === 'dark' ? '#ff8a80' : '#c62828';
		$design['radius'] = '0.25rem';
		return $design;
	},
],
```

The values are `background`, `text`, `muted`, `line`, `accent`, `on-accent`, `radius`, `button-padding` and `button-weight`, each a `--silvertrail-<key>` custom property.

A hex `accent` without its own `on-accent` gets black or white text, whichever reads better. Values with quotes, semicolons, braces or angle brackets are dropped.

## Your own stylesheet

To change more than these values, add `site/silvertrail/silvertrail.css`. Silvertrail prints it after its own styles and the hook's values, so a rule with the same selector wins. With `load_css` turned off, it is the whole stylesheet, and `assets/silvertrail.css` in the plugin folder is the place to start from.

An AI assistant writes these rules best:

1. `kirby silvertrail:styling-brief` prints the brief with this site's layout, tokens and current file. Paste it into an AI assistant and describe the look you want at its end, or add a screenshot of the site.
2. The assistant answers with one CSS block. Save it as `site/silvertrail/silvertrail.css`.
3. Check the centred banner, the box and the bar at the top and the bottom, with and without a required choice, the preferences view behind Choose, every appearance, an embed placeholder, the reopen button, a 320px wide screen and the keyboard. The Leak check in the Panel should list no new connection.

## Templates

To change the markup, copy a template from the plugin's `templates/` folder to `site/silvertrail/`.

Keep every `data-silvertrail-*` attribute, because the script finds the parts through them. Keep `has-background has-text-color` on every button too, because some themes colour every other button with their own. The embed's placeholder also keeps its empty `<template>`, which Silvertrail fills with the embed. Silvertrail writes the embed's size into the `style` attribute of the element with `data-silvertrail-embed`, as `--silvertrail-embed-width`, `--silvertrail-embed-height` and `--silvertrail-embed-ratio`. [Embeds](services.md#the-placeholders-size) shows where it comes from.

Each template receives `$args`:

| Template | `$args` |
| --- | --- |
| `banner.php` | `layout` (`modal`, `box` or `bar`), `position` (`top` or `bottom`, for the bar), `appearance`, `trail` (bool), `groups` (each with `name`, `description`, `locked` and its `services`), `texts`, `privacy_url`, `imprint_url` |
| `embed.php` | `service` (the ID), `name`, `texts`, `theme` (the appearance), `actions` (the [extra buttons](services.md#more-buttons-on-the-placeholder), each with `label` and `grant`, the service IDs it allows, or an empty list for a button that opens the preferences) |
| `reopen-button.php` | `label`, `appearance`, `mode` (`auto` or `always`), `position` (`left` or `right`), `icon` (the floating button's icon) |

`texts` holds every [text key](texts.md#text-keys) in the visitor's language.

## Brief for the AI

You write `silvertrail/silvertrail.css` for Silvertrail, a cookie consent banner for WordPress. The banner already takes its colours, corners and buttons from the theme, so change only what the site owner asks for.

Reply with the complete file in one `css` code block that starts with `/* silvertrail/silvertrail.css */`, and nothing else. If the site already has the file, return all of it with your changes.

### Tokens

Set tokens first, on `.silvertrail, .silvertrail-embed, .silvertrail-reopen`. Write rules only for what no token covers.

- `--silvertrail-background`, `--silvertrail-text`: the banner, the embed placeholder and the reopen button
- `--silvertrail-muted`, `--silvertrail-line`: secondary text and borders, mixed from text and background
- `--silvertrail-accent`, `--silvertrail-on-accent`: buttons and their labels, switches, focus outlines
- `--silvertrail-radius`, `--silvertrail-button-padding`, `--silvertrail-button-weight`: corners and buttons
- `--silvertrail-width`, `--silvertrail-gutter`: width and inner padding of `.silvertrail`

### Classes

```
.silvertrail                        <dialog>, plus .silvertrail--modal (centred), .silvertrail--box (corner), or .silvertrail--bar with .silvertrail--top or .silvertrail--bottom
  .silvertrail__inner
    .silvertrail__title
    .silvertrail__view              entrance view, then the preferences view
      .silvertrail__text
      .silvertrail__note
      .silvertrail__groups > .silvertrail__group
        .silvertrail__switch > input + .silvertrail__group-name
        .silvertrail__group-text
        .silvertrail__details > summary + .silvertrail__services > .silvertrail__service
          .silvertrail__switch > input + .silvertrail__service-name
          .silvertrail__info        <dl>
      .silvertrail__link.silvertrail__save
      .silvertrail__trail > .silvertrail__trail-title + .silvertrail__trail-list (or .silvertrail__trail-none), again for what it held back
    .silvertrail__footer > .silvertrail__actions
      .silvertrail__button          Accept all
      .silvertrail__button          Only essential
      .silvertrail__link            Choose
    .silvertrail__legal > a
  .silvertrail__close
.silvertrail-embed > .silvertrail-embed__inner > .silvertrail-embed__text, .silvertrail-embed__button, .silvertrail-embed__remember, .silvertrail-embed__actions > .silvertrail-embed__action
.silvertrail-reopen                  floating button, plus .silvertrail-reopen--left or .silvertrail-reopen--right
```

### Rules

- Accept all and Only essential must look identical. Style both through `.silvertrail__button`, and never tell them apart with `[data-silvertrail-action]`, an ID, `:first-child`, `:nth-child()` or `order`.
- Select only these classes, plus `[data-silvertrail-appearance="light|dark"]` to scope colours to the appearance the site owner picked.
- Load nothing: no `@import`, no `@font-face`, no `url()`. A consent banner must not contact anyone before a choice. Use the theme's presets, `var(--wp--preset--color--<slug>)` and `var(--wp--preset--font-family--<slug>)`.
- Contrast meets WCAG AA: 4.5:1 for text and button labels, 3:1 for borders and focus outlines. Keep every focus outline visible.
- Never hide, fade or clip content, and keep text at 0.875rem or larger. When you set `display` on a class, also set `[hidden] { display: none }` for it.
- Keep `display`, `position` and `z-index` of `.silvertrail`, `.silvertrail--box`, `.silvertrail--bar` and `.silvertrail-reopen`. Move the box or the reopen button with `inset`.
- Below 30rem the defaults dock `.silvertrail` to the bottom edge at full width with `inset: auto 0 0; width: 100%; max-width: none; margin: 0`, round only its top corners and set the gutter to `1rem`. The bar's entrance view keeps its own edge. The buttons take a row each, and `.silvertrail__save` the full width. The chevron of `.silvertrail__details summary` moves under the checkbox, and the service cards below it take the full width. `.silvertrail__info` stacks each label above its value. Repeat any change to these inside `@media (max-width: 30rem)`.
- The bar's entrance view lays out `.silvertrail__inner` as a grid with the areas `title`, `text`, `choose`, `legal`, `accept` and `reject`, and sets `.silvertrail__footer` and `.silvertrail__actions` to `display: contents`. From 48rem the buttons sit on the right. Its preferences view is the same card as the other layouts. Keep these rules when you restyle the bar.
- `.silvertrail-embed` takes the size of its embed from `--silvertrail-embed-width`, `--silvertrail-embed-height` and `--silvertrail-embed-ratio`, which Silvertrail sets on each placeholder. Keep `box-sizing: border-box; width: min(var(--silvertrail-embed-width, 100%), 100%); min-height: var(--silvertrail-embed-height, 0); aspect-ratio: var(--silvertrail-embed-ratio, 16 / 9)` on it, so the page does not move when an embed loads.
- A few defaults pair a class with an element, such as `.silvertrail a`, `.silvertrail__switch input[type="checkbox"]` and `.silvertrail__details summary`. Override them with the same selector.
- The marker of `.silvertrail__details summary` is its `::before`, a chevron drawn with borders in `currentColor`. On hover, buttons mix 15% of `--silvertrail-on-accent` into the accent, and links, `.silvertrail__link` and `.silvertrail-embed__action` thicken their underline. `.silvertrail__save` is an outlined button. Hover and press take the button colours from the tokens again, against themes that restyle every button, so change button colours through the tokens.
- Put motion inside `@media (prefers-reduced-motion: no-preference)`. Never use `!important`.
