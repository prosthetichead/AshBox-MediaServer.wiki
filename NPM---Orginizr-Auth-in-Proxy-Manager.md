location 
```
~ /organizr-auth/(.*)
```
Forward Hostname / IP
```
10.1.1.26/api/v2/auth/$1
```
Port
```
82
```
In the cog advanced area add
```
proxy_pass_request_body off;
proxy_set_header Content-Length "";
```



if the service uses an API create a second location
point this at /api and the api end point on the local server (eg. 10.1.1.26/api) and set the local port
in the advanced cog add 
```
auth_request off;
```

Advanced Tab (0,1,2,3,4 depending on level of security. 0 is admin, 4 is user)
```
auth_request /organizr-auth/4;  
proxy_intercept_errors on; 
error_page 401 https://bowiecat.com/?error=$status&return=$scheme://$server_name$request_uri;
error_page 400 402 403 404 405 408 502 503 504  https://YOUR.DOMAIN.COM/?error=$status;
error_page 500 https://bowiecat.com/?error=401&return=$scheme://$server_name$request_uri;
```


