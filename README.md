# SDN Real-Time Traffic Monitoring System (OpenFlow 1.3)

## Project Overview
This project implements a high-performance **Software-Defined Networking (SDN)** architecture using the **Ryu Controller** and **Mininet**.

It combines reactive learning switch logic with an asynchronous traffic monitoring engine. The system measures **real-time throughput and packet statistics** without introducing latency after initial flow installation.

> Developed as part of the **Orange Problem** curriculum at **PES University (EC Campus)**

---

## Architecture
The system follows the standard **three-tier SDN architecture**:

1. **Management Plane**
   - Python scripts defining monitoring policies

2. **Control Plane**
   - Ryu Controller handling:
     - `Packet_In` events  
     - `Flow_Mod` rule installation  

3. **Data Plane**
   - Open vSwitch (OVS) forwarding packets at line rate  

---

## Features
- **Dynamic MAC Learning**  
  Automatically maps MAC addresses to switch ports  

- **OpenFlow 1.3 Pipeline**  
  Multi-field matching:
  - Ingress Port  
  - Destination MAC  

- **Asynchronous Monitoring**  
  Background thread polls flow statistics every **5 seconds**

- **High Performance**  
  Efficient even in virtualized environments (Mac M2 / Parallels)

---

## Installation & Setup

### Prerequisites
- **OS**: Ubuntu 22.04 / 24.04  
- **Python**: 3.12+  
- **Tools**:
  - Mininet  
  - Open vSwitch (OVS)  
  - Ryu Controller  

---

## Execution Steps

### 1. Start the SDN Controller (Terminal 1)
```bash
ryu-manager monitor.py
```

### 2. Initialize the Network Topology (Terminal 2)
```bash
sudo mn -c
sudo mn --custom topo.py --topo mytopo --controller remote
```

---

## Evaluation & Testing

### 1. Connectivity Test (Reactive Learning)
```bash
mininet> h1 ping -c 4 h2
```

- First packet → triggers `Packet_In` (higher RTT)  
- Subsequent packets → hardware flow table (< 1 ms)

---

### 2. Throughput & Monitoring
```bash
mininet> h2 iperf -s &
mininet> h1 iperf -t 5 -c 10.0.0.2
```

- Ryu terminal logs real-time byte counts  
- Confirms monitoring thread is working  



---

## File Structure
```
.
├── monitor.py
├── topo.py
└── README.md
```

---

## Author
**Harshith R. Reddy**  
PES University, Electronic City Campus  

2nd Year B.Tech  
Computer Science and Engineering  

---

## Notes
- Clean Mininet before each run:
```bash
sudo mn -c
```
- Start controller before topology  
- Use separate terminals for clarity  

---

## Future Improvements
- Add web dashboard for live visualization  
- Extend to multi-switch topology  
- Integrate anomaly detection for traffic analysis  
