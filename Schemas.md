# MySQL

## Table: `users`

### Description: 
This table will handle users data within the app

### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `name` | VARCHAR(255) | Not null |   |   |
| `email` | VARCHAR(255) | Not null |   |   |
| `password` | VARCHAR(255) | Not null |  |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

## Table: `roles`

### Description: 
This table will handle user roles

### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `name` | VARCHAR(255) | Not null |   |   |
| `label` | VARCHAR(255) | Not null |   |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

## Table: `role_user`

### Description: 
This table will connect role with user

### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `role_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `roles`. |
| `user_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `users`.  |

### Indexes: 

| Name | Columns | Type | Description |
| --- | --- | --- | --- |
| PRIMARY | `role_id`, `user_id` | PRIMARY |   |
| role_user_user_id_foreign | `user_id` | INDEX |   |

## Table: `permissions`

### Description: 
This table will handle role permissions

### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `name` | VARCHAR(255) | Not null |   |   |
| `label` | VARCHAR(255) | Not null |   |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

## Table: `permission_role`

### Description: 
This table will connect permission with role

### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `permission_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `permissions`. |
| `role_id` | INT(10) | Not null |   | **foreign key** to column `id` on table `roles`.  |

### Indexes: 

| Name | Columns | Type | Description |
| --- | --- | --- | --- |
| PRIMARY | `permission_id`, `role_id` | PRIMARY |   |
| permission_role_role_id_foreign | `role_id` | INDEX |   |

## Table: `invalid_data`

### Description: 
This table will work as any kind of error logs when data parsing from any source

### Columns: 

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

## Table: `data_log`

### Description: 
This table will work as data import log from any datasource 

### Columns: 

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT(10) | PRIMARY, Auto increments, Not null |   |   |
| `datasource` | VARCHAR(255) | Not null |   |   |
| `start_time` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `end_time` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `created_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |
| `updated_at` | TIMESTAMP | Not null | `CURRENT_TIMESTAMP` |   |

# Neo4j

![neo4j schema](https://dl.dropbox.com/s/3ox5y138mhlk1tg/neo4j_schema.png?dl=1)

## Node: `Company`
### Description: 
This entity will handle the company representation
### Labels: 

| Label | Data type | 
| --- | --- | 
| `id` | INT(10) | 
| `name` | VARCHAR(255) | 
| `slug` | VARCHAR(255) | 
| `overview` | VARCHAR(255) | 
| `mission_statement` | VARCHAR(255) | 
| `industry` | VARCHAR(255) | 
| `certifications` | VARCHAR(255) | 
| `legal_structure` | VARCHAR(255) | 
| `website` | VARCHAR(255) | 
| `email` | VARCHAR(255) | 
| `facebook` | VARCHAR(255) | 
| `twitter` | VARCHAR(255) | 
| `linkedin` | VARCHAR(255) | 
| `company_logo` | VARCHAR(255) | 
| `phone` | VARCHAR(255) | 
| `founded_date` | VARCHAR(255) | 
| `number_of_employees` | VARCHAR(255) | 
| `external_links` | VARCHAR(255) | 
| `network_map_ready` | VARCHAR(255) | 
| `impactspace_id` | VARCHAR(255) | 
| `impactspace_updated_at` | DATETIME | 
| `crunchbase_id` | VARCHAR(255) | 
| `crunchbase_updated_at` | DATETIME | 
| `crunchbase_url` | VARCHAR(255) | 
| `crunchbase_fields` | VARCHAR(255) | 
| `crunchbase_fields_count` | VARCHAR(255) | 
| `updated_at` | DATETIME |
| `created_at` | DATETIME |

### Relationships: 

| Node Type | Label |
| --- | --- |
| `Investor` | FUNDED_BY | 
| `Office` | LOCATED_AT | 
| `GeographicArea` | BELONGS_TO | 
| `ImpactObjective` | HAS_OBJECTIVE | 

### Indexes: 

| Name | Status |
| --- | --- |
| `name` | ONLINE |
| `website` | ONLINE | 
| `slug` | ONLINE (for uniqueness constraint)  | 
| `impactspace_id` | ONLINE (for uniqueness constraint)  | 
| `crunchbase_id` | ONLINE (for uniqueness constraint)  | 

### Constraints: 

| Label | Type |
| --- | --- |
| `slug` | UNIQUE | 
| `impactspace_id` | UNIQUE | 
| `crunchbase_id` | UNIQUE | 


## Node: `Investor`
### Description: 
This entity will handle the investor representation
### Labels: 

| Label | Data type | 
| --- | --- | 
| `id` | INT(10) | 
| `name` | VARCHAR(255) | 
| `slug` | VARCHAR(255) | 
| `overview` | VARCHAR(255) | 
| `mission_statement` | VARCHAR(255) | 
| `legal_structure` | VARCHAR(255) | 
| `website` | VARCHAR(255) | 
| `network_map_ready` | VARCHAR(255) | 
| `email` | VARCHAR(255) | 
| `facebook` | VARCHAR(255) | 
| `twitter` | VARCHAR(255) | 
| `linkedin` | VARCHAR(255) | 
| `company_logo` | VARCHAR(255) | 
| `phone` | VARCHAR(255) | 
| `founded_date` | VARCHAR(255) | 
| `number_of_employees` | VARCHAR(255) | 
| `external_links` | VARCHAR(255) | 
| `type` | VARCHAR(255) | 
| `impactspace_id` | VARCHAR(255) | 
| `impactspace_updated_at` | DATETIME | 
| `crunchbase_id` | VARCHAR(255) | 
| `crunchbase_updated_at` | DATETIME | 
| `crunchbase_url` | VARCHAR(255) | 
| `crunchbase_fields` | VARCHAR(255) | 
| `crunchbase_fields_count` | VARCHAR(255) | 
| `updated_at` | DATETIME |
| `created_at` | DATETIME |

### Relationships: 

| Node Type | Label |
| --- | --- |
| `Company` | FUNDED | 
| `Office` | LOCATED_AT | 
| `GeographicArea` | BELONGS_TO | 
| `ImpactObjective` | HAS_OBJECTIVE | 

### Indexes: 

| Name | Status |
| --- | --- |
| `name` | ONLINE |
| `website` | ONLINE | 
| `slug` | ONLINE (for uniqueness constraint)  | 
| `impactspace_id` | ONLINE (for uniqueness constraint)  | 
| `crunchbase_id` | ONLINE (for uniqueness constraint)  | 

### Constraints: 

| Label | Type |
| --- | --- |
| `slug` | UNIQUE | 
| `impactspace_id` | UNIQUE | 
| `crunchbase_id` | UNIQUE | 

## Node: `GeographicArea`
### Description: 
This entity will handle the regions or geographic area in order to localise entities
### Labels: 

| Label | Data type | 
| --- | --- | 
| `id` | INT(10) | 
| `name` | VARCHAR(255) | 
| `slug` | VARCHAR(255) | 
| `type` | VARCHAR(255) | 
| `country_code` | VARCHAR(2) | 
| `low_income` | BOOLEAN | 
| `updated_at` | DATETIME |
| `created_at` | DATETIME |

### Relationships: 

| Node Type | Label |
| --- | --- |
| `GeographicArea` | BELONGS_TO | 
| `Company` | HAS_COMPANY | 
| `Investor` | HAS_INVESTOR | 
| `Office` | HAS_OFFICE | 

### Indexes: 

| Name | Status |
| --- | --- |
| `slug` | ONLINE (for uniqueness constraint)  | 
| `country_code` | ONLINE (for uniqueness constraint)  | 

### Constraints: 

| Label | Type |
| --- | --- |
| `slug` | UNIQUE | 
| `country_code` | UNIQUE | 

## Node: `ImpactObjective`
### Description: 
This entity will handle the impact objectives
### Labels: 

| Label | Data type | 
| --- | --- | 
| `id` | INT(10) | 
| `name` | VARCHAR(255) | 
| `slug` | VARCHAR(255) | 
| `type` | VARCHAR(255) | 
| `updated_at` | DATETIME |
| `created_at` | DATETIME |

### Relationships: 

| Node Type | Label |
| --- | --- |
| `Company` | HAS_COMPANY | 
| `Investor` | HAS_INVESTOR | 

### Indexes: 

| Name | Status |
| --- | --- |
| `slug` | ONLINE (for uniqueness constraint)  | 

### Constraints: 

| Label | Type |
| --- | --- |
| `slug` | UNIQUE | 

## Node: `Office`
### Description: 
This entity will handle the offices
### Labels: 

| Label | Data type | 
| --- | --- | 
| `id` | INT(10) | 
| `crunchbase_id` | VARCHAR(255) | 
| `address` | VARCHAR(255) | 
| `city` | VARCHAR(255) | 
| `state` | VARCHAR(255) | 
| `headquarter` | VARCHAR(255) | 
| `postal_code` | VARCHAR(255) | 
| `country_code` | VARCHAR(255) | 
| `updated_at` | DATETIME |
| `created_at` | DATETIME |

### Relationships: 

| Node Type | Label |
| --- | --- |
| `GeographicArea` | BELONGS_TO | 

