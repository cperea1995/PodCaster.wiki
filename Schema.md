# Schema
### `Users`

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| name | string | not null |
| username | string | not null, unique, indexed |
| email | string | not null, unique, indexed |
| birth_date | date | not null |
| gender | string | not null |
| session_token | string | not null, unique |
| password_digest | string | not_null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

```diff
- has_many :playlists
```

### `Casters Table`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| caster_name | string | not null, indexed |
| bio | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

```diff
- has_many :podcasts
- has_many :episodes
```

### `Podcasts Table`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| podcast_name | string | not null, indexed |
| caster_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null|

```diff
- belongs_to :caster
```

### `Episodes Table`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| episode_name | string | not null, indexed |
| podcast_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

```diff
- belongs_to :caster
```

### `Playlists Table`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key| 
| playlist_name | string | not null, indexed |
| user_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

```diff
- belongs_to :user
- has_many :episodes
```

### `Playlist Episodes Table`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| playlist_id | integer | not null, foreign key |
| episode_id | integer | not null, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |