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

 for mine I choose inet which is a type which covers ipv4 and ipv6 and name of test
* nft add table inet test
* nft add set inet test clients{ type ipv4_addr \; flags tiemout\;}

This process is called making a set, in this case the set is called clients 

# Now lets add some addresses to the list that we will allow traffic later

* nft add element inet test clients { _ipyouwant_ _flagtime_ }
This will add the ip to a list, we can now add rules that specify what communication we want from the ip

Just like in vyos we need to set our default policy, this is also an opportunity to create our first chain

* nft add chain inet test input {type filter hook input priority 0 \; policy drop\;}

this acts as basically a top level rule saying the default action when packets are received on the system is to drop them

* nft add rule inet test input lif lo accept

"lo" is the local interface on the machine

* nft add rule inet filter input ct state established,related

this is basically an accept allow outbound rule




