## Server logging

This is a sample of a Glim server log showing REST and LDAP interaction

```(bash)
2022-09-03T09:12:47+02:00 [Glim] ⇨ connected to database...
2022-09-03T09:12:47+02:00 [Glim] ⇨ connected to key-value store...
2022-09-03T09:12:47+02:00 [Glim] ⇨ starting REST API in address :1323...
2022-09-03T09:12:47+02:00 [Glim] ⇨ starting LDAPS server in address :1636...
2022-09-03T09:12:57+02:00 [REST] ⇨ 200 POST /v1/login/refresh_token 127.0.0.1 
2022-09-03T09:12:57+02:00 [REST] ⇨ 200 GET /v1/users 127.0.0.1 
2022-09-03T09:13:04+02:00 [REST] ⇨ 200 POST /v1/login 127.0.0.1 
2022-09-03T09:13:08+02:00 [REST] ⇨ 200 GET /v1/groups 127.0.0.1 
2022-09-03T09:13:22+02:00 [REST] ⇨ 200 GET /v1/users/5 127.0.0.1 
2022-09-03T09:13:37+02:00 [LDAP] ⇨ serving LDAPS connection from 127.0.0.1:37100
2022-09-03T09:13:37+02:00 [LDAP] ⇨ connection closed by client 127.0.0.1:37100
2022-09-03T09:14:13+02:00 [LDAP] ⇨ serving LDAPS connection from 127.0.0.1:58564
2022-09-03T09:14:13+02:00 [LDAP] ⇨ bind requested by client: 127.0.0.1:58564
2022-09-03T09:14:13+02:00 [LDAP] ⇨ bind protocol version: 3 client 127.0.0.1:58564
2022-09-03T09:14:13+02:00 [LDAP] ⇨ bind name: cn=admin,dc=example,dc=org client 127.0.0.1:58564
2022-09-03T09:14:13+02:00 [LDAP] ⇨ bind password: ********** client 127.0.0.1:58564
2022-09-03T09:14:13+02:00 [LDAP] ⇨ success: valid credentials provided
2022-09-03T09:14:13+02:00 [LDAP] ⇨ whoami requested by client
2022-09-03T09:14:13+02:00 [LDAP] ⇨ whoami response: dn:cn=admin,dc=example,dc=org
2022-09-03T09:14:13+02:00 [LDAP] ⇨ unbind requested by client: 127.0.0.1:58564
2022-09-03T09:14:13+02:00 [LDAP] ⇨ connection closed by client 127.0.0.1:58564
2022-09-03T09:14:46+02:00 [LDAP] ⇨ serving LDAPS connection from 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ bind requested by client: 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ bind protocol version: 3 client 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ bind name: cn=search,dc=example,dc=org client 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ bind password: ********** client 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ success: valid credentials provided
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search requested by client 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search base object: cn=devel,ou=Groups,dc=example,dc=org
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search scope: wholeSubtree
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search maximum number of entries to be returned (0 - No limit restriction): 0
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search maximum time limit (0 - No limit restriction): 0
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search show types only: false
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search filter: (&(objectClass=groupOfNames)(uid=*))
2022-09-03T09:14:46+02:00 [LDAP] ⇨ search attributes: uid
2022-09-03T09:14:46+02:00 [LDAP] ⇨ unbind requested by client: 192.168.1.136:41610
2022-09-03T09:14:46+02:00 [LDAP] ⇨ connection closed by client 192.168.1.136:41610
```