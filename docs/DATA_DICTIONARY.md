# Data dictionary

## Conventions

| Item | Rule |
|---|---|
| IDs | SportAPI.ai's own IDs, stable across files |
| `*_at`, `kickoff_utc` | UTC, `2027-01-01T16:30:00Z` |
| `match_date` | Provider calendar date in Central European time; use `kickoff_utc` for display |
| `name_en` | Provider name; competitions use the current official English name |
| `name_ar` | Arabic name, or `null` if none is on file |
| `display_name` | `name_ar` if present, otherwise `name_en` |
| `null` | Not supplied. Never means zero |

## Provider to public fields

| Provider | Public | Note |
|---|---|---|
| `status` | `status.code` | See statuses below |
| `minute` | `status.minute` | Live matches only |
| `date` | `match_date` | |
| `kickoff_utc`, `datetime` | `kickoff_utc` | `datetime` is converted from CET/CEST when it is the only source; `kickoff_basis` says so |
| `home_score`, `away_score` | `score` | Null until the match starts |
| `ht_home`, `ht_away` | `half_time_score` | |
| `penalty_home`, `penalty_away` | `penalty_score` | Shoot-out |
| `winner` | `winner` | Finished matches only; worked out from the score where a list omits it |
| `home_stadium`, `home_city` | `venue` | Home club's ground |
| `league_name` | `competition.provider_name` | |
| `event_type` | `type` | `goal` with "Penalty" becomes `penalty_goal` |
| `extra_info` | `detail`, or `player_out` for substitutions | |
| `mins_played`, `shirt` | `minutes_played`, `shirt_number` | |
| `jersey_number` | `shirt_number` | |
| `total_passes` | `passes` | |
| `won`, `draw`, `lost` | `won`, `drawn`, `lost` | |
| `season_from` | `season_from` | First day covered by a ranking |
| `updated_at` | `source_updated_at` | |

`al_hilal` in a match (side and outcome) is derived from the team IDs and the winner.

## Match statuses

| Code | English | Arabic |
|---|---|---|
| `SCHEDULED` | Scheduled | لم تبدأ |
| `LIVE` | Live | مباشر |
| `HT` | Half-time | نهاية الشوط الأول |
| `FT` | Full-time | انتهت |
| `AET` | After extra time | انتهت بعد الوقت الإضافي |
| `PENS` | After penalties | انتهت بركلات الترجيح |
| `POSTPONED` | Postponed | مؤجلة |
| `CANCELLED` | Cancelled | ملغاة |
| `SUSPENDED` | Suspended | موقوفة |
| `UNVERIFIED` | Awaiting update | بانتظار التحديث |

`UNVERIFIED` is set by this project when a live or overdue match has no recent confirmation.

## Events

| Type | English | Arabic |
|---|---|---|
| `goal` | Goal | هدف |
| `penalty_goal` | Penalty goal | هدف من ركلة جزاء |
| `own_goal` | Own goal | هدف عكسي |
| `assist` | Assist | تمريرة حاسمة |
| `yellow_card` | Yellow card | بطاقة صفراء |
| `red_card` | Red card | بطاقة حمراء |
| `substitution` | Substitution | تبديل |

An unknown provider type is passed through in lower case with `name_ar` null.

## Statistics

| Key | English | Arabic |
|---|---|---|
| `possession` | Possession | الاستحواذ |
| `shots` | Shots | التسديدات |
| `shots_on_target` | Shots on target | التسديدات على المرمى |
| `shots_off_target` | Shots off target | التسديدات خارج المرمى |
| `fouls` | Fouls | الأخطاء |
| `passes` | Passes | التمريرات |
| `pass_accuracy` | Pass accuracy | دقة التمرير |
| `tackles` | Tackles | التدخلات |
| `tackle_success` | Tackle success | نجاح التدخلات |
| `saves` | Saves | التصديات |
| `yellow_cards` | Yellow cards | البطاقات الصفراء |

## Positions

| English | Arabic |
|---|---|
| Goalkeeper | حارس مرمى |
| Defender | مدافع |
| Midfielder | لاعب وسط |
| Defensive Midfielder | لاعب وسط دفاعي |
| Attacking Midfielder | لاعب وسط هجومي |
| Forward | مهاجم |
| Striker | مهاجم صريح |
| Winger | جناح |
| Substitute | بديل |

## Competitions

| English | Arabic | Also matched |
|---|---|---|
| Saudi Pro League | دوري روشن السعودي | Saudi Arabian League, Roshn Saudi League |
| King's Cup | كأس خادم الحرمين الشريفين | Kings Cup, Saudi King's Cup, King Cup, King's Cup Saudi Arabia |
| Saudi Super Cup | كأس السوبر السعودي | Saudi Arabian Super Cup |
| AFC Champions League Elite | دوري أبطال آسيا للنخبة |  |
| AFC Champions League Two | دوري أبطال آسيا 2 |  |
| AFC Champions League | دوري أبطال آسيا |  |
| FIFA Club World Cup | كأس العالم للأندية | Club World Cup |
| Arab Club Champions Cup | كأس العرب للأندية الأبطال |  |
| Friendly | مباراة ودية | Club Friendly, Club Friendlies |

## Clubs

| English | Arabic |
|---|---|
| Al Hilal | الهلال |
| Al Nassr | النصر |
| Al Ittihad | الاتحاد |
| Al Ahli | الأهلي |
| Al Shabab | الشباب |
| Al Ettifaq | الاتفاق |
| Al Fateh | الفتح |
| Al Taawoun | التعاون |
| Al Qadsiah | القادسية |
| Al Khaleej | الخليج |
| Al Riyadh | الرياض |
| Al Fayha | الفيحاء |
| Al Kholood | الخلود |
| Al Hazem | الحزم |
| Al Najma | النجمة |
| Al Okhdood | الأخدود |
| Damac | ضمك |
| NEOM | نيوم |
| Al Diriyah | الدرعية |
| Al Faisaly | الفيصلي |
| Abha | أبها |
| Al Wehda | الوحدة |
| Al Raed | الرائد |
| Al Orobah | العروبة |
| Al Tai | الطائي |
| Al Ain | العين |
| Shabab Al Ahli | شباب الأهلي |
| Al Wahda | الوحدة |
| Al Sadd | السد |
| Al Gharafa | الغرافة |
| Al Shamal | الشمال |
| Al Duhail | الدحيل |
| Al Rayyan | الريان |
| Sharjah | الشارقة |
| Persepolis | برسبوليس |
| Esteghlal | استقلال طهران |
| Tractor | تراكتور |
| Pakhtakor | باختاكور |
| Nasaf | ناساف |
| Mamelodi Sundowns | ماميلودي صنداونز |

## Editing Arabic text

Names live in the collector's `src/football_data/localization/`:

| File | Contents |
|---|---|
| `teams.json`, `competitions.json` | Names and aliases, matched ignoring case, accents and punctuation |
| `players.json` | Player and coach names. Set `status` to `verified` once checked against an official source |
| `football_terms.json` | Statuses, positions, events, statistics, stages, cities, stadiums, nationalities |

Each run logs names that have no Arabic entry. Changes appear with the next run and cost no API requests.
