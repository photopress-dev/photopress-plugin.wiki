# Image Search

Adds images to the site's front-end search results. Images match on their title, caption, description, alt text and image taxonomy terms. Turn it on with **Image search** on **PhotoPress › Settings › Pages & Search**. Block themes show results with PhotoPress's **Image Search** template.

## Requirements

- WordPress 6.6 or later.
- The **Image Search** template needs a block theme and WordPress 6.7 or later ([`register_block_template()`](https://developer.wordpress.org/reference/functions/register_block_template/)). Classic themes show images in their own search results template.
- Optional: [Relevanssi](https://wordpress.org/plugins/relevanssi/) (free or Premium). With Relevanssi active, searches run against its index and PhotoPress keeps images in that index.

## Settings

![The Image search card](images/settings-pages-and-search-image-search.png)\
*Image search, with Include posts and pages and Prevent empty search queries.*

| Control | What it does | Default |
|---|---|---|
| **Image search** | Allows visitors to find images by searching their titles, captions, descriptions, alt text and terms. In a block theme, search results show the images found in a gallery, with the Image Search template. In a classic theme, images appear in the theme's own search results. | Off |
| **Include posts and pages** | Includes links to relevant posts and pages in search results, and other searchable post types. In a block theme, the Search Posts block lists them below the images. In a classic theme, they are mixed in with the images. Off, a search finds only images. | On |
| **Prevent empty search queries** | With **Image search** on, a search with no words (`?s=`, or spaces only) finds nothing. Off, it lists every public image, as WordPress lists every post. | On |
| **Re-index all images** (Page cache and search index card) | Starts a background job that adds every image to Relevanssi's index. Shown while Relevanssi is active. Can be started only while **Image search** is on. | — |

![The Page cache and search index card](images/settings-pages-and-search-page-cache-and-search-index.png)\
*The Relevanssi status and Re-index all images.*

The Relevanssi row shows **Active**, **Disabled** or **Not installed**.

### Image Search template

![Image Search results](images/wporg-screenshot-19.png)\
*Search results with the Image Search template, with Image Filters.*

The template is registered while **Image search** is on. It contains, in order:

1. The core **Search** block.
2. **Search Summary**.
3. **Image Filters**.
4. A **Taxonomy Gallery** of the images found, in the Rows layout, with **File name and title** under each image and links to further pages of results.
5. **Search Posts**.

To change it, edit **Image Search** in the Site Editor. A theme template named `search-images` replaces it.

**Search Summary** (`photopress/search-summary`). It renders only on search results.

![Search Summary settings](images/editor-search-summary-panel.png)\
*The Search Summary block's settings.*

| Control | What it does | Default |
|---|---|---|
| **Show label** | Shows the label above the search terms. | On |
| **Label** | The label's text. | Search results for: |
| **Show number of images** | Shows the number found, as "(143 images.)". On a search without images it shows the number of results. | On |

The search terms are shown as the page's `h1`.

**Search Posts** (`photopress/search-posts`). It renders only on an image search.

![Search Posts settings](images/editor-search-blocks-panels.png)\
*The Search Posts block's settings.*

| Control | What it does | Default |
|---|---|---|
| **Show heading** | Shows a heading above the posts and pages, when there are some. | On |
| **Heading** | The heading's text. | Posts and pages |
| **Number shown** | How many posts and pages to list, 1–20. Each shows its title, linked, and an excerpt of up to 30 words. | 5 |

- When more posts and pages match than are shown, a link follows: "All N matching posts and pages". It opens the theme's own search results for those post types.
- On a search with no words, while **Prevent empty search queries** is on, the block shows "Enter words to search for."
- When neither images nor posts were found, the block shows "Nothing was found for "…"".
- With **Include posts and pages** off, the block lists nothing. It still shows the "nothing found" note when no images matched.

**Image Filters** (`photopress/image-filters`). It renders only on an image search with words, and only when there is a filter to offer or one applied.

![Image Filters on search results](images/search-image-filters.png)\
*The Keywords menu open, with one camera filter applied.*

- **Menus.** Each is an **Image Filter** block, for one image taxonomy (see below). A menu lists the terms of the images found, with how many of them have each, most first, then by name. The counts are over every image found, not just the page shown.
- A menu lists only terms that would narrow the results. A term every image found already has is left out, and a taxonomy with no such terms has no menu.
- A menu shows 20 terms, then up to 200 more under **More**.
- **Applied filters.** Each shows above the menus with a × that takes it off, followed by **Clear all**.
- Every filter narrows the results: terms are combined with AND, within a taxonomy and across taxonomies.
- After 4 filters the menus are no longer offered. The applied filters can still be taken off.

![Image Filters settings](images/editor-image-filters-panel.png)\
*The Image Filters block's settings.*

| Control | What it does | Default |
|---|---|---|
| **Show counts** | Shows how many of the images found have each term, in every menu. | On |

**Image Filter** (`photopress/image-filter`). One menu of Image Filters. Image Filters holds only Image Filter blocks, and an Image Filter goes only in Image Filters.

![Image Filter blocks in the Site Editor](images/wporg-screenshot-20.png)\
*Keywords moved first and named Subjects, in List View and on the page.*

- Open a template whose Image Filters block has no Image Filter blocks, as the Image Search template has, and the editor fills it with one per public image taxonomy, in the taxonomies' order. Opening it is not an edit: there is nothing to save until you change something.
- **Reorder** the menus with the block toolbar's arrows, by dragging, or in List View. The page shows them in that order.
- **Remove** a menu by removing its block.
- **Add** one with the + inside Image Filters. The inserter lists one per taxonomy, by the taxonomy's name.
- Each can have its own text and background colors and font size.
- In the editor, each shows its name, closed. Its terms come from the images a search finds, so the editor has none to list.
- An Image Filters block with no Image Filter blocks shows a menu per public image taxonomy. To show no menus, remove the Image Filters block.

![Image Filter settings](images/editor-image-filter-panel.png)\
*An Image Filter block's settings.*

| Control | What it does | Default |
|---|---|---|
| **Taxonomy** | The image taxonomy whose terms the menu lists. Taxonomies the block's other filters have are not offered. | The one it was inserted as |
| **Label** | The menu's name. | The taxonomy's name |

Before 2.5.0, Image Filters had a **Taxonomies** checkbox per taxonomy instead. A block saved with some unticked still leaves them out, and the editor fills it without them.

A filter is the taxonomy's own query var with term slugs, joined with `+`: `?s=bridge&photos_people=ken-thompson+dennis-ritchie` finds the images of the bridge with both of them. WordPress turns these query vars into a taxonomy query on the search, with Relevanssi or without, so the block adds no query code. The links put the taxonomies in a fixed order, so one set of filters has one address.

Search results are not page cached, so every filter link runs a search. To keep crawlers from following them:

- The links are `nofollow`.
- Search results are `noindex` already, through WordPress's own [`wp_robots_noindex_search()`](https://developer.wordpress.org/reference/functions/wp_robots_noindex_search/).
- On a site that allows search engines, robots.txt gets a `Disallow: /*?*<query var>=` line per public image taxonomy while **Image search** is on.

## How it works

- Only the front end's main search query is changed. Admin searches, other queries, and searches that name a post type (`?post_type=post`) are left alone.
- Only public images are found: unattached images, and images attached to a published post. Attachments that are not images are left out. For visitors who are not logged in, password-protected posts are left out.
- With **Prevent empty search queries** on, a search with no words gets `post__in` `[0]`, so it finds nothing, and Relevanssi is told not to run it.
- **Block theme:**
  - The main query is limited to images.
  - The Image Search template is chosen ahead of the theme's `search` template.
  - Search Posts runs its own query for posts and pages.
- **Classic theme:**
  - The theme's search template lists images in its results.
  - With **Include posts and pages** on, they are listed alongside posts, pages and the other searchable post types.

### Without Relevanssi

PhotoPress extends WordPress's own search SQL ([`posts_search`](https://developer.wordpress.org/reference/hooks/posts_search/)). Each word must match one of these:

- post title
- caption (excerpt)
- description (content)
- alt text
- the name of a term in a public image taxonomy

Words are combined with AND.

- At most 9 words are used. Each word is cut to 100 characters.
- A word starting with `-` excludes matches, as in WordPress's search. The prefix follows [`wp_query_search_exclusion_prefix`](https://developer.wordpress.org/reference/hooks/wp_query_search_exclusion_prefix/).

### With Relevanssi

PhotoPress adds no SQL. Relevanssi runs the search from its index.

| What PhotoPress gives Relevanssi | When |
|---|---|
| Media (`attachment`) ticked among the post types it indexes | **Image search** on |
| The public image taxonomies ticked among the taxonomies it indexes | **Image search** on |
| **Index image files** on | **Image search** on |
| Alt text (`_wp_attachment_image_alt`) among an image's custom fields | Always |
| Results with non-image attachments removed | On an image search |
| No search run | On an image search with no words, while **Prevent empty search queries** is on |

**Relevanssi's settings.** PhotoPress saves the first three in Relevanssi's own settings, as ticking them on its **Indexing** tab would ([syncRelevanssi()](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L411)). They show there and can be changed there.

- Turning **Image search** on ticks each one that is not already ticked. PhotoPress records which ones it ticked.
- Turning it off unticks only those. Media, taxonomies and image files the site ticked itself stay.
- A taxonomy PhotoPress ticked that is removed or made admin only is unticked.
- PhotoPress checks again when the search settings are saved, and on admin pages when **Image search** or the public image taxonomies changed since the last check (Relevanssi activated later included). A change made on Relevanssi's settings page stands until one of those changes.

Keeping the index current:

- Relevanssi indexes images itself when they are added or saved.
- PhotoPress indexes an image again when only its terms change, as when it is reprocessed or a term is added or removed. This happens at the end of the request.
- When a term is renamed, given a new slug or deleted:
  - With 25 images or fewer, its images are indexed again at the end of the request.
  - With more than 25, the background job **Refresh the images of renamed and deleted terms** (`search.terms`) indexes them. A second job requested while one runs waits for it to finish.
- A post whose stored content PhotoPress rewrote in place is indexed again, as when links to a replaced image's files change.
- Turning **Image search** on starts the job **Add images to the search index** (`search.index`), unless one is queued or running. While images were off, Relevanssi indexed none.
- **Re-index all images** starts the same job.

Both jobs are paced:

- Batches of up to 25 images run for up to 10 seconds each.
- Between batches the job rests as long as the batch took.
- The job waits while the server has less than 300 MB of memory available, or its one-minute load is above 70% of its processors.

## WordPress integration

| Hook | Type | Code | Purpose |
|---|---|---|---|
| [`pre_get_posts`](https://developer.wordpress.org/reference/hooks/pre_get_posts/) | action | [ImageSearch.php#L58](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L58) | Sets `post_type`, `post_status` and the `photopress_public_images` and `photopress_image_search` query vars on the main search ([`searchImages()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L174)). |
| [`posts_search`](https://developer.wordpress.org/reference/hooks/posts_search/) | filter | [ImageSearch.php#L59](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L59) | Replaces the search SQL when Relevanssi is not active ([`searchSql()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L204)). |
| [`search_template_hierarchy`](https://developer.wordpress.org/reference/hooks/type_template_hierarchy/) | filter | [ImageSearch.php#L60](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L60) | Puts `search-images` before `search` in a block theme ([`addTemplate()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L279)). |
| [`wp_query_search_exclusion_prefix`](https://developer.wordpress.org/reference/hooks/wp_query_search_exclusion_prefix/) | filter (applied) | [ImageSearch.php#L222](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L222) | Reads the exclusion prefix as WordPress does. |
| [`add_option_photopress_core_search`](https://developer.wordpress.org/reference/hooks/add_option_option/), [`update_option_photopress_core_search`](https://developer.wordpress.org/reference/hooks/update_option_option/) | action | [ImageSearch.php#L105](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L105) | With Relevanssi active, syncs Relevanssi's settings (priority 5), then starts `search.index` when images are turned on ([`maybeIndex()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L120)). |
| [`admin_init`](https://developer.wordpress.org/reference/hooks/admin_init/) | action | [ImageSearch.php#L109](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L109) | With Relevanssi active, syncs its settings when **Image search** or the public image taxonomies changed since the last sync. |
| [`added_term_relationship`](https://developer.wordpress.org/reference/hooks/added_term_relationship/), [`deleted_term_relationships`](https://developer.wordpress.org/reference/hooks/deleted_term_relationships/) | action | [TermChanges.php#L55](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L55) | An image joined or left a term ([`imageTermsChanged()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L80)). |
| [`edit_terms`](https://developer.wordpress.org/reference/hooks/edit_terms/), [`edited_term`](https://developer.wordpress.org/reference/hooks/edited_term/) | action | [TermChanges.php#L57](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L57) | A term renamed or given a new slug ([`termEdited()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L115)). |
| [`pre_delete_term`](https://developer.wordpress.org/reference/hooks/pre_delete_term/), [`delete_term`](https://developer.wordpress.org/reference/hooks/delete_term/) | action | [TermChanges.php#L59](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L59) | A term deleted, with its images ([`termDeleted()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L145)). |
| [`robots_txt`](https://developer.wordpress.org/reference/hooks/robots_txt/) | filter | [ImageFilters.php#L53](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L53) | Adds the Image Filters' `Disallow` lines on a site that allows search engines ([`robots()`](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L331)). |
| [`shutdown`](https://developer.wordpress.org/reference/hooks/shutdown/) | action | [ImageSearch.php#L559](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L559) | Indexes the request's changed images and posts ([`indexChanged()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L566)). |

Blocks and template:

- `photopress/search-summary` and `photopress/search-posts` are server-rendered with [`register_block_type()`](https://developer.wordpress.org/reference/functions/register_block_type/) ([L63](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L63)). Their render callbacks are [`renderSummary()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L377) and [`renderPosts()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L299).
- `photopress/image-filters` is registered at [ImageFilters.php#L47](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L47). Its render callback is [`render()`](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L209), which counts the terms with [`wp_get_object_terms()`](https://developer.wordpress.org/reference/functions/wp_get_object_terms/) ([`tally()`](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L172)). The images counted are Relevanssi's hits for the search, or the search run again for IDs only without Relevanssi ([`hits()`](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L76)).
- Block metadata: [search-summary/block.json](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/blocks/search-summary/block.json), [search-posts/block.json](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/blocks/search-posts/block.json), [image-filters/block.json](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/blocks/image-filters/block.json).
- The template `photopress//search-images` is [templates/search-images.html](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/templates/search-images.html), registered at [L70](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L70).
- Posts and pages are the post types with `exclude_from_search` false, minus `attachment` ([`postTypes()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L164)).

Data stored: the `images_in_search`, `posts_in_search` and `prevent_empty_search` keys of the `photopress_core_search` option, `photopress_search_relevanssi_added` (what PhotoPress ticked in Relevanssi's settings), `photopress_search_relevanssi_synced` (what they were last synced for, autoloaded), and `photopress_search_term_changes` (terms and images waiting for a running `search.terms` job). Job records are kept by PhotoPress's job runner.

## Third-party integrations

### Relevanssi

[`Relevanssi`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L21) is the only class that names Relevanssi's functions, filters and options. It uses documented functions and filters. Relevanssi has no filter for the post types and taxonomies it indexes, or for image files, so PhotoPress saves those settings as Relevanssi's Indexing tab saves them.

| Hook / function | Type | Code | Purpose |
|---|---|---|---|
| `relevanssi_do_query()` | function | [Relevanssi.php#L50](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L50) | Runs the Search Posts block's query. Its existence marks Relevanssi as active. |
| `relevanssi_index_doc()`, `relevanssi_get_custom_fields()` | function | [Relevanssi.php#L44](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L44) | Indexes one image or post again. |
| `relevanssi_index_post_types`, `relevanssi_index_taxonomies_list`, `relevanssi_index_image_files` | option | [Relevanssi.php#L60](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L60), [L76](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L76) | Read with [`get_option()`](https://developer.wordpress.org/reference/functions/get_option/) and saved with [`update_option()`](https://developer.wordpress.org/reference/functions/update_option/), each only when it changes, with Relevanssi's autoloading ([`indexing()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L60), [`setIndexing()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L76)). |
| `relevanssi_index_custom_fields` | filter | [Relevanssi.php#L101](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/Relevanssi.php#L101) | Adds `_wp_attachment_image_alt` for attachments ([`indexedFields()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L482)). |
| `relevanssi_hits_filter` | filter | [Relevanssi.php#L112](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/Relevanssi.php#L112) | On an image search, drops attachments that are not images ([`onlyImages()`](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/ImageSearch.php#L498)), then keeps the main search's hits for the Image Filters' counts ([`keepHits()`](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageFilters.php#L60)). |
| `relevanssi_search_ok` | filter | [Relevanssi.php#L124](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/Relevanssi.php#L124) | Returns false for an image search with no words while **Prevent empty search queries** is on ([`searchUnlessBlank()`](https://github.com/photopress-dev/photopress-plugin/blob/3f62b1b/modules/search/ImageSearch.php#L220)). |

Without Relevanssi, or with it deactivated:

- The SQL search above is used.
- The `search.index` job is not registered.
- The settings card shows Relevanssi's state in place of **Re-index all images**.
- A `search.index` job left running is stopped with the message that its kind of job is not available.

## Hooks PhotoPress provides

| Hook | Type | Arguments | When | Code |
|---|---|---|---|---|
| `photopress_image_terms_changed` | action | `int $id`, `array $context`: `archives` (term archive addresses, before and after a rename), `job` (true from `search.terms`) | An image joined or left a term of a public image taxonomy, or one of its terms was renamed or deleted (25 images or fewer, or from the job). | [TermChanges.php#L101](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L101) |
| `photopress_term_images_changed` | action | `array $images`: `terms` (term_taxonomy_ids) or `images` (IDs) | A term with more than 25 images was renamed or deleted. | [TermChanges.php#L177](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L177) |
| `photopress_term_images_job` | filter | `bool $needed` | Return true to have `search.terms` fire `photopress_image_terms_changed` for each of those images. PhotoPress returns true while Relevanssi indexes images. | [TermChanges.php#L179](https://github.com/photopress-dev/photopress-plugin/blob/b6499f6/modules/search/TermChanges.php#L179) |

PhotoPress's term-change handling does nothing while neither action has a listener.

## Limits, quirks and known issues

- Images are off in search results until you turn them on.
- The setting's description names titles, captions, alt text and terms. The search also matches an image's description.
- Only terms of public image taxonomies are matched. Private taxonomies and WordPress's categories and tags are not.
- The Image Search template is not registered on WordPress 6.6.
- **Re-index all images** cannot be started while **Image search** is off.
- **Prevent empty search queries** and the Image Filters block work only while **Image search** is on. Other searches are left as WordPress runs them.
- An Image Filters menu stays open until another menu is opened or it is clicked again. A click elsewhere on the page does not close it.
- The Image Filters block has no preview of the terms in the editor, because they come from a search. It shows the menus closed.
- PhotoPress changes Relevanssi's indexing settings only while Relevanssi is active. A change to **Image search** made while it is inactive is applied on the first admin page after it is activated.
- A taxonomy PhotoPress ticks after images were turned on, such as a new one, reaches images already in the index only when they are indexed again (**Re-index all images**, or Relevanssi's **Build the index**).

## Related

- [[Attachment and Taxonomy Pages]]
- [[Sitemaps]]
- [[Page Cache]]
- [[Taxonomy Gallery]]
- [[Image Taxonomies]]
- [[Background Jobs]]
- [[Hooks Reference]]
