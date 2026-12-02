# 02 · Connecting devices with the right cables

**Date:** 2026-12-02
**Roadmap topics:** Networking Knowledge, Connection Types and their function, Network Topologies
**Followed along with:** [Jeremy's IT Lab Day 2 Lab: Connecting Devices](https://www.youtube.com/watch?v=K6Qt23sY68Y)

## What this lab was for

This one was all about picking the right cable for each connection. There were 4 routers, 8 switches, 3 PCs and a server, and every link had a label with the distance. The catch was to pretend Auto MDI-X is turned off, so the devices can't fix a wrong cable for you. That means you actually have to know when to use straight-through, crossover or fiber.

## What I built

Lab file: [day02-lab.pkt](day02-lab.pkt) (open it in Cisco Packet Tracer)

| Link | Distance | Cable I used | Why |
|------|----------|--------------|-----|
| R1–R3 | 3 km | Fiber (single-mode) | Way past copper's 100 m limit, and single-mode goes the longest distances |
| R3–R4 | 250 m | Fiber (multimode) | Too far for copper, but short enough for multimode |
| R1–R2 | 50 m | Copper crossover | Router to router is a "same type" connection |
| Router to switch (R2–SW1, R2–SW2, R4–SW5, R4–SW6) | short | Copper straight-through | Different types of device |
| Switch to switch (SW1–SW2, SW1–SW3, SW2–SW4, SW5–SW6, SW5–SW7, SW6–SW8) | short | Copper crossover | Same type of device |
| Switch to PC or server (SW3–PC1, SW4–PC2, SW7–PC3, SW8–SRV1) | short | Copper straight-through | Different types of device |

## What I noticed

- Copper Ethernet only goes about **100 m**, so anything longer has to be fiber.
- **Straight-through** is for different kinds of devices (router to switch, switch to PC). **Crossover** is for the same kind (router to router, switch to switch). PCs and routers count as the same group, switches are the other.
- In Packet Tracer the **solid black lines** are straight-through, **dashed lines** are crossover and the **red lines** are fiber.
- The router links show red triangles because router ports are off until you turn them on, same as the first lab.

## What went wrong and how I fixed it

Nothing really went wrong. Everything was smooth.

## What I learned

- How to choose between straight-through, crossover and fiber, and why Auto MDI-X normally hides this.
- Copper's 100 m limit, and when to use single-mode vs multimode fiber.
- How to add the right interface modules to empty routers and switches in Packet Tracer so the cables fit.
