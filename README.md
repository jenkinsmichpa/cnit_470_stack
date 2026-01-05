1) Introduction

This repository contains a Docker Compose setup for deploying a cybersecurity stack that includes Velociraptor, Nessus, and Wazuh.

All volumes and configurations are mapped to be fully contained within the repository directory.

2) System Requirements
Ensure the host system meets the following minimum requirements:
  - At least 4 CPU cores
  - At least 16 GB of RAM
  - At least 128 GB of free disk space
  - 
The more resources the better. Disk size can be painful to expand later.

2) Variable Configuration

Fill out the required IP address and Nessus activation key fields in the included `.env`.

Change the Nessus and Velociraptor default usernames and passwords in the `.env` file BEFORE deploying the stack.

Do NOT change default usernames or passwords for Wazuh until AFTER first stack deployment. See "Securing the Stack" section below.

3) Setup Script
Run the following commands to execute the setup script as root:
```shell
sudo su -
chmod +x setup.sh
./setup.sh
```
4) Stack Management Commands

Either run the following commands as root using sudo or add your user to the `docker` group by running the following command:
```shell
usermod -aG docker REPLACE_WITH_USERNAME
```

Run the following command to start the stack in the background:
```shell
docker compose up -d
```

Run the following command to cleanly shutdown the stack:
```shell
docker compose down
```

Run the following command to view the logs of all services:
```shell
docker compose logs -f
```

5) Accessing the Services

- Velociraptor: `https://HOST_IP_ADDR:8889` (use the VELOCIRAPTOR_USER / VELOCIRAPTOR_PASSWORD credentials from the `.env` file)
- Nessus: `https://HOST_IP_ADDR:8834` (use the NESSUS_USER / NESSUS_PASSWORD credentials from the `.env` file)
- Wazuh Dashboard: `https://HOST_IP_ADDR:443` (use the WAZUH_DASHBOARD_USER / WAZUH_DASHBOARD_PASSWORD credentials from the `.env` file)

6) Securing the Stack

Change Wazuh default passwords following this guide: https://documentation.wazuh.com/current/deployment-options/docker/changing-default-password.html
- Instead of changing the compose.yml/docker-compose.yml file directly, change the variables in the `.env` file.

7) Configuring Services

Obtain a Nessus activation key here: https://www.tenable.com/tenable-nessus-for-education

Navigate to `Overview` -> `Plugins` -> `Activation Code` and provide the activation key.
