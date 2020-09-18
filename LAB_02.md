* Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called active directory are combined on one platform.

* The Local Server Manager is probably the easiest way to begin the configuration changes
* > Making configuration changes: 
* >> The Gateway Address will be the same one as your LAN IP address from your other machines that you want to have on the same DNS.
* >> The DNS will also be the same as above.

* After installation, configure the server to be the primary domain controller for the domain.

* A DSRM password is used to recover the directory in case of error. Basically like a backup password in case anything goes wrong. 

* Valid top level domains are domains like .com, .gov, .edu, .net.

* Need to create DNS record of the servers so that you can resolve the domain name by its name and not just the server's IP address.

* **Shared accounts like "Administrator" defeat the principle of accountability, and should be avoided after installation and configuration at all cost!**

* Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server. 