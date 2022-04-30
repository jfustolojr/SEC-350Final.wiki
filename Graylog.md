# [Sidecars](https://github.com/jfustolojr/SEC-350Final/wiki/Logging-Windows#graylog-sidecar)

# Inputs 
## How to create an Input
1. Go to System>Inputs
2. Choose Input (ex. Beats)
3. Bind address 0.0.0.0 with [port]

# Streams 
## How to create a Stream
1. Start with a log you want to build a stream off of (ex. Failed Logons for DC's)
2. load a message that will help build a stream (failed logon log)
3. Add Stream Rule
  a. Add rules that will match your preloaded message, and not match ones you do not want (ex. event code match 4625, logon type 2, and source must be a DC)

# Sidecars 

# Dashboards