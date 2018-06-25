The original instance of the Network Map runs on Amazon Web Service's Elastic Container Service. However the project's two codebases, the backend and frontend, could conceivably run on any infrastructure that supports:

* PHP 7
* MySQL
* Neo4j
* Redis

The following are instructions for preparing the codebase to be run in a containerized environment like AWS's ECS:

# Backend

Building the backend is straightforward. From within the project folder in a Terminal window, run:

```bash
# make build_backend
```

This builds a Docker image tagged _networkmap-backend_. You may push that to the container repository of your choice for hosting. 

## Environment Variables

The Docker image supports the following environment variables:

* **API_PREFIX**: Always set this to `api`. (Required)
* **APP_DEBUG**: Set to `true` to see additional debug messages from Laravel. Set to `false` normally. (Required)
* **APP_ENV**: Set to `production`. (Required)
* **APP_LOG**: Set to `errorlog`. (Required)
* **APP_LOG_LEVEL**: Set to `error`. (Required)
* **BROADCAST_DRIVER**: Set to `log`. (Required)
* **CACHE_DRIVER**: Set to `file`. (Required)

* **DB_CONNECTION**: Set to `mysql`. (Required)
* **DB_PORT**: Set to the port your MySQL instance is listening on. Usually 3306. (Required)
* **DB_DATABASE**: Set to the database name of your MySQL instance. (Required)
* **DB_USERNAME**: Set to the username of your MySQL instance. (Required)
* **DB_HOST**: Set to the hostname of your MySQL instance. (Required)

* **NEO4J_HOST**: Set to the hostname of your Neo4j instance. (Required)
* **NEO4J_USERNAME**: Set to the username of your Neo4j instance. (Required)
* **QUEUE_DRIVER**: Set to `sync`. (Required)

* **REDIS_PORT**: Set to the port your Redis instance is listening on. Usually 6379. (Required)
* **REDIS_HOST**: Set to the hostname of your Redis instance. (Required)

* **SESSION_DRIVER**: Set to `file`. (Required)

* **APP_URL**: Set to the fully-qualified URL that the Laravel app will be accessible on.


* **DEFAULT_ADMIN_EMAIL**: Set to the password you'd like to use for the admin interface. You may change this later using the Laravel admin interface.
* **DEFAULT_API_EMAIL**: Set to the password you'd like to use for the api interface. You may change this later using the Laravel admin interface.

* **APP_KEY**: Set this to a random string

* **CRUNCHBASE_KEY**: Set this to the key provided by Crunchbase. (Only applicable if using Crunchbase data.)
* **IMPACTSPACE_KEY**: Set this to the key provided by Impactspace. (Only applicable if using Impactspace data.)

* **MAIL_DRIVER**: smtp
* **MAIL_ENCRYPTION**: tls
* **MAIL_FROM**: admin@networmap.com
* **MAIL_HOST**: 
* **MAIL_PASSWORD**: 
* **MAIL_PORT**: 25
* **MAIL_USERNAME**: 
* **DB_PASSWORD**: 
* **NEO4J_PASSWORD**: 
* **DEFAULT_API_PASSWORD**: 
* **DEFAULT_ADMIN_PASSWORD**: 
