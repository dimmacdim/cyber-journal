# 03 · Seeing the OSI model in action

**Date:** 2026-12-02
**Roadmap topics:** Networking Knowledge, Understand the OSI Model, DHCP, Common Ports and their Uses
**Followed along with:** [Jeremy's IT Lab Day 3 Lab: OSI Model](https://www.youtube.com/watch?v=7nmYoL0t2tU)

## What this lab was for

This lab was about actually seeing the OSI layers instead of just memorising them. I used Packet Tracer's simulation mode to watch traffic move through a small network and check which layers each packet uses. Then I released and renewed PC1's IP address so it would send DHCP traffic, which is a Layer 7 protocol, and followed it step by step.

## The network

![Topology](topology.webp)

- **192.168.1.0/24:** SRV1 (.100), SW1, SW2, PC1 and R1's G0/0 (.1)
- **10.0.0.0/24:** the link between R1 (.1) and R2 (.2)
- Switches are 2960s and routers are 2911s

Lab file: [day03-lab.pkt](day03-lab.pkt) (open it in Cisco Packet Tracer)

## What I did

1. Switched to simulation mode and watched the traffic going through the network
2. On PC1, ran `ipconfig /release` and then `ipconfig /renew` to make it ask for a new IP address
3. Clicked into the packets to see what each OSI layer was doing

![Simulation of the DHCP Discover](simulation-dhcp.webp)

## What the DHCP Discover packet looked like

PC1 has no IP address yet, so it shouts out to the whole network asking for one:

| Layer | What was in it |
|-------|----------------|
| Layer 7 (Application) | DHCP. Server 0.0.0.0, client 0.0.0.0, because PC1 doesn't know anything yet |
| Layer 4 (Transport) | UDP, source port 68, destination port 67 |
| Layer 3 (Network) | Source IP 0.0.0.0, destination 255.255.255.255 (broadcast) |
| Layer 2 (Data Link) | Ethernet II, from PC1's MAC to FFFF.FFFF.FFFF (broadcast) |
| Layer 1 (Physical) | Sent out of PC1's port |

Layers 5 and 6 aren't shown separately in Packet Tracer.

## What went wrong and how I fixed it

I typed `ipconfig release` first and got "Invalid Command". The release and renew options need a slash: `ipconfig /release` and `ipconfig /renew`. After that it worked fine.

## What I learned

- How to use simulation mode to step through packets and open each one by OSI layer.
- DHCP uses UDP ports 67 (server) and 68 (client).
- A device with no IP uses 0.0.0.0 as its source and broadcasts to 255.255.255.255 and FFFF.FFFF.FFFF, so every device on the LAN hears it.
- How to release and renew an IP address from the command line.
