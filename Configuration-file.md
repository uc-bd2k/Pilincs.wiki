### Modify configuration

 To adjust the application to your needs look at:
 ```
 /src/main/resource/application.yml
 ```
 After changing properties file you need to build sources again. To run `mysql` profile type: 
 
 ```
 java -jar build/libs/*.jar --spring.profiles.active=mysql 
 ```
In the example above mysql profile is run. It requires:
* MySQL server running 
* Existence of a database named pilincs (all tables are being dropped at startup)
* A user account with credentials as in Yaml file

You may also change e.g. deployment path or port (currently set to /pilincs and 8080). Or just select Panorama folders that are relevant to your needs.

Preview of the configuration file is here:<br/> 
 https://github.com/sajmmon/Pilincs/blob/master/src/main/resources/application.yml