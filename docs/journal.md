## Week 1
- Created GitHub repo and .gitignore
- Installed Tailscale, created account
- Read docs: Cowrie, OpenCanary, Tailscale
## Network plan
- Lab network: VMnet1 (Host-only), 192.168.217.0/24
- Internet adapter: VMnet8 (NAT), temporary, removed from honeypots later
- VM 1: 192.168.217.128
## Lab test
- VM 1 (core): 192.168.217.128
- VM 2 (cowrie): 192.168.217.129 (linked clone)
- Ping between the two VMs on VMnet1: OK
- Snapshots taken: week1-network-ok
