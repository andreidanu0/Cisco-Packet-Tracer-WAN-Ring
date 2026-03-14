WAN Ring Topology Project
This project simulates a WAN infrastructure connecting four regional offices using a ring topology for redundancy.

Technical Details
The network uses RIPv2 dynamic routing on all four routers to ensure automatic path updates. Each office has a local network with 192.168.x.0 addressing and wireless connectivity.

The project includes an HTTP Web Server in LAN 1 and a DNS Server that maps the IP address to the domain www.wanwith4lans.ro.

IP Addressing
LAN 1 : 192.168.10.0/24

LAN 2 : 192.168.20.0/24

LAN 3 : 192.168.30.0/24

LAN 4 : 192.168.40.0/24

WAN Links: 10.0.0.0/30 point to point connections

Instructions
Download the pkt file from this repository.
Open it with Cisco Packet Tracer.
Wait for the RIP protocol to converge.
Test connectivity by opening the Web Browser on a laptop and navigating to www.wanwith4lans.ro.
