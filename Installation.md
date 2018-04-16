## Tomcat
### bin/setenv.sh 
```
export CATALINA_OPTS="$CATALINA_OPTS -Xms1024m -Xmx1024m"
```

### con/server.xml
* [Access Log Valve](https://tomcat.apache.org/tomcat-8.5-doc/config/valve.html#Access_Log_Valve/Attributes)
```
%D - Time taken to process the request, in millis
```
