#Installation 
The differents web servers all run through a basic nginx container

## Main web server

`docker run -d -ti --name www -e "VIRTUAL_HOST=www.wt8.ephec-ti.be,wt8.ephec-ti.be" -v /home/faust/www/docker-nginx/html:/usr/share/nginx/html nginx`

## B2B web server

`docker run -d -ti --name b2b -e "VIRTUAL_HOST=b2b.wt8.ephec-ti.be" -v /home/faust/b2b/docker-nginx/html:/usr/share/nginx/html nginx`

## Intranet web server

`docker run -d -ti --name intranet --net=protected-network -e "VIRTUAL_HOST=intranet.wt8.ephec-ti.be" -v /home/faust/intranet/docker-nginx/html:/usr/share/nginx/html nginx`

`-v`is used to create a share volume between the container and the main server, for ease of editing the web files.
`-e "VIRTUAL_HOST=domaine` is used to create a hostname on the reverse proxy, to forward everything through the single port 80.

You just have to edit the file in the created volume to edit the webpage now.

# Ressources
https://hub.docker.com/_/nginx/

https://github.com/jwilder/nginx-proxy