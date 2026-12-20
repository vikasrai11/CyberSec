# CyberSec — Offensive Security Automation Toolkit

A collection of Python tools built to automate common penetration testing tasks. For authorized security testing and educational use only.

## Tools

| Script | Description |
|--------|-------------|
| `network_scanner.py` | ARP-based network scanner that discovers live hosts on a subnet |
| `mac_changer.py` | Changes a network interface's MAC address |
| `MITM_attack.py` | ARP-spoofing man-in-the-middle proof-of-concept |
| `key_logger.py` | Keylogger PoC demonstrating input-capture risk |

## Requirements
- Python 3.x
- `scapy`, `pynput`

```bash
pip install scapy pynput
```

## Usage
```bash
python3 Scripts/network_scanner.py -i 192.168.1.0/24
python3 Scripts/mac_changer.py -i eth0 -m 00:11:22:33:44:55
```

## ⚠️ Disclaimer
These tools are for authorized testing and learning only. Using them against systems you do not own or have written permission to test is illegal. The author takes no responsibility for misuse.
