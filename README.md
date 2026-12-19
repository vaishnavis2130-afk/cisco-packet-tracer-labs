# cisco-packet-tracer-labs
# Cisco Packet Tracer Networking Labs

A collection of hands-on network topologies, simulations, and Cisco IOS CLI configurations covering **VLANs**, **IP Routing**, and **Network Address Translation (NAT)**.

---

## Repository Contents

### 1. VLAN Configurations (`/01-VLAN-Configurations`)
* **VLAN Without Trunk (Access Ports):** Segmenting a single switch into isolated broadcast domains for different departments.
* **VLAN With Trunking (802.1Q):** Extending multiple VLANs across interconnected switches using trunk links.
* **Inter-VLAN Routing (Router-on-a-Stick):** Enabling communication between separate VLANs using router sub-interfaces and 802.1Q encapsulation.

### 2. IP Routing (`/02-IP-Routing`)
* **Static Routing:** Manually configuring next-hop IP addresses and exit interfaces to connect remote subnets.
* **Default Routing:** Configuring a gateway of last resort (`0.0.0.0 0.0.0.0`) to forward unknown destination traffic.
* **Reverse Routing:** Ensuring end-to-end two-way reachability by configuring return paths on destination routers.

### 3. Network Address Translation (`/03-NAT-Implementations`)
* **Static NAT (SNAT):** Mapping private internal IP addresses one-to-one with public IP addresses for external access.
* **Port Address Translation (PAT / NAT Overload):** Allowing multiple internal hosts to share a single public IP address using unique port numbers.

---

## Key Technologies & Cisco IOS Skills
* **Switching:** VLAN creation, Access vs. Trunk ports (`switchport mode trunk`), 802.1Q tagging
* **Routing:** Static routes (`ip route`), Default routes, Sub-interfaces
* **Address Translation:** Inside/Outside NAT interfaces, ACLs for NAT pools, `ip nat inside source`
* **Verification & Troubleshooting:** `ping`, `traceroute`, `show vlan brief`, `show ip route`, `show ip nat translations`

---

## How to Open & Run These Labs
1. Download the `.pkt` file from the respective lab folder.
2. Open the file using **Cisco Packet Tracer** (Version 8.0 or higher recommended).
3. Inspect the topology, test connectivity using `ping` or Simulation Mode, and review the CLI configurations on routers and switches.
