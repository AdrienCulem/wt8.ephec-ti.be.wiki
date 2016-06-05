#Installation
The mail container is a classic ubuntu container, in which we installed Postfix and Dovecot;
Postfix is the SMTP side of the mail service, while Dovecot is doing the POP3 access to the user.

We are using a authentication system via plain text or MD5 encryption (both work) over TLS certificate.

Currently, everything work except the fact that the mail arriving to the mail server are being directed toward a wrong directory, and so an external mail client can't pull the mails currently.

To set up, you need to run an ubuntu countainer with these exposed ports : 
0:25->25/tcp, 0.0.0.0:110->110/tcp, 0.0.0.0:143->143/tcp, 0.0.0.0:465->465/tcp, 0.0.0.0:587->587/tcp, 0.0.0.0:993->993/tcp, 0.0.0.0:995->995/tcp 

You then just need to install Postfix, and get the configuration file on github.
Then install Dovecot and do the same.

# Ressources 
https://www.linode.com/docs/email/postfix/email-with-postfix-dovecot-and-mysql

https://appbead.com/blog/how-to-setup-mail-server-on-debian-8-jessie-with-postfix-dovecot-2.html

http://www.stefan-seelmann.de/wiki/mailserver-postfix-dovecot