# iOS integration

Static JSON over HTTPS. No key, no login, `GET` only.

```
Base URL: https://YOUR-NAME.github.io/al-hilal-football-data/v1/
```

All `path` values (`detail_path`, `logo_path`, `index.json` entries) are relative to this URL.

## Models

Every file has the same envelope. Every documented key is always present; missing values are `null`.

```swift
import Foundation

struct Envelope<T: Decodable>: Decodable {
    let schemaVersion: Int
    let generatedAt: Date
    let updatedAt: Date?
    let source: String
    let season: String?
    let availability: Availability
    let data: T?
}

struct Availability: Decodable {
    let status: String      // available, not_yet_published, unavailable, not_collected
    let isStale: Bool
    let reason: String?
}

struct Team: Decodable, Identifiable {
    let id: Int?
    let nameEn: String
    let nameAr: String?
    let displayName: String
    let logoPath: String?
    let isAlHilal: Bool
}

struct Competition: Decodable {
    let id: Int?
    let nameEn: String
    let nameAr: String?
    let displayName: String
}

struct Score: Decodable {
    let home: Int
    let away: Int
}

struct MatchStatus: Decodable {
    let code: String        // SCHEDULED, LIVE, HT, FT, AET, PENS, POSTPONED, CANCELLED, SUSPENDED, UNVERIFIED
    let nameEn: String
    let nameAr: String?
    let minute: String?
    let isLive: Bool
    let isFinished: Bool
    let liveValidUntil: Date?
}

struct Match: Decodable, Identifiable {
    let id: Int
    let competition: Competition
    let kickoffUtc: Date?
    let matchDate: String   // yyyy-MM-dd, Central European calendar date
    let status: MatchStatus
    let home: Team
    let away: Team
    let score: Score?
    let halfTimeScore: Score?
    let penaltyScore: Score?
    let winner: String?     // home, away, draw
    let detailPath: String?
}

struct MatchList: Decodable {
    let count: Int
    let matches: [Match]
}

struct StandingEntry: Decodable {
    let position: Int
    let team: Team
    let played: Int
    let won: Int
    let drawn: Int
    let lost: Int
    let goalDifference: Int
    let points: Int
}

struct Standings: Decodable {
    let season: String?
    let table: [StandingEntry]
}

struct DataStatus: Decodable {
    let overall: String     // ok, degraded, stale, quota_limited, error
    let overallAr: String
    let lastRunAt: Date?
    let clientStaleAfterMinutes: Int
}
```

`matchDate` is a plain date, so decode it as `String`. Decode `status` and `code` as `String` too: an
unknown future value then cannot break decoding.

## Client

```swift
enum FootballAPIError: Error {
    case badResponse(Int)
    case unsupportedVersion(Int)
}

struct FootballAPI {
    let baseURL: URL
    var session: URLSession = .shared

    static func makeDecoder() -> JSONDecoder {
        let decoder = JSONDecoder()
        decoder.keyDecodingStrategy = .convertFromSnakeCase
        decoder.dateDecodingStrategy = .iso8601
        return decoder
    }

    func load<T: Decodable>(_ type: T.Type, from path: String) async throws -> Envelope<T> {
        // Revalidates with the server's ETag, so unchanged files cost almost nothing.
        let request = URLRequest(
            url: baseURL.appendingPathComponent(path),
            cachePolicy: .reloadRevalidatingCacheData
        )
        let (data, response) = try await session.data(for: request)
        let code = (response as? HTTPURLResponse)?.statusCode ?? 0
        guard code == 200 else { throw FootballAPIError.badResponse(code) }
        let envelope = try Self.makeDecoder().decode(Envelope<T>.self, from: data)
        guard envelope.schemaVersion == 1 else {
            throw FootballAPIError.unsupportedVersion(envelope.schemaVersion)
        }
        return envelope
    }
}
```

```swift
let api = FootballAPI(baseURL: URL(string: "https://YOUR-NAME.github.io/al-hilal-football-data/v1/")!)
let results = try await api.load(MatchList.self, from: "club/al-hilal/results.json")
let table = try await api.load(Standings.self, from: "leagues/saudi-pro-league/standings.json")
```

## What to load

| Screen | File |
|---|---|
| Home | `club/al-hilal/next-match.json`, `club/al-hilal/results.json` |
| Fixtures | `club/al-hilal/fixtures.json` |
| Match | `matches/{id}.json`, then `events`, `lineups`, `statistics` under `matches/{id}/` |
| Table | `leagues/saudi-pro-league/standings.json` |
| League statistics | `top-scorers.json`, `top-assists.json`, `top-cards.json` under `leagues/saudi-pro-league/` |
| Squad | `club/al-hilal/squad.json`; `players.json` adds statistics |
| Sync check | `index.json`; reload only files whose `content_hash` changed |

Files change at most every 15 minutes, and Pages caches for up to 10. Polling faster than once a minute
during a match gains nothing.

## Freshness

A static file cannot know that the collector has stopped. Check it in the app:

```swift
extension MatchStatus {
    /// Never show an old score as live.
    func isLiveNow(at now: Date = .now) -> Bool {
        guard isLive, let limit = liveValidUntil else { return false }
        return now < limit
    }
}

extension DataStatus {
    /// True when the collector has not reported for longer than expected.
    func isOutdated(at now: Date = .now) -> Bool {
        guard let lastRunAt else { return true }
        return now.timeIntervalSince(lastRunAt) > Double(clientStaleAfterMinutes) * 60
    }
}
```

- Show `meta/data-status.json` → `last_run_at` as the last update time (آخر تحديث).
- If `availability.is_stale` is true, or `isOutdated()` is, keep showing the data with a notice.
- `last_run_at` moves at least once an hour while all is well, not on every run.

## Errors

| Case | Do |
|---|---|
| No connection, 5xx | Show the last saved copy with its date |
| 404 on a match file | The match was withdrawn; reload the fixture list |
| `data` is `null` | Use `availability.status`: "not yet" for `not_yet_published`, "not available" for `unavailable` |
| Unknown `schema_version` | Ask the user to update the app |

## Arabic

- Show `display_name`: Arabic when known, otherwise the original name.
- `name_ar` can be `null`, mostly for players. `name_ar_status` is `common_usage` for the usual media
  spelling and `verified` once checked against an official source.
- Text is ordinary UTF-8. Do not reverse it; SwiftUI handles right-to-left.
- For kickoff in Saudi time, format `kickoff_utc` with `TimeZone(identifier: "Asia/Riyadh")`.
- The logo URL is `baseURL.appendingPathComponent(logoPath)`. Show a placeholder when it is `nil`.
