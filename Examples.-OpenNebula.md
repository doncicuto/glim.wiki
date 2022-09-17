# OpenNebula

This page shows how you can OpenNebula to authenticate users with Glim. [OpenNebula documentation](https://docs.opennebula.io/6.4/installation_and_configuration/authentication/ldap.html) provides full information about LDAP configuration.

In our example, only users that are members of a group called 'one' that I've previously created will be able to log on. We'll use the following settings for the /etc/one/auth/ldap_auth.conf file.

```(bash)
server 1:
    :user: 'cn=search,dc=example,dc=org'
    :password: 'test'
    :auth_method: :simple
    :host: 127.0.0.1
    :port: 1636
    :encryption: :simple_tls
    :base: 'ou=Users,dc=example,dc=org'
    :group_base: 'ou=Groups,dc=example,dc=org'
    :group: 'cn=one,ou=Groups,dc=example,dc=org'
    :user_field: 'uid'
    :group_field: 'member'
    :user_group_field: 'memberOf'
    :mapping_generate: true
    :mapping_timeout: 300
    :mapping_filename: server1.yaml
    :mapping_key: GROUP_DN
    :mapping_default: 1
```

Sample log showing successful authentication, user information retrieval, getting groups...:

```(bash)

```
