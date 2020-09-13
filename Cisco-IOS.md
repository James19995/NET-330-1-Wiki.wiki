# Navigating 
**enable**: 
**configure**: starts the configuration terminal 
**interface FastEthernet 0/#**: configure a port 
**interface range FastEthernet 0/#-#**: configure multiple ports range
**interface vlan #**: starts vlan interface config mode

# Creating and managing VLANS/trunks 
**vlan # names {vlan name}**: makes/changes a vlan
**switchport access vlan #**: sets the port(s) to use the listed vlan
**switchport mode trunk**: sets the port(s) to trunk
**ip address {x.x.x.x} {255.x.x.x}**: sets IP and subnet for active vlan

# Other
**copy running-config startup-config**: saves your work
**ip routing**: turns on routing on multilayer switches