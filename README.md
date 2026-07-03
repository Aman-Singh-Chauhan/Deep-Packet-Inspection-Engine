# Deep Packet Inspection (DPI) Engine

A high-performance **C++17 Deep Packet Inspection (DPI) Engine** that analyzes offline network traffic from PCAP files, identifies applications using **TLS SNI** and **HTTP Host** inspection, applies rule-based filtering, and generates a filtered PCAP along with traffic statistics.

> Built to demonstrate systems programming, computer networking, multithreading, and modern C++ concepts.

---

## Features

- Parse PCAP files without external networking libraries
- Decode Ethernet, IPv4, TCP, UDP, DNS, HTTP, and TLS packets
- Extract TLS Server Name Indication (SNI)
- Identify popular applications (Google, YouTube, Facebook, GitHub, Netflix, etc.)
- Rule-based blocking using:
  - Source IP
  - Domain name
  - Application type
- Five-Tuple based flow tracking
- Multi-threaded packet processing pipeline
- Generate filtered PCAP output
- Display protocol and application statistics

---

## Tech Stack

- C++17
- STL
- Multithreading
- Mutex
- Condition Variables
- Hash Maps
- PCAP Binary Parsing
- CMake

---

## System Architecture

```
PCAP Input
     │
     ▼
Reader Thread
     │
     ▼
Load Balancer
     │
     ▼
Fast Path Threads
     │
     ▼
Packet Classification
     │
     ▼
Rule Engine
     │
     ▼
Filtered PCAP + Statistics
```

---

## Supported Protocols

- Ethernet
- IPv4
- TCP
- UDP
- DNS
- HTTP
- TLS

---

## Project Structure

```
include/
src/
generate_test_pcap.py
test_dpi.pcap
CMakeLists.txt
README.md
```

---

## Build

```bash
mkdir build
cd build

cmake ..
make
```

---

## Run

```bash
./dpi_engine test_dpi.pcap output.pcap
```

Example with blocking rules

```bash
./dpi_engine test_dpi.pcap output.pcap \
--block-app YouTube \
--block-domain facebook \
--block-ip 192.168.1.50
```

---

## Core Concepts Demonstrated

- Deep Packet Inspection
- Binary Protocol Parsing
- TLS SNI Inspection
- HTTP Host Extraction
- Flow Tracking
- Producer–Consumer Architecture
- Thread Synchronization
- Rule-Based Filtering
- High-Performance Packet Processing

---

## Future Improvements

- IPv6 Support
- HTTP/3 and QUIC Inspection
- Live Packet Capture
- REST API
- Web Dashboard
- Performance Benchmarking
- Machine Learning Based Traffic Classification

---

## Learning Outcomes

This project demonstrates practical knowledge of:

- Modern C++
- Computer Networks
- Operating Systems
- Concurrent Programming
- System Design
- Low-Level Packet Processing

---

## Author

**Aman Singh Chauhan**
