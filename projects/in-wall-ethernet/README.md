# In-Wall Ethernet — finishing the cable the builder left in the walls

> Our house was pre-wired with Cat5e from several rooms to a structured media panel in a bedroom closet, but neither end was ever terminated. I finished the runs, powered a switch in a closet with no outlet over PoE, and got the office, living room and bedroom on wired gigabit. The cables tested perfectly and still wouldn't link, and finding out why was the most useful part of the project.

<img src="images/08-switch-all-ports.jpg" alt="Closet switch with all five ports in use" width="600">

## What it does

- **Wired internet in three rooms:** 5 wall jacks are live: 2 in the office, 2 in the bedroom and 1 in the living room. Both TVs are now off Wi-Fi.
- **No new cable pulled:** all of it uses the Cat5e the builder ran in 2020/2021 and never finished.
- **No outlet needed in the closet:** the switch in the media panel is powered over the same cable that feeds it.
- **About $197 in parts.** The MoCA adapters bought for the original plan turned out to be unnecessary.

## Architecture

```mermaid
flowchart TB
    subgraph Office["Office desk"]
        direction LR
        R["ASUS RT-BE58U router"] --> P["TP-Link TL-SG1005P<br/>(802.3af/at PoE)"]
        P -- "PoE + data" --> J1["Office jack 1"]
    end
    J1 -- "in-wall Cat5e" --> F
    subgraph Closet["Media panel · bedroom closet (no outlet)"]
        F["UniFi Flex Mini<br/>(PoE IN on port 1)"]
    end
    F -- "keystone + 1 ft patch" --> O2["Office jack 2"]
    F --> LR["Living room jack<br/>TV + Apple TV"]
    F --> B1["Bedroom jack 1"]
    F --> B2["Bedroom jack 2"]
```

## Hardware and parts

| Part | Role |
|---|---|
| TP-Link TL-SG1005P | 5-port PoE+ switch at the desk; port 5 takes the router uplink, ports 1–4 send power |
| UniFi Flex Mini (USW-Flex-Mini) | 5-port switch in the closet, powered by 802.3af on port 1 |
| VCE Cat6 keystone jacks | Terminations at every wall plate **and** at the closet end of every run |
| VCE 2-port keystone wall plates + F-type couplers | Replace the blank plates; the second opening keeps a coax line usable |
| ZOERAX 11-in-1 tool kit | Punch-down tool, stripper, and the continuity tester used to map runs to rooms |
| Cat6 patch cables, 5 ft and 1 ft | Desk uplinks, and closet keystone → switch |

The in-wall cable is Cat5e (CMX outdoor-rated, solid copper), which is fine for gigabit at in-house distances.

## How it's built

### 1. Survey first
The closet panel held seven Cat5e runs, a pile of RG6 coax, a DIRECTV SWM splitter from a dish we don't use, and the remote for the tankless water heater. There was **no power outlet**. The original plan was MoCA over coax to the bedroom TV, until I opened the blank plate behind that TV and found Cat5e there too. Every room I cared about had copper, so MoCA was dropped.

| Closet panel as found | Cat5e separated from the coax | All seven runs trimmed |
|---|---|---|
| ![Closet panel before](images/01-closet-before.jpg) | ![Cat5e separated](images/02-cat5e-separated.jpg) | ![Runs stripped](images/03-runs-stripped.jpg) |

### 2. Power without an outlet
Rather than run an extension cord into a closet, the closet switch takes its power from the office run. The TL-SG1005P on the desk supplies PoE on that port, and the Flex Mini accepts 802.3af on port 1. It draws about 2.5 W, far under the budget.

### 3. Terminate everything to T568B
Every wall plate got a keystone punched down to **T568B**, with the twists kept within about half an inch of the contacts.

| Wall keystone, punched down | The B row on the keystone label |
|---|---|
| ![Wall keystone](images/04-wall-keystone.jpg) | ![T568B label](images/05-keystone-t568b-label.jpg) |

### 4. Map runs to rooms without a toner
I skipped buying a tone generator. With both ends terminated, the kit's continuity tester does the mapping: the remote goes in a wall jack, and the main unit goes on each closet run in turn until all eight lights sequence on both units. Each run was labeled at the closet as it was matched.

![Closet runs labeled by room](images/09-cable-labels.jpg)

## What broke (and how I fixed it)

### Every test passed, but two rooms never linked
- **Symptom:** the office worked, but the living room TV reported "Wired network connection failed" with an address of `0.0.0.0`, and the Flex Mini's port for that run never lit, even with a laptop plugged in at the wall.

  | TV: no link | Closet switch: office port lit, living room dark |
  |---|---|
  | <img src="images/06-tv-wired-failed.jpg" alt="TV wired connection failed" width="260"> | <img src="images/07-switch-port-dark.jpg" alt="Switch port dark" width="300"> |

- **Ruled out, in order:**
  - **TV settings:** already set to obtain an address automatically.
  - **Run mapping:** the continuity tester sequenced 1–8 cleanly on both ends, so this was the right run with no opens, shorts or crossed pairs.
  - **The switch:** a laptop plugged directly into the Flex Mini linked fine.
  - **The wall end:** a fresh keystone and a known-good patch cable changed nothing.
  - **Wiring order:** both ends confirmed T568B.
- **The tell:** the bedroom, finished the same way, failed exactly the same way. Whatever was wrong was something I'd done the same way on both.
- **Cause:** on the closet side, I had crimped RJ45 plugs straight onto the in-wall cable. That cable is **solid-core**, and standard (especially pass-through) plugs are made for **stranded** patch cable, so the contacts never seated firmly into the conductors. A continuity tester pushes only a tiny current, so it passes a marginal contact that real Ethernet signalling can't get across. The office run happened to seat well enough to work.
- **Fix:** cut the plugs off and punched the closet ends down to keystones, then patched keystone → switch with 1 ft cables. The living room linked immediately, and the bedroom did the same.
- **Lesson:** terminate solid-core horizontal runs on a jack, not a plug. A passing continuity test proves the wiring order, not the contact quality.

### The bedroom linked at 100 Mbps
- **Symptom:** the bedroom port lit orange (10/100) instead of green (gigabit).
- **Cause:** the TV's own Ethernet port tops out at 100 Mbps, which is typical for Samsung TVs. It's still roughly four times what 4K streaming needs, and steadier than Wi-Fi.
- **Check:** a gigabit device on the same jack confirms whether the run itself is good for 1000.

## Finished

![Finished media panel](images/10-closet-finished.jpg)

## Known limitations and next steps

- **Office uplink still on a crimped plug:** the run that feeds the closet still has the plug type that failed elsewhere. It works, but it gets re-terminated on a keystone next.
- **Switch is full:** all five Flex Mini ports are used. The 2 unmatched runs (possible spots: phone jacks, ceiling AP pre-wire, exterior camera or doorbell pre-wire) will need a larger PoE-powered switch.
- **Unmanaged for now:** the Flex Mini supports VLANs if it's adopted into a UniFi controller later.

## Skills demonstrated

Structured cabling and T568B termination · keystone punch-down · PoE power budgeting (802.3af/at) · cable mapping with a continuity tester · layer-1 troubleshooting by isolation · reading switch link and speed LEDs · documenting a physical install
