## Networking

# Intro to Networking

- LAN - Local Area Network.
- WAN - Wide Area Network.
- Switch - Connects devices within the same network & managing data flow within a LAN.
- Router - Direct traffic between networks. Connect different networks to other networks.
- Firewall - Protects network from unauthorised access & monitor and control incoming and outgoing network traffic.
- IP Address - Unique identifiers for devices on a network. (IPv4 & IPv6).
- MAC Address - Physical address of a device.
- Ports - Doors on a network for a specific type of communication.
- Protocols - Rules that tell devices how to communicate over a network.
- TCP - connection-orientated, requires "handshake", ensure all data is received.
- UDP - Opposite of TCP

--- 

## OSI (Open System Interconnection) Model

- OSI Model provides a standard set of rules that allow devices, applications and network equipment to communicate with each other over a network.

--- 

1-7 Layers - 

- Layer 7: Application - Provides network services that applications use to communicate. Tis layer isn't the application itself but provides the network protocols and services of the that application.

- Layer 6: Presentation - Ensures the data is in a format that the receiving application can understand. This Layer also handles encryption, encrypting and decrypting the data to protect the data from unauthorised people.

- Layer 5: Session - Responsible for establishing, managing & termination communication sessions between applications.

- Layer 4: Transport - Responsible for reliable data transfer ensuring the data arrives safely and in the right sequence. This layer used TCP or UDP.

- Layer 3: Network - Determines how data is sent to the recipient and where the data needs to go across different networks and the best path to send the data. Data at this layer is organised into packets which contains source IP address, destination IP address & data being transmitted. This uses IP addresses to identify the source and destination of the data. IP address is a logical address assigned to a device or a network interface so it can communicate across networks. Routers are used for routing the best path for data to travel across networks.

- Layer 2: Data Link - Responsible for transferring data between devices on the same local network. Takes data and transfers it into a frame. frame is a structured package that contains information that is needed to transfer data across a local network. This layer involves a node to node transfer which directs the frames to the correct recipient for the data. The recipient is identified through the MAC address of the device on the local network.

- Layer 1: Physical - Takes data and sends it as raw bits through a physical medium like Wi-Fi signals or cables. This layer does not identify which device should receive the data but Layer 2 resolves this issue.

---

## TCP/IP Model - condensed version of the OSI model. 

- Layer 4: Application - Provides network services that applications use to communicate.

- Layer 3: Transport - Responsible for reliable data transfer ensuring the data arrives safely and in the right sequence. This layer used TCP or UDP.

- Layer 2: Internet - Responsible for logical addressing and routing data across different networks using IP addresses.

- Layer 1: Network Access - condensed format of layer 1 & 2 of the OSI Model.

---

## DNS (Domain Name Servers)

- Translates domain names into IP addresses 
- Name Servers - loads DNS settings & configurations, respond to client queries or other servers about domain names. 2 types of servers, Authoritative and Recursive. Authoritative Name Servers hold the actual DNS records and provide the definitive answer for the IP address for the domain name. Recursive Name Servers query other name servers on behalf of client to find the correct DNS record. They can also cache searches to speed up future queries. 
- Zone files - Stored inside Name Servers, contain information about the domain. Help Name Servers answer queries about how to get to a domain if the Name Server doesn't know the name directly. Also organise DNS information in a readable and managed way.
- Resource Records - Multiple Resource Records make up a Zone File. Each record contains specific information about the hosts, Name Servers & other various information.
- A & AAAA Records - A = Domain name mapped to an IPv4 address. AAAA = Domain name mapped to an IPv6 address.
- CNAME Records - Aliases of domain names pointing the alias to the same IP address.
- MX Records - Mail Server responsible for receiving emails for a domain.
- TXT Records - Allows Domain Admins to insert any text into the DNS.

---

## How DNS works 

- DNS Hierarchy - (TOP) DNS Root: this stores high level info on the TLD. Directs the DNS Revolver towards the correct TLD -> Top Level Domain (TLD): Contains info on the extensions at the end of domain names like .com. TLD directs the resolved towards the Authoritative Nave Server. -> Authoritative Name Servers: This holds the actual DNS records and holds DNS information about the domains. -> Domain/Zone/Zone File: This contains the DNS records associated with that zone like A or AAAA.  (BOTTOM).
- DNS Process - Request. -> DNS Resolves checks OS cache, if not there then request moves to the Root Server where the Root Server tells the Resolver to check the TLD Server. -> The TLD server identifies which Authoritative Name Server has the requested information and tells the Resolver to go there. -> Authoritative Name Server has the information and is given to the resolver which returns it back to the user.
- Domain Registar - Allows you to purchase and register a domain name.
- DNS Host Provider - A company that hosts and manages you DSN Records.
- If you Purchase a domain and host it through AWS, you would need to provide the Name Server the information of where the DNS Zone is already hosted.
- nslookup - Information on specified DNS records.
- dig - Same as nslookup but with more detail.
- /etc/host files - Local fine on computer that maps domain names to IP addresses.
- To Edit /etc/hosts file open file with text editor & and admin permissions (VIM, VSCode, nano). the new line entry would be in the format of IP address followed by domain name (127.0.0.1 example.com).

---

## Routing 

- Routing is the process of determining the best path for data to travel across a network to ensure the data reaches the destination efficiently. A routing table is used to determine the best path.
- Static Routing - Manually setting a path for data to travel. These are fixed and do not change. Reliable but doesn't adapt well if there are changes or issues on the path.
- Dynamic Routing - Used algorithms and complex protocols to determine the best path. More flexible and can adapt to network changes.
- Routing Protocols - Automate the process of determining the best route for data to travel across the network.

---

## Subnetting 

- Subnetting is dividing one large network into smaller & more manageable networks.
- CIDR (Classless Inter-Domain Routing) - Method for allocating IP addresses & routing IP packets (192.168.1.1/24)
- Understanding Binary - Binary consists of 1s and 0s. A single binary number is a bit (1 or 0). An Octet/Byte consists 8 bits (10101010). Every binary bit in an Octet represents a power of 2 starting from the right-hand side.
- Converting Binary to Decimal - Starting for the right-hand side you would do 2^position x Bit number. If the Bit number is 0, it doesn't count and finally add all the position totals up to get the decimal.

---

Example: 101010 (Binary) = 42 (Decimal)

| (2^0 x 0) = 1 | x 0 = 0 |
| (2^1 x 1) = 2 | x 1 = 2 |
| (2^2 x 0) = 4 | x 0 = 0 |
| (2^3 x 1) = 8 | x 1 = 8 |
| (2^4 x 0) = 16 | x 0 = 0 |
| (2^5 x 1) = 32 | x 1 = 32 |

2 + 8 + 32 = 42 (Decimal)

---

- To convert IP address into binary divide each octet by 2 until you each 0. Keep note of the remainders as they are the binary. Once you reach 0 the binary starts from the bottom to the top.

Example 192.168.1.1

| 192 / 2 = 96 | Remainder 0 |
| 96 / 2 = 42 | Remainder 0 |
| 42 / 2 = 24 |  Remainder 0 |
| 24 / 2 = 12 | Remainder 0 |
| 12 / 2 = 6 | Remainder 0 |
| 6 / 2 = 3 | Remainder 0 |
| 3 / 2 = 1 | Remainder 1 |
| 1 / 2 = 0 | Remainder 1 |

Binary from bottom up = 11000000

---

- Subnet Mask defines network and host portion of an IPv4 address. The network portion identifies the devices that belong to the network which is the CIDR notation and the host portion identifies the individual devices within that network which is the remainder of bits after taking away from the CIDR notation.
- IPv4 Classes (255 represents the network potion & 0 represents the host portion).

- Class A: 255.0.0.0 (8 bits /8)
- Class B: 255.255.0.0 (16 bits /16)
- Class C: 255.255.255.0 (24 bits /24)

---

- To calculate the network address, usable IP addresses and the broadcast address:

- Take the CIDR notation (/24) away from the total number of bits which is always 32 bits.

Example:

- 192.168.1.0/24

- 32 - 24 = 8 (host bits)

- 2^8 = 256 (Total number of IP addresses in this subnet)

- 2 out of the total IP addresses are reserved, one for network address (the first address) and other for broadcast address (the last address).

- 256 - 2 = 254 (Usable IP addresses)

---

To calculate the address range, identify the network and broadcast address and what is left in-between is the range.

Example:

- 192.168.1.0 (Network Address)
- 192.168.1.1 (First usable IP Address)
- 192.168.1.254 (Last usable IP Address)
- 192.168.1.255 (Broadcast Address)

---

- NAT (Network Address Translation) - translates private Ip addresses to a public IP address through a router. 
- Router changes the private IP address to a single public IP address to access external public networks.
- Static NAT - Maps a single private IP address to a single public IP address.
- Dynamic NAT - Maps a private IP address to many Public IP addresses from a pool.
- PAT (Port Address Translation aka NAT Overload) - Maps multiple private IP addresses to a single public IP address with different port numbers.

--- 

## Troubleshooting 

- Ping - Command used to test the connectivity between devices.
- traceroute - Command used to track the path the data take to reach its destination.
- nslookup - Identify IP address associated with domain name.
- Troubleshooting can vary but covering the basics and taking a step back to observe the issue and narrowing down the solutions to troubleshoot networking issues.

---

## Cloud Networking

- Managing and configuring a network in a cloud environment. Traditional hardware like routers and switches are virtualised using software.
- Key Components of Cloud Networking - VPC (Virtual Private Cloud), Subnets & Gateways (Connect VPC to external network, handle incoming and outgoing traffic ).
