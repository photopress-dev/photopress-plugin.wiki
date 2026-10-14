# Attachment and Taxonomy Pages

The **Pages & Search** tab under **PhotoPress › Settings** has two switches. **Attachment pages** publishes a page for each image in the Media Library. **Image taxonomy pages** publishes an archive page of images for each keyword, camera and other image taxonomy term.

## Requirements

- WordPress 6.6 or later. The **Attachment pages** switch sets WordPress's own `wp_attachment_pages_enabled` option, added in WordPress 6.4.
- PhotoPress's **Image Pages** and **Image Archives** templates need a block theme and WordPress 6.7 or later ([`register_block_template()`](https://developer.wordpress.org/reference/functions/register_block_template/)). Classic themes use their own templates.
- **Image taxonomy pages** applies to the taxonomies PhotoPress registers. **Image Taxonomies** must be on in the Metadata tab.

## Settings

![The Attachment pages and Image taxonomy pages switches](images/settings-pages-and-search-tab.png)\
*The Pages & Search tab.*

| Control | What it does | Default |
|---|---|---|
| **Attachment pages** | Publishes a page for each image in the Media Library, with its caption, description, terms and exposure details. When off, links to an image's page go to the image file instead. | WordPress's own setting: off on sites installed with WordPress 6.4 or later, on for older sites |
| **Image taxonomy pages** | Publishes an archive page of images for each image taxonomy term. When off, terms are still shown on image pages, without links. | On |

A switch saves as soon as you change it.

![The Attachment pages switch](images/settings-pages-and-search-attachment-pages.png)\
*Attachment pages.*

![The Image taxonomy pages switch](images/settings-pages-and-search-image-taxonomy-pages.png)\
*Image taxonomy pages.*

To keep a single taxonomy off the site, turn off its **Public** switch in the Metadata tab. **Image taxonomy pages** turns off the archive pages of every image taxonomy.

## How it works

### Attachment pages

- The switch is WordPress's Attachment pages setting. Until the tab is first saved, the switch shows WordPress's value and PhotoPress leaves it alone. Once saved, the switch decides it for WordPress and for any plugin that reads the option.
- **Off:**
  - Visiting an image's page address redirects to the image file. WordPress does this itself ([`redirect_canonical()`](https://developer.wordpress.org/reference/functions/redirect_canonical/)).
  - Links to an image's page ([`get_attachment_link()`](https://developer.wordpress.org/reference/functions/get_attachment_link/)) point to the file. This covers galleries set to link to the attachment page.
  - Images are left out of the sitemap as pages. See [[Sitemaps]].
  - PhotoPress's **Image Pages** template is not offered.
- **On:** in a block theme without its own `attachment` template, image pages use PhotoPress's **Image Pages** template: the image, its caption and description, its taxonomy terms and its exposure details.

![An image page with the Image Pages template](images/image-page.png)\
*An image page rendered by the Image Pages template.*

### Image taxonomy pages

- **Off:**
  - Image taxonomies are registered without rewrite rules, query var or front-end queries (`publicly_queryable` false), and are hidden from navigation menus and tag clouds.
  - A term's archive address no longer resolves. The Image Metadata block and the PhotoPress widgets show the terms as plain text.
  - The Metadata tab shows a dash in place of each taxonomy's archive address.
  - Term archives are left out of the sitemap.
  - PhotoPress's **Image Archives** template is not offered.
- **On:**
  - Each public image taxonomy has archive pages at `/<singular name>/<term>/`. The slug comes from the taxonomy's singular name ("Acme job" becomes `/acme-job/`).
  - Keywords and parent keyword taxonomies are hierarchical, with nested addresses such as `/person/family/jane/`. `/person/jane/` also resolves.
  - An archive lists public images only: unattached images and images attached to a published post.
  - In a block theme without its own template, archives use PhotoPress's **Image Archives** template: a Taxonomy Gallery of the archive's images with links to further pages.

![An image taxonomy archive with the Image Archives template](images/image-archive.png)\
*A keyword archive rendered by the Image Archives template.*

### Templates

![PhotoPress templates in the Site Editor](images/site-editor-templates.png)\
*PhotoPress's templates listed in the Site Editor.*

- **Image Pages** (`attachment`) is registered while **Attachment pages** is on.
- **Image Archives** (`taxonomy-attachment`) is registered while **Image taxonomy pages** is on.
- The templates are registered in code. Nothing is written to the theme or the database until you edit one in the Site Editor. **Reset** there restores PhotoPress's version.
- A theme's own template of the same name, or a more specific one (`taxonomy-keywords`, `taxonomy-keywords-sunset`), is used instead.
- For archives of taxonomies used only by images, WordPress looks for `taxonomy-attachment` after `taxonomy-{taxonomy}-{term}` and `taxonomy-{taxonomy}`, and before `taxonomy`. Classic themes can supply `taxonomy-attachment.php`.

### Rewrite rules

PhotoPress rebuilds the rewrite rules when the image taxonomies' addresses change: a taxonomy added, renamed or made private, **Image taxonomy pages** turned on or off, or **Image Taxonomies** turned off. The rebuild happens once, on the next request after the change, after every plugin has registered its post types and taxonomies. You do not need to resave **Settings › Permalinks**.

## WordPress integration

| Hook | Type | Code | Purpose |
|---|---|---|---|
| [`pre_option_wp_attachment_pages_enabled`](https://developer.wordpress.org/reference/hooks/pre_option_option/) | filter | [search.php#L79](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/search/search.php#L79) | Returns `'1'` or `'0'` from the saved switch. Returns WordPress's stored value while the tab has never been saved ([`attachmentPagesOption()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/search/search.php#L97)). |
| [`attachment_link`](https://developer.wordpress.org/reference/hooks/attachment_link/) | filter | [search.php#L89](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/search/search.php#L89) | Added only while attachment pages are off. Returns [`wp_get_attachment_url()`](https://developer.wordpress.org/reference/functions/wp_get_attachment_url/) ([`linkToFile()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/search/search.php#L112)). |
| [`taxonomy_template_hierarchy`](https://developer.wordpress.org/reference/hooks/type_template_hierarchy/) | filter | [ImageTemplates.php#L46](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/ImageTemplates.php#L46) | Inserts `taxonomy-attachment` before `taxonomy` for taxonomies whose only object type is `attachment` ([`withTaxonomyAttachment()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/ImageTemplates.php#L79)). |
| [`pre_get_posts`](https://developer.wordpress.org/reference/hooks/pre_get_posts/) | action | [metadata.php#L166](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L166) | On an image taxonomy archive's main query, sets `post_status` to `inherit` and limits it to public images ([`makeImagesVisibleToTaxQueries()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L2123)). |
| [`posts_where`](https://developer.wordpress.org/reference/hooks/posts_where/) | filter | [metadata.php#L137](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L137) | For queries with the `photopress_public_images` query var: unattached images, or images whose parent is published ([`onlyPublicImages()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L2169)). |
| [`wp_loaded`](https://developer.wordpress.org/reference/hooks/wp_loaded/) | action | [metadata.php#L480](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L480) | Rebuilds the rewrite rules when the taxonomies' addresses changed ([`maybeFlushRewriteRules()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L470)). |

How the switches are read:

- [`search::enabled()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/search/search.php#L49) reads the option directly so other modules can call it before the search module has registered its defaults. An unsaved `attachment_pages` falls back to [`wordpressAttachmentPages()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/search/search.php#L64).
- [`registerTaxonomies()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L1254) reads `taxonomy_pages`. A taxonomy has archive pages when it is public and the switch is on ([L1288](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/metadata.php#L1288)). With pages, [`register_taxonomy()`](https://developer.wordpress.org/reference/functions/register_taxonomy/) gets `query_var`, `rewrite` (`ep_mask` `EP_PERMALINK`), `publicly_queryable`, `show_in_nav_menus` and `show_tagcloud`. Without pages, those are `false`. `public` follows the taxonomy's **Public** switch.
- Terms are linked only when [`is_taxonomy_viewable()`](https://developer.wordpress.org/reference/functions/is_taxonomy_viewable/) is true ([`ImageTaxonomies::renderRows()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/ImageTaxonomies.php#L203), [`archiveUrl()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/metadata/ImageTaxonomies.php#L115)).
- Templates are registered with [`register_block_template()`](https://developer.wordpress.org/reference/functions/register_block_template/) as `photopress//attachment` and `photopress//taxonomy-attachment`, from `modules/gallery/templates/*.html` ([`registerTemplates()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/ImageTemplates.php#L112), [`enabledTemplates()`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/ImageTemplates.php#L97)).

Data stored:

| Option | Content |
|---|---|
| `photopress_core_search` | The tab's settings: `attachment_pages`, `taxonomy_pages`, `images_in_search`, `posts_in_search`. Registered with [`register_setting()`](https://developer.wordpress.org/reference/functions/register_setting/) and saved through `/wp/v2/settings`. |
| `photopress_taxonomy_rewrites` | MD5 hash of the taxonomies' rewrite slugs as of the last rebuild. |

The settings UI is [src/options/search.js](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/src/options/search.js).

## Limits, quirks and known issues

- **Attachment pages** applies to all attachments, not only images. WordPress's redirect and PhotoPress's link filter both act on every attachment.
- WordPress's own attachment-pages setting has no screen of its own outside `options.php`. While the tab is unsaved, a change made there shows in the switch.
- Changing any switch on the tab saves all of the tab's settings. From then on the **Attachment pages** value stored by PhotoPress decides `wp_attachment_pages_enabled`.
- A private image taxonomy never has archive pages, whatever **Image taxonomy pages** says.
- WordPress's built-in taxonomies (categories, tags) are not re-registered and are not affected by **Image taxonomy pages**.
- The templates are not registered on WordPress 6.6.

## Related

- [[Sitemaps]]
- [[Image Search]]
- [[Page Cache]]
- [[Image Taxonomies]]
- [[Image Templates and Blocks]]
- [[Taxonomy Gallery]]
