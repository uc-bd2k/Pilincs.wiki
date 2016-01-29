### Modify configuration

 To adjust the application to your needs look at:
 ```
 /src/main/resource/application.yml
 ```
 After changing properties file you need to build sources again. To run `mysql` profile type: 
 
 ```
 java --spring.profiles.active=mysql -jar build/libs/*.jar
 ```
 Consider changing database engine (a template of MySQL configuration is included). You may also change deployment path (currently set to /pilincs). Or just select Panorama folders that are relevant to your needs.

Preview of the configuration file is here:<br/> 
 https://github.com/sajmmon/Pilincs/blob/master/src/main/resources/application.yml