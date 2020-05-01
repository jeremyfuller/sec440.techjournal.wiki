# Create a Firewall rule set using nftables

### Step 1 Kill Firewalld

In order to make sure our rules are being followed we need to kill firewalld so that nftables will be the only kid on the block

* ps aux | grep firewalld
* kill _processID
* systemctl status firewalld

Then Disable the process

### Step 2 Create a table
"nft list rules" will show you all current rules being applied by the process, right now its empty so in order to populate it we need to first create a table

Tables act as containers which we can put rule sets into

These rules sets are called Chains which are containers for multiple rules

Much like in vyos the chains have a priority list to them, and they are read by the system from top to bottom, the systen also assigns a "**rule number**" to each, this number is necessary to know if you ever make a mistake and want to delete one!

**The syntax to create a table is **

nft add table _table_type_  _tablename_

 for mine I choose inet which is a type which covers ipv4 and ipv6 and name of firewall

* nft add table inet firewall

The next step is to create some sets, these act like arrays within the config which can store data like address or packet types, we are going to use this capability to allow a service like ssh through the firewall.

* nft add set inet firewall 
* nft list table inet firewall

# Now lets start filling out out config file

The first thing we are going to do is create a set for any black list ip's we want to be unable to connect

## An important note is any where you put {} you need to have "_backslash_;" before the closing bracket github isnt good at showing this unfortunately
* nft add set inet firewall blacklist { type ipv4_addr\; }

Now make the following set tcp_open_ports

* nft add set inet firewall tcp_open_ports { type inet_service\; }

Now lets populate this set with a service so that later we can call back to it to allow an ssh connection

* nft add element inet firewall tcp_open_ports { ssh }

## Ok now that we are done with sets lets move onto chains

Chains are just containers for rules usually you would want to categorize them

For us we are gonna need chains for incomming traffic, forwarded traffic and outgoing traffic

* nft add chain inet firewall incomming { type filter hook input priority 0\; }

 That just creates a chain now we are going to be adding rules to it

* nft add rule inet firewall incomming ct state established ,related accept
* nft add rule inet firewall incomming ct state invalid drop
* nft add rule inet firewall incomming ip saddr @blacklist drop
* nft add rule inet firewall incomming iif { lo, $internal\; } accept
* nft add rule inet firewall incomming tcp dport @tcp_open_ports accept
* nft add rule inet firewall incomming reject

The last line is so that if it doesn't meet any of the above requirements its an auto reject

Now make a chain for forwarded info
* nft add chain inet firewall forwarded { type filter hook input priority 0\; }
* nft add rule inet firewall forwarded iif $external oif $internal ct state established,related accept
* nft add rule inet firewall forwarded iif $internal oif $external accept

Now lastly for out going

* nft add chain inet firewall outgoing { type filter hook input priority 0\; }

All outgoing traffic is allowed so no need to add rules

# Last Step

now you will need to got to the conf file located at /etc/nftables.conf and add these lines to the top, i dont know the syntax for added them by cli.

define external = eth0

define internal = eth1

flush ruleset








