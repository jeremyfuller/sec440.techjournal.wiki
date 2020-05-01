define external = eth0

define internal = eth1

flush ruleset

table firewall {

        set blacklist {
                type ipv4_addr
        }

        set tcp_open_ports {
                type inet_service

                elements = {
                        ssh
                }
        }

        chain incoming {
                type filter hook input priority 0
        ct state established,related accept
        ct state invalid drop
                ip saddr @blacklist drop
                iif { lo, $internal } accept
        tcp dport @tcp_open_ports accept
        udp dport @udp_open_ports accept

                reject
        }

        chain forwarding {
                type filter hook forward priority 0

                iif $external oif $internal ct state established,related accept
                iif $internal oif $external accept
        }

        chain outgoing {
                type filter hook output priority 0
        }
}