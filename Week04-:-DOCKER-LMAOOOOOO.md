# Docker Lab - SYS-265

## Overview

This lab focused on setting up and configuring Docker on an Ubuntu 20.04 cloud server, containerization fundamentals, and deploying a simple web application using Docker Compose. Along the way, we also worked with networking, user management, and troubleshooting common issues with containerized environments.

---

## Setting Up the Environment

We started by setting up a new VM named `docker01` with the static IP `10.0.5.12` and configuring the hostname.

### Configuring Networking with Netplan

Ubuntu uses Netplan to manage network configurations. The static IP address was configured by modifying `/etc/netplan/00-installer-config.yaml`:

   ```yaml
   network:
     ethernets:
       ens33:
         dhcp4: no
         addresses:
           - 10.0.5.12/24
         gateway4: 10.0.5.1
         nameservers:
           addresses:
             - 8.8.8.8
             - 8.8.4.4
     version: 2

Apply the changes:

```bash
sudo netplan apply
```

### Updating Hostname

To permanently change the hostname, we updated the following files:

```bash
sudo hostnamectl set-hostname docker01-yourname
sudo nano /etc/hostname
```

Then, we updated the `/etc/hosts` file:

```bash
127.0.0.1   localhost
127.0.1.1   docker01-yourname
```

To ensure the new hostname is saved, we modified `cloud.cfg`:

```bash
sudo nano /etc/cloud/cloud.cfg
```

Locate `preserve_hostname: false` and change it to:

```yaml
preserve_hostname: true
```

---

## Connecting via SSH

We verified remote access from `mgmt01` using SSH:

```bash
ssh youruser@docker01
```

After connecting, we elevated privileges and tested external network connectivity:

```bash
sudo -i
ping champlain.edu
```

---

## Installing Docker

We followed the [DigitalOcean Guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) to install Docker:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

### Verifying Docker Installation

To confirm Docker was running:

```bash
sudo systemctl status docker
```

To verify the Docker version:

```bash
docker --version
```

---

## Running the Hello-World Container

We tested Docker by running:

```bash
docker run hello-world
```

### Explanation

If the image was not found locally, Docker pulled it from Docker Hub and created a container to execute it. The container printed a confirmation message, verifying Docker functionality.

---

## Installing Docker-Compose

We installed Docker Compose:

```bash
sudo apt update
sudo apt install -y docker-compose
```

To verify the installation:

```bash
docker-compose --version
```

---

## Running a Custom Container

We tested a custom container using Arch Linux:

```bash
docker run --rm archlinux /bin/echo "HELLO SYS265 SNOWY DAYS"
```

---

## Understanding Docker and Kernel Sharing

We examined how containers share the host's kernel by running:

```bash
uname -r
docker run -it ubuntu uname -r
```

The results confirmed that containers do not have independent kernels but share the host’s.

---

## Deploying a Simple Web Application

To run a simple Python web application:

```bash
docker run -d -P training/webapp python app.py
```

### Understanding `-d` and `-P`

- `-d`: Runs the container in detached mode.
- `-P`: Maps container ports to random host ports.

To identify the mapped port:

```bash
docker ps
```

We allowed traffic on the assigned port:

```bash
sudo ufw allow <PortX>/tcp
sudo ufw reload
```

After this, we accessed the web application from `mgmt01`.

---

## Deploying WordPress with Docker-Compose

We used a `docker-compose.yml` file to define a WordPress setup.

Example `docker-compose.yml`:

```yaml
version: '3.1'

services:
  wordpress:
    image: wordpress
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_ROOT_PASSWORD: somerootpassword
```

To deploy:

```bash
docker-compose up -d
```

Once running, we accessed the WordPress setup page via hostname.

---

## Conclusion and Key Takeaways

This lab reinforced key concepts in containerization and Docker:

- **Networking Configuration:** Using Netplan for static IPs.
- **User & Host Management:** Persisting hostnames via `cloud.cfg`.
- **Docker Fundamentals:** Installing, verifying, and running containers.
- **Kernel Sharing:** Containers share the host’s kernel.
- **Docker-Compose:** Simplifies multi-container deployments.
- **Port Mapping & Security:** Understanding `docker run -d -P` and configuring UFW.

### Frequently Used Commands:

```bash
# Check Docker version
docker --version

# List running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# Start a container
docker start <container_id>

# Stop a container
docker stop <container_id>

# Remove a container
docker rm <container_id>

# Pull an image
docker pull <image_name>

# Run a container
docker run <image_name>

# Remove all stopped containers
docker container prune
```

By the end of the lab, we successfully deployed and accessed a WordPress site, reinforcing our understanding of Docker-based deployments.