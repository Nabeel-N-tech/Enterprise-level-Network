<picture>
  <source media="(max-width: 640px)" srcset="./assets/network-mobile.svg">
  <img src="./assets/network.svg" width="100%" alt="Enterprise Network Lab in Cisco Packet Tracer by Nabeel N">
</picture>

<p align="center">
  <a href="https://raw.githubusercontent.com/Nabeel-N-tech/Enterprise-level-Network/main/network_project2.pkt"><img width="194" src="./assets/download.svg" alt="Download the .pkt lab"></a>
  <a href="./walkthrough.html"><img width="194" src="./assets/walkthrough.svg" alt="View the walkthrough file"></a>
</p>

# From TVM to Kochi

Can a PC at the TVM branch reach the FTP server at Kochi headquarters and get a reply? Follow the packet across **two sites**, then check how the HQ network separates **six VLANs** across four access switches.

[Topology](#topology) · [VLANs](#vlans) · [Trace a packet](#trace-a-packet) · [Troubleshooting](#troubleshooting)

## Topology

<picture>
  <source media="(max-width: 640px)" srcset="./assets/map-mobile.svg">
  <img src="./assets/map.svg" width="100%" alt="TVM connects to Kochi by one router link. One HQ multilayer switch serves Sales, IT Admin, Finance and guests. The other serves IoT and the servers.">
</picture>

[View the original Packet Tracer screenshot ↗](https://raw.githubusercontent.com/Nabeel-N-tech/Enterprise-level-Network/main/assets/topology.webp)

<details>
<summary><strong>Inspect the original device layout</strong></summary>

[![Kochi HQ router connected to two multilayer switches and the TVM branch router. HQ access switches serve office PCs, guests, IoT devices and servers.](./assets/topology.webp)](https://github.com/Nabeel-N-tech/Enterprise-level-Network/blob/main/assets/topology.webp)

</details>

**What happens if the link fails?** The diagram shows a single connection between sites. The two HQ multilayer switches serve different groups. Neither provides a second route to TVM in this layout.

## VLANs

| VLAN | Group | Devices shown |
| --- | --- | --- |
| 10 | Sales | 6 PCs |
| 20 | IT Admin | 6 PCs |
| 30 | Finance | 6 PCs |
| 40 | Servers | DHCP, AAA and FTP servers |
| 50 | IoT | Home gateway, motion detector, fan and air conditioner |
| 60 | Guest | Access point and 2 laptops |

## Trace a packet

**[Download the seven-step walkthrough](https://github.com/Nabeel-N-tech/Enterprise-level-Network/raw/refs/heads/main/walkthrough.html)** and open the HTML file in your browser. Press **Play** or step through the path with **Back** and **Next**. The animation illustrates the expected path. Use Packet Tracer to test what actually happens.

1. **Start at TVM.** Open `network_project2.pkt` in Cisco Packet Tracer and save a working copy. In **Realtime**, let the links settle. On a branch PC, open **Desktop → Command Prompt** and run `ipconfig /all`.
2. **Identify the destination.** Open the FTP server’s **Desktop → IP Configuration**. Record its IPv4 address, mask and gateway. Compare the PC and server networks to determine the expected next hop.
3. **Capture the request.** Switch to **Simulation** and filter for **ARP** and **ICMP**. From the branch PC, run `ping` followed by the server’s IPv4 address. With an empty ARP cache, look for the PC resolving its local next hop.
4. **Follow the reply.** Use **Capture/Forward** to inspect the inbound and outbound PDU details. Repeat the ping after address resolution. If it fails, record the last device to see the request or reply.
5. **Check the service separately.** If FTP access is intended, test it with a lab account. An ICMP reply alone cannot confirm that FTP is running.

## Troubleshooting

<details>
<summary><strong>Link stays down</strong></summary>

**Connected interfaces** — Use `show ip interface brief` to check interface and protocol state. Confirm the cable endpoints.

</details>

<details>
<summary><strong>Local hosts cannot reach each other</strong></summary>

**Host settings and switch** — Compare subnet masks and check access ports with `show vlan brief`. Look for learned source addresses with `show mac address-table`.

</details>

<details>
<summary><strong>Connectivity fails across switches</strong></summary>

**Inter-switch link** — If the design uses a trunk, compare `show interfaces trunk` at both ends for the required VLAN.

</details>

<details>
<summary><strong>Gateway responds but remote host does not</strong></summary>

**Routing devices** — Use `show ip route` in both directions. Check the destination host’s gateway and any applicable traffic policy.

</details>

<details>
<summary><strong>IP works but a hostname fails</strong></summary>

**Client and DNS service** — Compare the client’s DNS server address with the configured service and check the requested record.

</details>

## Lab notes

The VLAN labels and device counts come from the screenshot. The uploaded file matches the original byte for byte. Addressing, port assignments, routing, access policies and service availability still need testing in Packet Tracer.

For each test, record the source, destination, expected policy, observed result and first unexpected event. Include a guest-to-server test to check whether access matches the intended guest policy.

<details>
<summary>File size and SHA-256 checksum</summary>

`network_project2.pkt` · 166,875 bytes

SHA-256

```text
68ae4b51549fcfab503b02a6ae8db079b9ec42336fb7a72f136f29c23b48c580
```

</details>

---

[↑ Back to the overview](#from-tvm-to-kochi) · **[Nabeel N](https://github.com/Nabeel-N-tech)** · Junior Network Engineer
