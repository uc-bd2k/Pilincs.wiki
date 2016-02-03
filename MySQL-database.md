In order to run pilincs with MySQL type: 
 
 ```
 java -jar build/libs/*.jar --spring.profiles.active=mysql 
 ```
This profile requires:
* MySQL server running 
* Existence of a database named ``pilincs`` 
* A user account with credentials as in Yaml 

More detailed instructions:
1. Start MySQL server with ``sudo service start mysql``
2. Login to MySQL with ``mysql -u myuser -p``
3. Create a database if it does not exist ``create database pilincs;`` 
4. Modify username and password in Yaml configuration file:
```
    username: your-user
    password: your-password
```
Please remember about a space after ':'.
5. Build pilincs with ``gradle clean build``.

