# Casa Bermudez Home Lab: 10" Server Rack Build

**Completed:** October 2026

I moved my home lab off the desk and the floor into a 10-inch 9U mini rack: three mini PCs, a Raspberry Pi, an 18 TB media drive, the network gear, and a UPS. The goals were a cleaner office, better airflow for the storage drive, every device on battery backup, and a documented power and network plan I can maintain and rebuild from.

## Before and after

| Before | After |
|---|---|
| ![Desk before the rack](images/before-desk.jpg) | ![Rack beside the UPS](images/after-rack-and-ups.jpg) |
| ![Servers sitting on the desk](images/before-servers-on-desk.jpg) | ![Desk after the move](images/after-desk.jpg) |
| ![Cables under the desk](images/before-under-desk.jpg) | ![Rack front, close up](images/after-rack-front.jpg) |

![Router on top of the rack, patch panel and switch below](images/after-rack-top.jpg)

## What's in the rack

| Device | Role |
|---|---|
| **GMKtec G3 Pro** | Proxmox VE hypervisor: Jellyfin (LXC), Anytype and other VMs |
| **Intel NUC 10** | Docker host: Nextcloud, Home Assistant, Vaultwarden, the media automation stack, Homepage dashboard, Beszel monitoring hub, ntfy alerts |
| **Intel NUC 7** | Network services: secondary Pi-hole + Unbound DNS, Tailscale exit node and subnet router |
| **Raspberry Pi 4** | Primary Pi-hole + Unbound DNS, Tailscale subnet router |
| **WD Elements 18 TB** | Media library, shared to Proxmox over NFS |
| **G-Force 2 TB / Lexar 1 TB SSD** | Secondary storage: Anytype object storage, transcode cache, local backup target |
| **TP-Link TL-SG108** | 8-port gigabit rack switch |
| **ASUS RT-BE58U** | Router, on top of the rack (too wide for 10" rails) |
| **CyberPower CP1350PFCLCD** | 1350 VA / 880 W sine-wave UPS, on the floor beside the rack |

## Rack layout

| Position | Contents |
|---|---|
| Top | ASUS router on a board, raised so the top vents stay open |
| U1 | TL-SG108 switch |
| U2 | 12-port keystone patch panel |
| Shelf | Proxmox (G3 Pro) |
| Shelf | NUC 10 and NUC 7, plus the G-Force drive |
| Shelf | WD Elements 18 TB, laid flat |
| Bottom | Rack PDU (4 outlets) |

**Why the 18 TB sits low:** In its fanless enclosure it reached 52 °C during a sustained 1.6 TB write. Mounted near the bottom, it gets the coolest air, with a dual 80 mm USB fan pushing air up through the vented shelves.

## Power design

Every lab device runs through the UPS's **battery-backup** outlets, never the surge-only row, so the whole lab rides through an outage. The rack PDU and the 6-outlet strip each get their **own** UPS outlet. Neither is daisy-chained into the other.

```mermaid
flowchart LR
    W[Wall outlet] --> UPS[CyberPower UPS<br/>battery-backup row]
    UPS --> R[ASUS router]
    UPS --> PDU[Rack PDU]
    UPS --> S[6-outlet strip]
    PDU --> P1[Proxmox G3 Pro]
    PDU --> P2[NUC 10]
    PDU --> P3[NUC 7]
    PDU --> P4[WD 18 TB]
    S --> S1[Rack switch]
    S --> S2[Raspberry Pi]
    S --> S3[Desk PoE switch]
    S --> S4[USB fan charger]
    UPS -. USB data .-> P1
```

- **Measured load:** 88 W with everything running, 10% of the UPS's capacity
- **Battery runtime:** 62 minutes at that load
- **Monitoring:** The UPS reports over USB to Proxmox, where `pwrstatd` tracks state, load and runtime
- **Short cords:** 8-inch extension cords keep wall-wart power bricks from blocking neighboring PDU outlets

## Network design

Each server's cable runs to the **back** of a numbered patch panel port. A 1 ft jumper on the **front** connects that port to the same-numbered switch port. Servers can be swapped from the front without touching the cables behind them, and every port is labeled at both ends.

```mermaid
flowchart TB
    ISP[Fiber ONT] --> RT[ASUS router]
    RT -- LAN 1 --> PP1[Patch panel 1]
    RT -- LAN 2 --> POE[Desk PoE switch]
    POE --> CL[Closet switch<br/>powered over PoE] --> ROOMS[In-wall Cat5e<br/>to other rooms]
    PP1 --> SW[Rack switch]
    SW --- PP2[Panel 2: Proxmox]
    SW --- PP3[Panel 3: NUC 10]
    SW --- PP4[Panel 4: NUC 7]
    SW --- PP5[Panel 5: Raspberry Pi]
```

- **Keystone couplers:** The panel uses pass-through couplers (an RJ45 socket on both sides), not punch-down jacks, since every rack cable is a standard patch cable
- **No reconfiguration:** Servers keep their addresses whichever switch port they use
- **Redundant DNS:** Two Pi-hole + Unbound resolvers on separate hardware (the Pi and the NUC 7), handed out by the router's DHCP

## Startup and shutdown order

Several services depend on each other: Proxmox mounts the media library from the NUC 10, and everything needs DNS. So shutdown runs top to bottom and startup runs in reverse.

| Shut down | Start up |
|---|---|
| 1. Display kiosk | 1. UPS, PDU, router |
| 2. Proxmox | 2. Switches |
| 3. NUC 10, then its drives | 3. Raspberry Pi (DNS) |
| 4. NUC 7 | 4. NUC 7 (DNS), then confirm a website loads |
| 5. Raspberry Pi | 5. Drives, then NUC 10 |
| 6. Switches and router | 6. Lexar, then Proxmox |
| 7. PDU / UPS (optional) | 7. Display kiosk |

The servers shut down cleanly over SSH. I keep a printed, step-by-step version with commands and checks next to the rack.

## Troubleshooting log: Proxmox missing after the move

After the move, every service came back except Proxmox and Jellyfin. I worked through it in layers:

1. **Dashboard:** Homepage showed API errors for Proxmox and Jellyfin, and Beszel marked the host **DOWN**, while the other three servers were healthy. That pointed to one host, not the network.
2. **Ping:** `ping` returned "Host is down". The Mac couldn't find the host at all (an ARP failure), which points to the host itself rather than a firewall or service.
3. **Physical check:** The power light was on. The switch port light was also lit, which turned out to be misleading.
4. **Console:** With a monitor attached, Proxmox had booted normally to its login prompt, still configured as 192.168.4.10.
5. **Interface state:** `ip -br a` showed the bridge `vmbr0` UP with the right address, but its only physical port, `nic0`, was DOWN. `ip link set nic0 up` changed nothing, and `ip link show nic0` reported **NO-CARRIER**.
6. **Root cause:** The Ethernet cable had never been plugged into the G3 Pro.
7. **Fix:** Plugged in the cable and rebooted, so the NFS mounts came up in order. The Jellyfin container's pre-start guard had blocked it from starting without its media mount, which is the guard working as designed. After the reboot, all VMs and the container started on their own.

**Lesson:** Once software was ruled out, NO-CARRIER answered the question in seconds. A link light on the switch doesn't prove the cable reaches the device you think it does. That's why every cable now has a label on both ends.

## Parts list

| Item | Price |
|---|---|
| YQMRCZRF 10" 9U rack with 4-outlet PDU | $95.99 |
| GeeekPi 1U vented shelves (2-pack) | $28.90 |
| Dual 80 mm USB cooling fan | $19.99 |
| Sokqovt 12-port keystone patch panel | $9.29 |
| Cat6 1 ft patch cables (10-pack) | $13.99 |
| 8-inch extension cords (10-pack) | $9.99 |

Already on hand: UPS, switch, 6-outlet power strip, Velcro straps, adhesive tie mounts, labels.

## Skills demonstrated

- **Infrastructure planning:** Rack elevation, power budgeting and UPS runtime, airflow
- **Networking:** Structured cabling, patch panel design, redundant DNS
- **Virtualization and containers:** Proxmox VE (VMs and LXC), Docker Compose
- **Operations:** Dependency-aware startup and shutdown procedures, monitoring (Beszel, Homepage), alerting (ntfy)
- **Troubleshooting:** Layer-by-layer diagnosis from dashboard to physical link
- **Documentation:** Labeling, runbooks, and this write-up
