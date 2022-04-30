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

# Turn Into Second Domain Controller
  * Within server manager, go to Manage>Add Roles and Features
  * Add ADDS and Group Policy Management 
  * Install 
  * After install click _Promote this server to a domain controller_
  * Add to existing domain and enter [domain]
  * Enter DSRM Password
  * Leave any other options as default (Do not worry about "delegation for DNS servers" Errors)
  * Install

# DNS DNS DNS DNS DNS DNS DNS DNS DNS - DON'T EVENT THINK ABOUT SKIPPING THIS!!!!!!!!!!!!
 * Within Server Manager, go to Tools>DNS
 * Create Forward Lookup Zone for [domain] if not created already
 * Create Reverse Look up Zones for LAN, DMZ, MGMT
 * Add entries for hosts that will not be joining the Domain

# Create Simple Shared Folder
  * Within Server Manager, go to File and Storage Services 
  * Shares 
  * right click and select new share
  * SMB Share - Quick 
  * Keep defaults and select the DC you want the Share to be stored on