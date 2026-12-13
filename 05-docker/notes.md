# Docker Learning Notes 🐳

## 1. Introduction to Docker

### What is Docker?

Docker is a platform used to develop, ship and run applications inside containers.

**Docker Engine** is the software responsible for building, running and managing Docker containers.

**Docker Hub** is an online registry where Docker images can be stored and shared.

### What are Containers?

A container is a lightweight, isolated environment that runs an application along with everything it needs to work.

The basic structure of a container environment consists of:

1. **Infrastructure:** The physical or virtual hardware where everything runs (e.g. a laptop or cloud server).
2. **Host Operating System:** The operating system running on the infrastructure (e.g. Windows, Linux or macOS).
3. **Docker Engine:** The software that builds and manages containers.
4. **Containers:** The isolated environments that run applications.

Containers share the host operating system's kernel, making them more lightweight than virtual machines.

### What are Docker Images?

A Docker image is a read-only template containing everything needed for an application to run.

It acts as a snapshot of an application and its dependencies at a particular point in time.

Images are immutable once built. If changes are needed, you update the Dockerfile or application and build a new image.

### What is a Dockerfile?

A Dockerfile is a text file containing instructions that tell Docker how to build a Docker image.

It defines things such as:
- The base image.
- The working directory.
- Application dependencies.
- Files that need to be copied.
- Commands to execute.
- The command used to start the application.

---

## 2. Containers vs Virtual Machines

Both containers and virtual machines (VMs) allow applications to run in isolated environments, but they work differently.

### Virtual Machines

Virtual machines use a **Hypervisor** to create, manage and allocate resources to virtual machines.

Each VM runs its own complete guest operating system.

This makes VMs more resource-intensive because each one requires its own operating system and additional CPU, memory and storage.

### Containers

Containers use the Docker Engine to create and manage isolated environments.

Unlike VMs, containers share the host operating system's kernel rather than running a complete guest operating system.

This makes containers more lightweight and efficient.

**Key difference:**

- VMs virtualise hardware and run separate guest operating systems.
- Containers share the host OS kernel and isolate applications.

---

## 3. Common Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base image to use. |
| `RUN` | Executes commands when building the Docker image. |
| `COPY` | Copies files from the host machine into the image. |
| `WORKDIR` | Specifies the working directory inside the image/container. |
| `CMD` | Specifies the default command to run when a container starts. |

---

## 4. Containerising a Web Application

### What is Flask?

Flask is a lightweight Python framework used to build web applications and websites.

### How to Containerise an Application

To containerise a web application, follow these steps:

1. **Create the application:** Write the application code.
2. **Create a Dockerfile:** Define the instructions needed to package the application.
3. **Build the image:** Use the `docker build` command.
4. **Run the container:** Use the `docker run` command.

### Building a Docker Image

```bash
docker build -t [image-name] .
```

- `docker build` builds the image.
- `-t` assigns a name (tag) to the image.
- `.` tells Docker to use the current directory as the build context.

### Running a Container

```bash
docker run [image-name]
```

You can add additional options depending on how you want the container to run.

**Run in the background:**

```bash
docker run -d [image-name]
```

The `-d` flag runs the container in detached mode, meaning it runs in the background rather than attaching to your terminal.

**Map ports:**

```bash
docker run -d -p 5000:5000 [image-name]
```

The `-p` flag maps a port on your host machine to a port inside the container.

The format is:

```text
-p [HOST PORT]:[CONTAINER PORT]
```

---

## 5. Docker Networking

Docker networking allows containers to communicate with each other and, where configured, external networks.

### Types of Docker Networks

**Bridge Network**

- Allows containers on the same bridge network to communicate.
- Containers can communicate using their container names as hostnames when using a user-defined bridge network.
- Provides network isolation from the host's network.

**Host Network**

- The container shares the host machine's network namespace.
- Removes the normal network isolation between the container and host.
- Port publishing with `-p` is not needed in this mode.

**None Network**

- Disables normal network connectivity for the container.
- The container has no external network access through a Docker network.

### Creating a Container: The Process

The basic process of creating and running a container is:

```text
Application Code
       ↓
   Dockerfile
       ↓
   Docker Image
 (docker build -t)
       ↓
 Custom Network
 (optional)
       ↓
    Container
  (docker run -d)
```

**Breaking down the process:**

1. **Application code:** Create the application.
2. **Dockerfile:** Write the instructions for packaging the application.
3. **Docker image:** Build the image using `docker build -t`.
4. **Custom network (optional):** Create a network using `docker network create` if containers need to communicate.
5. **Container:** Create and start the container using `docker run -d`.

### Linking Multiple Containers

To allow multiple containers to communicate with each other:

1. Build an image for each application.
2. Create a shared custom Docker network.
3. Attach each container to the same network using `--network`.
4. Ensure each application has the necessary dependencies and connection configurations.

Dependencies are installed as part of the image build process, usually through the Dockerfile.

Connection settings are configured in the application code and supplied when running the container, often through environment variables.

**Important:** Containers on the same user-defined bridge network can communicate using their container names as hostnames.

Example:

```bash
docker network create my-custom-network
```

```bash
docker run -d --name mydb --network my-custom-network [image-name]
```

```bash
docker run -d --name myapp --network my-custom-network [image-name]
```

The application can then connect to the database using `mydb` as its hostname.

---

## 6. Docker Compose

### What is Docker Compose?

Docker Compose is a tool used to create, configure and run multiple Docker containers together using a single configuration file.

The configuration file is normally written in YAML format (`.yml` or `.yaml`).

It defines:
- The services (containers) required.
- Which images to use or build.
- Port mappings.
- Environment variables.
- Volumes.
- Dependencies between services.
- Network configuration.

**Important:** Docker Compose automatically creates a network for the application's services, allowing them to communicate. You do not normally need to create a custom network manually.

### Common Docker Compose Commands

**Start containers in the background:**

```bash
docker compose up -d
```

Creates and starts the services defined in the Compose file.

**Stop containers:**

```bash
docker compose stop
```

Stops the containers but keeps them so they can be started again.

**Stop and remove containers:**

```bash
docker compose down
```

Stops and removes the containers and the Compose-created network. Named volumes are kept unless you also specify `-v`.

### Specifying a Compose File

Docker Compose automatically looks for a file named:

- `compose.yaml`
- `compose.yml`
- `docker-compose.yaml`
- `docker-compose.yml`

If your file has a different name, specify it using `-f`.

Example:

```bash
docker compose -f [filename] up -d
```

You can also use `stop` or `down` instead of `up`.

---

## 7. Docker Registries

### What is a Docker Registry?

A Docker registry is a place where Docker images are stored, managed and shared.

There are two main types:

- **Public registry:** Images can be accessed by everyone, subject to the registry's rules.
- **Private registry:** Access is restricted to authorised users.

**Docker Hub** is an example of a public Docker registry.

### Docker Repository

A Docker repository stores a collection of related images under a particular name.

For example, a repository can contain different versions of an application using tags.

### Pushing an Image to Docker Hub

First, build the image using your Docker Hub username and repository name:

```bash
docker build -t [docker-username]/[repository-name]:[tag] .
```

Then push the image:

```bash
docker push [docker-username]/[repository-name]:[tag]
```

### Pulling an Image from Docker Hub

To download an image from a repository:

```bash
docker pull [docker-username]/[repository-name]:[tag]
```

---

## 8. AWS ECR – Elastic Container Registry

### What is AWS ECR?

Amazon Elastic Container Registry (ECR) is a managed container image registry provided by Amazon Web Services (AWS).

It allows you to store, manage and share Docker images in AWS.

ECR can be used to store images that will later be deployed to services such as Amazon ECS and Amazon EKS.

### Pushing a Docker Image to AWS ECR

The general process is:

1. Create an ECR repository in AWS.
2. Follow the authentication and push commands provided by AWS.
3. Tag your Docker image with the ECR repository address.
4. Push the image to ECR.

AWS provides the commands required for your specific repository.

### Pulling an Image from AWS ECR

To pull an image:

1. Authenticate Docker with ECR.
2. Use the `docker pull` command with the ECR image URI.

Example:

```bash
docker pull [AWS-ECR-REPOSITORY-URI]:[tag]
```

### Using ECR Images with Docker Compose

If you have already pushed an image to ECR, you can reference it directly in your Compose file.

Instead of building an image locally using `build`, use `image`.

Example:

```yaml
services:
  app:
    image: [AWS-ECR-REPOSITORY-URI]:[tag]
```

This tells Docker Compose to use the image stored in ECR rather than building an image from a local Dockerfile.

**Important:** Using an ECR image does not automatically configure networking. You still need to configure the relevant services, networks and connection settings.

---

## 9. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker images` | Displays all Docker images stored locally. |
| `docker inspect [ID/NAME]` | Displays detailed information about a Docker container or image. |
| `docker rmi [image ID]` | Removes a Docker image stored locally. |
| `docker rm [container ID/NAME]` | Removes a container. |
| `docker stop [container ID/NAME]` | Stops a running container. |
| `docker start [container ID/NAME]` | Starts an existing stopped container. |
| `docker ps` | Displays running containers. |
| `docker ps -a` | Displays all containers, including stopped containers. |
| `docker network ls` | Lists Docker networks. |
| `docker volume ls` | Lists Docker volumes. |
| `docker logs [container ID/NAME]` | Displays container logs. |
| `docker system prune` | Removes unused Docker resources to free up storage. |

### Understanding Some Important Commands

**`docker rmi`**

Removes Docker images stored locally. An image cannot normally be removed while it is being used by an existing container.

**`docker rm`**

Removes a container itself. A running container must be stopped first, unless you use the force option.

**`docker system prune`**

Cleans up unused Docker resources, including:
- Stopped containers.
- Unused networks.
- Dangling images.
- Build cache.

Be careful when using prune commands because they permanently remove resources.

---

## 10. Multi-Stage Builds

### What are Multi-Stage Builds?

Multi-stage builds use multiple `FROM` instructions in a Dockerfile to create a smaller, cleaner and more efficient final Docker image.

They are particularly useful when an application requires build tools or dependencies that are not needed when the application is running.

### How Multi-Stage Builds Work

**Stage 1 – Build Stage**

- Starts with a base image.
- Installs the necessary dependencies and build tools.
- Prepares the application.
- Produces the files needed for the final image.

**Stage 2 – Final Stage**

- Starts with a fresh base image.
- Copies only the necessary files from Stage 1.
- Runs the application without including unnecessary build tools.

Example:

```dockerfile
FROM python:3.12 AS builder

WORKDIR /app

COPY requirements.txt .

RUN pip install --prefix=/install -r requirements.txt


FROM python:3.12-slim

WORKDIR /app

COPY --from=builder /install /usr/local

COPY . .

CMD ["python", "app.py"]
```

**Key benefit:** Multi-stage builds help reduce image size, improve efficiency and minimise unnecessary software in the final image.

---

## 11. Container Orchestration

### What is Orchestration?

Container orchestration is the process of automatically managing containers across one or more machines.

It is particularly useful when managing large-scale deployments.

Orchestration helps to:

- Manage large numbers of containers.
- Ensure high availability.
- Automate scaling.
- Recover from failures.
- Simplify complex deployments.
- Improve reliability.
- Manage resource utilisation.

Two popular container orchestration tools are Kubernetes and Docker Swarm.

### Kubernetes

Kubernetes is an open-source platform used to automate the deployment, scaling and management of containerised applications.

It helps ensure containers are deployed correctly, scaled according to demand and restarted or rescheduled when failures occur.

**Key Features:**

- Automatic scaling through Horizontal Pod Autoscaling.
- Self-healing capabilities.
- High availability.
- Large and active community.
- Supports complex, large-scale deployments.
- More difficult to initially configure and learn.

### Docker Swarm

Docker Swarm is Docker's native container orchestration tool.

It allows you to manage multiple Docker containers across a cluster of machines.

**Key Features:**

- Supports service scaling.
- Integrated with Docker Engine.
- Relatively easy to set up.
- Provides service discovery and load balancing.
- Smaller ecosystem and community compared with Kubernetes.
- Has fewer advanced orchestration capabilities than Kubernetes.

### Kubernetes vs Docker Swarm

| Feature | Kubernetes | Docker Swarm |
|---|---|---|
| Setup | More complex | Easier |
| Scaling | Supports automatic scaling | Supports manual service scaling |
| Community | Large community | Smaller community |
| Complexity | More complex | Simpler |
| Best suited for | Large and complex deployments | Simpler container clusters |

---

## 12. Key Learning Takeaways

- Docker packages applications and their dependencies into containers.
- Dockerfiles contain instructions for building images.
- Images are used to create containers.
- Docker networking allows containers to communicate.
- Docker Compose simplifies managing multiple containers.
- Docker registries store and distribute images.
- AWS ECR provides a managed image registry within AWS.
- Multi-stage builds help create smaller and more efficient images.
- Kubernetes and Docker Swarm help manage containers at scale.
