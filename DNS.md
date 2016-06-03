The DNS server is a classic ubuntu container, on which we installed a bind9 service

For ns1
The zone file is as such : 

    $TTL    604800
    @	IN	SOA	ns1.wt8.ephec-ti.be admin.wt8.ephec-ti.be (
                 3       ; Serial
                 604800     ; Refresh
                 86400     ; Retry
                 2419200     ; Expire
                 604800 )   ; Negative Cache TTL
    ;
    ; name servers - NS records
    @	IN      NS      ns1.wt8.ephec-ti.be.
    	IN 	MX	10	wt8.ephec-ti.be.
    
    
    
    ns1		IN      A	51.255.40.2   
    b2b		IN      A	51.255.40.2
    www		IN      A	51.255.40.2
    @		IN	A	51.255.40.2
    mail	IN	A	51.255.40.2

while the named.conf.local file is 
    
    include "/etc/bind/zones.rfc1918";
    
    zone "wt8.ephec-ti.be"{
    	type master;
         file "/etc/bind/db.wt8.ephec-ti.be";
    };
 


To run the container, you need to only do this command :

`docker run -ti -d --name ns1 -p 53:53/tcp -p 53:53/udp ubuntu`

once it is done, install bind9

`apt install bind9`

and edit the zone files and named.conf.local

finally, 

`service bind9 reload`

and it should works

For ns1 :
$TTL 86400

@       IN      SOA     ns1.wt8.ephec-ti.be.      admin.wt8.ephec-ti.be. (
                        2016060301	; serial number YYMMDDNN
                        28800           ; Refresh
                        7200            ; Retry
                        864000          ; Expire
                        86400           ; Min TTL
			)

                NS      ns1.wt8.ephec-ti.be. 
                NS      ns2.wt8.ephec-ti.be. 

                MX      10 mail.wt8.ephec-ti.be.

  intranet        IN      A       172.17.0.3
  ns1             IN      A       51.255.40.2
  ns2             IN      A       172.17.0.4
