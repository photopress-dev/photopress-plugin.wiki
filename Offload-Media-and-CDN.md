# Offload Media and CDN

Works with WP Offload Media: sets the cache lifetime of the files it uploads, clears replaced images from the CloudFront distribution in front of it, and can delete replaced files from the bucket. The **Offload Media** tab of PhotoPress › Settings shows where images are stored and served, and holds the settings.

![The Offload Media tab](images/settings-offload-media-tab.png)
*The Offload Media tab with WP Offload Media inactive: its state and the settings. With it active, status tables for storage, delivery and clearing appear above the settings.*

## Requirements

- WP Offload Media (free or Pro), active. Without it the tab shows only its state. See [Behavior without WP Offload Media](#behavior-without-wp-offload-media).
- For clearing images from the CDN: WP Offload Media serving files from a delivery domain that is a CloudFront distribution, and AWS credentials allowed to call CloudFront.
- The AWS SDK that WP Offload Media bundles. PhotoPress does not bundle one.
- Background work runs through Action Scheduler, bundled with PhotoPress. See [[Background Jobs]].

## Settings

Open **PhotoPress › Settings › Offload Media**.

| Control | What it does | Default |
| --- | --- | --- |
| **Cache images for** | How long browsers and the CDN keep an image before checking for a new one. Entered as a number of hours or days. 0 uses the default. | 1 day |
| **Delete replaced files from cloud storage** | When a replacement renames an image's sizes (new dimensions or file type), deletes the old files from the bucket two days later. Saves as soon as you switch it. | Off |
| **Save** | Saves **Cache images for**. | |
| **Clear waiting images now** | Sends the queued paths to CloudFront now instead of waiting. Enabled when a distribution and credentials are found and at least one image is waiting. | |
| **Clear the whole CDN** | After confirmation, invalidates every path (`/*`) on the distribution. On a multisite network only a network admin can use it. Once in ten minutes. | |

The two **Clear** buttons and the **Clearing replaced images** section appear only when WP Offload Media serves files from a delivery domain.

### Status shown

| Section | Row | Source |
| --- | --- | --- |
| Storage | **Cloud storage** | Bucket, provider and region. |
| Storage | **Folder** | Object prefix, and whether WP Offload Media adds a dated folder per upload (object versioning). |
| Storage | **New uploads** | Whether uploads are copied to cloud storage, and whether they are removed from the server. |
| Delivery | **Served from** | The server, cloud storage directly, or the delivery domain. |
| Delivery | **CloudFront distribution** | The distribution ID found for the delivery domain, or "None found". |
| Delivery | **AWS credentials for CloudFront** | Which credentials PhotoPress uses. See [AWS credentials](#aws-credentials). |
| Clearing replaced images | | The last invalidation (time, number of images, or "everything", or its error) and the number of images waiting. |

## How it works

### Cache lifetime

PhotoPress sets the `CacheControl` argument of each object WP Offload Media uploads ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/media.php#L52)):

```
Cache-Control: max-age=<Cache images for, in seconds>, stale-while-revalidate=300
```

WP Offload Media's own default is a year. PhotoPress does not change files already in the bucket; the header applies as each file is uploaded or uploaded again.

### Clearing replaced images from CloudFront

A replaced image keeps its URL. PhotoPress has CloudFront drop the cached copy ([CdnInvalidator](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php)):

1. On `photopress_attachment_file_replaced` (a replacement through PhotoPress's REST route or Enable Media Replace), PhotoPress builds a path for the image: its folder on the delivery domain, the name it was uploaded under, and `*`. The wildcard covers its sizes, `-scaled`, and an old file type ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L107)). Images served from another host are skipped.
2. The path is added to the option `photopress_cdn_pending`. An Action Scheduler action, `photopress_cdn_invalidate`, is scheduled 15 seconds later unless one is pending ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L125)).
3. The action sends every queued path as one invalidation ([`flush`](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L148)). Up to 15 paths are sent as they are. More are widened to one wildcard per folder; more than 15 folders become `/*` ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L189)).
4. The result is stored in `photopress_cdn_last`: time, number of paths, invalidation ID, error.
5. On failure the paths are queued again and retried in five minutes. When no distribution is found for the domain, they are dropped.

The distribution is the one whose domain name or alias is WP Offload Media's delivery domain ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CloudFront.php#L119)). The lookup result, found or not, is kept for a day in the transient `photopress_cdn_distribution`. If CloudFront answers `NoSuchDistribution`, PhotoPress looks it up again, once.

When the `images.regenerate` job finishes, the whole distribution is invalidated, while a delivery domain is set ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L297)). See [[Image Sizes]].

### Clear the whole CDN

`POST /photopress/v1/cdn/invalidate` with `scope` `all` ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/media.php#L88)):

- On multisite, it needs `manage_network_options`; otherwise it returns 403 `photopress_cdn_network`. The distribution may serve other sites of the network.
- It sets the transient `photopress_cdn_all_cleared` for ten minutes. A second request in that time returns 429 `photopress_cdn_recent`.

### Deleting replaced files from the bucket

When a replacement through PhotoPress's REST route gives an image's files new names, the old files are deleted from the server. WP Offload Media leaves their copies in the bucket and no longer tracks them. With **Delete replaced files from cloud storage** on (`delete_replaced_objects`) ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L212)):

1. On `photopress_attachment_files_removed`, PhotoPress turns each removed URL into a bucket key. Only URLs on the delivery domain or a host starting with `<bucket>.s3` count.
2. It schedules `photopress_offload_delete_objects` two days later, with the bucket, region and keys. Two days is longer than a page cache keeps a page that may still show the file.
3. The action calls S3 `DeleteObjects` in chunks of 1,000 keys ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CloudFront.php#L170)). On failure it is tried again an hour later, three attempts in all ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L253)).

### AWS credentials

PhotoPress makes its AWS calls through the AWS SDK bundled with WP Offload Media ([CloudFront.php](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CloudFront.php#L41)). Credentials are looked for in this order:

| For CloudFront (invalidations) | For S3 (deleting objects) |
| --- | --- |
| 1. `PHOTOPRESS_AWS_ACCESS_KEY_ID` and `PHOTOPRESS_AWS_SECRET_ACCESS_KEY` in `wp-config.php` (with `PHOTOPRESS_AWS_SESSION_TOKEN` if defined) | 1. WP Offload Media's |
| 2. The EC2 instance's IAM role | 2. `PHOTOPRESS_AWS_*` constants |
| 3. WP Offload Media's | 3. The EC2 instance's IAM role |

WP Offload Media's credentials are read from `wp-config.php`: `access-key-id` and `secret-access-key` in `AS3CF_SETTINGS`, then `AS3CF_AWS_ACCESS_KEY_ID` / `AS3CF_AWS_SECRET_ACCESS_KEY`, then `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/OffloadMedia.php#L82)). They come last for CloudFront because they often allow only S3.

Role credentials come from the SDK's instance profile provider (1 second timeout, no retries). They are cached in the transient `photopress_aws_role_credentials` until five minutes before they expire. Off EC2, the absence is cached for an hour ([code](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CloudFront.php#L85)).

The AWS calls made are CloudFront `ListDistributions` and `CreateInvalidation`, and S3 `DeleteObjects`.

## WordPress integration

| Hook | Type | Code | Purpose |
| --- | --- | --- | --- |
| [`rest_api_init`](https://developer.wordpress.org/reference/hooks/rest_api_init/) | action | [media.php#L46](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/media.php#L46) | Registers `/cdn` and `/cdn/invalidate`. |
| `photopress_attachment_file_replaced` | action (PhotoPress) | [CdnInvalidator.php#L55](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L55) | Queues the image's path, at priority 20. |
| `photopress_attachment_files_removed` | action (PhotoPress) | [CdnInvalidator.php#L57](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L57) | Schedules deletion from the bucket. |
| `photopress_image_sizes_regenerated` | action (PhotoPress) | [CdnInvalidator.php#L58](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L58) | Invalidates the whole distribution. |
| `photopress_cdn_invalidate` | Action Scheduler action | [CdnInvalidator.php#L56](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L56) | Sends the queued paths. |
| `photopress_offload_delete_objects` | Action Scheduler action | [CdnInvalidator.php#L59](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/CdnInvalidator.php#L59) | Deletes objects. Arguments: bucket, region, keys, attempt. |

Both Action Scheduler actions are in the group `photopress`.

### Data stored

| Name | Kind | Purpose |
| --- | --- | --- |
| `photopress_core_media` | option | Settings: `cache_seconds` (integer, default 86400), `delete_replaced_objects` (boolean, default false). |
| `photopress_cdn_pending` | option | Paths waiting to be invalidated. |
| `photopress_cdn_last` | option | The last invalidation: `time`, `paths`, `all`, `invalidation`, `error`. |
| `photopress_cdn_distribution` | transient (1 day) | Distribution found for the delivery domain: `domain`, `id`. |
| `photopress_aws_role_credentials` | transient | The instance role's credentials, or an empty array off EC2. |
| `photopress_cdn_all_cleared` | transient (10 minutes) | Set when the whole CDN was cleared. |

### REST routes

Both require `manage_options`.

| Route | Method | Purpose |
| --- | --- | --- |
| `/photopress/v1/cdn` | GET | The status: `offload_media`, `plugin` (`active`, `inactive`, `missing`), `storage`, `domain`, `distribution`, `error`, `credentials` (source), `pending`, `last`. |
| `/photopress/v1/cdn/invalidate` | POST | `scope`: `pending` (default) sends the queue; `all` invalidates `/*`. Returns the status. |

## Third-party integrations

### WP Offload Media

PhotoPress keeps everything that knows WP Offload Media in one class, [OffloadMedia.php](https://github.com/photopress-dev/photopress-plugin/blob/04f8b94/modules/media/OffloadMedia.php). Its settings, by their `AS3CF_SETTINGS` keys, are the documented part. The rest is used as WP Offload Media's own add-ons use it:

| What | Used for |
| --- | --- |
| `as3cf_init` action | Receives its main object. `get_setting()` on it reads `bucket`, `region`, `provider`, `serve-from-s3`, `enable-delivery-domain`, `delivery-domain`, `remove-local-file`, `copy-to-s3`, `object-versioning`, `enable-object-prefix`, `object-prefix`. |
| `as3cf_object_meta` filter | Sets `CacheControl` on each upload. |
| `as3cf_pre_update_attachment_metadata` filter | Returns true while PhotoPress makes an image's sizes, so the finished set is uploaded once. See [[Image Sizes]] and [[Replacing Image Files]]. |
| Its bundled AWS SDK (`DeliciousBrains\WP_Offload_Media\Aws3\Aws`) | CloudFront and S3 calls. |

The delivery domain counts only when `serve-from-s3` and `enable-delivery-domain` are both on.

### Behavior without WP Offload Media

- The tab shows the plugin as missing or inactive, with a line of explanation. No status tables or buttons.
- No `Cache-Control` is set: the filter is never called.
- No invalidations: there is no delivery domain, so no path is queued.
- No bucket deletions: `scheduleDeletion` returns at once.
- Image regeneration is not blocked. See [[Image Sizes]].

## Hooks PhotoPress provides

This feature consumes PhotoPress's own actions (`photopress_attachment_file_replaced`, `photopress_attachment_files_removed`, `photopress_image_sizes_regenerated`). They are documented in [[Replacing Image Files]] and [[Image Sizes]]. It adds no hooks of its own.

## Limits, quirks and known issues

- CloudFront allows 15 wildcard paths in progress at once. Large batches are widened to folders or to `/*`.
- An invalidation after an `images.regenerate` job is always `/*`, and is not subject to the ten-minute limit of **Clear the whole CDN**.
- Replacements through Enable Media Replace are invalidated, but their renamed files are not deleted from the bucket: Enable Media Replace does not fire `photopress_attachment_files_removed`.
- **Delete replaced files from cloud storage** applies only to replacements made after it is switched on.
- Where a replaced image was not cleared, browsers and the CDN can show the old copy for up to **Cache images for**, plus 5 minutes of `stale-while-revalidate`.

## Related

- [[Image Sizes]]
- [[Replacing Image Files]]
- [[Background Jobs]]
- [[Lifecycle and Data]]
- [[Hooks Reference]]
