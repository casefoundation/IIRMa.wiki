# Requirements

To setup IIRMa on a local machine, you will need the following installed on your system:

* [Docker Community Edition](https://www.docker.com/community-edition#/download)
* [Git](https://git-scm.com/)

## Setup

### Step 1

Open a Terminal window, and run the following:

```bash
# git clone --recurse-submodules git@github.com:casefoundation/IIRMa.git
# cd IIRMa
# make local_step_1
```

This checks out the map code, builds the basic components and starts up the Neo4j database. 

### Step 2

Now open [http://localhost:7474/](http://localhost:7474) and log into Neo4j with the default username and password neo4j/neo4j. The next screen will ask you to set a new password. Set any password here, but make sure to remember it for the next step.

### Step 3

In the `env` folder in the IIRMa project, create a file named `laravel.secret.env`. In this file, you must specify private parameters that are specific to you:

```env
APP_KEY=<Random 32 character length string>
CRUNCHBASE_KEY=<Optional>
IMPACTSPACE_KEY=<Optional>
MAIL_DRIVER=smtp
MAIL_ENCRYPTION=<tls or other>
MAIL_FROM=<Preferred sender address>
MAIL_HOST=<Mail server such as Amazon's SES>
MAIL_PASSWORD=<Mail server password>
MAIL_PORT=<Mail server port>
MAIL_USERNAME=<Mail server username>
DB_PASSWORD=<Any password, but it should match the MYSQL_PASSWORD password set later in mysql.secret.env>
NEO4J_PASSWORD=<The password just set during the Neo4j account setup>
DEFAULT_API_PASSWORD=<Any password, but should match the NETWORKMAP_API_PASS set later in wordpress.secret.ent>
DEFAULT_ADMIN_PASSWORD=<Any password>
```

Next, create another file in `env` named `mysql.secret.env` and specify the following:

```env
MYSQL_ROOT_PASSWORD=<Any password>
MYSQL_PASSWORD=<Should match DB_PASSWORD set previously in laravel.secret.env>
```

### Step 4

Now, run the following in a Terminal window in the `IIRMa` folder:

```bash
# make local_step_4
```

This starts up Redis, MySQL, and the Laravel back-end instance. With the back end of the application fully up and running, you must now run some commands to seed the Laravel database.

### Step 5

To seed the Laravel database, run the following in a Terminal window in the `IIRMa` folder:

```bash
# docker exec -it iirma_networkmap-backend_1 bash
```

Docker will now load you into a BASH shell inside the running Docker container. In that environment, run the following:

```bash
# php artisan migrate
# php artisan migrate --seed
```

### Step 6

Open a browser window with the URL: [http://localhost:8080](http://localhost:8080) and log in with the username admin@domain.com and the password set for DEFAULT_ADMIN_PASSWORD. This step verifies that the back-end is fully functional.

### Step 7

To setup the front-end, create a file in the `env` folder named `wordpress.secret.env` with the following contents:

```bash
WORDPRESS_DATABASE_PASSWORD=<Should match MYSQL_PASSWORD set in mysql.secret.env>
NETWORKMAP_API_PASS=<Should match DEFAULT_API_PASSWORD set in laravel.secret.env>
```

### Step 8

Now it is time to bring WordPress online. To do that, run the following in a Terminal window in the `IIRMa` folder:

```bash
# make local_step_8
```

### Step 9

With the full stack fully functioning, it is now time to setup WordPress. To do that, open a browser window the the URL [http://localhost](http://localhost) and follow the standard WordPress setup steps. Once WordPress is installed, activate the Network Map theme.

### Step 10

Lastly, to launch visualization, create a new page named "Explore". WordPress will automatically render the visualization on this page.

## Testing the Install

### Test Dataset

To test the install, go to the API admin interface [http://localhost:8080/admin](http://localhost:8080/admin) and use the CSV uploader to upload [these test CSVs](https://github.com/casefoundation/IIRMa/tree/master/sample_data). After the CSV is loaded, go to [http://localhost/explore](http://localhost/explore) to view the visualization.

### API Datasets

#### ImpactSpace

If you have an ImpactSpace API key, you may fetch your first batch of data from their API, by executing the following:

```bash
# docker exec -it iirma_networkmap-backend_1 bash
# php artisan impactspace:analyze
```

#### Crunchbase

If you have a Crunchbase API key, you may fetch your first batch of data from their API, by executing the following:

```bash
# docker exec -it iirma_networkmap-backend_1 bash
# php artisan crunchbase:analyze
```
