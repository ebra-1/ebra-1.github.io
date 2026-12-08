# Deploying Uptime Kuma with Docker Compose on an Ubuntu VM (Proxmox)

**Author:** YOUR NAME
**Date:** December 2026

---

## 1. Overview

**Uptime Kuma** is a free, open-source, self-hosted monitoring tool. It checks whether websites and services are reachable (HTTP, TCP, ping, DNS and more), records their history, and can send alerts when something goes down. I chose it because monitoring is a core sysadmin task, it is lightweight, and it needs only a single container and one persistent volume, which makes it a good first Docker Compose project.

In this guide I:

1. Installed Docker Engine and the Docker Compose plugin on an Ubuntu 24.04 VM hosted on Proxmox.
2. Wrote a `.env` file and a `docker-compose.yml` file for Uptime Kuma.
3. Deployed, verified and tested the application, including a persistence test.

A fellow student should be able to follow this document from top to bottom to reproduce the result.

## 2. Environment

| Item | Value |
|---|---|
| Hypervisor | Proxmox VE (course lab) |
| Guest OS | Ubuntu 24.04.5 LTS (Noble Numbat), amd64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 (plugin) |
| Application | Uptime Kuma 2.5.13 (image tag `louislam/uptime-kuma:2`) |
| Host port | 3002 (mapped to container port 3001) |

> Replace `<VM-IP>` in the commands below with the IP address of your own VM. You can find it with `hostname -I` (note the dash before the capital `I`).

## 3. Prerequisites

- A running Ubuntu 24.04 VM with internet access.
- A user account that can use `sudo`.
- A way to reach the VM's terminal: the Proxmox web console, or SSH (`ssh <user>@<VM-IP>`). SSH is easier because you can copy and paste commands.

### 3.1 Open the VM in Proxmox

Log in to the Proxmox web interface and expand your pool in the left-hand tree. Your VM is the one with the green "running" icon (the other entries are templates). Select it and click **Console** to open a terminal in the browser. Log in with the VM's own username and password, which may differ from your Proxmox login.

![Proxmox web interface showing the running VM](images/00-proxmox-vm.png)

*The VM appears in the left tree. It is the only running machine in the pool.*

### 3.2 Check the OS version

```bash
cat /etc/os-release
```

![OS release output](images/01-os-release.png)

*The VM runs Ubuntu 24.04.5 LTS. The last command shows that Docker is not installed yet.*

## 4. Install Docker Engine

I used Docker's official apt repository instead of Ubuntu's `docker.io` package, because the official packages include the `docker compose` plugin.

### 4.1 Add Docker's apt repository

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Then add the repository to apt's sources:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Check the file. On my VM it contains `Suites: noble` and `Architectures: amd64`:

```bash
cat /etc/apt/sources.list.d/docker.sources
```

![Docker apt sources file](images/02-docker-sources.png)

*The finished sources file: `Suites: noble`, `Architectures: amd64`, and the key path ends in `docker.asc`.*

### 4.2 Install the packages

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 4.3 Test the installation

```bash
sudo docker run hello-world
```

A message starting with "Hello from Docker!" confirms that Docker works.

![hello-world output](images/03-hello-world.png)

*Docker pulled and ran the test image, confirming that Docker Engine works.*

### 4.4 Run Docker without `sudo` (optional but convenient)

```bash
sudo usermod -aG docker $USER
newgrp docker
docker --version
docker compose version
```

![Docker and Compose versions](images/04-versions.png)

*Docker 29.10.1 and Compose v5.8.1 work without `sudo`. The last command shows the VM's IP address, `10.30.51.69`; ignore `172.17.0.1`, which is Docker's internal network.*

### 4.5 Why I installed it this way

- **Official repository instead of `docker.io`.** Ubuntu offers a `docker.io` package, but Docker's own repository provides newer releases and includes the `docker-compose-plugin`, which provides the `docker compose` command this assignment needs. Mixing the two sources causes conflicts, so use one or the other.
- **`containerd.io`** is the container runtime that Docker Engine depends on, and **`docker-buildx-plugin`** adds the modern image builder.
- **The `docker` group.** Members of this group can talk to the Docker daemon without `sudo`. Be aware that this is effectively root-level access on the machine, so only add trusted users.

### 4.6 Troubleshooting the Docker installation

| Symptom | Likely cause | Fix |
|---|---|---|
| `Command 'docker' not found` | Docker is not installed yet, or the terminal session is older than the install. | Complete section 4.2, then open a new terminal session. |
| `permission denied while trying to connect to the Docker daemon socket` | Your user is not in the `docker` group yet. | Run `sudo usermod -aG docker $USER`, then `newgrp docker` (or log out and back in). Until then, prefix commands with `sudo`. |
| `Cannot connect to the Docker daemon` | The Docker service is not running. | Run `sudo systemctl status docker`. If it is stopped, run `sudo systemctl start docker` and `sudo systemctl enable docker`. |
| `curl: (22) ... 404` when downloading the key | A typo in the URL. | The URL must be exactly `https://download.docker.com/linux/ubuntu/gpg`. |
| `apt update` reports errors about `docker.sources` or a missing signature (`NO_PUBKEY`) | A typo in the sources file, or the key file is missing. | Print the file with `cat /etc/apt/sources.list.d/docker.sources` and compare it line by line with section 4.1. Confirm the key exists with `ls -l /etc/apt/keyrings/docker.asc`. |
| `Unable to locate package docker-ce` | The repository was not added, or `apt update` was not run afterwards. | Redo section 4.1 and run `sudo apt update` again. |
| Conflicts with `docker.io`, `podman-docker` or similar packages | Unofficial Docker packages are installed. | Remove them first: `sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc \| cut -f1)` (apt may say none are installed). |
| `docker: 'compose' is not a docker command` | The Compose plugin is missing. | Run `sudo apt install docker-compose-plugin`. |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another apt process, such as automatic updates, is running. | Wait a minute and run the command again. |

Verify the whole installation at any time with:

```bash
docker --version
docker compose version
sudo systemctl status docker
```

## 5. Create the project files

### 5.1 Project directory

```bash
mkdir new-uptime-kuma-deployment
cd new-uptime-kuma-deployment
```

### 5.2 The `.env` file

The `.env` file stores the host port so it can be changed without editing the compose file.

```bash
echo "KUMA_PORT=3002" > .env
cat .env
```

Contents of `.env`:

```
KUMA_PORT=3002
```

### 5.3 The `docker-compose.yml` file

```bash
cat > docker-compose.yml <<'EOF'
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma-new
    ports:
      - "${KUMA_PORT}:3001"
    volumes:
      - uptime-kuma-data-new:/app/data
    restart: always

volumes:
  uptime-kuma-data-new:
EOF
```

The quotes around `'EOF'` stop the shell from replacing `${KUMA_PORT}` while writing the file. YAML needs spaces for indentation, never tabs. Check it with `cat docker-compose.yml`.

![Project files](images/05-project-files.png)

*The project directory with `.env` and `docker-compose.yml`.*

### 5.4 What each part does

| Line | Purpose |
|---|---|
| `image: louislam/uptime-kuma:2` | The Docker image to run. The `2` tag always points to the latest Uptime Kuma v2 release (see the note in section 9). |
| `container_name: uptime-kuma-new` | A fixed, readable container name. |
| `ports: "${KUMA_PORT}:3001"` | Publishes container port 3001 on the host. The host port is read from `.env` (3002), so the app is reached at `http://<VM-IP>:3002`. |
| `volumes: uptime-kuma-data-new:/app/data` | Stores the app's database and settings in a named Docker volume, so they survive container restarts and re-creation. |
| `restart: always` | Starts the container automatically after a reboot or crash. |
| `volumes: uptime-kuma-data-new:` | Declares the named volume. |

Newer Docker Compose versions no longer need the old `version:` line at the top. Including it only prints a warning, so I left it out.

## 6. Deploy

Run the command from inside the project directory:

```bash
docker compose up -d
```

The first run downloads the image, so it takes a short while. Compose then creates the network, the volume and the container.

![docker compose up output](images/06-compose-up.png)

*The image was pulled, then the network, volume and container were created and started. The last line lists the volume.*

## 7. Verify the deployment

Run these one at a time. Wait about 30 seconds after `up -d` so the container is fully started.

**1. Startup logs:**

```bash
docker compose logs
```

The log shows Uptime Kuma 2.5.13 starting. The line `db-config.json is not found or invalid` is normal on a first start, because the database has not been chosen yet. The log ends with `Waiting for user action...`.

![docker compose logs and ps](images/07-logs-ps.png)

*Startup logs for Uptime Kuma 2.5.13 and, below them, `docker compose ps` showing `Up ... (healthy)` with `0.0.0.0:3002->3001/tcp`.*

**2. Container status and port mapping:**

```bash
docker compose ps
```

The container `uptime-kuma-new` should show `Up ... (healthy)` and the mapping `0.0.0.0:3002->3001/tcp`.

**3. Persistent volume:**

```bash
docker volume ls | grep uptime-kuma-data-new
```

Compose prefixes the volume name with the project name, so it appears as `new-uptime-kuma-deployment_uptime-kuma-data-new`.

*The volume line is visible at the bottom of the screenshot in section 6.*

## 8. Access the dashboard and test it

1. On any computer that can reach the VM, open `http://<VM-IP>:3002` in a browser.
2. On first start Uptime Kuma asks which database to use. I chose **SQLite**, the simplest option, which stores its data in `/app/data` and therefore in the Docker volume.
3. Create an admin username and password. Use a strong password and store it somewhere safe.
4. The empty dashboard appears, with every Quick Stats counter at 0.

![Empty dashboard](images/09-dashboard-empty.png)

*The dashboard served from the VM at `http://10.30.51.69:3002`. Every counter is 0 because no monitors exist yet. The browser marks it "Not Secure" because it uses HTTP.*

### 8.1 Add a monitor

1. Click **Add New Monitor**. On a narrow window this is the `+` icon.
2. Monitor type: **HTTP(s)**. Name: `Google`. URL: `https://google.com`. Click **Save**.
3. After a few seconds the monitor is **Up** with the message `200 - OK`, and the Up counter shows 1.

![Monitor is up](images/10-monitor-up.png)

*The Google monitor is Up with `200 - OK`, and the Up counter shows 1. This shows that Uptime Kuma is working and reaching the internet.*

### 8.2 Persistence test

To prove the data survives, I removed and re-created the container:

```bash
docker compose down
docker compose up -d
```

`docker compose down` removes the container and network but **keeps the named volume**. After reloading the dashboard, the admin login and the Google monitor were still there, along with the monitor's event history from before the restart. Do **not** add `-v` to `down`, because that deletes the volume and all data.

![Containers removed and re-created](images/11-down-up.png)

*`docker compose down` removed only the container and the network. No volume was removed, so the data is kept.*
![Monitor still present after restart](images/12-after-restart.png)

*After the restart, the dashboard at `http://10.30.51.69:3002` still shows the Google monitor at 100% uptime. The original `Up` event from 2026-12-08 01:25:09, recorded before the restart, is still listed, which proves the data survived in the Docker volume.*

## 9. Issues I ran into and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| Dashboard showed "This Uptime Kuma version is outdated" | The `latest` tag still points to the old v1 release, which no longer gets bug or security fixes. | Changed the image tag to `louislam/uptime-kuma:2`, which is the recommended tag for v2. |
| `hostname I` said I needed root | I left out the dash. `hostname I` tries to *change* the host name. | The correct command is `hostname -I`. |
| `curl: (22) The requested URL returned error: 404` | A typo in the Docker GPG key URL (`ubuntugpg` instead of `ubuntu/gpg`). | Re-ran the command with the correct URL. |
| Several typos in `docker.sources` (`Suits`, `Types:deb`, a wrong path, `dokcer.asc`) | Typing a multi-line command by hand in the Proxmox web console. | Rewrote the file and always ran `cat` on it afterwards to check every line. Using SSH and pasting avoids this. |
| `sed` fix failed with "unterminated `s` command" | Missing the second part of the replacement (`s/wrong/right/`). | Used the `nano` editor to correct the line instead. |
| Warning that `version` is obsolete | Newer Compose ignores the `version:` key. | Removed that line from `docker-compose.yml`. |

**Tip:** After creating any config file by hand, print it with `cat` and read every line before using it.

### Screenshots of the problems

![Outdated version warning](images/issue-1-outdated-latest-tag.png)

*The warning I got with the `latest` tag (seen during a first test run on a Windows PC with Docker Desktop). It says the tag still points to v1.*

![hostname without a dash](images/issue-2-hostname.png)

*`hostname I` fails with "you must be root to change the host name". The correct command is `hostname -I`.*

![curl 404 error](images/issue-3-curl-404.png)

*The first `curl` command returned 404 because the URL read `ubuntugpg`; the second, with `ubuntu/gpg`, succeeded.*

![Typos in the sources file](images/issue-4-sources-typos.png)

*A hand-typed sources file with a stray `deb` line and `Suits:` instead of `Suites:`. I found these by printing the file with `cat`.*

## 10. Security notes

This setup is for a lab only. Do not run it in production without hardening it:

- **No HTTPS.** The dashboard is served over plain HTTP (the browser shows "Not Secure"), so the admin password travels unencrypted. In production, put a reverse proxy such as Nginx, Caddy or Traefik in front of it with a TLS certificate.
- **Access control.** Use a strong, unique admin password and enable two-factor authentication in Uptime Kuma's settings. Do not expose port 3002 to the internet. Restrict it with a firewall or a VPN.
- **Docker and firewalls.** Ports published by Docker can bypass `ufw` rules. Restrict access with rules that Docker honours (the `DOCKER-USER` chain) or bind the port to a specific address.
- **Updates and backups.** Pin a version tag, update regularly, and back up the `uptime-kuma-data-new` volume.

## 11. Cleanup

To stop and remove the containers but keep the data:

```bash
docker compose down
```

To also delete the data volume (this is permanent):

```bash
docker compose down -v
```

## 12. Files used

| File | Description |
|---|---|
| [`docker-compose.yml`](docker-compose.yml) | Defines the Uptime Kuma service, port mapping and persistent volume. |
| `.env` | Holds `KUMA_PORT=3002` (shown in section 5.2; it is in the repository's file list but is not served as a web page). |

## 13. References

- Uptime Kuma project: https://github.com/louislam/uptime-kuma
- Uptime Kuma Docker tags: https://github.com/louislam/uptime-kuma/wiki/Docker-Tags
- Install Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Docker Compose documentation: https://docs.docker.com/compose/
