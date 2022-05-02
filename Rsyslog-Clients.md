##  Use this for all rsyslog clients sending to Graylog and modify accordingly
```
# Used to send User logs
user.notice @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
#
# Used to send Authorization logs
authpriv.* @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
#
# Used to send mail logs
maillog_file @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
#
# Used to send HTTPS logs
local3.* @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
local4.* @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
#
# Used to send FTP logs
ftp.* @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
```