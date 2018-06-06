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
       maxDays="21" />
```
* %D - Time taken to process the request, in millis
* maxDays="30" - The maximum number of days rotated access logs will be retained for before being deleted. 

### [UMASK](https://tomcat.apache.org/tomcat-8.5-doc/security-howto.html#Non-Tomcat_settings)
* set `UMASK` properly, e.g. `002`, if the log file will be read by other users.
* tomcat default `UMASK` is `027`, see `bin/catalina.sh`, read/write only permitted by owner.  

### [Request Dumper Filter](https://tomcat.apache.org/tomcat-8.5-doc/config/filter.html#Request_Dumper_Filter)(optional)
* The Request Dumper Filter logs parameters/content from the request and response.
#### CATALINA_BASE/conf/web.xml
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
#### CATALINA_BASE/conf/logging.properties 
```
handlers = ..., 1request-dumper.org.apache.juli.FileHandler
...

# To this configuration below, 1request-dumper.org.apache.juli.FileHandler
# also needs to be added to the handlers property near the top of the file
1request-dumper.org.apache.juli.FileHandler.level = INFO
1request-dumper.org.apache.juli.FileHandler.directory = ${catalina.base}/logs
1request-dumper.org.apache.juli.FileHandler.prefix = request-dumper.
1request-dumper.org.apache.juli.FileHandler.formatter = org.apache.juli.VerbatimFormatter
1request-dumper.org.apache.juli.FileHandler.maxDays = 7
org.apache.catalina.filters.RequestDumperFilter.level = INFO
org.apache.catalina.filters.RequestDumperFilter.handlers = 1request-dumper.org.apache.juli.FileHandler
```
