# CCNA Packet Tracer Lab — KOTOR: The Republic, the Sith, and the Neutral World

**Level:** Beginner CCNA  |  **Recommended placement:** Weeks 3–4 (IP addressing and gateways), with an optional ACL extension in Week 13  |  **Estimated student effort:** 90–150 minutes (plus extension)  |  **Tools:** Cisco Packet Tracer

> **Mission briefing.** Two factions have built their own local networks. The Republic operates from **Coruscant** (`10.10.10.0/24`); the Sith operate from **Korriban** (`192.168.50.0/24`). A neutral diplomatic planet, **Manaan**, provides the only router connecting the networks. First establish peaceful communication. Then, in the advanced security mission, restrict traffic between the two factions while retaining access to each faction's own gateway.
>
> The theme is fictional; all configurations reflect real Cisco networking principles.

## Learning outcomes

By the end of the **core mission**, students can:
1. Plan two separate IPv4 networks before touching a device.
2. Explain the functions of a router, Layer 2 switch, host IP address, subnet mask, and default gateway.
3. Build a cabled topology with one **2811** router, two **2950** switches, and four **PC-PT** hosts.
4. Use `enable`, `configure terminal` (`conf t`), `interface`, `ip address`, and `no shutdown` correctly.
5. Verify local subnet communication, connectivity to the default gateway, and **inter-network routing**.
6. Troubleshoot an incorrectly configured interface, cable, address, or gateway.

By the end of the **optional security mission**, students can use router access control lists (ACLs) to prevent Republic-to-Sith and Sith-to-Republic IP traffic.

## Phase 0 — Mandatory planning (before Packet Tracer)

**Do not build anything yet.** On paper or in `addressing-plan.md`, answer:

1. Which hosts are in the Republic, and which are in the Sith network?
2. What is each network's network ID, subnet mask, usable host range, and broadcast address?
3. Which IP address should each router interface use? Why must the two router interfaces have **different** subnets?
4. What default gateway will each PC use?
5. Which devices can talk without a router? Which require Layer 3 forwarding?
6. Predict whether a Republic PC can reach a Sith PC **before** the router is configured, **after** the router is configured, and **after** the ACL security mission.

### Required addressing plan

Use the following design (the students should explain each choice, not merely copy it):

| Device | Interface | IPv4 address | Mask | Default gateway | Faction / role |
|---|---|---|---|---|---|
| MANAAN-R1 | FastEthernet0/0 | `10.10.10.1` | `255.255.255.0` | N/A | Republic-facing router |
| MANAAN-R1 | FastEthernet0/1 | `192.168.50.1` | `255.255.255.0` | N/A | Sith-facing router |
| REPUBLIC-PC1 | FastEthernet0 | `10.10.10.11` | `255.255.255.0` | `10.10.10.1` | Republic |
| REPUBLIC-PC2 | FastEthernet0 | `10.10.10.12` | `255.255.255.0` | `10.10.10.1` | Republic |
| SITH-PC1 | FastEthernet0 | `192.168.50.11` | `255.255.255.0` | `192.168.50.1` | Sith |
| SITH-PC2 | FastEthernet0 | `192.168.50.12` | `255.255.255.0` | `192.168.50.1` | Sith |

**Calculate and record:**

| Network | Network ID | Usable host range | Broadcast | Prefix |
|---|---|---|---|---|
| Coruscant / Republic | `10.10.10.0` | `10.10.10.1`–`10.10.10.254` | `10.10.10.255` | `/24` |
| Korriban / Sith | `192.168.50.0` | `192.168.50.1`–`192.168.50.254` | `192.168.50.255` | `/24` |

**Important:** `10.10.10.0/24` is a small subnet within private `10.0.0.0/8`. Do **not** give the entire Republic network the mask `255.0.0.0`; that is not this lab's plan.

## Phase 1 — Build the topology

### Equipment (exactly seven devices)
- 1 × Cisco **2811** router — `MANAAN-R1`
- 2 × Cisco **2950** switches (use an available 2950 variant) — `CORUSCANT-SW1` and `KORRIBAN-SW1`
- 4 × **PC-PT** — `REPUBLIC-PC1`, `REPUBLIC-PC2`, `SITH-PC1`, `SITH-PC2`
- 6 × **Copper Straight-Through** cables (RJ-45 Ethernet)

### Topology

```text
               NEUTRAL PLANET: MANAAN
                    [2811 Router]
                     MANAAN-R1
                    /         \
                  Fa0/0      Fa0/1
                  /             \
     Fa0/1 [2950]               [2950] Fa0/1
          CORUSCANT-SW1       KORRIBAN-SW1
            /      \            /       \
         Fa0/2   Fa0/3       Fa0/2     Fa0/3
           |        |           |         |
        REP-PC1  REP-PC2     SITH-PC1   SITH-PC2
        .10.11   .10.12      .50.11    .50.12
     10.10.10.0/24           192.168.50.0/24
            REPUBLIC                SITH
```

### Cable/port checklist

| Cable | From | Port | To | Port | Media |
|---|---|---|---|---|---|
| 1 | MANAAN-R1 | `FastEthernet0/0` | CORUSCANT-SW1 | `FastEthernet0/1` | Copper Straight-Through |
| 2 | MANAAN-R1 | `FastEthernet0/1` | KORRIBAN-SW1 | `FastEthernet0/1` | Copper Straight-Through |
| 3 | REPUBLIC-PC1 | `FastEthernet0` | CORUSCANT-SW1 | `FastEthernet0/2` | Copper Straight-Through |
| 4 | REPUBLIC-PC2 | `FastEthernet0` | CORUSCANT-SW1 | `FastEthernet0/3` | Copper Straight-Through |
| 5 | SITH-PC1 | `FastEthernet0` | KORRIBAN-SW1 | `FastEthernet0/2` | Copper Straight-Through |
| 6 | SITH-PC2 | `FastEthernet0` | KORRIBAN-SW1 | `FastEthernet0/3` | Copper Straight-Through |

**Why straight-through?** The connections are PC↔switch and router↔switch, i.e. unlike Ethernet device types. Select the actual cable icon rather than relying on automatic selection.

**Observe:** Router Ethernet ports may show red/down until configured with `no shutdown`. Switch ports may be amber briefly as they initialize; do not diagnose a permanent failure from the first few seconds alone.

## Phase 2 — Configure the end hosts (PC-PT)

For each PC: **Desktop → IP Configuration → Static**. Enter its IP address, subnet mask, and default gateway from the table above. Do not configure DNS for this lab.

**Checkpoint A — same-side communication, before configuring Manaan:**

On **REPUBLIC-PC1**, open **Desktop → Command Prompt**:

```text
ping 10.10.10.12
```

On **SITH-PC1**:

```text
ping 192.168.50.12
```

**Expected:** These same-subnet pings should work once the links are ready. If the first packet times out due to initial ARP resolution, repeat the command. **Now** try Republic PC1 to Sith PC1:

```text
ping 192.168.50.11
```

**Expected at this point:** No successful cross-subnet communication, because the router interfaces have not yet been configured and enabled.

**Question:** Why can two PCs on the same switch talk before the router works?

## Phase 3 — Enter Cisco IOS on the neutral router

Click **MANAAN-R1 → CLI**. If prompted for initial configuration dialog, choose `no` and press Enter. Prompts change as you enter modes:

```text
Router>                         ← user EXEC mode
Router> enable
Router#                         ← privileged EXEC mode
Router# configure terminal
Router(config)#                  ← global configuration mode
```

**Command meanings:**

| Command | Meaning |
|---|---|
| `enable` | Enter privileged EXEC (`#`) |
| `configure terminal` / `conf t` | Enter global configuration mode |
| `hostname MANAAN-R1` | Set device name in prompt |
| `interface FastEthernet0/0` | Select the Republic-facing physical interface |
| `ip address A.B.C.D MASK` | Assign Layer 3 address/mask |
| `description ...` | Document the interface's purpose |
| `no shutdown` | Administratively enable the interface |
| `exit` | Go up one configuration level |
| `end` | Return to privileged EXEC |
| `show ip interface brief` | Inspect interface IPs and up/down status |
| `show ip route` | Inspect route table |
| `copy running-config startup-config` | Save configuration for restart |

### Configure Republic-facing FastEthernet0/0

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname MANAAN-R1
MANAAN-R1(config)# interface FastEthernet0/0
MANAAN-R1(config-if)# description TO_CORUSCANT_REPUBLIC_SWITCH
MANAAN-R1(config-if)# ip address 10.10.10.1 255.255.255.0
MANAAN-R1(config-if)# no shutdown
MANAAN-R1(config-if)# exit
```

### Configure Sith-facing FastEthernet0/1

```cisco
MANAAN-R1(config)# interface FastEthernet0/1
MANAAN-R1(config-if)# description TO_KORRIBAN_SITH_SWITCH
MANAAN-R1(config-if)# ip address 192.168.50.1 255.255.255.0
MANAAN-R1(config-if)# no shutdown
MANAAN-R1(config-if)# end
MANAAN-R1# show ip interface brief
MANAAN-R1# show ip route
MANAAN-R1# copy running-config startup-config
```

Press Enter to accept the default startup-config destination.

**Expected `show ip interface brief`:** Both `FastEthernet0/0` and `FastEthernet0/1` show their planned addresses and eventually **up/up**. Ignore other unused interfaces in the output.

**Expected `show ip route`:** Connected routes for `10.10.10.0/24` and `192.168.50.0/24` appear. **No static routes and no OSPF are required**: both networks are directly connected to the same router.

**Checkpoint B — gateway pings:**

Republic PC1:

```text
ping 10.10.10.1
```

Sith PC1:

```text
ping 192.168.50.1
```

Both should work before moving on. If one fails, troubleshoot that side first; do not proceed until both gateways respond.

## Phase 4 — Log in to the switches and inspect them

A 2950 is a **Layer 2 switch**. It forwards Ethernet frames locally; Manaan does the routing. For this introductory lab, **do not configure VLAN trunks, SVIs, or inter-VLAN routing**.

On **CORUSCANT-SW1 → CLI**:

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname CORUSCANT-SW1
CORUSCANT-SW1(config)# interface FastEthernet0/1
CORUSCANT-SW1(config-if)# description UPLINK_TO_MANAAN_FA0_0
CORUSCANT-SW1(config-if)# exit
CORUSCANT-SW1(config)# interface FastEthernet0/2
CORUSCANT-SW1(config-if)# description REPUBLIC_PC1
CORUSCANT-SW1(config-if)# exit
CORUSCANT-SW1(config)# interface FastEthernet0/3
CORUSCANT-SW1(config-if)# description REPUBLIC_PC2
CORUSCANT-SW1(config-if)# end
CORUSCANT-SW1# show interfaces status
CORUSCANT-SW1# show mac-address-table
CORUSCANT-SW1# copy running-config startup-config
```

Repeat on **KORRIBAN-SW1**, using hostname `KORRIBAN-SW1` and descriptions `UPLINK_TO_MANAAN_FA0_1`, `SITH_PC1`, and `SITH_PC2`.

**Note:** Some Packet Tracer/2950 CLI images display the MAC table with `show mac-address-table`, while others use `show mac address-table`. Use `show ?` to discover the supported form.

**Question:** Why does neither 2950 need an IP address to forward traffic between its connected PCs? (Optional later: add a management SVI and `ip default-gateway` for remote switch administration.)

## Phase 5 — Diplomatic communications: route between the networks

**Checkpoint C — inter-network pings (routing enabled, no ACL yet):**

From **REPUBLIC-PC1**:

```text
ping 192.168.50.11
ping 192.168.50.12
tracert 192.168.50.11
```

From **SITH-PC1**:

```text
ping 10.10.10.11
ping 10.10.10.12
tracert 10.10.10.11
```

**Expected:** Pings succeed in both directions, provided all IPs and gateways are correct. `tracert` should show the Manaan router as the transit hop (Packet Tracer timing/output may differ). If the first ping fails, repeat after ARP resolution.

**Observe the actual packet path:** Switch to **Simulation** mode; filter for **ARP** and **ICMP**. Send a simple PDU or run ping and step through events. Answer:
1. Does the source IP change at Manaan? (No, not in this lab.)
2. Does the Layer 2 destination MAC change across the router? (Yes, as the frame is rewritten on the outgoing link.)
3. What must the Republic PC know to reach a different subnet? (The **default gateway**, not the remote PC's MAC.)
4. Why does the router need **two** interface addresses? (It belongs to and forwards between two distinct connected networks.)

Save a working version: **File → Save As → `KOTOR-MANAAN-ROUTING-WORKS.pkt`**.

## Phase 6 — The sabotage challenge (required troubleshooting)

**Do not read the solution first.** In a copy of the lab, a partner or instructor introduces **one** fault from below:
- Republic PC1 has mask `255.255.255.248` rather than `255.255.255.0` (its configured gateway is now outside its local subnet).
- Sith PC2 has the wrong default gateway.
- Manaan `FastEthernet0/1` is administratively shut down.
- A Republic PC is assigned an address in the Sith subnet.
- One cable has been unplugged or attached to the wrong port.

Diagnose systematically:

```cisco
MANAAN-R1# show ip interface brief
MANAAN-R1# show ip route
MANAAN-R1# show running-config
```

At the PC command prompt:

```text
ipconfig
ping <local-peer-address>
ping <own-default-gateway>
ping <remote-PC-address>
```

Write a **five-sentence incident report**: symptom, observations, root cause, exact change, final verification. Do not submit only a screenshot of a successful ping.

## Phase 7 — OPTIONAL SECURITY MISSION: The Treaty of Manaan

**Scenario:** Communication was working, but the Republic and Sith must now be isolated: **no direct IP communication between their two forces**. Both factions may still reach their **own Manaan router interface**. Manaan remains the neutral routing/security decision point.

> **Why this is optional:** Extended ACLs are normally taught later than introductory IP addressing. Perform this section only after proving that full routing worked in Phase 5. Save a separate copy so you can compare behavior before and after policy enforcement.

### Apply ACLs inbound on the two router interfaces

```cisco
MANAAN-R1# configure terminal
MANAAN-R1(config)# ip access-list extended REPUBLIC_BORDER
MANAAN-R1(config-ext-nacl)# deny ip 10.10.10.0 0.0.0.255 192.168.50.0 0.0.0.255
MANAAN-R1(config-ext-nacl)# permit ip any any
MANAAN-R1(config-ext-nacl)# exit
MANAAN-R1(config)# ip access-list extended SITH_BORDER
MANAAN-R1(config-ext-nacl)# deny ip 192.168.50.0 0.0.0.255 10.10.10.0 0.0.0.255
MANAAN-R1(config-ext-nacl)# permit ip any any
MANAAN-R1(config-ext-nacl)# exit
MANAAN-R1(config)# interface FastEthernet0/0
MANAAN-R1(config-if)# ip access-group REPUBLIC_BORDER in
MANAAN-R1(config-if)# exit
MANAAN-R1(config)# interface FastEthernet0/1
MANAAN-R1(config-if)# ip access-group SITH_BORDER in
MANAAN-R1(config-if)# end
MANAAN-R1# show access-lists
MANAAN-R1# show ip interface FastEthernet0/0
MANAAN-R1# show ip interface FastEthernet0/1
MANAAN-R1# copy running-config startup-config
```

**Explain every keyword:** `deny ip` blocks all IP protocols for the specified source/destination network pair; `0.0.0.255` is the **wildcard mask** for a /24; `permit ip any any` allows other IP traffic so the ACL's implicit deny does not unintentionally block everything; `in` filters packets arriving on that physical port before routing.

**Checkpoint D — test the security policy:**

| Source | Destination | Expected after ACL |
|---|---|---|
| REPUBLIC-PC1 | REPUBLIC-PC2 (`10.10.10.12`) | **PASS** (local Layer 2 switching) |
| SITH-PC1 | SITH-PC2 (`192.168.50.12`) | **PASS** (local Layer 2 switching) |
| REPUBLIC-PC1 | Own router gateway (`10.10.10.1`) | **PASS** |
| SITH-PC1 | Own router gateway (`192.168.50.1`) | **PASS** |
| REPUBLIC-PC1 | SITH-PC1 (`192.168.50.11`) | **BLOCKED** |
| SITH-PC1 | REPUBLIC-PC1 (`10.10.10.11`) | **BLOCKED** |

**Subtle but essential:** The router's interfaces are not magically separated just because they have different subnets. **Before the ACL, the router connects them. After the ACL, the policy blocks those two subnet-to-subnet conversations.** Each side may still reach its *own* gateway; attempts to reach the other side's router interface are also denied by these network-pair rules.

**Question:** Why are two ACL directions used? Can you predict what happens if the instructor removes `SITH_BORDER` from `FastEthernet0/1`?

**To restore peace, remove ACLs from interfaces without deleting the definitions:**

```cisco
MANAAN-R1# configure terminal
MANAAN-R1(config)# interface FastEthernet0/0
MANAAN-R1(config-if)# no ip access-group REPUBLIC_BORDER in
MANAAN-R1(config-if)# interface FastEthernet0/1
MANAAN-R1(config-if)# no ip access-group SITH_BORDER in
MANAAN-R1(config-if)# end
```

Save the secured version separately: `KOTOR-MANAAN-TREATY-ACL.pkt`.

## Student submission package

1. `addressing-plan.md` or clear photo/PDF of your **pre-lab** network design and predictions.
2. `KOTOR-MANAAN-ROUTING-WORKS.pkt` — completed functional baseline.
3. Screenshot showing router `show ip interface brief` and `show ip route`.
4. Screenshots of Checkpoint A (local), B (gateway), and C (cross-network) tests.
5. Short ARP/MAC/IP explanation from Simulation Mode.
6. Sabotage incident report with troubleshooting evidence.
7. **Optional:** `KOTOR-MANAAN-TREATY-ACL.pkt`, ACL listings, and Checkpoint D pass/fail table.

## Assessment rubric (core mission: 100 points)

| Component | Points |
|---|---:|
| Addressing plan prepared **before** configuration | 20 |
| Correct device selection, physical wiring, port identification | 15 |
| Accurate PC IPv4/mask/default gateway settings | 15 |
| Correct 2811 CLI/interface configuration and saved startup config | 20 |
| All three ping checkpoints demonstrated and explained | 15 |
| Fault diagnosis, verification and incident report | 15 |

**Optional security mission:** Up to 20 bonus points for correct bilateral isolation, retained local/gateway connectivity, and explanation of ACL direction and wildcard masks.

## Instructor notes / common pitfalls

- The **2811 has FastEthernet0/0 and FastEthernet0/1**, which makes this exact two-LAN arrangement simple. Different router models may label ports differently.
- If the named **2950** is missing from the student's Packet Tracer version, confirm the device palette/filter before substituting a different switch. Use `show interfaces status` and `show ?` to verify CLI support.
- A **2950 is Layer 2** for purposes of this lab. Do not accidentally teach it as a router.
- **No VLANs, DHCP, OSPF, or static routes** are required for the core lab. The topology is intentionally simple to teach IPv4 and directly connected routing.
- A router can carry traffic between subnets by default. **Subnetting is not a security control**; ACLs provide the optional isolation.
- Student PCs are configured via the Packet Tracer graphical IP Configuration panel; the Cisco routers and switches are configured via their **CLI**.
- Packet Tracer is a simulation, so commands, output and feature support can vary by simulated model/version. Students should inspect `?`, the selected device model, and interface names instead of blindly pasting commands.

## Further challenge (not required)

Create two text files describing the Republic and Sith subnets, then use Python's built-in `ipaddress` module to confirm that each host belongs to the appropriate subnet. This is a simple bridge to the CCNA Automation path without requiring a full device API.
