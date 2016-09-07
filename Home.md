curl commands to test the REST endpoints after I run "mvn jetty:run"

```
$ curl -v -s "http://localhost:8080/rest/hello?name=Alan"
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/hello?name=Alan HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Wed, 07 Sep 2016 18:17:50 GMT
< Content-Type: text/plain
< Content-Length: 10
< Server: Jetty(9.3.11.v20160721)
<
* Connection #0 to host localhost left intact
hello Alan
```

```
$ curl -v -s "http://localhost:8080/rest/today"
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/today HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Wed, 07 Sep 2016 18:17:57 GMT
< Content-Type: text/plain
< Content-Length: 9
< Server: Jetty(9.3.11.v20160721)
<
* Connection #0 to host localhost left intact
Wednesday
```