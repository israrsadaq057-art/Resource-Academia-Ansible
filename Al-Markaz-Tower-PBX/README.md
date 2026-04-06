\# 📞 Al-Markaz Tower - Complete PBX Telephone System



\## Project Overview



Complete \*\*Private Branch Exchange (PBX)\*\* telephone system for a 5-floor residential tower with 20 apartments and 100+ residents.



\## What is PBX?



PBX is like a \*\*mini telephone company inside the building\*\*. It allows:

\- 📞 Free calls between apartments

\- 📞 One external phone line shared by everyone

\- 📞 Voicemail, call forwarding, auto-attendant

\- 📞 Emergency calls (112)



\## Project Statistics



| Item | Count |

|------|-------|

| Extensions | 100+ |

| Apartments | 20 |

| IP Phones | 100 units |

| Floors | 5 |

| Concurrent Calls | Up to 30 |



\## Technology Stack



| Component | Technology |

|-----------|------------|

| PBX Software | Asterisk / 3CX |

| Protocol | SIP (Session Initiation Protocol) |

| Transport | VoIP over VLAN 50 |

| Phones | Yealink IP Phones (PoE) |

| Network | Cisco Catalyst Switches |



\## Project Structure



````



Al-Markaz-Tower-PBX/

├── 01-diagrams/ # Network diagrams

│ └── 01-pbx-overview.html

├── 02-configuration/ # PBX config files

│ └── 01-asterisk-config.txt

├── 03-extension-plan/ # Extension numbers

│ └── extension-list.csv

├── 04-hardware-list/ # Equipment inventory

│ └── hardware-list.csv

├── 05-cabling/ # Cabling schedule

├── 06-documentation/ # User guides

└── 07-testing/ # Test plans



```



\## Extension Plan



| Floor | Extension Range | Apartments |

|-------|-----------------|------------|

| Floor 1 | 101-120 | 1A, 1B, 1C, 1D |

| Floor 2 | 201-220 | 2A, 2B, 2C, 2D |

| Floor 3 | 301-320 | 3A, 3B, 3C, 3D |

| Floor 4 | 401-420 | 4A, 4B, 4C, 4D |

| Floor 5 | 501-520 | 5A, 5B, 5C, 5D |

| Special | 100-103 | Reception, Security |



\## Key Features



\- ✅ \*\*Internal calls\*\* - Free between any extensions

\- ✅ \*\*External calls\*\* - Through SIP trunk from ISP

\- ✅ \*\*Voicemail\*\* - When nobody answers

\- ✅ \*\*Auto-attendant\*\* - "Please enter apartment number"

\- ✅ \*\*Call recording\*\* - For security (with consent)

\- ✅ \*\*Conference calls\*\* - Up to 10 participants

\- ✅ \*\*Call forwarding\*\* - To mobile or another extension

\- ✅ \*\*Emergency calls\*\* - Priority routing to 112



\## Network Requirements



| Requirement | Value |

|-------------|-------|

| VLAN | 50 (VoIP) |

| Subnet | 10.10.50.0/24 |

| QoS | DSCP EF (46) for voice |

| Bandwidth | 100 kbps per call |

| Jitter | < 30ms |

| Latency | < 150ms |

| Packet Loss | < 1% |



\## Quick Start



1\. Install Asterisk on Ubuntu/Debian server

2\. Copy configuration files to /etc/asterisk/

3\. Configure SIP trunk with your ISP

4\. Connect IP phones to PoE switches

5\. Test extensions and external calls



\## Links



\- \[Asterisk Documentation](https://www.asterisk.org/docs/)

\- \[3CX Documentation](https://www.3cx.com/docs/)

\- \[Yealink IP Phones](https://www.yealink.com/)



\## Engineer



\*\*Israr Sadaq\*\* (CCNA, CCNP)

\- GitHub: https://github.com/israrsadaq057-art

\- Location: Berlin, Germany



\## License



All Rights Reserved - Al-Markaz Tower, Islamabad

