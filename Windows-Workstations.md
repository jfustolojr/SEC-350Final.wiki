# Sync Windows Server Time
  *  Retrieve latest config 
     * ```w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org```
  *  Stop Service
     * ```net stop w32time```
  *  Start Service
     * ```net start w32time```
  *  Sync Time
     * ```w32tm /resync```
  *  Check Sync
     * ```w32tm /query /source```

# Join Domain as Client
  * Change the PC's DNS to dc01 and dc02
  * Within Control Panel, go to System and Security>System
  * Under Computer name, domain, and workgroup, go to Change settings
  * Join Domain

# [Logging](https://github.com/jfustolojr/SEC-350Final/wiki/Logging-Windows)