# Database Schema

## `users`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `fname` | string | not null, indexed |
| `lname` | string | not null, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |

+ Users have many Children, partners, and Events

## `children`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `dob` | date | not null |

* Children have many Users
* Children have many events

## `users_children`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, foreign key, indexed |
| `child_id` | date | not null, foreign key, indexed |

* users_children belong to User and Child

## `events`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `event_type` | string | not null |
| `description` | string | not null |
| `amount` | float | not null |
| `child_id` | integer | not null, foreign key, indexed |

* Events belong to Child
* Events have many Users