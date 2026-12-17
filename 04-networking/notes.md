# Networking Learning Notes 🌐

These notes cover networking fundamentals, network devices, communication models, DNS, routing, subnetting, IP addressing, NAT, troubleshooting and cloud networking.

---

## 1. Introduction to Networking

Networking is the process of connecting devices so they can communicate and share information.

### Types of Networks

| Term | Meaning |
|---|---|
| LAN | Local Area Network. Connects devices within a limited geographical area, such as a home, office or building. |
| WAN | Wide Area Network. Connects networks over larger geographical areas. The internet is the largest example. |

### Network Devices

**Switch**

Connects devices within the same network and manages the flow of data within a Local Area Network (LAN).

A switch uses MAC addresses to forward frames to the correct devices.

**Router**

Directs traffic between different networks.

Routers use IP addresses and routing tables to determine where data needs to go.

**Firewall**

Protects a network from unauthorised access by monitoring and controlling incoming and outgoing network traffic based on security rules.

### Network Addressing

**IP Address**

An IP address is a logical address assigned to a device or network interface so it can communicate across a network.

There are two main versions:

- IPv4 – Uses 32 bits, normally written as four decimal numbers separated by dots. Example: `192.168.1.1`.
- IPv6 – Uses 128 bits and is written in hexadecimal. Example: `2001:db8::1`.

**MAC Address**

A MAC address is a link-layer address associated with a network interface. It is used to identify interfaces when communicating over a local network.

**Ports**

Ports act like numbered doors that help direct network communication to the correct application or service on a device.

For example:

- Port 80 – HTTP.
- Port 443 – HTTPS.
- Port 22 – SSH.
- Port 53 – DNS.

**Protocols**

Protocols are rules that determine how devices communicate over a network.

Two important transport protocols are TCP and UDP.

### TCP vs UDP

**TCP – Transmission Control Protocol**

- Connection-oriented.
- Establishes a connection using a three-way handshake.
- Provides reliable, ordered delivery of data.
- Retransmits data when necessary to help ensure it arrives.

**UDP – User Datagram Protocol**

- Connectionless.
- Does not establish a connection using a TCP-style handshake.
- Does not guarantee delivery or ordering.
- Has less communication overhead than TCP.

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | Delivery is not guaranteed |
| Maintains data order | Data order is not guaranteed |
| Uses a three-way handshake | No TCP-style handshake |
| More communication overhead | Less communication overhead |

---

## 2. OSI Model (Open Systems Interconnection)

The OSI Model provides a standard framework for understanding how devices, applications and network equipment communicate over a network.

It consists of seven layers.

Each layer has a different responsibility when data is transmitted across a network.

### The Seven OSI Layers

**Layer 7 – Application**

Provides network services that applications use to communicate.

This layer is not the application itself. Instead, it provides the network protocols and services used by applications.

Examples:
- HTTP
- HTTPS
- DNS
- SMTP

**Layer 6 – Presentation**

Ensures data is in a format that the receiving application can understand.

This layer can also handle:
- Data encryption and decryption.
- Data formatting.
- Data compression.

**Layer 5 – Session**

Responsible for establishing, managing and terminating communication sessions between applications.

It helps manage the communication between two systems.

**Layer 4 – Transport**

Responsible for communication between applications on different devices.

It handles:
- Segmentation of data.
- Reliable data transfer when using TCP.
- Data delivery and ordering.
- Communication using TCP or UDP.
- Port numbers.

**Layer 3 – Network**

Determines how data is sent to its destination across different networks.

It is responsible for:
- Logical addressing using IP addresses.
- Routing data between networks.
- Determining the next network destination.

Data at this layer is organised into packets.

An IP packet contains information such as:
- Source IP address.
- Destination IP address.
- Data being transmitted.

Routers operate primarily at this layer and use routing information to forward packets.

**Layer 2 – Data Link**

Responsible for transferring data between devices on the same local network.

It takes data and organises it into frames.

A frame is a structured package containing information needed to transfer data across a local network.

This layer involves node-to-node communication and uses MAC addresses to identify devices on the local network.

**Layer 1 – Physical**

Responsible for transmitting raw bits (1s and 0s) through a physical medium.

Examples include:
- Ethernet cables.
- Fibre-optic cables.
- Radio signals used by Wi-Fi.

This layer transmits the bits but does not determine which device should receive them. That responsibility is handled by higher layers, including the Data Link layer.

### OSI Model Revision Table

| Layer | Name | Main responsibility |
|---|---|---|
| 7 | Application | Network services used by applications. |
| 6 | Presentation | Data formatting, encryption and compression. |
| 5 | Session | Establishing and managing communication sessions. |
| 4 | Transport | End-to-end transport and port numbers. |
| 3 | Network | IP addressing and routing. |
| 2 | Data Link | Frames and MAC addressing on local networks. |
| 1 | Physical | Transmitting raw bits through a medium. |

### Data Units at Different Layers

| Layer | Data unit |
|---|---|
| Application, Presentation and Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

---

## 3. TCP/IP Model

The TCP/IP Model is a condensed version of the OSI Model.

It is used to understand how data travels across real-world networks, including the internet.

It consists of four layers.

### The Four TCP/IP Layers

**Layer 4 – Application**

Provides network services that applications use to communicate.

Examples include HTTP, HTTPS, DNS and SMTP.

This layer combines the Application, Presentation and Session layers of the OSI Model.

**Layer 3 – Transport**

Responsible for communication between applications on different devices.

It uses TCP or UDP to transport data.

This corresponds to Layer 4 of the OSI Model.

**Layer 2 – Internet**

Responsible for logical addressing and routing data across different networks using IP addresses.

This corresponds to Layer 3 of the OSI Model.

**Layer 1 – Network Access**

Responsible for transmitting data across the local network using network technologies such as Ethernet and Wi-Fi.

This combines the Physical and Data Link layers of the OSI Model.

### OSI vs TCP/IP

| OSI Model | TCP/IP Model |
|---|---|
| Layer 7 – Application | Application |
| Layer 6 – Presentation | Application |
| Layer 5 – Session | Application |
| Layer 4 – Transport | Transport |
| Layer 3 – Network | Internet |
| Layer 2 – Data Link | Network Access |
| Layer 1 – Physical | Network Access |

---

## 4. DNS (Domain Name System)

DNS translates domain names into IP addresses.

For example, when you enter a website address into your browser, DNS helps find the IP address associated with that domain.

This means users can access websites using easy-to-remember domain names instead of having to remember IP addresses.

### Name Servers

Name servers store, manage or help locate DNS information and respond to DNS queries.

There are two important types:

**1. Authoritative Name Server**

An authoritative name server holds the actual DNS records for a domain or zone.

It provides authoritative answers to queries about those records.

**2. Recursive DNS Resolver**

A recursive resolver queries other DNS servers on behalf of a client to find the requested DNS information.

It can also cache DNS results to speed up future queries.

### Zone Files

Zone files contain DNS information about a domain.

They store information used by authoritative name servers to answer DNS queries.

A zone file contains multiple resource records.

### Resource Records

Resource records are individual entries containing specific DNS information about a domain.

Different record types provide different information.

| Record | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address. |
| AAAA | Maps a domain name to an IPv6 address. |
| CNAME | Creates an alias that points to another domain name. |
| MX | Identifies the mail servers responsible for receiving emails for a domain. |
| TXT | Stores text information associated with a domain, often used for verification and email security. |

**A Record**

Maps a domain name to an IPv4 address.

Example:

```text
example.com -> 192.168.1.10
```

**AAAA Record**

Maps a domain name to an IPv6 address.

**CNAME Record**

Creates an alias that points to another domain name.

For example:

```text
www.example.com -> example.com
```

The DNS resolver then looks up the target domain's DNS records.

**MX Record**

Identifies which mail servers receive emails for a domain.

**TXT Record**

Allows domain administrators to add text information to DNS.

It is commonly used for domain verification and email security records such as SPF and DKIM.

### How DNS Works

DNS follows a hierarchy that helps resolvers locate the correct DNS information.

### DNS Hierarchy

**1. DNS Root Servers**

The root is at the top of the DNS hierarchy.

Root servers direct resolvers towards the appropriate Top-Level Domain (TLD) name servers.

**2. Top-Level Domain (TLD) Servers**

TLD servers provide information about the authoritative name servers responsible for domains under that extension.

Examples of TLDs include:
- `.com`
- `.org`
- `.co.uk`

**3. Authoritative Name Servers**

These hold the authoritative DNS records for the domain.

They provide the DNS information requested by the resolver.

**4. Domain / Zone / Zone File**

The zone contains the DNS records associated with a domain, such as A, AAAA, MX and TXT records.

### DNS Resolution Process

A simplified DNS lookup works as follows:

1. A user enters a domain name into their browser.
2. The computer checks its local DNS cache.
3. If the answer is not cached, the request is sent to a recursive DNS resolver.
4. The resolver contacts a root server if it needs to continue the lookup.
5. The root server directs the resolver towards the relevant TLD server.
6. The TLD server identifies the authoritative name server for the domain.
7. The resolver queries the authoritative name server.
8. The authoritative name server returns the requested DNS record.
9. The resolver returns the answer to the user's computer.

The resolver may cache the result so future lookups can be faster.

### Domain Registrar vs DNS Hosting Provider

**Domain Registrar**

A company that allows you to purchase and register a domain name.

**DNS Hosting Provider**

A company that hosts and manages your DNS records.

These services can be provided by different companies.

For example, you could purchase a domain through one registrar and manage its DNS records through another provider.

If you host DNS through AWS Route 53, you may need to update your domain registrar's name server settings to point towards the Route 53 name servers.

### DNS Commands

**`nslookup`**

Used to look up DNS information for a domain.

```bash
nslookup example.com
```

You can also query a particular record type:

```bash
nslookup -type=MX example.com
```

**`dig`**

Provides more detailed DNS lookup information.

```bash
dig example.com
```

To query a particular record:

```bash
dig MX example.com
```

**`/etc/hosts`**

A local file on Linux systems that maps hostnames to IP addresses.

It can be used to manually associate a domain name with an IP address on your own computer.

To edit the file using Nano:

```bash
sudo nano /etc/hosts
```

You need administrator permissions because this is a protected system file.

The entry format is:

```text
IP_ADDRESS DOMAIN_NAME
```

Example:

```text
127.0.0.1 example.com
```

This makes `example.com` resolve to your local machine on that computer.

---

## 5. Routing

Routing is the process of determining the best path for data to travel across a network so it reaches its destination.

Routers use routing tables to decide where packets should be forwarded.

A routing table contains information about available network destinations and where traffic should be sent.

### Types of Routing

**Static Routing**

Static routing involves manually setting a path for data to travel.

Characteristics:
- Routes are manually configured.
- They do not automatically adapt to network changes.
- They can be reliable and simple for smaller networks.
- They require manual updates if the network changes.

**Dynamic Routing**

Dynamic routing uses algorithms and routing protocols to determine the best path for data.

Characteristics:
- Routes can be updated automatically.
- It can adapt to network changes.
- It is useful for larger and more complex networks.
- Routers exchange routing information to identify available paths.

### Routing Protocols

Routing protocols automate the process of determining the best route for data to travel across a network.

They allow routers to exchange information about network destinations and available paths.

---

## 6. Subnetting

Subnetting is the process of dividing one large network into smaller, more manageable networks.

It helps organise networks and allows IP address ranges to be allocated more efficiently.

### CIDR (Classless Inter-Domain Routing)

CIDR is a method used for allocating IP addresses and routing IP packets.

It uses a slash followed by a number to represent how many bits belong to the network portion of an IP address.

Example:

```text
192.168.1.1/24
```

The `/24` means that the first 24 bits represent the network portion.

The remaining 8 bits represent the host portion.

### Understanding Binary

Binary is a number system that consists of only two digits:

- 0
- 1

A single binary number is called a bit.

An octet, also known as a byte, consists of 8 bits.

Example:

```text
10101010
```

Every binary position in an octet represents a power of 2, starting from the right-hand side.

### Binary Place Values

| Position | Power of 2 | Decimal value |
|---|---|---|
| 1 | 2⁰ | 1 |
| 2 | 2¹ | 2 |
| 3 | 2² | 4 |
| 4 | 2³ | 8 |
| 5 | 2⁴ | 16 |
| 6 | 2⁵ | 32 |
| 7 | 2⁶ | 64 |
| 8 | 2⁷ | 128 |

### Converting Binary to Decimal

To convert binary into decimal:

1. Start from the right-hand side.
2. Multiply each power-of-two position by its binary digit.
3. If the digit is 0, the result for that position is 0.
4. Add all the results together.

**Example:**

```text
101010 (Binary) = 42 (Decimal)
```

Working it out:

```text
(2⁰ × 0) = 1 × 0 = 0
(2¹ × 1) = 2 × 1 = 2
(2² × 0) = 4 × 0 = 0
(2³ × 1) = 8 × 1 = 8
(2⁴ × 0) = 16 × 0 = 0
(2⁵ × 1) = 32 × 1 = 32

2 + 8 + 32 = 42
```

### Converting Decimal to Binary

To convert a decimal number into binary, repeatedly divide the number by 2.

1. Divide the decimal number by 2.
2. Record the remainder.
3. Divide the result by 2 again.
4. Continue until the result is 0.
5. Read the remainders from bottom to top.

**Example: Converting 192 into Binary**

```text
192 / 2 = 96  Remainder 0
96 / 2  = 48  Remainder 0
48 / 2  = 24  Remainder 0
24 / 2  = 12  Remainder 0
12 / 2  = 6   Remainder 0
6 / 2   = 3   Remainder 0
3 / 2   = 1   Remainder 1
1 / 2   = 0   Remainder 1
```

Read the remainders from bottom to top:

```text
11000000
```

Therefore:

```text
192 = 11000000
```

### Converting an IP Address into Binary

An IPv4 address contains four octets.

Each octet is converted into an 8-bit binary number.

Example:

```text
192.168.1.1
```

The first octet is:

```text
192 = 11000000
```

The complete binary address is:

```text
192.168.1.1

11000000.10101000.00000001.00000001
```

---

## 7. Subnet Masks and IPv4 Addressing

A subnet mask identifies the network portion and host portion of an IPv4 address.

The network portion identifies which network an address belongs to.

The host portion identifies an individual address within that network.

### IPv4 Address Classes

Traditional IPv4 addressing used different classes to divide IP addresses into network and host portions.

| Class | Default Subnet Mask | CIDR |
|---|---|---|
| Class A | 255.0.0.0 | /8 |
| Class B | 255.255.0.0 | /16 |
| Class C | 255.255.255.0 | /24 |

Classful addressing is largely historical. Modern networks generally use CIDR to allocate address ranges more flexibly.

### Understanding CIDR

An IPv4 address contains 32 bits.

The CIDR number tells you how many of those bits belong to the network portion.

For example:

```text
192.168.1.0/24
```

This means:
- 24 network bits.
- 8 host bits.

### Calculating the Number of IP Addresses

To calculate the number of addresses in a traditional IPv4 subnet:

```text
32 - CIDR number = Host bits
```

Then:

```text
2 ^ Host bits = Total IP addresses
```

**Example:**

```text
192.168.1.0/24
```

Step 1: Calculate the host bits.

```text
32 - 24 = 8
```

Step 2: Calculate the total number of addresses.

```text
2⁸ = 256
```

Step 3: Calculate the traditionally usable host addresses.

```text
256 - 2 = 254
```

Two addresses are normally reserved:
- The first address is the network address.
- The last address is the broadcast address.

Therefore, a `/24` subnet has 256 total addresses and normally 254 usable host addresses.

**Note:** The minus-two rule applies to ordinary IPv4 subnets such as `/24`. Special cases such as `/31` point-to-point networks and `/32` single-host routes work differently.

### Network Address, Usable Addresses and Broadcast Address

For:

```text
192.168.1.0/24
```

| Address | Purpose |
|---|---|
| 192.168.1.0 | Network address |
| 192.168.1.1 | First usable IP address |
| 192.168.1.254 | Last usable IP address |
| 192.168.1.255 | Broadcast address |

The usable range is the addresses between the network address and broadcast address.

---

## 8. NAT (Network Address Translation)

NAT translates IP addresses as traffic passes through a network device, commonly a router or firewall.

It is commonly used to allow devices with private IP addresses to communicate with external networks using a public IP address.

For example, several devices in a home network can access the internet through one public IPv4 address.

### Types of NAT

**Static NAT**

Maps one private IP address to one public IP address.

```text
1 Private IP -> 1 Public IP
```

The mapping is fixed.

**Dynamic NAT**

Maps private IP addresses to public IP addresses from a pool of available public addresses.

```text
Private IPs -> Public IP pool
```

The public address assigned can vary depending on availability.

**PAT (Port Address Translation)**

Also known as NAT Overload.

Maps multiple private IP addresses to a single public IP address by using different port numbers to distinguish the connections.

```text
Multiple Private IPs
          |
          v
     One Public IP
   Different Port Numbers
```

PAT is commonly used in home and office networks.

### NAT Comparison

| Type | How it works |
|---|---|
| Static NAT | One private IP maps to one public IP. |
| Dynamic NAT | Private IPs are mapped to public IPs from a pool. |
| PAT | Multiple private IPs share one public IP using different port numbers. |

---

## 9. Networking Troubleshooting

Networking troubleshooting involves identifying and resolving problems that prevent devices or services from communicating correctly.

The best approach is to start with the basics, observe the issue and narrow down possible causes.

### `ping`

Used to test connectivity between devices.

```bash
ping example.com
```

It sends ICMP Echo Requests and checks whether responses are received.

Useful for checking basic network reachability.

**Note:** A device or firewall may block ICMP traffic, so a failed ping does not always mean the service or device is unavailable.

### `traceroute`

Used to track the path packets take towards their destination.

```bash
traceroute example.com
```

It displays the network hops between your device and the destination.

This can help identify where delays or routing problems may be occurring.

On some Linux systems, you may need to install the `traceroute` package first.

### `nslookup`

Used to identify DNS information associated with a domain name.

```bash
nslookup example.com
```

This helps determine whether a domain is resolving to an IP address.

### Troubleshooting Approach

When troubleshooting a networking issue:

1. Identify the problem and what is not working.
2. Check the device's network connection.
3. Check its IP address and network configuration.
4. Use `ping` to test basic connectivity.
5. Use `traceroute` to inspect the route towards a destination.
6. Use `nslookup` to check DNS resolution.
7. Narrow down the possible cause.
8. Test the solution to confirm the issue has been resolved.

---

## 10. Cloud Networking

Cloud networking involves managing and configuring networks within a cloud environment.

Traditional networking hardware, such as routers and switches, can be represented through virtualised networking services and software.

Cloud networking allows organisations to build and manage network infrastructure without needing to own all the physical hardware.

### Key Components of Cloud Networking

**VPC – Virtual Private Cloud**

A VPC is a logically isolated virtual network within a cloud provider.

It allows you to define your own network environment, including IP address ranges, subnets and routing.

**Subnets**

Subnets divide a VPC into smaller network sections.

They help organise resources and control how network traffic is routed.

**Gateways**

Gateways connect networks or provide paths for traffic to enter or leave a network.

For example, an Internet Gateway in AWS allows resources in a VPC to communicate with the internet when the relevant routing and security configuration permits it.

### AWS VPC Example

A simple AWS networking structure:

```text
                 Internet
                    |
                    |
             Internet Gateway
                    |
                    |
                   VPC
                    |
             Route Table
                    |
                    |
                  Subnet
                    |
                    |
                EC2 Instance
```

The route table determines where network traffic is sent.

The Internet Gateway provides a route between the VPC and the internet when configured appropriately.

---

## 11. Networking Revision Table

| Term / Command | Purpose |
|---|---|
| LAN | Local Area Network. |
| WAN | Wide Area Network. |
| Switch | Connects devices within a local network. |
| Router | Directs traffic between networks. |
| Firewall | Monitors and controls network traffic. |
| IP Address | Logical address used to identify a network interface. |
| MAC Address | Link-layer address associated with a network interface. |
| Port | Identifies a communication endpoint for an application or service. |
| Protocol | Rules governing network communication. |
| TCP | Connection-oriented transport protocol with reliable, ordered delivery. |
| UDP | Connectionless transport protocol without guaranteed delivery. |
| OSI Model | Seven-layer networking reference model. |
| TCP/IP Model | Four-layer networking model. |
| DNS | Translates domain names into IP addresses. |
| A Record | Maps a domain to an IPv4 address. |
| AAAA Record | Maps a domain to an IPv6 address. |
| CNAME Record | Creates an alias pointing to another domain name. |
| MX Record | Identifies mail servers for a domain. |
| TXT Record | Stores text information in DNS. |
| Authoritative Name Server | Provides authoritative DNS records for a zone. |
| Recursive Resolver | Finds DNS answers on behalf of a client. |
| Zone File | Contains DNS records for a zone. |
| Domain Registrar | Allows you to register a domain name. |
| DNS Hosting Provider | Hosts and manages DNS records. |
| `nslookup` | Looks up DNS information. |
| `dig` | Performs detailed DNS queries. |
| `/etc/hosts` | Locally maps hostnames to IP addresses. |
| Routing | Determines where network traffic should be forwarded. |
| Static Routing | Manually configured routes. |
| Dynamic Routing | Routes learned and updated using routing protocols. |
| CIDR | Represents network address ranges using prefix lengths. |
| Subnetting | Divides a larger network into smaller networks. |
| Subnet Mask | Identifies network and host portions of an IPv4 address. |
| NAT | Translates IP addresses as traffic passes through a network device. |
| Static NAT | Maps one private IP to one public IP. |
| Dynamic NAT | Uses a pool of public IP addresses. |
| PAT | Allows multiple private IPs to share a public IP using ports. |
| `ping` | Tests basic network reachability. |
| `traceroute` | Displays the route towards a destination. |
| VPC | Virtual Private Cloud. |
| Subnet | Smaller network section within a larger network. |
| Gateway | Provides a path between networks. |

---
