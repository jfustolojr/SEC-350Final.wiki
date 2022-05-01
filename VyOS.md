# VyOS Network Configuration
## The Basics
* Create new user:
  * ```bash 
    set system login user bababooey authentication plaintext-password <password>
    ```
* Change hostname:
  * ```bash 
    set system host-name fw01-bababooey
    ```
### Configuring Interfaces
For each interface:
* If dhcp is enabled:
  * ```bash
    delete interfaces ethernet <interface_name> address dhcp
    ```
* ```bash 
  set interfaces ethernet <interface_name> address <ip_address>/<CIDR>
  ```
* ```bash 
  set interfaces ethernet <interface_name> description <description>
  ```

### NAT Configuration
Configuring NAT translation, performed for each interface:
```bash
set nat source rule <number_rule> description <description>
set nat source rule <number_rule> outbound-interface <wan_interface>
set nat source rule <number_rule> source address <address_pool_to_NAT>
set nat source rule <number_rule> translation address masquerade
```
Configuring Port Forwarding for SSH to Jump:
```bash
set nat destination rule 20 descr "SSH to Jump"
set nat destination rule 20 dest port 22
set nat destination rule 20 inbound-int eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation add 172.16.50.
set nat destination rule 20 translation port <destination_port>
```

### DNS Service
Enable the DNS service on vyos with the following:
```bash
set service dns forwarding listen-address <listener_ip>
set service dns forwarding allow-from <allowed_subnet_ip>/<cidr>
set service dns forwarding system
```

\* This can be either the address of the interface you wish to route or 0.0.0.0 for all interfaces. Don't forget to include the CIDR notation.
### Routing with RIP
First, ensure that undesired manual routes are removed. Then, follow the following commands:
* ```set protocols rip interface <listen_interface>```
* ```set protocols rip network <advertised_network_address>/<CIDR>```

This will allow any IP coming from the listen_interface to route to the advertised_network.
### SSH
* ```set service ssh listen-address 0.0.0.0``` - Turns on SSH and sets it to listen globally. Change 0.0.0.0 to specify an interface to listen on.

On the client computer (rw01 for our lab), you need to create a public/private keypair to connect automatically instead of login:
* ```ssh-keygen -t rsa``` - Generate the keypair
* ```ssh-copy-id -i <public_key_location> <username>@<ip_address>``` - Connects to the vyos machine via <ip_address> and using one of the vyos' <username> as a login. Adds the public key to the vyos allowed keys.

At this point, you should be able to connect to vyos without logging in.
### Log Collection
The following will collect login attempts and successes and send them to our logging server.
* ```set system syslog host <ip_address> facility authpriv level info``` - The <ip_address> should be your logging server.