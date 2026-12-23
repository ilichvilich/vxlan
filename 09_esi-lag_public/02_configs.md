### SPINE1
```
root@SPINE1> show configuration | display set
set version 24.2R1-S2.5
set system host-name SPINE1
set system root-authentication encrypted-password "$6$CgvRwou8$KKCRVIs/md5X41Pn9K17pJqlYEG5LdbASIoe2fj9htoyRX6FtmlKvaKQK1IAkgynX/OWMubGkwriSo3TurfjU1"
set system syslog file interactive-commands interactive-commands any
set system syslog file messages any notice
set system syslog file messages authorization info
set system processes dhcp-service traceoptions file dhcp_logfile
set system processes dhcp-service traceoptions file size 10m
set system processes dhcp-service traceoptions level all
set system processes dhcp-service traceoptions flag packet
set interfaces ge-0/0/5 unit 0 family inet address 192.168.202.1/31
set interfaces ge-0/0/6 unit 0 family inet address 192.168.201.1/31
set interfaces ge-0/0/8 unit 0 family inet address 198.18.1.4/31
set interfaces ge-0/0/9 unit 0 family inet address 198.18.1.0/31
set interfaces fxp0 unit 0 family inet dhcp vendor-id Juniper-vmx-VM6B095A12E9
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-type stateful
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-ia-type ia-na
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-identifier duid-type duid-ll
set interfaces fxp0 unit 0 family inet6 dhcpv6-client vendor-id Juniper:vmx:VM6B095A12E9
set interfaces lo0 unit 0 family inet address 198.18.0.1/32
set policy-options prefix-list LOCATION-PREFIXES 198.18.0.0/24
set policy-options prefix-list LOCATION-PREFIXES 198.18.1.0/24
set policy-options prefix-list LOCATION-PREFIXES 198.18.2.0/24
set policy-options prefix-list LOCATION-PREFIXES 198.18.3.0/24
set policy-options policy-statement ACCEPT-INTERNET term 10 from route-filter 0.0.0.0/0 exact
set policy-options policy-statement ACCEPT-INTERNET term 10 then accept
set policy-options policy-statement ACCEPT-INTERNET term 20 then accept
set policy-options policy-statement ACCEPT-INTERNET term 999 then reject
set policy-options policy-statement BGP-to-AS100 term 10 from protocol static
set policy-options policy-statement BGP-to-AS100 term 10 then accept
set policy-options policy-statement BGP-to-AS100 term 999 then reject
set policy-options policy-statement BGP-to-AS200 term 10 from protocol static
set policy-options policy-statement BGP-to-AS200 term 10 then accept
set policy-options policy-statement BGP-to-AS200 term 999 then reject
set policy-options policy-statement LOAD-BALANCE then load-balance per-flow
set policy-options policy-statement REMOVE-SELF-LOCATION term 10 from protocol bgp
set policy-options policy-statement REMOVE-SELF-LOCATION term 10 from prefix-list-filter LOCATION-PREFIXES orlonger
set policy-options policy-statement REMOVE-SELF-LOCATION term 10 then reject
set policy-options policy-statement SPINE-to-LEAF term 10_DEFAULT from route-filter 0.0.0.0/0 exact
set policy-options policy-statement SPINE-to-LEAF term 10_DEFAULT then next-hop self
set policy-options policy-statement SPINE-to-LEAF term 10_DEFAULT then accept
set policy-options policy-statement SPINE-to-LEAF term 20_LOOPBACK from route-filter 198.18.0.0/24 upto /32
set policy-options policy-statement SPINE-to-LEAF term 20_LOOPBACK then accept
set policy-options policy-statement SPINE-to-LEAF term 30_SERVERS from route-filter 198.18.2.0/24 upto /32
set policy-options policy-statement SPINE-to-LEAF term 30_SERVERS then accept
set policy-options policy-statement SPINE-to-LEAF term 999 then reject
set routing-options router-id 198.18.0.1
set routing-options autonomous-system 65001
set routing-options static route 198.18.0.0/24 discard
set routing-options static route 198.18.0.0/24 preference 255
set routing-options static route 198.18.1.0/24 discard
set routing-options static route 198.18.1.0/24 preference 255
set routing-options static route 198.18.2.0/24 discard
set routing-options static route 198.18.2.0/24 preference 255
set routing-options static route 198.18.3.0/24 discard
set routing-options static route 198.18.3.0/24 preference 255
set routing-options forwarding-table export LOAD-BALANCE
set protocols router-advertisement interface fxp0.0 managed-configuration
set protocols bgp group AS-100 type external
set protocols bgp group AS-100 import REMOVE-SELF-LOCATION
set protocols bgp group AS-100 import ACCEPT-INTERNET
set protocols bgp group AS-100 export BGP-to-AS100
set protocols bgp group AS-100 peer-as 100
set protocols bgp group AS-100 neighbor 192.168.201.0
set protocols bgp group PUBLIC-FABRIC type internal
set protocols bgp group PUBLIC-FABRIC family inet unicast
set protocols bgp group PUBLIC-FABRIC family evpn signaling
set protocols bgp group PUBLIC-FABRIC export SPINE-to-LEAF
set protocols bgp group PUBLIC-FABRIC cluster 198.18.0.1
set protocols bgp group PUBLIC-FABRIC multipath
set protocols bgp group PUBLIC-FABRIC neighbor 198.18.1.1
set protocols bgp group PUBLIC-FABRIC neighbor 198.18.1.5
set protocols bgp group OVERLAY type internal
set protocols bgp group OVERLAY family evpn signaling
set protocols bgp group OVERLAY cluster 198.18.0.1
set protocols bgp group OVERLAY multipath
set protocols bgp group OVERLAY neighbor 198.18.0.3
set protocols bgp group OVERLAY neighbor 198.18.0.4
set protocols bgp group AS-200 type external
set protocols bgp group AS-200 import REMOVE-SELF-LOCATION
set protocols bgp group AS-200 import ACCEPT-INTERNET
set protocols bgp group AS-200 export BGP-to-AS200
set protocols bgp group AS-200 peer-as 200
set protocols bgp group AS-200 neighbor 192.168.202.0
```

### SPINE2
```
root@SPINE2> show configuration | display set | no-more
set version 24.2R1-S2.5
set system host-name SPINE2
set system root-authentication encrypted-password "$6$ont4T0Md$JBR3HOtalHJXfc2PA7MUZfRXh4fXLOiA.9Fj2JDauZRbqjLm7qE.ZvOxsxG9Xv2BT4ZoRkn47bLaZdCPi0plz/"
set system syslog file interactive-commands interactive-commands any
set system syslog file messages any notice
set system syslog file messages authorization info
set system processes dhcp-service traceoptions file dhcp_logfile
set system processes dhcp-service traceoptions file size 10m
set system processes dhcp-service traceoptions level all
set system processes dhcp-service traceoptions flag packet
set interfaces ge-0/0/5 unit 0 family inet address 192.168.202.3/31
set interfaces ge-0/0/6 unit 0 family inet address 192.168.201.3/31
set interfaces ge-0/0/8 unit 0 family inet address 198.18.1.6/31
set interfaces ge-0/0/9 unit 0 family inet address 198.18.1.2/31
set interfaces fxp0 unit 0 family inet dhcp vendor-id Juniper-vmx-VM6B1FF4ACE7
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-type stateful
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-ia-type ia-na
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-identifier duid-type duid-ll
set interfaces fxp0 unit 0 family inet6 dhcpv6-client vendor-id Juniper:vmx:VM6B1FF4ACE7
set interfaces lo0 unit 0 family inet address 198.18.0.2/32
set policy-options prefix-list LOCATION-PREFIXES 198.18.0.0/24
set policy-options prefix-list LOCATION-PREFIXES 198.18.1.0/24
set policy-options prefix-list LOCATION-PREFIXES 198.18.2.0/24
set policy-options prefix-list LOCATION-PREFIXES 198.18.3.0/24
set policy-options policy-statement ACCEPT-INTERNET term 10 from route-filter 0.0.0.0/0 exact
set policy-options policy-statement ACCEPT-INTERNET term 10 then accept
set policy-options policy-statement ACCEPT-INTERNET term 20 then accept
set policy-options policy-statement ACCEPT-INTERNET term 999 then reject
set policy-options policy-statement BGP-to-AS100 term 10 from protocol static
set policy-options policy-statement BGP-to-AS100 term 10 then accept
set policy-options policy-statement BGP-to-AS100 term 999 then reject
set policy-options policy-statement BGP-to-AS200 term 10 from protocol static
set policy-options policy-statement BGP-to-AS200 term 10 then accept
set policy-options policy-statement BGP-to-AS200 term 999 then reject
set policy-options policy-statement LOAD-BALANCE then load-balance per-flow
set policy-options policy-statement REMOVE-SELF-LOCATION term 10 from protocol bgp
set policy-options policy-statement REMOVE-SELF-LOCATION term 10 from prefix-list-filter LOCATION-PREFIXES orlonger
set policy-options policy-statement REMOVE-SELF-LOCATION term 10 then reject
set policy-options policy-statement SPINE-to-LEAF term 10_DEFAULT from route-filter 0.0.0.0/0 exact
set policy-options policy-statement SPINE-to-LEAF term 10_DEFAULT then next-hop self
set policy-options policy-statement SPINE-to-LEAF term 10_DEFAULT then accept
set policy-options policy-statement SPINE-to-LEAF term 20_LOOPBACK from route-filter 198.18.0.0/24 upto /32
set policy-options policy-statement SPINE-to-LEAF term 20_LOOPBACK then accept
set policy-options policy-statement SPINE-to-LEAF term 30_SERVERS from route-filter 198.18.2.0/24 upto /32
set policy-options policy-statement SPINE-to-LEAF term 30_SERVERS then accept
set policy-options policy-statement SPINE-to-LEAF term 999 then reject
set routing-options router-id 198.18.0.2
set routing-options autonomous-system 65001
set routing-options autonomous-system loops 2
set routing-options static route 198.18.0.0/24 discard
set routing-options static route 198.18.0.0/24 preference 255
set routing-options static route 198.18.1.0/24 discard
set routing-options static route 198.18.1.0/24 preference 255
set routing-options static route 198.18.2.0/24 discard
set routing-options static route 198.18.2.0/24 preference 255
set routing-options static route 198.18.3.0/24 discard
set routing-options static route 198.18.3.0/24 preference 255
set routing-options forwarding-table export LOAD-BALANCE
set protocols router-advertisement interface fxp0.0 managed-configuration
set protocols bgp group AS-100 type external
set protocols bgp group AS-100 import REMOVE-SELF-LOCATION
set protocols bgp group AS-100 import ACCEPT-INTERNET
set protocols bgp group AS-100 export BGP-to-AS100
set protocols bgp group AS-100 peer-as 100
set protocols bgp group AS-100 neighbor 192.168.201.2
set protocols bgp group PUBLIC-FABRIC type internal
set protocols bgp group PUBLIC-FABRIC family inet unicast
set protocols bgp group PUBLIC-FABRIC family evpn signaling
set protocols bgp group PUBLIC-FABRIC export SPINE-to-LEAF
set protocols bgp group PUBLIC-FABRIC cluster 198.18.0.2
set protocols bgp group PUBLIC-FABRIC multipath
set protocols bgp group PUBLIC-FABRIC neighbor 198.18.1.3
set protocols bgp group PUBLIC-FABRIC neighbor 198.18.1.7
set protocols bgp group OVERLAY type internal
set protocols bgp group OVERLAY family evpn signaling
set protocols bgp group OVERLAY cluster 198.18.0.2
set protocols bgp group OVERLAY multipath
set protocols bgp group OVERLAY neighbor 198.18.0.3
set protocols bgp group OVERLAY neighbor 198.18.0.4
set protocols bgp group AS-200 type external
set protocols bgp group AS-200 import REMOVE-SELF-LOCATION
set protocols bgp group AS-200 import ACCEPT-INTERNET
set protocols bgp group AS-200 export BGP-to-AS200
set protocols bgp group AS-200 peer-as 200
set protocols bgp group AS-200 neighbor 192.168.202.2
```

### LEAF1
```
root@LEAF1> show configuration | display set | no-more
set version 24.4R1.9
set system host-name LEAF1
set system root-authentication encrypted-password "$6$keTf7ffY$V9nL.v3r.wQAVEMOPBw9XBSAbEGStsRqxt/r8iByeFFUh0AClOn2Ey8ueHAlVw58BKVU6TaaL/v/bzZmo13BX1"
set system arp aging-timer 5
set system syslog file interactive-commands interactive-commands any
set system syslog file messages any notice
set system syslog file messages authorization info
set system processes dhcp-service traceoptions file dhcp_logfile
set system processes dhcp-service traceoptions file size 10m
set system processes dhcp-service traceoptions level all
set system processes dhcp-service traceoptions flag packet
set chassis aggregated-devices ethernet device-count 5
set interfaces ge-0/0/1 gigether-options 802.3ad ae0
set interfaces ge-0/0/8 unit 0 family inet address 198.18.1.3/31
set interfaces ge-0/0/9 unit 0 family inet address 198.18.1.1/31
set interfaces ae0 flexible-vlan-tagging
set interfaces ae0 native-vlan-id 1001
set interfaces ae0 encapsulation flexible-ethernet-services
set interfaces ae0 esi 00:01:00:00:00:00:00:00:00:01
set interfaces ae0 esi all-active
set interfaces ae0 aggregated-ether-options lacp active
set interfaces ae0 aggregated-ether-options lacp periodic fast
set interfaces ae0 aggregated-ether-options lacp system-id 00:00:00:00:00:01
set interfaces ae0 unit 1001 encapsulation vlan-bridge
set interfaces ae0 unit 1001 vlan-id 1001
set interfaces fxp0 unit 0 family inet dhcp vendor-id Juniper-ex9214-VM6B1FF7F189
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-type stateful
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-ia-type ia-na
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-identifier duid-type duid-ll
set interfaces fxp0 unit 0 family inet6 dhcpv6-client vendor-id Juniper:ex9214:VM6B1FF7F189
set interfaces irb unit 1001 family inet address 198.18.2.1/29 virtual-gateway-address 198.18.2.3
set interfaces irb unit 1001 virtual-gateway-v4-mac aa:aa:aa:aa:aa:aa
set interfaces lo0 unit 0 family inet address 198.18.0.3/32
set multi-chassis mc-lag consistency-check
set policy-options policy-statement EXPORT-UNDERLAY term 10_DIRECT from protocol direct
set policy-options policy-statement EXPORT-UNDERLAY term 10_DIRECT then accept
set policy-options policy-statement IMPORT-UNDERLAY term 10_DEFAULT from route-filter 0.0.0.0/0 exact
set policy-options policy-statement IMPORT-UNDERLAY term 10_DEFAULT then accept
set policy-options policy-statement IMPORT-UNDERLAY term 20_POD from route-filter 198.18.0.0/22 upto /32
set policy-options policy-statement IMPORT-UNDERLAY term 20_POD then accept
set policy-options policy-statement IMPORT-UNDERLAY term 999 then reject
set policy-options policy-statement LOAD-BALANCE then load-balance per-flow
set routing-options router-id 198.18.0.3
set routing-options autonomous-system 65001
set routing-options forwarding-table export LOAD-BALANCE
set protocols router-advertisement interface fxp0.0 managed-configuration
set protocols bgp group UNDERLAY type internal
set protocols bgp group UNDERLAY import IMPORT-UNDERLAY
set protocols bgp group UNDERLAY family inet unicast
set protocols bgp group UNDERLAY export EXPORT-UNDERLAY
set protocols bgp group UNDERLAY multipath
set protocols bgp group UNDERLAY neighbor 198.18.1.0
set protocols bgp group UNDERLAY neighbor 198.18.1.2
set protocols bgp group OVERLAY type internal
set protocols bgp group OVERLAY local-address 198.18.0.3
set protocols bgp group OVERLAY family evpn signaling
set protocols bgp group OVERLAY multipath
set protocols bgp group OVERLAY neighbor 198.18.0.1
set protocols bgp group OVERLAY neighbor 198.18.0.2
set protocols evpn encapsulation vxlan
set protocols evpn multicast-mode ingress-replication
set protocols evpn extended-vni-list all
set protocols lldp interface all
set protocols lldp-med interface all
set switch-options vtep-source-interface lo0.0
set switch-options route-distinguisher 198.18.0.3:65001
set switch-options vrf-target target:65001:65001
set vlans VLAN1001 vlan-id 1001
set vlans VLAN1001 interface ae0.1001
set vlans VLAN1001 l3-interface irb.1001
set vlans VLAN1001 vxlan vni 5001
set vlans VLAN1001 vxlan ingress-node-replication
```

### LEAF2
```
root@LEAF2> show configuration | display set | no-more
set version 24.4R1.9
set system host-name LEAF2
set system root-authentication encrypted-password "$6$4XYAIdbB$FVp6gGC3n9d.Dl0cZHfpzzuPqzOYfVlZ5C27zEqsZmLQtMDw1W2EHxMe9sP3sVcjVrEdgeP8J80qKOEKaSYDH1"
set system arp aging-timer 5
set system syslog file interactive-commands interactive-commands any
set system syslog file messages any notice
set system syslog file messages authorization info
set system processes dhcp-service traceoptions file dhcp_logfile
set system processes dhcp-service traceoptions file size 10m
set system processes dhcp-service traceoptions level all
set system processes dhcp-service traceoptions flag packet
set chassis aggregated-devices ethernet device-count 5
set interfaces ge-0/0/1 gigether-options 802.3ad ae0
set interfaces ge-0/0/8 unit 0 family inet address 198.18.1.7/31
set interfaces ge-0/0/9 unit 0 family inet address 198.18.1.5/31
set interfaces ae0 flexible-vlan-tagging
set interfaces ae0 native-vlan-id 1001
set interfaces ae0 encapsulation flexible-ethernet-services
set interfaces ae0 esi 00:01:00:00:00:00:00:00:00:01
set interfaces ae0 esi all-active
set interfaces ae0 aggregated-ether-options lacp active
set interfaces ae0 aggregated-ether-options lacp periodic fast
set interfaces ae0 aggregated-ether-options lacp system-id 00:00:00:00:00:01
set interfaces ae0 unit 1001 encapsulation vlan-bridge
set interfaces ae0 unit 1001 vlan-id 1001
set interfaces fxp0 unit 0 family inet dhcp vendor-id Juniper-ex9214-VM6B0C900A11
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-type stateful
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-ia-type ia-na
set interfaces fxp0 unit 0 family inet6 dhcpv6-client client-identifier duid-type duid-ll
set interfaces fxp0 unit 0 family inet6 dhcpv6-client vendor-id Juniper:ex9214:VM6B0C900A11
set interfaces irb unit 1001 family inet address 198.18.2.2/29 virtual-gateway-address 198.18.2.3
set interfaces irb unit 1001 virtual-gateway-v4-mac aa:aa:aa:aa:aa:aa
set interfaces lo0 unit 0 family inet address 198.18.0.4/32
set multi-chassis mc-lag consistency-check
set policy-options policy-statement EXPORT-UNDERLAY term 10_DIRECT from protocol direct
set policy-options policy-statement EXPORT-UNDERLAY term 10_DIRECT then accept
set policy-options policy-statement IMPORT-UNDERLAY term 10_DEFAULT from route-filter 0.0.0.0/0 exact
set policy-options policy-statement IMPORT-UNDERLAY term 10_DEFAULT then accept
set policy-options policy-statement IMPORT-UNDERLAY term 20_POD from route-filter 198.18.0.0/22 upto /32
set policy-options policy-statement IMPORT-UNDERLAY term 20_POD then accept
set policy-options policy-statement IMPORT-UNDERLAY term 999 then reject
set policy-options policy-statement LOAD-BALANCE then load-balance per-flow
set routing-options router-id 198.18.0.4
set routing-options autonomous-system 65001
set routing-options forwarding-table export LOAD-BALANCE
set protocols router-advertisement interface fxp0.0 managed-configuration
set protocols bgp group UNDERLAY type internal
set protocols bgp group UNDERLAY import IMPORT-UNDERLAY
set protocols bgp group UNDERLAY family inet unicast
set protocols bgp group UNDERLAY export EXPORT-UNDERLAY
set protocols bgp group UNDERLAY multipath
set protocols bgp group UNDERLAY neighbor 198.18.1.4
set protocols bgp group UNDERLAY neighbor 198.18.1.6
set protocols bgp group OVERLAY type internal
set protocols bgp group OVERLAY local-address 198.18.0.4
set protocols bgp group OVERLAY family evpn signaling
set protocols bgp group OVERLAY multipath
set protocols bgp group OVERLAY neighbor 198.18.0.1
set protocols bgp group OVERLAY neighbor 198.18.0.2
set protocols evpn encapsulation vxlan
set protocols evpn multicast-mode ingress-replication
set protocols evpn extended-vni-list all
set protocols lldp interface all
set protocols lldp-med interface all
set switch-options vtep-source-interface lo0.0
set switch-options route-distinguisher 198.18.0.4:65001
set switch-options vrf-target target:65001:65001
set vlans VLAN1001 vlan-id 1001
set vlans VLAN1001 interface ae0.1001
set vlans VLAN1001 l3-interface irb.1001
set vlans VLAN1001 vxlan vni 5001
set vlans VLAN1001 vxlan ingress-node-replication
```

### LINUX
- **QEMU NIC = e1000**
```
gandalf@ubuntu24:~$ sudo cat /etc/netplan/20_bond0.yaml
network:
  version: 2
  ethernets:
    ens3:
      dhcp4: false
    ens4:
      dhcp4: false
  bonds:
    bond0:
      interfaces:
        - ens3
        - ens4
      dhcp4: false
      addresses:
        - 198.18.2.4/29
      routes:
        - to: default
          via: 198.18.2.3
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
      parameters:
        mode: 802.3ad
        lacp-rate: fast
        mii-monitor-interval: 100
        transmit-hash-policy: layer3+4
```
