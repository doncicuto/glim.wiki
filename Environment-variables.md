## Environment variables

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
| GLIM_BADGERDB_STORE | No | Directory path for BadgerDB Key Value store | /tmp/kv |
| GLIM_INITIAL_ADMIN_PASSWD | No | Initial password for the admin account | - |
| GLIM_INITIAL_SEARCH_PASSWD | No | Initial password for the search account | - |
| GLIM_INITIAL_USERS | No | Users that will be added to Glim when server starts | - |
| GLIM_INITIAL_USERS_PASSWORD | No | Password for initial users | glim |