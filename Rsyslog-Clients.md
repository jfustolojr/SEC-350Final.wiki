# Use this for all rsyslog clients sending to Graylog and modify accordingly
```
user.notice @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
authpriv.* @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
maillog_file @172.16.200.12:1514;RSYSLOG_SyslogProtocol23Format
```