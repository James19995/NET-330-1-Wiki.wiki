# Navigating 
**enable**: Enables privileged mode <br />
**configure**: starts the configuration terminal <br />
**interface FastEthernet 0/#**: configure a port <br />
**interface range FastEthernet 0/#-#**: configure multiple ports range<br />
**interface vlan #**: starts vlan interface config mode <br />

# Creating and managing VLANS/trunks 
**vlan # names {vlan name}**: makes/changes a vlan <br />
**switchport access vlan #**: sets the port(s) to use the listed vlan <br />
**switchport mode trunk**: sets the port(s) to trunk <br />
**ip address {x.x.x.x} {255.x.x.x}**: sets IP and subnet for active vlan <br />
**ip helper-address {x.x.x.x}**: sets the path to the dhcp server <br />

#Setting up NAT
** **: <br />
# Other
**copy running-config startup-config**: saves your work<br />
**ip routing**: turns on routing on multilayer switches<br />
** **: <br />