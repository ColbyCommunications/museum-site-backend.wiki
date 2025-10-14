**Welcome to the Museum Backend wiki!**

For notes on local development, please refer to Colby Communications official wiki:

https://github.com/ColbyCommunications/colbycommunications.github.io/wiki/Local-Development-Environment

## Overview

The theme exposes additional REST features on top of WordPress core:

- A custom **Menus API** to fetch structured navigation trees
- **Breadcrumbs** generation by post ID
- **Events/Exhibitions by Date** `(/wp/v2/eoe)` endpoints for ordered, paginated listings
- Adds `excerpt` to the core **Search** endpoint results
- Registers custom post types (**events**, **exhibitions**, **collections**) and taxonomies (**chronologies**, **variants**) with REST exposure

## Base REST URL

All endpoints are registered under the core namespace:

- **Base**: `/wp-json/wp/v2`

Examples:
- Menus collection: `/wp-json/wp/v2/menus`
- A specific menu: `/wp-json/wp/v2/menus/{id}`
- Breadcrumbs: `/wp-json/wp/v2/breadcrumbs/{id}`
- Events/Exhibitions by date: `/wp-json/wp/v2/eoe` and `/wp-json/wp/v2/eoe/{id}`

> Replace the host with your WordPress domain, e.g. `https://museum-backend.colby.edu/wp-json/wp/v2/...`

## Custom Endpoints

### 1) Menus

#### `GET /wp/v2/menus`

Returns a bundle of site menus composed from three hard‑coded menu IDs inside the theme:

- `site` (ID **10**)
- `social` (ID **11**)
- `utility` (ID **12**)

Each menu item is normalized into the form:

```json
{
  "id": 123,
  "title": "Menu Label",
  "url": "https://example.com/path/",
  "children": [ /* nested items */ ]
}
```

**Parameters:** _None_

**Response:**

```json
{
  "site": [ /* menu tree */ ],
  "social": [ /* menu tree */ ],
  "utility": [ /* menu tree */ ]
}
```

—

#### `GET /wp/v2/menus/{id}`

Returns a single normalized menu tree for menu **ID**.

**Path params**

| Name | Type | Required | Notes |
|---|---|---:|---|
| `id` | number | Yes | WordPress **menu ID**; validated to be numeric |

**Query params:** _None_

**Response:** An array of normalized menu items (same shape as above).


### 2) Breadcrumbs

#### `GET /wp/v2/breadcrumbs/{id}`

Builds a breadcrumb trail from the **post ancestors** of the target post/page.

**Path params**

| Name | Type | Required | Notes |
|---|---|---:|---|
| `id` | number | Yes | Target **post ID** |

**Response:** Ordered **root → … → parent** array:

```json
[
  { "id": 10, "title": "Section", "url": "https://…/section/" },
  { "id": 42, "title": "Page",    "url": "https://…/section/page/" }
]
```

### 3) Events / Exhibitions by Date

The theme provides date‑ordered, paginated listings for **events** and **exhibitions**, with optional chronology filters, via two routes.

#### `GET /wp/v2/eoe`

Returns a list of posts for the specified post type (events/exhibitions), ordered by a meta key (e.g., event start date). Also enriches each post with:

- `acf`: all Advanced Custom Fields for the post
- `link`: the permalink
- `featured_media`: `[ <attachment_id> ]` or `null`

**Query params**

| Name | Type | Required | Notes |
|---|---|---:|---|
| `type` | string | Yes | Post type: typically `events` or `exhibitions` |
| `key` | string | Yes | **Meta key** used for ordering (e.g., `start_date`) |
| `order` | string | No | `ASC` or `DESC` (applies to the meta value); defaults to WordPress behavior if omitted |
| `chronology` | string | No | One of `past`, `current`, `future`. Controls a `tax_query` on the **chronologies** taxonomy |
| `page` | number | No | 1‑based page index used to compute offset |
| `per_page` | number | No | Page size |

**Behavior details**

- `meta_key = {key}` with `meta_type = DATE`, `orderby = meta_value`, `order = {order}`
- Pagination: `offset = (per_page * page) - per_page`
- `tax_query`:  
  - `past` → include `chronologies = past`  
  - `current` / `future` → include the requested term(s) (theme logic supports both)  
  - any other → (implementation excludes `past` in one branch; otherwise no filter)

**Response:** array of posts where each item includes ACF, link, and featured_media enrichment.

—

#### `GET /wp/v2/eoe/{id}`

Fetches a **single** post (event/exhibition) by ID and type, with the same enrichment as above.

**Path params**

| Name | Type | Required |
|---|---|---:|
| `id` | number | Yes |

**Query params**

| Name | Type | Required | Notes |
|---|---|---:|---|
| `type` | string | Yes | Post type: `events` or `exhibitions` |

**Response:** single‑item array containing the enriched post.

### 4) Search Result Excerpts

The theme augments the **core search endpoint** results by registering an additional REST field on `search-result`:

- Adds `excerpt` to `/wp/v2/search` responses:
  - Field name: **`excerpt`**
  - Value: `get_the_excerpt( id )` of the result post

**Usage:**  
`GET /wp-json/wp/v2/search?search={term}` → each hit includes an `excerpt` string in addition to core fields.


## Content Models

### Custom Post Types

These are registered with `show_in_rest = true` (Gutenberg + REST enabled):

- **events**
- **exhibitions**
- **collections**

> All support core fields like `title`, `editor`, `excerpt`, `thumbnail`, and expose their content at `/wp-json/wp/v2/{post_type}` unless restricted by capabilities.

### Taxonomies

- **chronologies** (hierarchical; attached to `events` and `exhibitions`; **show_in_rest = true**)
- **variants** (hierarchical; **show_in_rest = true**)

These taxonomies are queryable via the standard REST routes:
- `/wp-json/wp/v2/chronologies`
- `/wp-json/wp/v2/variants`

And filter posts via core `tax_query` patterns or using the custom `chronology` query param in `/wp/v2/eoe`.

## Endpoint Cheatsheet

### Menus
- `GET /wp-json/wp/v2/menus` — returns `{ site, social, utility }` menu trees
- `GET /wp-json/wp/v2/menus/{id}` — returns a single menu tree

### Breadcrumbs
- `GET /wp-json/wp/v2/breadcrumbs/{id}` — returns ancestor trail for a post

### Events / Exhibitions by Date
- `GET /wp-json/wp/v2/eoe` — multi‑item listing (params: `type`, `key`, `order?`, `chronology?`, `page?`, `per_page?`)
- `GET /wp-json/wp/v2/eoe/{id}` — single item by ID (params: `type`)

### Search
- `GET /wp-json/wp/v2/search?search={term}` — each hit includes an added `excerpt` field

## Example Requests

### 1) Current Events, ordered by start date, page 1
```bash
curl -G "https://YOUR-WP/wp-json/wp/v2/eoe"   --data-urlencode "type=events"   --data-urlencode "key=start_date"   --data-urlencode "order=ASC"   --data-urlencode "chronology=current"   --data-urlencode "page=1"   --data-urlencode "per_page=12"
```

### 2) Single Exhibition by ID (includes ACF + featured media)
```bash
curl -G "https://YOUR-WP/wp-json/wp/v2/eoe/1234"   --data-urlencode "type=exhibitions"
```

### 3) Main Navigation (menu id = 10)
```bash
curl "https://YOUR-WP/wp-json/wp/v2/menus/10"
```

### 4) Breadcrumbs for a Page
```bash
curl "https://YOUR-WP/wp-json/wp/v2/breadcrumbs/987"
```

### 5) Site Search with Excerpts
```bash
curl "https://YOUR-WP/wp-json/wp/v2/search?search=Colby%20Museum"
```

## Implementation Notes & Gotchas

- The **Menus API** is theme‑bound (IDs 10/11/12). If menu IDs differ across environments, update the theme’s `get_site_menus()` defaults or use the per‑ID route.
- The **`eoe`** routes assume a valid **meta key** (`key`) storing comparable **DATE** values. Ensure the ACF/meta field is saved as a sortable date string (e.g., `YYYY-MM-DD`) or timestamp and adjust `meta_type` if needed.
- Pagination of `eoe` is computed via `offset = (per_page * page) - per_page` (1‑based `page`).
- Responses enrich posts with ACF + featured media ID array. If you need full media objects, follow up with `/wp/v2/media/{id}` or request with `_embed` on core routes.
- **chronologies** taxonomy drives `past` / `current` / `future` filtering. Verify term slugs exist and are assigned in admin.
- The theme adds an `excerpt` field to **search results**, which is not present in stock WordPress.

## Appendix — Core Routes You’ll Likely Use

These are standard core routes (not theme‑custom) but commonly consumed alongside the custom endpoints:

- `GET /wp-json/wp/v2/pages?slug={slug}&_embed` — to fetch page content + featured media
- `GET /wp-json/wp/v2/posts?slug={slug}&_embed` — to fetch news posts + featured media
- `GET /wp-json/wp/v2/media/{id}` — to resolve featured image metadata
- `GET /wp-json/wp/v2/{post_type}?page={n}&per_page={m}` — generic pagination for CPTs

> When possible, use `_embed` to reduce round‑trips for featured images on core endpoints.