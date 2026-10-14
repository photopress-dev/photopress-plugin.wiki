# Page Cache

With Proxy Cache Purge active, PhotoPress keeps a Varnish or NGINX page cache current as images and image taxonomy terms change. The status appears in the **Page cache and search index** card on **PhotoPress › Settings › Pages & Search**.

## Requirements

- Proxy Cache Purge (`varnish-http-purge`), active and configured for the site's cache.
- PhotoPress purges image pages only while **Attachment pages** is on, and term archive pages only while **Image taxonomy pages** is on. See [[Attachment and Taxonomy Pages]].

## Settings

PhotoPress has no page cache settings. Proxy Cache Purge's own settings apply: how it sends purges, whether through WP-Cron, and when it empties the whole cache instead.

![The Page cache and search index card](images/settings-pages-and-search-page-cache-and-search-index.png)
*The Proxy Cache Purge status on the Pages & Search tab.*

The Proxy Cache Purge row shows **Active**, **Disabled** (installed, not active) or **Not installed**.

## How it works

### What is purged, and when

| Change | Purged |
|---|---|
| An image's title, caption, description or slug edited | The image's page, while attachment pages are on. Every page of each of its terms' archives, while image taxonomy pages are on. |
| An image saved or deleted | Proxy Cache Purge purges it itself, since PhotoPress adds images' status (`inherit`) to the statuses it purges. PhotoPress's URL filter adds the term archives and drops the addresses listed under "What is left out". |
| An image joins or leaves a term, as when it is edited or reprocessed | The image's pages, with every page of the archives of the terms it joined or left. |
| A term renamed, given a new slug, or deleted, with 25 images or fewer | Each of its images' pages, with every page of the term's archive. On a rename, both the old and new archive addresses are purged. |
| A term renamed, given a new slug, or deleted, with more than 25 images | The whole cache is emptied. |
| A post's dynamic gallery gains, loses or reorders images (an image uploaded to it, attached, moved, detached, deleted, or given a new date or title) | The post's pages. |
| A page whose Child Pages Gallery shows a changed child page | That page's pages. |
| An image joins or leaves a term, or one of its images is edited or deleted | The published posts whose Taxonomy Gallery shows that term ([[Taxonomy Gallery]]). |
| An image uploaded, edited or deleted | The published posts whose Taxonomy Gallery shows the latest images. |
| An image's file replaced | The image's pages, with its old and new files. Also its parent post and the posts whose stored content was rewritten. Posts that show the image (in their content or as featured image) are purged too: always after Enable Media Replace, and after PhotoPress's own replace when the image's text changed with the new file. |
| A background job over images, such as re-reading their metadata | Nothing per image. The whole cache is emptied once, when the job ends, if any of its batches changed a page. |
| PhotoPress installed or updated | The whole cache is emptied on the first request that sees the new version. |

"Every page of an archive" means the archive address with Proxy Cache Purge's `?vhp-regex` suffix, which purges the archive and its paginated pages.

### What is left out

- An image's own page address while attachment pages are off. It redirects to the file.
- The REST API addresses of an image's terms (`/wp-json/wp/v2/<taxonomy>/<id>/`). Proxy Cache Purge adds them, but page caches do not cache the REST API and only editors can read these routes.
- While both **Attachment pages** and **Image taxonomy pages** are off, PhotoPress sends no purges of its own for images. It also skips emptying the cache for a term change or a job.
- A second purge of the same post or image in the same request, unless it brings more URLs.

### Proxy Cache Purge's limit

Proxy Cache Purge collects the URLs of a request's purges and sends them at the end of the request, or queues them for WP-Cron in its cron mode. When the collected URLs number 50 or more, it empties the whole cache instead. 50 is its default, set in its own settings or by the `VHP_VARNISH_MAXPOSTS` constant. Every URL counts toward it, including the term REST addresses PhotoPress removes and each image a job batch changes.

### Background jobs

PhotoPress runs long operations as background jobs, in batches.

- **During a batch:** PhotoPress sends no purges for the items it changes. Proxy Cache Purge's own image purges are suspended for the batch.
- **After a batch that would have purged:** the job is recorded.
- **When the job ends:** the cache is emptied once.
- **If the job is cancelled during such a batch:** the cache is emptied at once.

### Without Proxy Cache Purge

When Proxy Cache Purge is not installed or not active, PhotoPress sends nothing. Pages stay cached until the cache's own expiry. The settings card shows what activating Proxy Cache Purge would do.

## WordPress integration

| Hook | Type | Code | Purpose |
|---|---|---|---|
| [`attachment_updated`](https://developer.wordpress.org/reference/hooks/attachment_updated/) | action | [PageCache.php#L83](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L83) | Purges an image whose `post_title`, `post_excerpt`, `post_content` or `post_name` changed ([`imageEdited()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L264)). |
| [`wp_loaded`](https://developer.wordpress.org/reference/hooks/wp_loaded/) | action | [PageCache.php#L85](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L85) | Empties the cache when `photopress_version` differs from the running version ([`versionChanged()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L334)). |
| [`added_term_relationship`](https://developer.wordpress.org/reference/hooks/added_term_relationship/), [`deleted_term_relationships`](https://developer.wordpress.org/reference/hooks/deleted_term_relationships/), [`edit_terms`](https://developer.wordpress.org/reference/hooks/edit_terms/), [`edited_term`](https://developer.wordpress.org/reference/hooks/edited_term/), [`pre_delete_term`](https://developer.wordpress.org/reference/hooks/pre_delete_term/), [`delete_term`](https://developer.wordpress.org/reference/hooks/delete_term/) | action | [TermChanges.php#L54](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/TermChanges.php#L55) | Turned into `photopress_image_terms_changed` and `photopress_term_images_changed` ([`TermChanges`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/TermChanges.php#L36)). |

PhotoPress hooks it listens to:

| Hook | Code | Purpose |
|---|---|---|
| `photopress_post_changed` | [PageCache.php#L80](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L80) | Purges the post, with `$context['files']` ([`postChanged()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L246)). |
| `photopress_image_terms_changed` | [PageCache.php#L81](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L81) | Purges the image with `$context['archives']`. Skipped when `$context['job']` is true ([`imageTermsChanged()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L256)). |
| `photopress_term_images_changed` | [PageCache.php#L82](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L82) | Empties the cache, once per request ([`purgeAll()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L321)). |
| `photopress_job_batch_started` | [PageCache.php#L87](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L87) | Starts holding back purges ([`batchStarted()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L196)). |
| `photopress_job_batch_ended` | [PageCache.php#L88](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L88) | Records the job if a purge was held back. Empties the cache at once if the job was cancelled ([`batchEnded()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L207)). |
| `photopress_job_ended` | [PageCache.php#L89](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L89) | Empties the cache for a recorded job ([`jobEnded()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L228)). |

Data stored:

| Option | Content |
|---|---|
| `photopress_version` | The PhotoPress version the cache was last emptied for. Autoloaded. |
| `photopress_purge_after_jobs` | IDs of jobs whose batches held back purges. Not autoloaded. Deleted when empty. |

## Third-party integrations

### Proxy Cache Purge

PhotoPress uses only Proxy Cache Purge's documented filters. It never calls the plugin's functions or reads its settings. All PhotoPress logic is in [PageCache.php](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L44).

| Hook | Type | Code | Purpose |
|---|---|---|---|
| `varnish_http_purge_events` | filter | [PageCache.php#L75](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L75) | Registers two events: `photopress_purge_post` (a post or image, by ID) and `photopress_purge_all` ([`events()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L102)). |
| `varnish_http_purge_events_full` | filter | [PageCache.php#L76](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L76) | Marks `photopress_purge_all` as an event that empties the whole cache ([`fullEvents()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L108)). |
| `varnish_http_purge_valid_post_statuses` | filter | [PageCache.php#L77](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L77) | Adds `inherit` for images, except during a job's batch ([`statuses()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L117)). |
| `vhp_purge_urls` | filter | [PageCache.php#L78](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L78) | For an image: removes its own page while attachment pages are off, removes its terms' REST addresses, and turns its term archives into `?vhp-regex` purges. Adds the extra URLs given with PhotoPress's event ([`urls()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L135)). |

PhotoPress treats Proxy Cache Purge as active when it listens for `photopress_purge_post` ([`purges()`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L96)).

## Hooks PhotoPress provides

| Hook | Type | Arguments | When | Code |
|---|---|---|---|---|
| `photopress_purge_post` | action (Proxy Cache Purge event) | `int $id` | PhotoPress purges a post or image. | [PageCache.php#L313](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L313) |
| `photopress_purge_all` | action (Proxy Cache Purge event) | none | PhotoPress empties the cache. | [PageCache.php#L325](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/PageCache.php#L325) |
| `photopress_job_batch_started` | action | `array $job` (id, type, status…) | A batch of a background job starts, in this request. | [Jobs.php#L311](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/jobs/Jobs.php#L311) |
| `photopress_job_batch_ended` | action | `array $job`, status `running`, `done` or `cancelled` | A batch ended, in this request. | [Jobs.php#L376](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/jobs/Jobs.php#L376) |
| `photopress_job_ended` | action | `array $job` | A job finished, was cancelled, or was abandoned because its job type is no longer registered. | [Jobs.php#L391](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/jobs/Jobs.php#L391) |

`photopress_post_changed`, `photopress_image_terms_changed` and `photopress_term_images_changed` are described on [[Image Search]] and [[Hooks Reference]].

## Limits, quirks and known issues

- The 25-image threshold for a renamed or deleted term is fixed ([`TermChanges::NOW`](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/search/TermChanges.php#L45)).
- A job's single emptying of the cache happens at its end. Pages changed early in a long job stay stale until then.
- Proxy Cache Purge's 50-URL limit can still be reached when many posts change in one request, for example a replaced image shown in many posts.

## Related

- [[Attachment and Taxonomy Pages]]
- [[Image Search]]
- [[Sitemaps]]
- [[Hooks Reference]]
- [[Background Jobs]]
- [[Replacing Image Files]]
- [[Gallery Images Added and Removed]]
- [[Child Pages Gallery]]
