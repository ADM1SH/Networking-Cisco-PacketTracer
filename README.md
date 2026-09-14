# Cisco Packet Tracer Enterprise Network Simulation

[![Tool: Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco_Packet_Tracer-005073.svg?logo=cisco&logoColor=white)](https://www.netacad.com/)
[![Field: Computer Networks](https://img.shields.io/badge/Field-Networking-blue.svg)](https://en.wikipedia.org/wiki/Computer_network)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Enterprise campus network topology simulation and configuration built with Cisco Packet Tracer.

## Description
This project simulates a multi-tier enterprise network topology. It demonstrates VLAN segmentation, inter-VLAN routing (Router-on-a-Stick), dynamic IP addressing via DHCP relay agents, static and dynamic routing configurations, and access control lists (ACLs) to enforce network security policies.

### Architecture Features
* **VLAN Segmentation**: Logical separation of broadcast domains into Management, Faculty, Student, and Guest networks.
* **Inter-VLAN Routing**: Sub-interface encapsulation (`dot1Q`) on edge routers to facilitate secure traffic routing between distinct subnets.
* **DHCP Services**: Centralized DHCP server distribution with IP helper addresses configured across intermediate switch virtual interfaces (SVIs).
* **Security & Traffic Filtering**: Standard and extended Access Control Lists (ACLs) preventing unauthorized cross-segment access while maintaining internet gateway transit.

## Project Files
```text
Networking-Cisco-PacketTracer/
├── DataComm.pkt        # Cisco Packet Tracer complete topology and configuration
└── README.md           # Network design documentation
```

## Requirements
* Software: Cisco Packet Tracer (version 8.0, 8.1, or 8.2)
* Cisco NetAcad account to authenticate the simulator

## Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/ADM1SH/Networking-Cisco-PacketTracer.git
   cd Networking-Cisco-PacketTracer
   ```
2. Launch Cisco Packet Tracer on your computer.
3. Select `File -> Open` and choose `DataComm.pkt`.

## Usage & Verification
Once the topology is loaded:
1. Verify IP address assignment on end-user hosts via the Command Prompt tab:
   ```text
   ipconfig
   ```
2. Verify ICMP connectivity across subnets:
   ```text
   ping 192.168.10.1
   ping 192.168.20.10
   ```
3. Test Access Control Lists (ACLs) by attempting connections from unauthorized VLANs to restricted server endpoints.
4. Enter router CLI to view routing tables:
   ```text
   Router# show ip route
   Router# show ip interface brief
   Router# show vlan brief
   ```

## Support
Submit issues or topology questions to:
https://github.com/ADM1SH/Networking-Cisco-PacketTracer/issues

## Roadmap
* [x] Design multi-VLAN topology in Packet Tracer.
* [x] Configure Router-on-a-Stick sub-interfaces with IEEE 802.1Q encapsulation.
* [x] Implement DHCP pool allocation.
* [ ] Add OSPF multi-area dynamic routing configuration.

## Contributing
1. Fork the project.
2. Create your branch: `git checkout -b feature/ospf-routing`.
3. Save modified Packet Tracer file with clear device hostname labeling.
4. Open a Pull Request.

## Authors and Acknowledgment
* **Adam Anwar** (ADM1SH) - Network topology designer and configuration author.

## License
MIT License. See `LICENSE` for details.

## Project Status
Completed network engineering simulation. Maintained as an enterprise network architecture reference.
