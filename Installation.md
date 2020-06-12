## Requirements 
* Redis
* Java 1.8
* Maven

## Installation 
The project can be built using the maven build command. The war file gets created in the directory - target/

``mvn clean install -DskipTests``

You can deploy the war file on a Jetty server. If you want to run it from the source you can try : 

``mvn jetty:run``

## Config
Update the appropriate fields in config.ini and keep it in your working directory. 
```yaml
redis.host=<redis host>
redis.port=<redis port>
auth.enabled=true
googleauth.domain=<your domain on which SSO is supposed to happen like bounceshare.com>
tileserver.url=<tile server url>
tileserver.id=<tile server id>
google.clientid=<google client id for SSO>
admin.email=<first user who will have admin privileges>
```

Redis is used to store the Atlas Config which includes Page Info, Auth Roles etc. 


