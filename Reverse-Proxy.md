#Installation
We used [jwilder/nginx-proxy](https://github.com/jwilder/nginx-proxy) which is an automated reverse proxy, so we don't need to edit the proxy_pass every time.

It uses docker-gen which get notified of every change in a container (IP, etc) and modify the reverse-proxy in consequences

DMZ

`docker run -d -p 80:80 --name rproxy-dmz -e DEFAULT_HOST=wt8.ephec-ti.be -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy`

protected network 
!!! doesn't work because port 80 *2... You don't really need a rproxy anyway

`docker run -d -p 80:80 --name rproxy-pnw -e DEFAULT_HOST=wt8.ephec-ti.be --net=protected-network -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy`

# Ressources
https://github.com/jwilder/nginx-proxy

http://jasonwilder.com/blog/2014/03/25/automated-nginx-reverse-proxy-for-docker/

