In general MySQL is much slower than H2 in populating tables. But it is slightly faster in responding to queries.
In order to run pilincs with MySQL type: 
 
 ```
 java -jar build/libs/*.jar --spring.profiles.active=mysql 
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