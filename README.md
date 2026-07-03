# Networking-for-Cloud-Engineers
Complete Networking Fundamentals for Cloud Engineering, DevOps, and Cybersecurity


# Networking Fundamentals for Cloud Engineers

## Topics Covered

### OSI Model
1. Physical Layer
2. Data Link Layer
3. Network Layer
4. Transport Layer
5. Session Layer
6. Presentation Layer
7. Application Layer

---

### TCP/IP Model
- Application Layer
- Transport Layer
- Internet Layer
- Network Access Layer

---

### Common Protocols

| Protocol | Port | Purpose |
|-----------|------|---------|
| HTTP | 80 | Web Traffic |
| HTTPS | 443 | Secure Web Traffic |
| SSH | 22 | Remote Login |
| DNS | 53 | Domain Name Resolution |
| DHCP | 67/68 | IP Address Assignment |
| FTP | 21 | File Transfer |
| SMTP | 25 | Sending Emails |
| POP3 | 110 | Receiving Emails |
| IMAP | 143 | Email Synchronization |

---

### Networking Concepts
- IPv4
- Public IP
- Private IP
- CIDR
- Subnetting
- NAT
- Routing
- Firewalls
- VPN
- Load Balancers

---

### AWS Networking

- Amazon VPC
- Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Network ACLs
- VPC Peering
- Transit Gateway
- AWS Direct Connect
- AWS PrivateLink
- Site-to-Site VPN
- AWS Network Firewall

---

## Learning Goal

Build strong networking fundamentals for Cloud Engineering, DevOps, and Cybersecurity careers.


#  Day 1: Understanding the OSI Model (Open Systems Interconnection Model)

*  Introduction :-

The **OSI (Open Systems Interconnection) Model** is a conceptual framework that explains how data travels from one computer to another over a network. It divides the communication process into **7 layers**, where each layer performs a specific task.

Understanding the OSI model is one of the most important networking fundamentals for:

* 🌐 Networking
* ☁️ Cloud Computing (AWS, Azure, GCP)
* 🔐 Cybersecurity
* 🚀 DevOps
* 💻 System Administration

---

* 🧠 What is the OSI Model?

The OSI Model was developed by the **International Organization for Standardization (ISO)** to standardize network communication between different systems.

Instead of sending data directly, the OSI model processes it through **seven layers**, each responsible for a unique function.

```
+----------------------+
| 7. Application       |
+----------------------+
| 6. Presentation      |
+----------------------+
| 5. Session           |
+----------------------+
| 4. Transport         |
+----------------------+
| 3. Network           |
+----------------------+
| 2. Data Link         |
+----------------------+
| 1. Physical          |
+----------------------+
```

---

* Memory Trick

Remember the layers with this sentence:

> All People Seem To Need Data Processing

| Word       | Layer        |
| ---------- | ------------ |
| All        | Application  |
| People     | Presentation |
| Seem       | Session      |
| To         | Transport    |
| Need       | Network      |
| Data       | Data Link    |
| Processing | Physical     |

---

* Layer 7 – Application Layer :-

* Definition :-

The Application Layer is the closest layer to the user. It provides network services that applications use to communicate over the Internet.

It does **not** refer to the application itself but to the services that support it.

* Responsibilities :-

* Web browsing
* Email services
* File transfers
* Remote login
* Domain name lookup

* Common Protocols :- 

* HTTP
* HTTPS
* FTP
* SMTP
* POP3
* IMAP
* DNS
* SSH
* Telnet

 Example :- 

When you type:


https://www.google.com


your browser sends the request through the Application Layer.



* Layer 6 – Presentation Layer

 Definition :-
The Presentation Layer prepares data before it is sent across the network.

* Responsibilities:-

* Data Translation
* Encryption
* Decryption
* Compression
* Decompression

 Examples :-

* SSL/TLS Encryption
* JPEG Images
* PNG Images
* MP3 Audio
* MP4 Videos

 Real-Life Example :- 
Like a translator converting one language into another so both people understand each other.



*  Layer 5 – Session Layer :-

*definition :-
The Session Layer establishes, manages, and terminates communication sessions between two devices.

* Responsibilities  :- 

* Session establishment
* Session maintenance
* Session synchronization
* Session termination

* Example :-

A Zoom or Microsoft Teams meeting:

1. Start Meeting
2. Keep Meeting Active
3. End Meeting



* Layer 4 – Transport Layer :- 

* Definition :-
The Transport Layer ensures reliable and complete delivery of data.

*Responsibilities :-

* Segmentation
* Reassembly
* Error Recovery
* Flow Control
* Reliable Delivery

* Protocols :-

* TCP :-

* Reliable
* Error checking
* Ordered delivery
* Used for:

  * Banking
  * Email
  * Login systems
  * HTTPS

* UDP :- 

* Faster
* No error checking
* Best for:

  * Gaming
  * Live Streaming
  * Voice Calls
  * Video Calls

* Common Port Numbers

| Port  | Service |
| ----- | ------- |
| 20/21 | FTP     |
| 22    | SSH     |
| 25    | SMTP    |
| 53    | DNS     |
| 80    | HTTP    |
| 110   | POP3    |
| 143   | IMAP    |
| 443   | HTTPS   |



* Layer 3 – Network Layer

 Definition :-

The Network Layer determines the best path for data to travel between networks.

 Responsibilities :- 
* Routing
* Logical Addressing
* Path Selection

*Layer 2 – Data Link Layer

* Definition :-

The Data Link Layer provides reliable communication between devices connected to the same network.

* Responsibilities

* MAC Addressing
* Frame Creation
* Error Detection
* Flow Control

* Device :-
* Switch

* Uses:-
* MAC Address

Example:

```
00:1A:2B:3C:4D:5E
```

*Protocols :-

* Ethernet
* PPP



* Layer 1 – Physical Layer

*Definition :-

The Physical Layer is responsible for transmitting raw binary bits through the communication medium.

* Responsibilities

* Signal Transmission
* Electrical Signals
* Optical Signals
* Radio Waves

* Devices :-

* Hub
* Repeater
* Cables
* Fiber Optics
* Connectors

* Data

101101001011001


These bits travel through cables or wireless signals.


* Protocol Data Units (PDU)

| Layer        | PDU                            |
| ------------ | ------------------------------ |
| Application  | Data                           |
| Presentation | Data                           |
| Session      | Data                           |
| Transport    | Segment (TCP) / Datagram (UDP) |
| Network      | Packet                         |
| Data Link    | Frame                          |
| Physical     | Bits                           |



*  Network Devices by Layer

| Layer       | Device                   |
| ----------- | ------------------------ |
| Physical    | Hub, Repeater            |
| Data Link   | Switch, Bridge           |
| Network     | Router                   |
| Transport   | Firewall, Load Balancer  |
| Application | Proxy Server, Web Server |

---

* Encapsulation Process

As data moves from the top layer to the bottom layer, every layer adds its own header.

```
Application
      ↓
Presentation
      ↓
Session
      ↓
Transport → Segment
      ↓
Network → Packet
      ↓
Data Link → Frame
      ↓
Physical → Bits
```

The receiving computer removes these headers in reverse order. This process is called **Decapsulation**.

---

*  Real-World Example :- 

1. Browser creates an HTTP request.
2. TLS encrypts the request.
3. Session is established.
4. TCP divides data into segments.
5. IP adds source and destination addresses.
6. Ethernet creates a frame with MAC addresses.
7. The Physical Layer sends bits through cables or Wi-Fi.

The server performs the reverse process and sends the webpage back.

---

* Why the OSI Model Matters :- 

The OSI model helps professionals:

* Troubleshoot network problems
* Design scalable networks
* Configure routers and switches
* Build cloud infrastructure
* Secure applications and networks
* Understand packet flow

*  Key Takeaways :-

* The OSI Model contains 7 layers
* Every layer performs a unique responsibility.
* Data travels from Application → Physical while sending.
* Data travels from Physical → Application while receiving.
* Understanding the OSI Model is essential for networking, cloud computing, cybersecurity, and DevOps.


⭐ Connect With Me 
I'm currently learning Cloud Computing, DevOps, Networking, Python, and AI/ML** while documenting my journey publicly.

If you found this repository helpful, feel free to ⭐ star it and connect with me!
