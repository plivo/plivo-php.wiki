# Common Errors

This page is to record common errors and solutions that can occur when using [plivo-php](https://github.com/plivo/plivo-php).

## GuzzleHttp Errors

If you get a `GuzzleHttp\Exception\RequestException` error like this:

```
( ! ) Fatal error: Uncaught exception 'GuzzleHttp\Exception\RequestException' with 
message 'cURL error 60: SSL certificate problem: self signed certificate in 
certificate chain (see http://curl.haxx.se/libcurl/c/libcurl-errors.html)' in 
C:\wamp\www\vendor\guzzlehttp\guzzle\src\Handler\CurlFactory.php on line 187

( ! ) GuzzleHttp\Exception\RequestException: cURL error 60: SSL certificate 
problem:self signed certificate in certificate chain (see 
http://curl.haxx.se/libcurl/c/libcurl-errors.html) in 
C:\wamp\www\vendor\guzzlehttp\guzzle\src\Handler\CurlFactory.php on line 187
```

Please download [cacerts.pem](https://curl.haxx.se/ca/cacert.pem) and save it to

    C:\wamp\bin\php\php5.5.12\cacert.pem

Then open 

    C:\wamp\bin\php\php5.5.12\php.ini

and find the line that starts with 

    curl.cainfo =

and change it to 

    curl.cainfo = "C:\wamp\bin\php\php5.5.12\cacert.pem"

Make sure to include the double quotes. Remove any other lines which start with `curl.cacert`.
