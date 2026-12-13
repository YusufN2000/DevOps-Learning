# CoderCo Containers Challenge – Flask & Redis 🐳

## Project Overview

This project was completed as part of the CoderCo Containers Challenge.

The objective was to build a multi-container application consisting of a Python Flask web application and a Redis database, using Docker and Docker Compose to manage both services.

The Flask application contains a homepage and a visit counter. Redis stores the visit count and increments it every time the counter route is accessed.

This project demonstrates practical experience with containerisation, Dockerfiles, Docker networking, Docker Compose, environment variables, healthchecks and persistent storage.

## Technologies Used

- **Python 3.12** – Programming language used to build the application.
- **Flask** – Python web framework used to create the web application.
- **Redis 7** – In-memory key-value database used to store the visit counter.
- **Docker** – Used to build images and run containers.
- **Docker Compose** – Used to configure and manage multiple containers.
- **YAML** – Used to define the Docker Compose configuration.

## Project Structure

The project is organised into separate directories for the Flask application, Redis configuration and screenshots.

```text
docker-container-challenge/
│
├── flask/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
│
├── redis/
│   └── Dockerfile
│
├── screenshots/
│
├── docker-compose.yml
└── README.md
```

<img src="./screenshots/project structure.png">

## 1. Building the Flask Application 🐍

The Flask application provides two routes:

**Homepage (`/`)**

Displays a welcome message when a user accesses the application.

**Visit Counter (`/count`)**

Increments the visit counter each time the route is accessed. Redis stores the counter using a key called `visit_count`.

The application uses environment variables to configure the Redis connection, allowing the connection details to be supplied through Docker Compose.

### Flask Application

<img src="./screenshots/app.py code.png">

### Python Dependencies

The `requirements.txt` file contains the Python libraries required by the application:

- Flask
- redis

These dependencies are installed when Docker builds the Flask image.

<img src="./screenshots/requirements.png">

## 2. Creating the Dockerfiles 🐳

Separate Dockerfiles were created for the Flask application and Redis database.

### Flask Dockerfile

The Flask Dockerfile uses `python:3.12-slim` as its base image.

It sets the working directory, copies the application files, installs the required Python dependencies and starts the Flask web server on port 5000.

<img src="./screenshots/flask dockerfile.png">

### Redis Dockerfile

The Redis Dockerfile uses the official `redis:7-alpine` image.

It exposes port 6379 and starts Redis with Append Only File (AOF) persistence enabled.

<img src="./screenshots/redis dockerfile.png">

## 3. Configuring Docker Compose ⚙️

Docker Compose was used to manage both services from a single YAML configuration file.

The configuration includes:

- **Flask service:** Builds the Flask image and publishes port 5000.
- **Redis service:** Builds the Redis image and provides the database service.
- **Environment variables:** Supplies Redis connection details to Flask.
- **Healthcheck:** Uses `redis-cli ping` to check Redis availability.
- **Service dependency:** Ensures Flask starts after Redis becomes healthy.
- **Persistent volume:** Maps a named Docker volume to Redis's `/data` directory.

Both containers communicate over the Docker Compose network using the Redis service name.

<img src="./screenshots/docker compose file.png">

## 4. Building and Running the Containers 🚀

The following command was used to build the Docker images and start both containers:

```bash
docker compose up --build -d
```

**Command breakdown:**

- `docker compose` – Uses Docker Compose to manage the services.
- `up` – Creates and starts the services.
- `--build` – Builds the images before starting the containers.
- `-d` – Runs the containers in detached mode.

<img src="./screenshots/docker build.png">

### Verifying the Containers

To verify that both containers were running, the following command was used:

```bash
docker compose ps
```

The output confirmed that the Flask container was running and Redis had successfully passed its healthcheck.

<img src="./screenshots/continers running.png">

## 5. Testing the Application 🧪

Once both containers were running, the application was accessed through a web browser.

### Homepage

The Flask homepage was accessed using:

```text
http://localhost:5000
```

The homepage successfully displayed the welcome message.

<img src="./screenshots/homepage.png">

### Visit Counter

The Redis visit counter was accessed using:

```text
http://localhost:5000/count
```

The counter successfully retrieved and incremented the value stored in Redis.

<img src="./screenshots/visit counter.png">

Refreshing the page increased the counter, demonstrating that Flask was successfully communicating with Redis and storing application data.

<img src="./screenshots/counter increment.png">

## 6. Key Docker