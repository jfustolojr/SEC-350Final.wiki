# VSFTPD
## Initial Setup
As recommended, I created a user for ftp specifically.
```bash
sudo useradd -m ftpuser
sudo passwd ftpuser
```
### Install VSFTPD
```bash
sudo apt install vsftpd -y
```
### Start the FTP server
```bash
sudo systemctl enable vsftpd
sudo systemctl start vsftpd
```
## Config Changes
Before making these changes, backup the file in case of a major error.
### ```/etc/vsftpd.conf.```
```bash
#write_enable=YES - Uncomment this to "write_enable=YES" to allow put commands.
anonymous_enable=YES - Change this value to NO so a named user is required to login
#ftpd_banner=<some_data> - Uncomment this value and provide a welcome message.
Finally, add syslog_enable=YES to allow FTP logs to be sent to rsyslog.
```
### ```/etc/rsyslog.d/sec350.conf```
Add a new line to send FTP logs to log01:
```bash
ftp.* @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
```