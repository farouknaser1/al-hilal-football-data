# Videos

Details of the newest videos on Al Hilal's official YouTube channel
([@alhilal](https://www.youtube.com/@alhilal)). No video or image files are stored here, only details and links.

## Files

| Path | Content | Typical refresh |
|---|---|---|
| `/v1/videos/latest.json` | Up to 100 newest videos per channel, newest first | New uploads every 30 min; counts every 3 h |
| `/v1/videos/channels.json` | The channels followed | Daily |

Both use the same envelope as every other file, with `source` set to `YouTube` and `season` always null.
Schemas: `schemas/video-list.schema.json` and `schemas/video-channels.schema.json`.

If the files do not exist, videos have not been switched on.

## Video

`data` in `latest.json` has `count` and `videos`:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | YouTube video ID |
| `channel_id`, `channel_title` | string, string or null | The channel |
| `title`, `description` | string | As written on YouTube, usually Arabic |
| `published_at` | UTC time | Publication time |
| `duration_seconds` | integer or null | Null for live and upcoming videos |
| `live_status` | `none`, `live`, `upcoming` or null | Null when the last check is over an hour old |
| `live_status_ar` | string or null | `مباشر الآن` or `قريبًا` |
| `scheduled_start_at` | UTC time or null | For live streams and premieres |
| `url` | string | Watch page |
| `embed_url` | string or null | Null when the owner does not allow embedding: open `url` instead |
| `thumbnail_url`, `thumbnail_medium_url` | string or null | Largest available image, and a 320 px one for lists |
| `view_count`, `like_count`, `comment_count` | integer or null | Null when hidden or not published |

## Channel

`data` in `channels.json` has `count` and `channels`. Each channel has `id`, `slug`, `title`, `handle`,
`description`, `url`, `thumbnail_url`, `subscriber_count`, `video_count` and `view_count`.

## Swift

```swift
struct VideoList: Decodable {
    let count: Int
    let videos: [Video]
}

struct Video: Decodable, Identifiable {
    let id: String
    let title: String
    let publishedAt: Date
    let durationSeconds: Int?
    let liveStatus: String?
    let liveStatusAr: String?
    let url: URL
    let embedUrl: URL?
    let thumbnailMediumUrl: URL?
    let viewCount: Int?
}
```

Decode with `.convertFromSnakeCase` and `.iso8601`, inside the envelope described in
[IOS_INTEGRATION.md](IOS_INTEGRATION.md).

## Rules for the app

YouTube's [Developer Policies](https://developers.google.com/youtube/terms/developer-policies) apply to
apps that show this data:

- Play videos only in YouTube's embedded player or on YouTube. Never download them.
- Show that the content comes from YouTube, and link to the video.
- Do not keep the data on the device for more than 30 days without refreshing it.
- Link to the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the
  [Google Privacy Policy](https://policies.google.com/privacy) in the app's privacy policy.
- Do not calculate scores or rankings of your own from the counts.

When data could not be refreshed for 28 days, `data` becomes null with status `unavailable`.
