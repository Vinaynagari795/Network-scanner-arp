# Network Scanner ARP

## Description

A Python-based ARP network scanner that discovers active hosts on a local network and displays their IP addresses, MAC addresses, and hostnames.

## Features

- ARP-based host discovery
- MAC address identification
- Hostname resolution
- Multi-threaded scanning
- CIDR network support
- Simple command-line interface

## Technologies Used

- Python 3
- Scapy
- Socket Programming
- Threading
- IP Address Module

## Installation

```bash
git clone https://github.com/Vinaynagari795/Network-scanner-arp.git
cd Network-scanner-arp
```

## Requirements

```bash
pip install scapy
```

## Usage

```bash
sudo python3 network_scanner.py
```

Example:

```text
Enter network ip address: 192.168.56.0/24
```

## Sample Output

```text
IP                 MAC                    Hostname
----------------------------------------------------------------------
192.168.56.101     08:00:27:aa:bb:cc      metasploitable
192.168.56.102     08:00:27:dd:ee:ff      kali
```

## Skills Demonstrated

- Network Discovery
- ARP Scanning
- Host Enumeration
- Python Automation
- Multithreading
- Network Security Fundamentals

## Project Structure

```text
Network-scanner-arp/
├── network_scanner.py
└── README.md
```

## Disclaimer

This project was developed for educational purposes and authorized security testing only.

## Author

**Vinay Nagari**  
CEH | OSCP | CPENT
