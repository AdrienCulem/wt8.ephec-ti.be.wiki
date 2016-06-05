# Installation 
owncloud Services

Installed on a basic ubuntu container, You just need to expose port 80 and 443, only HTTPS will work by default.

Easy installation, just download the tar or zip on their website `wget https://download.owncloud.org/community/owncloud-9.0.2.tar.bz2` and start the wizard.

Since Owncloud is running on Apache, it install a whole lot of PHP addon, and you also have to change a couple of configuration file in the /etc/apache/sites-enabled directory, please refere to the github config file to know what to modify.
 
Don't forget to create a table before hand so that the wizard can have access to a user table and create users.

Note : We had to change the right to access some file for Owncloud, so please use this script to do so :

    #!/bin/bash
    ocpath='/var/www/owncloud'
    htuser='www-data'
    htgroup='www-data'
    rootuser='root'
    
    printf "Creating possible missing Directories\n"
    mkdir -p $ocpath/data
    mkdir -p $ocpath/assets
    mkdir -p $ocpath/updater
    
    printf "chmod Files and Directories\n"
    find ${ocpath}/ -type f -print0 | xargs -0 chmod 0640
    find ${ocpath}/ -type d -print0 | xargs -0 chmod 0750
    
    printf "chown Directories\n"
    chown -R ${rootuser}:${htgroup} ${ocpath}/
    chown -R ${htuser}:${htgroup} ${ocpath}/apps/
    chown -R ${htuser}:${htgroup} ${ocpath}/assets/
    chown -R ${htuser}:${htgroup} ${ocpath}/config/
    chown -R ${htuser}:${htgroup} ${ocpath}/data/
    chown -R ${htuser}:${htgroup} ${ocpath}/themes/
    chown -R ${htuser}:${htgroup} ${ocpath}/updater/
    
    chmod +x ${ocpath}/occ
    
    printf "chmod/chown .htaccess\n"
    if [ -f ${ocpath}/.htaccess ]
     then
      chmod 0644 ${ocpath}/.htaccess
      chown ${rootuser}:${htgroup} ${ocpath}/.htaccess
    fi
    if [ -f ${ocpath}/data/.htaccess ]
     then
      chmod 0644 ${ocpath}/data/.htaccess
     chown ${rootuser}:${htgroup} ${ocpath}/data/.htaccess
    fi

# Ressources
https://doc.owncloud.org/server/7.0/admin_manual/installation/source_installation.html
