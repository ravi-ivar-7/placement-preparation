# Networking Interview Guide

## Table of Contents
1. [OSI Model & TCP/IP Stack](#osi-model--tcpip-stack)
2. [Protocols](#protocols)
3. [Network Devices](#network-devices)
4. [IP Addressing & Subnetting](#ip-addressing--subnetting)
5. [DNS](#dns)
6. [Load Balancing](#load-balancing)
7. [Security](#security)
8. [Performance & Troubleshooting](#performance--troubleshooting)
9. [Common Interview Questions](#common-interview-questions)

---

## OSI Model & TCP/IP Stack

### OSI 7 Layers (Bottom to Top)
1. **Physical** - Cables, signals, bits
2. **Data Link** - MAC addresses, switches, frames
3. **Network** - IP addresses, routers, packets
4. **Transport** - TCP/UDP, ports, segments
5. **Session** - Session management, authentication
6. **Presentation** - Encryption, compression, formatting
7. **Application** - HTTP, FTP, SMTP, DNS

### Mnemonic to Remember OSI Layers
**People Don't Need To See Professor Always**
- **P**hysical
- **D**ata Link
- **N**etwork
- **T**ransport
- **S**ession
- **P**resentation
- **A**pplication

### Quick Logic to Remember
- **Layers 1–2** (Physical, Data Link) → Hardware and local link
- **Layer 3** (Network) → Routing (IP)
- **Layer 4** (Transport) → Reliability (TCP/UDP)
- **Layers 5–7** (Session, Presentation, Application) → User-level functions

### TCP/IP Model (4 Layers)
1. **Network Access** (Physical + Data Link)
2. **Internet** (Network)
3. **Transport** (Transport)
4. **Application** (Session + Presentation + Application)

### Key Interview Points
- Data travels down the OSI layers on sender side, up on receiver side
- Each layer adds its own header (encapsulation)
- Understand which protocols operate at which layers

---

## Protocols

### TCP (Transmission Control Protocol)

**Characteristics:**
- **Connection-oriented**: Requires a 3-way handshake (SYN → SYN/ACK → ACK)
- **Reliable**: Ensures delivery with acknowledgments and retransmissions
- **Ordered**: Packets are reassembled in the correct order
- **Congestion control**: Adjusts speed based on network congestion
- **Flow control**: Prevents overwhelming the receiver
- **Stream-based**: Data flows as a continuous byte stream
- Slower than UDP due to overhead

**How TCP Works:**
1. Handshake creates a logical connection
2. Data is transmitted in segments
3. Receiver acknowledges received segments
4. Lost packets are retransmitted

**TCP Guarantees:**
- No loss
- No duplication
- In-order delivery

**3-Way Handshake (Connection Establishment):**
1. Client → Server: SYN
2. Server → Client: SYN-ACK
3. Client → Server: ACK

**4-Way Termination (Connection Closure):**
1. Client → Server: FIN
2. Server → Client: ACK
3. Server → Client: FIN
4. Client → Server: ACK

**When TCP Is Used:**
When accuracy and data integrity are critical:
- Web (HTTP/HTTPS)
- File transfers (FTP)
- Email (SMTP)
- Remote shell (SSH)
- Database connections
- Any application requiring guaranteed delivery

---

### UDP (User Datagram Protocol)

**Characteristics:**
- **Connectionless**: No handshake; sender transmits data without establishing a connection
- **Unreliable**: No acknowledgment, no retransmission, no guarantee of delivery
- **No ordering**: Packets may arrive out of order
- **No congestion control**: Faster, but can cause loss during heavy traffic
- **Lightweight**: Minimal header (8 bytes)
- Faster than TCP

**How UDP Works:**
1. Sender creates datagram
2. Datagrams are pushed onto the network immediately
3. Receiver may or may not receive them; no feedback to sender

**When UDP Is Used:**
UDP is preferred when speed matters more than reliability:
- Online games
- DNS queries
- Streaming (video/audio)
- VoIP calls
- Real-time telemetry
- Broadcast/multicast communication
- DHCP

### HTTP/HTTPS
**HTTP Methods:**
- GET - Retrieve data
- POST - Submit data
- PUT - Update/replace resource
- PATCH - Partial update
- DELETE - Remove resource
- HEAD - Get headers only
- OPTIONS - Describe communication options

**Status Codes:**
- 1xx - Informational
- 2xx - Success (200 OK, 201 Created, 204 No Content)
- 3xx - Redirection (301 Moved Permanently, 302 Found, 304 Not Modified)
- 4xx - Client Error (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found)
- 5xx - Server Error (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable)

**HTTPS:**
- HTTP over TLS/SSL
- Encrypts data in transit
- Uses port 443 (HTTP uses 80)
- Provides authentication, integrity, and confidentiality

### Other Important Protocols
- **FTP** - File Transfer Protocol (Port 21)
- **SSH** - Secure Shell (Port 22)
- **SMTP** - Simple Mail Transfer Protocol (Port 25)
- **DNS** - Domain Name System (Port 53)
- **DHCP** - Dynamic Host Configuration Protocol (Port 67/68)
- **ICMP** - Internet Control Message Protocol (ping, traceroute)

---

## Network Devices

### Router
- Operates at Layer 3 (Network)
- Forwards packets between different networks
- Uses IP addresses for routing decisions
- Maintains routing tables

### Switch
- Operates at Layer 2 (Data Link)
- Forwards frames within the same network
- Uses MAC addresses
- Creates separate collision domains

### Hub
- Operates at Layer 1 (Physical)
- Broadcasting device (sends data to all ports)
- Single collision domain
- Largely obsolete

### Gateway
- Operates at multiple layers
- Connects networks using different protocols
- Can perform protocol translation

### Firewall
- Controls incoming/outgoing network traffic
- Based on security rules
- Can be hardware or software

---

## IP Addressing & Subnetting

### IPv4
- 32-bit address (4 octets)
- Format: xxx.xxx.xxx.xxx (0-255)
- Total addresses: ~4.3 billion

**Classes:**
- Class A: 1.0.0.0 - 126.255.255.255 (Large networks)
- Class B: 128.0.0.0 - 191.255.255.255 (Medium networks)
- Class C: 192.0.0.0 - 223.255.255.255 (Small networks)
- Class D: 224.0.0.0 - 239.255.255.255 (Multicast)
- Class E: 240.0.0.0 - 255.255.255.255 (Reserved)

**Private IP Ranges:**
- 10.0.0.0 - 10.255.255.255 (Class A)
- 172.16.0.0 - 172.31.255.255 (Class B)
- 192.168.0.0 - 192.168.255.255 (Class C)

**Special Addresses:**
- 127.0.0.1 - Loopback
- 0.0.0.0 - Default route
- 255.255.255.255 - Broadcast

### IPv6
- 128-bit address (8 groups of 4 hex digits)
- Format: xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx
- Vastly larger address space
- No need for NAT
- Built-in IPSec support

### Subnetting
**CIDR Notation:** 192.168.1.0/24

**Common Subnet Masks:**
- /8 = 255.0.0.0 (16,777,214 hosts)
- /16 = 255.255.0.0 (65,534 hosts)
- /24 = 255.255.255.0 (254 hosts)
- /30 = 255.255.255.252 (2 hosts - point-to-point links)

**Subnetting Example:**
Network: 192.168.1.0/24
- Network Address: 192.168.1.0
- Broadcast Address: 192.168.1.255
- Usable Range: 192.168.1.1 - 192.168.1.254
- Total Hosts: 254

### NAT (Network Address Translation)
- Translates private IP to public IP
- Conserves public IP addresses
- Provides security (hides internal network)
- Types: Static NAT, Dynamic NAT, PAT (Port Address Translation)

---

## DNS

### What is DNS?
- Translates domain names to IP addresses
- Hierarchical distributed database
- Uses UDP port 53 (TCP for zone transfers)

### DNS Records
- **A Record** - Maps domain to IPv4 address
- **AAAA Record** - Maps domain to IPv6 address
- **CNAME** - Canonical name (alias)
- **MX** - Mail exchange server
- **NS** - Name server
- **TXT** - Text information
- **PTR** - Reverse DNS lookup
- **SOA** - Start of Authority

### DNS Resolution Process
1. User enters URL in browser
2. Browser checks local cache
3. If not found, queries DNS resolver (ISP)
4. Resolver checks its cache
5. If not found, queries root DNS server
6. Root server returns TLD server address
7. Resolver queries TLD server
8. TLD returns authoritative name server
9. Resolver queries authoritative server
10. Authoritative server returns IP address
11. Resolver caches and returns IP to browser

### DNS Caching
- Browsers cache DNS records
- OS caches DNS records
- DNS resolvers cache records
- TTL (Time To Live) determines cache duration

---

## Load Balancing

### What is Load Balancing?
- Distributes traffic across multiple servers
- Improves availability and reliability
- Prevents server overload

### Load Balancing Algorithms
1. **Round Robin** - Distributes requests sequentially
2. **Least Connections** - Routes to server with fewest active connections
3. **Least Response Time** - Routes to fastest responding server
4. **IP Hash** - Uses client IP to determine server
5. **Weighted Round Robin** - Servers assigned weights based on capacity
6. **Random** - Randomly selects server

### Types of Load Balancers
- **Layer 4 (Transport)** - Based on IP/Port, faster, less intelligent
- **Layer 7 (Application)** - Based on content, slower, more intelligent

### Health Checks
- Active: Load balancer probes servers periodically
- Passive: Monitors actual requests/responses

---

## Security

### SSL/TLS
**How it works:**
1. Client Hello (supported cipher suites)
2. Server Hello (chosen cipher, certificate)
3. Client verifies certificate
4. Key exchange
5. Encrypted communication begins

**SSL vs TLS:**
- TLS is the successor to SSL
- TLS 1.2 and 1.3 are current standards
- SSL is deprecated and insecure

### Firewalls
**Types:**
- Packet Filtering (Layer 3/4)
- Stateful Inspection (tracks connections)
- Application Layer (Layer 7)
- Next-Generation (NGFW)

**Rules:**
- Source/Destination IP
- Source/Destination Port
- Protocol
- Action (Allow/Deny)

### VPN (Virtual Private Network)
- Creates encrypted tunnel over public network
- Types: Site-to-Site, Remote Access
- Protocols: IPSec, SSL/TLS, L2TP, PPTP

### Common Security Threats
- **DDoS** - Distributed Denial of Service
- **Man-in-the-Middle (MITM)** - Intercepts communication
- **DNS Spoofing** - Returns fake DNS records
- **IP Spoofing** - Forges source IP address
- **Port Scanning** - Discovers open ports
- **Packet Sniffing** - Captures network traffic

### Security Best Practices
- Use HTTPS for all sensitive data
- Implement proper firewall rules
- Keep systems patched and updated
- Use strong authentication
- Encrypt data at rest and in transit
- Implement intrusion detection/prevention systems
- Regular security audits

---

## Performance & Troubleshooting

### Network Performance Metrics
- **Bandwidth** - Maximum data transfer rate
- **Throughput** - Actual data transfer rate
- **Latency** - Time for data to travel from source to destination
- **Jitter** - Variation in latency
- **Packet Loss** - Percentage of lost packets

### Common Tools
**ping:**
- Tests reachability
- Measures round-trip time
- Uses ICMP

**traceroute/tracert:**
- Shows path packets take
- Identifies where delays occur

**nslookup/dig:**
- DNS query tool
- Troubleshoots DNS issues

**netstat:**
- Displays network connections
- Shows listening ports
- Protocol statistics

**tcpdump/Wireshark:**
- Packet capture and analysis
- Deep packet inspection

**curl/wget:**
- HTTP request testing
- Downloads files

### Common Issues & Solutions

**High Latency:**
- Check network congestion
- Verify routing paths
- Check for packet loss
- Analyze intermediate hops

**Packet Loss:**
- Check cables and connections
- Verify switch/router health
- Check for congestion
- Analyze error rates

**DNS Issues:**
- Clear DNS cache
- Verify DNS server configuration
- Check DNS records
- Test with alternative DNS servers

**Connection Timeouts:**
- Verify firewall rules
- Check if service is running
- Verify correct port numbers
- Check for rate limiting

---

## Common Interview Questions

### Conceptual Questions

**1. What happens when you type a URL in the browser?**
1. Browser checks cache for DNS record
2. If not cached, DNS query to resolve domain to IP
3. Browser initiates TCP connection (3-way handshake)
4. Browser sends HTTP request
5. Server processes request and sends response
6. Browser renders the page
7. TCP connection closed (4-way handshake)

**2. TCP vs UDP - When to use each?**
- TCP: When reliability is critical (file transfer, emails, web browsing)
- UDP: When speed is more important than reliability (streaming, gaming, VoIP)

**3. What is the difference between HTTP and HTTPS?**
- HTTPS encrypts data using SSL/TLS
- HTTPS uses port 443, HTTP uses port 80
- HTTPS provides authentication and integrity
- HTTPS is required for secure transactions

**4. Explain the 3-way handshake**
- SYN: Client initiates connection
- SYN-ACK: Server acknowledges and agrees
- ACK: Client acknowledges, connection established

**5. What is a subnet mask?**
- Divides IP address into network and host portions
- Determines network size
- Used for routing decisions

**6. Difference between hub, switch, and router?**
- Hub: Layer 1, broadcasts to all ports
- Switch: Layer 2, forwards based on MAC addresses
- Router: Layer 3, forwards between networks using IP addresses

**7. What is ARP (Address Resolution Protocol)?**
- Resolves IP addresses to MAC addresses
- Operates at Layer 2
- Maintains ARP cache/table

**8. What is a MAC address?**
- Physical address of network interface
- 48 bits (6 octets)
- Unique identifier assigned by manufacturer
- Used at Data Link layer

**9. What is DHCP and how does it work?**
- Automatically assigns IP addresses to devices
- DORA process: Discover, Offer, Request, Acknowledge

**10. What is a CDN (Content Delivery Network)?**
- Distributed network of servers
- Caches content closer to users
- Reduces latency and server load
- Improves availability

### Troubleshooting Scenarios

**1. Website is slow - how do you troubleshoot?**
- Check network latency (ping)
- Verify DNS resolution time
- Test from different locations
- Check server response time
- Analyze network path (traceroute)
- Review server logs
- Check for high traffic/DDoS

**2. Can't access a website - troubleshooting steps?**
- Check internet connectivity
- Test DNS resolution (nslookup)
- Ping the server
- Check firewall rules
- Verify the service is running
- Test from another device/network
- Check if site is down for everyone

**3. High packet loss on network?**
- Check physical connections
- Verify switch/router health
- Look for network congestion
- Check for faulty network interface
- Analyze error counters
- Review QoS settings

### Design Questions

**1. Design a URL shortener**
- Hash function to generate short codes
- Database to store mappings
- Redirect service (HTTP 301/302)
- Load balancing for scalability
- Caching layer
- Analytics tracking

**2. How would you design a system to handle millions of requests?**
- Load balancing (multiple servers)
- Caching (Redis/Memcached)
- CDN for static content
- Database replication/sharding
- Asynchronous processing
- Rate limiting
- Auto-scaling

**3. How to ensure high availability?**
- Redundancy (multiple servers)
- Load balancing
- Health checks and failover
- Geographic distribution
- Database replication
- Regular backups
- Monitoring and alerts

---

## Quick Reference

### Port Numbers to Remember
- 20/21 - FTP
- 22 - SSH
- 23 - Telnet
- 25 - SMTP
- 53 - DNS
- 80 - HTTP
- 110 - POP3
- 143 - IMAP
- 443 - HTTPS
- 3306 - MySQL
- 5432 - PostgreSQL
- 6379 - Redis
- 27017 - MongoDB

### Key Formulas
- Number of hosts = 2^(host bits) - 2
- Number of subnets = 2^(subnet bits)
- Network address = All host bits 0
- Broadcast address = All host bits 1

### Interview Tips
1. Always explain your thought process
2. Draw diagrams when explaining concepts
3. Understand trade-offs between solutions
4. Know real-world applications
5. Be familiar with common troubleshooting tools
6. Understand both theory and practical applications
7. Stay updated with current networking trends
8. Practice subnetting calculations
9. Know security best practices
10. Be ready to discuss scaling and performance

---

## Additional Study Resources

### Practice Areas
- Set up a home lab with virtual machines
- Practice packet analysis with Wireshark
- Work through subnetting exercises
- Configure routers and switches (GNS3/Packet Tracer)
- Study network protocols in depth
- Review real-world network architectures
- Practice troubleshooting scenarios

### Important Concepts to Master
- OSI Model and protocol mapping
- TCP/IP deep dive
- Routing protocols (BGP, OSPF, RIP)
- Network security fundamentals
- IPv6 adoption and differences
- Software-Defined Networking (SDN)
- Network automation
- Cloud networking (AWS, Azure, GCP)
- Container networking (Docker, Kubernetes)
- WebSockets and HTTP/2, HTTP/3

---

Good luck with your networking interviews!