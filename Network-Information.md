| CIDR | Network |
| ------------- | ------------- |
| 10.0.17.0/24 | WAN |
| 172.16.50.0/28| DMZ |
| 172.16.150.0/24 | LAN |
| 172.16.200.0/28 | MGMT |

| Host Name | IP Address | Network | Domain Joined |
| ------------- | ------------- | ------------- | ------------- |
| fw01-bababooey | 10.0.17.104, 172.16.[50.150.200].1 | WAN,DMZ,LAN,MGMT | - [] |
| rw01-bababooey | 10.0.17.54 | WAN | - [] |
| dc01-bababooey | 172.16.200.10 | MGMT | - [x] |
| dc02-bababooey | 172.16.200.11 | MGMT | - [x] |
| log01-bababooey | 172.16.200.12 | MGMT | - [] |
| mail01-bababooey | 172.16.50.3 | DMZ | - [] |
| jump-bababooey | 172.16.50.2 | DMZ | - [] |
| wwks1-bababooey | 172.16.150.5 | LAN | - [x] |
| wwks2-bababooey | 172.16.150.6 | LAN | - [x] |
| ftp01-bababooey | 172.16.150.10 | LAN | - [] |