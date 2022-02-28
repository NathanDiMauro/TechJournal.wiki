```
firewall {
    name DMZ-to-LAN {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            description "Allow UDP 1514 to go between DMZ to LAN"
            destination {
                address 172.16.200.10
                port 1514
            }
            protocol udp
        }
        rule 11 {
            action accept
            state {
                established enable
            }
        }
    }
    name DMZ-to-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            destination {
                port 123
            }
            protocol udp
            source {
                address 172.16.50.3
            }
        }
        rule 20 {
            action accept
            description "Allow jump to go to internet"
            source {
                address 172.16.50.4
            }
        }
    }
    name LAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            description "Allow wks01 to be able to browse to web 01"
            destination {
                address 172.16.50.3
                port 80
            }
            protocol tcp
        }
        rule 20 {
            action accept
            destination {
                port 22
            }
            protocol tcp
            source {
                address 172.16.200.11
            }
        }
        rule 30 {
            action accept
            description "Allow mgmt01 to naviagte to jump nginx"
            destination {
                port 80
            }
            protocol tcp
            source {
                address 172.16.200.11
            }
        }
    }
    name LAN-to-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
        }
    }
    name WAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
        }
        rule 10 {
            action accept
            description "Allow WAN access to web01 HTTP"
            destination {
                address 172.16.50.3
                port 80
            }
            protocol tcp
        }
        rule 20 {
            action accept
            destination {
                port 22
            }
            protocol tcp
            source {
                port 22
            }
        }
    }
    name WAN-to-LAN {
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
        description SEC350-WAN
        hw-id 00:50:56:b3:12:10
    }
    ethernet eth1 {
        address 172.16.50.2/24
        description Nate-DMZ
        hw-id 00:50:56:b3:44:76
    }
    ethernet eth2 {
        address 172.16.150.2/24
        description Nate-LAN
        hw-id 00:50:56:b3:83:a0
    }
    loopback lo {
    }
}
nat {
    destination {
        rule 10 {
            description HTTP->WEB01
            destination {
                port 80
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 172.16.50.3
                port 80
            }
        }
        rule 20 {
            destination {
                port 22
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 172.16.50.4
                port 22
            }
        }
    }
    source {
        rule 10 {
            description "NAT from DMZ to LAN"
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
            listen-address 172.16.50.2
            listen-address 172.16.150.2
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
        device ttyS0 {
            speed 115200
        }
    }
    host-name fw1-nate
    login {
        user nat {
            full-name nate
        }
        user nate {
            authentication {
                encrypted-password $6$.Xq5K1Vpxh9BK69D$ux9eADU4P1.bSPRa35dbkJlBEl1hqRmCBihUGzC8FeBFHZvXOB0VvCQP.x7YBf.w694Amv8pngJjX0tHkjsbx1
                public-keys rw01 {
                    key AAAAB3NzaC1yc2EAAAADAQABAAABgQC7lCRok/8mf7OoX0XfS0dWnCTYZVtDY2iiD9T/L/hPJiAleGqToJQPl0uiug8t4RBEwQfrczJiHarKSdEzGQo8+J5o5FERDbmHfsQDw2YG98vEPzJFN3k3VP5ByjsDfw2et7ziUlrIVNfb3sh1ew3fK0yEI8ALxjL/DQfebHLfjKGl+V90JuaqGQhSX4IQyTQrlymknxwOacOtdo0VScerSkcDPxGKgYm5wJVqXkiqaFCBT8E9xlp97XkX1l9RCt5FZFOQfqIkAcr/zDMhog4RPhmygf+jzZ3bm+n32hy5+3wxNgP0eAtTXmphq4TMz8djBNXD5GKmWttjBTD9n1VNTueMbIKC1mBtxlp1Cw/O7SBCzar5P6Ts07US1ZulEHUu2eBjffILenDIOXG9t9I7cSKKDqJqIUT8g7QBJAvleCu3OkvPvSGjJEag49mVF/CtyunTMXRM2+H6wTcP+eKUt1wA3G8oMBN/hVfNmfOMEagb0+lY0PWz4rf9B69Ctf0=
                    type ssh-rsa
                }
            }
        }
        user vyos {
            authentication {
                encrypted-password $6$.Z9DKFEpUQGwk6p.$rr4M2XeqAAJ7UFtapJ8.1pFMNTh8OYJngcvZP2tjGZfMQl1PAv6bNvLPw1S1Acv1s5HdaxVLoPNKc/NTMCeG50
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
        host 172.16.200.10 {
            facility kern {
                level debug
            }
            format {
                octet-counted
            }
            port 1514
        }
    }
}
zone-policy {
    zone DMZ {
        from LAN {
            firewall {
                name LAN-to-DMZ
            }
        }
        from WAN {
            firewall {
                name WAN-to-DMZ
            }
        }
        interface eth1
    }
    zone LAN {
        from DMZ {
            firewall {
                name DMZ-to-LAN
            }
        }
        from WAN {
            firewall {
                name WAN-to-LAN
            }
        }
        interface eth2
    }
    zone WAN {
        from DMZ {
            firewall {
                name DMZ-to-WAN
            }
        }
        from LAN {
            firewall {
                name LAN-to-WAN
            }
        }
        interface eth0
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@2:broadcast-relay@1:cluster@1:config-management@1:conntrack@3:conntrack-sync@2:dhcp-relay@2:dhcp-server@6:dhcpv6-server@1:dns-forwarding@3:firewall@7:flow-accounting@1:https@3:interfaces@25:ipoe-server@1:ipsec@8:isis@1:l2tp@4:lldp@1:mdns@1:nat@5:nat66@1:ntp@1:openconnect@1:ospf@1:policy@2:pppoe-server@5:pptp@2:qos@1:quagga@9:rpki@1:salt@1:snmp@2:ssh@2:sstp@4:system@22:vrf@3:vrrp@3:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2"
// Release version: 1.4-rolling-202202030910
```