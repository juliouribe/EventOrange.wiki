# Postgres Database Schema
## `users`

| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :events`
* `has_many :rsvps`

## events
| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `title` | string | not null, indexed, unique |
| `body` | text | not null |
| `host_id` | integer | not null, indexed, foreign key |
| `capacity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `host_id` references `users`
* index on `host_id`
* `belongs_to :host`
* `has_many :rsvps`

## `rsvps`
| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `event_id` | bigint | not null, indexed, foreign key |
| `user_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `event_id` references `events`
* `user_id` references `users`
* index on `[:event_id, :user_id], unique: true`
* `belongs_to :event`
* `belongs_to :user`

BONUS

Will add categories and link them to events. Each event will have one category but a category can be linked to many events. Might be a `has_one` and `has_many` relationship. Categories will be optional.