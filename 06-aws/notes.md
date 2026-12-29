# AWS Learning Notes

## 1. What is AWS used for?

**AWS (Amazon Web Services)** is a cloud computing platform. It allows you to use computing resources over the internet instead of buying and maintaining physical hardware.

AWS provides services such as:
- Servers.
- Storage.
- Databases.
- Networking.
- Security.
- Computing power.

### Common Uses of AWS

| Area | How AWS Is Used |
|---|---|
| Business | Hosting applications and managing company systems. |
| Websites and Apps | Hosting websites, applications and their backend services. |
| Gaming | Running online games and multiplayer servers. |
| Healthcare | Storing and processing healthcare data. |
| Entertainment | Delivering video, music and other digital content. |

**Example:** Netflix uses AWS to support its streaming platform and deliver content to users around the world.

## 2. AWS Global Infrastructure

AWS has data centres in different parts of the world. This allows businesses to run applications closer to their users and build systems that can keep running if part of the infrastructure fails.

### Regions

A **Region** is a geographical area where AWS has its infrastructure.

Examples:

- `eu-west-2` – London.
- `eu-west-1` – Ireland.
- `us-east-1` – Northern Virginia.

Each Region is separate. When creating many AWS resources, you choose which Region they will run in.

### Availability Zones (AZs)

An **Availability Zone (AZ)** is one or more separate data centres within an AWS Region.

- Each Region has multiple Availability Zones.
- Each AZ has separate power, networking and connectivity.
- AZs are connected using fast, low-latency links.
- Running resources across multiple AZs helps keep applications available.

If one AZ has an outage, resources in another AZ may continue working.

### Edge Locations

**Edge Locations** are AWS locations closer to users.

They store copies of frequently accessed content so users can receive it faster.

For example, **Amazon CloudFront** uses Edge Locations to deliver website content, images and videos.

### AWS Management Console

The **AWS Management Console** is the website used to manage AWS services.

You can use it to create, configure, monitor and delete AWS resources without using commands.

## 3. AWS Global and Regional Services

AWS services are either global or regional.

### Global Services

Global services are not limited to one AWS Region.

| Service | Purpose |
|---|---|
| IAM | Manages users, roles and permissions. |
| Route 53 | Manages DNS and domain names. |
| CloudFront | Delivers content globally. |
| WAF | Helps protect applications from common web attacks. |

### Regional Services

Regional services operate within a selected AWS Region.

| Service | Purpose |
|---|---|
| EC2 | Provides virtual servers. |
| Elastic Beanstalk | Helps deploy and manage applications. |
| Lambda | Runs code without managing servers. |
| Rekognition | Analyses images and videos using machine learning. |
| S3 | Provides object storage in buckets created in a chosen Region. |

**Important:** Amazon S3 is a regional service. You choose a Region when creating an S3 bucket.

## 4. Creating an AWS Account

To use AWS, you need to create an AWS account.

During registration, AWS asks for:

- Email address.
- Account name.
- Password.
- Contact information.
- Payment details.
- Identity verification.

Once registered, you can access the AWS Management Console.

**Important:** AWS services can cost money. Always check the pricing before creating resources.

## 5. AWS Billing and MFA Setup

### AWS Billing

AWS uses a **pay-as-you-go** pricing model for many services.

This means you generally pay for the resources you use instead of buying physical hardware upfront.

AWS Billing allows you to check:

- Resource usage.
- Service costs.
- Monthly spending.
- Previous invoices.
- Cost breakdowns.

### AWS Budgets

**AWS Budgets** lets you set spending limits and receive alerts when your costs reach certain amounts.

For example, you could create a monthly budget of £10 and receive an alert when spending reaches 80%.

**Important:** A budget alert does not automatically stop your AWS resources. It only notifies you that your spending has reached a set amount.

### Multi-Factor Authentication (MFA)

**MFA** adds another security step when signing in.

Instead of using only a password, you must also provide another form of authentication.

This helps protect your account if someone steals your password.

## 6. IAM – Identity and Access Management

**IAM (Identity and Access Management)** controls who can access your AWS account and what they can do.

IAM controls:

- Who can access AWS.
- Which services they can use.
- Which actions they can perform.
- Which resources they can access.

IAM is a global AWS service.

### Main IAM Components

| Component | Purpose |
|---|---|
| Users | Represent individual identities that need AWS access. |
| Groups | Organise users and manage their permissions together. |
| Policies | Define which actions are allowed or denied. |
| Roles | Provide temporary permissions to users, applications or AWS services. |

### Least Privilege

IAM follows the principle of **least privilege**.

This means giving users and services only the permissions they need to do their jobs.

For example, someone who only needs to view files in an S3 bucket should not automatically receive permission to delete them.

## 7. IAM Users and Groups

### IAM Users

An IAM user represents an identity within an AWS account.

A user can have:

- A username and password for AWS Console access.
- Access keys for programmatic access through tools such as the AWS CLI.

Permissions are assigned to control what the user can do.

### IAM Groups

An IAM group is a collection of IAM users.

Groups make it easier to manage permissions because you can assign permissions to a group instead of each user individually.

Examples:

- Developers.
- Administrators.
- Finance.

When you add a user to a group, they receive the permissions assigned to that group.

**Important:**
- Groups contain users, not other groups.
- A user can belong to multiple groups.

## 8. IAM Permissions

IAM permissions control which actions an identity can perform on AWS resources.

Permissions are defined using **IAM policies**.

### Allow and Deny

Policies use two main effects:

- **Allow:** Gives permission to perform an action.
- **Deny:** Blocks an action.

An explicit Deny always overrides an Allow.

For example, a user might have permission to access an S3 bucket, but another policy could explicitly deny access. The Deny takes priority.

### Types of Managed Policies

Managed policies are separate policies that can be attached to multiple users, groups or roles.

There are two types:

- **AWS Managed Policies:** Created and maintained by AWS.
- **Customer Managed Policies:** Created and managed by you.

### Inline Policies

An inline policy is attached directly to one IAM identity.

Unlike a managed policy, it is not a separate policy that can be reused across multiple identities.

## 9. IAM Policy Structure

IAM policies are written in **JSON (JavaScript Object Notation)**.

They define which actions are allowed or denied and which AWS resources those permissions apply to.

### Main Policy Elements

| Element | Purpose |
|---|---|
| `Version` | Specifies the policy language version. |
| `Id` | Optional policy identifier. |
| `Statement` | Contains the permissions. |
| `Sid` | Optional identifier for a statement. |
| `Effect` | Specifies Allow or Deny. |
| `Principal` | Identifies who can access a resource. |
| `Action` | Defines which actions are allowed or denied. |
| `Resource` | Defines which AWS resources the policy applies to. |
| `Condition` | Sets extra requirements that must be met. |

### Example IAM Policy

This policy allows an identity to list the contents of an S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-bucket"
    }
  ]
}
```

### Understanding the Policy

- `Version`: Sets the policy language version.
- `Statement`: Contains the permission.
- `Effect`: Allows the action.
- `Action`: Allows the user to list the bucket.
- `Resource`: Identifies the S3 bucket.

**Important:** `Principal` is normally used in resource-based policies and role trust policies. It is not normally included in identity-based policies.

## 10. IAM Password Policy

An IAM password policy lets administrators set password requirements for IAM users.

You can configure:

- Minimum password length.
- Uppercase letters.
- Lowercase letters.
- Numbers.
- Special characters.
- Password expiration.
- Password reuse restrictions.
- Whether users can change their own passwords.

These settings help protect accounts from unauthorised access.

## 11. MFA – Why It Matters

**Multi-Factor Authentication (MFA)** adds another verification step when signing in.

Even if someone gets your password, they still need the additional authentication method to access your account.

### Types of MFA

| Type | Description |
|---|---|
| Virtual MFA | Uses an authentication app on a mobile device. |
| FIDO/U2F/FIDO2 Security Keys | Physical security keys used to verify your identity. |
| Hardware MFA Tokens | Physical devices that generate authentication codes. |

MFA should be enabled on important AWS accounts, especially the root user.

## 12. How to Access AWS

There are three main ways to interact with AWS.

### 1. AWS Management Console

The web-based interface used to manage AWS services through a browser.

### 2. AWS CLI

The **AWS Command Line Interface (CLI)** allows you to manage AWS services by entering commands into a terminal.

It is useful for automation and managing resources without using the web console.

### 3. AWS SDK

The **AWS Software Development Kit (SDK)** allows developers to connect applications to AWS services using programming languages.

For example, an application can use an AWS SDK to upload files to an S3 bucket.

## 13. AWS Access Keys

Access keys are credentials used by the AWS CLI and SDKs to authenticate requests.

An access key contains two parts:

- **Access Key ID:** Identifies the access key.
- **Secret Access Key:** Helps authenticate requests.

### Security Rules

- Never share your access keys.
- Never upload them to GitHub.
- Do not hardcode them into applications.
- Use temporary credentials where possible.
- Replace credentials if they are exposed.

**Best practice:** Use IAM roles and temporary credentials instead of storing long-term access keys in applications.

## 14. AWS CLI Installation and Configuration

The AWS CLI allows you to manage AWS services through your terminal.

### Check the Installed Version

```bash
aws --version
```

Displays the installed AWS CLI version.

### Configure the AWS CLI

```bash
aws configure
```

This asks you to enter:

- AWS Access Key ID.
- AWS Secret Access Key.
- Default Region.
- Default output format.

The CLI uses these settings when communicating with AWS.

### Check Your AWS Identity

```bash
aws sts get-caller-identity
```

Displays information about the identity currently authenticated with AWS.

### List IAM Users

```bash
aws iam list-users
```

Lists IAM users in your AWS account.

### List S3 Buckets

```bash
aws s3 ls
```

Lists the S3 buckets your identity has permission to access.

### Copy Files to S3

```bash
aws s3 cp file.txt s3://example-bucket/
```

Uploads `file.txt` to the specified S3 bucket.

The `cp` command can also copy files from S3 to your local machine.

## 15. IAM Roles for AWS Services

An **IAM role** provides temporary permissions to users, applications or AWS services.

Unlike an IAM user, a role does not have permanent usernames or passwords.

### Why Use IAM Roles?

Roles allow AWS services to access other AWS services without storing long-term access keys.

**Example:**

An EC2 instance needs to access an S3 bucket.

Instead of storing access keys on the EC2 instance, you attach an IAM role that gives it the required S3 permissions.

The instance then receives temporary credentials to access S3.

### Trust Policy

A trust policy defines **who or what can assume an IAM role**.

For example, a role can trust the EC2 service so that an EC2 instance can use it.

### Permission Policy

A permission policy defines **what the role can do** after it has been assumed.

## 16. IAM Security Tools

AWS provides tools to help you check IAM users, credentials and permissions.

### IAM Credentials Report

The IAM Credentials Report provides information about IAM users and their credentials.

It can help identify:

- Users with passwords.
- Access key usage.
- When passwords were last used.
- Access key rotation information.
- Unused credentials.

### IAM Access Advisor

IAM Access Advisor shows which AWS services an IAM user or role has permission to access and when those services were last used.

This helps identify permissions that are no longer needed.

For example, if a user has access to five AWS services but only uses three, you can review whether access to the other two is necessary.

## 17. IAM Guidelines and Best Practices

Follow these practices when managing AWS access:

1. **Use least privilege:** Only give users and services the permissions they need.
2. **Enable MFA:** Add another layer of account security.
3. **Avoid using the root user:** Use IAM identities for everyday tasks.
4. **Use IAM groups:** Manage permissions for multiple users together.
5. **Use IAM roles:** Give AWS services temporary permissions without storing access keys.
6. **Protect access keys:** Never expose credentials or upload them to GitHub.
7. **Review permissions:** Remove access that is no longer needed.
8. **Use strong passwords:** Set suitable password requirements.
9. **Monitor credentials:** Check for unused or risky credentials.

**Infrastructure as Code (IaC)** tools, such as Terraform, can also help manage AWS infrastructure using code.

## 18. IAM Practical – Creating a Custom Policy and Role

### Creating a Custom IAM Policy

A custom IAM policy lets you choose exactly what actions a user or role can perform.

Steps:

1. Open **IAM** in the AWS Management Console.
2. Select **Policies**.
3. Select **Create Policy**.
4. Choose the AWS service the policy will control.
5. Select the actions you want to allow or deny.
6. Choose which resources the policy applies to.
7. Review the permissions.
8. Give the policy a name.
9. Create the policy.

### Creating an IAM Role

An IAM role gives a user, application or AWS service temporary permissions to access AWS resources.

Steps:

1. Open **IAM**.
2. Select **Roles**.
3. Select **Create Role**.
4. Choose the trusted entity, such as an AWS service.
5. Select the service that needs the role.
6. Attach the required permission policy.
7. Give the role a name.
8. Review and create the role.

You can then attach the role to an AWS resource, such as an EC2 instance.

---

## 19. Introduction to AWS Compute

Compute services provide the processing power needed to run applications, websites and other workloads.

AWS offers several compute services:

| Service | Purpose |
|---|---|
| EC2 | Provides virtual servers in the cloud. |
| ECS | Runs and manages Docker containers. |
| EKS | Managed Kubernetes service for running containers. |
| Lambda | Runs code without requiring you to manage servers. |

Each service is designed for different types of workloads.

---

## 20. Amazon EC2 – Elastic Compute Cloud

**Amazon EC2 (Elastic Compute Cloud)** provides virtual servers in the cloud.

These virtual servers are called **instances**.

EC2 allows you to run servers without buying or maintaining physical hardware.

### What Can EC2 Be Used For?

- Hosting websites.
- Running applications.
- Running databases.
- Creating development environments.
- Running background processes.
- Hosting business systems.

### Important EC2 Features

| Feature | Purpose |
|---|---|
| AMI | Template used to launch an EC2 instance. |
| Instance Type | Determines the computing power and resources available. |
| EBS | Provides persistent block storage. |
| EFS | Provides shared file storage across multiple instances. |
| Instance Store | Provides temporary storage attached to the physical host. |
| Security Groups | Control incoming and outgoing network traffic. |
| Elastic Load Balancing | Distributes incoming traffic across resources. |
| Auto Scaling Groups | Automatically adjust the number of EC2 instances. |
| User Data | Runs scripts when an instance launches. |

### Amazon Machine Image (AMI)

An **AMI** is a template used to create an EC2 instance.

It contains information such as:

- The operating system.
- Software configuration.
- Application settings.
- Required launch permissions.

For example, you can use an Amazon Linux AMI to launch an EC2 instance running Amazon Linux.

---

## 21. EC2 Sizing and Configuration

When creating an EC2 instance, you need to configure several settings.

### 1. Name and Tags

You can give your instance a name and add tags to organise your AWS resources.

Tags are key-value pairs used to identify and organise resources.

### 2. Amazon Machine Image (AMI)

Choose the operating system and software configuration for your instance.

Examples:

- Amazon Linux.
- Ubuntu.
- Microsoft Windows Server.

### 3. Instance Type

Choose an instance type based on the resources your application needs.

This determines:

- CPU – Processing power.
- Memory – RAM available to the instance.
- Networking performance.
- Storage options.

### 4. Key Pair

A key pair allows you to securely connect to an EC2 instance using SSH.

You can create a new key pair or use an existing one.

The private key must be kept secure.

### 5. Network Settings

These settings control how your instance communicates with other resources and the internet.

They include:

- VPC – Virtual Private Cloud.
- Subnet.
- Public IP address settings.
- Security Groups.

### 6. Storage

Choose the storage attached to your instance.

For example, you can use an EBS volume for persistent storage.

### 7. Advanced Details

Advanced settings include options such as IAM roles and User Data scripts.

---

## 22. EC2 User Data

**EC2 User Data** allows you to run scripts when an EC2 instance launches.

This helps automate the initial setup of a server.

You can use User Data to:

- Update the operating system.
- Install software.
- Start services.
- Configure applications.
- Create files.

### Example User Data Script

This script installs and starts the Apache web server on an Amazon Linux instance.

```bash
#!/bin/bash

yum update -y

yum install -y httpd

systemctl start httpd

systemctl enable httpd

echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

### Understanding the Commands

| Command | Purpose |
|---|---|
| `#!/bin/bash` | Tells the system to run the script using Bash. |
| `yum update -y` | Updates installed packages. |
| `yum install -y httpd` | Installs the Apache web server. |
| `systemctl start httpd` | Starts the Apache service. |
| `systemctl enable httpd` | Makes Apache start automatically when the system boots. |
| `echo` | Writes the HTML content into the website's index file. |

`$(hostname)` automatically inserts the EC2 instance's hostname into the webpage.

---

## 23. Connecting to EC2 Using SSH

**SSH (Secure Shell)** allows you to securely connect to a remote server through a terminal.

It is commonly used to access Linux EC2 instances.

### SSH Key Pairs

When launching an EC2 instance, you can create a key pair.

A key pair contains:

- **Public key:** Stored on the EC2 instance.
- **Private key:** Downloaded to your computer and used to authenticate your connection.

Keep your private key secure.

### Linux Commands Used During the Demonstration

**Move or rename a file:**

```bash
mv file.txt new-file.txt
```

**List files and directories:**

```bash
ls
```

**Show all files, including hidden files, with detailed information:**

```bash
ls -la
```

**Change private key permissions:**

```bash
chmod 400 key-pair.pem
```

This allows only the file owner to read the private key.

### Connecting to an EC2 Instance

The SSH command follows this format:

```bash
ssh -i [key-pair-file] [username]@[public-ip-address]
```

Example:

```bash
ssh -i my-key.pem ec2-user@PUBLIC-IP
```

For Amazon Linux, the default username is:

```bash
ec2-user
```

### Other Useful Commands

**Create an empty file:**

```bash
touch filename.txt
```

**Exit an SSH session:**

```bash
exit
```

**Remove a file:**

```bash
rm filename.txt
```

Be careful when using `rm`, as deleted files may not be recoverable.

---

## 24. EC2 Instance Types

EC2 instance types determine the computing resources available to your virtual server.

Different instance families are designed for different workloads.

| Instance Family | Purpose |
|---|---|
| M – General Purpose | Balanced CPU, memory and networking resources. |
| C – Compute Optimised | Designed for workloads that need high processing power. |
| R – Memory Optimised | Designed for workloads that need large amounts of RAM. |
| T – Burstable General Purpose | Provides a baseline level of CPU performance, with the ability to use more when required. |

### Examples of When to Use Them

- **M:** General applications and web servers.
- **C:** CPU-intensive applications and high-performance computing.
- **R:** Memory-intensive databases and caching.
- **T:** Small websites, development environments and workloads with lower or variable CPU usage.

Choose an instance type based on the resources your application requires.

---

## 25. EC2 Purchasing Options

AWS offers different ways to pay for EC2 instances.

The best option depends on how long you need the instance, how predictable your usage is and whether your workload can handle interruptions.

### On-Demand Instances

You pay for the computing capacity you use without making a long-term commitment.

Suitable for:

- Short-term workloads.
- Testing and development.
- Applications with unpredictable usage.

### Reserved Instances

Reserved Instances offer discounted pricing in exchange for committing to specific EC2 usage over a set term.

They are useful for workloads with predictable usage.

### Savings Plans

Savings Plans offer lower prices in exchange for committing to a certain amount of compute usage over one or three years.

They provide flexibility across eligible compute services and usage.

### Spot Instances

Spot Instances use spare AWS computing capacity at discounted prices.

AWS can interrupt a Spot Instance when it needs the capacity back.

Suitable for workloads that can tolerate interruptions.

### Dedicated Hosts

A Dedicated Host provides a physical server dedicated to your use.

This can be useful when you need control over the physical server or have specific software licensing requirements.

### Dedicated Instances

Dedicated Instances run on hardware dedicated to a single customer.

They provide hardware-level isolation from instances belonging to other AWS customers.

### Capacity Reservations

Capacity Reservations allow you to reserve EC2 capacity in a specific Availability Zone.

This helps ensure that capacity is available when you need to launch instances.

---

## 26. EC2 Purchasing Options – Console Demonstration

When launching an EC2 instance through the AWS Management Console, you can review the available purchasing options and their costs.

Before choosing an option, consider:

- How long the instance needs to run.
- Whether your usage is predictable.
- Whether your workload can handle interruptions.
- Whether a long-term commitment is suitable.
- Whether you need dedicated hardware.

Always review the pricing and commitment before selecting an option.

---

## 27. Running a Web Server on EC2

This practical demonstrates how to launch an EC2 instance and use it to host a basic website.

### Step 1 – Launch an EC2 Instance

1. Sign in to the AWS Management Console.
2. Open the EC2 service.
3. Navigate to **Instances**.
4. Select **Launch Instance**.
5. Give the instance a name.
6. Choose an Amazon Machine Image (AMI).
7. Select an instance type.
8. Create or select a key pair.
9. Configure the network settings.
10. Configure the storage.
11. Add the User Data script.
12. Launch the instance.

### Step 2 – Configure the Security Group

A Security Group acts as a virtual firewall and controls which network traffic can reach your EC2 instance.

For this web server, configure these inbound rules:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | SSH | Allows SSH connections to the instance. |
| 80 | HTTP | Allows users to access the website using HTTP. |
| 443 | HTTPS | Allows secure website connections using HTTPS. |

Only allow the ports you need. Restrict access where possible.

### Step 3 – Add the User Data Script

Use this script to install and configure Apache:

```bash
#!/bin/bash

yum update -y

yum install -y httpd

systemctl start httpd

systemctl enable httpd

echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

The script automatically installs and starts Apache when the instance launches.

### Step 4 – Access the Website

Once the instance is running:

1. Open the EC2 instance details.
2. Find its **Public IPv4 address**.
3. Copy the address.
4. Enter it into your web browser using HTTP.

Example:

```text
http://PUBLIC-IP
```

Your browser should display the webpage created by the User Data script.

### Public IP vs Private IP

| IP Address | Purpose |
|---|---|
| Public IP | Allows communication with the instance over the internet when network access is configured. |
| Private IP | Allows communication within private networks, such as a VPC. |

### HTTP vs HTTPS

- **HTTP:** Uses port 80 and does not encrypt the connection.
- **HTTPS:** Uses port 443 and encrypts the connection using TLS.

The demonstration uses HTTP. To use HTTPS, you also need the appropriate configuration, including a valid certificate and network access.

### Step 5 – Stop and Start the Instance

You can stop an EC2 instance when you no longer need it running.

**To stop an instance:**

1. Open EC2.
2. Select the instance.
3. Open **Instance State**.
4. Select **Stop Instance**.

**To start it again:**

1. Select the stopped instance.
2. Open **Instance State**.
3. Select **Start Instance**.

**Important:** An automatically assigned public IPv4 address can change when you stop and start an instance. You may need to use its new address to access the website.

### Step 6 – Terminate the Instance

Terminating an instance permanently removes it.

| Action | What Happens |
|---|---|
| Stop | Shuts down the instance but allows you to start it again. |
| Start | Starts a previously stopped instance. |
| Terminate | Permanently removes the instance. |

Check associated resources and storage when managing AWS costs. Stopping an instance does not necessarily stop every associated resource from being charged.

---

## 28. AWS and Linux Commands – Quick Reference

### AWS CLI Commands

| Command | Purpose |
|---|---|
| `aws --version` | Checks the installed AWS CLI version. |
| `aws configure` | Configures AWS CLI credentials and default settings. |
| `aws sts get-caller-identity` | Shows the AWS identity currently being used. |
| `aws iam list-users` | Lists IAM users. |
| `aws s3 ls` | Lists S3 buckets. |
| `aws s3 cp` | Copies files to or from S3. |

An **SDK (Software Development Kit)** is a set of tools and libraries that allows applications to communicate with AWS services through code.

### Linux and SSH Commands

| Command | Purpose |
|---|---|
| `mv` | Moves or renames files. |
| `ls` | Lists files and directories. |
| `ls -la` | Lists all files, including hidden files, with detailed information. |
| `ssh -i` | Connects to a remote server using a specified private key. |
| `chmod 400` | Allows only the owner to read a file. |
| `touch` | Creates an empty file. |
| `exit` | Exits the current shell or SSH session. |
| `rm` | Removes a file. |

### EC2 User Data Script

```bash
#!/bin/bash

yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

### SSH Connection Format

```bash
ssh -i [key-pair-file] [username]@[public-ip-address]
```

Example:

```bash
ssh -i my-key.pem ec2-user@PUBLIC-IP
```

---

## 30. What is a Security Group?

A **Security Group** acts as a virtual firewall for AWS resources, such as EC2 instances.

It controls which network traffic is allowed to enter and leave an instance.

Security Groups contain two types of rules:

- **Inbound rules:** Control traffic coming into your EC2 instance.
- **Outbound rules:** Control traffic leaving your EC2 instance.

Security Groups are associated with network interfaces and control traffic at the instance level.

---

## 31. Inbound and Outbound Rules

### Inbound Rules

Inbound rules control which traffic is allowed to enter your EC2 instance.

For example, to connect to an EC2 instance using SSH, you need an inbound rule that allows SSH traffic.

Common inbound rules include:

| Type | Protocol | Port | Purpose |
|---|---|---:|---|
| SSH | TCP | 22 | Connect to Linux instances. |
| HTTP | TCP | 80 | Allow website traffic. |
| HTTPS | TCP | 443 | Allow secure website traffic. |
| RDP | TCP | 3389 | Connect to Windows instances. |

### Outbound Rules

Outbound rules control which traffic is allowed to leave your EC2 instance.

For example, an EC2 instance may need outbound access to download software updates or communicate with external services.

By default, a new Security Group allows all outbound traffic.

---

## 32. How Security Groups Work

Security Groups decide whether network traffic can reach or leave an EC2 instance.

For example, if you are hosting a website, you might configure these inbound rules:

- Allow HTTP traffic on port 80.
- Allow HTTPS traffic on port 443.
- Allow SSH traffic on port 22 from your own IP address.

This allows people to access your website while restricting SSH access to your own IP address.

If traffic does not match an allowed rule, it is blocked.

### Security Groups Are Stateful

Security Groups are **stateful**. This means that response traffic is automatically allowed when a connection has been permitted.

For example, if an inbound connection is allowed, the response traffic is automatically allowed back out, even if there is no matching outbound rule.

The same applies to outbound connections and their response traffic.

---

## 33. Important Security Group Rules

Remember these points when working with Security Groups:

- Security Groups are stateful.
- You can attach multiple Security Groups to an EC2 instance.
- An EC2 instance can have multiple inbound and outbound rules.
- Security Groups only contain allow rules. They do not contain deny rules.
- Traffic that is not explicitly allowed is blocked.
- Security Groups operate at the instance level.
- Security Groups are associated with a VPC.

You can update Security Groups at any time. Changes are automatically applied to the resources they are associated with.

---

## 34. Referencing Other Security Groups

Instead of allowing traffic from a specific IP address, you can use another Security Group as the source or destination in a rule.

This is useful when multiple EC2 instances need to communicate.

### Example: Web Server and Database

Imagine you have:

- One EC2 instance running a web server.
- Another EC2 instance running a database.

You can configure the database's Security Group to allow traffic from the web server's Security Group.

This means only resources associated with the web server's Security Group can access the database on the permitted port.

The main benefit is that you do not need to keep updating IP addresses when instances change.

---

## 35. Common Network Ports

A **port** identifies the service or application that network traffic is trying to access.

Different services use different ports.

| Port | Protocol / Service | Purpose |
|---:|---|---|
| 21 | FTP | File Transfer Protocol. |
| 22 | SSH | Secure connection to Linux servers. |
| 22 | SFTP | Secure File Transfer Protocol. |
| 25 | SMTP | Sending emails. |
| 53 | DNS | Domain Name System. |
| 80 | HTTP | Unencrypted web traffic. |
| 110 | POP3 | Receiving emails. |
| 143 | IMAP | Accessing emails. |
| 443 | HTTPS | Secure web traffic. |
| 3389 | RDP | Remote Desktop Protocol. |

When configuring Security Groups, make sure the correct ports are allowed for the services you need.

## 36. Security Groups – Practical Demonstration

When launching an EC2 instance, you can create or select a Security Group under the network settings.

You can configure inbound rules to control which traffic can access the instance.

### Example Security Group Rules

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere IPv4 |
| HTTPS | 443 | Anywhere IPv4 |

This configuration:

- Allows you to connect to the instance using SSH from your own IP address.
- Allows anyone to access the website through HTTP or HTTPS.

Avoid allowing SSH access from anywhere unless there is a specific reason.

### Editing a Security Group

You can edit a Security Group after launching an instance.

Navigate to:

**EC2 → Network & Security → Security Groups**

From here, you can:

- Add inbound rules.
- Edit existing inbound rules.
- Add outbound rules.
- Edit existing outbound rules.
- Associate Security Groups with resources.

---

## 37. IPv4 vs IPv6

IP addresses identify devices and resources on a network.

There are two main versions:

- IPv4.
- IPv6.

### IPv4

IPv4 is the older and most widely used IP addressing format.

An IPv4 address contains four numbers separated by full stops.

Example:

```text
192.168.1.10
```

Each number can range from 0 to 255.

IPv4 uses 32-bit addresses and supports approximately 4.3 billion possible addresses.

As more devices connected to the internet, available IPv4 addresses started running out.

### IPv6

IPv6 was introduced to solve the problem of IPv4 address exhaustion.

It uses 128-bit addresses, providing a much larger number of possible addresses.

IPv6 addresses use hexadecimal numbers separated by colons.

Example:

```text
2001:db8:85a3::8a2e:370:7334
```

IPv6 provides enough addresses to support the growing number of devices connected to the internet.

---

## 38. Private vs Public IP Addresses

IP addresses can be divided into two main categories:

- Private IP addresses.
- Public IP addresses.

### Private IP Addresses

A private IP address identifies a device within a private network.

For example, a company might have a private network containing computers and servers that communicate with each other using private IP addresses.

Private IP addresses are not directly accessible from the public internet.

They can also be reused across different private networks.

For example, two separate companies can both have a device using:

```text
192.168.1.10
```

This does not cause a conflict because the devices are operating on separate networks.

### Public IP Addresses

A public IP address identifies a resource on the public internet.

Public IP addresses must be globally unique.

They allow resources to communicate over the internet, provided the network and security settings allow the traffic.

For example, when you visit a website, your device communicates with the website using its public IP address.

### Internet Gateway

An **Internet Gateway (IGW)** allows resources in a VPC to communicate with the internet.

It is attached to a VPC and provides a route between the VPC and the public internet.

For an EC2 instance in a public subnet to communicate directly with the internet using IPv4, it also needs:

- An appropriate public IPv4 address.
- A route to the Internet Gateway.
- Security rules that allow the required traffic.

### NAT – Network Address Translation

NAT stands for **Network Address Translation**.

It allows devices using private IP addresses to communicate with the internet by translating their private IP addresses to a public IP address.

For example, your home router uses NAT to allow multiple devices on your private home network to access the internet through your public IP address.

In AWS, a **NAT Gateway** allows instances in private subnets to access the internet without making those instances directly accessible from the internet.

---

## 39. Differences Between Private and Public IP Addresses

| Private IP Address | Public IP Address |
|---|---|
| Used within private networks. | Used on the public internet. |
| Not directly accessible from the public internet. | Can be reached over the internet if network rules allow. |
| Can be reused across different private networks. | Must be globally unique. |
| Used for internal communication. | Used for communication over the internet. |
| Usually assigned within a private network. | Assigned by an internet provider or cloud provider. |

A public IP address can sometimes reveal an approximate geographical location, such as a country or city.

However, it does not normally reveal someone's exact physical address.

---

## 40. Elastic IP Addresses

An **Elastic IP address** is a static public IPv4 address provided by AWS.

When you launch an EC2 instance, AWS can automatically assign it a public IPv4 address.

However, this address can change when you stop and start the instance.

This can cause problems if you need your instance to keep the same public IP address.

An Elastic IP solves this problem by providing a static public IPv4 address that you can associate with an EC2 instance.

### Why Use an Elastic IP?

An Elastic IP is useful when you need a fixed public IP address.

For example:

- You are hosting a website and need a consistent public IP address.
- External services need to communicate with your EC2 instance using a fixed IP address.
- You need to keep the same IP address when stopping and starting an instance.

### Important Things to Know

- An Elastic IP is allocated to your AWS account.
- It can be associated with an EC2 instance.
- You can disassociate it from one instance and associate it with another.
- It provides a static public IPv4 address.
- You should release Elastic IPs that you no longer need.

**AWS pricing:** AWS charges for public IPv4 addresses, including Elastic IP addresses, subject to applicable pricing exceptions. Check current AWS pricing before allocating one.

---

## 41. Elastic IP – Practical Demonstration

### Step 1 – Allocate an Elastic IP

1. Open the EC2 dashboard.
2. Under **Network & Security**, select **Elastic IPs**.
3. Select **Allocate Elastic IP address**.
4. Leave the default settings.
5. Allocate the address.

AWS will allocate an Elastic IP from its available IPv4 address pool in the selected Region.

### Step 2 – Launch an EC2 Instance

Launch a new EC2 instance.

For the demonstration:

1. Select an Amazon Linux AMI.
2. Choose a suitable instance type, such as a T-series instance.
3. Create a new key pair.
4. Select RSA as the key pair type.
5. Download the `.pem` private key file.
6. Configure the Security Group to allow SSH access from your own IP address.

Under the network settings, disable **Auto-assign public IP**.

Launch the instance.

The instance will not have an automatically assigned public IPv4 address.

### Step 3 – Associate the Elastic IP

To connect the Elastic IP to your EC2 instance:

1. Navigate to **EC2 → Network & Security → Elastic IPs**.
2. Select the Elastic IP you allocated.
3. Select **Actions**.
4. Choose **Associate Elastic IP address**.
5. Select the EC2 instance.
6. Click **Associate**.

Your EC2 instance will now have the Elastic IP assigned to it.

The instance can continue using this public IPv4 address when you stop and start it.

### Step 4 – Clean Up

When you have finished:

1. Select the Elastic IP address.
2. Disassociate it from the EC2 instance.
3. Release the Elastic IP address.
4. Terminate the EC2 instance if you no longer need it.

Remember that public IPv4 addresses can incur charges, so release resources you are no longer using.

---

## 42. When Should You Use an Elastic IP?

Elastic IP addresses are useful when you need a fixed public IPv4 address for an AWS resource.

For example, imagine an EC2 instance experiences a failure.

You can disassociate the Elastic IP from the failed instance and associate it with another instance.

This allows external systems to continue using the same public IP address without needing to update their configuration.

### Elastic IP Address Limits

AWS has default service quotas for Elastic IP addresses in each Region.

The course refers to a default quota of five Elastic IP addresses per Region.

If you need more, you can request a quota increase through AWS.

### Alternatives to Elastic IP Addresses

Elastic IPs are useful, but you should only use them when you actually need a static public IP address.

There are alternatives that may be more suitable for modern AWS architectures.

**DNS – Domain Name System**

DNS allows you to use a domain name that points to your resource's IP address.

Users can access your resource through a domain name rather than remembering an IP address.

However, DNS changes can take time to take effect because of caching and TTL settings.

**Load Balancers**

A Load Balancer provides a stable DNS name and distributes incoming traffic across multiple resources.

This is useful when building applications that need to handle more traffic or provide better availability.

Instead of manually managing Elastic IP addresses, you can use a Load Balancer to distribute traffic between multiple EC2 instances.

DNS and Load Balancers are often preferred in modern AWS architectures.

---

## 43. What is an EBS Volume?

EBS stands for **Elastic Block Store**.

An EBS volume is a virtual storage drive that you can attach to an EC2 instance.

It is not a physical drive inside your computer. It is storage provided by AWS that connects to your EC2 instance.

One of the main benefits of EBS is that it provides persistent storage.

This means your data can remain stored even if you stop or terminate the EC2 instance, provided the volume is not deleted.

### How EBS Volumes Work

EBS volumes are tied to a specific Availability Zone (AZ).

This means:

- Each EBS volume belongs to a particular Availability Zone.
- You cannot directly attach an EBS volume to an instance in a different Availability Zone.
- You can create a snapshot of the volume and use it to create a new volume in another Availability Zone.

Think of an EBS volume as a virtual drive that you connect to your EC2 instance.

If you stop your instance or detach the volume, the data can remain stored.

You can reconnect the volume to the same instance or attach it to another compatible instance in the same Availability Zone.

### Why Use EBS Volumes?

**1. Persistent Storage**

EBS is useful when you need to store data over a long period.

Examples include:

- Databases.
- Logs.
- Application files.
- Other important data.

**2. Storage for EC2 Instances**

EBS provides additional storage that can be attached to EC2 instances.

AWS offers different types of EBS volumes, including SSD and magnetic storage options.

The course refers to 30 GB of free EBS storage per month for certain storage types. Free Tier allowances can change, so check current AWS pricing before using storage.

---

## 44. AMI Overview

AMI stands for **Amazon Machine Image**.

An AMI is a template used to launch EC2 instances.

It contains the information needed to launch an instance, such as:

- Operating system.
- Installed software.
- Configuration settings.
- Monitoring tools.
- Other required settings.

### Why Are AMIs Important?

An AMI allows you to package everything your EC2 instance needs to start and run.

Instead of manually installing and configuring everything each time you launch an instance, you can use an AMI that already contains the required software and settings.

This saves time and helps ensure that multiple instances use the same configuration.

### Types of AMIs

There are three main types to understand.

**1. Public AMIs**

Public AMIs are provided by AWS or other users and are available for others to use.

For example, AWS provides public AMIs for operating systems such as:

- Ubuntu.
- Amazon Linux.
- Other supported operating systems.

These allow you to launch EC2 instances without creating your own AMI.

**2. Your Own AMIs**

You can create your own AMI from an EC2 instance that you have customised.

This is useful when you have installed specific software and configured an instance exactly how you want it.

You can then use that AMI to launch more instances with the same configuration.

**3. AWS Marketplace AMIs**

Marketplace AMIs are provided by third-party software vendors through AWS Marketplace.

They may contain pre-configured software that is ready to use.

Some are free, while others require payment.

### Why Are AMIs Useful?

AMIs make it easier to automate the setup of EC2 instances.

For example:

1. Launch an EC2 instance.
2. Install the software you need.
3. Configure the instance.
4. Create an AMI from that instance.
5. Use the AMI to launch additional instances.

This allows you to create identical instances without repeating the entire setup process.

AMIs are also useful when scaling infrastructure because new instances can be launched using the same configuration.

### AMI Regions

AMIs are created within specific AWS Regions.

You can copy an AMI to another Region if you need to launch instances there.

This is useful when deploying infrastructure across multiple Regions.

---

## 45. Amazon EFS – Elastic File System

EFS stands for **Elastic File System**.

Amazon EFS is an AWS managed service that provides shared file storage.

It allows multiple EC2 instances to access the same file system at the same time.

Think of it as a network drive that multiple servers can use.

### How Amazon EFS Works

EFS is designed to support multi-AZ environments.

Its Regional storage option stores data redundantly across multiple Availability Zones to help provide high availability and durability.

EFS is also scalable.

It grows automatically as you add more data, so you do not need to manually provision or resize the file system.

### Why Is EFS Useful?

EFS can be mounted on multiple EC2 instances at the same time.

This allows different instances to access and share the same files.

For example, imagine you are running an application across multiple EC2 instances.

Each instance might need access to the same:

- Images.
- Documents.
- Application files.
- Website content.

Instead of storing separate copies on each instance, you can use EFS to provide shared storage.

EFS is useful for:

- Content management systems.
- Applications running across multiple EC2 instances.
- Distributed workloads.
- Applications that need shared files.

### EFS and NFS

EFS uses **NFS (Network File System)** to allow EC2 instances to access shared files over a network.

Linux systems can mount an EFS file system so that it appears as a directory on the server.

---

## 46. Scalability and High Availability

Two important concepts in cloud computing are **scalability** and **high availability (HA)**.

They are related, but they have different purposes.

### What is Scalability?

Scalability means that an application or system can handle increasing workloads by adapting to demand.

There are two main types:

- Vertical scalability.
- Horizontal scalability.

**Vertical Scalability**

Vertical scalability means adding more resources to an existing machine.

For example, upgrading a server by adding more:

- CPU.
- RAM.
- Storage.

The machine becomes more powerful, but you are still using the same server.

**Horizontal Scalability**

Horizontal scalability means adding more servers or instances to handle the workload.

Instead of making one server bigger, you add more servers to distribute the workload.

You can also remove resources when demand decreases. This is known as scaling in.

### What is High Availability?

High availability means designing your application so that it continues running even when parts of the infrastructure fail.

The main difference is:

- **Scalability:** Handles increasing workloads.
- **High availability:** Keeps your application running when failures occur.

You can have a highly available system that does not scale particularly well.

### Example: Call Centre

Imagine running a call centre.

**Vertical Scalability**

You give one employee a faster computer and better equipment so they can handle more calls.

**Horizontal Scalability**

You hire more employees so multiple people can answer calls and share the workload.

**High Availability**

You have backup employees available.

If one employee becomes unavailable, someone else can take over so the call centre continues operating.

---

## 47. Vertical Scalability

Vertical scalability means increasing the size or power of an existing instance or resource.

Instead of adding more servers, you upgrade the current server to provide additional resources.

For example, imagine your application is running on a `t2.micro` EC2 instance.

You could upgrade it to a larger instance, such as a `t2.large`.

This provides additional resources, such as CPU and RAM, while keeping the application on the same instance.

### When Is Vertical Scalability Used?

Vertical scalability is commonly used for systems that are not designed to distribute their workload across multiple machines.

For example:

- Amazon RDS.
- Amazon ElastiCache.

You can upgrade the instance size to provide more resources and handle larger workloads.

### Limitations of Vertical Scalability

The main limitation is that vertical scalability is restricted by the available instance sizes.

Eventually, you will reach the largest available instance size.

Once you reach that limit, you cannot continue scaling vertically.

You may need to consider horizontal scalability instead.

### Example: Promoting an Employee

Think of vertical scalability like promoting someone within a company.

You start with a junior employee who has limited responsibilities.

As their responsibilities increase, you promote them and provide more resources so they can handle additional tasks.

However, one person can only handle so much work.

Eventually, you may need to hire more employees to distribute the workload.

This is where horizontal scalability becomes useful.

---

## 48. Horizontal Scalability

Horizontal scalability means increasing the number of instances or systems to handle more work.

Instead of upgrading one machine, you add more machines or EC2 instances to distribute the workload.

This is one of the main ideas behind distributed systems.

Rather than relying on one powerful machine, you spread the workload across multiple smaller machines.

Each machine handles part of the workload.

### Why Is Horizontal Scalability Important?

Horizontal scalability is common in modern cloud-based applications.

It provides several benefits:

- You can add instances when demand increases.
- You can remove instances when demand decreases.
- Workloads are distributed across multiple machines.
- Other instances can continue working if one fails.

For example, imagine a website suddenly experiences a large increase in traffic.

You can launch additional EC2 instances to handle the extra traffic.

When traffic decreases, you can remove the additional instances.

### Horizontal Scalability in AWS

You can launch additional EC2 instances when needed.

You can also automate this using **Auto Scaling Groups (ASGs)**.

An Auto Scaling Group can automatically add or remove EC2 instances based on demand and configured scaling policies.

For example:

1. Your website experiences an increase in traffic.
2. The Auto Scaling Group launches additional EC2 instances.
3. The workload is distributed across more instances.
4. Traffic decreases.
5. The Auto Scaling Group removes unnecessary instances.

### Example: Call Centre

Imagine one person answering all the phone calls.

There is only so much work one person can handle.

If you hire more employees, each person can handle part of the incoming calls.

As demand increases, you can add more employees.

This is horizontal scalability.

---

## 49. High Availability

High availability (HA) means designing your application so that it remains operational even when parts of the infrastructure fail.

In AWS, this commonly involves distributing resources across multiple Availability Zones (AZs).

Availability Zones are separate locations within an AWS Region. They are designed to operate independently and help reduce the impact of failures.

### Why Do We Need High Availability?

The goal is to keep your application running if part of your infrastructure becomes unavailable.

For example, imagine your application is running in one Availability Zone.

If that Availability Zone experiences an outage, your application could become unavailable.

However, if you have resources running in another Availability Zone, your application may continue operating using the remaining healthy resources.

### Approaches to High Availability

**1. Passive High Availability**

Passive high availability involves having a primary resource and a secondary standby resource.

For example, an Amazon RDS Multi-AZ deployment can maintain a standby database in another Availability Zone.

The primary database handles the workload.

If the primary database becomes unavailable, AWS can automatically fail over to the standby database.

The standby resource is mainly there to take over if the primary resource fails.

**2. Active High Availability**

Active high availability involves distributing workloads across multiple instances or locations.

For example, you could run multiple EC2 instances across different Availability Zones.

All the instances can actively handle incoming traffic.

If one instance or Availability Zone fails, traffic can be redirected to the remaining healthy instances.

### Example: Call Centre

Imagine running a call centre with two separate buildings in different cities.

If one building experiences a power failure or network issue, employees in the second building can continue answering calls.

The service remains available because another location can handle the workload.

---

## 50. High Availability and Scalability for EC2

There are several ways to make your EC2 infrastructure more scalable and resilient.

### 1. Vertical Scaling

Vertical scaling involves increasing the size of an existing EC2 instance.

You can upgrade the instance type to provide additional resources, such as:

- CPU.
- RAM.
- Storage.

For example, you might start with a smaller instance and upgrade to a larger one as your workload increases.

However, there is a limit to how much you can scale vertically.

Once you reach the largest available instance size, you may need to consider horizontal scaling.

### 2. Horizontal Scaling

Horizontal scaling involves adding more EC2 instances to handle an increasing workload.

Instead of making one server bigger, you add multiple instances and distribute the workload between them.

In AWS, this is commonly achieved using an **Auto Scaling Group (ASG)**.

An Auto Scaling Group automatically adds or removes EC2 instances based on demand and configured scaling policies.

For example:

1. Your website experiences a sudden increase in traffic.
2. The Auto Scaling Group launches additional EC2 instances.
3. The additional instances help handle the increased workload.
4. When traffic decreases, the Auto Scaling Group removes unnecessary instances.

### 3. Load Balancers

A Load Balancer distributes incoming traffic across multiple available EC2 instances.

This helps prevent one instance from becoming overloaded.

It can also redirect traffic to healthy instances if another instance becomes unavailable.

### 4. High Availability Across Multiple Availability Zones

High availability involves running EC2 instances across multiple Availability Zones.

If one Availability Zone becomes unavailable, your application can continue running in another zone, provided the required resources are available there.

You can configure an Auto Scaling Group to distribute EC2 instances across multiple Availability Zones.

You can also use a Load Balancer across multiple Availability Zones to distribute incoming traffic between healthy instances.

### Example: Combining Everything

Imagine you are running a website and want to make it scalable and highly available.

You could:

1. Start with an EC2 instance to run your application.
2. Increase the instance size if more resources are required.
3. Add more EC2 instances using horizontal scaling.
4. Use an Auto Scaling Group to add or remove instances based on demand.
5. Distribute your instances across multiple Availability Zones.
6. Use a Load Balancer to distribute traffic across the available instances.

This setup allows your application to handle increased traffic while remaining available if part of the infrastructure fails.

---

## 51. What is Load Balancing?

Load balancing means distributing incoming traffic across multiple servers or EC2 instances.

Instead of sending all users to one instance, a Load Balancer distributes requests across multiple instances.

Think of a Load Balancer as a traffic controller that directs incoming requests to different servers.

### How Does Load Balancing Work?

In AWS, **Elastic Load Balancing (ELB)** sits between your users and your EC2 instances.

When traffic reaches the Load Balancer, it forwards requests to the available instances behind it.

These instances are often called **targets** or backend instances.

The Load Balancer also performs health checks to determine which instances are healthy and able to respond.

If an instance becomes unhealthy, the Load Balancer stops sending traffic to it and redirects requests to other healthy instances.

### Example: Restaurant

Imagine a busy restaurant with only one chef.

If all customers place their orders at the same time, the chef will quickly become overwhelmed.

However, if you have multiple chefs and a manager directing orders to them, the workload can be shared.

Each chef handles part of the workload, allowing customers to receive their orders more efficiently.

In this example:

- The chefs represent EC2 instances.
- The manager represents the Load Balancer.
- The customer orders represent incoming requests.

### What is a Reverse Proxy?

A reverse proxy sits between users and backend servers.

It receives requests from users and forwards them to the appropriate server.

A reverse proxy can also:

- Route traffic based on URLs.
- Route requests to different services.
- Support microservice architectures.
- Handle other application-level traffic features.

For example, an Application Load Balancer can route traffic to different target groups based on the content of incoming requests.

### Load Balancing Example

Imagine you have three EC2 instances running the same application.

A Load Balancer sits in front of these instances and distributes incoming traffic across all three.

If one instance fails, the Load Balancer stops sending traffic to it and redirects requests to the remaining healthy instances.

This helps provide a smoother experience for users.

---

## 52. Why Use a Load Balancer?

Load Balancers provide several benefits when building applications in AWS.

### 1. Distributing the Workload

The main purpose of a Load Balancer is to distribute incoming traffic across multiple instances.

This prevents one instance from becoming overloaded and helps improve the user experience.

### 2. Single Point of Access

Without a Load Balancer, users might need to connect directly to individual EC2 instances.

With a Load Balancer, users access its DNS endpoint.

The Load Balancer directs traffic to the correct instances behind the scenes.

Users do not need to know the individual IP addresses of your EC2 instances.

### 3. Handling Instance Failures

If an instance fails or becomes unhealthy, the Load Balancer stops sending traffic to it.

Instead, it redirects traffic to other healthy instances.

This helps prevent interruptions when an individual instance becomes unavailable.

### 4. Health Checks

Load Balancers regularly check the health of the instances they send traffic to.

If an instance becomes unhealthy, the Load Balancer can stop sending traffic to it.

This helps direct users towards instances that can successfully handle their requests.

### 5. SSL/TLS Termination

Load Balancers can manage SSL/TLS certificates and HTTPS traffic.

This is commonly known as **SSL/TLS termination**.

The Load Balancer handles the encryption and decryption of HTTPS traffic before forwarding requests to backend instances.

This reduces the amount of work required by your EC2 instances.

AWS Certificate Manager (ACM) can manage SSL/TLS certificates for supported Load Balancer configurations.

### 6. Sticky Sessions

Sticky sessions are also known as **session persistence**.

They allow a Load Balancer to send requests from the same user to the same backend instance for a period of time.

This is useful when an application stores session information locally on an individual server.

For example, if a user logs into a website, sticky sessions can help ensure their subsequent requests go to the same instance.

Application Load Balancers support this through cookie-based stickiness.

### 7. High Availability Across Availability Zones

Load Balancers can distribute traffic across multiple Availability Zones.

This helps keep your application available if one Availability Zone experiences an issue.

If an instance or an entire Availability Zone becomes unavailable, traffic can be redirected to healthy instances in other zones.

### 8. Separating Public and Private Traffic

Load Balancers can be configured to handle different types of traffic.

For example:

- An **internet-facing Load Balancer** handles traffic from the public internet.
- An **internal Load Balancer** handles traffic within your private network.

This helps control how traffic moves through your infrastructure.

---

## 53. Why Use an Elastic Load Balancer?

**Elastic Load Balancing (ELB)** is AWS's managed Load Balancing service.

A managed service means AWS handles much of the underlying infrastructure, maintenance and availability.

Instead of building and maintaining your own Load Balancer, you can use ELB and let AWS manage the service.

### Benefits of Elastic Load Balancing

**1. AWS Manages the Infrastructure**

AWS manages the underlying infrastructure required to operate the Load Balancer.

You do not need to build and maintain the Load Balancer infrastructure yourself.

**2. Automatic Maintenance and Upgrades**

AWS handles maintenance and service updates behind the scenes.

If you manage your own Load Balancer, you would need to handle updates, maintenance and potential downtime yourself.

**3. Less Configuration and Maintenance**

ELB provides the underlying Load Balancing infrastructure.

You can focus on configuring your listeners, routing rules and target groups while AWS manages the service itself.

### DIY vs Managed Load Balancers

You can build and manage your own Load Balancer using tools such as:

- NGINX.
- HAProxy.
- Traefik.

However, managing your own Load Balancer means you are responsible for:

- Maintenance.
- Monitoring.
- Scaling.
- Updates.
- Fault tolerance.
- Availability.

With ELB, AWS manages much of this work.

### Integration with Other AWS Services

ELB integrates with several AWS services.

**Amazon EC2**

ELB works with EC2 instances to distribute incoming traffic across your application servers.

**Auto Scaling Groups**

ELB integrates with Auto Scaling Groups.

When new EC2 instances are launched, they can automatically be registered with the Load Balancer so they can receive traffic.

**AWS Certificate Manager (ACM)**

ACM manages SSL/TLS certificates.

These certificates can be used with supported Load Balancers to handle HTTPS traffic.

**Amazon CloudWatch**

ELB integrates with CloudWatch, allowing you to monitor Load Balancer performance and health metrics.

**Amazon Route 53**

Route 53 is AWS's DNS service.

It can route users to your Load Balancer using a domain name.

**AWS WAF**

AWS WAF stands for Web Application Firewall.

It helps protect web applications from common web-based attacks and can integrate with supported Load Balancers.

**AWS Global Accelerator**

Global Accelerator can improve the availability and performance of applications for users connecting from different geographical locations.

---

## 54. Health Checks

Health checks allow a Load Balancer to determine whether the instances receiving traffic are healthy and able to respond to requests.

Without health checks, a Load Balancer might continue sending traffic to an instance that is unavailable or not working correctly.

### How Do Health Checks Work?

A Load Balancer performs health checks by sending requests to a specific port and route on an instance.

For example, an application might have a health check endpoint:

```text
/health
```

The Load Balancer sends an HTTP request to this endpoint to check whether the application is working correctly.

The response helps determine whether the instance should continue receiving traffic.

### Healthy Response

If the instance returns an HTTP `200 OK` response, it is generally considered healthy, provided the response matches the configured health check settings.

The Load Balancer continues sending traffic to that instance.

### Unhealthy Response

If the instance returns an unexpected response or fails to respond, it may be marked as unhealthy.

The Load Balancer stops sending traffic to that instance and redirects requests to other healthy instances.

The exact response codes and health check behaviour depend on the Load Balancer configuration.

### Example

Imagine you have three EC2 instances running behind a Load Balancer.

One instance suddenly stops responding because of high CPU usage.

The Load Balancer performs a health check and detects that the instance is no longer responding correctly.

It marks the instance as unhealthy and stops sending traffic to it.

The remaining healthy instances continue handling incoming requests.

This helps prevent disruption to users.

---

## 55. Types of Load Balancers on AWS

AWS offers four main types of Elastic Load Balancers, each designed for different workloads.

1. Classic Load Balancer (CLB).
2. Application Load Balancer (ALB).
3. Network Load Balancer (NLB).
4. Gateway Load Balancer (GWLB).

### 1. Classic Load Balancer (CLB)

The Classic Load Balancer is the older generation of AWS Load Balancers.

It is still available, but it is generally not recommended for new applications.

It supports:

- HTTP.
- HTTPS.
- TCP.
- SSL.

It provides basic Load Balancing but does not offer all the advanced features available in newer Load Balancers.

### 2. Application Load Balancer (ALB)

The Application Load Balancer is designed for modern web applications.

It supports:

- HTTP.
- HTTPS.
- WebSocket traffic.

The ALB operates at **Layer 7 (Application Layer)** of the OSI model.

This means it can make routing decisions based on the content of incoming requests.

For example, it can route traffic based on:

- URLs.
- HTTP headers.
- Query parameters.
- Cookies.

ALBs are particularly useful for:

- Modern web applications.
- Microservices.
- Container-based applications.
- Applications that need content-based routing.

Example:

```text
/users  → User service
/orders → Order service
```

Requests to `/users` are sent to the user service, while requests to `/orders` are sent to the order service.

### 3. Network Load Balancer (NLB)

The Network Load Balancer operates at **Layer 4 (Transport Layer)** of the OSI model.

It supports:

- TCP.
- UDP.
- TLS.

NLBs are designed for high-performance applications that require very low latency and high throughput.

They can handle millions of requests per second, making them useful for:

- Real-time gaming.
- High-frequency trading systems.
- High-throughput network applications.

Unlike an ALB, an NLB does not make routing decisions based on application-level information such as URLs or HTTP headers.

### 4. Gateway Load Balancer (GWLB)

The Gateway Load Balancer operates at **Layer 3 (Network Layer)** of the OSI model.

It works with IP traffic and is designed to deploy, scale and manage third-party network appliances.

Examples include:

- Firewalls.
- Intrusion detection systems.
- Intrusion prevention systems.
- Network traffic analysis tools.

It is useful in more complex networking environments where you need to inspect and control network traffic.

### Comparing the Four Load Balancers

| Load Balancer | OSI Layer | Main Use Case |
|---|---|---|
| Classic Load Balancer (CLB) | Layer 4 and Layer 7 | Older applications and basic Load Balancing. |
| Application Load Balancer (ALB) | Layer 7 | Modern web applications and content-based routing. |
| Network Load Balancer (NLB) | Layer 4 | High performance, low latency and high throughput. |
| Gateway Load Balancer (GWLB) | Layer 3 | Third-party network appliances and traffic inspection. |

AWS generally recommends using the newer generation Load Balancers for new applications.

### Internal vs Internet-Facing Load Balancers

Load Balancers can also be configured as either internet-facing or internal.

**Internet-Facing Load Balancers**

These receive traffic from the public internet.

For example, you could use an internet-facing ALB to handle requests from users accessing your website.

**Internal Load Balancers**

These distribute traffic within your private network.

For example, you could use an internal ALB to route traffic between different services inside your VPC.

### Which Load Balancer Should You Use?

**Application Load Balancer (ALB)**

Use an ALB for modern web applications that require content-based routing.

It is particularly useful for HTTP, HTTPS, microservices and container-based applications.

**Network Load Balancer (NLB)**

Use an NLB when your application requires high performance, low latency and large volumes of TCP, UDP or TLS traffic.

**Gateway Load Balancer (GWLB)**

Use a GWLB when you need to deploy and manage network appliances such as firewalls and traffic inspection systems.

**Classic Load Balancer (CLB)**

CLB is an older option that may still be used for existing applications. Newer Load Balancers generally offer more features and capabilities.

## 56. Load Balancer Security Groups

When using a Load Balancer with EC2 instances, each should have its own Security Group.

A Security Group acts as a virtual firewall that controls inbound and outbound traffic.

### Load Balancer Security Group

The Load Balancer Security Group controls which users can access the Load Balancer.

For a public website, you might allow:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| HTTP | 80 | `0.0.0.0/0` | Allows HTTP traffic from anywhere |
| HTTPS | 443 | `0.0.0.0/0` | Allows HTTPS traffic from anywhere |

`0.0.0.0/0` means any IPv4 address.

### EC2 Instance Security Group

The EC2 instances behind the Load Balancer should only accept traffic from the Load Balancer's Security Group.

For example:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| HTTP | 80 | Load Balancer Security Group | Allows traffic from the Load Balancer |

This prevents users from accessing the backend EC2 instances directly through the public internet.

### How Traffic Flows

1. A user accesses your website.
2. The request reaches the Load Balancer.
3. The Load Balancer forwards the request to a healthy EC2 instance.
4. The EC2 instance accepts the request because its Security Group allows traffic from the Load Balancer.

The Load Balancer acts as the public entry point, while the backend instances remain protected.

---

## 57. Application Load Balancer (ALB)

An **Application Load Balancer (ALB)** distributes incoming HTTP and HTTPS traffic across different targets.

It operates at **Layer 7 (Application Layer)** of the OSI model.

Unlike a Network Load Balancer, an ALB can inspect application-level information and make routing decisions based on:

- URL paths.
- HTTP headers.
- Cookies.
- Query strings.
- Hostnames.

### Target Groups

A target group is a collection of resources that receive traffic from a Load Balancer.

An ALB can send traffic to:

- EC2 instances.
- ECS tasks (containers).
- Lambda functions.
- Private IP addresses.

This allows different applications and services to operate behind one Load Balancer.

### Supported Protocols

**HTTP/2**

Allows multiple requests and responses to be handled over a single connection, improving communication efficiency.

**WebSockets**

Allows two-way communication between a client and server over a persistent connection.

Useful for:
- Chat applications.
- Live dashboards.
- Real-time notifications.
- Collaborative applications.

ALBs are particularly useful for modern websites, microservices and container-based applications.

---

## 58. Application Load Balancer – Advanced Routing

An ALB can route requests to different target groups depending on the information contained in the incoming request.

### 1. Path-Based Routing

Routes traffic based on the URL path.

| URL Path | Target Group |
|---|---|
| `/users` | User service |
| `/posts` | Post service |
| `/comments` | Comments service |

For example, a request to `/users` is sent to the user service.

This is useful for applications built using microservices.

### 2. Host-Based Routing

Routes traffic based on the hostname.

| Hostname | Target Group |
|---|---|
| `blog.example.com` | Blog service |
| `news.example.com` | News service |

Multiple websites can use the same ALB while sending traffic to different applications.

### 3. Query String-Based Routing

An ALB can use query strings to determine where a request should go.

For example:

```text
https://example.com/products?category=electronics
```

The ALB can use the query string to route the request according to its configured rules.

### 4. Header-Based Routing

An ALB can inspect HTTP headers and use them to route traffic.

For example, requests containing certain headers can be sent to different target groups.

### 5. Container-Based Applications

ALBs work well with Docker and Amazon ECS.

They can route requests to different containerised applications based on configured routing rules.

**Dynamic Port Mapping**

ECS containers can run on different ports.

An ALB supports dynamic port mapping, allowing it to send traffic to the correct port where a container is running.

This makes it easier to deploy and scale containers across EC2 instances.

### ALB vs Classic Load Balancer

An ALB offers more advanced routing features than the older Classic Load Balancer.

It can use one Load Balancer to manage multiple applications through different target groups.

---

## 59. Application Load Balancer – HTTP Traffic

An ALB receives HTTP or HTTPS requests and forwards them to the appropriate target group.

Each target group can handle a different part of an application.

For example:

- User profile service.
- Product search service.
- Payment service.

### Health Checks

ALBs use health checks to monitor registered targets.

If a target becomes unhealthy, the ALB stops sending new traffic to it and directs requests to healthy targets.

This helps prevent users from being sent to servers that cannot process their requests.

### Independent Services

Using separate target groups allows different parts of an application to be managed independently.

For example, if the search service receives more traffic, you can scale its resources without necessarily scaling the user profile service.

---

## 60. Application Load Balancer – Target Groups

A **target group** is a collection of resources that an ALB forwards incoming traffic to.

Each target group can handle a different application or service.

### Types of Targets

**1. EC2 Instances**

An ALB can distribute traffic across multiple EC2 instances.

These instances can be managed by an Auto Scaling Group, which can automatically add or remove instances based on demand.

**2. ECS Tasks**

An ALB can send traffic directly to ECS tasks running containerised applications.

For example, separate ECS services could handle:
- User management.
- Product searches.
- Payment processing.

**3. Lambda Functions**

An ALB can forward HTTP or HTTPS requests to AWS Lambda.

The ALB converts the request into a JSON event that the Lambda function can process.

This is useful for serverless applications.

**4. Private IP Addresses**

An ALB can send traffic to supported private IP addresses.

This allows it to route traffic to resources that are not registered as EC2 instances.

### Multiple Target Groups

One ALB can use multiple target groups.

| Target Group | Purpose |
|---|---|
| Users | Handles user requests |
| Search | Handles search requests |
| Payments | Handles payment requests |

The ALB uses its routing rules to decide which target group receives each request.

### Target Group Health Checks

Health checks are configured at the target group level.

If a target becomes unhealthy, the ALB stops sending traffic to it.

Health check behaviour depends on the target type. Lambda targets do not use the same regular health check process as EC2 instance and IP targets.

---

## 61. Application Load Balancer – Additional Features

### 1. ALB DNS Name

When you create an ALB, AWS automatically provides a DNS hostname.

You can use this hostname to access your application through the Load Balancer.

If you want users to access your application through a custom domain, you can use Amazon Route 53 to point your domain towards the ALB.

For example:

```text
www.example.com
        |
        v
Application Load Balancer DNS name
        |
        v
EC2 instances / Target Groups
```

### 2. Client IP Address

When a client connects to an ALB, the connection terminates at the Load Balancer.

The ALB then creates a separate connection to the backend target.

This means the backend application may see the ALB as the immediate source of the connection rather than the original client.

The ALB can pass the original client's IP address through an HTTP header:

```text
X-Forwarded-For
```

Your application can read this header to identify the original client.

This is useful for:
- Logging.
- Security monitoring.
- IP-based rate limiting.
- Auditing.
- Analytics.

### 3. Other Forwarded Headers

| Header | Purpose |
|---|---|
| `X-Forwarded-For` | Identifies the original client IP address |
| `X-Forwarded-Port` | Identifies the port the client used |
| `X-Forwarded-Proto` | Identifies whether the client used HTTP or HTTPS |

**Security consideration:** Only trust forwarded headers when they come through a trusted Load Balancer or proxy. Do not automatically trust them if users can access your application directly.

---

## 62. Network Load Balancer (NLB)

A **Network Load Balancer (NLB)** is designed for applications that require high performance, low latency and the ability to handle large volumes of traffic.

Unlike an ALB, which operates at Layer 7, an NLB operates at **Layer 4 (Transport Layer)** of the OSI model.

It supports:
- TCP.
- UDP.
- TLS.

### Main Features

**High Performance**

NLBs are designed to handle large amounts of traffic while maintaining low latency.

They are useful for:
- Financial services.
- Real-time trading platforms.
- Gaming servers.
- Real-time communication systems.
- High-throughput applications.

**Static IP Addresses**

An NLB provides a static IP address for each enabled Availability Zone.

This is useful when external systems need to connect to a predictable IP address.

For example, some organisations use IP allowlisting, where only specific IP addresses are permitted to connect.

You can also associate an Elastic IP address with an NLB.

### Costs

NLBs are a paid AWS service. Costs can include Load Balancer usage and data processing.

Always check current AWS pricing before using one.

---

## 63. Network Load Balancer – TCP (Layer 4)

Layer 4 is known as the **Transport Layer** of the OSI model.

It handles communication using protocols such as:

- TCP (Transmission Control Protocol).
- UDP (User Datagram Protocol).

An NLB operates at this layer and distributes network traffic to the appropriate targets.

### How Does an NLB Handle Traffic?

An NLB receives incoming traffic and forwards it to the appropriate target group using its configured listeners and rules.

For example, you could have two applications:

- User application.
- Search application.

You can configure different listeners and target groups to direct traffic to each application.

### NLB vs ALB

An important difference is that an NLB does not inspect application-level information such as:

- HTTP headers.
- URL paths.
- Query strings.

For example:

- An ALB can route traffic based on `/users` or `/search`.
- An NLB routes traffic using transport-level information, such as protocol and port.

### SSL/TLS Termination

An NLB can use TLS listeners to terminate encrypted connections.

It can also use TCP listeners to pass encrypted traffic through to backend targets.

### When Should You Use an NLB?

Use an NLB when your application requires:

- High network performance.
- Low latency.
- Large volumes of TCP or UDP traffic.
- Transport-level routing.
- Static IP addresses.

---

## 64. Sticky Sessions

Sticky sessions are also known as **session affinity**.

They allow a Load Balancer to direct requests from the same client to the same backend instance for a configured period.

Normally, a Load Balancer distributes incoming traffic across multiple targets.

However, some applications need users to keep connecting to the same instance.

### How Do Sticky Sessions Work?

For Application Load Balancers, sticky sessions commonly use cookies.

The cookie helps the Load Balancer identify which target the client was previously connected to.

You can configure how long the client remains associated with that target.

Once the cookie expires, the client may be directed to a different target.

### Example: E-Commerce Website

Imagine an e-commerce website running across multiple EC2 instances.

A user logs in and adds products to their shopping basket.

If the application stores the user's session information locally on one EC2 instance, that information might not be available if the next request goes to another instance.

Sticky sessions help by directing the user's requests to the same instance.

### Sticky Sessions Across Load Balancers

- **Application Load Balancer:** Supports cookie-based stickiness.
- **Classic Load Balancer:** Supports cookie-based session stickiness.
- **Network Load Balancer:** Supports source IP-based stickiness for applicable target group configurations.

### Disadvantages

**Uneven Traffic Distribution**

One EC2 instance might end up handling more users than another, causing an imbalance.

**Reduced Flexibility**

The Load Balancer has less flexibility when distributing a user's requests across available targets.

**Instance Failures**

If the instance handling a user's session fails, the user may lose session information stored only on that instance.

### When Should You Use Sticky Sessions?

Sticky sessions can be useful when an application stores session information locally.

However, a better long-term approach is often to store session data centrally.

For example, you could use:
- A shared database.
- Amazon ElastiCache.

This allows users to connect to different healthy instances without losing their session information.

---

## 65. SSL/TLS – Basics

SSL and TLS are security protocols used to protect communication between users and applications.

They encrypt data while it travels between a client and a server. This is known as **encryption in transit**.

### What Is an SSL Certificate?

SSL stands for **Secure Sockets Layer**.

It was an older security protocol designed to create encrypted connections between clients and servers.

Certificates help establish the identity of a website and support secure communication.

For example, when you visit a website using HTTPS, your browser uses a certificate to help verify the website's identity and establish an encrypted connection.

### SSL vs TLS

SSL is outdated and is no longer considered secure.

Its modern replacement is **TLS (Transport Layer Security)**.

| Protocol | Description |
|---|---|
| SSL | Older security protocol |
| TLS | Modern replacement for SSL |

Although people still commonly say SSL certificate, they are usually referring to a TLS certificate.

Modern applications should use TLS rather than outdated SSL protocols.

### Encryption in Transit

Encryption in transit protects data while it travels between two systems.

For example, when you enter your login details on a website using HTTPS, TLS helps encrypt the information as it travels between your browser and the website.

This makes it much harder for someone intercepting the network traffic to read the information.

### Certificate Authorities (CAs)

Certificates are issued by trusted organisations called **Certificate Authorities (CAs)**.

They verify information about a domain or organisation before issuing a certificate.

Examples include:
- DigiCert.
- Sectigo.
- Let's Encrypt.
- GlobalSign.

### Certificate Expiration

SSL/TLS certificates have an expiration date and must be renewed.

If a certificate expires, users may receive a security warning when visiting the website.

### AWS Certificate Manager (ACM)

AWS provides **AWS Certificate Manager (ACM)** to help create, manage and renew supported SSL/TLS certificates.

It also integrates with services such as Elastic Load Balancing.

---

## 66. Load Balancer – SSL/TLS Certificates

Load Balancers can use SSL/TLS certificates to secure communication between users and applications.

This is particularly useful for public-facing applications that accept HTTPS traffic.

### X.509 Certificates

**X.509** is a standard format used for digital certificates.

It contains information that helps identify the certificate owner and establish trust.

Website and application TLS certificates commonly use the X.509 standard.

### AWS Certificate Manager (ACM)

ACM helps you:

- Request certificates.
- Manage certificates.
- Renew eligible certificates.
- Use certificates with supported AWS services.
- Import certificates issued by another Certificate Authority.

ACM integrates with supported AWS Load Balancers, making HTTPS configuration easier.

### HTTPS Listeners

A listener checks incoming connection requests on a particular port and protocol.

| Listener | Port | Purpose |
|---|---:|---|
| HTTP | 80 | Receives unencrypted HTTP traffic |
| HTTPS | 443 | Receives encrypted HTTPS traffic |

When configuring an HTTPS listener, you must select a certificate.

The certificate helps establish a secure TLS connection between the client and the Load Balancer.

### Default Certificates

You can configure a default certificate for an HTTPS listener.

The Load Balancer uses this certificate when no more specific certificate is selected for the requested hostname.

### Security Policies

An HTTPS listener also uses a security policy.

The security policy determines which TLS versions and cryptographic settings are supported.

You should choose a policy that provides strong security while meeting your application's compatibility requirements.

### HTTPS Traffic Flow

There are two common ways to configure traffic between the Load Balancer and backend instances.

**1. HTTPS from Client to Load Balancer, HTTP to Backend**

```text
User
  |
  | HTTPS (encrypted)
  v
Load Balancer
  |
  | HTTP (unencrypted)
  v
EC2 Instance
```

TLS is terminated at the Load Balancer.

The connection between the Load Balancer and the backend uses HTTP, meaning this part of the traffic is not encrypted.

**2. HTTPS from Client to Load Balancer, HTTPS to Backend**

```text
User
  |
  | HTTPS (encrypted)
  v
Load Balancer
  |
  | HTTPS (encrypted)
  v
EC2 Instance
```

Traffic is encrypted between the client and Load Balancer and between the Load Balancer and backend instance.

The backend targets must be configured to support HTTPS.

---

## 67. Server Name Indication (SNI)

**Server Name Indication (SNI)** allows multiple websites with different SSL/TLS certificates to use the same server or Load Balancer.

Without SNI, hosting multiple HTTPS websites with different certificates on the same IP address was more difficult.

### How Does SNI Work?

1. A client, such as a web browser, connects to a server.
2. During the TLS handshake, the client sends the hostname it wants to access.
3. The server uses this hostname to identify the correct certificate.
4. The server presents the matching certificate.
5. If no matching certificate is found, the server may use a default certificate.

### SNI on AWS

SNI is supported by:

- **Application Load Balancer (ALB):** Supports multiple certificates using SNI.
- **Network Load Balancer (NLB):** Supports multiple certificates on TLS listeners using SNI.
- **CloudFront:** Supports SNI.

The older **Classic Load Balancer (CLB)** supports only one SSL certificate per SSL listener.

SNI makes it easier to host multiple secure websites without needing a separate IP address for every certificate.

---

## 68. Elastic Load Balancers – SSL Certificates

Different AWS Load Balancers have different capabilities when managing SSL/TLS certificates.

| Load Balancer | Certificate Support |
|---|---|
| Classic Load Balancer (CLB) | One certificate per SSL listener |
| Application Load Balancer (ALB) | Multiple certificates using SNI |
| Network Load Balancer (NLB) | Multiple certificates using SNI on TLS listeners |

### Classic Load Balancer (CLB)

- Supports one SSL/TLS certificate per SSL listener.
- Multiple domains with different certificates may require multiple Classic Load Balancers.

### Application Load Balancer (ALB)

- Supports multiple SSL/TLS certificates on the same HTTPS listener using SNI.
- Allows different domains to use different certificates.

### Network Load Balancer (NLB)

- Supports multiple SSL/TLS certificates using SNI on TLS listeners.
- Useful for high-performance applications requiring encrypted connections.

The newer ALB and NLB offer more flexibility when managing multiple certificates.

---

## 69. Connection Draining

Connection draining allows existing connections to finish before an EC2 instance is removed from a Load Balancer.

This helps prevent users from having their requests interrupted when an instance is being removed.

For example, an instance might be removed because:
- It is being terminated during scaling.
- It has become unhealthy.
- It is being replaced during maintenance.

### How Does Connection Draining Work?

1. The Load Balancer stops sending new requests to the instance.
2. Existing requests and connections are allowed to finish.
3. Once the draining period ends, the instance is deregistered from the Load Balancer.

### Connection Draining vs Deregistration Delay

AWS uses different terminology depending on the Load Balancer:

| Load Balancer | Term |
|---|---|
| Classic Load Balancer (CLB) | Connection draining |
| Application Load Balancer (ALB) | Deregistration delay |
| Network Load Balancer (NLB) | Deregistration delay |

The default deregistration delay for ALB and NLB target groups is **300 seconds (5 minutes)**.

For ALB and NLB, the delay can be configured between 0 and 3,600 seconds.

You can adjust the delay depending on your application:

- **Short requests:** A lower delay may be suitable.
- **Long-running requests:** A longer delay can help prevent interruptions.
- **Immediate removal:** Setting the delay to zero removes the target without waiting for the configured draining period.

---

## 70. What Is an Auto Scaling Group (ASG)?

An **Auto Scaling Group (ASG)** automatically adjusts the number of running EC2 instances based on application demand.

For example, website traffic can increase during busy periods and decrease during quieter periods.

An ASG helps ensure that enough EC2 instances are available to handle changing demand.

### Main Scaling Actions

**Scale Out**

- Increases the number of EC2 instances.
- Happens when application demand increases.
- Provides additional capacity to handle more traffic.

**Scale In**

- Decreases the number of EC2 instances.
- Happens when application demand decreases.
- Removes unnecessary instances to reduce costs.

### Key Features

An ASG can:

- Maintain a minimum number of EC2 instances.
- Enforce a maximum number of instances.
- Launch new instances when demand increases.
- Terminate unnecessary instances when demand decreases.
- Replace unhealthy or terminated instances.
- Automatically register new instances with a Load Balancer.

### Cost of Auto Scaling Groups

Auto Scaling Groups themselves do not have an additional charge.

However, you still pay for the AWS resources they manage, such as EC2 instances and their associated storage.

---

## 71. Auto Scaling Group Capacity Settings

An Auto Scaling Group uses three important settings to control the number of EC2 instances.

### 1. Minimum Capacity

The minimum number of EC2 instances the ASG should maintain.

The ASG will not normally scale below this number.

### 2. Desired Capacity

The target number of EC2 instances the ASG should maintain.

For example, if the desired capacity is 2, the ASG will initially aim to maintain two running instances.

### 3. Maximum Capacity

The maximum number of EC2 instances the ASG is allowed to launch.

This helps prevent the ASG from launching more instances than required and helps control costs.

### Example

Imagine you configure an ASG with:

| Setting | Number of Instances |
|---|---:|
| Minimum capacity | 2 |
| Desired capacity | 3 |
| Maximum capacity | 6 |

The ASG will initially aim to maintain three EC2 instances.

- If traffic increases, it can scale out to a maximum of six instances.
- If traffic decreases, it can scale in, but will not normally go below two instances.

---

## 72. Auto Scaling Groups with Load Balancers

An Auto Scaling Group and a Load Balancer work together to create an application that can handle changing traffic.

### How They Work Together

**1. Users**

Users send requests to an application, such as a website or mobile application.

**2. Load Balancer**

The Load Balancer receives incoming traffic and distributes it across available EC2 instances.

An Application Load Balancer can also perform health checks.

If an instance becomes unhealthy, the Load Balancer stops sending new traffic to it.

**3. Auto Scaling Group**

The ASG adjusts the number of EC2 instances based on demand.

- If traffic increases, it launches additional instances.
- If traffic decreases, it removes unnecessary instances.

New instances can automatically register with the Load Balancer.

**4. Amazon Machine Images (AMIs)**

A custom **Amazon Machine Image (AMI)** can contain a pre-configured operating system, software and application setup.

When the ASG launches a new EC2 instance, it can use this AMI to ensure the instance has the required configuration.

### Overall Architecture

```text
Users
  |
  v
Load Balancer
  |
  v
Healthy EC2 Instances
  |
  v
Auto Scaling Group
  |
  v
Launches or removes EC2 instances
```

New instances are launched using the configured AMI and Launch Template, then registered with the Load Balancer.

This setup provides scalability, availability and consistency.

---

## 73. Auto Scaling Group Attributes

When creating an Auto Scaling Group, you need to configure how new EC2 instances should be launched and managed.

### 1. Launch Templates

A **Launch Template** defines the configuration AWS uses when launching new EC2 instances.

Launch Templates are the modern replacement for older Launch Configurations.

They help ensure that every EC2 instance launched by an ASG uses a consistent configuration.

Important Launch Template settings include:

| Attribute | Description |
|---|---|
| AMI | The machine image used to launch the instance |
| Instance Type | Defines computing resources, such as CPU and memory |
| EC2 User Data | Scripts that run when an instance launches |
| EBS Volumes | Defines the storage volumes attached to the instance |
| Security Groups | Control inbound and outbound network traffic |
| Key Pair | Allows secure SSH access to the instance |
| IAM Role | Gives the instance permissions to access other AWS services |
| Network and Subnet | Defines the VPC and subnets where instances launch |
| Load Balancer | Allows new instances to register with a Load Balancer |

### 2. Auto Scaling Group Settings

The ASG also has its own configuration settings.

**Minimum Size**

The minimum number of EC2 instances the ASG should maintain.

**Maximum Size**

The maximum number of EC2 instances the ASG is allowed to launch.

**Desired Capacity**

The target number of EC2 instances the ASG should initially maintain.

**Scaling Policies**

Define when and how the ASG should scale out or scale in based on demand.

---

## 74. Auto Scaling – CloudWatch Alarms and Scaling

**Amazon CloudWatch** monitors AWS resources and collects metrics to help you understand how your applications and infrastructure are performing.

A **CloudWatch Alarm** monitors a metric and changes its state when that metric reaches a defined threshold.

For example, you could monitor the average CPU utilisation across EC2 instances in an Auto Scaling Group.

### How CloudWatch Works with Auto Scaling Groups

CloudWatch Alarms can work with ASG scaling policies to automatically adjust the number of EC2 instances.

### 1. Scale Out Policy

When application demand increases, CloudWatch can detect that a metric has reached its configured threshold.

For example:

1. Average CPU utilisation rises above 70%.
2. A CloudWatch Alarm is triggered.
3. The scaling policy instructs the ASG to launch additional EC2 instances.

### 2. Scale In Policy

When application demand decreases, CloudWatch can trigger another alarm.

For example:

1. Average CPU utilisation drops below 30%.
2. A CloudWatch Alarm is triggered.
3. The scaling policy instructs the ASG to remove unnecessary EC2 instances.

### Common CloudWatch Metrics

Examples of metrics you can monitor include:

- CPU utilisation.
- Network traffic.
- Disk activity.
- Custom application metrics.

**Important:** Memory utilisation is not automatically available as a standard EC2 metric. You generally need to install and configure the CloudWatch Agent to collect memory metrics.

---

## 75. Auto Scaling Groups – Scaling Policies

Auto Scaling Groups use scaling policies to decide when and how the number of EC2 instances should change.

There are three main types of scaling policies to understand.

### 1. Target Tracking Scaling Policy

Target tracking is one of the easiest scaling policies to configure.

You choose a metric and set a target value that you want the ASG to maintain.

For example:

- Set average CPU utilisation to 40%.
- If CPU utilisation increases above the target, AWS can launch additional EC2 instances.
- If CPU utilisation decreases below the target, AWS can remove unnecessary instances.

AWS automatically adjusts the number of instances to try to maintain the target value.

### 2. Step Scaling Policy

Step scaling uses CloudWatch Alarms to trigger scaling actions.

You can configure different scaling actions depending on how far a metric moves beyond a threshold.

For example:

| CPU Utilisation | Scaling Action |
|---|---|
| Above 70% | Add 2 EC2 instances |
| Above 90% | Add 4 EC2 instances |
| Below 30% | Remove 1 EC2 instance |

This gives you more control over how aggressively your ASG responds to changes in demand.

**Simple Scaling** is another alarm-based policy. It performs a predefined scaling action when an alarm is triggered, while Step Scaling offers more control over different metric thresholds.

### 3. Scheduled Scaling

Scheduled scaling allows you to plan scaling actions in advance.

This is useful when you know that application traffic increases or decreases at predictable times.

For example:

- Every Monday at 10:00 AM, increase the desired capacity.
- Every evening, reduce the desired capacity when traffic decreases.
- Increase capacity before a planned sales event.

Scheduled scaling is useful for applications with predictable traffic patterns.

### Scaling Policy Comparison

| Scaling Policy | How It Works |
|---|---|
| Target Tracking | Maintains a chosen metric around a target value |
| Step Scaling | Uses CloudWatch Alarms to trigger different scaling actions based on metric thresholds |
| Scheduled Scaling | Changes capacity at predetermined times |

These policies allow AWS to respond to unexpected traffic changes or prepare for predictable increases in demand.



## 76. Containers on AWS

### What is Docker?

**Docker** is a platform that makes it easier to build, ship and run applications across different environments.

Docker packages an application together with everything it needs to run, including:

- Application code
- Libraries
- Dependencies
- Software components
- Runtime environment

This package is called a **container**.

### What is a Container?

A container is a lightweight, portable unit that contains an application and everything required to run it.

For example, an application developed on your local machine can be packaged into a container and run on another developer's laptop or a cloud server.

The application behaves consistently across these environments, helping solve the classic *"It works on my machine"* problem.

### Benefits of Docker

- **Portability:** Containers can run in any environment that supports Docker.
- **Consistency:** Applications behave consistently across development, staging and production environments.
- **Speed:** Containers are lightweight and start quickly.
- **Efficiency:** Containers use fewer resources than traditional virtual machines.
- **Simplicity:** Applications and their dependencies are packaged together, making deployment easier.

### How Docker Works

Docker uses two important concepts:

1. **Docker Image:** A blueprint containing everything required to run an application.
2. **Docker Container:** A running instance created from a Docker image.

The process is:

1. Package your application into a Docker image.
2. Use Docker to create a container from that image.
3. Run the container in an environment that supports Docker.

---

## 77. Docker on an Operating System

Docker can be installed on a server, such as an AWS EC2 instance, or on a local machine.

Docker Engine is the software responsible for building and running containers.

Instead of installing multiple applications directly onto the server's operating system, Docker allows each application to run inside its own container.

### How Containers Work on an Operating System

Each container runs an application and its required dependencies.

For example, you could have separate containers running:

- Java
- NGINX
- MySQL

These containers are isolated from each other but share the resources of the host machine, including:

- CPU
- Memory
- Networking

Containers also share the host operating system's kernel while keeping their processes, memory and filesystems isolated.

### Why Containers Are Lightweight

Unlike virtual machines, containers do not need to carry their own complete operating system.

They share the host operating system's kernel, which makes them:

- Faster to start.
- Less resource-intensive.
- More efficient when running multiple applications.

### Example

Imagine running a web application that requires:

- NGINX as the web server.
- Java to run the application.
- MySQL as the database.

Traditionally, these applications could be installed directly onto the server's operating system.

However, this can create dependency and version conflicts.

Docker allows each application to run in its own container with its own dependencies.

For example, you could run different versions of Java in separate containers without them interfering with each other.

---

## 78. Where Are Docker Images Stored?

### What is a Docker Image?

A Docker image is a blueprint for an application.

It contains everything the application needs to run, including its code, libraries, dependencies and configurations.

Once a Docker image has been created, it can be used to launch containers.

### What is a Docker Registry?

A **Docker Registry** is a location where Docker images are stored, managed and distributed.

A registry contains repositories, which act like folders for organising Docker images.

There are two common places to store Docker images.

### Docker Hub

**Docker Hub** is a popular public registry for Docker images.

It allows developers to find, download and share images.

Examples of commonly available images include:

- Ubuntu
- NGINX
- MySQL

You can pull an image from Docker Hub and use it to create a container.

Think of Docker Hub as GitHub for Docker images.

### Amazon ECR

**Amazon Elastic Container Registry (ECR)** is AWS's container image registry.

It allows you to store, manage and retrieve Docker images directly within AWS.

ECR integrates with other AWS services, particularly Amazon ECS and Amazon EKS.

ECR supports:

- Private repositories for images that should only be accessible to authorised users and services.
- Public repositories through the Amazon ECR Public Gallery.

### Public vs Private Repositories

| Public repositories | Private repositories |
|---|---|
| Images can be accessed publicly. | Access is restricted to authorised users and services. |
| Useful for sharing images. | Useful for internal or sensitive images. |
| Examples include Docker Hub and ECR Public Gallery. | Commonly used by organisations to control access. |

---

## 79. Docker vs Virtual Machines

Docker containers and virtual machines (VMs) both allow applications to run in isolated environments, but they work differently.

### Virtual Machines

A virtual machine is a virtual computer that mimics physical hardware.

Each VM has its own:

- Guest operating system.
- Applications.
- Dependencies.
- Allocated hardware resources.

A **hypervisor** is the software responsible for creating and managing multiple virtual machines on the same physical machine.

Examples include running multiple Windows or Linux virtual machines on one physical server.

### Disadvantages of Virtual Machines

- Each VM requires its own operating system.
- They consume more CPU and memory.
- They require more storage.
- They generally take longer to start.

### Docker Containers

Docker uses **containerisation**, which is a lightweight way of isolating applications.

Unlike virtual machines, containers share the host operating system's kernel.

Docker Engine manages the creation and running of containers.

Each container has its own application and dependencies without requiring a complete guest operating system.

### Differences Between Docker and Virtual Machines

| Virtual Machines | Docker Containers |
|---|---|
| Virtualise hardware. | Virtualise at the operating system level. |
| Each VM has its own guest OS. | Containers share the host OS kernel. |
| Managed by a hypervisor. | Managed by Docker Engine. |
| Use more CPU and memory. | Generally use fewer resources. |
| Take longer to start. | Start much faster. |
| Generally require more storage. | Generally lightweight. |

**Main difference:** Virtual machines virtualise hardware, whereas Docker containers isolate applications at the operating system level.

Containers are particularly useful when you need speed, portability and resource efficiency.

---

## 80. Getting Started with Docker

To create and run a Docker container, you first need to create a **Dockerfile**.

### Step 1: Create a Dockerfile

A Dockerfile is a file containing instructions that Docker uses to build an image.

For example:

```dockerfile
FROM ubuntu:18.04

COPY . /app

RUN echo "Setting up application"

CMD ["python", "app.py"]
```

The main Dockerfile instructions include:

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base image to start from. |
| `COPY` | Copies files from your computer into the image. |
| `RUN` | Executes commands during the image build process. |
| `CMD` | Specifies the default command to run when the container starts. |

### Step 2: Build the Docker Image

Once your Dockerfile is ready, use the `docker build` command to create an image.

```bash
docker build -t your-application .
```

- `docker build` builds the image.
- `-t` assigns a name or tag to the image.
- `your-application` is the image name.
- `.` tells Docker to use the current directory as the build context.

### Step 3: Run the Container

Once the image has been created, you can run a container from it.

```bash
docker run your-application
```

This creates and starts a container using your Docker image.

### Step 4: Push and Pull Docker Images

Docker images can be stored in registries such as Docker Hub and Amazon ECR.

**Push:** Uploads an image to a registry.

**Pull:** Downloads an image from a registry.

For example:

```bash
docker push your-application
```

```bash
docker pull your-application
```

This allows you to store images remotely and retrieve them later for deployment.

### The Docker Workflow

1. Write your application.
2. Create a Dockerfile.
3. Build a Docker image.
4. Run a container from the image.
5. Push the image to a registry if required.
6. Pull the image when you need to use it elsewhere.

---

## 81. Container-Related Services on AWS

AWS provides several services for running, managing and storing containers.

### Amazon ECS – Elastic Container Service

**Amazon ECS** is AWS's own container orchestration service.

It is a fully managed service that allows you to run and manage containers without installing and managing your own container orchestration platform.

You can define:

- How many containers to run.
- Which Docker images to use.
- How containers should interact.

### Amazon EKS – Elastic Kubernetes Service

**Amazon EKS** is AWS's managed Kubernetes service.

Kubernetes is an open-source container orchestration platform that automates:

- Container deployment.
- Scaling.
- Management of container applications.

EKS allows you to use Kubernetes on AWS without managing the Kubernetes control plane yourself.

### AWS Fargate

**AWS Fargate** is a serverless compute engine for containers that works with both ECS and EKS.

It removes the need to manage the underlying EC2 instances.

You define the resources your containers need, such as CPU and memory, and Fargate manages the infrastructure.

### Amazon ECR – Elastic Container Registry

**Amazon ECR** is AWS's container image registry.

It allows you to store, manage and retrieve Docker images.

It integrates with services such as ECS and EKS.

### AWS Container Services Summary

| Service | Purpose |
|---|---|
| ECS | AWS-managed container orchestration service. |
| EKS | AWS-managed Kubernetes service. |
| Fargate | Runs containers without managing servers or EC2 instances. |
| ECR | Stores and manages Docker images. |

---

## 82. Amazon ECS – IAM Roles for ECS

When using the **EC2 launch type** with Amazon ECS, two important IAM roles are involved:

1. EC2 Instance Profile.
2. ECS Task Role.

### EC2 Instance Profile

The EC2 instance profile is used by the EC2 instances running the ECS agent.

The ECS agent needs permissions to communicate with other AWS services and manage the containers running on the instance.

Some of its responsibilities include:

- Making API calls to ECS to report container and cluster activity.
- Sending container logs to CloudWatch.
- Pulling Docker images from Amazon ECR.
- Accessing sensitive information through AWS Secrets Manager or Systems Manager Parameter Store.

The instance profile provides the permissions needed for the ECS agent to perform these tasks securely.

### ECS Task Role

Each ECS task can have its own IAM task role.

This role defines which AWS services and resources the application running inside the task can access.

For example:

| Task | Required Permissions |
|---|---|
| Task A | Read data from S3 and write logs to CloudWatch. |
| Task B | Read and write data to DynamoDB. |

These permissions are defined through the task definition.

### Why Are These Roles Important?

IAM roles allow ECS containers to securely interact with AWS services without giving every container unrestricted access.

Each task should only receive the permissions it needs.

This follows the principle of **least privilege**.

---

## 83. Amazon ECS – Load Balancer Integrations

AWS provides different load balancers that can integrate with Amazon ECS.

The appropriate load balancer depends on the type of application and traffic being handled.

### Application Load Balancer (ALB)

An **Application Load Balancer** operates at Layer 7 of the OSI model, the application layer.

It understands HTTP and HTTPS traffic.

It is generally the preferred choice for most ECS web application setups.

Features include:

- Path-based routing.
- Routing traffic to different ECS services and tasks.
- Supporting web applications and microservices.
- Handling HTTP and HTTPS traffic.

**Example:**

Imagine an application with two services:

- `/api` for API requests.
- `/frontend` for the front-end application.

An ALB can use path-based routing to direct traffic to the correct ECS service.

### Network Load Balancer (NLB)

A **Network Load Balancer** operates at Layer 4 of the OSI model, the transport layer.

It handles TCP, UDP and other supported Layer 4 traffic.

It is designed for:

- High throughput.
- Low latency.
- High-performance applications.
- Real-time messaging systems.
- Gaming applications.

NLB can also be used with AWS PrivateLink.

Unlike an ALB, it does not provide advanced Layer 7 features such as path-based routing.

### Classic Load Balancer (CLB)

The **Classic Load Balancer** is an older generation of AWS load balancer.

It has fewer features compared to ALB and NLB.

It is mainly used for legacy applications that still depend on it.

It does not support Fargate.

### Choosing a Load Balancer

| Load Balancer | OSI Layer | Best suited for |
|---|---|---|
| ALB | Layer 7 | Web applications, HTTP/HTTPS and microservices. |
| NLB | Layer 4 | High-performance applications requiring low latency. |
| CLB | Older generation | Legacy applications. |

For most new ECS web applications, ALB is generally the preferred choice. NLB is useful when high performance and Layer 4 traffic handling are required.

---

## 84. Amazon ECR – Elastic Container Registry

**Amazon Elastic Container Registry (ECR)** is AWS's managed container image registry.

It allows you to store, manage and retrieve Docker images within AWS.

Think of it as Docker Hub, but integrated directly with AWS services.

### Private and Public Repositories

ECR supports two types of repositories:

**Private repositories**

- Used to store internal or sensitive Docker images.
- Access is restricted to authorised users and services.
- Suitable for organisations that need to control access to their images.

**Public repositories**

- Used to share Docker images publicly.
- Images can be accessed by other users.
- Available through the Amazon ECR Public Gallery.

### ECR Integration with ECS

ECR integrates with ECS, making it straightforward to deploy Docker images.

You can configure ECS tasks to use images stored in ECR.

ECR is backed by Amazon S3, which provides the underlying storage for container images.

Access to private repositories is controlled using IAM permissions.

If ECS cannot access an image in ECR, IAM permissions should be one of the things you check.

### Additional ECR Features

**1. Vulnerability Scanning**

ECR can scan Docker images for security vulnerabilities.

This helps identify potential security issues within your images.

**2. Image Tagging and Versioning**

You can assign tags to different versions of your Docker images.

For example, you could have:

- `application:v1`
- `application:v2`
- `application:v3`

This makes it easier to manage application updates.

**3. Lifecycle Management**

Lifecycle policies can automatically remove older images that are no longer required.

This helps manage storage and prevent unnecessary image build-up.

---

## 85. Amazon EKS Overview

**Amazon EKS (Elastic Kubernetes Service)** is AWS's managed Kubernetes service.

It allows you to run Kubernetes on AWS without having to manage the Kubernetes control plane yourself.

AWS handles much of the underlying management, including:

- Kubernetes control plane updates.
- Patching.
- Control plane availability and management.

### What is Kubernetes?

Kubernetes is an open-source container orchestration platform.

It automates the deployment, scaling and management of containerised applications.

When applications use multiple containers, Kubernetes helps coordinate and manage them.

### EKS vs ECS

Both ECS and EKS allow you to run and manage containers, but they work differently.

| Amazon ECS | Amazon EKS |
|---|---|
| AWS's own container orchestration service. | AWS's managed Kubernetes service. |
| Uses AWS-specific orchestration. | Uses open-source Kubernetes. |
| Simpler to get started with. | Provides the Kubernetes ecosystem and features. |
| Tightly integrated with AWS. | Can support workloads across different cloud environments. |

EKS is particularly useful if an organisation already uses Kubernetes on-premises or across different cloud providers.

Because Kubernetes is open-source, it can make workloads more portable between environments.

### EKS Launch Options

**EC2**

You manage the EC2 worker nodes that run your containers, while EKS manages the Kubernetes control plane.

**Fargate**

AWS runs your containers using serverless infrastructure.

You do not need to provision or manage EC2 instances.

### Monitoring EKS

Amazon CloudWatch Container Insights can collect information about your EKS clusters, including:

- Logs.
- Metrics.
- Performance information.

This helps you monitor workloads and troubleshoot problems.

### EKS Across Multiple Regions

Organisations can deploy separate EKS clusters across different AWS Regions.

This can help support applications that operate across multiple geographical locations.

---

## 86. Amazon EKS – Architecture Diagram

An EKS architecture combines several AWS services to create a scalable, secure and highly available environment for running Kubernetes workloads.

### EKS Worker Nodes

Worker nodes are EC2 instances that run Kubernetes workloads.

They provide the compute resources required to run containers.

Inside the worker nodes, Kubernetes runs **Pods**.

A Pod is the smallest deployable unit in Kubernetes and can contain one or more containers.

### Auto Scaling Groups (ASG)

Worker nodes can be part of an Auto Scaling Group.

The Auto Scaling Group can adjust the number of EC2 instances based on workload requirements.

For example, if application traffic increases, additional worker nodes can be launched to handle the demand.

### Virtual Private Cloud (VPC)

A **VPC (Virtual Private Cloud)** is your private network within AWS.

The EKS architecture is deployed inside a VPC, allowing its components to communicate while remaining isolated from other AWS networks.

### Availability Zones (AZs)

An EKS architecture can span multiple Availability Zones.

Availability Zones are physically separate locations within an AWS Region.

Deploying worker nodes across multiple AZs helps improve high availability.

If one AZ experiences problems, workloads in other AZs can continue operating.

### Private Subnets

Worker nodes are commonly hosted inside private subnets.

Private subnets help keep infrastructure isolated from direct public internet access.

### Load Balancer

An Elastic Load Balancer distributes incoming application traffic across the available worker nodes or application targets.

This helps prevent traffic from overwhelming a single node.

If a node becomes unhealthy, traffic can be directed towards healthy targets.

### NAT Gateway

A NAT Gateway allows resources inside private subnets to initiate outbound internet connections without being directly accessible from the public internet.

For example, worker nodes can use NAT Gateways to:

- Pull Docker images.
- Download software updates.
- Access external resources.

A NAT Gateway can be deployed in each AZ to support availability across the architecture.

### How the Architecture Works Together

1. Users send requests to the application.
2. The load balancer distributes incoming traffic.
3. Traffic is directed towards the EKS workloads running on worker nodes.
4. Kubernetes Pods run the application containers.
5. Worker nodes can scale through an Auto Scaling Group.
6. NAT Gateways allow private resources to access the internet when required.
7. Multiple AZs help maintain availability if one AZ experiences problems.

This architecture provides a foundation for running scalable, secure and highly available Kubernetes workloads on AWS.

---

## 87. Amazon EKS – Node Types

Amazon EKS provides different options for running Kubernetes worker nodes.

The main options are:

1. Managed Node Groups.
2. Self-Managed Nodes.
3. AWS Fargate.

### Managed Node Groups

Managed Node Groups allow AWS to create and manage the EC2 worker nodes for you.

The nodes are managed through an Auto Scaling Group.

This means you do not need to manually provision and maintain the worker node infrastructure.

You can choose between:

- **On-Demand Instances:** Pay for the compute capacity you use.
- **Spot Instances:** Use spare AWS EC2 capacity at a lower cost, but AWS can reclaim the instances when needed.

Managed Node Groups are useful when you want AWS to handle more of the worker node management.

### Self-Managed Nodes

Self-Managed Nodes give you more control over the worker node infrastructure.

You create and manage the EC2 instances yourself and register them with the EKS cluster.

You can use:

- Amazon EKS-optimised AMIs.
- Your own custom Amazon Machine Images (AMIs).

You can also choose between On-Demand and Spot Instances.

**Benefits:**

- Greater control over the infrastructure.
- More customisation.
- Ability to configure your own AMIs.

However, you are responsible for more maintenance and management.

### AWS Fargate

AWS Fargate allows you to run containers without managing EC2 instances.

AWS manages the underlying infrastructure for you.

You simply define the CPU and memory requirements for your containers, and Fargate handles the infrastructure.

**Benefits:**

- No EC2 instances to manage.
- No worker nodes to maintain.
- Less infrastructure management.
- Easier operational management.

Fargate can be more expensive in some situations compared with managing your own EC2 infrastructure.

### Comparing EKS Node Types

| Node Type | Infrastructure Management | Main Benefit |
|---|---|---|
| Managed Node Groups | AWS manages the worker nodes. | Less maintenance while retaining EC2-based infrastructure. |
| Self-Managed Nodes | You manage the EC2 instances. | Greater control and customisation. |
| Fargate | AWS manages the underlying infrastructure. | No EC2 instances or worker nodes to manage. |

The right option depends on how much control you need over your infrastructure and how much operational management you want to handle.


## 88. Serverless Overview

Serverless is a cloud computing model where the cloud provider manages the underlying infrastructure, allowing developers to focus on writing and deploying code.

Despite the name, servers are still involved. However, developers do not need to manage or maintain them.

With traditional server-based computing, you are responsible for managing:
- Servers and operating systems.
- Infrastructure and capacity.
- Software installation and updates.
- Scaling and availability.

With serverless computing, the cloud provider manages these responsibilities.

### How Serverless Works

1. A developer writes and uploads their application code.
2. The cloud provider manages the infrastructure required to run it.
3. The code runs when triggered by an event or request.
4. The provider automatically manages the resources needed to execute the code.

Serverless services generally charge based on actual usage rather than requiring you to pay for continuously running servers.

---

## 89. Serverless in AWS

AWS provides several serverless services that allow developers to build applications without managing the underlying infrastructure.

Some important AWS serverless services include:

| AWS Service | Purpose |
|---|---|
| AWS Lambda | Runs code without managing servers. |
| Amazon S3 | Object storage for files and data. |
| Amazon DynamoDB | Fully managed NoSQL database. |
| Amazon API Gateway | Creates and manages APIs. |
| Amazon EventBridge | Routes events and triggers automated actions. |
| AWS Fargate | Runs containers without managing servers. |

These services can work together to create complete serverless applications.

### Example Serverless Architecture

An application could use:
- **API Gateway** to receive requests from users.
- **AWS Lambda** to process the requests.
- **DynamoDB** to store and retrieve application data.

AWS manages the infrastructure behind these services, allowing developers to concentrate on application development.

---

## 90. Why AWS Lambda?

AWS Lambda is a serverless compute service that allows you to run code without provisioning or managing servers.

You upload your code to Lambda, and AWS executes it when triggered by an event.

### How Lambda Works

1. You write your application code.
2. You upload the code to AWS Lambda.
3. An event triggers the Lambda function.
4. AWS executes the code.
5. The function returns a result or performs an action.

Lambda automatically handles the underlying infrastructure, including server management and scaling.

### Important Lambda Features

- **Automatic scaling:** Lambda automatically scales depending on the number of incoming requests.
- **Event-driven:** Functions can be triggered by events from other AWS services.
- **Pay-per-use:** You are charged based on the number of requests and the time your code runs.
- **Execution limit:** Each Lambda function invocation can run for a maximum of 15 minutes.
- **No server management:** AWS manages the infrastructure required to execute your code.

---

## 91. Benefits of AWS Lambda

### 1. No Server Management

AWS manages the underlying infrastructure, including server provisioning, maintenance and operating system updates.

### 2. Automatic Scaling

Lambda automatically scales to handle increases or decreases in incoming requests.

You do not need to manually create additional servers or configure scaling policies.

### 3. Pay-per-Use Pricing

You only pay for the compute time consumed while your functions execute, rather than paying for servers that remain running when they are not being used.

### 4. High Availability

AWS manages the infrastructure required to run Lambda functions across its environment, helping provide high availability.

### 5. Integration with AWS Services

Lambda integrates with many AWS services, allowing you to build automated workflows.

For example:
- S3 can trigger a Lambda function when a file is uploaded.
- EventBridge can trigger Lambda functions on a schedule.
- API Gateway can trigger Lambda functions when an API request is received.

### AWS Lambda Free Tier

The commonly advertised Lambda Free Tier includes:
- 1 million requests per month.
- 400,000 GB-seconds of compute time per month.

Check the current AWS pricing and Free Tier conditions, as eligibility and allowances can change.

---

## 92. AWS Lambda Language Support

AWS Lambda supports several programming languages, allowing developers to write functions using languages they are already familiar with.

Supported languages include:

| Language | Description |
|---|---|
| Python | Commonly used for automation, scripting and backend development. |
| Node.js | JavaScript runtime commonly used for web applications and APIs. |
| Java | Used for enterprise applications and backend services. |
| C# (.NET) | Microsoft's programming language and development framework. |
| PowerShell | Commonly used for administration and automation. |
| Ruby | A programming language used for web development and scripting. |

### Custom Runtimes

Lambda also supports custom runtimes through the Lambda Runtime API.

This allows developers to use programming languages that are not directly supported by the standard runtimes.

### Container Images

You can also package Lambda functions as container images and deploy them to AWS Lambda.

This provides flexibility when working with custom dependencies and application environments.

---

## 93. Examples of Serverless Applications

AWS Lambda can be used in many different scenarios, particularly when an application needs to respond automatically to events.

### Example 1: Automatically Creating Image Thumbnails

Imagine a user uploads an image to an Amazon S3 bucket.

A serverless workflow could automatically generate a smaller thumbnail of that image.

**Workflow:**

1. A user uploads an image to an S3 bucket.
2. The upload event triggers an AWS Lambda function.
3. Lambda processes the image and creates a thumbnail.
4. The thumbnail is saved to another S3 bucket.
5. Information about the image can be stored in DynamoDB.

**Architecture:**

`User uploads image → S3 → Lambda → Thumbnail created → S3`

DynamoDB can also store metadata about the uploaded image.

### Example 2: Scheduled Automated Tasks

Lambda can be triggered automatically at specific times using Amazon EventBridge.

For example, you could create a function that runs every day to:
- Generate a daily report.
- Clean up temporary files.
- Send automated notifications.
- Perform scheduled maintenance tasks.

**Workflow:**

1. EventBridge triggers an event based on a schedule.
2. The event invokes an AWS Lambda function.
3. Lambda executes the required task.
4. The function completes without requiring a continuously running server.

**Architecture:**

`EventBridge Schedule → AWS Lambda → Automated Task`

This is useful for tasks that need to run periodically without requiring dedicated servers.

## 94. Amazon Networking

AWS networking connects the different services and resources within your AWS environment.

There are three main AWS networking services:

| Service | Purpose |
|---|---|
| Amazon VPC | Creates a private network where you can launch and isolate AWS resources. |
| Amazon Route 53 | AWS DNS service that translates domain names into IP addresses and routes traffic. |
| Amazon CloudFront | AWS Content Delivery Network (CDN) that delivers content to users from locations closer to them. |

### Amazon VPC – Virtual Private Cloud

A VPC is your own private network within AWS.

It allows you to:
- Isolate your AWS resources.
- Control how resources communicate.
- Define IP address ranges.
- Configure network security.
- Control how traffic enters and leaves your network.

### Amazon Route 53

Route 53 is AWS's Domain Name System (DNS) service.

It translates domain names into IP addresses so users can access applications using domain names rather than remembering IP addresses.

It also supports routing traffic between different locations and endpoints.

### Amazon CloudFront

CloudFront is AWS's Content Delivery Network (CDN).

It delivers content such as images, videos and website files from locations closer to users.

This helps:
- Reduce loading times.
- Improve website performance.
- Deliver content to users globally.
- Reduce the distance data needs to travel.

---

## 95. Understanding CIDR – IPv4

CIDR stands for **Classless Inter-Domain Routing**.

CIDR is a method of defining IP address ranges. It allows you to specify how many IP addresses belong to a particular network.

You've already seen CIDR notation when configuring AWS Security Groups.

For example:

```text
192.168.0.0/24
```

The `/24` determines how large the IP address range is.

### Examples of CIDR Notation

| CIDR | Number of IP Addresses |
|---|---:|
| `192.168.0.0/32` | 1 |
| `192.168.0.0/26` | 64 |
| `192.168.0.0/24` | 256 |
| `192.168.0.0/16` | 65,536 |
| `0.0.0.0/0` | All IPv4 addresses |

CIDR is particularly important when creating VPCs and subnets because it determines which IP addresses are available to your resources.

### The Two Components of CIDR

CIDR notation has two main components:

**1. Base IP Address**

The starting IP address used to define the network range.

For example:

```text
192.168.0.0
```

**2. Prefix Length**

The number after the `/` determines how many bits belong to the network portion of the address.

For example:

```text
192.168.0.0/24
```

A `/24` means the first 24 bits are reserved for the network portion, leaving 8 bits for addresses within the range.

The smaller the number after the slash, the larger the IP address range.

---

## 96. Understanding CIDR – Subnet Mask

The CIDR prefix determines how many IP addresses are available in a network.

IPv4 addresses contain 32 bits, so the number of available addresses can be calculated using:

```text
2^(32 - prefix length)
```

### How the Prefix Changes the IP Range

Every time the prefix decreases by one, the number of IP addresses doubles.

For example:

| CIDR Prefix | Total IP Addresses |
|---|---:|
| `/32` | 1 |
| `/31` | 2 |
| `/30` | 4 |
| `/29` | 8 |
| `/28` | 16 |
| `/27` | 32 |
| `/26` | 64 |
| `/25` | 128 |
| `/24` | 256 |
| `/16` | 65,536 |
| `/8` | 16,777,216 |
| `/0` | 4,294,967,296 |

### Understanding Octets

An IPv4 address contains four octets, each consisting of 8 bits.

For example:

```text
192.168.0.0
```

The four octets are:

```text
192 . 168 . 0 . 0
```

The CIDR prefix determines how much of the address belongs to the network and how much can change within the range.

| CIDR | What Can Change? |
|---|---|
| `/8` | The last three octets |
| `/16` | The last two octets |
| `/24` | The last octet |
| `/32` | Nothing – one specific IP address |

### Common AWS CIDR Ranges

Two commonly used CIDR ranges when designing AWS networks are:

- `/16` – Provides 65,536 IP addresses.
- `/24` – Provides 256 IP addresses.

Understanding CIDR is essential when planning VPCs and dividing them into smaller public and private subnets.

---

## 97. Understanding CIDR – Practical Exercise

Let's practise calculating IP address ranges using CIDR notation.

### Example 1

```text
192.168.0.0/24
```

- `/24` means the final octet can change.
- This provides 256 IP addresses.
- The range is `192.168.0.0` to `192.168.0.255`.

### Example 2

```text
192.168.0.0/16
```

- `/16` means the final two octets can change.
- This provides 65,536 IP addresses.
- The range is `192.168.0.0` to `192.168.255.255`.

### Example 3

```text
134.56.78.123/32
```

- `/32` allows only one IP address.
- This represents the exact IP address `134.56.78.123`.

### Example 4

```text
0.0.0.0/0
```

- `/0` includes every possible IPv4 address.
- It is commonly used as a default route or to allow traffic from any IPv4 address.

**Important:** Using `0.0.0.0/0` in an inbound Security Group rule exposes that particular port to any IPv4 address. Only use it when this level of access is intended and appropriate.

### Practising CIDR

You can use an online CIDR calculator to practise working out IP address ranges, subnet masks and the number of available addresses.

---

## 98. Public vs Private IP Addresses (IPv4)

The Internet Assigned Numbers Authority (IANA) has reserved specific IPv4 address ranges for private networks.

Private IP addresses are commonly used within:
- Home networks.
- Office networks.
- Private AWS VPCs.

### Private IPv4 Address Ranges

There are three main private IPv4 ranges:

| Private IP Range | CIDR | Common Usage |
|---|---|---|
| `10.0.0.0 – 10.255.255.255` | `/8` | Large private networks |
| `172.16.0.0 – 172.31.255.255` | `/12` | Private networks, including common AWS configurations |
| `192.168.0.0 – 192.168.255.255` | `/16` | Commonly used in home networks |

These addresses cannot be routed directly over the public internet.

### Public IP Addresses

Public IP addresses are used to identify resources that need to communicate over the internet.

Unlike private IP addresses, public IP addresses can be routed across the internet.

Any IPv4 address outside the private ranges is generally public, with other special-purpose ranges also excluded.

For example, the `127.0.0.0/8` range is reserved for loopback communication, commonly used to refer to the local machine.

### Key Difference

| Private IP | Public IP |
|---|---|
| Used within private networks. | Used for internet communication. |
| Not directly routable over the public internet. | Routable over the public internet. |
| Can be reused across different private networks. | Must be globally unique while assigned. |
| Commonly used for internal AWS resources. | Used when resources need direct public connectivity. |

---

## 99. Default VPC Walkthrough

When you create an AWS account, AWS automatically creates a **Default VPC** in each AWS Region.

A Default VPC makes it easier to start using AWS services without having to build a network from scratch.

### Key Features of the Default VPC

- AWS automatically creates the VPC.
- It includes subnets across Availability Zones in the Region.
- It has an Internet Gateway attached.
- Its route tables provide internet connectivity.
- Instances launched into its default subnets can automatically receive public IPv4 addresses, subject to the subnet settings.
- EC2 instances receive private IP addresses and can also receive public DNS names when public addressing is enabled.

### Launching an EC2 Instance

When launching an EC2 instance without specifying a VPC or subnet, AWS generally places it into the Default VPC and an available default subnet.

This is why you were previously able to launch an EC2 instance and connect to it without manually creating a VPC.

### Production Environments

For production environments, it is generally best practice to create custom VPCs.

This gives you greater control over:
- Network architecture.
- IP address ranges.
- Public and private subnets.
- Routing.
- Network security.

---

## 100. Default VPC Walkthrough – Part 2

The AWS VPC console allows you to view and manage the networking components of your VPC.

The main sections include:

- Your VPCs.
- Subnets.
- Route Tables.
- Internet Gateways.
- Network ACLs.

### 1. Your VPCs

The VPC section displays the VPCs created in your AWS account.

When selecting the Default VPC, you can view its IPv4 CIDR range.

A commonly used Default VPC range is:

```text
172.31.0.0/16
```

This provides 65,536 IPv4 addresses.

You can also view:
- CIDR blocks.
- Route tables.
- Network ACLs.
- VPC Flow Logs.

VPC Flow Logs are not enabled by default. They can be configured to capture information about IP traffic going to and from network interfaces within your VPC.

### 2. Subnets

Subnets divide your VPC into smaller networks.

The Default VPC includes default subnets across the Availability Zones in the Region.

For example, a subnet with a `/20` CIDR range provides:

```text
2^(32 - 20) = 4,096 IP addresses
```

However, AWS reserves five IPv4 addresses in every subnet.

This leaves:

```text
4,096 - 5 = 4,091 usable IP addresses
```

Each subnet belongs to one Availability Zone.

Having subnets across multiple Availability Zones helps you build highly available architectures.

### 3. Route Tables

Route tables determine where network traffic is directed.

They contain rules that specify where traffic should go based on its destination IP address.

For example, a route table can direct internet-bound traffic to an Internet Gateway.

### 4. Internet Gateway

An Internet Gateway allows resources in a VPC to communicate with the internet when the necessary routing and public IP configuration are in place.

### 5. Automatic Public IP Assignment

The Default VPC's subnets generally have automatic public IPv4 address assignment enabled.

This means newly launched EC2 instances can automatically receive public IPv4 addresses.

### Important VPC Components

| Component | Purpose |
|---|---|
| VPC | Your private network in AWS. |
| Subnet | A smaller network within your VPC. |
| Route Table | Controls where network traffic is directed. |
| Internet Gateway | Allows communication between your VPC and the internet. |
| Network ACL | Controls traffic entering and leaving a subnet. |

---

## 101. VPC – Subnets (IPv4)

A subnet is a smaller network within a VPC.

Subnets allow you to divide your VPC into separate networks and organise resources across different Availability Zones.

### Why Use Subnets?

Subnets help you:
- Separate public-facing resources from private resources.
- Improve network organisation.
- Control network traffic.
- Distribute resources across Availability Zones.
- Build highly available architectures.

### Public vs Private Subnets

**Public Subnet**

A public subnet has a route to an Internet Gateway through its associated route table.

Resources also need suitable public IP addressing and security configuration to communicate directly with the internet.

**Private Subnet**

A private subnet does not have a direct route to an Internet Gateway.

Resources inside private subnets are commonly used for:
- Databases.
- Backend applications.
- Internal services.
- Sensitive workloads.

Private resources can still access the internet through a NAT Gateway when configured correctly.

### AWS Reserved IP Addresses

AWS reserves five IPv4 addresses in every subnet.

These addresses are not available for assignment to your resources.

For example, consider this subnet:

```text
10.0.0.0/24
```

It contains 256 total IP addresses.

AWS reserves the following five:

| IP Address | Purpose |
|---|---|
| `10.0.0.0` | Network address. |
| `10.0.0.1` | Reserved for the VPC router. |
| `10.0.0.2` | Reserved for Amazon-provided DNS. |
| `10.0.0.3` | Reserved for future use. |
| `10.0.0.255` | Reserved for network broadcast purposes. |

AWS does not support IPv4 broadcast in the traditional sense, but the final address is still reserved.

This leaves:

```text
256 - 5 = 251 usable IP addresses
```

### Planning Subnet Sizes

When creating subnets, remember that five IPv4 addresses are reserved by AWS.

For example, imagine you need 29 usable IP addresses for EC2 instances.

**Option 1: `/27`**

```text
2^(32 - 27) = 32 IP addresses
```

After subtracting the five reserved addresses:

```text
32 - 5 = 27 usable IP addresses
```

This is not enough.

**Option 2: `/26`**

```text
2^(32 - 26) = 64 IP addresses
```

After subtracting the five reserved addresses:

```text
64 - 5 = 59 usable IP addresses
```

A `/26` subnet would therefore be suitable.

---

## 102. Internet Gateway (IGW)

An Internet Gateway (IGW) allows resources within a VPC to communicate with the internet.

For example, an EC2 instance with a public IPv4 address can use an Internet Gateway to send and receive internet traffic when the appropriate routing and security rules are configured.

### Key Features of an Internet Gateway

- **Horizontally scalable:** Automatically handles increasing amounts of traffic.
- **Highly available:** AWS manages the infrastructure to avoid a single point of failure.
- **Redundant:** Designed to provide reliable internet connectivity.
- **Managed by AWS:** No server maintenance or capacity management is required.

### Creating an Internet Gateway

An Internet Gateway is not automatically created when you create a custom VPC.

You need to:

1. Create an Internet Gateway.
2. Attach it to your VPC.
3. Configure your subnet's route table.
4. Add a route directing internet-bound traffic to the Internet Gateway.

For example:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

The first route allows communication within the VPC.

The second route directs all other IPv4 traffic towards the Internet Gateway.

### Important Rules

- A VPC can have only one attached Internet Gateway at a time.
- An Internet Gateway can only be attached to one VPC at a time.
- Attaching an Internet Gateway alone does not automatically provide internet access to your resources.
- Route tables and public IP addressing must also be configured correctly.

---

## 103. Bastion Hosts

A Bastion Host is an EC2 instance that acts as a secure entry point into a private network.

It allows administrators to connect to private EC2 instances without exposing those instances directly to the internet.

### Why Use a Bastion Host?

Imagine you have an EC2 instance inside a private subnet.

The instance does not have direct internet access, but you still need to connect to it to:
- Perform maintenance.
- Install updates.
- Troubleshoot issues.
- Manage applications.

A Bastion Host provides a way to access these private instances securely.

### How a Bastion Host Works

1. Launch a Bastion Host EC2 instance in a public subnet.
2. Give it a public IP address so administrators can connect to it.
3. Connect to the Bastion Host using SSH.
4. From the Bastion Host, connect to the private EC2 instance using its private IP address.

**Connection flow:**

```text
Administrator
      |
      | SSH
      v
Bastion Host
(Public Subnet)
      |
      | SSH using private IP
      v
Private EC2 Instance
(Private Subnet)
```

### Security Group Configuration

The Bastion Host's Security Group should:
- Allow inbound SSH traffic on port `22`.
- Restrict the source to trusted IP addresses, such as your office's public IP.

The private EC2 instance's Security Group should:
- Allow inbound SSH traffic from the Bastion Host's Security Group.

This prevents private instances from accepting SSH connections directly from the public internet.

---

## 104. NAT Gateway

NAT stands for **Network Address Translation**.

A NAT Gateway is an AWS-managed service that allows resources in a private subnet to access the internet without allowing unsolicited inbound connections from the internet.

### Why Use a NAT Gateway?

Private instances often need internet access to:
- Download software updates.
- Install packages.
- Access external APIs.
- Retrieve application dependencies.

However, you may not want these instances to be directly accessible from the internet.

A NAT Gateway solves this problem by allowing outbound internet connectivity while keeping private instances without public IP addresses.

### How a NAT Gateway Works

1. Create a NAT Gateway in a public subnet.
2. Associate an Elastic IP address with it.
3. Configure the public subnet's route table to direct internet traffic to the Internet Gateway.
4. Configure the private subnet's route table to direct internet-bound traffic to the NAT Gateway.
5. Private instances can now initiate connections to the internet.

**Connection flow:**

```text
Private EC2 Instance
        |
        v
Private Subnet
        |
        v
NAT Gateway
(Public Subnet)
        |
        v
Internet Gateway
        |
        v
Internet
```

Return traffic for connections initiated by private instances can travel back through the NAT Gateway.

However, the internet cannot initiate new connections directly to those private instances through the NAT Gateway.

### Important NAT Gateway Features

**1. Fully Managed Service**

AWS manages the NAT Gateway, including its maintenance, availability and scaling.

You do not need to manage an EC2 instance or install updates.

**2. High Availability**

A NAT Gateway is highly available within its Availability Zone.

However, it is not automatically redundant across multiple Availability Zones.

**3. Elastic IP Address**

A public NAT Gateway uses an Elastic IP address.

**4. Bandwidth**

A NAT Gateway starts with 5 Gbps of bandwidth and can automatically scale up to 100 Gbps.

**5. No Security Groups**

You do not attach Security Groups to a NAT Gateway.

Traffic filtering is handled through the Security Groups of your resources and the Network ACLs associated with your subnets.

**6. Costs**

NAT Gateways incur charges based on:
- The time the NAT Gateway is provisioned.
- The amount of data processed.
- Applicable data transfer charges.

Monitor usage to avoid unexpected AWS bills.

### Important Configuration Rules

- A public NAT Gateway must be placed in a public subnet.
- It requires an Elastic IP address.
- The public subnet must have a route to an Internet Gateway.
- Private subnets need routes directing internet-bound traffic to the NAT Gateway.
- Resources using the NAT Gateway should be in a different subnet from the NAT Gateway itself.

---

## 105. NAT Gateway – High Availability

A NAT Gateway is highly available within a single Availability Zone.

However, it does not automatically provide high availability across multiple Availability Zones.

### The Problem with Using One NAT Gateway

Imagine you have resources in two Availability Zones:

- Availability Zone A.
- Availability Zone B.

Both sets of resources use one NAT Gateway located in Availability Zone A.

If Availability Zone A experiences an outage, the NAT Gateway becomes unavailable.

This means resources in Availability Zone B could lose their outbound internet connectivity, even if those resources are still running.

### Solution: Multiple NAT Gateways

To improve availability, create a NAT Gateway in each Availability Zone that requires independent outbound connectivity.

For example:

```text
Availability Zone A
Private Subnet
      |
      v
NAT Gateway A
      |
      v
Internet Gateway


Availability Zone B
Private Subnet
      |
      v
NAT Gateway B
      |
      v
Internet Gateway
```

Each private subnet uses the NAT Gateway in its own Availability Zone.

### Benefits

- Reduces dependency on a single Availability Zone.
- Improves fault tolerance.
- Allows resources to maintain outbound internet connectivity if another Availability Zone experiences an outage.
- Avoids unnecessary cross-AZ NAT traffic.

This approach is useful when designing highly available AWS architectures.

---

## 106. NAT Gateway vs NAT Instance

AWS provides two ways to allow resources in private subnets to access the internet:

- NAT Gateway.
- NAT Instance.

Both provide network address translation, but they differ in management, availability, performance and cost.

### Comparison

| Feature | NAT Gateway | NAT Instance |
|---|---|---|
| Availability | Highly available within one AZ. | Depends on the EC2 instance and your configuration. |
| Bandwidth | Starts at 5 Gbps and scales up to 100 Gbps. | Depends on the EC2 instance type. |
| Maintenance | Fully managed by AWS. | You manage the operating system and software. |
| Scaling | Automatically scales. | Requires manual configuration or automation. |
| Cost | Charged per hour and data processed. | Based on EC2 instance costs and associated networking charges. |
| Elastic IP | Required for a public NAT Gateway. | Can use an Elastic IP. |
| Security Groups | Not supported directly. | Can use Security Groups. |
| Bastion Host | Cannot act as a Bastion Host. | Can be configured to act as a Bastion Host. |

### NAT Gateway

A NAT Gateway is generally the preferred option for production environments.

Advantages:
- Managed by AWS.
- Automatically scales.
- High availability within its Availability Zone.
- No operating system maintenance.
- Suitable for high-bandwidth workloads.

The main disadvantages are the hourly and data processing charges, and the fact that you have less control over the underlying service.

### NAT Instance

A NAT Instance is an EC2 instance configured to perform network address translation.

Advantages:
- More control over the networking configuration.
- Can be configured with Security Groups.
- Can be used as a Bastion Host as well.
- May be suitable for specialised or smaller workloads.

Disadvantages:
- Requires operating system maintenance.
- Requires manual scaling.
- You must manage availability and failover.
- Performance depends on the EC2 instance type.
- Requires additional configuration, including disabling source/destination checks.

### Which Should You Use?

For most production workloads, a NAT Gateway is the preferred option because AWS manages the service and automatically handles scaling.

A NAT Instance may be useful when you need additional control over the underlying networking configuration or have a specific use case that justifies managing the EC2 instance yourself.

---

## 107. Networking Access Control List (NACL)

A Network Access Control List (NACL) is a security layer that controls inbound and outbound traffic at the subnet level.

It acts as a filter that determines which traffic is allowed or denied when entering or leaving a subnet.

### Key Characteristics of NACLs

**1. One NACL Per Subnet**

Each subnet is associated with one NACL at a time.

However, the same NACL can be associated with multiple subnets.

**2. Stateless**

NACLs are stateless.

This means they do not automatically allow return traffic.

For example, if you allow inbound traffic on a particular port, you must also configure the appropriate outbound rule for the response traffic.

**3. Allow and Deny Rules**

Unlike Security Groups, NACLs support both Allow and Deny rules.

This makes them useful when you need to block traffic from specific IP addresses.

### How NACL Rules Work

NACL rules are numbered and evaluated in ascending order.

The lower the rule number, the higher its priority.

Rules are evaluated until a match is found. Once a matching rule is found, the remaining rules are ignored.

For example:

| Rule Number | Traffic | Action |
|---|---|---|
| 100 | `10.0.0.10/32` | Allow |
| 200 | `10.0.0.0/24` | Deny |

If traffic comes from `10.0.0.10`, Rule 100 matches first and allows it.

Even though Rule 200 would deny the larger IP range, it is never reached for that traffic.

### The Default Rule

NACLs have a final catch-all rule represented by an asterisk (`*`).

This rule applies when traffic does not match any of the numbered rules.

- The default NACL allows all inbound and outbound traffic.
- A newly created custom NACL denies all inbound and outbound traffic until you add rules.

### Rule Numbering Best Practice

AWS recommends leaving gaps between rule numbers.

For example:

```text
100
200
300
400
```

This allows you to insert additional rules later without having to renumber existing rules.

### Why Use NACLs?

NACLs provide an additional layer of network security at the subnet level.

For example, if you want to block a particular IP address from accessing resources within a subnet, you can create a deny rule.

This is useful when you need to:
- Block specific IP addresses.
- Control traffic across an entire subnet.
- Add an additional security layer alongside Security Groups.

### NACLs vs Security Groups

| Feature | NACL | Security Group |
|---|---|---|
| Applies to | Subnet level | Network interface level |
| Stateful or Stateless | Stateless | Stateful |
| Supports Allow rules | Yes | Yes |
| Supports Deny rules | Yes | No |
| Rule evaluation | In numerical order, first match wins | All applicable rules are evaluated |
| Return traffic | Must be explicitly allowed | Automatically allowed for established connections |
| Default behaviour | Default NACL allows all; custom NACL denies all until rules are added | Allows no inbound traffic by default; outbound traffic is allowed by default |

NACLs and Security Groups work together to provide different layers of network security within AWS.

## 108. Security Groups vs Network ACLs (NACLs)

Security Groups (SGs) and Network Access Control Lists (NACLs) both control network traffic within a VPC, but they operate at different levels and handle traffic differently.

### Security Groups (SGs)

- Operate at the **instance level**, controlling traffic entering and leaving individual resources, such as EC2 instances.
- Are **stateful**, meaning if an inbound request is allowed, the response traffic is automatically allowed back out.
- You do not need to create a separate outbound rule to allow response traffic for an approved inbound connection.
- Support allow rules only; you cannot create explicit deny rules.

### Network ACLs (NACLs)

- Operate at the **subnet level**, controlling traffic entering and leaving the entire subnet.
- Are **stateless**, meaning inbound and outbound traffic are evaluated independently.
- If you allow inbound traffic, you must also configure the appropriate outbound rule for response traffic.
- Support both allow and deny rules.

### How Traffic Flows

**Inbound traffic:**

1. Traffic enters the subnet and is checked against the NACL inbound rules.
2. If permitted, it reaches the Security Group attached to the instance.
3. The Security Group checks whether the traffic is allowed.
4. If permitted, the traffic reaches the instance.
5. When the instance responds, the Security Group automatically allows the response because it is stateful.
6. The NACL outbound rules must still allow the response traffic to leave the subnet.

**Outbound traffic:**

1. Traffic leaves the instance and is checked against the Security Group outbound rules.
2. If permitted, it reaches the NACL outbound rules.
3. The NACL must explicitly allow the traffic to leave the subnet.
4. If response traffic comes back, the NACL inbound rules must also allow it.

### Key Differences

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Instance | Subnet |
| Behaviour | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Rule processing | All applicable rules are evaluated | Rules processed in ascending order; first match applies |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Association | Attached to network interfaces/instances | Associated with subnets |

**When troubleshooting connectivity:** Check both Security Groups and NACLs. A connection can be blocked by either, even when the other permits it.

---

## 109. VPC Peering

VPC Peering allows you to privately connect two VPCs so that resources in each VPC can communicate using private IP addresses.

Traffic travels across the AWS network rather than through the public internet.

### Key Features

- **Private connectivity:** Resources in connected VPCs can communicate without sending traffic over the public internet.
- **No overlapping CIDRs:** The VPCs must have non-overlapping IP address ranges.
- **Non-transitive:** VPC Peering connections do not automatically allow communication through another peered VPC.
- **Route table configuration:** You must update the route tables in both VPCs to direct traffic to the other VPC through the peering connection.

### Understanding Non-Transitive Peering

Imagine you have three VPCs:

- VPC A is peered with VPC B.
- VPC B is peered with VPC C.
- VPC A cannot automatically communicate with VPC C.

You would need to create a separate peering connection between VPC A and VPC C.

```text
VPC A <----> VPC B <----> VPC C

VPC A and VPC C cannot communicate
unless a separate peering connection exists.
```

### Practical Example

Imagine a company has separate VPCs for its Sales and Marketing departments.

The Sales application needs to retrieve information from a database in the Marketing VPC.

Rather than exposing the communication to the public internet, the company can establish a VPC Peering connection to allow private communication between the two environments.

Other use cases include connecting development and production environments or sharing resources across separate AWS accounts.

---

## 110. VPC Peering – Additional Features

VPC Peering supports more advanced configurations, making it useful for larger organisations with multiple AWS accounts and regions.

### Cross-Account and Cross-Region Peering

VPC Peering is not limited to VPCs within the same AWS account or region.

You can establish connections between:

- VPCs belonging to different AWS accounts.
- VPCs located in different AWS regions.

This allows organisations to maintain separate environments while still enabling private communication between them.

### Referencing Security Groups Across Accounts

You can reference Security Groups in a peered VPC when configuring inbound or outbound Security Group rules.

This can be supported across different AWS accounts when the VPCs are in the same region.

Instead of manually entering individual IP addresses, you can reference the Security Group associated with the resources that need access.

**Example:**

Imagine an organisation has two AWS accounts:

- Production account – contains production applications and databases.
- Development account – contains development resources.

The development team needs access to a specific production resource.

With VPC Peering and cross-account Security Group references, you can allow the required communication without opening access to the entire production environment.

This provides more flexible access control while keeping the two environments separate.

---

## 111. VPC Endpoints (AWS PrivateLink)

By default, resources in a private subnet may need to use a NAT Gateway to access AWS services through public service endpoints.

VPC Endpoints allow resources within a VPC to privately access supported AWS services without requiring traffic to travel over the public internet.

Interface endpoints use AWS PrivateLink technology to establish private connectivity.

### Why Use VPC Endpoints?

- **Improved security:** Avoid routing service traffic through public internet endpoints.
- **Private connectivity:** Access supported AWS services using private network connections.
- **Reduced dependency on gateways:** Private instances can access supported services without requiring an Internet Gateway or NAT Gateway for that connection.
- **Scalability and availability:** AWS manages the underlying endpoint infrastructure.

### How It Works

Without a VPC Endpoint:

```text
Private EC2 Instance
        |
        v
   NAT Gateway
        |
        v
   Public Internet
        |
        v
    AWS Service
```

With a VPC Endpoint:

```text
Private EC2 Instance
        |
        v
   VPC Endpoint
        |
        v
    AWS Service
```

The endpoint provides a private route to the supported AWS service, avoiding the need to send that traffic through the public internet.

### Troubleshooting VPC Endpoints

If an endpoint is not working correctly, check:

- **DNS resolution:** Ensure the VPC's DNS settings are configured appropriately, particularly when using private DNS with interface endpoints.
- **Route tables:** Check that traffic is being directed through the correct endpoint where required.
- **Security Groups and policies:** Ensure the endpoint and service permissions allow the required traffic.

---

## 112. Types of VPC Endpoints

AWS provides two main types of VPC Endpoints: Interface Endpoints and Gateway Endpoints.

### 1. Interface Endpoints

Interface Endpoints are powered by AWS PrivateLink.

They create an Elastic Network Interface (ENI) inside your subnet, which provides a private IP address that resources use to communicate with supported AWS services.

**Key Features:**

- Create an ENI with a private IP address.
- Support a wide range of AWS services, including SNS and SQS.
- Require a Security Group to control traffic to the endpoint.
- Charged hourly and based on the amount of data processed.
- Support private DNS, allowing services to be accessed using their standard AWS service names.

**Example:**

An EC2 instance in a private subnet needs to send messages to Amazon SNS.

An Interface Endpoint allows the instance to communicate with SNS privately without routing the traffic through a NAT Gateway or public internet.

### 2. Gateway Endpoints

Gateway Endpoints work differently because they do not create an ENI.

Instead, they create a gateway target that you add to your route tables to direct traffic to supported AWS services.

**Key Features:**

- Do not create an ENI.
- Do not require a Security Group.
- Free to use; there are no additional hourly or data processing charges for the endpoint itself.
- Only support:
  - Amazon S3
  - Amazon DynamoDB

**Example:**

An EC2 instance in a private subnet needs to access an S3 bucket.

A Gateway Endpoint can be added to the subnet's route table, allowing the instance to access S3 without using a NAT Gateway.

### Interface vs Gateway Endpoints

| Feature | Interface Endpoint | Gateway Endpoint |
|---|---|---|
| Technology | AWS PrivateLink | Gateway route target |
| ENI created | Yes | No |
| Security Group | Required | Not required |
| Supported services | Many AWS services | S3 and DynamoDB |
| Pricing | Hourly and data processing charges | No additional endpoint charge |
| Configuration | ENI and Security Group | Route table |

**Remember:** Use Interface Endpoints when you need private access to a wide range of AWS services. Use Gateway Endpoints for S3 and DynamoDB when you want a straightforward, cost-effective solution.

---

## 113. What is IPv6?

IPv6 (Internet Protocol version 6) is the successor to IPv4, designed to solve the problem of limited IP address availability.

IPv4 provides approximately 4.3 billion unique addresses, whereas IPv6 provides approximately \(3.4 \times 10^{38}\) addresses.

This enormous address space supports the continued growth of internet-connected devices and infrastructure.

### IPv6 Address Format

IPv4 addresses use four decimal numbers separated by dots.

Example:

```text
192.168.1.1
```

IPv6 addresses use hexadecimal characters (0–9 and A–F), separated by colons.

Example:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

IPv6 addresses can be shortened by removing leading zeros within each group and replacing one consecutive sequence of zero groups with `::`.

For example:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329

2001:db8::ff00:42:8329
```

The `::` notation can only be used once in an address because using it multiple times would make the original address ambiguous.

### IPv6 in AWS

Unlike IPv4, AWS does not use private IPv6 address ranges equivalent to the RFC 1918 private IPv4 ranges.

IPv6 addresses assigned within an AWS VPC are globally unique and can be internet-routable.

This means you must configure appropriate Security Groups, NACLs and routing to protect your resources.

---

## 114. IPv6 in a VPC

AWS supports IPv6 alongside IPv4 through a configuration known as **Dual Stack**.

### What is Dual Stack?

Dual Stack means that your VPC and its resources can use both IPv4 and IPv6 simultaneously.

In a standard dual-stack VPC:

- The VPC has an IPv4 CIDR block and an IPv6 CIDR block.
- Subnets can have both IPv4 and IPv6 CIDR blocks.
- EC2 instances can receive private IPv4 addresses and IPv6 addresses.
- Resources can communicate using either protocol when the destination supports it.

### Example

An EC2 instance in a dual-stack subnet could have:

- A private IPv4 address for internal VPC communication.
- An IPv6 address for IPv6 communication.

An Internet Gateway supports both IPv4 and IPv6 traffic, provided the appropriate routes and addressing are configured.

### Why Use Dual Stack?

Dual Stack allows organisations to introduce IPv6 without immediately removing their existing IPv4 infrastructure.

This provides compatibility with services and clients that still rely on IPv4 while allowing the infrastructure to support IPv6.

---

## 115. IPv6 Troubleshooting

When troubleshooting IPv6 configurations, remember that IPv6 address availability does not remove the need to consider IPv4 address capacity.

### Example: Unable to Launch an EC2 Instance

Imagine you are trying to launch an EC2 instance in a subnet, but the launch fails because there are no available IPv4 addresses.

You might assume the problem is related to IPv6 address availability.

However, if the subnet has run out of IPv4 addresses, having a large IPv6 address range does not automatically resolve the IPv4 shortage.

### Solution

Expand the available IPv4 address space by assigning additional IPv4 CIDR space to the VPC and creating or modifying subnets as appropriate.

**Important:** AWS supports IPv6-only subnet configurations, but IPv6 addresses cannot simply replace IPv4 addresses for resources and services that still require IPv4 connectivity. Always check the addressing requirements of your particular configuration.

---

## 116. Egress-Only Internet Gateway

An Egress-Only Internet Gateway allows resources in a VPC to initiate outbound IPv6 connections to the internet while preventing the internet from initiating connections back to those resources.

Think of it as the IPv6 equivalent of a NAT Gateway's outbound-only behaviour.

### Key Features

- Supports IPv6 traffic only.
- Allows outbound connections initiated by resources inside the VPC.
- Prevents unsolicited inbound connections initiated from the internet.
- Is managed by AWS.
- Requires an appropriate route table configuration.

### How It Works

Imagine an EC2 instance in a private subnet needs to access an external website.

The instance sends an outbound IPv6 request through the Egress-Only Internet Gateway.

The website can respond to that request, but an external system cannot initiate an unsolicited connection directly to the instance through the gateway.

### Route Table Configuration

You must add an IPv6 route to the private subnet's route table:

```text
Destination: ::/0
Target: Egress-Only Internet Gateway
```

The `::/0` destination represents all IPv6 addresses.

**Remember:** Use an Egress-Only Internet Gateway when private IPv6 resources need outbound internet connectivity without accepting unsolicited inbound connections.

---

## 117. IPv6 Routing in a Dual-Stack VPC

A dual-stack VPC supports both IPv4 and IPv6, meaning its resources can communicate using either protocol.

However, IPv4 and IPv6 traffic can require different gateways depending on the subnet and the type of connectivity required.

### Public Subnet

A public subnet can contain EC2 instances with:

- A private IPv4 address.
- A public IPv4 address or Elastic IP.
- An IPv6 address.

Its route table can include:

| Destination | Target |
|---|---|
| VPC IPv4 CIDR | Local |
| VPC IPv6 CIDR | Local |
| `0.0.0.0/0` | Internet Gateway |
| `::/0` | Internet Gateway |

The Internet Gateway provides internet connectivity for both IPv4 and IPv6 when the appropriate addressing and security rules are configured.

### Private Subnet

A private subnet contains resources without direct inbound internet connectivity.

Instances can use:

- A private IPv4 address.
- An IPv6 address.

For outbound internet access, the subnet can use different gateways for each protocol.

| Destination | Target |
|---|---|
| VPC IPv4 CIDR | Local |
| VPC IPv6 CIDR | Local |
| `0.0.0.0/0` | NAT Gateway |
| `::/0` | Egress-Only Internet Gateway |

### Understanding the Difference

- **IPv4:** Private instances use a NAT Gateway to initiate outbound internet connections.
- **IPv6:** Private instances use an Egress-Only Internet Gateway to initiate outbound internet connections.

Unlike IPv4, IPv6 does not require NAT Gateway address translation for this type of outbound connectivity.

---

## 118. IPv6 Routing Architecture

A dual-stack architecture allows IPv4 and IPv6 traffic to operate alongside each other while using the appropriate routing configuration for each protocol.

### Public Subnet

EC2 instances in the public subnet can have:

- A private IPv4 address.
- A public IPv4 address or Elastic IP.
- An IPv6 address.

Their route table directs internet-bound traffic through the Internet Gateway:

```text
0.0.0.0/0  → Internet Gateway
::/0       → Internet Gateway
```

### Private Subnet

EC2 instances in the private subnet can have private IPv4 and IPv6 addresses without direct inbound internet connectivity.

Their route table directs traffic through separate gateways:

```text
0.0.0.0/0  → NAT Gateway
::/0       → Egress-Only Internet Gateway
```

### How the Architecture Works

**IPv4 traffic:**

1. A private EC2 instance sends an outbound IPv4 request.
2. Traffic travels through the NAT Gateway in the public subnet.
3. The NAT Gateway translates the private IPv4 address to its public Elastic IP.
4. Traffic travels through the Internet Gateway to the internet.

**IPv6 traffic:**

1. A private EC2 instance sends an outbound IPv6 request.
2. Traffic travels through the Egress-Only Internet Gateway.
3. The gateway allows the outbound connection while preventing unsolicited inbound connections.
4. Return traffic for the established connection can reach the instance.

### Key Difference

| Feature | IPv4 | IPv6 |
|---|---|---|
| Private subnet outbound gateway | NAT Gateway | Egress-Only Internet Gateway |
| Address translation | NAT required for typical private IPv4 internet access | Not required |
| Public subnet internet gateway | Internet Gateway | Internet Gateway |
| Outbound-only private access | NAT Gateway behaviour | Egress-Only Internet Gateway |

### Additional VPC Connectivity Concepts

- **Transit Gateway:** Acts as a central network hub, allowing multiple VPCs and external networks, such as VPNs and Direct Connect connections, to communicate without requiring individual peering connections between every network.
- **VPC Endpoint Services (PrivateLink):** Allow organisations to make services in their own VPC privately accessible to consumers in other VPCs. This commonly uses a Network Load Balancer or Gateway Load Balancer, depending on the architecture.

## 119. VPC Section Summary

This section brings together the main AWS networking components and how they work together to provide secure connectivity within a VPC.

### Core VPC Components

- **CIDR (Classless Inter-Domain Routing):** Defines the IP address range allocated to a VPC or subnet, using IPv4 or IPv6.
- **VPC (Virtual Private Cloud):** An isolated virtual network in AWS where you control IP addressing, subnets, routing and network security.
- **Subnets:** Divide a VPC into smaller network segments. Each subnet belongs to a single Availability Zone.
- **Internet Gateway (IGW):** Allows a VPC to communicate with the internet using IPv4 and IPv6, provided the correct routes and security rules are configured.
- **Route Tables:** Control where network traffic is directed, including Internet Gateways, NAT Gateways, VPC Peering connections and VPC Endpoints.

### Network Security

- **Security Groups (SGs):** Stateful virtual firewalls operating at the instance/network interface level. They control inbound and outbound traffic, automatically allowing response traffic for permitted connections.
- **Network ACLs (NACLs):** Stateless firewalls operating at the subnet level. They support allow and deny rules, and require inbound and outbound rules to be configured separately.

### Private and Public Connectivity

- **Bastion Hosts:** EC2 instances in public subnets that provide a secure access point for connecting to instances in private subnets, typically through SSH.
- **NAT Instance:** An EC2-based solution that allows private IPv4 resources to initiate outbound internet connections. It requires manual management and disabling the source/destination check.
- **NAT Gateway:** An AWS-managed, scalable and highly available service that provides outbound IPv4 internet access for private resources. For high availability, deploy one NAT Gateway per Availability Zone.
- **Egress-Only Internet Gateway:** Provides outbound IPv6 internet access while preventing unsolicited inbound connections.

### Connecting VPCs and AWS Services

- **VPC Peering:** Privately connects two VPCs across the AWS network. Peering is non-transitive, requires non-overlapping CIDR ranges and route table configuration.
- **Transit Gateway:** Acts as a central network hub, connecting multiple VPCs, VPNs and Direct Connect networks. Unlike VPC Peering, it supports transitive connectivity.
- **VPC Endpoints:** Allow resources to access supported AWS services privately without using the public internet.
  - **Interface Endpoints:** Use ENIs and AWS PrivateLink to provide private access to many AWS services. They have hourly and data processing charges.
  - **Gateway Endpoints:** Provide access to Amazon S3 and DynamoDB through route tables, with no additional endpoint charge.
- **VPC Endpoint Services (AWS PrivateLink):** Allow service providers to expose services privately to consumers in other VPCs without requiring VPC Peering or public internet connectivity. They commonly use a Network Load Balancer or Gateway Load Balancer, depending on the service architecture.

### IPv4 and IPv6

- **IPv4:** Uses a limited address space. Private subnet resources typically use NAT Gateways for outbound internet access.
- **IPv6:** Provides a significantly larger address space. AWS supports IPv6 alongside IPv4 through Dual Stack configurations.
- **Dual Stack:** Allows resources to communicate using both IPv4 and IPv6.
- **IPv6 Routing:** Public subnets can route IPv6 traffic through an Internet Gateway, while private subnets can use an Egress-Only Internet Gateway for outbound-only connectivity.

Understanding how these components work together is essential for designing AWS networks that are secure, scalable, highly available and able to communicate with both internal resources and external services.

## 120. Amazon Route 53

Amazon Route 53 is AWS's fully managed DNS (Domain Name System) service. It is highly available and scalable, helping translate domain names into IP addresses and direct users to the correct resources.

### Main Features

- **DNS Management:** Create, update and delete DNS records to control where domain traffic is directed.
- **Domain Registration:** Purchase and manage domain names directly through Route 53.
- **Health Checks:** Monitor the health of resources and use routing policies to redirect traffic when an endpoint becomes unhealthy.
- **Traffic Routing:** Direct users to resources such as EC2 instances, Elastic Load Balancers and CloudFront distributions.
- **AWS Integration:** Works with other AWS services to simplify domain and traffic management.

Route 53 is named after port **53**, the standard port used by DNS.

---

## 121. Route 53 – Hosted Zones

A Hosted Zone is a container that stores DNS records for a domain and its subdomains. These records tell Route 53 how to respond to DNS queries and direct traffic.

There are two types of Hosted Zones:

### 1. Public Hosted Zones

- Used to manage DNS records for domains accessible over the public internet.
- Allow external users to resolve domain names to public resources.
- Commonly used for websites, applications and publicly accessible services.

**Example:**

```text
www.example.com → Public IP address
api.example.com → Load Balancer
```

### 2. Private Hosted Zones

- Used to manage DNS records within one or more associated VPCs.
- Allow internal resources to resolve domain names privately.
- Not publicly accessible through the internet.
- Useful for internal applications, databases and services.

**Example:**

```text
api.internal → Internal EC2 instance
db.internal  → Private database
```

### Key Difference

| Feature | Public Hosted Zone | Private Hosted Zone |
|---|---|---|
| Accessibility | Public internet | Associated VPCs |
| Purpose | External DNS resolution | Internal DNS resolution |
| Example | Website domain | Internal database domain |

Hosted Zones have a monthly charge, so consider the number of zones required when designing your environment.

---

## 122. Route 53 – Public vs Private Hosted Zones

Public and Private Hosted Zones both manage DNS resolution, but they serve different environments.

### Public Hosted Zones

When someone accesses a public domain, Route 53 can resolve the domain to the appropriate public IP address or AWS resource.

**Example:**

A user enters `example.com` into their browser.

The Public Hosted Zone contains the DNS record that directs the user to the correct publicly accessible resource.

### Private Hosted Zones

Private Hosted Zones handle DNS resolution within associated VPCs.

For example, an organisation might use:

```text
api.internal
db.internal
```

An EC2 instance can use these internal domain names to communicate with other resources without exposing those internal DNS records to the public internet.

**Remember:**

- Public Hosted Zones handle internet-facing DNS resolution.
- Private Hosted Zones handle internal DNS resolution within associated VPCs.

---

## 123. What is DNS?

DNS stands for **Domain Name System**. It translates human-readable domain names into IP addresses that computers use to communicate.

For example:

```text
google.com → 142.250.x.x
```

Instead of remembering complicated IP addresses, users can enter simple domain names into their browsers.

DNS looks up the corresponding IP address so the browser knows where to connect.

### DNS Hierarchy

DNS follows a hierarchical structure:

1. **Root Domain (`.`):** The highest level of the DNS hierarchy.
2. **Top-Level Domain (TLD):** Examples include `.com`, `.org` and `.gov`.
3. **Second-Level Domain:** The registered domain name, such as `example.com`.
4. **Subdomain:** Additional sections of a domain, such as `www.example.com` or `api.example.com`.

DNS is essential because it allows devices to communicate using memorable domain names instead of requiring users to enter IP addresses.

---

## 124. DNS Terminologies

Understanding the following DNS terms makes it easier to understand how domain names are registered, managed and resolved.

### Domain Registrar

A Domain Registrar is a company that allows you to register and manage domain names.

Examples include:
- Amazon Route 53
- GoDaddy
- Cloudflare

### NS Records (Name Server Records)

NS records identify the authoritative name servers responsible for a domain or delegated subdomain.

They tell DNS resolvers where to find the DNS information for that domain.

### Zone File

A Zone File contains the DNS records associated with a domain, including records such as A, AAAA, CNAME and MX.

It provides the information needed to resolve domain names and manage DNS.

### Name Servers

Name servers store or provide access to DNS records and respond to DNS queries.

Authoritative name servers provide the definitive DNS information for the domains they manage.

### TLD (Top-Level Domain)

The TLD is the final part of a domain name.

Examples:

```text
example.com
example.org
example.gov
```

### SLD (Second-Level Domain)

The SLD is the registered domain name directly below the TLD.

For example, in `example.com`:

- `example` = Second-Level Domain.
- `.com` = Top-Level Domain.

### FQDN (Fully Qualified Domain Name)

An FQDN identifies the complete domain name of a specific host or service.

Consider:

```text
https://api.www.example.com
```

- `https://` – Protocol used to communicate with the server.
- `api` – Subdomain.
- `www` – Another level of subdomain.
- `example` – Second-Level Domain.
- `.com` – Top-Level Domain.

The FQDN is `api.www.example.com`.

---

## 125. How DNS Works

DNS resolution is the process of finding the IP address associated with a domain name.

Imagine you enter `example.com` into your browser. The following steps take place:

### Step 1: DNS Query

Your browser needs to find the IP address associated with `example.com`.

It first checks available local DNS information, including its cache.

### Step 2: Local DNS Resolver

If the answer is not already cached, your device sends a request to a DNS resolver.

This is commonly provided by your Internet Service Provider (ISP) or another DNS provider.

### Step 3: Root DNS Server

If the resolver does not know the answer, it queries a Root DNS Server.

The root server directs the resolver towards the appropriate Top-Level Domain (TLD) name servers.

### Step 4: TLD DNS Server

The resolver contacts the relevant TLD server.

For example, if the domain ends in `.com`, it contacts a `.com` TLD server.

The TLD server directs the resolver towards the domain's authoritative name servers.

### Step 5: Authoritative DNS Server

The resolver queries the authoritative name server for the domain.

This server provides the DNS record containing the requested IP address.

### Step 6: IP Address Returned

The resolver returns the IP address to your device and may cache the result according to its TTL.

Your browser can now connect to the web server using that IP address.

### DNS Resolution Flow

```text
User enters example.com
          |
          v
   Local DNS Resolver
          |
          v
    Root DNS Server
          |
          v
     TLD DNS Server
       (.com)
          |
          v
 Authoritative DNS Server
          |
          v
    IP Address Returned
          |
          v
    Browser connects
     to the website
```

DNS resolution usually happens extremely quickly, allowing users to access websites without manually knowing their IP addresses.

---

## 126. Route 53 – DNS Records

DNS records are instructions that tell Route 53 how to handle DNS queries for a domain or subdomain.

Each Route 53 record contains several important components:

### Record Components

1. **Record Name:** The domain or subdomain the record applies to, such as `example.com` or `api.example.com`.
2. **Record Type:** Defines the type of DNS record, such as A, AAAA or CNAME.
3. **Value:** The destination or information returned by the record, such as an IP address or another hostname.
4. **Routing Policy:** Determines how Route 53 responds to DNS queries, such as routing traffic to one resource or distributing it across multiple resources.
5. **TTL (Time To Live):** Determines how long DNS resolvers cache the record before requesting updated information. TTL does not apply to Alias records.

### Common DNS Record Types

- **A:** Maps a domain name to an IPv4 address.
- **AAAA:** Maps a domain name to an IPv6 address.
- **CNAME:** Maps one domain name to another domain name.
- **NS:** Identifies the authoritative name servers for a domain or delegated subdomain.

Other record types include:

- **MX:** Specifies mail servers responsible for receiving email.
- **TXT:** Stores text information, commonly used for domain verification and email security.
- **CAA:** Specifies which certificate authorities are permitted to issue certificates for a domain.
- **SRV:** Specifies the location and port of services.

---

## 127. Route 53 – Record Types

Understanding the most common DNS record types is essential when configuring domains in Route 53.

### 1. A Record

An A record maps a hostname to an IPv4 address.

**Example:**

```text
example.com → 192.0.2.1
```

When someone accesses `example.com`, DNS returns the specified IPv4 address.

### 2. AAAA Record

An AAAA record performs the same function as an A record but maps a hostname to an IPv6 address.

**Example:**

```text
example.com → 2001:db8::1
```

### 3. CNAME Record

A CNAME (Canonical Name) record points one hostname to another hostname.

**Example:**

```text
www.example.com → example.com
```

Instead of directly specifying an IP address, the record points to another domain name.

**Important:** A CNAME cannot be created at the root/apex of a domain, such as `example.com`. It is generally used for subdomains.

### 4. NS Record

An NS (Name Server) record identifies the name servers responsible for a domain or delegated subdomain.

These records help DNS resolvers locate the authoritative DNS information.

### Quick Comparison

| Record | Purpose |
|---|---|
| A | Maps hostname to IPv4 |
| AAAA | Maps hostname to IPv6 |
| CNAME | Maps hostname to another hostname |
| NS | Identifies authoritative name servers |

---

## 128. Route 53 – TTL (Time To Live)

TTL determines how long a DNS record is cached by DNS resolvers before they request updated information.

Choosing the correct TTL involves balancing DNS query traffic against how quickly changes need to become available.

### High TTL

A high TTL means DNS records are cached for longer.

**Example:**

```text
TTL = 86400 seconds (24 hours)
```

Advantages:
- Fewer DNS queries reach Route 53.
- Reduces repeated DNS lookups.
- Useful for records that rarely change.

Disadvantages:
- Changes to DNS records may take longer to be reflected by clients using cached information.
- Users may continue using an outdated IP address until their cached record expires.

### Low TTL

A low TTL means DNS records are cached for a shorter period.

**Example:**

```text
TTL = 60 seconds
```

Advantages:
- DNS changes can be picked up more quickly after cached records expire.
- Useful when frequently changing IP addresses or migrating services.

Disadvantages:
- More frequent DNS queries.
- Can increase DNS query-related costs.

### Important Notes

- TTL is configured in seconds.
- Standard Route 53 records generally require a TTL value.
- Route 53 Alias records do not have a configurable TTL; AWS manages the DNS response and caching behaviour.

**Remember:** A high TTL reduces repeated queries but makes cached information last longer. A low TTL allows changes to be picked up sooner but generates more DNS queries.

---

## 129. CNAME vs Alias Records

When using AWS services such as Elastic Load Balancers and CloudFront distributions, AWS provides DNS hostnames for accessing those resources.

Instead of giving users a long AWS-generated hostname, you can use a custom domain name.

For example:

```text
app.example.com
```

Route 53 provides two useful options: CNAME records and Alias records.

### 1. CNAME Records

A CNAME record points one hostname to another hostname.

**Example:**

```text
app.example.com → example-load-balancer.amazonaws.com
```

Key points:
- Points to another hostname rather than directly to an IP address.
- Cannot be used at the root/apex of a domain, such as `example.com`.
- Can be used for subdomains.
- DNS resolvers follow the CNAME to resolve the destination.

### 2. Alias Records

Alias records are a Route 53-specific feature that allows you to point a domain name to supported AWS resources or another record in the same hosted zone.

**Example:**

```text
example.com → AWS Load Balancer
```

Key points:
- Can be used for both root domains and subdomains.
- Can point to supported AWS resources, including Elastic Load Balancers and CloudFront distributions.
- Route 53 evaluates the Alias and returns the appropriate DNS response.
- No additional charge for Alias queries to supported AWS resources.
- Do not require a configurable TTL.

### CNAME vs Alias

| Feature | CNAME | Alias |
|---|---|---|
| Points to | Another hostname | Supported AWS resources or records |
| Root domain support | No | Yes |
| Subdomain support | Yes | Yes |
| Configurable TTL | Yes | No |
| Route 53 Alias query charge | Not applicable | No additional charge for supported AWS resource targets |

**Remember:** Use Alias records when pointing your domain to supported AWS resources, especially when you need to use the root domain. CNAME records are useful when pointing subdomains to other hostnames.

## 130. Route 53 – Alias Records

Alias records are a Route 53-specific feature that makes it easier to connect domain names to supported AWS resources.

Unlike CNAME records, which point one hostname to another hostname, Alias records can point a domain directly to supported AWS resources.

### Key Features

- **Automatic IP Updates:** Route 53 automatically tracks changes to the IP addresses associated with supported AWS resources.
- **Root Domain Support:** Alias records can be used at the root (apex) of a domain, such as `example.com`.
- **A and AAAA Records:** Alias records are configured using A records for IPv4 or AAAA records for IPv6, depending on the target resource.
- **Managed TTL:** You cannot configure the TTL yourself. Route 53 manages it automatically.

### Example

You could create an Alias record that points:

```text
example.com → AWS Load Balancer
```

If AWS changes the IP addresses behind the load balancer, Route 53 automatically handles the updated DNS response.

**Remember:** Alias records provide similar functionality to CNAME records but offer additional integration with supported AWS resources, including support for root domains.

---

## 131. Route 53 – Alias Record Targets

Alias records can point to specific AWS resources and other records within the same hosted zone.

### Common Alias Targets

| AWS Resource | Purpose |
|---|---|
| Elastic Load Balancing | Direct a custom domain to an Application or Network Load Balancer. |
| CloudFront | Connect a custom domain to a CloudFront distribution. |
| API Gateway | Map a custom domain to an API Gateway endpoint. |
| Elastic Beanstalk | Connect a domain to a supported Elastic Beanstalk environment endpoint. |
| S3 Website Endpoint | Point a domain to an S3 static website hosting endpoint. |
| VPC Interface Endpoint | Create DNS records for supported interface endpoints. |
| Global Accelerator | Direct a domain to an AWS Global Accelerator. |
| Another Route 53 Record | Point an Alias record to another record in the same hosted zone. |

### Important Limitation

You cannot create an Alias record that directly targets an individual EC2 instance's DNS name.

If you want to point a domain towards an EC2 instance, you would typically use an A record with the instance's public IPv4 address, or another suitable DNS configuration.

**Remember:** Alias records are particularly useful when connecting custom domains to supported AWS services without having to manage changing IP addresses manually.

---

## 132. Route 53 – Routing Policies

Route 53 routing policies determine how DNS responds to queries and which resource or endpoint is returned to users.

**Important:** Route 53 does not directly distribute application traffic like a load balancer. It controls the DNS responses that help clients decide where to connect.

### Route 53 Routing Policies

1. **Simple Routing:** Directs queries to a single resource or returns multiple values without advanced routing controls.
2. **Weighted Routing:** Distributes DNS responses between resources according to assigned weights.
3. **Failover Routing:** Directs users to a backup resource when the primary resource becomes unhealthy.
4. **Latency-Based Routing:** Directs users towards the resource that provides the lowest network latency.
5. **Geolocation Routing:** Routes users according to their geographic location.
6. **Geoproximity Routing:** Routes users according to the geographic proximity of resources, with adjustable bias values.
7. **IP-Based Routing:** Routes users according to their IP address ranges.
8. **Multivalue Answer Routing:** Returns multiple healthy resource values in response to DNS queries.

Each policy provides a different way to control DNS responses depending on the application's requirements.

---

## 133. Routing Policies – Simple

Simple routing is the most basic Route 53 routing policy.

It is typically used when you want to direct users to a single resource whenever they access your domain.

### How It Works

For example:

```text
www.example.com → 192.0.2.10
```

Every DNS query receives the same configured destination.

You can also configure multiple values for a record. In this case, Route 53 can return multiple values in a random order, allowing the client to select one.

### Limitations

- You cannot associate health checks with simple routing.
- Route 53 does not automatically remove unhealthy resources from the response.
- It does not provide advanced traffic distribution controls.

**Remember:** Simple routing is suitable when you want straightforward DNS resolution without needing additional routing features.

---

## 134. Routing Policies – Weighted

Weighted routing allows you to distribute DNS responses between multiple resources according to assigned weights.

This is useful when you want to control how much traffic is directed towards different versions of an application or resources in different regions.

### How It Works

Each DNS record is assigned a weight.

Route 53 calculates the proportion of responses using:

```text
Record Weight ÷ Total Weight × 100
```

### Example

Imagine you have three application servers:

| Server | Weight | Percentage |
|---|---:|---:|
| Server A | 70 | 70% |
| Server B | 20 | 20% |
| Server C | 10 | 10% |
| **Total** | **100** | **100%** |

Route 53 uses these weights to determine the proportion of DNS responses directed towards each resource.

**Important:** Weights do not need to add up to 100. They are calculated proportionally.

For example, weights of `7`, `2` and `1` produce the same proportions as `70`, `20` and `10`.

### Additional Features

- **Health Checks:** Can be associated with weighted records so unhealthy resources can be excluded from DNS responses.
- **Weight of Zero:** Setting a record's weight to zero stops it receiving traffic under normal weighted-routing conditions.
- **Gradual Rollouts:** Useful for testing new application versions with a smaller percentage of users.

### Common Use Cases

- Testing a new application version before a full release.
- Distributing DNS responses between resources in different AWS regions.
- Gradually moving traffic from one resource to another.

**Remember:** Weighted routing gives you control over the proportion of DNS responses sent to each resource.

---

## 135. Routing Policies – Latency-Based

Latency-based routing directs users towards the AWS resource that provides the lowest network latency.

Latency refers to the time it takes for data to travel between a user's device and a resource.

### How It Works

Imagine you have application resources deployed across three AWS regions:

```text
Europe → eu-west-2
USA    → us-east-1
Asia   → ap-southeast-1
```

When a user makes a DNS query, Route 53 uses its latency measurements to determine which configured AWS region should provide the lowest latency.

For example, a user in Germany might be directed towards a resource in Europe.

However, the geographically closest resource is not always the fastest. Network conditions can sometimes make another region provide lower latency.

### Health Checks

Latency-based records can be associated with health checks.

If a resource becomes unhealthy, Route 53 can exclude it and return another suitable healthy resource.

### Common Use Cases

- Global applications.
- Improving application response times.
- Applications deployed across multiple AWS regions.

**Remember:** Latency-based routing focuses on network performance rather than simply choosing the geographically closest resource.

---

## 136. Route 53 – Health Checks

Route 53 health checks monitor the availability and health of resources.

They can be used with supported routing policies to help Route 53 avoid returning DNS records for unhealthy resources.

### 1. Endpoint Health Checks

These monitor the health of a specific endpoint, such as a web server or application.

Route 53 health checkers send requests to the configured endpoint and evaluate its response.

For example:

```text
Primary Server → Healthy
Backup Server  → Healthy
```

If the primary server fails its health check, a failover routing policy can direct users towards the backup server.

### 2. Calculated Health Checks

Calculated health checks combine the results of multiple health checks into one overall health status.

For example, an application might depend on three different endpoints.

A calculated health check can determine whether the overall application is healthy based on the results of those individual checks.

You can configure conditions such as requiring a minimum number of child health checks to pass.

### 3. CloudWatch Alarm Health Checks

Route 53 can use the state of a CloudWatch alarm to determine whether a resource is healthy.

This allows health decisions to be based on metrics rather than simply whether an endpoint responds.

For example, you could monitor application performance or resource utilisation through CloudWatch and use an alarm to influence routing decisions.

### Why Health Checks Matter

Health checks help improve application availability by allowing Route 53 to avoid returning unhealthy endpoints when used with supported routing configurations.

**Remember:** Health checks can monitor endpoint availability, combine multiple health checks, or use CloudWatch alarm states.

---

## 137. Routing Policies – Geolocation

Geolocation routing directs users according to their geographic location.

Unlike latency-based routing, which focuses on network performance, geolocation routing focuses on where the user is physically located.

### How It Works

Route 53 can route DNS queries according to:

- Continents.
- Countries.
- US states.

For example, you could configure:

```text
Europe        → European Website
North America → US Website
Asia          → Asian Website
```

This allows organisations to provide different content or services depending on where their users are located.

### Most Specific Location

If multiple geographic rules overlap, Route 53 uses the most specific matching location.

For example, a rule for France takes priority over a broader rule for Europe.

### Default Record

It is recommended to configure a default record.

This acts as a fallback when a user makes a query from a location that does not match any of your configured geographic rules.

### Common Use Cases

- **Website Localisation:** Display different languages or content depending on the user's location.
- **Regional Compliance:** Direct users towards resources that meet geographic or regulatory requirements.
- **Content Distribution:** Provide different content or services to different regions.

Geolocation records can also be associated with health checks.

**Remember:** Geolocation routing is based on the user's location, not which server provides the lowest latency.

---

## 138. Routing Policies – Geoproximity

Geoproximity routing directs traffic based on the geographic location of users and resources.

It is similar to geolocation routing, but provides additional control through something called a **bias value**.

### How It Works

Route 53 considers the geographic proximity between users and configured resources.

You can then adjust the area from which a resource receives traffic by changing its bias value.

### Bias Values

Bias values range from `-99` to `+99`.

- **Positive Bias (1 to 99):** Expands the geographic area from which a resource receives traffic.
- **Negative Bias (-1 to -99):** Shrinks the geographic area from which a resource receives traffic.
- **Zero Bias:** Uses geographic proximity without additional preference.

### Example

Imagine you have two resources:

```text
US East  → us-east-1
US West  → us-west-2
```

With a bias of zero, Route 53 routes users according to geographic proximity.

Now imagine you apply a positive bias of `50` to US East.

This expands the geographic area associated with US East, potentially directing users who would otherwise be sent to US West towards US East instead.

### Supported Resource Locations

You can configure geoproximity routing using:

- AWS resources in supported AWS regions.
- Non-AWS resources using latitude and longitude coordinates.

### Route 53 Traffic Flow

Geoproximity routing requires Route 53 Traffic Flow.

Traffic Flow provides a visual interface for configuring more advanced routing rules and traffic management.

**Remember:** Geolocation routes based on fixed geographic rules, whereas geoproximity uses geographic proximity and adjustable bias values to influence traffic distribution.

---

## 139. Routing Policies – IP-Based

IP-based routing determines where DNS queries are directed according to the IP address of the user making the request.

Instead of using geographic location or latency, Route 53 uses configured IP address ranges to determine which resource should receive the query.

### How It Works

You configure a collection of IP address ranges using CIDR notation and associate those ranges with specific endpoints.

CIDR stands for **Classless Inter-Domain Routing**.

It represents a range of IP addresses using a network address and prefix length.

### Example

Imagine you have two groups of users:

```text
192.0.2.0/24 → Server A
198.51.100.0/24 → Server B
```

If a user's IP address belongs to the first range, Route 53 returns the DNS destination associated with Server A.

If it belongs to the second range, Route 53 returns the destination associated with Server B.

### Common Use Cases

- Directing users from specific network ranges to particular resources.
- Routing traffic according to an ISP's IP address ranges.
- Providing more granular control over DNS responses.
- Optimising network costs or application performance.

**Remember:** IP-based routing uses the client's IP address and configured CIDR ranges to determine the appropriate DNS response.

---

## 140. Routing Policies – Multivalue Answer

Multivalue answer routing allows Route 53 to return multiple values in response to a single DNS query.

This is useful when you have multiple resources providing the same service and want to return several healthy endpoints.

### How It Works

Imagine you have three web servers:

```text
www.example.com

Server 1 → 192.0.2.10
Server 2 → 192.0.2.20
Server 3 → 192.0.2.30
```

Route 53 can return multiple IP addresses for the same domain.

You can also associate health checks with the records so that unhealthy resources are excluded from DNS responses.

Route 53 can return up to **eight healthy records** for a query.

### Benefits

- Returns multiple healthy resource addresses.
- Provides basic distribution across multiple endpoints.
- Helps improve availability by excluding unhealthy resources when health checks are configured.

### Important Limitation

Multivalue answer routing is not a replacement for an Elastic Load Balancer.

Unlike a load balancer, it does not actively monitor individual application requests or dynamically distribute connections between servers.

It simply returns multiple DNS values, leaving the client to choose which address to connect to.

**Remember:** Multivalue answer routing provides multiple healthy DNS responses, but it does not offer the advanced traffic management capabilities of a load balancer.

---

## 141. Domain Registrar vs DNS Service

A Domain Registrar and a DNS Service perform two different functions.

### 1. Domain Registrar

A Domain Registrar is a service where you register and purchase domain names.

Examples include:

- GoDaddy.
- Amazon Route 53.
- Cloudflare.
- Namecheap.

When you register a domain, you pay to maintain control of that domain for a specified registration period.

### 2. DNS Service

A DNS service manages the DNS records associated with your domain.

It controls how domain names are resolved and where users are directed.

For example, Amazon Route 53 allows you to create and manage records such as:

- A records.
- AAAA records.
- CNAME records.
- MX records.
- TXT records.

### Can They Be Different Providers?

Yes. You do not have to use the same provider for domain registration and DNS management.

For example:

```text
GoDaddy
   |
   | Domain Registration
   |
   v
example.com

Amazon Route 53
   |
   | DNS Management
   |
   v
DNS Records
```

You could purchase a domain through GoDaddy and use Amazon Route 53 to manage all its DNS records.

**Remember:**

- Domain Registrar = Where you register and manage ownership of your domain.
- DNS Service = Where you manage the records that control how your domain resolves.

---

## 142. GoDaddy as Registrar & Route 53 as DNS Service

You can register a domain through GoDaddy while using Amazon Route 53 to manage its DNS records.

### Example

Imagine you purchase:

```text
example.com
```

through GoDaddy.

You then decide that you want Amazon Route 53 to manage your DNS configuration.

### How to Configure It

1. **Purchase the Domain:** Register your domain through GoDaddy.
2. **Create a Hosted Zone:** Create a Public Hosted Zone for your domain in Amazon Route 53.
3. **Retrieve the Name Servers:** Route 53 automatically provides a set of authoritative name servers for the hosted zone.
4. **Update GoDaddy:** Log into GoDaddy and replace the existing name server settings with the Route 53 name servers.
5. **Manage DNS Records:** Create and manage your DNS records directly within Route 53.

### Example Flow

```text
User visits example.com
          |
          v
   DNS Resolution
          |
          v
   Route 53 Name Servers
          |
          v
   Route 53 DNS Records
          |
          v
    Destination Resource
```

By changing the name servers at GoDaddy, you delegate DNS management to Route 53.

GoDaddy remains your domain registrar, but Route 53 becomes the authoritative DNS service.

---

## 143. Third-Party Registrar with Amazon Route 53

You can use Amazon Route 53 as your DNS service even when your domain is registered through another provider.

This is useful when you want to keep your existing domain registrar but take advantage of Route 53's DNS management and routing features.

### Configuration Steps

**Step 1 – Register Your Domain**

Purchase your domain through a third-party registrar such as:

- GoDaddy.
- Namecheap.
- Cloudflare.

**Step 2 – Create a Hosted Zone**

In Amazon Route 53, create a Public Hosted Zone for your domain.

For example:

```text
example.com
```

Route 53 creates the hosted zone and provides four authoritative name servers.

**Step 3 – Update Name Servers**

Log into your third-party registrar and locate the domain's name server settings.

Replace the existing name servers with the four name servers provided by Route 53.

**Step 4 – Configure DNS Records**

Once DNS delegation has taken effect, manage your DNS records within Route 53.

You can create records such as:

- A records.
- AAAA records.
- CNAME records.
- MX records.
- TXT records.

### Important Points

- Your domain registrar and DNS provider are separate services.
- You do not need to transfer your domain registration to AWS.
- Updating the name servers delegates DNS authority to Route 53.
- DNS changes and delegation can take time to propagate due to caching.

### Overall Process

```text
Third-Party Registrar
        |
        | Domain Registration
        |
        v
     example.com
        |
        | Update Name Servers
        |
        v
   Amazon Route 53
        |
        | DNS Management
        |
        v
    Hosted Zone
        |
        v
     DNS Records
```

**Remember:** You can keep your domain registered with a third-party provider while using Amazon Route 53 to manage DNS resolution and routing.

## 144. Amazon CloudFront

Amazon CloudFront is AWS's **Content Delivery Network (CDN)**. It improves application performance by caching content at locations closer to users around the world.

These locations are called **Edge Locations**.

Instead of every user having to retrieve content directly from the origin server, CloudFront can deliver cached content from a nearby Edge Location.

### Main Benefits

- **Faster Content Delivery:** Caches content closer to users, reducing latency and improving loading times.
- **Reduced Origin Load:** Fewer requests need to reach the original server.
- **Global Distribution:** Uses a worldwide network of Edge Locations and Points of Presence (PoPs).
- **Security:** Integrates with AWS Shield and AWS WAF to help protect applications against DDoS attacks and malicious web traffic.
- **Scalability:** Helps deliver content to users globally without requiring your origin to handle every request.

### Key Terminology

- **CDN (Content Delivery Network):** A distributed network that delivers content from locations closer to users.
- **Edge Location:** A location where CloudFront caches and delivers content.
- **PoP (Point of Presence):** A network location used to provide services closer to users.
- **Origin:** The original location where CloudFront retrieves content, such as an S3 bucket or an Application Load Balancer.

**Remember:** CloudFront improves performance by caching content closer to users, reducing the need to repeatedly retrieve content from the origin.

---

## 145. CloudFront – Origins

An Origin is the location from which CloudFront retrieves the content it delivers to users.

CloudFront supports different origin types depending on where your application or content is hosted.

### 1. Amazon S3 Buckets

S3 is commonly used as an origin for static content, including:

- Images.
- Videos.
- Documents.
- Website files such as HTML, CSS and JavaScript.

CloudFront can securely access private S3 buckets using **Origin Access Control (OAC)**.

OAC ensures that users access content through CloudFront rather than accessing the S3 bucket directly.

### 2. Custom Origins

CloudFront can also retrieve content from HTTP-based servers and applications.

Examples include:

- Application Load Balancers (ALBs).
- EC2 instances.
- Your own web servers.
- Other HTTP-based backends.

This allows CloudFront to deliver dynamic application content as well as static files.

### Origin Comparison

| Origin | Common Purpose |
|---|---|
| S3 Bucket | Static files and website content |
| Application Load Balancer | Distributing requests to application servers |
| EC2 Instance | Hosting applications and web servers |
| Custom HTTP Server | Delivering content from external or self-managed servers |

**Remember:** Your origin is where the original content lives. CloudFront retrieves that content and distributes it through its global Edge Locations.

---

## 146. CloudFront – How It Works

CloudFront works by receiving user requests at an Edge Location and checking whether the requested content is already cached.

If the content is available, CloudFront delivers it immediately. Otherwise, it retrieves the content from the origin.

### How CloudFront Works

Imagine a user visits a website and requests an image.

**Step 1 – User Request**

The user requests content through their browser.

For example:

```text
https://example.com/image.jpg
```

**Step 2 – Edge Location**

The request reaches a CloudFront Edge Location.

CloudFront checks whether the requested image is already stored in its cache.

**Step 3 – Cache Hit or Cache Miss**

There are two possible outcomes:

- **Cache Hit:** The requested content is already cached, so CloudFront delivers it directly.
- **Cache Miss:** The content is not cached, so CloudFront retrieves it from the origin.

**Step 4 – Origin Request**

If there is a cache miss, CloudFront requests the content from its configured origin.

This could be an S3 bucket, an Application Load Balancer or another HTTP server.

**Step 5 – Content Delivery**

The origin returns the requested content to CloudFront.

CloudFront delivers it to the user and caches it at the Edge Location according to the configured caching behaviour.

Future requests can then be served from the cache.

### CloudFront Request Flow

```text
       User Request
             |
             v
    CloudFront Edge Location
             |
             v
       Check Cache
             |
       +-----+-----+
       |           |
       v           v
   Cache Hit   Cache Miss
       |           |
       |           v
       |         Origin
       |           |
       |           v
       |      Retrieve Content
       |           |
       +-----+-----+
             |
             v
       Deliver Content
          to User
```

**Remember:** A cache hit means CloudFront already has the content. A cache miss means it must retrieve the content from the origin.

---

## 147. CloudFront – S3 as an Origin

Amazon S3 can act as the origin for CloudFront when delivering static content such as images, videos and website files.

CloudFront retrieves files from the S3 bucket and caches them at Edge Locations around the world.

### How It Works

Imagine you have an S3 bucket containing images for your website.

A user requests an image:

```text
https://example.com/images/logo.png
```

The following process takes place:

1. The request reaches the nearest suitable CloudFront Edge Location.
2. CloudFront checks whether the image is cached.
3. If it is cached, CloudFront delivers it immediately.
4. If it is not cached, CloudFront retrieves it from the S3 origin.
5. CloudFront delivers the image and caches it for future requests.

### Securing S3 with Origin Access Control (OAC)

When using S3 as an origin, you can configure **Origin Access Control (OAC)** to prevent users from accessing your S3 content directly.

OAC allows CloudFront to make authenticated requests to your private S3 bucket.

You configure this using:

- **Origin Access Control:** Connects CloudFront to the private S3 bucket.
- **S3 Bucket Policy:** Grants the required access to the CloudFront distribution.

This means users can retrieve the content through CloudFront without needing public access to the S3 bucket.

CloudFront can also support uploading files to S3 when the appropriate HTTP methods and permissions are configured.

### Main Benefits

- Faster delivery of static content.
- Reduced requests directly reaching S3.
- Private S3 bucket access through CloudFront.
- Global content distribution.

**Remember:** Use Origin Access Control (OAC) to securely connect CloudFront to a private S3 bucket instead of making the bucket publicly accessible.

---

## 148. CloudFront – ALB or EC2 as an Origin

CloudFront can also use an Application Load Balancer (ALB) or an EC2 instance as its origin.

This is useful when hosting applications that require a backend server rather than simply delivering static files from S3.

### 1. Application Load Balancer as an Origin

An internet-facing ALB can act as a CloudFront origin.

The request flow looks like this:

```text
       User
         |
         v
 CloudFront Edge Location
         |
         v
 Application Load Balancer
         |
         v
   Private EC2 Instances
         |
         v
      Application
```

In this architecture:

1. The user sends a request to CloudFront.
2. CloudFront forwards the request to the ALB when required.
3. The ALB distributes requests to the backend EC2 instances.
4. The application processes the request and returns the response.

The EC2 instances can remain private because the ALB handles incoming requests.

### 2. EC2 Instance as an Origin

You can also configure an EC2 instance directly as a CloudFront origin.

In this setup, the EC2 instance must be reachable by CloudFront.

For example:

```text
       User
         |
         v
 CloudFront Edge Location
         |
         v
   Public EC2 Instance
         |
         v
      Application
```

The EC2 instance needs an accessible public endpoint, and its security group must allow the required inbound traffic.

### Securing Your Origin

You should restrict access to your origin so that users cannot simply bypass CloudFront and access the backend directly.

For supported configurations, AWS provides the **CloudFront origin-facing managed prefix list** for use in security group rules.

This allows you to restrict inbound traffic to the relevant CloudFront origin-facing IP ranges rather than allowing traffic from everywhere.

You can apply this to:

- An internet-facing Application Load Balancer.
- A publicly accessible EC2 instance.

For additional protection, you can also configure a custom origin header that CloudFront sends with requests and verify it at your origin.

### Important Security Considerations

- Avoid exposing backend EC2 instances unnecessarily.
- Keep EC2 instances private when they sit behind an ALB.
- Restrict origin access to CloudFront where possible.
- Configure security groups correctly.
- Use additional origin authentication where appropriate.

**Remember:** CloudFront can use an ALB or EC2 instance as an origin to deliver application content globally. Secure the origin so users cannot bypass CloudFront and access your backend directly.