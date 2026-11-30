# Records

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

Records keep a trace of each decision without knowing who made it. They are off by default, and a site can keep them in its own system instead.

## What is stored

With `records` turned on in the config or the Panel, every decision is posted to `/silvertrail/record` and kept as one line of JSON in `records.jsonl` under `data_root`, with:

| Column | What it holds |
| --- | --- |
| `consent_id` | A random ID of 32 hex characters, kept in the visitor's cookie, so later decisions of the same browser share it. |
| `revision` | The revision of the services the visitor decided on. |
| `choices` | The services the visitor agreed to, as a JSON list, without the essential ones. |
| `source` | `banner`, `embed`, `gpc`, `hook` or `agent`. |
| `created_at` | The time, in UTC. |

Silvertrail stores no IP address and no browser details, and the script sends none. The data comes from the browser and is not verified, because cached pages carry no nonce and anyone may post to the endpoint.

Records older than `retention_days` go once a day as new ones come in, and `kirby silvertrail:records export` writes them as CSV. Kirby's `.htaccess` keeps the `site` folder private. On nginx, deny it as [Kirby's nginx guide](https://getkirby.com/docs/cookbook/setup/nginx) shows, or set `data_root` to a folder outside the web root. The Panel's system view warns when the site folder is public. PHP's built-in server, which `kirby/router.php` drives for local development, serves it anyway.

## Keep records elsewhere

The `silvertrail.recorded` hook gets each decision as `$record`, whether records are on or not, with the columns above.

