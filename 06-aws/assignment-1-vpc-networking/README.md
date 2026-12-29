# Assignment 1 – AWS VPC & Networking

## Project Overview

The objective of this assignment was to build a custom Virtual Private Cloud (VPC) in AWS and understand how public and private networking works.

The project involved creating isolated network subnets, configuring internet connectivity, deploying EC2 instances, implementing security groups and testing communication between public and private resources.

**AWS Region:** Europe (London) – `eu-west-2`

## Architecture

The network was designed with a public subnet and a private subnet inside a custom VPC.

```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]
    VPC[VPC - 10.0.0.0/16]

    Internet <--> IGW
    IGW <--> VPC

    subgraph VPC
        subgraph Public["Public Subnet - 10.0.1.0/24"]
            PublicEC2[Public EC2 - Bastion Host]
            NAT[NAT Gateway]
        end

        subgraph Private["Private Subnet - 10.0.2.0/24"]
            PrivateEC2[Private EC2]
        end

        PublicEC2 --> PrivateEC2
        PrivateEC2 --> NAT
    end

    NAT --> IGW
```

*The diagram represents the original working configuration, including the NAT Gateway, before cost-saving cleanup.*

## AWS Resources Created

| Resource | Configuration |
|---|---|
| VPC | `aws-assignment-vpc` |
| VPC CIDR | `10.0.0.0/16` |
| Public Subnet | `aws-public-subnet` |
| Public CIDR | `10.0.1.0/24` |
| Private Subnet | `aws-private-subnet` |
| Private CIDR | `10.0.2.0/24` |
| Internet Gateway | `aws-assignment-igw` |
| NAT Gateway | `aws-assignment-nat` |
| Elastic IP | `aws-assignment-eip` |
| Public EC2 | `aws-public-ec2` |
| Private EC2 | `aws-private-ec2` |
| Instance Type | `t2.micro` |
| Operating System | Ubuntu Server 24.04 LTS |

Both subnets were created in Availability Zone `eu-west-2a`.

## 1. Virtual Private Cloud (VPC)

Created a custom VPC with the IPv4 CIDR range `10.0.0.0/16`.

This provides a dedicated network environment in which AWS resources can communicate privately.

![VPC Configuration](./screenshots/01%20-%20VPC.png)

## 2. Public and Private Subnets

Created two separate subnets within the VPC.

### Private Subnet

- Name: `aws-private-subnet`
- CIDR: `10.0.2.0/24`
- No public IPv4 address assignment.
- Used to host the private EC2 instance.

![Private Subnet](./screenshots/02%20-%20Private%20Subnet.png)

### Public Subnet

- Name: `aws-public-subnet`
- CIDR: `10.0.1.0/24`
- Automatic public IPv4 address assignment enabled.
- Used to host the public EC2 instance and NAT Gateway.

![Public Subnet](./screenshots/03%20-%20Public%20Subnet.png)

## 3. Internet Gateway (IGW)

Created an Internet Gateway and attached it to the custom VPC.

The Internet Gateway provides a connection between the VPC and the internet for resources configured with suitable routing and public IP addressing.

![Internet Gateway](./screenshots/04%20-Internet%20Gateway.png)

## 4. Route Tables

Configured separate route tables for the public and private subnets.

### Public Route Table

The public route table was associated with the public subnet.

It contained the following routes:

- `10.0.0.0/16 → local`
- `0.0.0.0/0 → Internet Gateway`

The default route allows eligible resources in the public subnet to communicate with the internet.

![Public Route Table](./screenshots/05%20-%20Public%20Route%20Table.png)

### Private Route Table

The private route table was associated with the private subnet.

During testing, it contained:

- `10.0.0.0/16 → local`
- `0.0.0.0/0 → NAT Gateway`

This allowed the private EC2 instance to initiate outbound internet connections without requiring its own public IP address.

![Private Route Table](./screenshots/06%20-%20Private%20Route%20Table.png)

## 5. NAT Gateway

Created a NAT Gateway in the public subnet and allocated an Elastic IP address.

The NAT Gateway allowed the private EC2 instance to access external websites and services while remaining inaccessible through a direct inbound internet connection.

![NAT Gateway](./screenshots/07%20-%20NAT%20Gateway.png)

## 6. EC2 Deployment

Deployed two Ubuntu Server 24.04 LTS EC2 instances using the `t2.micro` instance type.

### Private EC2

- Name: `aws-private-ec2`
- Located in the private subnet.
- No public IPv4 address assigned.
- Accessed through the public EC2 instance.

![Private EC2](./screenshots/08%20-%20Private%20EC2.png)

### Public EC2

- Name: `aws-public-ec2`
- Located in the public subnet.
- Assigned a public IPv4 address.
- Used as a bastion host to access the private instance.

![Public EC2](./screenshots/09%20-%20Public%20EC2.png)

An EC2 key pair was created to authenticate SSH connections.

## 7. Security Groups

Configured separate security groups to control inbound network traffic.

### Private Security Group

- Allowed SSH traffic on TCP port 22.
- Restricted the source to the public EC2 security group.

This ensured that the private instance could only be accessed through the authorised public EC2 instance.

![Private Security Group](./screenshots/10%20-%20Private%20Security%20Group.png)

### Public Security Group

- Allowed SSH traffic on TCP port 22.
- Restricted the source to my public IPv4 address.

This prevented SSH access from unrestricted internet sources.

![Public Security Group](./screenshots/11%20-%20Public%20Security%20Group.png)

## 8. Connectivity Testing

After deploying the infrastructure, I tested SSH connectivity and outbound internet access.

### Connecting to the Public EC2

Used SSH from my local WSL Ubuntu terminal to connect to the public EC2 instance.

![Connect to Public EC2](./screenshots/12%20-%20Connect%20to%20Public%20EC2.png)

### Connecting to the Private EC2

From the public EC2 instance, I established a second SSH connection to the private EC2 instance.

This demonstrated how a bastion host can provide controlled access to resources that do not have public IP addresses.

![Connect to Private EC2](./screenshots/13%20-%20Connect%20to%20Private%20EC2.png)

### Testing Outbound Internet Connectivity

From the private EC2 instance, I ran:

```bash
curl -I https://example.com
```

The request returned:

```text
HTTP/2 200
```

This confirmed that the private EC2 instance could successfully access an external website through the NAT Gateway.

![HTTP Response](./screenshots/14%20-%20HTTP%20Response.png)

## 9. Cost Optimisation

After completing the networking and connectivity tests, I reviewed the AWS resources to reduce unnecessary ongoing costs.

The following changes were made:

- Deleted the NAT Gateway.
- Released the associated Elastic IP.
- Stopped both EC2 instances.
- Removed the private subnet's default route to the NAT Gateway.

The VPC, subnets, Internet Gateway, route tables, security groups and EC2 storage volumes were retained for potential reuse in future assignments.

**Important:** Stopped EC2 instances can still incur EBS storage charges. AWS billing should be monitored for any remaining costs.

## 10. Project Outcome

Successfully built and tested a custom AWS network containing public and private subnets, configured internet routing, deployed EC2 instances and implemented restricted SSH access through a bastion host.

The project also demonstrated how a private instance can access the internet through a NAT Gateway without needing a public IP address.

This provided practical experience with AWS networking fundamentals, routing, security groups, EC2 deployment, SSH connectivity and cost management.