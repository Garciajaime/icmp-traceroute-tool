# 🌐 ICMP Traceroute Tool

A Python-based network diagnostic tool that implements **ICMP ping and traceroute functionality using raw sockets**, demonstrating low-level network programming and packet analysis.

## 🚀 Overview

This project extends a basic ICMP ping implementation to support **traceroute functionality** by sending packets with increasing TTL values and analyzing router responses along the path.

Developed as part of a computer networks course, this project focuses on understanding how real-world tools like `ping` and `traceroute` work under the hood.

## 💡 Key Features

- ICMP Echo Request/Reply implementation  
- Traceroute using incremental TTL values  
- Packet validation:
  - Sequence number  
  - Identifier  
  - Payload integrity  
- ICMP error handling:
  - Type 0 – Echo Reply  
  - Type 3 – Destination Unreachable  
  - Type 11 – Time Exceeded  
- Debug output comparing expected vs actual packet data  
- Network statistics:
  - Min / Max / Avg RTT  
  - Packet loss percentage  

## 🏗️ Technical Highlights

- Built using **raw sockets** in Python  
- Parsed and validated ICMP packet structure manually  
- Implemented **error code mapping** using structured data (dictionary lookup)  
- Simulated real traceroute behavior by tracking intermediate hops  

## 🛠️ Tech Stack

- Python 3  
- Socket programming  
- ICMP protocol  

## ▶️ Running the Program

```
bash
sudo python3 Traceroute.py
```

## Usage

- Uncomment `.sendPing()` in `main()` to run ping  
- Uncomment `.traceRoute()` in `main()` to run traceroute  

---

## 📌 Example Use Cases

- Trace route to external servers  
- Analyze network latency and packet loss  
- Understand routing behavior across networks  

---

## 📈 What I Learned

- How ICMP packets are structured and transmitted  
- How traceroute works at the protocol level  
- Handling network errors and timeouts  
- Working with low-level socket programming in Python  

---

## 🔮 Future Improvements

- Add CLI arguments instead of manual code changes  
- Improve output formatting (match real traceroute)  
- Add IPv6 support  
- Export results to file  

---

## 👨‍💻 Author

Abraham Garcia  
Computer Science Student 
