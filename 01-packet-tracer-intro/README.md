# 01 · Packet Tracer intro: building my first network

**Date:** 2026-12-02
**Roadmap topics:** Networking Knowledge, Computer Hardware Components, Network Topologies, Router / Switch
**Followed along with:** [Jeremy's IT Lab Day 1 Lab: Packet Tracer Introduction](https://www.youtube.com/watch?v=a1Im6GYaSno)

## What this lab was for

So the point of this first lab was to get used to Cisco Packet Tracer and build a small network from scratch. It's two company branches, one in New York and one in Tokyo, connected over "the Internet", with an attacker laptop sitting on the Internet side. It's pretty much the setup that the rest of the course builds on, so I know what the devices are and how they connect before configuring anything.

## What I built

![My topology](topology.webp)

| Device | How many | What it does in the network |
|--------|----------|------------------------------|
| Cisco 2911 router | 3 | R1 (New York), R2 (Tokyo) and one acting as "The Internet" |
| Cisco 2960 switch | 2 | SW1 connects the New York PCs, SW2 connects the Tokyo servers |
| Cisco ASA 5505 firewall | 2 | FW1 and FW2 sit between each branch and the Internet |
| PC | 2 | PC1 and PC2 in New York |
| Server | 2 | SRV1 and SRV2 in Tokyo |
| Laptop | 1 | ATTACKER, plugged into the Internet router |

I connected everything with Packet Tracer's "Automatically Choose Connection Type" option.

Lab file: [day01-lab.pkt](day01-lab.pkt) (open it in Cisco Packet Tracer)

## What I noticed

- The **green triangles** are links that are up, like the PCs and servers to their switches.
- The **orange dots** are switch ports that are still starting up (spanning tree is checking for loops before it lets traffic through).
- The **red triangles** are links that are down. Router interfaces are shut down by default until you turn them on, so that's normal for now.
- The **solid lines** are straight-through cables and the **dashed lines** are crossover cables. Packet Tracer picked them automatically depending on what devices I connected.

## What went wrong and how I fixed it

Nothing really went wrong. Everything was smooth.

## What I learned

- What routers, switches and firewalls each do and where they go in a network.
- How to add devices in Packet Tracer, name them, label areas and connect them.
- What the link lights mean, and that router ports are off until you enable them.
- The difference between straight-through and crossover cables.
