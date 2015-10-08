## Static Assignment

Static assignment is preferred.
Address space??
Private scheme?  IPV4 vs IPv6?  Any OpenStack consequences?  Any Regional consequences?

## DHCP
### Config
'/etc/sysconfig/network-scripts/ifcfg-enxx'

File contents reads...
'DEVICE=ethX
BOOTPROTO=dhcp
ONBOOT=yes'

### Refresh IP lease
`%sudo dhclient -r` followed by `%sudo dhclient`

## Network Help
http://www.ipaddressguide.com/cidr - network IP calculator

# Centos 7 Firewall Mgt

## Expose a service through the Firewall
When setting up a service - for instance Saltstack master - on Centos 7, the firewall daemon will prevent minions from connecting to the master until certain ports are exposed.  Follow this tutorial to open up the necessary ports:

http://stackoverflow.com/questions/24729024/centos-7-open-firewall-port

In the case of the Saltstack Master:

    %sudo firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent
    %sudo firewall-cmd --reload