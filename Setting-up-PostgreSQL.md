# Setting up PostgreSQL

The application has been tested with PostgreSQL version 9.4, 9.5, 9.6 on various combination with both Windows and Linux platforms. Following an example on how to configure the database installation.

## Step 1: Install database server on Linux
These instructions are relative to Debian "stretch" or "buster". Other linuxes require similar actions. If you are on Windows you apparently only need to run the Postgrs installer. You can skip this section as no action is required.

Install and configure PostgreSQL service:
```
$ sudo apt install postgresql
```
Then edit file `/etc/postgres/<version>/main/pg_hba.conf` with admin privileges, and modify lines with `peer` login to `trust`.
Example:
```
local all postgres trust
local all all trust
```
WARNING: sometimes it is also required to change the third line with `md5` login to `trust` too. If you see a stacktrace error like "FATAL: password authentication failed for user postgres" at runtime, this action will probably fix it.
```
local all all 127.0.0.1/32 trust
```
Finally, restart the db service: `sudo systemctl restart postgresql`

## Step 2: Prepare database
This section applies on both Linux and Windows platforms.

In the case the `postgres` database user password is not configured as empty, we must blank it with this: 
```
$ psql -U postgres
postgres=# ALTER USER postgres PASSWORD '';
postgres=# \q
```
After which, we are able to create the database and import the schema using the `postgres` DB user:
```
$ createdb <dbname> -U postgres
$ psql -U postgres -d <dbname> -a -f ./src/main/resources/db/schema.sql
```
The DB now is ready.
