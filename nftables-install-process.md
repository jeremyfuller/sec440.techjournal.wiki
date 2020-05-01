# Install Process
Once you have a system that meets the requirements to properly use nftables the commands to install the packages are:
* _install command_ nftables

* _install _command_ iptables-nftables-compat (some versions of linux this wont work, for example the centos vshpere vms)

* systemctl enable nftables.service

##  If you want to save your iptables rules you cant use the following commands, but again this is dependant ont he translate package working
iptables-save > fwrules.txt
cat fwrules.txt
iptables-restore-translate -f fwrules.txt
iptables-restore-translate -f fwrules.txt > ruleset.nft
