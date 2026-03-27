\# 📡 Optical Network Performance Analyzer



\## Complete Traffic Generation \& Analysis System for GPON/XGS-PON Networks



<div align="center">



!\[Python](https://img.shields.io/badge/Python-3.8+-blue.svg)

!\[GPON](https://img.shields.io/badge/GPON-XGS--PON-green.svg)

!\[Network](https://img.shields.io/badge/Network-Performance-orange.svg)

!\[Status](https://img.shields.io/badge/Status-Practice%20Project-yellow.svg)



</div>



\---



\## 📋 Project Status



> \*\*⚠️ NOTE: This is a PRACTICE / LEARNING project\*\*  

> Created as a personal learning exercise to understand optical network performance analysis, traffic generation, and GPON/XGS-PON technology.  

> \*\*Not a production system\*\* - for educational and portfolio purposes only.



\---



\## 👨‍💻 About the Author



\*\*Israr Sadaq\*\*  

Student Assistant - Optical Networks / Network Engineering  

\*\*Fraunhofer HHI Berlin\*\* | CCNA | CCNP



📍 Berlin, Germany



\---



\## 🎯 Project Purpose



This project was developed to:



| Goal | Description |

|------|-------------|

| ✅ Generate Traffic | Simulate realistic OLT traffic patterns |

| ✅ Measure Latency | Analyze network round-trip time |

| ✅ Calculate Jitter | Measure latency variation |

| ✅ Detect Packet Loss | Identify lost data packets |

| ✅ Monitor Optical Power | Track RX/TX power levels (dBm) |

| ✅ Analyze SNR | Measure Signal-to-Noise Ratio |

| ✅ Calculate BER | Bit Error Rate analysis |

| ✅ Signal Quality Score | Overall network health assessment |



\---



\---



\## 📊 Performance Metrics Explained



| Metric | Description | Normal Range | Unit |

|--------|-------------|--------------|------|

| \*\*Latency\*\* | Round-trip time for data packets | < 15 ms | milliseconds |

| \*\*Jitter\*\* | Variation in latency | < 2 ms | milliseconds |

| \*\*Packet Loss\*\* | Percentage of lost packets | < 0.5% | percentage |

| \*\*Bandwidth\*\* | Network throughput | 100-1000 | Mbps |

| \*\*RX Power\*\* | Received optical power | -18 to -8 | dBm |

| \*\*TX Power\*\* | Transmitted optical power | -5 to +5 | dBm |

| \*\*SNR\*\* | Signal-to-Noise Ratio | > 25 | dB |

| \*\*BER\*\* | Bit Error Rate | < 1e-10 | ratio |

| \*\*Quality Score\*\* | Overall network health | > 80% | percentage |



\---



\## 📡 Supported Technologies



| Technology | Downstream | Upstream | Applications |

|------------|------------|----------|--------------|

| \*\*GPON\*\* | 2.5 Gbps | 1.25 Gbps | Residential broadband |

| \*\*XGS-PON\*\* | 10 Gbps | 10 Gbps | Business, 5G backhaul |

| \*\*NG-PON2\*\* | 40 Gbps | 40 Gbps | Future networks |

| \*\*Ethernet\*\* | 1-10 Gbps | 1-10 Gbps | Enterprise, Data center |



\---



\## 📁 Project Structure



```



Optical-Performance-Analyzer/

│

├── traffic\_generator/

│ └── olt\_traffic.py # OLT traffic simulation

│

├── analyzer/

│ └── performance\_analyzer.py # Performance metrics analysis

│

├── dashboard/

│ └── performance\_dashboard.html # Real-time monitoring dashboard

│

├── config/ # Configuration files

├── logs/ # Operation logs

├── reports/ # Generated test reports

├── alerts/ # Alert history

└── README.md # This file

&#x20;



