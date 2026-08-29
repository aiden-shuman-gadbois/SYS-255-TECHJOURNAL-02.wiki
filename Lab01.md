This first lab, we started with configuring our proxmox virtual machines so that the Wan, and Lans are properly configured for pfsense firewall.  
  
The whole lab went very smooth except for my DNS issues. I tried adding multiple access lists with the correct ips, I tried checking all firewall rules and outoging network settings but none of them resolved the DNS issue for some reason. Resetting the pfsense worked for my intitial problem of using dns to connect to the Champ website but not when used in powershell. This is going to be worth investigating as I learn more in this class.

  
  
  
  




Deliverable 5: Consider this lab. What technical terms or steps were you unfamiliar with? Provide at least 3 examples.  
  
* I was very unfamiliar with working with PFsense in totality.

* I was unfamiliar with manually changing my ip address in a windows machine.

* I was very unfamiliar with configuring lan and wan interfaces  
  
* A default gateway is usually a router that lets internal network devices communicate with external networks.
  
  
Deliverable 7: 3 terms to expand on:  
  
* RFC1918  
This is the private ip address range that reserves certain IP ranges so they cant be routed on the public internet. (192.168.0.0)  
https://www.rfc-editor.org/info/rfc1918/
* DNSSEC  
This is the DNS Security Extension, it addes a chain of signature to DNS records so a resolver can verify that a response came from an authoritative source and it wasnt interfered with during its transport.  
https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/  
* DNS Resolver vs a DNS Forwarder   
The DNS Resolver within pfsense does full recursive resolution itself while the DNS Forwarder is simpler and just relays the queries to another DNS server (8.8.8.8) and returns what the server says  
https://docs.netgate.com/pfsense/en/latest/services/dns/index.html
  


