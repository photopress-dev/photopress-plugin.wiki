# Child Pages Gallery

Child Pages Gallery is a variation of the core Gallery block that shows the published pages under the page it is on. Each page appears as its featured image, or the first image of its gallery, linked to the page, with the page title as the caption. It replaced the legacy **Child Pages** block (`photopress/childpages`), removed in PhotoPress 1.10.

## Requirements

- WordPress 6.6 or later, and the block editor.
- A hierarchical post type, such as pages. The gallery shows children of the same post type as the page it is on.

## Using it

1. Edit the parent page.
2. In the block inserter, choose **Child Pages Gallery**.
3. Set the **Pages** panel, and the layout, slideshow and captions in the **PhotoPress** panel.

The editor shows no images. It shows a placeholder with a sentence such as "3 of the 4 pages under this one, each linked to it with its title, in the Masonry layout." In a template there is no page to count under, and the sentence says what the gallery will show.

![A Child Pages Gallery in the editor canvas](images/editor-child-pages-gallery-canvas.png)
*The placeholder in the canvas describes what the gallery shows.*

![The Pages panel of a Child Pages Gallery](images/editor-child-pages-gallery-panel.png)
*The Pages panel in the block settings sidebar.*

### Pages panel

| Control | What it does | Default |
|---|---|---|
| **Show heading** | Shows a heading above the pages when there are some | Off |
| **Heading** | The heading's text. Shown while **Show heading** is on | Pages |
| **Image size** | **Medium**, **Large** or **Full size** | Large |

The inserter adds the gallery with the first layout turned on in the Gallery tab and wide alignment. **Hide captions** in the **PhotoPress** panel hides the page titles.

![A Child Pages Gallery in the Rows layout](images/wporg-screenshot-8.png)
*A Child Pages Gallery on the front end, in the Rows layout.*

## How it works

### Which pages

- The children of the page being viewed, of the same post type.
- Published children only. Drafts, private, pending and scheduled pages are left out.
- In page order (the **Order** attribute), then by title.
- At most 100 pages.

### Which image

1. The page's featured image.
2. Without one, the first image of the first gallery in the page's content ([gallery::firstImage](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/gallery.php#L359)). Galleries nested in other blocks count. For a gallery that keeps its images, this is its first image block, or the first ID of a gallery saved before WordPress 5.9 or of the legacy PhotoPress Gallery block. For a dynamic gallery, it is the first image WordPress shows.
3. A page with neither is left out.

Each image links to its page. The caption is the page title, also linked to the page. The gallery renders as a core Gallery block, so PhotoPress layouts and the slideshow apply. With no pages to show, the gallery renders nothing.

### Cache purges when pages change

The gallery is built when the page is viewed, so the parent page's stored content never changes. A page cache holds a copy of the parent page. PhotoPress announces the parent page as changed when a child page changes in a way the gallery shows:

- A child page published, unpublished, trashed or deleted.
- A child page moved to another parent. Both parents are announced.
- A child page's title, slug or page order changed.
- A child page's featured image added, changed or removed.
- For a child page without a featured image: its content changed, or the images its gallery shows changed.

The parent is announced only when it shows its child pages: a Child Pages Gallery or a legacy Child Pages block in its content, or either block in any template or template part edited in the Site Editor ([showsChildPages](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L131)).

## Legacy Child Pages block

PhotoPress 1.10 removes the **Child Pages** block (`photopress/childpages`). On the first request after the update, a one-off background job converts each one saved in a post, page, template, template part or synced pattern into a Child Pages Gallery ([GalleryUpgrade](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/GalleryUpgrade.php#L57), [convert](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/LegacyChildPages.php#L45)). The conversion is an edit of the post, saved as a revision. It keeps the legacy block's settings:

| Legacy setting | Child Pages Gallery | Legacy default |
|---|---|---|
| **Columns** | `columns` (core columns layout) | 2 |
| Image size | `sizeSlug` | medium |
| **Crop images** | `imageCrop` | On |
| **Padding** | Block spacing (`style.spacing.blockGap`) | 10 px |
| Alignment, additional CSS class | Kept | — |

A legacy block the job did not reach, such as one in a theme's template file or in content imported later, is rendered as the Child Pages Gallery it would become ([render](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/LegacyChildPages.php#L27)). The editor shows it as a block it does not support.

| | Legacy Child Pages | Child Pages Gallery |
|---|---|---|
| Image | Featured image only | Featured image, or the first image of the page's gallery |
| Page without an image | Shown as its title alone | Left out |
| Number of pages | All published children | Up to 100 |
| Layouts | Columns (**Columns**, **Padding**, **Crop images**) | Core columns or any PhotoPress layout |
| Slideshow | No | Yes |

## WordPress integration

| Hook | Type | Code | Purpose |
|---|---|---|---|
| [`pre_render_block`](https://developer.wordpress.org/reference/hooks/pre_render_block/) | filter | [ImageTemplates.php#L41](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ImageTemplates.php#L41) | Renders a `core/gallery` with `photopressSource` `children` ([childPageItems](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ImageTemplates.php#L243)) |
| [`wp_after_insert_post`](https://developer.wordpress.org/reference/hooks/wp_after_insert_post/) | action | [ChildPagesGallery.php#L32](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L32) | Compares a saved page with its previous state and announces its parent ([pageSaved](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L42)) |
| [`deleted_post`](https://developer.wordpress.org/reference/hooks/deleted_post/) | action | [ChildPagesGallery.php#L33](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L33) | A published page deleted: announces its parent |
| `photopress_post_changed` | action | [ChildPagesGallery.php#L34](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L34) | With `gallery` in the context: a child page's gallery changed; announces its parent when the child has no featured image |
| [`added_post_meta`](https://developer.wordpress.org/reference/hooks/added_meta_type_meta/), [`updated_post_meta`](https://developer.wordpress.org/reference/hooks/updated_meta_type_meta/), [`deleted_post_meta`](https://developer.wordpress.org/reference/hooks/deleted_meta_type_meta/) | action | [ChildPagesGallery.php#L36](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L36) | `_thumbnail_id` changed: announces the parent |
| [`pre_render_block`](https://developer.wordpress.org/reference/hooks/pre_render_block/) | filter | [LegacyChildPages.php#L23](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/LegacyChildPages.php#L23) | Renders a legacy `photopress/childpages` block as its Child Pages Gallery |
| [`wp_loaded`](https://developer.wordpress.org/reference/hooks/wp_loaded/) | action | [GalleryUpgrade.php#L39](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/GalleryUpgrade.php#L39) | Starts the `gallery.upgrade` job once per site ([maybeStart](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/GalleryUpgrade.php#L43)) |

The job saves converted posts with [`serialize_blocks()`](https://developer.wordpress.org/reference/functions/serialize_blocks/) and [`wp_update_post()`](https://developer.wordpress.org/reference/functions/wp_update_post/), between [`kses_remove_filters()`](https://developer.wordpress.org/reference/functions/kses_remove_filters/) and [`kses_init()`](https://developer.wordpress.org/reference/functions/kses_init/). The variation is registered in [gallery-layouts.js#L193](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/src/variations/gallery-layouts.js#L204); its editor UI is [ChildPagesGalleryEdit](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/src/variations/gallery-layouts.js#L516).

### Rendering

[childPageItems](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ImageTemplates.php#L243) takes the parent from [`get_the_ID()`](https://developer.wordpress.org/reference/functions/get_the_id/), or [`get_queried_object_id()`](https://developer.wordpress.org/reference/functions/get_queried_object_id/) outside the loop. It returns nothing unless the parent's post type passes [`is_post_type_hierarchical()`](https://developer.wordpress.org/reference/functions/is_post_type_hierarchical/). It queries [`get_posts()`](https://developer.wordpress.org/reference/functions/get_posts/) with `post_parent`, `post_status => publish`, `orderby => menu_order ASC, title ASC` and `numberposts => 100`, and takes each image from [`get_post_thumbnail_id()`](https://developer.wordpress.org/reference/functions/get_post_thumbnail_id/) or `gallery::firstImage()`. Each image block has `linkDestination` `custom`.

For a dynamic gallery, `gallery::firstImage()` calls core's `block_core_gallery_resolve_dynamic_source()` when it exists.

### Data stored

The block's settings are stored in the post's block markup. The edited-template check runs one query per request, over up to 100 published `wp_template` and `wp_template_part` posts.

| Data | Where | Lifetime |
|---|---|---|
| `photopress_gallery_upgrade` | Option: the version of the upgrade job that was started | Deleted on uninstall |

## Third-party integrations

**Proxy Cache Purge.** The parent page's announcement is the `photopress_post_changed` action. PhotoPress's page cache integration ([[Page Cache]]) purges the page through Proxy Cache Purge's documented hooks. Without Proxy Cache Purge active, the action fires and no purge is sent.

## Hooks PhotoPress provides

| Hook | Type | Arguments | When | Code |
|---|---|---|---|---|
| `photopress_post_changed` | action | `int $id`, `array $context` (empty here) | A page that shows its child pages has a child page that changed | [ChildPagesGallery.php#L122](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/ChildPagesGallery.php#L122); documented at [GalleryAdd.php#L768](https://github.com/photopress-dev/photopress-plugin/blob/93f2056/modules/gallery/GalleryAdd.php#L755) |

## Limits, quirks and known issues

- The editor's count of pages shown is an estimate. It counts a child with a featured image, or with a gallery in its rendered content. The front end decides.
- One template or template part edited in the Site Editor that holds either block makes every page count as showing its child pages, for purges.
- A converted legacy block shows only child pages that have an image; the legacy block also listed those without one, by title.
- A Child Pages Gallery placed in a post of a non-hierarchical type renders nothing.

## Related

- [[Gallery Layouts]]
- [[Taxonomy Gallery]]
- [[Page Cache]]
- [[Hooks Reference]]
