# ADDS Logging
1. Navigate to Group Policy Management. Within Server Manager click Tools>Group Policy Management
2. Under the Domain Controller, edit the Default Domain Policy
3. Navigate to Computer Configuration>Policies>Windows Settings>Security Settings>Local Policies>Audit Policy and set the following:
  * Audit account management: "Success"
  * Audit directory service access: "Success"
  * Audit logon events: "Success" and "Failure"
4. Navigate to Computer Configuration>Policies>Windows Settings>Security Settings>Advanced Audit Policy>Audit Policy and set the following:
  * Account Management
    * Audit Computer Account Management: "Success"
    * Audit Distribution Group Management: "Success"
    * Audit Security Group Management: "Success"
    * Audit User Account Management: "Success"
  * DS Access
    * Audit Directory Service Access: "Success"
  * Logon/Logoff
    * Audit Logoff: "Success"
    * Audit Logon: "Success"

# Sysmon
1. Download [Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
2. Download SwiftOnSecurity's [config](https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml)
3. Install Sysmon - ``` sysmon.exe -accepteula -i sysmonconfig.xml ```

# Graylog Sidecar
## Prerequisites
1. Create a new input feed on Graylog binding to address 0.0.0.0 and port 5044.
2. Allow port 5044 through the log server's local firewall.

## Create Collector
1. Graylog has a submenu for sidecars. Go to this menu. 
2. Select "Create or reuse a token for the graylog-sidecar user." Create a new token and save it to a secure area.
3. Select Configuration. Go to Create Configuration
4. Name it "Windows Sidecar", Set Collector to "Winlogbeat on Windows"
5. Under Configuration add ``` - name: Microsoft-Windows-Sysmon/Operational```

## Install Sidecar
1. Download sidecar using wget: ```wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe``` - If a newer release of sidecar is released, use that link.
2. ``` ./sidecar.exe /S -SERVERURL=http://<log_server_hostname>:9000/api -APITOKEN=<api_token>``` - Install sidecar locally
3.  ``` cd 'C:\Program Files\Graylog\sidecar\'``` - Navigate to the Graylog program folder.
4. ``` ./graylog-sidecar.exe -service install``` - Install sidecar to the log server.
5. ``` ./graylog-sidecar.exe -service start``` - Start the sidecar residing on the log server.

# Shared Drive
Having many client to add as sidecar's can get tedious and become a lengthy process. That is why we are going to add everything we need to the share drive. Move the Sysmon and Sysmon config downloads, the Sidecar installation, and the API (temporarily) to the [shared drive](https://github.com/jfustolojr/SEC-350Final/wiki/DC02#create-simple-shared-folder)


