# Environment variables

Glim can use the following environment variables. The same variables can be set using command flags or using a configuration file.

| Variable | Required | Description | Default value if not set |
|----------|----------|-------------|--------------------------|
| GLIM_API_SECRET | Yes | A secret string to be used with JWT tokens | - |
| GLIM_ACCESS_TOKEN_EXPIRY_TIME | No | Number of seconds for access token expiration |  3600 seconds |
| GLIM_REFRESH_TOKEN_EXPIRY_TIME | No | Number of seconds for refresh token expiration | 3 days |
| GLIM_MAX_DAYS_RELOGIN | No | Number of days that we can use refresh tokens without log in again | 7 days |
| GLIM_DB_NAME | No | SQLite database file name that stores our users and groups | glim.db |
| GLIM_LDAP_DOMAIN | No | Our ldap domain | example.org |
| GLIM_REST_ADDR | No | Listen address for our REST API server | :1323 |
| GLIM_LDAP_ADDR | No | Listen address for our LDAP server | :1636 |
| GLIM_LDAP_SIZE_LIMIT | No | Max number of entries that should be returned from a search | 500 |
| GLIM_SERVER | No | Glim Rest API address for Glim commands | `https://127.0.0.1:1323` |
| GLIM_POSTGRES_HOST | No | PostgreSQL server address | - |
| GLIM_POSTGRES_PORT | No | PostgreSQL server listening port | 5432 |
| GLIM_POSTGRES_USER | No | PostgreSQL user for database connection | postgres |
| GLIM_POSTGRES_PASSWORD | No | PostgreSQL password for database connection | - |
| GLIM_POSTGRES_DB | No | PostgreSQL database name for database connection | glim |
| GLIM_POSTGRES_ROOT_CA | No | Path of the file containing PostgreSQL CA pem file | - |
| GLIM_POSTGRES_CLIENT_CERT | No | Path of the file containing PostgreSQL client certificate pem file | - |
| GLIM_POSTGRES_CLIENT_KEY | No | Path of the file containing PostgreSQL client key file | - |
| GLIM_REDIS_HOST | No | Redis server address | - |
| GLIM_REDIS_PORT | No | Redis server listening port | 6379 |
| GLIM_REDIS_PASSWORD | No | Redis password if set | - |
| GLIM_REDIS_DB_INDEX | No | Redis DB Index if set | 0 |
| GLIM_BADGERDB_STORE | No | Directory path for BadgerDB Key Value store | /tmp/kv |
| GLIM_INITIAL_ADMIN_PASSWD | No | Initial password for the admin account | - |
| GLIM_INITIAL_SEARCH_PASSWD | No | Initial password for the search account | - |
| GLIM_INITIAL_USERS | No | Users that will be added to Glim when server starts | - |
| GLIM_INITIAL_USERS_PASSWORD | No | Password for initial users | glim |
