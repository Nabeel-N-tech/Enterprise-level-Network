# Enterprise Network Lab

<img src="./assets/network.svg" width="100%" alt="Cisco Packet Tracer network lab">

[Download the lab](https://raw.githubusercontent.com/Nabeel-N-tech/Enterprise-level-Network/main/network_project2.pkt) · [Back to Nabeel’s profile](https://github.com/Nabeel-N-tech)

Open `network_project2.pkt` in Cisco Packet Tracer using **File → Open**. Save a working copy before changing device settings. Start in the **Logical** workspace and allow the links to settle in **Realtime** mode.

## Follow one packet

1. Pick two endpoints that should be able to communicate. Record the device names, IP addresses, masks and default gateways. On a simulated PC, use **Desktop → IP Configuration** or **Command Prompt →** `ipconfig /all`.
2. Use the addresses and masks to decide whether the destination is on the local subnet. For a remote destination, identify the source gateway and check that the destination has a return path.
3. Switch to **Simulation** mode. Filter the event list to **ARP** and **ICMP**. From the source PC, run `ping` followed by the destination IPv4 address.
4. Use **Capture/Forward** to step through the events. Open a packet to inspect the inbound and outbound PDU details. With an empty ARP cache, look for the MAC address of the destination on a local path or the gateway on a routed path.
5. Repeat the ping after address resolution. If it fails, record the last device that received the packet and check whether the echo request or the reply stopped there.

## Troubleshooting by symptom

Use the checks that match the devices and features in the open lab. Command support varies by simulated device.

| Symptom | Where to look | What to check |
| --- | --- | --- |
| Link stays down | Connected interfaces | Use `show ip interface brief` to check interface and protocol state. Confirm the cable endpoints. |
| Local hosts cannot reach each other | Host settings and switch | Compare subnet masks and check access ports with `show vlan brief`. Look for learned source addresses with `show mac address-table`. |
| Connectivity fails across switches | Inter-switch link | If the design uses a trunk, compare `show interfaces trunk` at both ends for the required VLAN. |
| Gateway responds but remote host does not | Routing devices | Use `show ip route` in both directions. Check the destination host’s gateway and any applicable traffic policy. |
| IP works but a hostname fails | Client and DNS service | Compare the client’s DNS server address with the configured service and check the requested record. |

## Recording a test

For each path, note the source, destination, intended behavior, observed result and the first unexpected event. A blocked path can be correct when the design requires isolation. Confirm the intended policy before treating a failed ping as a fault.

**Verification status** — The original file was checked for byte integrity. The device inventory, addressing, routing, Packet Tracer version and connectivity results have not been independently verified in the simulator. The steps above are a review guide.

## File integrity

`network_project2.pkt` · 166,875 bytes

SHA-256

```text
68ae4b51549fcfab503b02a6ae8db079b9ec42336fb7a72f136f29c23b48c580
```
