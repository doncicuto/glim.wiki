# Glim - Create or remove users or groups using CSV files

You can create users from a CSV file for easier management.

```bash
glim csv users create -f /tmp/test.csv 
```

If you want to create users you must use a CSV file with the following header row:

```bash
username,firstname,lastname,email,password,ssh_public_key,jpeg_photo,manager,readonly,locked,groups
```

Then add a row for each user that you want to create

```bash
username,firstname,lastname,email,password,ssh_public_key,jpeg_photo,manager,readonly,locked,groups
"gumball","Gumball","Watterson","gumbal@example.org","test",,,true,false,false,"devel"
"anais","Anais","Watterson","anais@example.org",,,,false,false,false,"devel,gitea-admins"
```

Don't use spaces before or after commas. You can set boolean values without quotes. Remember that you can use a string with group names separated by commas to set memberships. Use blanks between commas if you don't want to set those fields.

If you want to remove users, use a file like the following example. If you want to specify the user id use a number, if you only want to use the username set it between double quotes and set 0 as the user id.

```bash
uid, username
0,"gumbal"
7,""
```

You can also create groups from a CSV file.

```bash
glim csv groups create -f /tmp/test.csv 
```

If you want to create groups you must use a CSV file with the following header row:

```bash
name,description,members,guac_config_protocol,guac_config_parameters
```

Then add a row for each group that you want to create. 

Columns guac_config_protocol and guac_config_parameters are used to add Apache Guacamole settings for remote connections. The protocol (vnc, ssh, rdp...) is set using guac_config_protocol. Guacamole configuration parameters like host, port, password and other specific settings are set using a comma-separated list. You'll find a list of these parameters in [Apache Guacamole's documentation](https://guacamole.apache.org/doc/gug/configuring-guacamole.html)

```bash
"name,description,members,guac_config_protocol,guac_config_parameters"
"devel","Developers","saul,kim","",""
"admins","Administratos","kim","vnc","host=127.0.0.1,port=5901,password=secret"
```

Don't use spaces before or after commas. You can use a string with group members (usernames) separated by commas. Use blanks between commas if you don't want to set those fields.

If you want to remove groups, use a file like the following example. If you want to specify the group id use a number, if you only want to use the group's name set it between double quotes and set 0 as the group id.

```bash
gid, name
0,"devel"
2,""
```
