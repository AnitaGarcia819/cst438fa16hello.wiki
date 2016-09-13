curl commands to test the REST endpoints after I run "mvn jetty:run"

## rest/randomquestion 
```
Anitas-MacBook-Pro-2:~ anitagarcia$ curl -v -s http://localhost:8080/rest/randomquestion
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/randomquestion HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 04:30:22 GMT
< Content-Type: text/plain
< Content-Length: 26
< Server: Jetty(9.3.11.v20160721)
< 
* Connection #0 to host localhost left intact
What is my favorite color?

```

## rest/testanswer
```
Anitas-MacBook-Pro-2:~ anitagarcia$ curl -v -s http://localhost:8080/rest/testanswer?question=Roses are&answer=red
[1] 4803
Anitas-MacBook-Pro-2:~ anitagarcia$ *   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/testanswer?question=Roses HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 05:38:21 GMT
< Content-Type: text/plain
< Content-Length: 26
< Server: Jetty(9.3.11.v20160721)
< 
* Connection #0 to host localhost left intact
You need to type an answer* Rebuilt URL to: are/
* Could not resolve host: are
* Closing connection 1
```