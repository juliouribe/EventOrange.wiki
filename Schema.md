# Postgres Database Schema
## `users`

| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :events`
* `has_many :tickets`
* `has_many :bookmarks`

## `events`
| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `title` | string | not null, indexed, unique |
| `body` | text | not null |
| `host_id` | integer | not null, indexed, foreign key |
| `location` | text | not null |
| `capacity` | integer | not null |
| `category_id` | integer | indexed, foreign key |
| `start_time` | datetime | not null |
| `end_time` | datetime | |
| `location` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `host_id` references `users`
* index on `host_id`
* index on `category_id`
* `belongs_to :host`
* `has_one_attached :photo`
* `has_many :tickets`
* `belongs_to :category` optional

## `tickets`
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

## `bookmarks`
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

## `categories`
| column name | data type | details |
| - | - | - |
| `id` | bigint | not null, primary key |
| `name` | bigint | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `has_many :events`