## Tomcat
### bin/setenv.sh 
```
export CATALINA_OPTS="$CATALINA_OPTS -Xms1024m -Xmx1024m"
```

### con/server.xml
#### [Access Log Valve](https://tomcat.apache.org/tomcat-8.5-doc/config/valve.html#Access_Log_Valve/Attributes)
* %D - Time taken to process the request, in millis
* maxDays="30" - The maximum number of days rotated access logs will be retained for before being deleted. 
```
<Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
       prefix="localhost_access_log" suffix=".txt"
       pattern="%h %l %u %t &quot;%r&quot; %s %b %D"
       maxDays="30" />
```

