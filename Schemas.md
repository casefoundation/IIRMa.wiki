# MySQL

## Schema documentation

### Table: `users`

#### Description: 
This table will handle users data within the app

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `name` | VARCHAR(255) | Not null |   |   |
| `email` | VARCHAR(255) | Not null |   |   |
| `password` | VARCHAR(255) | Not null |  |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

### Table: `roles`

#### Description: 
This table will handle user roles

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `name` | VARCHAR(255) | Not null |   |   |
| `label` | VARCHAR(255) | Not null |   |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

### Table: `role_user`

#### Description: 
This table will connect role with user

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `role_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `roles`. |
| `user_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `users`.  |

#### Indexes: 

| Name | Columns | Type | Description |
| --- | --- | --- | --- |
| PRIMARY | `role_id`, `user_id` | PRIMARY |   |
| role_user_user_id_foreign | `user_id` | INDEX |   |

### Table: `permissions`

#### Description: 
This table will handle role permissions

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `name` | VARCHAR(255) | Not null |   |   |
| `label` | VARCHAR(255) | Not null |   |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

### Table: `permission_role`

#### Description: 
This table will connect permission with role

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `permission_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `permissions`. |
| `role_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `roles`.  |

#### Indexes: 

| Name | Columns | Type | Description |
| --- | --- | --- | --- |
| PRIMARY | `permission_id`, `role_id` | PRIMARY |   |
| permission_role_role_id_foreign | `role_id` | INDEX |   |

### Table: `invalid_data`

#### Description: 
This table will work as any kind of error logs when data parsing from any source

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `entity_type` | VARCHAR(255) | Not null |   |  This could be **company** or **investor**, but could be used to any entity type if needed |
| `entity_category` | VARCHAR(255) | Not null |   |   |
| `title` | VARCHAR(255) | Not null |   |   |
| `field` | VARCHAR(255) | Not null |   |   |
| `value` | VARCHAR(255) | Not null |   |   |
| `update_timestamp` | VARCHAR(255) | Not null |   |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `datasource` | VARCHAR(255) | Not null |   |   |
| `datasource_id` | VARCHAR(255) | Not null |   |   |

### Table: `data_log`

#### Description: 
This table will work as data import log from any datasource 

#### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `datasource` | VARCHAR(255) | Not null |   |   |
| `start_time` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `end_time` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

