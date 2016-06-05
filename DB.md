# Installation 

The database is a simple mysql container exposing 3306. It is currently emply, the goal being simply to be able to access it from the inside only via a telnet or other medium.

The command to run is this one :
`docker run --name db -e MYSQL_ROOT_PASSWORD=pwd -d -ti -p 3306:3306 mysql`

# Ressources 

https://hub.docker.com/_/mysql/