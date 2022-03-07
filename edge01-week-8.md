## Assesment configuration
```
set firewall name DMZ-TO-LAN default-action 'drop'
set firewall name DMZ-TO-LAN enable-default-log
set firewall name DMZ-TO-LAN rule 10 action 'accept'
set firewall name DMZ-TO-LAN rule 10 state established 'enable'
set firewall name DMZ-TO-LAN rule 20 action 'accept'
set firewall name DMZ-TO-LAN rule 20 description 'udp/1514 allows to log01'
set firewall name DMZ-TO-LAN rule 20 destination address '172.16.200.10'
set firewall name DMZ-TO-LAN rule 20 destination port '1514'
set firewall name DMZ-TO-LAN rule 20 protocol 'udp'
set firewall name DMZ-TO-LAN rule 30 action 'accept'
set firewall name DMZ-TO-LAN rule 30 protocol 'icmp'
set firewall name DMZ-TO-WAN default-action 'drop'
set firewall name DMZ-TO-WAN enable-default-log
set firewall name DMZ-TO-WAN rule 10 action 'accept'
set firewall name DMZ-TO-WAN rule 10 state established 'enable'
set firewall name DMZ-TO-WAN rule 20 action 'accept'
set firewall name DMZ-TO-WAN rule 20 description 'DMZ to WAN udp/123'
set firewall name DMZ-TO-WAN rule 20 destination port '123'
set firewall name DMZ-TO-WAN rule 20 protocol 'udp'
set firewall name DMZ-TO-WAN rule 30 action 'accept'
set firewall name DMZ-TO-WAN rule 30 description 'nginx can ping WAN'
set firewall name DMZ-TO-WAN rule 30 protocol 'icmp'
set firewall name DMZ-TO-WAN rule 30 source address '172.16.50.5'
set firewall name LAN-TO-DMZ default-action 'drop'
set firewall name LAN-TO-DMZ enable-default-log
set firewall name LAN-TO-DMZ rule 10 action 'accept'
set firewall name LAN-TO-DMZ rule 10 state established 'enable'
set firewall name LAN-TO-DMZ rule 20 action 'accept'
set firewall name LAN-TO-DMZ rule 20 description 'tcp/80 to nginx'
set firewall name LAN-TO-DMZ rule 20 destination address '172.16.50.5'
set firewall name LAN-TO-DMZ rule 20 destination port '80'
set firewall name LAN-TO-DMZ rule 20 protocol 'tcp'
set firewall name LAN-TO-DMZ rule 30 action 'accept'
set firewall name LAN-TO-DMZ rule 30 description 'tcp/22'
set firewall name LAN-TO-DMZ rule 30 destination port '22'
set firewall name LAN-TO-DMZ rule 30 protocol 'tcp'
set firewall name LAN-TO-WAN default-action 'drop'
set firewall name LAN-TO-WAN enable-default-log
set firewall name LAN-TO-WAN rule 1 action 'accept'
set firewall name WAN-TO-DMZ default-action 'drop'
set firewall name WAN-TO-DMZ enable-default-log
set firewall name WAN-TO-DMZ rule 10 action 'accept'
set firewall name WAN-TO-DMZ rule 10 state established 'enable'
set firewall name WAN-TO-DMZ rule 20 action 'accept'
set firewall name WAN-TO-DMZ rule 20 description 'WAN to nginx tcp/80'
set firewall name WAN-TO-DMZ rule 20 destination address '172.16.50.5'
set firewall name WAN-TO-DMZ rule 20 destination port '80'
set firewall name WAN-TO-DMZ rule 20 protocol 'tcp'
set firewall name WAN-TO-DMZ rule 30 action 'accept'
set firewall name WAN-TO-DMZ rule 30 description 'WAN to jump tcp/22'
set firewall name WAN-TO-DMZ rule 30 destination address '172.16.50.4'
set firewall name WAN-TO-DMZ rule 30 destination port '22'
set firewall name WAN-TO-DMZ rule 30 protocol 'tcp'
set firewall name WAN-TO-LAN default-action 'drop'
set firewall name WAN-TO-LAN enable-default-log
set firewall name WAN-TO-LAN rule 10 action 'accept'
set firewall name WAN-TO-LAN rule 10 state established 'enable'
set interfaces ethernet eth0 address '10.0.17.116/24'
set interfaces ethernet eth0 description 'SEC350WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'Nate-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'Nate-LAN'
set nat destination rule 10 description 'HTTP->NGINX'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.5'
set nat destination rule 10 translation port '80'
set nat source rule 10 description 'NAT FOM DMZ to LAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 15 description 'NAT FROM DMZ to LAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '172.16.150.0/24'
set nat source rule 15 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM MGMT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.200.0/28'
set nat source rule 20 translation address 'masquerade'
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set service ssh listen-address '172.16.150.2'
set service ssh loglevel 'verbose'
set system host-name 'edge01-nate'
set system name-server '10.0.17.2'
set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'
set zone-policy zone DMZ from LAN firewall name 'LAN-TO-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-TO-DMZ'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN from DMZ firewall name 'DMZ-TO-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-TO-LAN'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-TO-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-TO-WAN'
set zone-policy zone WAN interface 'eth0'
```

## Entire config
```
firewall {
    name DMZ-TO-LAN {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            state {
                established enable
            }
        }
        rule 20 {
            action accept
            description "udp/1514 allows to log01"
            destination {
                address 172.16.200.10
                port 1514
            }
            protocol udp
        }
        rule 30 {
            action accept
            protocol icmp
        }
    }
    name DMZ-TO-WAN {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            state {
                established enable
            }
        }
        rule 20 {
            action accept
            description "DMZ to WAN udp/123"
            destination {
                port 123
            }
            protocol udp
        }
        rule 30 {
            action accept
            description "nginx can ping WAN"
            protocol icmp
            source {
                address 172.16.50.5
            }
        }
    }
    name LAN-TO-DMZ {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            state {
                established enable
            }
        }
        rule 20 {
            action accept
            description "tcp/80 to nginx"
            destination {
                address 172.16.50.5
                port 80
            }
            protocol tcp
        }
        rule 30 {
            action accept
            description tcp/22
            destination {
                port 22
            }
            protocol tcp
        }
    }
    name LAN-TO-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
        }
    }
    name WAN-TO-DMZ {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            state {
                established enable
            }
        }
        rule 20 {
            action accept
            description "WAN to nginx tcp/80"
            destination {
                address 172.16.50.5
                port 80
            }
            protocol tcp
        }
        rule 30 {
            action accept
            description "WAN to jump tcp/22"
            destination {
                address 172.16.50.4
                port 22
            }
            protocol tcp
        }
    }
    name WAN-TO-LAN {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            state {
                established enable
            }
        }
    }
}
interfaces {
    ethernet eth0 {
        address 10.0.17.116/24
        description SEC350WAN
        hw-id 00:50:56:b3:e9:de
    }
    ethernet eth1 {
        address 172.16.50.2/29
        description Nate-DMZ
        hw-id 00:50:56:b3:f1:e4
    }
    ethernet eth2 {
        address 172.16.150.2/24
        description Nate-LAN
        hw-id 00:50:56:b3:bf:c2
    }
    loopback lo {
    }
}
nat {
    destination {
        rule 10 {
            description HTTP->NGINX
            destination {
                port 80
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 172.16.50.5
                port 80
            }
        }
    }
    source {
        rule 10 {
            description "NAT FOM DMZ to LAN"
            outbound-interface eth0
            source {
                address 172.16.50.0/29
            }
            translation {
                address masquerade
            }
        }
        rule 15 {
            description "NAT FROM DMZ to LAN"
            outbound-interface eth0
            source {
                address 172.16.150.0/24
            }
            translation {
                address masquerade
            }
        }
        rule 20 {
            description "NAT FROM MGMT to WAN"
            outbound-interface eth0
            source {
                address 172.16.200.0/28
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    rip {
        interface eth2 {
        }
        network 172.16.50.0/29
    }
    static {
        route 0.0.0.0/0 {
            next-hop 10.0.17.2 {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from 172.16.50.0/29
            allow-from 172.16.150.0/24
            allow-from 172.16.200.0/28
            listen-address 172.16.50.2
            listen-address 172.16.150.2
            listen-address 172.16.200.2
            system
        }
    }
    ssh {
        listen-address 172.16.150.2
        loglevel verbose
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
    }
    host-name edge01-nate
    login {
        user vyos {
            authentication {
                encrypted-password $6$tiw4/.ujnAWBBsCS$0oHIhn468AH4SHOwIq8A1ad9iZOdqymVcjVvCQsFccRBeBgunWYpwSWmhhsG94mDbBEJTOgf7eP4SdYYDwfSp0
            }
        }
    }
    name-server 10.0.17.2
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
    }
}
zone-policy {
    zone DMZ {
        from LAN {
            firewall {
                name LAN-TO-DMZ
            }
        }
        from WAN {
            firewall {
                name WAN-TO-DMZ
            }
        }
        interface eth1
    }
    zone LAN {
        from DMZ {
            firewall {
                name DMZ-TO-LAN
            }
        }
        from WAN {
            firewall {
                name WAN-TO-LAN
            }
        }
        interface eth2
    }
    zone WAN {
        from DMZ {
            firewall {
                name DMZ-TO-WAN
            }
        }
        from LAN {
            firewall {
                name LAN-TO-WAN
            }
        }
        interface eth0
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@2:broadcast-relay@1:cluster@1:config-management@1:conntrack@3:conntrack-sync@2:dhcp-relay@2:dhcp-server@6:dhcpv6-server@1:dns-forwarding@3:firewall@7:flow-accounting@1:https@3:interfaces@25:ipoe-server@1:ipsec@8:isis@1:l2tp@4:lldp@1:mdns@1:nat@5:nat66@1:ntp@1:openconnect@1:ospf@1:policy@2:pppoe-server@5:pptp@2:qos@1:quagga@9:rpki@1:salt@1:snmp@2:ssh@2:sstp@4:system@22:vrf@3:vrrp@3:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2"
// Release version: 1.4-rolling-202202030910
```