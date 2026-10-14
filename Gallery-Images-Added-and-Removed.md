# Gallery Images Added and Removed

PhotoPress adds an uploaded image to a post's Gallery block when a REST client names the gallery in the upload, and takes an image deleted from the Media Library out of the galleries that show it. The first serves publishing tools that upload over the REST API. The second is the Gallery tab's **Remove deleted images** switch.

## Requirements

- WordPress 6.6 or later. Galleries are core Gallery blocks (`core/gallery`) with image blocks inside, the format of WordPress 5.9 and later.
- Adding: an authenticated REST client, for example with an application password. The user needs the `upload_files` capability and the right to edit the target post.
- Dynamic galleries (a Gallery block that shows the post's attached images) need a WordPress version whose Gallery block has dynamic content (`dynamicContent` with the source `core/attached-media`).

## Settings

Open **PhotoPress › Settings › Gallery**.

| Control | What it does | Default |
|---|---|---|
| **Remove deleted images** | Removes images from galleries when they are deleted from the Media Library | On |

![The Remove deleted images switch in the Gallery tab](images/settings-gallery-remove-deleted-images.png)\
*The Remove deleted images switch.*

Adding images through the REST API has no setting. It is used only when a request includes the `photopress_gallery` field.

## How it works

### Adding an uploaded image to a gallery

Send the target with the upload to `POST /wp-json/wp/v2/media`:

```
photopress_gallery[post]=123              the post with the gallery (required)
photopress_gallery[gallery]=spring-2026   the gallery's HTML anchor, when the post has more than one
photopress_gallery[replace]=true          remove the gallery's images first
```

The same field is accepted by `POST /wp-json/photopress/v1/media/<id>/file`, which replaces an image's file ([[Replacing Image Files]]). A replaced image is never attached to a post by this field.

**Before the upload.** The target is checked with the rest of the request. The request is refused, and nothing is uploaded, when:

| Error code | Status | Reason |
|---|---|---|
| `rest_cannot_create` | 401 or 403 | The user may not upload files |
| `rest_invalid_param` | 400 | The post does not exist, is an attachment or a revision, or its post type has no editor |
| `rest_cannot_edit` | 401 or 403 | The user may not edit the post |

**Which gallery.** The gallery whose anchor matches `gallery`. The anchor is the block's **HTML anchor** setting, or the `id` of its figure. Without `gallery`, the post's only Gallery block. Galleries nested in other blocks count. A Taxonomy Gallery or Child Pages Gallery is not one to add to, and does not count: its images are chosen when the page is viewed.

**Static galleries** keep their images in the post as image blocks:

- The new image block goes after the gallery's last image.
- It copies the last image's format: its size, link kind, lightbox, classes and markup.
- It takes everything that belongs to an image from the new one: its ID, file, alt text, caption and link. A size, crop or custom link set on the copied image is not carried over. A custom link becomes no link.
- An image already in the gallery is not added again.
- The post is saved as an edit: a revision where the post type keeps them, and a new modified date.
- With `replace`, the new image takes the place of all the gallery's images, in the format of its last one. The images taken out stay in the Media Library. A publishing tool sends `replace` with the first image of a set and adds the rest without it.

**Dynamic galleries** show the images attached to the post:

- A new image is added by attaching it to the post. An image the upload already attached to the post (core's `post` field) is in the gallery as uploaded.
- An existing image is never attached or moved. Attaching an image moves its attachment page, whose URL includes the parent post.
- `replace` is refused for a dynamic gallery: removing images would mean detaching them.

**The upload stands either way.** The result is in the response's `photopress_gallery` object:

```json
"photopress_gallery": {
  "mode": "static",
  "added": true,
  "attached": false,
  "gallery": "spring-2026"
}
```

| Key | Meaning |
|---|---|
| `mode` | `static`, `dynamic`, or `null` when the post or the gallery was not found |
| `added` | Whether the image is now in the gallery because of this request |
| `attached` | Whether the image was attached to the post |
| `gallery` | The anchor of the gallery used |
| `replaced` | With `replace`: whether the gallery's images were replaced |
| `code`, `message` | Why the image was not added, or not replaced |
| `anchors` | With `photopress_gallery_not_found` or `photopress_gallery_ambiguous`: the post's gallery anchors |

| Code | Reason |
|---|---|
| `photopress_gallery_no_post` | The post does not exist |
| `photopress_gallery_none` | The post has no gallery |
| `photopress_gallery_not_found` | No gallery has the anchor given |
| `photopress_gallery_generated` | The anchor names a Taxonomy Gallery or Child Pages Gallery |
| `photopress_gallery_ambiguous` | The post has more than one gallery and no anchor was given |
| `photopress_gallery_post_locked` | Another user is editing the post. The gallery was not changed. |
| `photopress_gallery_old_format` | The gallery is in the format of WordPress before 5.9. Open the post in the editor once to update it |
| `photopress_gallery_empty` | The gallery has no image to copy the format of. Add the first image in the editor |
| `photopress_gallery_no_file` | The image has no file to show |
| `photopress_gallery_unknown_source` | A dynamic gallery with a source other than `core/attached-media` |
| `photopress_gallery_reparent` | A dynamic gallery, and the image is an existing one attached elsewhere or unattached |
| `photopress_gallery_replace_dynamic` | `replace` sent for a dynamic gallery |

Without `replace`, an image already in a static gallery returns `added: false` with no code.

### Removing deleted images from galleries

With **Remove deleted images** on, deleting an image from the Media Library removes it from every gallery that shows it:

- **Static galleries:** the image's block is removed from each post, in an edit of the post. The edit is saved as a revision where the post type keeps them, with a new modified date, whoever the post belongs to.
- **A post another user has open in the editor** is left until they are done: their next save would write the image back. It is tried again every 5 minutes for up to 24 hours. A block their save wrote back is removed then.
- A gallery left with no images stays, empty.
- **Dynamic galleries** lose the image with its attachment. The post the image was attached to is announced as changed (`photopress_post_changed`).
- Only Gallery blocks are changed. An Image block outside a gallery, a gallery saved before WordPress 5.9, and the legacy PhotoPress Gallery block keep the deleted image.

**Which posts are searched.** Posts of every post type that supports the editor, except attachments and revisions. This includes posts, pages and other block content types such as synced patterns and Site Editor templates. Posts of every status but `auto-draft` are searched: published, draft, pending, private, scheduled and trashed.

The images deleted in one request are removed together at the end of the request, with one search of the posts.

## WordPress integration

### Adding

| Hook | Type | Code | Purpose |
|---|---|---|---|
| [`rest_api_init`](https://developer.wordpress.org/reference/hooks/rest_api_init/) | action | [GalleryAdd.php#L65](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L65) | Registers the `photopress_gallery` field on `attachment` with [`register_rest_field()`](https://developer.wordpress.org/reference/functions/register_rest_field/) ([registerField](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L123)) |
| [`rest_request_after_callbacks`](https://developer.wordpress.org/reference/hooks/rest_request_after_callbacks/) | filter | [GalleryAdd.php#L66](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L66) | Adds the image once core has finished with it, and puts the result in the response ([addPending](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L186)) |
| [`add_attachment`](https://developer.wordpress.org/reference/hooks/add_attachment/) | action | [GalleryAdd.php#L67](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L67) | An image uploaded into a post with a dynamic gallery: announces the post |
| [`attachment_updated`](https://developer.wordpress.org/reference/hooks/attachment_updated/) | action | [GalleryAdd.php#L68](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L68) | An image attached, moved or detached, or its date or title changed: announces the posts with dynamic galleries involved |
| `photopress_replace_file_args` | filter | [GalleryAdd.php#L69](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L69) | Adds the `photopress_gallery` argument to the replace-file route |
| `photopress_replace_file_response` | filter | [GalleryAdd.php#L70](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L70) | Adds the replaced image to the gallery and puts the result in the response |

- The field's `update_callback` only records the target ([remember](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L170)). On an upload, core makes the image sizes after the fields are saved, and the new image block needs them.
- The target is checked by the field's `validate_callback` ([validateTarget](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L138)), with [`rest_validate_value_from_schema()`](https://developer.wordpress.org/reference/functions/rest_validate_value_from_schema/) and [`current_user_can()`](https://developer.wordpress.org/reference/functions/current_user_can/) for `upload_files` and `edit_post`. The field schema has `context: edit` and `additionalProperties: false`.
- [add](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L217) reads the post with [`parse_blocks()`](https://developer.wordpress.org/reference/functions/parse_blocks/), refuses a post locked by another user ([`wp_check_post_lock()`](https://developer.wordpress.org/reference/functions/wp_check_post_lock/)), and saves with [`serialize_blocks()`](https://developer.wordpress.org/reference/functions/serialize_blocks/) and [`wp_update_post()`](https://developer.wordpress.org/reference/functions/wp_update_post/). The save fires `edit_post`, which page caches act on.
- The new block is built by [imageBlockFrom](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L573) with `WP_HTML_Tag_Processor`. It drops the attributes in [`IMAGE_ATTRS_NOT_COPIED`](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L54), the `is-resized` class, `srcset`, `sizes` and `title`, and the `width`, `height`, `aspect-ratio`, `object-fit` and `object-position` styles. It sets the image's own width and height where the copied image had them.
- A dynamic gallery's image is attached with `wp_update_post()` setting `post_parent` ([addToDynamic](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L304)). Whether an image is already in a gallery is read from core's `block_core_gallery_resolve_dynamic_source()` for a dynamic gallery, and from the image blocks' `id` or `wp-image-<id>` class for a static one.

### Removing

| Hook | Type | Code | Purpose |
|---|---|---|---|
| [`delete_attachment`](https://developer.wordpress.org/reference/hooks/delete_attachment/) | action | [GalleryRemove.php#L51](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L51) | Records each deleted image and its parent, before the image is gone ([imageDeleted](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L66)) |
| [`shutdown`](https://developer.wordpress.org/reference/hooks/shutdown/) | action | [GalleryRemove.php#L75](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L75) | Priority 1: removes the request's deleted images, before plugins that act at shutdown, such as a page cache sending purges ([removeDeleted](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L84)) |
| `photopress_gallery_remove_retry` | action (Action Scheduler) | [GalleryRemove.php#L60](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L60) | A post that was locked: tried again ([retry](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L130)). Registered whether or not the switch is on, so a retry scheduled before it was turned off ends |

- The hooks are added only while the switch is on ([gallery.php#L62](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/gallery.php#L62)).
- [postsWith](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L144) runs one `SELECT` on `wp_posts` per 50 images. It matches post types from [`get_post_types_by_support( 'editor' )`](https://developer.wordpress.org/reference/functions/get_post_types_by_support/) less `attachment` and `revision`, `post_status <> 'auto-draft'`, content containing `<!-- wp:gallery`, and content containing `wp-image-<id>`. The parsed blocks then decide, by the image block's `id` attribute or its `wp-image-<id>` class.
- [removeUnlessLocked](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L110) checks [`wp_check_post_lock()`](https://developer.wordpress.org/reference/functions/wp_check_post_lock/). For a locked post it schedules `photopress_gallery_remove_retry` with [`as_schedule_single_action()`](https://actionscheduler.org/api/) in the group `photopress`, with the post ID, the image IDs and the time of the deletion.
- [removeFromPost](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryRemove.php#L182) saves with `wp_update_post()` between [`kses_remove_filters()`](https://developer.wordpress.org/reference/functions/kses_remove_filters/) and [`kses_init()`](https://developer.wordpress.org/reference/functions/kses_init/). The post may hold markup its author could save and the user deleting the image could not. Only image blocks are taken out.

### Data stored

Nothing of its own. Changes are made to `post_content`, `post_parent` and the post's revisions.

## Hooks PhotoPress provides

| Hook | Type | Arguments | When | Code |
|---|---|---|---|---|
| `photopress_post_changed` | action | `int $id` (post or attachment ID), `array $context` | What a post shows changed though WordPress did not save it as an edit. Here with `gallery => true`: a dynamic gallery gained, lost or reordered an image | [GalleryAdd.php#L801](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L801) |

`$context` keys, from the action's documentation ([GalleryAdd.php#L755](https://github.com/photopress-dev/photopress-plugin/blob/3f35856/modules/gallery/GalleryAdd.php#L755)):

| Key | Meaning |
|---|---|
| `files` | URLs of its files that changed |
| `content` | `true` when its stored content was rewritten in place |
| `gallery` | `true` when the images its gallery shows changed: one gained, lost, reordered or replaced |

The fields of the replace-file route come from `photopress_replace_file_args` and `photopress_replace_file_response`, which the media module provides.

## Limits, quirks and known issues

- A post still locked 24 hours after the deletion keeps the image block.
- In the request that deletes the image, a lock held by the deleting user is not counted. If that user has the post open in another tab, their save writes the image back.
- A static gallery with no image blocks cannot take an image over REST (`photopress_gallery_empty`). Add the first image in the editor.
- The search reads `post_content` with `LIKE` over every post of the searched types. On a large site, deleting many images in one request runs one such query per 50 images.

## Related

- [[Replacing Image Files]]
- [[Gallery Layouts]]
- [[Page Cache]]
- [[Hooks Reference]]
- [[Taxonomy Gallery]]
- [[Child Pages Gallery]]
