## Tomcat
### bin/setenv.sh 
```
export CATALINA_OPTS="$CATALINA_OPTS -Xms1024m -Xmx1024m"
```

### con/server.xml
#### [Access Log Valve](https://tomcat.apache.org/tomcat-8.5-doc/config/valve.html#Access_Logging)
```
<Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
       prefix="localhost_access_log" suffix=".txt"
       pattern="%h %l %u %t &quot;%r&quot; %s %b %D"
       maxDays="30" />
```
* %D - Time taken to process the request, in millis
* maxDays="30" - The maximum number of days rotated access logs will be retained for before being deleted. 

### [Request Dumper Filter](https://tomcat.apache.org/tomcat-8.5-doc/config/filter.html#Request_Dumper_Filter)
#### `CATALINA_BASE/conf/web.xml`
```
<filter>
    <filter-name>requestdumper</filter-name>
    <filter-class>
        org.apache.catalina.filters.RequestDumperFilter
    </filter-class>
</filter>
<filter-mapping>
    <filter-name>requestdumper</filter-name>
    <url-pattern>*</url-pattern>
</filter-mapping>
```

