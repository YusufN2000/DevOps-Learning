# Project: Hosting a Website on AWS EC2 Using NGINX, Cloudflare DNS and HTTPS

## 1. Project Overview

For this project, I wanted to put together the networking and Linux knowledge I had been learning and use it to host my own website on AWS.

The aim was to launch an Ubuntu server using AWS EC2, install and configure NGINX, connect a custom domain through Cloudflare and secure the website using HTTPS.

Throughout the project, I worked with several technologies and concepts:

- AWS EC2 for hosting the virtual server.
- Ubuntu for the server's operating system.
- Linux commands for managing the server.
- NGINX for serving the website.
- Cloudflare for domain registration and DNS management.
- Let's Encrypt and Certbot for SSL/TLS certificates.
- HTTP and HTTPS for web communication.

By the end, I had successfully hosted my own custom website and made it accessible through:

**https://yusufn.co.uk**

---

## 2. Understanding How Everything Connects

Before getting into the practical steps, it is worth understanding how the different components work together.

When someone visits my website, the following happens:

1. They enter `yusufn.co.uk` into their browser.
2. Cloudflare DNS translates the domain name into an IP address.
3. The browser connects to my AWS EC2 instance using that IP address.
4. The AWS security group checks whether the incoming connection is allowed.
5. NGINX receives the request and finds the website files.
6. NGINX sends the website back to the visitor's browser.
7. HTTPS uses an SSL/TLS certificate to encrypt the connection.

The overall process looks like this:

**Browser → Cloudflare DNS → AWS EC2 → Security Group → NGINX → Website**

---

## 3. Registering My Domain Name

### Step 1 — Purchasing a domain through Cloudflare

I started by purchasing a domain name through Cloudflare Registrar.

I searched for `yusufn.co.uk` and found that it was available, so I went ahead and registered it.

### Why did I need a domain name?

Web servers are accessed using IP addresses, but remembering an IP address is not particularly convenient.

A domain name gives the website a much easier address to remember and share.

For this project, I wanted to use my own domain rather than relying on the default AWS EC2 address.

**Screenshot 1 — Cloudflare domain registration**

Insert a screenshot of the Cloudflare dashboard showing that `yusufn.co.uk` is registered.

---

## 4. Preparing My AWS EC2 Instance

### Step 2 — Accessing my existing EC2 instance

I already had an EC2 instance running in AWS, so I used that rather than creating another one.

My instance had the following configuration:

| Setting | Configuration |
|---|---|
| Cloud provider | AWS |
| Service | EC2 |
| Operating system | Ubuntu 26.04 |
| Instance type | t2.micro |
| Region | Europe (London) |
| Region code | eu-west-2 |
| Public IPv4 address | 18.169.165.33 |

### What is EC2?

EC2 stands for Elastic Compute Cloud. It is an AWS service that allows you to create and manage virtual servers in the cloud.

Instead of running a web server on my own computer, I used an EC2 instance to host the website so that it could be accessed over the internet.

**Screenshot 2 — AWS EC2 instance**

Insert a screenshot of the EC2 console showing:

- Instance ID.
- Instance state.
- Instance type.
- Operating system.
- Region.
- Public IPv4 address: `18.169.165.33`.

Make sure no private keys or sensitive credentials are visible.

### Step 3 — Connecting to the instance using SSH

Once I had my instance ready, I needed a way to access and manage it.

I used SSH from my local WSL terminal to connect to the Ubuntu server.

Command:

```bash
ssh -i "/path/to/Linux.pem" ubuntu@18.169.165.33
```

Breaking down the command:

- `ssh` starts a Secure Shell connection.
- `-i` specifies the private key used for authentication.
- `Linux.pem` is the EC2 private key file.
- `ubuntu` is the default username for this Ubuntu instance.
- `18.169.165.33` is the public IPv4 address of the server.

SSH allows me to securely access a remote Linux server through the terminal without needing to interact with a graphical desktop.

Once connected, I was able to run Linux commands directly on the EC2 instance.

**Screenshot 3 — Successful SSH connection**

Insert a screenshot showing your terminal connected to the Ubuntu server.

Do not display or upload the contents of any `.pem` private key.

---

## 5. Updating Ubuntu and Installing NGINX

### Step 4 — Updating the package lists

Before installing anything, I updated the package lists on Ubuntu.

Command:

```bash
sudo apt update
```

What the command does:

- `sudo` runs the command with administrator privileges.
- `apt` is Ubuntu's package management tool.
- `update` refreshes the list of available software packages and their versions.

I did this first so Ubuntu had the latest package information before I installed NGINX.

### Step 5 — Installing NGINX

Next, I installed NGINX.

Command:

```bash
sudo apt install nginx -y
```

Breaking it down:

- `apt install` installs a software package.
- `nginx` is the web server I wanted to install.
- `-y` automatically confirms the installation prompt.

### What is NGINX?

NGINX is a web server that receives requests from visitors and delivers website content, such as HTML, CSS and images.

For this project, NGINX would be responsible for serving my website whenever someone visited my domain.

### Step 6 — Starting and enabling NGINX

After installation, I needed to start the NGINX service.

I ran:

```bash
sudo systemctl start nginx
```

I then enabled it so that it would start automatically whenever the server boots:

```bash
sudo systemctl enable nginx
```

Finally, I checked whether the service was running:

```bash
sudo systemctl status nginx
```

The service showed:

`active (running)`

This confirmed that NGINX had installed and started successfully.

**Screenshot 4 — NGINX running**

Insert a screenshot of the terminal showing the output of `sudo systemctl status nginx`, including `active (running)`.

---

## 6. Configuring the AWS Security Group

### Step 7 — Creating and attaching a security group

With NGINX installed, I needed to make sure visitors could actually reach the web server.

I created a security group in AWS called:

`yusufn-nginx-web-sg`

I then attached it to my existing EC2 instance.

### What is a security group?

A security group acts like a virtual firewall for an EC2 instance.

It controls which incoming and outgoing network connections are allowed.

Without the correct inbound rules, someone could try to visit my website but their connection might be blocked before it even reached NGINX.

### Step 8 — Adding the inbound rules

I configured the following inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

**HTTP — Port 80**

HTTP is the standard port used for normal, unencrypted website traffic.

**HTTPS — Port 443**

HTTPS is the secure version of HTTP. It uses SSL/TLS encryption to protect communication between the browser and the web server.

**0.0.0.0/0**

This means the rule allows traffic from any IPv4 address.

I needed these rules because I wanted my website to be publicly accessible rather than restricted to my own network.

SSH access also needs to be allowed separately so I can administer the server. Ideally, SSH should be restricted to trusted IP addresses rather than being open to everyone.

**Screenshot 5 — AWS security group inbound rules**

Insert a screenshot of the AWS security group showing both:

- HTTP — TCP port 80.
- HTTPS — TCP port 443.

---

## 7. Testing the NGINX Web Server

### Step 9 — Accessing the default NGINX welcome page

After configuring the security group and starting NGINX, I wanted to check that the server was accessible from outside AWS.

I opened my EC2 public IPv4 address in a browser:

`http://18.169.165.33`

The default NGINX welcome page appeared.

### Why was this important?

This was my first confirmation that the different components were working together.

It showed that:

- My EC2 instance was reachable over the internet.
- The security group was allowing HTTP traffic.
- NGINX was running correctly.
- The web server was responding to browser requests.

**Screenshot 6 — Default NGINX welcome page**

Insert a screenshot showing the default NGINX welcome page in your browser, accessed through `http://18.169.165.33`.

---

## 8. Connecting My Domain Using Cloudflare DNS

### Step 10 — Creating a DNS A record

Now that the web server was working, I needed to connect my domain to the EC2 instance.

I opened the Cloudflare dashboard and accessed the DNS settings for `yusufn.co.uk`.

I created the following DNS record:

| Setting | Value |
|---|---|
| Type | A |
| Name | @ |
| IPv4 address | 18.169.165.33 |
| TTL | Auto |
| Proxy status | DNS only |

### Understanding DNS and A records

DNS stands for Domain Name System.

Its job is to translate domain names into IP addresses so that computers can find the correct server.

An A record connects a domain name to an IPv4 address.

In my case, the record connected:

`yusufn.co.uk` → `18.169.165.33`

The `@` symbol represents the root domain itself.

I selected DNS only in Cloudflare so that DNS requests would resolve directly to my EC2 public IP address during the certificate setup.

### Step 11 — Verifying DNS resolution

After creating the record, I wanted to make sure the domain was resolving to the correct IP address.

I returned to my local terminal and ran:

```bash
nslookup yusufn.co.uk
```

I also used:

```bash
dig +short yusufn.co.uk
```

What these commands do:

- `nslookup` queries DNS to find the IP address associated with a domain.
- `dig` is another DNS lookup tool that provides information about DNS records.
- `+short` displays a simplified result.

Both checks returned:

`18.169.165.33`

This confirmed that my domain was pointing to the correct EC2 public IP address.

**Screenshot 7 — Cloudflare DNS A record**

Insert a screenshot of the Cloudflare DNS settings showing:

- Type: A.
- Name: @.
- Content: `18.169.165.33`.
- Proxy status: DNS only.

**Screenshot 8 — DNS verification**

Insert a screenshot of your terminal showing `nslookup` or `dig +short` returning `18.169.165.33`.

---

## 9. Creating My Own Website

### Step 12 — Creating the HTML file

Once the domain was connected and the default NGINX page was working, I wanted to replace it with my own website.

I used Nano to open the default NGINX web directory and create my main HTML file.

Command:

```bash
sudo nano /var/www/html/index.html
```

Breaking this down:

- `sudo` gives me administrator privileges.
- `nano` opens a text editor inside the terminal.
- `/var/www/html/` is the default web root directory used by the NGINX site configuration.
- `index.html` is the main HTML page that visitors see when they open the website.

I added my own HTML and CSS to create a personal landing page.

The website included:

- A personal greeting.
- An introduction to the project.
- A list of DevOps topics I was learning.
- A footer mentioning AWS and NGINX.

To save my changes in Nano, I used:

- `Ctrl + O` to save the file.
- `Enter` to confirm the filename.
- `Ctrl + X` to exit.

### Why did I do this?

The default NGINX welcome page is useful for checking that the server works, but I wanted to go further and serve my own website.

Creating `index.html` allowed me to replace the default landing page with something I had built myself.

### Step 13 — Testing the custom website

I opened the domain in my browser:

`http://yusufn.co.uk`

My custom homepage appeared successfully.

This confirmed that NGINX was now serving my own HTML page rather than just its default welcome page.

**Screenshot 9 — My custom website**

Insert a screenshot of the completed homepage showing your custom design in the browser.

---

## 10. Configuring HTTPS Using Certbot and Let's Encrypt

### Step 14 — Allowing HTTPS traffic

Before configuring HTTPS, I needed to make sure the AWS security group allowed incoming traffic on port 443.

I added the HTTPS inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTPS | TCP | 443 | 0.0.0.0/0 |

This allowed secure connections from visitors' browsers to reach the EC2 instance.

### Step 15 — Installing Certbot

Next, I needed a way to obtain and install an SSL/TLS certificate.

I first updated the package lists:

```bash
sudo apt update
```

I then installed Certbot and its NGINX plugin:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

### What is Certbot?

Certbot is a tool that helps obtain, install and manage SSL/TLS certificates.

The NGINX plugin allows Certbot to work directly with the NGINX configuration.

### What is Let's Encrypt?

Let's Encrypt is a free Certificate Authority (CA) that issues SSL/TLS certificates.

These certificates allow websites to use HTTPS and encrypt communication between the website and its visitors.

### Step 16 — Configuring the NGINX server name

Before requesting the certificate, I opened the default NGINX configuration file:

```bash
sudo nano /etc/nginx/sites-available/default
```

I located the following line:

```nginx
server_name _;
```

I changed it to:

```nginx
server_name yusufn.co.uk;
```

### Why was this necessary?

The `server_name` directive tells NGINX which domain name the server configuration should respond to.

I replaced the default placeholder with my actual domain so that NGINX could be configured for `yusufn.co.uk`.

After saving the changes, I checked the NGINX configuration:

```bash
sudo nginx -t
```

This command checks the configuration for syntax errors before applying changes.

Once the configuration test passed, I reloaded NGINX:

```bash
sudo systemctl reload nginx
```

Reloading applies the configuration changes without fully stopping the web server.

### Step 17 — Requesting the SSL certificate

With the domain pointing to the server and NGINX configured, I requested the certificate:

```bash
sudo certbot --nginx -d yusufn.co.uk
```

Breaking down the command:

- `certbot` starts the certificate management tool.
- `--nginx` tells Certbot to use the NGINX plugin.
- `-d` specifies the domain name.
- `yusufn.co.uk` is the domain I wanted to secure.

Certbot then asked me for an email address and agreement to its terms.

When prompted about redirecting HTTP traffic to HTTPS, I selected the redirect option.

Certbot successfully installed the certificate and deployed the configuration to:

`/etc/nginx/sites-enabled/default`

The terminal confirmed:

`Congratulations! You have successfully enabled HTTPS on https://yusufn.co.uk`

### Why was this important?

HTTPS encrypts the communication between a visitor's browser and the web server.

It also allows the browser to verify the website's certificate, helping protect visitors from unauthorised interception or tampering.

**Screenshot 10 — Successful Certbot installation**

Insert a screenshot showing the Certbot success message confirming that HTTPS was enabled for `yusufn.co.uk`.

---

## 11. Testing HTTPS and HTTP Redirection

### Step 18 — Testing the HTTPS connection

After installing the certificate, I wanted to check that the website was responding correctly over HTTPS.

I ran:

```bash
curl -I https://yusufn.co.uk
```

### What does this command do?

- `curl` sends a request to a URL from the terminal.
- `-I` requests the response headers instead of downloading the full website content.
- `https://yusufn.co.uk` is the secure version of my website.

The server returned:

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/html
```

A `200 OK` response means the server successfully handled the request.

### Step 19 — Testing HTTP redirection

I also wanted to make sure that visitors using the old HTTP address would automatically be sent to the secure HTTPS version.

I ran:

```bash
curl -I http://yusufn.co.uk
```

The server returned:

```text
HTTP/1.1 301 Moved Permanently
Location: https://yusufn.co.uk/
```

### What does this mean?

A `301 Moved Permanently` response tells the browser that the requested address has moved.

The `Location` header shows the new destination.

In this case, it confirms that anyone visiting the HTTP version of my domain is automatically redirected to HTTPS.

This means visitors do not need to manually type `https://` to access the secure version.

**Screenshot 11 — HTTPS and HTTP testing**

Insert a terminal screenshot showing both results:

- HTTPS returning `200 OK`.
- HTTP returning `301 Moved Permanently` with the HTTPS destination.

---

## 12. Testing Automatic SSL Certificate Renewal

### Step 20 — Testing certificate renewal

SSL/TLS certificates have an expiry date, so they need to be renewed.

Rather than relying on manual renewal, I used Certbot to test its renewal process.

Command:

```bash
sudo certbot renew --dry-run
```

Breaking this down:

- `sudo` runs Certbot with administrator privileges.
- `certbot renew` checks certificates managed by Certbot for renewal.
- `--dry-run` performs a simulated renewal rather than replacing the live certificate.

The terminal returned:

```text
Congratulations, all simulated renewals succeeded:
  /etc/letsencrypt/live/yusufn.co.uk/fullchain.pem (success)
```

### Why was this important?

This confirmed that the simulated renewal process completed successfully.

It gave me confidence that Certbot could renew my certificate when required, without me having to manually request a new certificate each time.

**Screenshot 12 — Successful certificate renewal test**

Insert a screenshot of the terminal showing the successful `certbot renew --dry-run` result.

---

## 13. Final Project Result

By the end of the assignment, I had successfully deployed my own website using AWS EC2 and made it accessible through my custom domain.

The final setup included:

| Component | Technology / Configuration |
|---|---|
| Cloud provider | AWS |
| Virtual server | EC2 |
| Operating system | Ubuntu 26.04 |
| Instance type | t2.micro |
| Web server | NGINX |
| Domain registrar and DNS | Cloudflare |
| Domain name | yusufn.co.uk |
| DNS record | A record |
| Public IPv4 address | 18.169.165.33 |
| Web traffic | HTTP and HTTPS |
| SSL/TLS certificate | Let's Encrypt |
| Certificate management | Certbot |
| Website | Custom HTML and CSS |

### Final verification

I successfully confirmed that:

- NGINX was installed and running.
- The EC2 instance was accessible over the internet.
- The AWS security group allowed HTTP and HTTPS traffic.
- Cloudflare DNS resolved my domain to the EC2 public IP.
- My custom website loaded through the domain.
- HTTPS returned `200 OK`.
- HTTP redirected to HTTPS with `301 Moved Permanently`.
- Certbot's simulated renewal completed successfully.

**Screenshot 13 — Final live website**

Insert a final browser screenshot showing:

`https://yusufn.co.uk`

Make sure the browser address bar shows the HTTPS address and your completed homepage.

---

## 14. What I Learned From This Project

This project helped me put several networking and Linux concepts into practice rather than just learning about them theoretically.

Some of the main things I worked with were:

1. Launching and managing a virtual Linux server using AWS EC2.
2. Connecting to a remote server using SSH.
3. Updating Ubuntu and installing packages using APT.
4. Managing Linux services using systemctl.
5. Configuring AWS security groups and inbound traffic.
6. Understanding how DNS A records connect domains to IP addresses.
7. Installing and configuring an NGINX web server.
8. Creating and hosting a custom HTML website.
9. Understanding the difference between HTTP and HTTPS.
10. Obtaining and installing SSL/TLS certificates using Certbot and Let's Encrypt.
11. Testing DNS resolution using `nslookup` and `dig`.
12. Testing web server responses and HTTP redirects using `curl`.
13. Testing the SSL certificate renewal process.

The biggest benefit was seeing how all these technologies work together to make a website accessible to the public.

---

## 15. Future Improvements

Although the website is working, there are a few things I would like to improve as I continue learning.

- Allocate an Elastic IP so the EC2 instance keeps the same public IPv4 address after stopping and starting.
- Restrict SSH access to trusted IP addresses.
- Replace the original exposed SSH private key and remove its corresponding public key from the server.
- Explore monitoring and logging for the EC2 instance.
- Configure a `www` subdomain if required.
- Explore Cloudflare proxying and additional security features.
- Look into automating website deployments using GitHub Actions and CI/CD.

These are areas I can build on as I develop my knowledge of AWS and DevOps.