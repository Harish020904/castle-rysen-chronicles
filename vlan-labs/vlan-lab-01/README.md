## VLAN-01 — The Last Flat Network in the Wasteland

*RFP Connection: Goal 6a — "Each District Shop should have distinct network segments for
internal communication and guest access." Also Phase 2, Item 1 — VLANs are explicitly
listed as a required configuration deliverable.*

---

The email arrives at 8:14 AM on a Tuesday.

You have just started as a junior network engineer. Your desk is small. Your coffee is
instant. Your badge still has the new-hire sticker on the back because nobody told you
to remove it.

The email is from Jeremy Cioara, Senior Network Engineer and the person who hired you.
Subject line: **Castle Rysen Coffee — RFP Assigned. Your first real project.**

You read through the document. Post-apocalyptic coffee company. Only radiation-resistant
coffee in the known world. They have a central command bunker, two fallout shelters, and
a growing number of district shops scattered across the wasteland. They need an entire
network infrastructure built from nothing.

You scroll to the section describing District Shop 001's current network.

One switch. Every device on the same broadcast domain. POS terminals. Barista
workstations. Customer laptops. Surveillance cameras. All living together on a single flat
network like strangers crammed into a wasteland bunker with no privacy curtains.

You walk to Jeremy's desk and hold up the printout.

He reads it without looking surprised, which tells you this is not the worst thing he has
ever seen.

"One flat network," he says.

"One flat network," you confirm.

"So a customer's laptop is in the same broadcast domain as the payment system?"

"Yes."

"And the cameras?"

"Also yes."

He leans back. "In a flat network, every device sees every broadcast. ARP storms get ugly
fast. And more importantly, nothing is stopping a curious patron's device from poking
around at traffic it has no business seeing. That is not a hypothetical problem. That is a
compliance problem and a business risk."

He closes the printout. "Start simple. Two groups. One for internal operations. One for
guests. That is all we are doing today. The entire fix happens in software. You do not move
a single cable."

You walk back to your desk.

This lab feels small. It is not small. Without VLAN 10 and VLAN 20 existing on this switch,
every single thing that comes later — DHCP scopes, ACLs, Inter-VLAN routing, port
security, DHCP Snooping, NAT — has no foundation to stand on. The RFP lists six phases
of work. Phase 1 starts here.

---

**Your Mission**

Build the following in Packet Tracer:

1. Place one Cisco switch representing the District Shop 001 access layer.
2. Create VLAN 10 (ADMIN) and VLAN 20 (GUEST). Give each VLAN a descriptive name.
3. Connect these devices to the switch:
   - 1 POS Terminal → belongs in ADMIN
   - 1 Barista Workstation → belongs in ADMIN
   - 2 Customer Laptops → belong in GUEST
4. Assign each port to the correct VLAN as an access port.
5. Assign IP addresses manually to all devices. Choose and document your own
   addressing scheme — this scheme must remain consistent across all 15 labs.
6. Verify that devices in VL0 AN 1can communicate with each other.
7. Verify that devices in VLAN 20 can communicate with each other.
8. Verify that VLAN 10 and VLAN 20 cannot communicate with each other.

**Think about this before you configure anything:**
Why does assigning a port to a VLAN create isolation even though everything is on the
same physical switch? What happens to a packet at the hardware level when it enters a
port assigned to VLAN 10 versus VLAN 20?

**Deliverables**
```
VLAN-01/
├── VLAN-01.pkt
├── README.md
└── topology.png
```