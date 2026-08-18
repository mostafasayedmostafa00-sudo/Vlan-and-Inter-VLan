# Enterprise VLAN & Inter-VLAN Routing Lab

A Cisco Packet Tracer lab demonstrating **VLAN segmentation, 802.1Q trunking, and Inter-VLAN Routing using Router-on-a-Stick** with a Multilayer Switch and two access switches.

## 📌 Project Overview

This lab simulates a small enterprise network with two departments:

- **ENG (Engineering)** — VLAN 10
- **SALES** — VLAN 20
- **Native VLAN** — VLAN 199

The network uses a **Cisco 3560 Multilayer Switch** as the central switching device, two Cisco 2960 access switches, and a Cisco 2811 router.

The router provides the default gateways for both VLANs through **802.1Q subinterfaces**.

---

## 🏗️ Network Topology

```text
                         ┌─────────────────┐
                         │   Cisco 2811    │
                         │     Router      │
                         │                 │
                         │ Fa0/0           │
                         │  .10 → 10.10.10.1
                         │  .20 → 10.10.20.1
                         └────────┬────────┘
                                  │
                             802.1Q Trunk
                                  │
                         ┌────────▼────────┐
                         │  Cisco 3560     │
                         │ Multilayer SW   │
                         └───────┬─┬───────┘
                                 │ │
                         Trunk   │ │   Trunk
                                 │ │
                    ┌────────────┘ └────────────┐
                    │                           │
             ┌──────▼──────┐             ┌──────▼──────┐
             │   Switch0   │             │   Switch1   │
             │   2960      │             │    2960     │
             └──┬──┬──┬───┘             └──┬──┬──┬───┘
                │  │  │                      │  │  │
              ENG1 ENG2 SALES3             SALES1 SALES2 ENG3
```

---

## 🌐 IP Addressing

| Device | Department | VLAN | IP Address | Default Gateway |
|---|---|---:|---|---|
| ENG1 | Engineering | 10 | 10.10.10.10/24 | 10.10.10.1 |
| ENG2 | Engineering | 10 | 10.10.10.11/24 | 10.10.10.1 |
| ENG3 | Engineering | 10 | 10.10.10.12/24 | 10.10.10.1 |
| SALES1 | Sales | 20 | 10.10.20.11/24 | 10.10.20.1 |
| SALES2 | Sales | 20 | 10.10.20.10/24 | 10.10.20.1 |
| SALES3 | Sales | 20 | 10.10.20.12/24 | 10.10.20.1 |

### VLANs

| VLAN | Name | Purpose |
|---:|---|---|
| 10 | ENG | Engineering department |
| 20 | SALES | Sales department |
| 199 | native | Native VLAN for trunk links |

---

## 🔌 Switch Port Configuration

### Switch0

| Port | Connected Device | Mode | VLAN |
|---|---|---|---:|
| Fa0/1 | ENG1 | Access | 10 |
| Fa0/2 | ENG2 | Access | 10 |
| Fa0/3 | SALES3 | Access | 20 |
| Gi0/1 | Multilayer Switch | Trunk | 10, 20, 199 |

### Switch1

| Port | Connected Device | Mode | VLAN |
|---|---|---|---:|
| Fa0/1 | SALES1 | Access | 20 |
| Fa0/2 | SALES2 | Access | 20 |
| Fa0/3 | ENG3 | Access | 10 |
| Gi0/2 | Multilayer Switch | Trunk | 10, 20, 199 |

### Multilayer Switch

| Port | Connected Device | Mode |
|---|---|---|
| Fa0/1 | Router | Trunk |
| Gi0/1 | Switch0 | Trunk |
| Gi0/2 | Switch1 | Trunk |

---

## 🔀 Inter-VLAN Routing

This lab uses **Router-on-a-Stick**.

The physical interface `Fa0/0` on the router does not have an IP address. Instead, VLAN-specific subinterfaces are created.

### VLAN 10

```cisco
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
```

### VLAN 20

```cisco
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
```

The router therefore acts as the default gateway for both VLANs:

```text
VLAN 10 → 10.10.10.1
VLAN 20 → 10.10.20.1
```

---

## 🛠️ Key Configuration Concepts

### Create VLANs

```cisco
vlan 10
 name ENG

vlan 20
 name SALES

vlan 199
 name native
```

### Configure an Access Port

Example:

```cisco
interface fa0/1
 switchport mode access
 switchport access vlan 10
```

### Configure a Trunk

```cisco
interface gi0/1
 switchport mode trunk
 switchport trunk native vlan 199
```

### Router-on-a-Stick

```cisco
interface fa0/0
 no ip address
 no shutdown

interface fa0/0.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0

interface fa0/0.20
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
```

---

## 🔍 Verification Commands

### VLAN Verification

```cisco
show vlan brief
```

### Trunk Verification

```cisco
show interfaces trunk
```

### Interface Status

```cisco
show ip interface brief
```

### Router Configuration

```cisco
show running-config interface fa0/0
```

### Connectivity Testing

Test communication within the same VLAN:

```text
ENG1 → ENG2
10.10.10.10 → 10.10.10.11
```

Test communication between different switches but the same VLAN:

```text
ENG1 → ENG3
10.10.10.10 → 10.10.10.12
```

Test Inter-VLAN communication:

```text
ENG1 → SALES2
10.10.10.10 → 10.10.20.10
```

---

## 🎯 Learning Objectives

By completing this lab, the following networking concepts are practiced:

- VLAN creation and segmentation
- Access port configuration
- 802.1Q trunking
- Native VLAN configuration
- VLAN propagation across switches
- Router-on-a-Stick
- Inter-VLAN Routing
- Default gateway configuration
- Cisco IOS verification commands
- Basic Layer 2/Layer 3 troubleshooting

---

## 🧪 Troubleshooting Approach

When connectivity fails, troubleshoot layer by layer:

1. **Check the PC IP address and default gateway**
2. **Verify the access port VLAN**
3. **Verify VLAN existence with `show vlan brief`**
4. **Verify trunk status with `show interfaces trunk`**
5. **Check that the required VLANs are allowed and active**
6. **Verify router subinterfaces**
7. **Verify subinterface status with `show ip interface brief`**
8. **Test the default gateway**
9. **Test same-VLAN connectivity**
10. **Test Inter-VLAN connectivity**

This approach helps identify exactly where the packet stops instead of changing configurations randomly.

---

## 📁 Project Files

The main Packet Tracer topology is included in this repository:

```text
.
├── README.md
└── *.pkt
```

> Open the `.pkt` file using Cisco Packet Tracer to inspect and test the complete topology.

---

## 🚀 Future Improvements

Possible extensions for this lab:

- Configure SSH on network devices
- Add DHCP services
- Add DNS and HTTP servers
- Implement ACLs between departments
- Configure STP and EtherChannel
- Add HSRP for gateway redundancy
- Add OSPF between routers
- Add network management and security controls

---

## 👨‍💻 Author

**Mostafa Sayed**

Networking & Cybersecurity Enthusiast

Focused on:
- Cisco Networking
- Network Security
- System Administration
- SOC / Blue Team

---

## 📚 Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- VLANs
- IEEE 802.1Q
- Router-on-a-Stick
- Inter-VLAN Routing
- Cisco 2960 Switch
- Cisco 3560 Multilayer Switch
- Cisco 2811 Router
# Vlan-and-Inter-VLan
