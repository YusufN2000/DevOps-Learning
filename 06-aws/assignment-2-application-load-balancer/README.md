# Assignment 2 – Application Load Balancer (ALB)

## Overview

The objective of this assignment was to deploy an AWS Application Load Balancer (ALB) across two Availability Zones and distribute incoming HTTP traffic between two EC2 web servers.

Both web servers were configured with Nginx and hosted unique HTML pages. The Application Load Balancer forwarded incoming requests to a target group containing both EC2 instances.

This assignment covered:

- Deploying EC2 instances across multiple Availability Zones.
- Configuring public subnets and route tables.
- Configuring security groups.
- Installing and configuring Nginx.
- Creating an Application Load Balancer.
- Registering EC2 instances with a target group.
- Configuring health checks.
- Testing traffic distribution through the ALB DNS endpoint.
- Troubleshooting connectivity and instance configuration issues.
- Cleaning up resources to reduce AWS costs.

## Architecture

The infrastructure was deployed in the AWS London region (`eu-west-2`) using the VPC created in Assignment 1.

![Assignment 2 Application Load Balancer Architecture](./architecture/Assignment%202%20Application%20Load%20Balancer%20Architecture.png)

### Architecture components

| Component | Configuration |
|---|---|
| AWS Region | eu-west-2 (London) |
| VPC | aws-assignment-vpc |
| Availability Zone 1 | eu-west-2a |
| Availability Zone 2 | eu-west-2b |
| Public Subnet 1 | aws-public-subnet |
| Public Subnet 2 | aws-public-subnet-2 |
| EC2 Instance 1 | aws-alb-web-1 |
| EC2 Instance 2 | aws-alb-web-2-new |
| Web Server | Nginx |
| Application Load Balancer | aws-assignment-alb |
| Target Group | aws-alb-tg |
| ALB Listener | HTTP :80 |
| Target Group Protocol | HTTP :80 |
| Health Check Path | / |

## 1. VPC and Subnet Configuration

The existing VPC from Assignment 1 was reused rather than creating a new VPC.

A second public subnet was created in a different Availability Zone to allow the Application Load Balancer and web servers to operate across two Availability Zones.

The existing public subnet was located in `eu-west-2a`, while the second public subnet was located in `eu-west-2b`.

Both public subnets were configured with routing through the Internet Gateway.

Automatic public IPv4 address assignment was enabled on the second public subnet for newly launched instances.

### Screenshot evidence

**Existing VPC**

![VPC](./screenshots/01%20-%20VPC.png)

**Second public subnet**

![Public Subnet 2](./screenshots/02%20-%20Public%20Subnet%202.png)

**Public route table**

![Public Route Table](./screenshots/04%20-%20Public%20Route%20Table.png)

## 2. Security Group Configuration

Two security groups were used to control traffic between the internet, the Application Load Balancer and the EC2 instances.

### Application Load Balancer Security Group

Security group: `aws-alb-sg`

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |

This allowed users to access the Application Load Balancer over HTTP from the internet.

![Load Balancer Security Group](./screenshots/03%20-%20Load%20Balancer%20Security%20Group.png)

### EC2 Web Server Security Group

Security group: `aws-ec2-web-sg`

Inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | aws-alb-sg |
| SSH | TCP | 22 | My public IP (/32) |

The HTTP rule allowed traffic from the Application Load Balancer security group rather than allowing direct HTTP access from the entire internet.

SSH access was restricted to my own public IP address during configuration and testing.

Both EC2 instances used this security group.

![EC2 Security Group](./screenshots/06%20-%20EC2%20Security%20Group.png)

## 3. EC2 Web Server Deployment

Two EC2 instances were deployed into separate public subnets across two Availability Zones.

### Web Server 1

Instance name: `aws-alb-web-1`

- Availability Zone: `eu-west-2a`
- Subnet: `aws-public-subnet`
- Operating system: Ubuntu
- Web server: Nginx
- HTTP port: 80

Nginx was installed and configured to serve a simple HTML page identifying the first web server.

![EC2 Instance 1](./screenshots/07%20-%20EC2%20Instance.png)

### Web Server 2

Instance name: `aws-alb-web-2-new`

- Availability Zone: `eu-west-2b`
- Subnet: `aws-public-subnet-2`
- Operating system: Ubuntu 26.04
- Web server: Nginx
- HTTP port: 80

Nginx was installed and configured to serve a different HTML page identifying the second web server.

The following command was used to create the second server's unique homepage:

```bash
echo "<h1>Hello from Web Server 2</h1>" | sudo tee /var/www/html/index.html
```

The page was tested locally on the instance using:

```bash
curl http://localhost
```

The same approach was used to verify that the first web server was serving its own unique page.

![EC2 Instance 2](./screenshots/08%20-%20EC2%20Instance%202.png)

### Individual Web Server Testing

Before testing the Application Load Balancer, both web servers were checked individually to confirm that Nginx was running and serving the correct HTML page.

**Web Server 2 response:**

![Web Server 2 HTTP Response](./screenshots/10%20-%20Web%20Server%202%20HTTP%20Response.png)

**Web Server 1 response:**

![Web Server 1 HTTP Response](./screenshots/11%20-%20Web%20Server%201%20HTTP%20Response.png)

## 4. Target Group Configuration

A target group named `aws-alb-tg` was created to manage the EC2 instances receiving traffic from the Application Load Balancer.

Configuration:

| Setting | Value |
|---|---|
| Target type | Instances |
| Target group name | aws-alb-tg |
| Protocol | HTTP |
| Port | 80 |
| VPC | aws-assignment-vpc |
| Health check protocol | HTTP |
| Health check path | / |
| Success code | 200 |

Both EC2 instances were registered as targets.

The health check monitored the web servers by requesting their root homepage (`/`). A successful HTTP 200 response indicated that the web server was responding correctly.

![Target Group](./screenshots/05%20-%20Target%20Group.png)

## 5. Application Load Balancer Configuration

An internet-facing Application Load Balancer named `aws-assignment-alb` was created.

Configuration:

| Setting | Value |
|---|---|
| Name | aws-assignment-alb |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | aws-assignment-vpc |
| Availability Zones | eu-west-2a and eu-west-2b |
| Security group | aws-alb-sg |
| Listener | HTTP :80 |
| Default action | Forward to aws-alb-tg |

The ALB was associated with both public subnets so that it could receive traffic across the two Availability Zones.

Its HTTP listener forwarded incoming requests on port 80 to the `aws-alb-tg` target group.

![Application Load Balancer](./screenshots/09%20-%20Application%20Load%20Balancer.png)

## 6. Health Checks and Load Balancing Tests

Once the ALB and target group were configured, both EC2 instances were registered as targets.

The target group health checks confirmed that both web servers were healthy.

The ALB DNS name was then opened in a web browser.

Refreshing the page returned responses from both web servers:

- Hello from Web Server 1
- Hello from Web Server 2

This demonstrated that the ALB was successfully forwarding requests to both registered targets.

### ALB testing evidence

**Response from Web Server 2 through the ALB:**

![ALB Web Server 2 Response](./screenshots/12%20-%20ALB%20Web%20Server%202%20Response.png)

**Response from Web Server 1 through the ALB:**

![ALB Web Server 1 Response](./screenshots/13%20-%20ALB%20Web%20Server%20Response%201.png)

**Target group health checks:**

![ALB Target Group Health Checks](./screenshots/14%20-%20ALB%20Target%20Group%20Health%20Checks.png)

Both targets were healthy during testing, and the ALB DNS endpoint successfully returned the unique pages from both web servers.

## 7. Troubleshooting and Problems Encountered

Several configuration issues were encountered during deployment. These were investigated and resolved before completing the assignment.

### Issue 1 – Second EC2 instance had no public IPv4 address

**Problem:**

The original second EC2 instance was launched in the second public subnet but did not receive a public IPv4 address.

Although the subnet had a route to the Internet Gateway, the instance could not establish an outbound internet connection.

This caused `sudo apt update` to hang or fail when attempting to connect to the Ubuntu package repositories.

**Investigation:**

The subnet's route table was checked and confirmed to contain a default route (`0.0.0.0/0`) pointing to the Internet Gateway.

However, the EC2 instance itself did not have a public IPv4 address.

A route to an Internet Gateway alone does not provide internet connectivity to an EC2 instance without a public IPv4 address or another suitable outbound network path.

**Resolution:**

Automatic public IPv4 assignment was enabled on the second public subnet for future instances.

However, changing this subnet setting did not assign an address to the existing instance.

The original instance was therefore terminated and replaced with a new EC2 instance.

The replacement was launched with automatic public IPv4 assignment enabled and successfully received a public IPv4 address.

After this, the instance could access the internet and install Nginx.

### Issue 2 – Direct HTTP access to Web Server 2 was blocked

**Problem:**

After Nginx was installed and the homepage configured, the second web server's page could be accessed locally using `curl http://localhost`, but it initially could not be loaded directly through the browser.

**Investigation:**

The EC2 security group's inbound HTTP rule was checked.

It was configured to allow HTTP traffic only from the Application Load Balancer security group.

This was the intended final configuration, but it prevented direct browser testing of the EC2 instance.

**Resolution:**

The HTTP inbound rule was temporarily changed to allow traffic from `0.0.0.0/0` so the web server could be tested directly.

After confirming that the page loaded successfully, the rule was changed back to allow HTTP traffic only from the ALB security group.

This restored the intended security configuration.

### Issue 3 – Understanding subnet public IPv4 assignment

**Problem:**

Initially, enabling automatic public IPv4 assignment on the second subnet was expected to fix the existing EC2 instance.

**Investigation:**

Subnet-level automatic public IPv4 assignment applies when new instances are launched. It does not automatically allocate a public IPv4 address to instances that already exist.

**Resolution:**

The existing instance was replaced with a new instance after correcting the subnet configuration.

This ensured that the new EC2 instance received a public IPv4 address at launch.

## 8. Cleanup and Cost Management

After all tests were completed and the screenshots captured, the Assignment 2 resources were cleaned up to avoid unnecessary AWS charges.

The following resources were deleted or terminated:

| Resource | Action |
|---|---|
| aws-assignment-alb | Deleted |
| aws-alb-tg | Deleted |
| aws-alb-web-1 | Terminated |
| aws-alb-web-2-new | Terminated |

The following infrastructure was retained for reuse in future assignments:

- Existing VPC: `aws-assignment-vpc`
- Public subnets
- Route tables
- Internet Gateway
- Security groups

The three EBS volumes visible in the EC2 console were confirmed to belong to the Assignment 1 instances. They were retained to preserve that infrastructure.

### Cost considerations

- The Application Load Balancer can incur hourly and usage-related charges while provisioned.
- Running EC2 instances incur compute charges.
- Public IPv4 addresses can incur charges while allocated.
- EBS volumes continue to incur storage charges even when their attached EC2 instances are stopped.
- Retained resources should be reviewed regularly to avoid unnecessary costs.

## 9. Assignment Outcome

The Application Load Balancer assignment was successfully completed.

Both Nginx web servers were deployed across separate Availability Zones, registered with a target group and confirmed healthy through the configured health checks.

The ALB DNS endpoint successfully returned responses from both web servers, demonstrating that traffic was being distributed between the registered targets.

The assignment provided practical experience with:

- AWS networking and public subnets.
- EC2 deployment across Availability Zones.
- Security group configuration.
- Nginx installation and configuration.
- Application Load Balancers and target groups.
- HTTP health checks.
- Troubleshooting public IPv4 and connectivity issues.
- AWS resource cleanup and cost management.

The completed infrastructure was documented with screenshots and an architecture diagram before the temporary ALB and web server resources were removed.