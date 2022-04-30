# Graylog Sidecar
## Prerequisites
1. Create a new input feed on Graylog binding to address 0.0.0.0 and port 5044.
2. Allow port 5044 through the log server's local firewall.

## Install Sidecar 
1. Graylog has a submenu for sidecars. Go to this menu and select "Create or reuse a token for the graylog-sidecar user."
2. Create a new token and save it to a secure area.
3. Download sidecar using wget: ```wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe``` - If a newer release of sidecar is released, use that link.
4. ``` ./sidecar.exe /S -SERVERURL=http://<log_server_hostname>:9000/api -APITOKEN=<api_token>``` - Install sidecar locally
5.  ``` cd 'C:\Program Files\Graylog\sidecar\'``` - Navigate to the Graylog program folder.
6. ``` ./graylog-sidecar.exe -service install``` - Install sidecar to the log server.
7. ``` ./graylog-sidecar.exe -service start``` - Start the sidecar residing on the log server.
