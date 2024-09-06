> From https://github.com/fukamachi/woo/pull/115

## Usage
Use SSL key arguments of `woo:run` or `clack:clackup`.

```commonlisp
(woo:run app
         :ssl-cert-file #P"path/to/cert.pem"
         :ssl-key-file #P"path/to/key.pem"
         :ssl-key-pass "password")

(clack:clackup app
               :ssl-cert-file #P"path/to/cert.pem"
               :ssl-key-file #P"path/to/key.pem"
               :ssl-key-pass "password")
```

To disable the HTTPS support to omit a dependency on CL+SSL, add `woo-no-ssl` to `cl:*features*`.

## TODO
* [x]  Basic implementation
* [x]  HTTPS for static files
  
  * **[FUTURE TASK]** Add a flag to use `SSL_sendfile` (Using Kernel TLS) for better performance
* [x]  Refactoring
  
  * Wrap symbol references to internal symbols of cl+ssl
  * Better to reduce conditional flows (socket-ssl-stream)
* [x]  Add a feature to disable HTTPS to omit the dependency on cl+ssl
* [x]  Run tests for HTTPS
* [x]  Proper error code handling on SSL I/O (ssl-read/ssl-write)
* [x]  Benchmark to make sure its performance downgrade is limited or permissible
  
  * Not much difference from the master branch
  * Single thread: HTTP = 61k / HTTPS = 56k
  * 4 threads: HTTPS = 137k / HTTPS = 105k

