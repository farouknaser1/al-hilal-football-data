# Public API reference

Version 1. Static JSON, UTF-8, `GET` only.

```
https://YOUR-NAME.github.io/al-hilal-football-data/v1/
```

If Pages is unavailable, the same files are at
`https://raw.githubusercontent.com/YOUR-NAME/al-hilal-football-data/main/v1/`.

Examples below are **illustrative**: lists are cut to one entry and values come from test data.
The JSON Schemas in `schemas/` are the exact contract.

## Files

| Path | Content | Typical refresh |
|---|---|---|
| `/v1/index.json` | Manifest of all files with content hashes | Hourly, or with any change |
| `/v1/club/al-hilal.json` | Club information | Up to every 6 h |
| `/v1/club/al-hilal/squad.json` | First-team squad | Daily |
| `/v1/club/al-hilal/players.json` | Squad with profiles, statistics and recent matches | Each profile weekly |
| `/v1/club/al-hilal/fixtures.json` | Matches not finished yet, soonest first | Every 15 min when live, else up to 6 h |
| `/v1/club/al-hilal/results.json` | Finished matches, newest first | After matches, else up to 6 h |
| `/v1/club/al-hilal/next-match.json` | The live match, otherwise the next one | Every 15 min when live, hourly on match day |
| `/v1/club/al-hilal/top-scorers.json` | League scorers filtered to Al Hilal; `rank` is the league rank | Daily, every 6 h on match day |
| `/v1/leagues/saudi-pro-league.json` | League and its teams | Up to every 3 h |
| `/v1/leagues/saudi-pro-league/standings.json` | Full table with form | Every 6 h, hourly on match days |
| `/v1/leagues/saudi-pro-league/fixtures.json` | All known league matches this season, by date | Every 30 to 60 min while league matches are on |
| `/v1/leagues/saudi-pro-league/top-scorers.json` | Top scorers | Daily, more often on match days |
| `/v1/leagues/saudi-pro-league/top-assists.json` | Top assists | Daily, more often on match days |
| `/v1/leagues/saudi-pro-league/top-cards.json` | Most cards | Daily, more often on match days |
| `/v1/matches/{match-id}.json` | One Al Hilal match | Every 15 min when live |
| `/v1/matches/{match-id}/events.json` | Goals, assists, cards, substitutions | Every 15 min when live |
| `/v1/matches/{match-id}/lineups.json` | Starting XI and substitutes | From 75 min before kickoff until published |
| `/v1/matches/{match-id}/statistics.json` | Team statistics | Every 15 min when live |
| `/v1/news/al-hilal.json`, `/v1/news/saudi-pro-league.json` | Arabic headlines, see [NEWS.md](NEWS.md) | Every 30 min |
| `/v1/videos/latest.json`, `/v1/videos/channels.json` | YouTube videos, see [VIDEOS.md](VIDEOS.md) | Every 30 min to daily |
| `/v1/meta/data-status.json` | Freshness, failures and quota | Hourly, or with any change |
| `/v1/assets/teams/{team-id}.png` | Club logo; use the `logo_path` you are given | Monthly |

Match files exist for Al Hilal matches only. Refresh times are targets; GitHub may run jobs late.

## Envelope

Required in every file. "or null" marks values that can be missing; the key itself is always there.

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | integer | `1` |
| `generated_at` | UTC time | When this file was written |
| `updated_at` | UTC time or null | When its content last changed at the provider |
| `source` | string | `SportAPI.ai`, `YouTube` in `/v1/videos/`, or `Arabic news publishers (RSS)` in `/v1/news/` |
| `source_endpoints` | array of string | Provider endpoints the data came from |
| `source_updated_at` | UTC time or null | The provider's own timestamp, where it gives one |
| `season` | string or null | For example `2026/27` |
| `locale` | string | `ar` |
| `availability.status` | string | `available`, `not_yet_published`, `unavailable`, `not_collected` |
| `availability.is_stale` | boolean | The last refresh failed or is overdue |
| `availability.reason` | string or null | Short code explaining the status |
| `data` | object or null | Content described below; `null` unless `available` |

A file whose content has not changed is not rewritten, so an old `generated_at` is normal. Use
`meta/data-status.json` → `last_run_at` to see when the collector last ran.

## Shared objects

`Localized` types carry `name_en`, `name_ar` (may be null) and `display_name` (always usable).

### Localized

| Field | Type |
|---|---|
| `name_en` | string |
| `name_ar` | string or null |
| `display_name` | string |

### Team

| Field | Type |
|---|---|
| `id` | integer or null |
| `name_en` | string |
| `name_ar` | string or null |
| `display_name` | string |
| `short_name_en` | string or null |
| `slug` | string or null |
| `logo_path` | string or null |
| `is_al_hilal` | boolean |

### Competition

| Field | Type |
|---|---|
| `id` | integer or null |
| `name_en` | string |
| `name_ar` | string or null |
| `display_name` | string |
| `provider_name` | string |
| `slug` | string or null |

### Person

| Field | Type |
|---|---|
| `name_en` | string |
| `name_ar` | string or null |
| `display_name` | string |
| `name_ar_status` | `verified`, `common_usage` or null |

### PlayerRef

| Field | Type |
|---|---|
| `name_en` | string |
| `name_ar` | string or null |
| `display_name` | string |
| `name_ar_status` | `verified`, `common_usage` or null |
| `id` | integer or null |

### ScorePair

| Field | Type |
|---|---|
| `home` | integer |
| `away` | integer |

### Match

| Field | Type |
|---|---|
| `id` | integer |
| `competition` | Competition |
| `season` | string or null |
| `stage` | Localized or null |
| `kickoff_utc` | string (UTC time) or null |
| `match_date` | string (date) |
| `status` | Status |
| `home` | Team |
| `away` | Team |
| `score` | ScorePair or null |
| `half_time_score` | ScorePair or null |
| `penalty_score` | ScorePair or null |
| `winner` | `home`, `away`, `draw` or null |
| `venue` | Venue or null |
| `al_hilal` | ClubPerspective or null |
| `detail_path` | string or null |

### Status

| Field | Type |
|---|---|
| `code` | `SCHEDULED`, `LIVE`, `HT`, `FT`, `AET`, `PENS`, `POSTPONED`, `CANCELLED`, `SUSPENDED`, `UNVERIFIED` |
| `name_en` | string |
| `name_ar` | string or null |
| `minute` | string or null |
| `is_live` | boolean |
| `is_finished` | boolean |
| `live_valid_until` | string (UTC time) or null |

### Venue

| Field | Type |
|---|---|
| `stadium` | Localized or null |
| `city` | Localized or null |
| `basis` | `"home_club_stadium"` |

### ClubPerspective

| Field | Type |
|---|---|
| `side` | `home`, `away` |
| `side_ar` | string |
| `outcome` | `win`, `draw`, `loss` or null |
| `outcome_ar` | string or null |

### SquadMember

| Field | Type |
|---|---|
| `player` | PlayerRef |
| `position_en` | string or null |
| `position_ar` | string or null |
| `shirt_number` | integer or null |
| `nationality_code` | string or null |
| `nationality_ar` | string or null |
| `date_of_birth` | string (date) or null |
| `height` | number or null |
| `weight` | number or null |

## `/v1/index.json`

Manifest of all files with content hashes. Schema: `schemas/index.schema.json`.

### `data` (Index)

| Field | Type |
|---|---|
| `name` | string |
| `base_url` | string or null |
| `team` | Team or null |
| `league` | Competition or null |
| `files` | array of IndexFile |

### IndexFile

| Field | Type |
|---|---|
| `path` | string |
| `schema_path` | string |
| `status` | `available`, `not_yet_published`, `unavailable`, `not_collected` |
| `is_stale` | boolean |
| `updated_at` | string (UTC time) or null |
| `content_hash` | string or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T13:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [],
  "source_updated_at": null,
  "season": null,
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "name": "Al Hilal Football Data",
    "base_url": "https://example.github.io/data/v1/",
    "team": {
      "id": 24674,
      "name_en": "Al Hilal",
      "name_ar": "الهلال",
      "display_name": "الهلال",
      "short_name_en": "Hilal",
      "slug": "al-hilal",
      "logo_path": "assets/teams/24674.png",
      "is_al_hilal": true
    },
    "league": {
      "id": 87,
      "name_en": "Saudi Pro League",
      "name_ar": "دوري روشن السعودي",
      "display_name": "دوري روشن السعودي",
      "provider_name": "Saudi Arabian League",
      "slug": "saudi-pro-league"
    },
    "files": [
      {
        "path": "club/al-hilal.json",
        "schema_path": "../schemas/club.schema.json",
        "status": "available",
        "is_stale": false,
        "updated_at": "2026-12-29T12:00:00Z",
        "content_hash": "6beb1eb35042735f5d1c1fa3a6b25133bd10c2947dc9442dfe92a449188fdb49"
      }
    ]
  }
}
```
</details>

## `/v1/club/al-hilal.json`

Club information. Schema: `schemas/club.schema.json`.

### `data` (ClubData)

| Field | Type |
|---|---|
| `team` | Team |
| `country` | Localized or null |
| `city` | Localized or null |
| `stadium` | Localized or null |
| `coach` | Person or null |
| `founded_year` | integer or null |
| `competitions` | array of Competition |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /teams/{id}"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "team": {
      "id": 24674,
      "name_en": "Al Hilal",
      "name_ar": "الهلال",
      "display_name": "الهلال",
      "short_name_en": "Hilal",
      "slug": "al-hilal",
      "logo_path": "assets/teams/24674.png",
      "is_al_hilal": true
    },
    "country": {
      "name_en": "Saudi Arabia",
      "name_ar": "المملكة العربية السعودية",
      "display_name": "المملكة العربية السعودية"
    },
    "city": {
      "name_en": "Riyadh",
      "name_ar": "الرياض",
      "display_name": "الرياض"
    },
    "stadium": {
      "name_en": "Kingdom Arena",
      "name_ar": "المملكة أرينا",
      "display_name": "المملكة أرينا"
    },
    "coach": {
      "name_en": "Simone Inzaghi",
      "name_ar": "سيموني إنزاغي",
      "display_name": "سيموني إنزاغي",
      "name_ar_status": "common_usage"
    },
    "founded_year": 1957,
    "competitions": [
      {
        "id": 87,
        "name_en": "Saudi Pro League",
        "name_ar": "دوري روشن السعودي",
        "display_name": "دوري روشن السعودي",
        "provider_name": "Saudi Arabian League",
        "slug": "saudi-pro-league"
      }
    ]
  }
}
```
</details>

## `/v1/club/al-hilal/squad.json`

First-team squad. Schema: `schemas/squad.schema.json`.

### `data` (Squad)

| Field | Type |
|---|---|
| `team` | Team |
| `count` | integer |
| `players` | array of SquadMember |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /teams/{id}/squad"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "team": {
      "id": 24674,
      "name_en": "Al Hilal",
      "name_ar": "الهلال",
      "display_name": "الهلال",
      "short_name_en": "Hilal",
      "slug": "al-hilal",
      "logo_path": "assets/teams/24674.png",
      "is_al_hilal": true
    },
    "count": 13,
    "players": [
      {
        "player": {
          "name_en": "Ollie Watkins",
          "name_ar": "أولي واتكينز",
          "display_name": "أولي واتكينز",
          "name_ar_status": "common_usage",
          "id": 60277
        },
        "position_en": "Forward",
        "position_ar": "مهاجم",
        "shirt_number": 11,
        "nationality_code": "GB-ENG",
        "nationality_ar": "إنجلترا",
        "date_of_birth": "1995-12-30",
        "height": null,
        "weight": null
      }
    ]
  }
}
```
</details>

## `/v1/club/al-hilal/players.json`

Squad with profiles, statistics and recent matches. Schema: `schemas/players.schema.json`.

### `data` (Players)

| Field | Type |
|---|---|
| `count` | integer |
| `players` | array of PlayerProfileEntry |

### PlayerProfileEntry

| Field | Type |
|---|---|
| `profile` | SquadMember |
| `photo_url` | string or null |
| `profile_status` | `available`, `not_yet_published`, `unavailable`, `not_collected` |
| `profile_updated_at` | string (UTC time) or null |
| `season_statistics` | PlayerStats or null |
| `career_statistics` | PlayerStats or null |
| `recent_matches` | array of PlayerMatchEntry |
| `next_match` | PlayerNext or null |

### PlayerStats

| Field | Type |
|---|---|
| `appearances` | integer or null |
| `starts` | integer or null |
| `minutes` | integer or null |
| `goals` | integer or null |
| `assists` | integer or null |
| `shots` | integer or null |
| `shots_on_target` | integer or null |
| `passes` | integer or null |
| `pass_accuracy` | number or null |
| `chances_created` | integer or null |
| `tackles` | integer or null |
| `fouls` | integer or null |
| `fouls_won` | integer or null |
| `saves` | integer or null |
| `yellow_cards` | integer or null |
| `red_cards` | integer or null |

### PlayerMatchEntry

| Field | Type |
|---|---|
| `match_id` | integer or null |
| `date` | string (date) |
| `competition` | Competition or null |
| `home_team` | Localized or null |
| `away_team` | Localized or null |
| `home_score` | integer or null |
| `away_score` | integer or null |
| `status` | string or null |
| `is_starter` | boolean or null |
| `minutes_played` | integer or null |
| `goals` | integer or null |
| `assists` | integer or null |
| `shots` | integer or null |

### PlayerNext

| Field | Type |
|---|---|
| `date` | string (date) |
| `kickoff_utc` | string (UTC time) or null |
| `competition` | Competition or null |
| `home_team` | Localized or null |
| `away_team` | Localized or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /players/{slug}"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "count": 13,
    "players": [
      {
        "profile": {
          "player": {
            "name_en": "Ollie Watkins",
            "name_ar": "أولي واتكينز",
            "display_name": "أولي واتكينز",
            "name_ar_status": "common_usage",
            "id": 60277
          },
          "position_en": "Forward",
          "position_ar": "مهاجم",
          "shirt_number": 11,
          "nationality_code": "GB-ENG",
          "nationality_ar": "إنجلترا",
          "date_of_birth": "1995-12-30",
          "height": null,
          "weight": null
        },
        "photo_url": null,
        "profile_status": "available",
        "profile_updated_at": "2026-12-29T12:00:00Z",
        "season_statistics": {
          "appearances": 13,
          "starts": null,
          "minutes": null,
          "goals": 11,
          "assists": null,
          "shots": null,
          "shots_on_target": null,
          "passes": null,
          "pass_accuracy": null,
          "chances_created": null,
          "tackles": null,
          "fouls": null,
          "fouls_won": null,
          "saves": null,
          "yellow_cards": 1,
          "red_cards": 0
        },
        "career_statistics": null,
        "recent_matches": [
          {
            "match_id": 90,
            "date": "2026-12-21",
            "competition": {
              "id": null,
              "name_en": "Saudi Pro League",
              "name_ar": "دوري روشن السعودي",
              "display_name": "دوري روشن السعودي",
              "provider_name": "Saudi Arabian League",
              "slug": null
            },
            "home_team": {
              "name_en": "Al Riyadh",
              "name_ar": "الرياض",
              "display_name": "الرياض"
            },
            "away_team": {
              "name_en": "Al Hilal",
              "name_ar": "الهلال",
              "display_name": "الهلال"
            },
            "home_score": 0,
            "away_score": 4,
            "status": "FT",
            "is_starter": true,
            "minutes_played": 90,
            "goals": 1,
            "assists": 0,
            "shots": 6
          }
        ],
        "next_match": {
          "date": "2027-01-01",
          "kickoff_utc": "2027-01-01T16:30:00Z",
          "competition": {
            "id": null,
            "name_en": "Saudi Pro League",
            "name_ar": "دوري روشن السعودي",
            "display_name": "دوري روشن السعودي",
            "provider_name": "Saudi Arabian League",
            "slug": null
          },
          "home_team": {
            "name_en": "Al Nassr",
            "name_ar": "النصر",
            "display_name": "النصر"
          },
          "away_team": {
            "name_en": "Al Hilal",
            "name_ar": "الهلال",
            "display_name": "الهلال"
          }
        }
      }
    ]
  }
}
```
</details>

## `/v1/club/al-hilal/fixtures.json`

Matches not finished yet, soonest first. Schema: `schemas/match-list.schema.json`.

### `data` (MatchList)

| Field | Type |
|---|---|
| `count` | integer |
| `matches` | array of Match |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /teams/slug/{slug}"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "count": 1,
    "matches": [
      {
        "id": 100,
        "competition": {
          "id": 87,
          "name_en": "Saudi Pro League",
          "name_ar": "دوري روشن السعودي",
          "display_name": "دوري روشن السعودي",
          "provider_name": "Saudi Arabian League",
          "slug": "saudi-pro-league"
        },
        "season": "2026/27",
        "stage": null,
        "kickoff_utc": "2027-01-01T16:30:00Z",
        "match_date": "2027-01-01",
        "status": {
          "code": "SCHEDULED",
          "name_en": "Scheduled",
          "name_ar": "لم تبدأ",
          "minute": null,
          "is_live": false,
          "is_finished": false,
          "live_valid_until": null
        },
        "home": {
          "id": 24590,
          "name_en": "Al Nassr",
          "name_ar": "النصر",
          "display_name": "النصر",
          "short_name_en": "Nassr",
          "slug": "al-nassr",
          "logo_path": "assets/teams/24590.png",
          "is_al_hilal": false
        },
        "away": {
          "id": 24674,
          "name_en": "Al Hilal",
          "name_ar": "الهلال",
          "display_name": "الهلال",
          "short_name_en": "Hilal",
          "slug": "al-hilal",
          "logo_path": "assets/teams/24674.png",
          "is_al_hilal": true
        },
        "score": null,
        "half_time_score": null,
        "penalty_score": null,
        "winner": null,
        "venue": {
          "stadium": {
            "name_en": "Al-Awwal Park",
            "name_ar": "الأول بارك",
            "display_name": "الأول بارك"
          },
          "city": {
            "name_en": "Riyadh",
            "name_ar": "الرياض",
            "display_name": "الرياض"
          },
          "basis": "home_club_stadium"
        },
        "al_hilal": {
          "side": "away",
          "side_ar": "خارج أرضه",
          "outcome": null,
          "outcome_ar": null
        },
        "detail_path": "matches/100.json"
      }
    ]
  }
}
```
</details>

## `/v1/club/al-hilal/results.json`

Finished matches, newest first. Schema: `schemas/match-list.schema.json`.
Same structure as above.

## `/v1/club/al-hilal/next-match.json`

The live match, otherwise the next one. Schema: `schemas/next-match.schema.json`.

### `data` (NextMatch)

| Field | Type |
|---|---|
| `match` | Match |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /fixtures/{id}"
  ],
  "source_updated_at": "2026-12-29T01:01:16Z",
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "match": {
      "id": 100,
      "competition": {
        "id": 87,
        "name_en": "Saudi Pro League",
        "name_ar": "دوري روشن السعودي",
        "display_name": "دوري روشن السعودي",
        "provider_name": "Saudi Arabian League",
        "slug": "saudi-pro-league"
      },
      "season": "2026/27",
      "stage": null,
      "kickoff_utc": "2027-01-01T16:30:00Z",
      "match_date": "2027-01-01",
      "status": {
        "code": "SCHEDULED",
        "name_en": "Scheduled",
        "name_ar": "لم تبدأ",
        "minute": null,
        "is_live": false,
        "is_finished": false,
        "live_valid_until": null
      },
      "home": {
        "id": 24590,
        "name_en": "Al Nassr",
        "name_ar": "النصر",
        "display_name": "النصر",
        "short_name_en": "Nassr",
        "slug": "al-nassr",
        "logo_path": "assets/teams/24590.png",
        "is_al_hilal": false
      },
      "away": {
        "id": 24674,
        "name_en": "Al Hilal",
        "name_ar": "الهلال",
        "display_name": "الهلال",
        "short_name_en": "Hilal",
        "slug": "al-hilal",
        "logo_path": "assets/teams/24674.png",
        "is_al_hilal": true
      },
      "score": null,
      "half_time_score": null,
      "penalty_score": null,
      "winner": null,
      "venue": {
        "stadium": {
          "name_en": "Al-Awwal Park",
          "name_ar": "الأول بارك",
          "display_name": "الأول بارك"
        },
        "city": {
          "name_en": "Riyadh",
          "name_ar": "الرياض",
          "display_name": "الرياض"
        },
        "basis": "home_club_stadium"
      },
      "al_hilal": {
        "side": "away",
        "side_ar": "خارج أرضه",
        "outcome": null,
        "outcome_ar": null
      },
      "detail_path": "matches/100.json"
    }
  }
}
```
</details>

## `/v1/club/al-hilal/top-scorers.json`

League scorers filtered to Al Hilal; `rank` is the league rank. Schema: `schemas/ranking.schema.json`.

### `data` (Ranking)

| Field | Type |
|---|---|
| `kind` | `top_scorers`, `top_assists`, `top_cards` |
| `competition` | Competition |
| `season_from` | string (date) or null |
| `count` | integer |
| `rows` | array of RankingEntry |

### RankingEntry

| Field | Type |
|---|---|
| `rank` | integer |
| `player` | PlayerRef |
| `team` | Team |
| `is_al_hilal` | boolean |
| `goals` | integer or null |
| `penalties` | integer or null |
| `assists` | integer or null |
| `yellow_cards` | integer or null |
| `red_cards` | integer or null |
| `total_cards` | integer or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /leagues/{id}/topscorers"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "kind": "top_scorers",
    "competition": {
      "id": 87,
      "name_en": "Saudi Pro League",
      "name_ar": "دوري روشن السعودي",
      "display_name": "دوري روشن السعودي",
      "provider_name": "Saudi Arabian League",
      "slug": "saudi-pro-league"
    },
    "season_from": "2026-12-20",
    "count": 1,
    "rows": [
      {
        "rank": 4,
        "player": {
          "name_en": "O. Watkins",
          "name_ar": "أولي واتكينز",
          "display_name": "أولي واتكينز",
          "name_ar_status": "common_usage",
          "id": 60277
        },
        "team": {
          "id": 24674,
          "name_en": "Al Hilal",
          "name_ar": "الهلال",
          "display_name": "الهلال",
          "short_name_en": "Hilal",
          "slug": "al-hilal",
          "logo_path": "assets/teams/24674.png",
          "is_al_hilal": true
        },
        "is_al_hilal": true,
        "goals": 11,
        "penalties": 1,
        "assists": null,
        "yellow_cards": null,
        "red_cards": null,
        "total_cards": null
      }
    ]
  }
}
```
</details>

## `/v1/leagues/saudi-pro-league.json`

League and its teams. Schema: `schemas/league.schema.json`.

### `data` (LeagueData)

| Field | Type |
|---|---|
| `competition` | Competition |
| `country` | Localized or null |
| `format` | string or null |
| `team_count` | integer |
| `teams` | array of Team |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /leagues/{id}"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "competition": {
      "id": 87,
      "name_en": "Saudi Pro League",
      "name_ar": "دوري روشن السعودي",
      "display_name": "دوري روشن السعودي",
      "provider_name": "Saudi Arabian League",
      "slug": "saudi-pro-league"
    },
    "country": {
      "name_en": "Saudi Arabia",
      "name_ar": "المملكة العربية السعودية",
      "display_name": "المملكة العربية السعودية"
    },
    "format": "league",
    "team_count": 12,
    "teams": [
      {
        "id": 24674,
        "name_en": "Al Hilal",
        "name_ar": "الهلال",
        "display_name": "الهلال",
        "short_name_en": "Hilal",
        "slug": "al-hilal",
        "logo_path": "assets/teams/24674.png",
        "is_al_hilal": true
      }
    ]
  }
}
```
</details>

## `/v1/leagues/saudi-pro-league/standings.json`

Full table with form. Schema: `schemas/standings.schema.json`.

### `data` (Standings)

| Field | Type |
|---|---|
| `competition` | Competition |
| `season` | string or null |
| `stage` | string or null |
| `table` | array of StandingEntry |
| `groups` | array of StandingGroup |

### StandingEntry

| Field | Type |
|---|---|
| `position` | integer |
| `team` | Team |
| `played` | integer |
| `won` | integer |
| `drawn` | integer |
| `lost` | integer |
| `goals_for` | integer |
| `goals_against` | integer |
| `goal_difference` | integer |
| `points` | integer |
| `form` | array of FormEntry |
| `group` | string or null |

### StandingGroup

| Field | Type |
|---|---|
| `name` | string |
| `table` | array of StandingEntry |

### FormEntry

| Field | Type |
|---|---|
| `result` | string |
| `result_ar` | string or null |
| `date` | string (date) or null |
| `home_team` | Localized or null |
| `away_team` | Localized or null |
| `home_score` | integer or null |
| `away_score` | integer or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /standings/{league}"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "competition": {
      "id": 87,
      "name_en": "Saudi Pro League",
      "name_ar": "دوري روشن السعودي",
      "display_name": "دوري روشن السعودي",
      "provider_name": "Saudi Arabian League",
      "slug": "saudi-pro-league"
    },
    "season": "2026/27",
    "stage": null,
    "table": [
      {
        "position": 1,
        "team": {
          "id": 24674,
          "name_en": "Al Hilal",
          "name_ar": "الهلال",
          "display_name": "الهلال",
          "short_name_en": "Hilal",
          "slug": "al-hilal",
          "logo_path": "assets/teams/24674.png",
          "is_al_hilal": true
        },
        "played": 20,
        "won": 18,
        "drawn": 0,
        "lost": 2,
        "goals_for": 40,
        "goals_against": 30,
        "goal_difference": 10,
        "points": 54,
        "form": [
          {
            "result": "W",
            "result_ar": "فوز",
            "date": "2026-12-21",
            "home_team": {
              "name_en": "Al Riyadh",
              "name_ar": "الرياض",
              "display_name": "الرياض"
            },
            "away_team": {
              "name_en": "Al Hilal",
              "name_ar": "الهلال",
              "display_name": "الهلال"
            },
            "home_score": 0,
            "away_score": 4
          }
        ],
        "group": null
      }
    ],
    "groups": []
  }
}
```
</details>

## `/v1/leagues/saudi-pro-league/fixtures.json`

All known league matches this season, by date. Schema: `schemas/match-list.schema.json`.
Same structure as above.

## `/v1/leagues/saudi-pro-league/top-scorers.json`

Top scorers. Schema: `schemas/ranking.schema.json`.
Same structure as above.

## `/v1/leagues/saudi-pro-league/top-assists.json`

Top assists. Schema: `schemas/ranking.schema.json`.
Same structure as above.

## `/v1/leagues/saudi-pro-league/top-cards.json`

Most cards. Schema: `schemas/ranking.schema.json`.
Same structure as above.

## `/v1/matches/{match-id}.json`

One Al Hilal match. Schema: `schemas/match.schema.json`.

### `data` (MatchDetail)

| Field | Type |
|---|---|
| `match` | Match |
| `home_coach` | Person or null |
| `away_coach` | Person or null |
| `kickoff_basis` | `provider_utc`, `converted_from_cet` or null |
| `resources` | MatchResources |

### MatchResources

| Field | Type |
|---|---|
| `events` | MatchResource |
| `lineups` | MatchResource |
| `statistics` | MatchResource |

### MatchResource

| Field | Type |
|---|---|
| `path` | string |
| `status` | `available`, `not_yet_published`, `unavailable`, `not_collected` |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /fixtures/{id}"
  ],
  "source_updated_at": "2026-12-29T01:01:16Z",
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "match": {
      "id": 90,
      "competition": {
        "id": 87,
        "name_en": "Saudi Pro League",
        "name_ar": "دوري روشن السعودي",
        "display_name": "دوري روشن السعودي",
        "provider_name": "Saudi Arabian League",
        "slug": "saudi-pro-league"
      },
      "season": "2026/27",
      "stage": null,
      "kickoff_utc": "2026-12-21T14:45:00Z",
      "match_date": "2026-12-21",
      "status": {
        "code": "FT",
        "name_en": "Full-time",
        "name_ar": "انتهت",
        "minute": null,
        "is_live": false,
        "is_finished": true,
        "live_valid_until": null
      },
      "home": {
        "id": 24716,
        "name_en": "Al Riyadh",
        "name_ar": "الرياض",
        "display_name": "الرياض",
        "short_name_en": "Riyadh",
        "slug": "al-riyadh",
        "logo_path": "assets/teams/24716.png",
        "is_al_hilal": false
      },
      "away": {
        "id": 24674,
        "name_en": "Al Hilal",
        "name_ar": "الهلال",
        "display_name": "الهلال",
        "short_name_en": "Hilal",
        "slug": "al-hilal",
        "logo_path": "assets/teams/24674.png",
        "is_al_hilal": true
      },
      "score": {
        "home": 0,
        "away": 4
      },
      "half_time_score": {
        "home": 0,
        "away": 3
      },
      "penalty_score": null,
      "winner": "away",
      "venue": {
        "stadium": {
          "name_en": "Al-Awwal Park",
          "name_ar": "الأول بارك",
          "display_name": "الأول بارك"
        },
        "city": {
          "name_en": "Riyadh",
          "name_ar": "الرياض",
          "display_name": "الرياض"
        },
        "basis": "home_club_stadium"
      },
      "al_hilal": {
        "side": "away",
        "side_ar": "خارج أرضه",
        "outcome": "win",
        "outcome_ar": "فوز"
      },
      "detail_path": "matches/90.json"
    },
    "home_coach": {
      "name_en": "Home Coach",
      "name_ar": null,
      "display_name": "Home Coach",
      "name_ar_status": null
    },
    "away_coach": {
      "name_en": "Simone Inzaghi",
      "name_ar": "سيموني إنزاغي",
      "display_name": "سيموني إنزاغي",
      "name_ar_status": "common_usage"
    },
    "kickoff_basis": "provider_utc",
    "resources": {
      "events": {
        "path": "matches/90/events.json",
        "status": "available"
      },
      "lineups": {
        "path": "matches/90/lineups.json",
        "status": "available"
      },
      "statistics": {
        "path": "matches/90/statistics.json",
        "status": "available"
      }
    }
  }
}
```
</details>

## `/v1/matches/{match-id}/events.json`

Goals, assists, cards, substitutions. Schema: `schemas/match-events.schema.json`.

### `data` (Events)

| Field | Type |
|---|---|
| `match_id` | integer |
| `count` | integer |
| `events` | array of Event |

### Event

| Field | Type |
|---|---|
| `id` | integer or null |
| `type` | string |
| `name_en` | string |
| `name_ar` | string or null |
| `side` | `home`, `away` or null |
| `team` | Team or null |
| `minute` | integer or null |
| `stoppage_minute` | integer or null |
| `minute_label` | string or null |
| `player` | PlayerRef or null |
| `player_out` | PlayerRef or null |
| `detail` | string or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /fixtures/{id}/events"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "match_id": 90,
    "count": 5,
    "events": [
      {
        "id": 1,
        "type": "assist",
        "name_en": "Assist",
        "name_ar": "تمريرة حاسمة",
        "side": "away",
        "team": {
          "id": 24674,
          "name_en": "Al Hilal",
          "name_ar": "الهلال",
          "display_name": "الهلال",
          "short_name_en": "Hilal",
          "slug": "al-hilal",
          "logo_path": "assets/teams/24674.png",
          "is_al_hilal": true
        },
        "minute": 26,
        "stoppage_minute": null,
        "minute_label": "26'",
        "player": {
          "name_en": "Rúben Neves",
          "name_ar": "روبن نيفيز",
          "display_name": "روبن نيفيز",
          "name_ar_status": "common_usage",
          "id": 60268
        },
        "player_out": null,
        "detail": null
      }
    ]
  }
}
```
</details>

## `/v1/matches/{match-id}/lineups.json`

Starting XI and substitutes. Schema: `schemas/match-lineups.schema.json`.

### `data` (LineupsData)

| Field | Type |
|---|---|
| `match_id` | integer |
| `home` | TeamSheet or null |
| `away` | TeamSheet or null |

### TeamSheet

| Field | Type |
|---|---|
| `team` | Team |
| `starting_xi` | array of LineupEntry |
| `substitutes` | array of LineupEntry |

### LineupEntry

| Field | Type |
|---|---|
| `player` | PlayerRef or null |
| `position_en` | string or null |
| `position_ar` | string or null |
| `shirt_number` | integer or null |
| `is_captain` | boolean or null |
| `minutes_played` | integer or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /fixtures/{id}/lineups"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "match_id": 90,
    "home": {
      "team": {
        "id": 24716,
        "name_en": "Al Riyadh",
        "name_ar": "الرياض",
        "display_name": "الرياض",
        "short_name_en": "Riyadh",
        "slug": "al-riyadh",
        "logo_path": "assets/teams/24716.png",
        "is_al_hilal": false
      },
      "starting_xi": [
        {
          "player": {
            "name_en": "Home Captain",
            "name_ar": null,
            "display_name": "Home Captain",
            "name_ar_status": null,
            "id": null
          },
          "position_en": "Striker",
          "position_ar": "مهاجم صريح",
          "shirt_number": 11,
          "is_captain": true,
          "minutes_played": 72
        }
      ],
      "substitutes": [
        {
          "player": {
            "name_en": "Hamad Al Yami",
            "name_ar": null,
            "display_name": "Hamad Al Yami",
            "name_ar_status": null,
            "id": null
          },
          "position_en": "Substitute",
          "position_ar": "بديل",
          "shirt_number": 88,
          "is_captain": false,
          "minutes_played": 18
        }
      ]
    },
    "away": {
      "team": {
        "id": 24674,
        "name_en": "Al Hilal",
        "name_ar": "الهلال",
        "display_name": "الهلال",
        "short_name_en": "Hilal",
        "slug": "al-hilal",
        "logo_path": "assets/teams/24674.png",
        "is_al_hilal": true
      },
      "starting_xi": [
        {
          "player": {
            "name_en": "O. Watkins",
            "name_ar": "أولي واتكينز",
            "display_name": "أولي واتكينز",
            "name_ar_status": "common_usage",
            "id": 60277
          },
          "position_en": "Striker",
          "position_ar": "مهاجم صريح",
          "shirt_number": 11,
          "is_captain": true,
          "minutes_played": 72
        }
      ],
      "substitutes": [
        {
          "player": {
            "name_en": "Hamad Al Yami",
            "name_ar": "حمد اليامي",
            "display_name": "حمد اليامي",
            "name_ar_status": "common_usage",
            "id": 60260
          },
          "position_en": "Substitute",
          "position_ar": "بديل",
          "shirt_number": 88,
          "is_captain": false,
          "minutes_played": 18
        }
      ]
    }
  }
}
```
</details>

## `/v1/matches/{match-id}/statistics.json`

Team statistics. Schema: `schemas/match-statistics.schema.json`.

### `data` (Statistics)

| Field | Type |
|---|---|
| `match_id` | integer |
| `home` | TeamStats or null |
| `away` | TeamStats or null |
| `items` | array of StatItem |

### TeamStats

| Field | Type |
|---|---|
| `team` | Team |
| `possession` | number or null |
| `shots` | integer or null |
| `shots_on_target` | integer or null |
| `shots_off_target` | integer or null |
| `fouls` | integer or null |
| `passes` | integer or null |
| `pass_accuracy` | number or null |
| `tackles` | integer or null |
| `tackle_success` | number or null |
| `saves` | integer or null |
| `yellow_cards` | integer or null |

### StatItem

| Field | Type |
|---|---|
| `key` | string |
| `name_en` | string |
| `name_ar` | string or null |
| `unit` | `count`, `percent` |
| `home` | number or null |
| `away` | number or null |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T12:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [
    "GET /fixtures/{id}/stats"
  ],
  "source_updated_at": null,
  "season": "2026/27",
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "match_id": 90,
    "home": {
      "team": {
        "id": 24716,
        "name_en": "Al Riyadh",
        "name_ar": "الرياض",
        "display_name": "الرياض",
        "short_name_en": "Riyadh",
        "slug": "al-riyadh",
        "logo_path": "assets/teams/24716.png",
        "is_al_hilal": false
      },
      "possession": null,
      "shots": 13,
      "shots_on_target": 6,
      "shots_off_target": 7,
      "fouls": 12,
      "passes": 512,
      "pass_accuracy": 85.3,
      "tackles": 12,
      "tackle_success": 66.7,
      "saves": 4,
      "yellow_cards": 1
    },
    "away": {
      "team": {
        "id": 24674,
        "name_en": "Al Hilal",
        "name_ar": "الهلال",
        "display_name": "الهلال",
        "short_name_en": "Hilal",
        "slug": "al-hilal",
        "logo_path": "assets/teams/24674.png",
        "is_al_hilal": true
      },
      "possession": null,
      "shots": 13,
      "shots_on_target": 6,
      "shots_off_target": 7,
      "fouls": 12,
      "passes": 512,
      "pass_accuracy": 85.3,
      "tackles": 12,
      "tackle_success": 66.7,
      "saves": 4,
      "yellow_cards": 1
    },
    "items": [
      {
        "key": "shots",
        "name_en": "Shots",
        "name_ar": "التسديدات",
        "unit": "count",
        "home": 13.0,
        "away": 13.0
      }
    ]
  }
}
```
</details>

## `/v1/meta/data-status.json`

Freshness, failures and quota. Schema: `schemas/data-status.schema.json`.

### `data` (DataStatus)

| Field | Type |
|---|---|
| `overall` | `ok`, `degraded`, `stale`, `quota_limited`, `error` |
| `overall_ar` | string |
| `mode` | string or null |
| `last_run_at` | string (UTC time) or null |
| `last_full_success_at` | string (UTC time) or null |
| `expected_interval_minutes` | integer |
| `client_stale_after_minutes` | integer |
| `quota` | Quota |
| `datasets` | array of DatasetStatus |
| `failed_updates` | array of SkippedUpdate |
| `skipped_updates` | array of SkippedUpdate |
| `validation_warnings` | integer |

### Quota

| Field | Type |
|---|---|
| `level` | `normal`, `conserving`, `exhausted` |
| `daily_used` | integer |
| `daily_budget` | integer |
| `monthly_used` | integer |
| `monthly_budget` | integer |

### DatasetStatus

| Field | Type |
|---|---|
| `key` | string |
| `paths` | array of string |
| `status` | `available`, `not_yet_published`, `unavailable`, `not_collected` |
| `is_stale` | boolean |
| `last_success_at` | string (UTC time) or null |
| `last_changed_at` | string (UTC time) or null |
| `last_error` | string or null |

### SkippedUpdate

| Field | Type |
|---|---|
| `dataset` | string |
| `reason` | string |

<details><summary>Example</summary>

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-29T13:00:00Z",
  "updated_at": "2026-12-29T13:00:00Z",
  "source": "SportAPI.ai",
  "source_endpoints": [],
  "source_updated_at": null,
  "season": null,
  "locale": "ar",
  "availability": {
    "status": "available",
    "is_stale": false,
    "reason": null
  },
  "data": {
    "overall": "degraded",
    "overall_ar": "تعذّر تحديث بعض البيانات",
    "mode": "normal",
    "last_run_at": "2026-12-29T12:45:00Z",
    "last_full_success_at": null,
    "expected_interval_minutes": 15,
    "client_stale_after_minutes": 150,
    "quota": {
      "level": "normal",
      "daily_used": 56,
      "daily_budget": 800,
      "monthly_used": 56,
      "monthly_budget": 6000
    },
    "datasets": [
      {
        "key": "club",
        "paths": [
          "club/al-hilal.json"
        ],
        "status": "available",
        "is_stale": false,
        "last_success_at": "2026-12-29T12:00:00Z",
        "last_changed_at": "2026-12-29T12:00:00Z",
        "last_error": null
      }
    ],
    "failed_updates": [
      {
        "dataset": "player:70004",
        "reason": "not_found"
      }
    ],
    "skipped_updates": [],
    "validation_warnings": 0
  }
}
```
</details>
