# Services and groups

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

A service is anything the site loads from another server: a tracker, a chat widget, an embed. Silvertrail holds each one back until the visitor agrees to it. Every service belongs to a group, and the banner asks per group and per service.

## Register a service

Register services under `services` in the config:

```php
'mawiswiss.silvertrail' => [
	'services' => [
		'hubspot' => [
			'group'       => 'marketing',
			'name'        => 'HubSpot',
			'provider'    => 'HubSpot, Inc.',
			'purpose'     => 'Tracks form conversions.',
			'privacy_url' => 'https://legal.hubspot.com/privacy-policy',
			'hosts'       => ['js.hs-scripts.com'],
		],
	],
],
```

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `group` | string | none, required | The group the service belongs to. A service in a group that does not exist is skipped. |
| `name` | string | the ID | The name the banner shows. |
| `provider` | string | `''` | The company behind the service, with its address. |
| `purpose` | string | `''` | What the service does, in one sentence. |
| `privacy_url` | string | `''` | The provider's privacy policy. |
| `cookies` | string | `''` | The cookies it sets, as text. |
| `expiry` | string | `''` | How long they last, as text. |
| `hosts` | list | `[]` | Hosts, or host and path, such as `google.com/maps`. Embeds from them wait behind a placeholder, and the trail and the Leak check name requests to them. |
| `google` | list | `[]` | The Consent Mode types the service grants, such as `analytics_storage`. |
| `consent` | `'required'` or `'exempt'` | `'required'` | An exempt service never needs a decision. |
| `tag_id` | string | `''` | The ID of a tracker preset, such as `GTM-XXXXXXX`. |

Scripts from a service's `hosts` wait too.

A service ID starts with a lowercase letter or a digit and goes on with lowercase letters, digits, `-` and `_`. Registering the ID of a preset, or of a service already turned on, changes only the given fields.

A host matches itself and every subdomain, so `facebook.com` also covers `www.facebook.com`. A pattern with a path, such as `google.com/maps`, matches only URLs whose path starts with it. Silvertrail strips `https://`, `//` and `www.` from each pattern.

The config always holds a service with the ID `silvertrail` in the `essential` group. It lists Silvertrail's own cookie in the banner, and code cannot remove it.

Keep the config the same on every request, because Silvertrail asks every visitor again whenever the set of services changes. A banner opens only when at least one service outside the essential and in-place groups needs consent.

## Presets

Silvertrail ships eight presets. The tracker presets print the provider's official tag once their ID is set. The embed presets start switched on.

| ID | Group | ID format | Grants in Consent Mode |
| --- | --- | --- | --- |
| `google-tag-manager` | `marketing` | Container ID, `GTM-XXXXXXX` | `ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage` |
| `google-analytics` | `statistics` | Measurement ID, `G-XXXXXXXXXX` | `analytics_storage` |
| `google-ads` | `marketing` | Conversion ID, `AW-123456789` | `ad_storage`, `ad_user_data`, `ad_personalization` |
| `linkedin-insight` | `marketing` | Partner ID, `123456` | none |
| `meta-pixel` | `marketing` | Pixel ID, `1234567890` | none |
| `youtube` | `external-media` | none | none |
| `vimeo` | `external-media` | none | none |
| `google-maps` | `external-media` | none | none |

Registering a preset's ID turns it on with its defaults, and only the given fields change:

```php
'services' => [
	'google-tag-manager' => ['tag_id' => 'GTM-XXXXXXX'],
	'youtube'            => ['cookies' => 'VISITOR_INFO1_LIVE, YSC'],
],
```

A tracker preset prints the provider's official tag, held back until consent, so the page needs no copy of its own, such as Google's gtag snippet.

To remove a service, even one turned on elsewhere:

```php
'hooks' => [
	'silvertrail.config' => function (array $config) {
		unset($config['services']['google-maps']);
		return $config;
	},
],
```

The Panel's Trackers and Embeds sections mark what the config sets, and `kirby silvertrail:services` lists every service.

## Groups

The groups are `essential`, `preferences`, `statistics`, `marketing` and `external-media`.

Add your own, or change one, under `groups` in the config:

```php
'groups' => [
	'support' => [
		'name'        => 'Support',
		'description' => 'Lets you chat with us on this page.',
	],
],
```

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | the ID | The name the banner shows. |
| `description` | string | `''` | One sentence under the name. |
| `locked` | bool | `false` | A locked group is always on. `essential` is always locked. |
| `in_place` | bool | `false` | Its services ask on their placeholder and never open the banner. `external-media` asks in place. |

| Group | Locked | Asks in place |
| --- | --- | --- |
| `essential` | yes | no |
| `preferences` | no | no |
| `statistics` | no | no |
| `marketing` | no | no |
| `external-media` | no | yes |

A group that asks in place suits embeds only. A service in it with a `tag_id` gets a warning, because the banner never prompts for it.

## The whole config

The `silvertrail.config` hook runs last, after the config's services and the Panel's presets. It receives the whole config and returns it:

```php
[
	'groups'   => [ 'essential' => [ 'name' => …, 'description' => …, 'locked' => true, 'consent_api' => 'functional', 'in_place' => false ], … ],
	'services' => [ 'hubspot' => [ 'group' => 'marketing', 'name' => 'HubSpot', … every key from the table above ], … ],
	'google'   => [ 'mode' => 'basic', 'url_passthrough' => false ],
]
```

Under `google`, `mode` is `basic` or `advanced`, and `url_passthrough` passes ad click IDs in links while ad cookies are denied:

```php
'hooks' => [
	'silvertrail.config' => function (array $config) {
		$config['google']['mode']            = 'advanced';
		$config['google']['url_passthrough'] = true;
		return $config;
	},
],
```

Unknown keys, unknown Consent Mode types, a service in a group that does not exist and a tracker ID from code that does not fit its preset are each reported.

`kirby silvertrail:validate` lists them.

## Gate a script

Mark a script in the HTML, and the browser ignores it until the visitor agrees to its service:

```html
<script type="text/plain" data-silvertrail="hubspot" src="https://js.hs-scripts.com/123.js"></script>
```

Then Silvertrail swaps in a real script and keeps the order of inline and external scripts. A module keeps its type in `data-silvertrail-type`:

```html
<script type="text/plain" data-silvertrail="hubspot" data-silvertrail-type="module" src="/widget.js"></script>
```

Silvertrail goes through the finished page's scripts. A script whose `src` matches a service's `hosts` waits by itself, and `data-silvertrail` alone holds a script back, inline code included, so code that calls a tracker can be written as it is:

```html
<script data-silvertrail="hubspot">_hsq.push(['trackPageView']);</script>
```

Scripts of essential and exempt services, and scripts with another type, such as JSON-LD, stay as they are.

A gated script that waits for `DOMContentLoaded` misses it, because the event has passed by the time the visitor agrees. Such a service starts only on the next page. The Leak check reports it.

## Embeds

Every `<iframe>` whose address matches a service's `hosts` waits in an empty `<template>` behind a placeholder, unless the service is essential. The placeholder asks for this once or for good, and opens no banner.

Silvertrail finds every iframe in the finished page, from the `(video:)` tag too. Kirby's page cache keeps the finished page, so a cached page waits for consent as well.

### The placeholder's size

The placeholder takes the size of its iframe, so the page does not move when the embed loads.

Silvertrail reads the iframe's `width` and `height` attributes and the `width`, `height` and `aspect-ratio` in its inline style. A height in pixels stays as it is, as it would for the iframe, and a pixel width shrinks to fit the column. An iframe that names no size gets 16:9.

To give one service another default, set its properties in your stylesheet. A size the placeholder's own `style` names still wins.

```css
[data-silvertrail-embed="spotify"] {
	--silvertrail-embed-height: 152px;
	--silvertrail-embed-ratio: auto;
}
```

If the site's CSS resizes iframes, give `.silvertrail-embed` the same size in [your own stylesheet](styling.md#your-own-stylesheet), for example `.silvertrail-embed { width: 100%; min-height: 0; aspect-ratio: 16 / 9; }`. The placeholder never clips its text, so an embed shorter than the text and the button still gets a taller placeholder.

### More buttons on the placeholder

More buttons under the placeholder's own allow services for good or open the preferences.

The `silvertrail.embedActions` hook adds them, with no template of your own. It also receives the placeholder's service ID, so a button can appear on some placeholders only.

```php
'hooks' => [
	'silvertrail.embedActions' => function (array $actions, string $service) {
		$actions[] = ['label' => 'Always allow all external media', 'grant' => ['external-media']];
		return $actions;
	},
],
```

| Key | Type | What it does |
| --- | --- | --- |
| `label` | string | The button's text. Silvertrail's texts do not include it, so translate it yourself. |
| `grant` | string or list | Service or group IDs. A group stands for all its services. The button adds them to the visitor's choice, and every placeholder of these services on the page loads. |
| `open` | bool | Opens the preferences, where the visitor chooses per service. Used when `grant` is not set. |

A button without a label, or whose `grant` names no service that needs consent, is left out. A template of your own, `embed.php`, shows the buttons only if it renders `$args['actions']`, as Silvertrail's own does. The [API](api.md#allow-services-from-html) shows the attribute behind the `grant` button, for a button elsewhere on the page.

A grant counts like "Always allow": it is recorded with the source `embed`, and the banner still asks about the rest.

[Styling](styling.md#templates) shows how to change the placeholder's markup.

To read the visitor's choice, see the [API](api.md).
