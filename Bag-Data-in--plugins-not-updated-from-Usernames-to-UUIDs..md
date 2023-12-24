In case your bag data in `/plugins/HavenBags/bags` still uses usernames, instead of UUIDs.<br>
You can set the config value "config-version" to 1.<br>
```yml
############################################################
# +------------------------------------------------------+ #
# |                       Config                         | #
# +------------------------------------------------------+ #
############################################################

# DO NOT EDIT
config-version: 2

# Additional messages used for debugging.
debug: false
check-updates: true
```

This will cause upgrade validation to trigger, triggering the [BagConversion()](https://github.com/Valorless/HavenBags/blob/main/src/main/java/valorless/havenbags/Main.java#L230) function, converting data from usernames to UUIDs.<br>