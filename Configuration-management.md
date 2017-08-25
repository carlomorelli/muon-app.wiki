In order to configure the application, a hierarchy is followed during fire up:

1. Check if all required parameters are defined as Env Variables
2. If yes, use them as configuration and go to (6)
3. If not, check if all required are defined in file `src/main/resources/application.properties`
4. If yes, use them as configuration and go to (6)
5. If not, error out
6. Continue booting application

## Env variables
The following Env variables need to be configured altogether to inject configuration from Env:
* `DB_TYPE`
* `DB_HOSTNAME`
* `DB_PORT`
* `DB_NAME`
* `DB_USERNAME`
* `DB_PASSWORD`

The first parameter `DB_TYPE` must have value either as `postgres-simple` or as `postgres-hikari`: the first choice indicates to use Postgres barebone JDBC driver, the second will pair Postgres with Hikari connection pool; any other values will default in using the testing database H2.

## File based configuration
The following is an example of valid extract in `application.properties`:
```
datasourcetype=postgres-hikari
username=postgres
password=
database=travis_ci_test
port=5432
hostname=localhost
```
The value of parameter `datasourcetype` follows the same rule as mentioned for variable `DB_TYPE`.
 
