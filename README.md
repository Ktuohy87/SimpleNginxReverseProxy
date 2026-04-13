Simple Nginx Reverse SSL Proxy

DISCLAIMER: This package is intened for development or home lab usage. By no means is this production ready
            in any fashion!! This package comes with no warranty. Use at your own risk.
            
Setup Instructions:
1. Add server certificate and key to nginx_ssl_proxy/certs/
2. OPTIONAL: Activate alternative Nginx configuration (no tls, tls w/ http redirect, tls w/o redirect)
3. Bring up the containers: docker-compsose up

Testing:
1. Test HTTP from the docker host: curl -v http://localhost:9080
2. Test HTTPS from the docker host: curl -v https://localhost:9443

Profit!!