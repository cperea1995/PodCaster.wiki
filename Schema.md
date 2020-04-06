# Schema
### `Users`

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| name | string | not null |
| bio | text | |
| username | string | not null, unique, indexed |
| email | string | not null, unique, indexed |
| birth_date | date | not null |
| gender | string | not null |
| session_token | string | not null, unique |
| password_digest | string | not_null |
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
| user_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null|

```diff
- belongs_to :user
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
- belongs_to :podcast 
- belongs_to :user
```

### `Subscription Table` (Joins Table)
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key| 
| podcast_id | integer | not null, indexed |
| user_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

```diff
- belongs_to :user
- belongs_to :podcast
```

### `Playlist Episodes Table` (Bonus)
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| playlist_id | integer | not null, foreign key |
| episode_id | integer | not null, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |