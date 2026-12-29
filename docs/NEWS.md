# News

Arabic headlines about Al Hilal and the Saudi Pro League, with links to the original articles. They come from
the publishers' own RSS feeds. Article text is not copied.

## Files

| Path | Content |
|---|---|
| `/v1/news/al-hilal.json` | Al Hilal |
| `/v1/news/saudi-pro-league.json` | The league and its clubs |

Feeds are read every 30 minutes. Each file holds up to 100 headlines from the last 14 days, newest first. A
story about both appears in both files with the same `id`. The schema is `schemas/news-list.schema.json`.

Both use the usual envelope, with `season` always null. `availability.is_stale` is true when no publisher
could be reached for 3 hours.

## Fields

`data` has `topic`, `topic_ar`, `count` and `articles`. Each article has:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable identifier |
| `title` | string | The publisher's headline, in Arabic |
| `url` | string | The original article |
| `source` | object | `id`, `name` and `website` of the publisher |
| `published_at` | UTC time | The publisher's own publication time |
| `topics` | array | `al-hilal`, `saudi-pro-league` or both |
| `image_url` | string or null | Null unless photos have been switched on |

Publishers: الرياضية, الشرق الأوسط, الوطن, أخبار 24, كووورة, winwin, الجزيرة نت and صدى.

Stories are sorted into topics automatically, so an occasional headline may be missing or misplaced.

## Swift

```swift
struct NewsList: Decodable {
    let topicAr: String
    let count: Int
    let articles: [NewsArticle]
}

struct NewsArticle: Decodable, Identifiable {
    struct Source: Decodable {
        let name: String
        let website: URL
    }
    let id: String
    let title: String
    let url: URL
    let source: Source
    let publishedAt: Date
    let imageUrl: URL?
}
```

Decode with `.convertFromSnakeCase` and `.iso8601`, inside the envelope described in
[IOS_INTEGRATION.md](IOS_INTEGRATION.md).

## Rules for the app

- Show the publisher's name next to every headline, and do not change the headline.
- Open `url` in `SFSafariViewController` or the browser. Do not extract the article text.
