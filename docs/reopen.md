# Reopen the preferences

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

Visitors need a way back to their choice on every page. A link, a menu item or the floating button opens the preferences, and the [API](api.md#open-the-preferences) does the same from a script.

## Links

Any link to `#silvertrail` opens the preferences, and so does any element with `data-silvertrail-open`:

```html
<a href="#silvertrail">Privacy settings</a>
<button type="button" data-silvertrail-open>Privacy settings</button>
```

Put one in the footer, so it is on every page.

The `silvertrail/reopen` snippet prints such a link:

```php
<?php snippet('silvertrail/reopen') ?>
<?php snippet('silvertrail/reopen', ['text' => 'Cookie settings']) ?>
```

## Floating button

The floating button sits in a bottom corner of every page without such a link, or of every page.

It is off by default. With `floating_button` set to `'auto'`, it shows on pages without a link to `#silvertrail`. `'always'` shows it next to a link too, and `floating_position` picks the left or the right corner.

The Panel's Banner section turns it on too. The `silvertrail.reopenIcon` hook swaps its icon for inline SVG or an `<img>`, and the button keeps its label for screen readers. Other markup is stripped:

```php
'hooks' => [
	'silvertrail.reopenIcon' => function (string $icon) {
		return '<img src="/assets/images/privacy.svg" alt="">';
	},
],
```

[Your own stylesheet](styling.md#your-own-stylesheet) styles it through `.silvertrail-reopen`, `.silvertrail-reopen--left` and `.silvertrail-reopen--right`.
