# IPv4 Addressing Lab (Cisco Packet Tracer)

## Overview

This lab connects three separate IPv4 networks (one each from Class A, B and C) using a single router. I built it in Cisco Packet Tracer while following Jeremy's IT Lab "IPv4 Addressing" video (Free CCNA course, Day 8).

## Objectives

- Build a network with 1 router, 3 switches and 3 PCs
- Assign an IPv4 address and subnet mask to each router interface
- Assign an IPv4 address, mask and default gateway to each PC
- Label the router interfaces with descriptions
- Verify the configuration using `show` commands and pings

## Devices Used

| Device | Model | Quantity |
|---|---|---|
| Router | Cisco 2911 | 1 |
| Switch | Cisco 2960 | 3 |
| PC | PC-PT | 3 |
| Cable | Copper straight-through | 6 |

The 2911 was chosen because it has three built-in Gigabit ports (Gi0/0, Gi0/1, Gi0/2). The 1941 only has two.

## Topology

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/aaecb8fe-c2ab-4549-bd3f-cde87e2c4cf2" />


## Addressing Table

| Network | Class | Router Port | Router IP | Switch | PC | PC IP | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|---|---|---|
| 10.0.0.0/8 | A | Gi0/0 | 10.255.255.254 | SW1 | PC1 | 10.0.0.1 | 255.0.0.0 | 10.255.255.254 |
| 172.16.0.0/16 | B | Gi0/1 | 172.16.255.254 | SW2 | PC2 | 172.16.0.1 | 255.255.0.0 | 172.16.255.254 |
| 192.168.0.0/24 | C | Gi0/2 | 192.168.0.254 | SW3 | PC3 | 192.168.0.1 | 255.255.255.0 | 192.168.0.254 |

## Configuration Steps

### Step 1: Build the topology

Placed the router, three switches and three PCs. Connected each router port to a different switch, and each PC to its switch, using copper straight-through cables. Worked in **Realtime** mode so the switch ports could finish starting up (orange to green).

### Step 2: Name the switches

I gave each switch a hostname so `show cdp neighbors` would show which switch is on which router port. Example for SW1:

```
enable
configure terminal
hostname SW1
```

I repeated this for SW2 and SW3, then renamed the display labels in each device's Config tab so the numbering matches: Gi0/0 with SW1 and PC1, Gi0/1 with SW2 and PC2, Gi0/2 with SW3 and PC3.

<img width="457" height="194" alt="image" src="https://github.com/user-attachments/assets/2b11ee7e-1f45-4937-812c-486c4367763b" />


### Step 3: Configure the router interfaces

```
enable
configure terminal
interface g0/0
ip address 10.255.255.254 255.0.0.0
no shutdown
exit
interface g0/1
ip address 172.16.255.254 255.255.0.0
no shutdown
exit
interface g0/2
ip address 192.168.0.254 255.255.255.0
no shutdown
end
```

`no shutdown` turns the port on. Once a cable is connected, the router prints `changed state to up`.

<img width="442" height="221" alt="image" src="https://github.com/user-attachments/assets/cd7b509a-0569-4751-8273-a9835707423c" />



### Step 4: Add interface descriptions

```
configure terminal
interface g0/0
description ##to SW1
interface g0/1
description ##to SW2
interface g0/2
description ##to SW3
end
```

Descriptions are text labels for people and do not change how the router behaves. The `show interfaces description` command was not supported in my Packet Tracer version, so I confirmed the labels with `show running-config`.

<img width="458" height="245" alt="image" src="https://github.com/user-attachments/assets/4c5a3549-36f3-4344-a051-85a342f952c3" />


### Step 5: Configure the PCs

On each PC: **Desktop > IP Configuration > Static**, then enter the values from the addressing table.

<img width="469" height="503" alt="image" src="https://github.com/user-attachments/assets/948be31d-bd1f-4f8d-8e55-204f98e3612d" />


<img width="469" height="499" alt="image" src="https://github.com/user-attachments/assets/e42d7a0f-fae8-40f2-920c-102d82b2ae26" />


<img width="479" height="500" alt="image" src="https://github.com/user-attachments/assets/7aa6580f-f668-4616-9386-185aac863acd" />


## Verification

### Interface status

```
show ip interface brief
```

All three router interfaces show `up / up` with the correct IP addresses. Vlan1 shows `administratively down`, which is normal because it is not used in this lab.

<img width="452" height="80" alt="image" src="https://github.com/user-attachments/assets/98037a58-2b59-456e-9965-73f9764167ea" />


### Connectivity test

From PC1, open **Desktop > Command Prompt** and run:

```
ping 10.255.255.254
ping 172.16.0.1
ping 192.168.0.1
```

The first ping may time out once while devices learn each other's addresses. Run it again for the full result.

<img width="473" height="500" alt="image" src="https://github.com/user-attachments/assets/5f9ae7f3-26ef-4940-93c1-2166069d4713" />


## Key Concepts Learned

- **Address classes:** 10.x.x.x is Class A (/8), 172.16.x.x is Class B (/16), 192.168.x.x is Class C (/24).
- **Subnet mask:** shows which part of an address is the network and which part is the host.
- **Router interfaces:** a router has a separate IP address in each network it connects.
- **Default gateway:** the router address a PC uses to reach other networks.
- **Link colors:** green means up, orange means the switch is still starting, red means down.
- **Realtime vs Simulation:** configure in Realtime. Simulation freezes the clock, so switch ports stay orange.

## Troubleshooting Notes

| Problem | Cause | Fix |
|---|---|---|
| `% Invalid input detected` | Typo or wrong prompt mode (for example `adress`, or a `show` command typed in the wrong mode) | Check spelling. Use `end` to return to `Router#` |
| CLI froze after typing `end` at `Router#` | The router tried to look `end` up as a hostname | Wait for it to time out, or press Ctrl+Shift+6 then x |
| `show cdp neighbors` was empty | Ports were still shut down or starting up | Run `no shutdown`, wait, and try again |
| Switch ports stayed orange | Packet Tracer was in Simulation mode | Switch to Realtime mode |

## Files

- `ipv4-addressing-lab.pkt`: the Packet Tracer file

## Credits

Based on Jeremy's IT Lab, Free CCNA course, Day 8: IPv4 Addressing (Part 2).
