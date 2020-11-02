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

# Setting up NAT/PAT and Static routs
**ip route {x.x.x.x} {255.x.x.x} {y.y.y.y}**: send traffic from ip-x to ip-y <br />
**ip nat inside**: sets the active port to be the internal network (LAN) <br />
**ip nat outside**: sets the active port  to be the outbound port (WAN) <br />
**ip nat [inside/outside] source static {x.x.x.x} {y.y.y.y}**: sets to direct traffic addressed to ip-y to go to ip-x <br />
**ip nat pool {name} {x.x.x.x} {y.y.y.y} netmask {255.x.x.x}**: creates a pool of addresses from ip-x to ip-y that can be used for NAT  <br />
**access-list {#} permit {x.x.x.x} {x.x.x.255}**: sets a limit on what IPs can use the NAT address pool <br />
**ip nat inside source list {1} pool {name} overload**: combines the access list with our pool and overload sets the ip to be used by many clients <br />

# Setting up OSPF
**router ospf {#}**: opens configuration for OSPF instance # <br />
**network {x.x.x.x} {x.x.x.255} area {#}**: sets the network and wildcard then area for OSPF <br />
**ip ospf authentication-key {pass}**: sets a plain text OSPF password on the active interface <br />
**ip ospf authentication**: sets the router to look for plain text OSPF auth on the active interface <br /> 
**ip ospf message-digest-key {#} md5 {pass}**: sets the md5 message on the active interface <br />
**ip ospf authentication message-digest**: sets the router to look for md5 auth on the active interface <br />
**default-information originate**: sets the router to share default gateway to other routers <br />

# BGP setup
**router bgp {#}**: opens BGP config <br />
**redistribute ospf 1**: shares the ospf 1 settings <br />
**neighbor {x.x.x.x} remote-as {#}**: declares ip-x as a BGP neighbor at as-# <br />
**network {x.x.x.x} mask {255.x.x.x}**: states the network on this as <br />

# VPN & IPSEC
**access-list {#} permit ip {x.x.x.x} {x.x.x.255} {y.y.y.y} {y.y.y.255}**: sets the access list to allow from x to y <br />
**crypto isakmp policy {#}**: opens policy configuration <br />
**encryption aes 256**: sets the type of encryption <br /> 
**authentication pre-share**: sets authentication <br />
**group {#}**: sets the group limited to 5 in packet tracer but higher <br />
**crypto isakmp key {text} address {x.x.x.x}**: sets the key for the destination <br />
**crypto ipsec transform-set {text} esp-aes esp-sha-hmac**: sets the ipsec to use esp in the internal tunnel <br />
**crypto map {test} {#} ipsec-isakmp**: sets the map config <br />
**description {text}**: sets description <br />
**set peer {x.x.x.x}**: set the peer router <br />
**set transform-set {VPN-SET}**: links the VPN set <br />
**match address {AL #}**: matches to the access list number <br />
**crypto map {VPN-MAP}**: binds the map to the active interface <br />


# Other
**copy running-config startup-config**: saves your work <br />
**ip routing**: turns on routing on multilayer switches <br />
**ip default-gateway {x.x.x.x}**: sets the default gateway on a router <br />
