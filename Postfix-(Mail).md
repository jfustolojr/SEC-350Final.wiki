# Postfix
## Installation
* Install postfix

`sudo apt-get install postfix`
* Select "Internet Site"
* Set system mail name

## Setup to use with gmail servers
* Go to /etc/postfix/sasl/
* Edit sasl_passwd

`[smtp.gmail.com]:587 bababooey.sec350@gmail.com:password`
* Create a postmap

`sudo postmap /etc/postfix/sasl/sasl_passwd`
* Edit /etc/postfix/main.cf and find the line for relayhost. Set to [smtp.gmail.com]:587 Ex: relayhost = [smtp.gmail.com]:587

* Edit /etc/postfix/main.cf and put the following at the bottom

```
# Enable SASL Authentication
smtp_sasl_auth_enable = yes
smtp_sasl_security_options = noanonymous
smtp_sasl_password_maps = hash:/etc/postfix/sasl/sasl_passwd
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
```
* Restart postfix

`sudo systemctl restart postfix`

## Sending an email
* Use the following command

```
sendmail emai@address
Subject: 
body
```
* Press Ctrl+D to send