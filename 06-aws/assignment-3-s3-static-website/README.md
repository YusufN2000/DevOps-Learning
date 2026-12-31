# Assignment 3 – Hosting a Static Website Using Amazon S3, CloudFront and Route 53

## Overview

The aim of this assignment was to deploy a static website using Amazon Web Services (AWS), make it publicly accessible through a custom domain, secure it with HTTPS, and use Amazon CloudFront to improve content delivery.

The project involved creating an Amazon S3 bucket to store the website files, configuring static website hosting, deploying a CloudFront distribution, issuing an SSL/TLS certificate through AWS Certificate Manager (ACM), and configuring DNS using Route 53.

The final website is accessible at:

**https://aws.yusufn.co.uk**

This project also involved testing CloudFront caching and demonstrating how cache invalidation can be used to distribute updated website content.

## Objectives

- Create an Amazon S3 bucket to store website files.
- Configure static website hosting.
- Create and upload `index.html` and `error.html`.
- Configure public read access using an S3 bucket policy.
- Create a CloudFront distribution to deliver website content.
- Configure HTTPS using an ACM certificate.
- Create a Route 53 public hosted zone.
- Delegate the AWS subdomain from Cloudflare to Route 53.
- Configure a Route 53 Alias record pointing to CloudFront.
- Test the website through its custom domain.
- Update website content and demonstrate CloudFront cache invalidation.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Stores the website's HTML files and hosts the static website. |
| Amazon CloudFront | Delivers website content through a global content delivery network (CDN) and caches content at edge locations. |
| AWS Certificate Manager (ACM) | Provides the SSL/TLS certificate used to secure the custom domain with HTTPS. |
| Amazon Route 53 | Hosts the DNS zone for the AWS subdomain and directs traffic to CloudFront. |
| Cloudflare | Manages the parent domain and delegates the AWS subdomain to Route 53. |

## Architecture

The architecture diagram below illustrates how the different services work together to deliver the website.

![Assignment 3 S3 Static Website Architecture](architecture/Assignment%203%20S3%20Static%20Website%20Architecture.png)

### How the architecture works

1. A visitor enters `https://aws.yusufn.co.uk` into their browser.
2. Cloudflare manages the parent domain, `yusufn.co.uk`, and delegates the `aws.yusufn.co.uk` subdomain to the Route 53 hosted zone using NS records.
3. Route 53 resolves the subdomain using an A Alias record that points to the CloudFront distribution.
4. CloudFront receives the visitor's HTTPS request and uses its SSL/TLS certificate from ACM to secure the connection.
5. CloudFront checks its cache to see whether the requested website content is already available.
6. If the content is not available in the cache, or needs refreshing, CloudFront retrieves it from the Amazon S3 static website endpoint.
7. S3 returns the requested HTML file, which CloudFront can cache and deliver to visitors.

**Important:** The connection between the visitor and CloudFront uses HTTPS. The connection between CloudFront and the S3 static website endpoint uses HTTP. This is because the S3 website endpoint is configured as a custom HTTP origin rather than a standard S3 REST API origin.

---

# 1. Amazon S3 – Creating the Bucket

The first stage was creating an S3 bucket to store the static website files.

The bucket was created with the following configuration:

| Setting | Configuration |
|---|---|
| Bucket name | `aws.yusufn.co.uk` |
| AWS Region | Europe (London) – `eu-west-2` |
| Bucket type | General purpose |
| Static website hosting | Enabled |

The bucket name was chosen to match the custom subdomain that would eventually be used to access the website.

![S3 Bucket](screenshots/01%20-S3%20Bucket.png)

## 1.1 Enabling Static Website Hosting

Once the bucket had been created, static website hosting was enabled through the bucket's Properties tab.

The following configuration was applied:

- Static website hosting: Enabled
- Hosting type: Host a static website
- Index document: `index.html`
- Error document: `error.html`

The index document tells S3 which file to serve when a visitor accesses the website's root URL.

The error document provides a page to display when a requested page cannot be found.

![Static Website Hosting Enabled](screenshots/02%20-%20Static%20Website%20Hosting%20Enabled.png)

## 1.2 Creating the Website Files

Two HTML files were created locally and stored in the project's `website` directory.

### index.html

The homepage contains a heading and a short description of the project.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My AWS Static Website</title>
</head>
<body>
    <h1>Hello from AWS!</h1>
    <p>This static website is hosted on Amazon S3 and delivered through CloudFront.</p>
    <p>Built as part of my DevOps learning journey.</p>
</body>
</html>
```

### error.html

The error page provides a simple 404 message and a link back to the homepage.

Both files were saved in the local `website` directory before being uploaded to S3.

![S3 Website Files](screenshots/03%20-%20S3%20Website%20Files.png)

## 1.3 Configuring S3 Public Access

By default, Amazon S3 applies Block Public Access settings to prevent buckets and their objects from being publicly accessible.

Because this assignment uses the S3 static website endpoint as the CloudFront origin, the website files need to be publicly readable.

Block Public Access was therefore disabled for this specific bucket.

This allows the bucket policy to grant public read access to the website objects.

**Important:** Disabling Block Public Access can expose bucket contents if permissions are configured incorrectly. This configuration was limited to the assignment's website bucket.

![S3 Block Public Access Settings](screenshots/04%20-%20S3%20Block%20Public%20Access%20Settings.png)

## 1.4 Configuring the S3 Bucket Policy

A bucket policy was created to allow visitors to retrieve website objects.

The following policy was applied:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::aws.yusufn.co.uk/*"
    }
  ]
}
```

### Understanding the Policy

| Policy element | Purpose |
|---|---|
| `Version` | Specifies the policy language version. |
| `Effect` | `Allow` grants permission. |
| `Principal` | `*` means the permission applies to everyone. |
| `Action` | `s3:GetObject` allows objects to be retrieved. |
| `Resource` | Identifies all objects inside the specified bucket. |

The `/*` at the end of the bucket ARN means the policy applies to objects stored inside the bucket.

It does not grant permission to upload, modify or delete files.

![S3 Bucket Policy](screenshots/05%20-%20S3%20Bucket%20Policy.png)

## 1.5 Uploading the Website Files

The `index.html` and `error.html` files were uploaded to the root of the S3 bucket.

The files need to be stored at the bucket root because the static website hosting configuration references them directly by filename.

Once uploaded, both objects were visible in the bucket.

![Static Website Hosting](screenshots/06%20-%20Static%20Website%20Hosting.png)

## 1.6 Testing the S3 Static Website

Before creating CloudFront, the S3 static website endpoint was tested directly.

The endpoint follows this format:

```text
http://BUCKET-NAME.s3-website-REGION.amazonaws.com
```

For this assignment, the endpoint was:

```text
http://aws.yusufn.co.uk.s3-website.eu-west-2.amazonaws.com
```

The website loaded successfully and displayed the homepage.

This confirmed that:

- Static website hosting was enabled.
- The index document was configured correctly.
- The HTML files had uploaded successfully.
- Public read access was working.
- The S3 website endpoint was responding correctly.

![S3 Website Live](screenshots/07%20-%20S3%20Website%20Live.png)

**Outcome:** The static website was successfully hosted and made publicly accessible through Amazon S3.

---

# 2. Amazon CloudFront – Creating the Distribution

After confirming that the S3 website was working, the next stage was to create an Amazon CloudFront distribution.

CloudFront is a Content Delivery Network (CDN) that distributes website content through a global network of edge locations.

Instead of every visitor retrieving content directly from the S3 bucket, CloudFront can cache website content closer to visitors.

This can improve loading performance and reduce repeated requests to the origin.

## 2.1 Creating the CloudFront Distribution

A new CloudFront distribution was created with the following configuration:

| Setting | Configuration |
|---|---|
| Distribution name | `aws-static-website-cdn` |
| Origin type | Other |
| Origin domain | `aws.yusufn.co.uk.s3-website.eu-west-2.amazonaws.com` |
| Origin protocol | HTTP only |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed HTTP methods | GET, HEAD |
| Cache policy | Managed-CachingOptimized |
| Origin Shield | Disabled |
| Compression | Enabled |

The S3 static website endpoint was entered as a custom origin.

This is important because an S3 static website endpoint is different from the standard S3 REST endpoint.

A static website endpoint supports website hosting features such as index documents and error documents, but it communicates using HTTP.

For this reason, the origin protocol was configured as HTTP only.

![CloudFront Distribution Created](screenshots/08%20-%20CloudFront%20Distribution%20Created.png)

## 2.2 Understanding the CloudFront Configuration

### Origin Domain

The origin domain identifies where CloudFront retrieves website content from.

In this assignment, the origin was the S3 static website endpoint.

### Viewer Protocol Policy

The viewer protocol policy was configured to:

**Redirect HTTP to HTTPS**

This means visitors accessing the website using HTTP are automatically redirected to the secure HTTPS version.

### Allowed HTTP Methods

Only the following methods were enabled:

- GET
- HEAD

GET retrieves website content.

HEAD retrieves response headers without returning the response body.

These methods are sufficient for a basic static website.

### Cache Policy

The AWS managed `CachingOptimized` policy was selected.

This allows CloudFront to cache content and reduce the number of requests sent back to the S3 origin.

### Compression

Compression was enabled to allow CloudFront to compress supported responses before delivering them to visitors.

This can reduce the amount of data transferred and improve loading performance.

## 2.3 Enabling the CloudFront Distribution

Once the distribution had been created, CloudFront began deploying the configuration across its infrastructure.

The distribution initially required time to deploy before it could be used.

The status was monitored until the distribution became enabled.

![CloudFront Distribution Enabled](screenshots/09%20-%20CloudFront%20Distribution%20Enabled.png)

## 2.4 Testing the CloudFront Distribution

CloudFront provides a default domain name for every distribution.

This domain was used to test the website before configuring the custom domain.

The website loaded successfully through the CloudFront distribution using HTTPS.

This confirmed that CloudFront could retrieve content from the S3 origin and deliver it to visitors.

![CloudFront Website HTTPS](screenshots/10%20-%20CloudFront%20Website%20HTTPS.png)

**Outcome:** CloudFront was successfully configured to deliver the S3-hosted website through HTTPS.

---

# 3. AWS Certificate Manager – Configuring HTTPS

The next stage was to configure a custom SSL/TLS certificate so the website could be accessed securely through its own domain.

AWS Certificate Manager (ACM) was used to request a public certificate for:

```text
aws.yusufn.co.uk
```

An SSL/TLS certificate allows a browser to establish an encrypted HTTPS connection with the website.

**Important:** CloudFront requires its ACM certificate to be requested or imported in the `us-east-1` region (N. Virginia), regardless of the region where the S3 bucket is hosted.

## 3.1 Requesting the ACM Certificate

A public certificate was requested through AWS Certificate Manager.

The following configuration was used:

| Setting | Configuration |
|---|---|
| Certificate type | Public certificate |
| Domain name | `aws.yusufn.co.uk` |
| Validation method | DNS validation |
| AWS Region | US East (N. Virginia) – `us-east-1` |

DNS validation requires proving ownership of the domain by creating a DNS record supplied by ACM.

![ACM Certificate Pending Validation](screenshots/11%20-%20ACM%20Certificate%20Pending%20Validation.png)

## 3.2 Understanding DNS Validation

After requesting the certificate, ACM generated a CNAME record that needed to be added to the domain's DNS configuration.

The record consisted of:

- A record name beginning with `_93968da2f3a8509839c6432c42b40ef5`.
- A record value pointing to an AWS ACM validation domain.

The record name and value supplied by ACM were used when creating the DNS validation record.

The certificate remained in Pending validation until ACM could verify that the record was publicly resolvable.

---

# 4. Amazon Route 53 – Configuring DNS

The next stage was to create a Route 53 hosted zone for the AWS subdomain.

Route 53 is AWS's Domain Name System (DNS) service.

DNS translates domain names into the destinations required to access services.

In this assignment, Route 53 was used to direct `aws.yusufn.co.uk` to the CloudFront distribution.

## 4.1 Creating the Route 53 Hosted Zone

A public hosted zone was created with the following configuration:

| Setting | Configuration |
|---|---|
| Domain name | `aws.yusufn.co.uk` |
| Hosted zone type | Public hosted zone |
| AWS Region | Global service |

A public hosted zone allows DNS records to be queried from the internet.

When the hosted zone was created, Route 53 automatically generated four authoritative name servers.

These name servers are responsible for answering DNS queries for the hosted zone.

![Route 53 Hosted Zone Created](screenshots/12%20-%20Route%2053%20Hosted%20Zone%20Created.png)

## 4.2 Adding the ACM DNS Validation Record

The CNAME record generated by ACM was added to the Route 53 hosted zone.

This allowed ACM to verify ownership of the subdomain.

The record was configured using:

| Setting | Configuration |
|---|---|
| Record type | CNAME |
| Routing policy | Simple routing |
| TTL | 300 seconds |
| Record name | ACM-generated validation name |
| Record value | ACM-generated validation value |

The record name and value were copied from ACM rather than manually generated.

![Route 53 ACM Validation Record](screenshots/13%20-%20Route%2053%20ACM%20Validation%20Record.png)

## 4.3 Delegating the AWS Subdomain from Cloudflare

The parent domain `yusufn.co.uk` was already managed through Cloudflare.

Rather than moving the entire domain to Route 53, only the AWS subdomain was delegated.

This allows Cloudflare to continue managing the parent domain while Route 53 manages DNS records for:

```text
aws.yusufn.co.uk
```

Four NS records were added to Cloudflare.

The records used the four name servers generated by Route 53:

```text
ns-498.awsdns-62.com.
ns-801.awsdns-36.net.
ns-1444.awsdns-52.org.
ns-1680.awsdns-18.co.uk.
```

Each record was configured with:

| Setting | Configuration |
|---|---|
| Type | NS |
| Name | `aws` |
| Target | Route 53 name server |
| TTL | Automatic |

This delegated DNS management for the AWS subdomain without changing the nameservers for the parent domain.

![Cloudflare Route 53 NS Delegation](screenshots/14%20-%20CloudFlare%20Route%2052%20NS%20Delegation.png)

## 4.4 Troubleshooting DNS Validation

During this stage, the ACM certificate remained in Pending validation.

The DNS records needed to be checked to confirm that the Route 53 delegation and ACM validation record were resolving correctly.

The `dig` command was not initially available in the Ubuntu environment.

The DNS utilities package was installed:

```bash
sudo apt update
sudo apt install dnsutils -y
```

The following command was then used to check the Route 53 nameserver delegation:

```bash
dig NS aws.yusufn.co.uk +short
```

The result was checked against the four Route 53 nameservers.

The ACM validation CNAME was also queried directly against an authoritative Route 53 nameserver:

```bash
dig @ns-498.awsdns-62.com CNAME _93968da2f3a8509839c6432c42b40ef5.aws.yusufn.co.uk
```

A further check was performed using Google's public DNS resolver:

```bash
dig @8.8.8.8 CNAME _93968da2f3a8509839c6432c42b40ef5.aws.yusufn.co.uk +short
```

The record-name formatting was inspected and corrected during troubleshooting.

Once the CNAME record was resolving correctly through DNS, ACM was able to validate the domain.

## 4.5 ACM Certificate Issued

After DNS validation completed, the certificate status changed from Pending validation to Issued.

This confirmed that ACM had successfully verified control of the domain.

![ACM Certificate Issued](screenshots/15%20-%20ACM%20Certificate%20Issued.png)

**Outcome:** The custom domain was successfully validated and the public SSL/TLS certificate was issued.

---

# 5. CloudFront – Connecting the Custom Domain

Once the ACM certificate had been issued, the CloudFront distribution was updated to use the custom domain.

This allowed the website to be accessed through `aws.yusufn.co.uk` rather than the default CloudFront domain.

## 5.1 Adding the Alternate Domain Name

The CloudFront distribution was edited to include the following alternate domain name:

```text
aws.yusufn.co.uk
```

The ACM certificate issued earlier was selected and attached to the distribution.

The certificate was available because it had been requested in the required `us-east-1` region.

CloudFront then deployed the updated configuration.

## 5.2 Creating the Route 53 Alias Record

An A record was created in the Route 53 hosted zone.

Rather than pointing directly to an IP address, the record was configured as an Alias record pointing to the CloudFront distribution.

| Setting | Configuration |
|---|---|
| Record name | Root of `aws.yusufn.co.uk` hosted zone |
| Record type | A |
| Alias | Enabled |
| Route traffic to | Alias to CloudFront distribution |
| Routing policy | Simple routing |

An Alias record allows Route 53 to direct traffic to supported AWS resources, such as CloudFront distributions.

This means the domain does not need to use a manually configured CloudFront IP address.

## 5.3 Testing the Custom Domain

After the CloudFront distribution had finished deploying and the DNS record was configured, the custom domain was tested.

The website was opened using:

```text
https://aws.yusufn.co.uk
```

The website loaded successfully over HTTPS.

This confirmed that:

- The Route 53 hosted zone was resolving correctly.
- The Alias record was directing traffic to CloudFront.
- CloudFront was using the custom domain.
- The ACM certificate was working.
- The S3 website was accessible through the complete architecture.

![Custom Domain HTTPS Website](screenshots/16%20-%20Custom%20Domain%20HTTPS%20Website.png)

**Outcome:** The static website was successfully accessible through its custom domain using HTTPS.

---

# 6. CloudFront – Updating Website Content and Cache Invalidation

The final practical stage was to update the website content and demonstrate how CloudFront caching affects website changes.

CloudFront stores cached copies of content at its edge locations.

This improves performance, but it also means that changes made to the S3 origin might not appear immediately when visitors access the website through CloudFront.

Cache invalidation can be used to remove cached content and make CloudFront retrieve the latest version from the origin.

## 6.1 Updating index.html

The local `index.html` file was edited to change the homepage heading.

The original heading:

```html
<h1>Hello from AWS!</h1>
```

Was replaced with:

```html
<h1>Hello from AWS CloudFront!</h1>
```

The paragraph was also updated to mention that the website had been updated to demonstrate cache invalidation.

The updated file was saved locally.

## 6.2 Uploading the Updated File to S3

The AWS CLI was used to upload the updated HTML file to the S3 bucket.

The command was run from the website directory:

```bash
aws s3 cp index.html s3://aws.yusufn.co.uk/index.html
```

The upload initially failed because the AWS CLI login session had expired.

The following error was displayed:

```text
botocore.exceptions.LoginRefreshTokenExpired:
Your session has expired. Please reauthenticate using 'aws login'.
```

The AWS CLI session was renewed using:

```bash
aws login
```

The upload command was then run again and completed successfully.

This replaced the previous version of `index.html` stored in S3.

## 6.3 Testing Before Cache Invalidation

The custom domain was refreshed after uploading the new file.

CloudFront continued displaying the original heading:

```text
Hello from AWS!
```

This demonstrated that CloudFront was still serving its cached version of the homepage.

The S3 static website endpoint was then opened directly:

```text
http://aws.yusufn.co.uk.s3-website.eu-west-2.amazonaws.com
```

The direct S3 endpoint displayed the updated heading:

```text
Hello from AWS CloudFront!
```

This confirmed that the updated file had successfully reached S3 and that the difference was due to cached content being served through CloudFront.

## 6.4 First Cache Invalidation – `/index.html`

An invalidation was created through:

**CloudFront → Distributions → Invalidations → Create invalidation**

The following object path was entered:

```text
/index.html
```

CloudFront processed the invalidation and its status changed to Completed.

However, the custom domain still displayed the original homepage.

### Issue – Homepage still displayed the old content

Although `/index.html` had been invalidated, CloudFront continued serving the old content when the root homepage was requested.

The homepage was being accessed through `/`, and invalidating `/index.html` alone had not cleared the cached response for the root path.

This was investigated by testing the website in a private browsing window and comparing the result with the direct S3 website endpoint.

The S3 endpoint continued to display the updated version, confirming that the upload itself was successful.

## 6.5 Second Cache Invalidation – `/*`

To resolve the issue, a second invalidation was created.

This time, the following path was used:

```text
/*
```

The wildcard invalidation tells CloudFront to invalidate all cached objects in the distribution.

The invalidation status was monitored until it changed to Completed.

The custom domain was then opened in a new Incognito browsing window and refreshed.

The updated heading appeared:

```text
Hello from AWS CloudFront!
```

The updated paragraph was also visible.

![CloudFront Cache Invalidation Updated Website](screenshots/17%20-%20CloudFront%20Cache%20Invalidation%20Updated%20Website.png)

**Outcome:** Cache invalidation was successfully demonstrated. The updated website content was delivered through CloudFront after the full invalidation completed.

---

# 7. Issues Encountered and Resolutions

The following table summarises the main problems encountered during the assignment and how they were resolved.

| Issue | Cause | Resolution |
|---|---|---|
| `dig` command not found | DNS utilities were not installed in Ubuntu. | Installed `dnsutils` using `sudo apt install dnsutils -y`. |
| ACM certificate remained Pending validation | DNS delegation and validation needed to be checked. | Verified Route 53 nameservers, checked the CNAME record and corrected its record-name formatting. ACM subsequently issued the certificate. |
| Validation CNAME initially returned no public result | The record was not initially resolving through the public DNS lookup. | Queried the authoritative Route 53 nameserver, corrected the record and verified it through Google's public DNS resolver. |
| AWS CLI upload failed | The AWS CLI login session had expired. | Reauthenticated using `aws login` and retried the S3 upload successfully. |
| CloudFront continued displaying old website content | CloudFront was still serving cached content after the S3 file had been updated. | Created an invalidation for `/index.html`, then a full invalidation using `/*` to clear the cached homepage response. |

## Key Troubleshooting Commands

The following commands were useful when investigating the DNS and S3 issues.

**Check Route 53 nameserver delegation:**

```bash
dig NS aws.yusufn.co.uk +short
```

**Query the ACM validation record against an authoritative nameserver:**

```bash
dig @ns-498.awsdns-62.com CNAME _93968da2f3a8509839c6432c42b40ef5.aws.yusufn.co.uk
```

**Check the ACM validation record using Google's public DNS resolver:**

```bash
dig @8.8.8.8 CNAME _93968da2f3a8509839c6432c42b40ef5.aws.yusufn.co.uk +short
```

**Upload the updated homepage to S3:**

```bash
aws s3 cp index.html s3://aws.yusufn.co.uk/index.html
```

**Reauthenticate the AWS CLI if the login session expires:**

```bash
aws login
```

---

# 8. Cost and Resource Considerations

Cost management was considered throughout the assignment.

The following resources and services were created:

- Amazon S3 bucket: `aws.yusufn.co.uk`
- CloudFront distribution: `aws-static-website-cdn`
- ACM public certificate: `aws.yusufn.co.uk`
- Route 53 public hosted zone: `aws.yusufn.co.uk`
- Route 53 DNS records for ACM validation and CloudFront routing
- Cloudflare NS records delegating the AWS subdomain

The CloudFront Free plan was selected during distribution creation, which displayed a monthly price of $0 at that time. Actual usage, eligibility and any applicable charges should still be monitored.

**Important cost considerations:**

- Route 53 public hosted zones have a recurring monthly charge.
- S3 can incur storage and request charges.
- CloudFront usage may incur charges depending on the plan, usage and applicable allowances.
- ACM public certificates are generally free when used with supported AWS-integrated services such as CloudFront.
- DNS queries and other associated service usage may also have costs depending on the configuration.

The Route 53 hosted zone should not be forgotten when reviewing ongoing AWS costs.

---

# 9. Skills and Knowledge Demonstrated

This assignment provided practical experience with several important AWS and DevOps concepts.

### Amazon S3

- Creating and configuring S3 buckets.
- Enabling static website hosting.
- Uploading and managing website files.
- Configuring public access settings.
- Understanding S3 bucket policies and resource permissions.

### Amazon CloudFront

- Creating and deploying a CloudFront distribution.
- Configuring a custom origin using an S3 website endpoint.
- Configuring viewer protocol policies.
- Understanding HTTP and HTTPS connections.
- Using managed cache policies.
- Understanding content delivery networks and edge caching.
- Creating and monitoring cache invalidations.

### AWS Certificate Manager

- Requesting public SSL/TLS certificates.
- Understanding DNS validation.
- Deploying certificates with CloudFront.
- Understanding why CloudFront certificates must be in `us-east-1`.

### Amazon Route 53 and DNS

- Creating public hosted zones.
- Configuring A Alias and CNAME records.
- Understanding NS records and DNS delegation.
- Delegating a subdomain without transferring the parent domain.
- Troubleshooting DNS using `dig`.
- Verifying DNS records through authoritative and public resolvers.

### DevOps and Troubleshooting

- Using the AWS CLI to upload website files.
- Reauthenticating expired AWS CLI sessions.
- Testing services independently to isolate problems.
- Understanding how caching affects application updates.
- Documenting infrastructure and troubleshooting steps.

---

# 10. Final Result

The assignment was successfully completed.

The static website is hosted in Amazon S3, delivered through CloudFront, secured using an ACM SSL/TLS certificate, and accessible through a custom domain managed using Route 53.

The final website is available at:

**https://aws.yusufn.co.uk**

The CloudFront cache invalidation test also demonstrated how updated content can be distributed after changes are uploaded to the S3 origin.

This project provided practical experience with AWS storage, content delivery, DNS, SSL/TLS certificates, caching and infrastructure troubleshooting.