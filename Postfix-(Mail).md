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
