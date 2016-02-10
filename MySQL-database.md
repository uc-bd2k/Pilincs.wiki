In general MySQL is much slower than H2 in populating tables. But it is slightly faster in responding to queries.
In order to run pilincs with local and populated MySQL database type: 
 
 ```
 java -jar build/libs/*.jar --spring.profiles.active=mysql 
 ```

If you wish to use remote database, specify its location in config file or in command line e.g.:

```
--spring.datasource.url=jdbc:mysql://10.165.4.32:3306/pilincs_20160205
```

If you wish to populate MySQL from scratch add modify `spring.jpa.hibernate.ddl-auto` from default `none` to `create-drop`:

```
--spring.jpa.hibernate.ddl-auto: create-drop
```

This profile requires:
* MySQL server running 
* Existence of a database named ``pilincs`` (the name can be changed in configuration file)
* Warning! All tables in the database are dropped at startup by Hibernate
* A user account with credentials as in Yaml 

More detailed instructions:<br/>
1. Start MySQL server with ``sudo service start mysql``<br/>
2. Login to MySQL with ``mysql -u myuser -p``<br/>
3. Create a database if it does not exist ``create database pilincs;`` <br/>
4. Modify username and password in Yaml configuration file:<br/>
```
    username: your-user
    password: your-password

Please remember about a space after ':'
```

Now build pilincs with ``gradle clean build``.


***

If you wish to monitor or preview MySQL server user 'MySQL Workbench' and define connection to '10.165.4.32:3306'.

***

In order to create a backup of MySQL database run in shell:
```
mysqldump -u myuser -p pilincs > dump.sql
# You will be asked for a password
```
In order to restore a database from a backup run in shell:
```
mysql -u myuser -p pilincs < dump.sql
# You will be asked for a password
```