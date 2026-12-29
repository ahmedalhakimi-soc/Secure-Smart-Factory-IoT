# Secure Smart Industrial Factory Using IoT

**Ahmed Alhakimi** | Cybersecurity Student | Al-Saeeda University
<br>Cisco Packet Tracer 9.0.1

[العربية](README.md) · [Technical design (Arabic)](docs/NETWORK_DESIGN.md)

![Full smart factory topology](assets/images/factory-topology.webp)

## Overview

A simulated smart factory with five zones. Sensors detect heat, motion, fire and gas, and a central server switches on the right devices automatically. IoT devices run in isolated networks, while a firewall and access lists control traffic between networks.

| Item | Count |
|---|---:|
| Zones | 5 |
| IoT devices registered on the server | 32 |
| Automation rules | 25+ |
| Zone VLANs | 15 |
| Routers | 5 |
| Switches | 7 |
| Wireless access points | 5 |
| Cisco ASA firewall | 1 |

## Factory zones

![The five factory zones and their devices](assets/images/factory-zones.webp)

| Zone | Smart functions |
|---|---|
| Administration | Temperature-based air conditioning, fire detection and a camera |
| Production | Motion-activated conveyor and lighting, line cooling |
| Warehouse | RFID door access, a loading gate that opens for trucks, ventilation and lighting |
| Safety | Siren, sprinkler, gas ventilation, camera and emergency exit |
| Energy | Solar panels, wind turbine, battery and meter, plus night lighting for the yard |

## Network architecture

![Network architecture](assets/images/architecture.png)

Each zone has its own router, switch and three separate networks: users, IoT and Wi-Fi. The servers sit in a DMZ behind the firewall:

- **SRV-IOT:** device registration, monitoring and automation rules.
- **SRV-NET:** DHCP, DNS, Syslog, RADIUS, NTP and web services.

## Automation

![Fire response sequence](assets/images/automation.png)

| Event | Response |
|---|---|
| Fire | Siren, sprinkler and office camera turn on, and the emergency exit unlocks |
| Gas leak | Siren and ventilation blower turn on |
| Motion on the production line | Conveyor and lighting turn on |
| Truck arrival | Loading gate opens, then closes |
| High temperature | Air conditioning and fans turn on |
| Authorized RFID card | Warehouse door unlocks |
| Nightfall | Yard lighting turns on |

## Security

![Access policy](assets/images/access.png)

- **Isolation:** IoT devices reach only their server, DHCP and DNS. Wi-Fi clients cannot reach internal networks.
- **Firewall:** the Cisco ASA blocks connections started from the internet and applies NAT to outbound traffic.
- **Management:** SSH is limited to the administrator's PC, with RADIUS authentication on the routers.
- **Internal protection:** Port Security and BPDU Guard on the switches, OSPF authentication, and WPA2 for Wi-Fi.
- **Logging:** routers and switches send their logs to a central Syslog server.

## Getting started

1. Open `Smart-Factory-Complete.pkt` in Cisco Packet Tracer 9.0.1 and wait for the network to settle.
2. Alt+click `Fire-Test` to simulate a fire, or `Heat-Test` to raise the temperature. Click again to stop.
3. Alt+click `Line Motion` to start the production line.
4. Drag `Card-1001` onto `Door Reader` to unlock the warehouse door.

> Do not use the **Power Cycle Devices** button. It shuts the firewall ports and disconnects the devices from the server.

---

Academic simulation project.
