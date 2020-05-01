# Install Process
Once you have a system that meets the requirements to properly use nftables the commands to install the packages are:
* _install command_ nftables

* _install _command_ iptables-nftables-compat (some versions of linux this wont work, for example the centos vshpere vms)

* systemctl enable nftables.service

##  If you want to save your iptables rules you can use the following commands, but again this is dependent on the translate package working. 
Also technically iptables and nftables can coexist, but they share priority in an "either-or" relationship so if one of them has a port blocked, the port will be blocked on the whole system.


iptables-save > fwrules.txt

cat fwrules.txt

iptables-restore-translate -f fwrules.txt

iptables-restore-translate -f fwrules.txt > ruleset.nft
