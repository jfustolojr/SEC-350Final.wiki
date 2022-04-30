# Install ADDS
  * ```Add-WindowsFeature AD-Domain-Services```
  * Set DC, Domain Name, and Install DNS
    * ```Install-ADDSForest -DomainName [domain] -InstallDNS```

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

# Enable RDP
  * Enter sconfig 
    * ```sconfig```
  * Select Remote Desktop
    * ```7```
  * Enable RDP
    * ```E```
  * Enable NLA
    * ```1```

