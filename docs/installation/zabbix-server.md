# Zabbix Server and Web Frontend Deployment

## 1. Overview

This document describes the deployment of Zabbix Server and Zabbix Web Frontend using Docker Compose.

The deployment is part of the Zabbix Production-Like Monitoring Lab.

Zabbix Server and Web Frontend run on a dedicated Rocky Linux virtual machine, while PostgreSQL runs on a separate virtual machine.

### Components

| Component | Technology |
|---|---|
| Operating System | Rocky Linux 10.2 |
| Container Runtime | Docker |
| Container Orchestration | Docker Compose |
| Monitoring Server | Zabbix Server 8.0.1 |
| Web Interface | Zabbix Web with Nginx |
| Database | PostgreSQL 18 |
| Timezone | Europe/Berlin |

## 2. Architecture

### Virtual Machines

| VM | IP Address | Role |
|---|---|---|
| zabbix-01 | 192.168.56.10 | PostgreSQL Database |
| zabbix-02 | 192.168.56.11 | Zabbix Proxy (planned) |
| zabbix-03 | 192.168.56.12 | Zabbix Agent and Test Services (planned) |
| zabbix-server | 192.168.56.13 | Zabbix Server and Web Frontend |

### Network Communication

| Source | Destination | Port | Purpose |
|---|---|---|---|
| zabbix-server | zabbix-01 | 5432 | PostgreSQL |
| Zabbix Agent | zabbix-server | 10051 | Active checks |
| Zabbix Server | Zabbix Agent | 10050 | Passive checks |
| Administrator | zabbix-server | 8080 | Web interface |

## 3. Project Structure

The relevant project files are organized as follows:

    zabbix-production-lab/
    ├── .env
    ├── .env.example
    ├── compose/
    │   ├── database/
    │   │   └── compose.yaml
    │   └── server/
    │       └── compose.yaml
    └── docs/
        └── installation/
            ├── postgresql.md
            └── zabbix-server.md

The `.env` file contains database credentials and must not be committed to Git.

## 4. Environment Variables

The Zabbix Server and Web Frontend use the same environment file.

Required variables:

    POSTGRES_DB=zabbix
    POSTGRES_USER=zabbix
    POSTGRES_PASSWORD=CHANGE_ME

Use the actual database password configured on the PostgreSQL server. Never commit the real `.env` file to Git.

| Variable | Purpose |
|---|---|
| DB_SERVER_HOST | PostgreSQL server address |
| DB_SERVER_PORT | PostgreSQL server port |
| POSTGRES_DB | Database name |
| POSTGRES_USER | Database username |
| POSTGRES_PASSWORD | Database password |
| ZBX_SERVER_HOST | Zabbix Server address used by Web Frontend |
| PHP_TZ | PHP timezone |

## 5. Docker Compose Configuration

The Compose file is located at:

    compose/server/compose.yaml

Current configuration:

    services:
      zabbix-server:
        image: zabbix/zabbix-server-pgsql:alpine-8.0.1
        container_name: zabbix-server
        restart: unless-stopped
        init: true
        env_file:
          - ../../.env
        environment:
          DB_SERVER_HOST: 192.168.56.10
          DB_SERVER_PORT: 5432
        ports:
          - "192.168.56.13:10051:10051"

      zabbix-web:
        image: zabbix/zabbix-web-nginx-pgsql:alpine-8.0.1
        container_name: zabbix-web
        restart: unless-stopped
        env_file:
          - ../../.env
        environment:
          DB_SERVER_HOST: 192.168.56.10
          DB_SERVER_PORT: 5432
          ZBX_SERVER_HOST: zabbix-server
          PHP_TZ: Europe/Berlin
        ports:
          - "192.168.56.13:8080:8080"

### Configuration Explanation

Zabbix Server:

- `image`: Uses the official Zabbix Server image with PostgreSQL support.
- `container_name`: Assigns a fixed container name.
- `restart`: Automatically restarts the container unless explicitly stopped.
- `init: true`: Uses an init process to manage child processes.
- `env_file`: Loads database credentials.
- `DB_SERVER_HOST`: Points to the PostgreSQL VM.
- `DB_SERVER_PORT`: Defines the PostgreSQL connection port.
- `ports`: Publishes the Zabbix Server port on the VM host-only IP.

Zabbix Web:

- `image`: Uses the official Zabbix Web image with Nginx and PostgreSQL support.
- `container_name`: Assigns a fixed container name.
- `restart`: Automatically restarts the container unless explicitly stopped.
- `env_file`: Loads database credentials.
- `DB_SERVER_HOST`: Points to the PostgreSQL VM.
- `DB_SERVER_PORT`: Defines the PostgreSQL connection port.
- `ZBX_SERVER_HOST`: Uses the Compose service name to reach Zabbix Server.
- `PHP_TZ`: Configures the PHP timezone.
- `ports`: Publishes the Web Frontend on the host-only IP.

### Docker Compose Networking

Docker Compose creates a default network for the services.

The Web Frontend communicates with Zabbix Server using its service name:

    zabbix-server

This avoids depending on a dynamically assigned container IP address.

## 6. Validate the Compose Configuration

Before deploying, validate the Compose configuration:

    docker compose -f compose/server/compose.yaml config -q

No output indicates that the Compose configuration passed validation.

## 7. Deploy Zabbix Server and Web Frontend

Run the following command from the project root:

    docker compose -f compose/server/compose.yaml up -d

The `-d` option runs containers in detached mode.

Check the container status:

    docker compose -f compose/server/compose.yaml ps

Expected result:

- `zabbix-server` should be running.
- `zabbix-web` should be running and become healthy.

## 8. Verify Container Health

Check container status:

    docker compose -f compose/server/compose.yaml ps

Inspect the Web Frontend health status:

    docker inspect --format='{{.State.Health.Status}}' zabbix-web

Expected output:

    healthy

Check container resource usage:

    docker stats --no-stream

## 9. Verify Network Ports

Check the listening ports on the host:

    sudo ss -lntp | grep -E '10051|8080'

Expected listening addresses:

    192.168.56.13:10051
    192.168.56.13:8080

Port descriptions:

| Port | Component | Purpose |
|---|---|---|
| 10051 | Zabbix Server | Server and active agent communication |
| 8080 | Zabbix Web | HTTP Web Frontend |
| 10050 | Zabbix Agent | Passive agent checks |

## 10. Verify Web Frontend

Test the HTTP response:

    curl -I http://192.168.56.13:8080

Expected response:

    HTTP/1.1 200 OK

Open the Web Frontend in a browser:

    http://192.168.56.13:8080

Log in using the configured Zabbix administrator credentials.

The default initial credentials for a fresh Zabbix installation are:

- Username: Admin
- Password: zabbix

Change the default password immediately after the first login.

## 11. Verify Zabbix Server Logs

Check recent server logs:

    docker logs --tail 50 zabbix-server

Follow logs in real time:

    docker logs -f zabbix-server

Press `Ctrl+C` to stop following logs. This does not stop the container.

Check Web Frontend logs:

    docker logs --tail 50 zabbix-web

## 12. Database Connectivity

The Zabbix Server and Web Frontend connect to PostgreSQL using:

| Setting | Value |
|---|---|
| Database Host | 192.168.56.10 |
| Database Port | 5432 |
| Database Name | zabbix |
| Database User | zabbix |

The database is hosted on the separate `zabbix-01` virtual machine.

Verify network connectivity from the Zabbix Server VM:

    nc -zv 192.168.56.10 5432

A successful connection confirms TCP connectivity to PostgreSQL.

Application logs should also be checked to confirm successful database initialization and operation.

Do not delete or recreate the existing PostgreSQL data volume during troubleshooting.

## 13. Common Log Messages

Some Zabbix log messages do not necessarily indicate a critical failure.

### Optional Process Messages

Examples include:

- No report writer processes started.
- No report manager processes started.
- No IPMI poller processes started.

These messages can appear when optional Zabbix process types are not enabled.

Evaluate them based on the features required by the deployment.

### Agent Interface Unavailable

An example message is:

    temporarily disabling Zabbix agent checks

This indicates that the server temporarily could not communicate with the configured agent interface.

Check:

- Agent service status.
- Agent listening port.
- Server and agent network connectivity.
- Agent `Server` configuration.
- Host interface configuration in the Zabbix frontend.

### Unsupported Items

Some monitoring items may temporarily become unsupported because their required data is not yet available.

Check the item error details and allow enough time for the required metrics to be collected.

## 14. Operational Commands

### Start Services

    docker compose -f compose/server/compose.yaml up -d

### Stop Services

    docker compose -f compose/server/compose.yaml stop

### Restart Services

    docker compose -f compose/server/compose.yaml restart

### View Service Status

    docker compose -f compose/server/compose.yaml ps

### View Logs

    docker compose -f compose/server/compose.yaml logs --tail 50

### Update Container Images

Pull the configured images:

    docker compose -f compose/server/compose.yaml pull

Review the changes and plan a controlled deployment before recreating containers.

Do not perform image updates without checking version compatibility and backup requirements.

## 15. Security Considerations

- Never commit `.env` files or database credentials to Git.
- Restrict access to the Web Frontend and Zabbix Server ports using firewall rules.
- Use HTTPS in production.
- Change default administrator credentials.
- Use strong database passwords.
- Keep Docker images and host packages updated.
- Back up PostgreSQL data regularly.
- Avoid exposing monitoring services directly to untrusted networks.

The current lab uses HTTP on port 8080 and is intended for a controlled private network.

## 16. Current Deployment Status

| Component | Status |
|---|---|
| PostgreSQL 18 | Deployed |
| Zabbix Server 8.0.1 | Deployed |
| Zabbix Web Frontend | Deployed |
| Nginx | Included in Web container |
| Database Connectivity | Verified |
| Web Frontend HTTP Response | Verified |
| Agent 2 on zabbix-server | Installed and configured |
| Zabbix Proxy | Planned |
| Agent 2 on zabbix-03 | Planned |
| Docker Swarm | Planned |

## 17. Next Steps

The next stages of the project are:

1. Complete Zabbix Agent monitoring on the server VM.
2. Deploy Zabbix Proxy on `zabbix-02`.
3. Install and configure Zabbix Agent 2 on `zabbix-03`.
4. Add test services and monitoring scenarios.
5. Configure alerting and notification channels.
6. Evaluate high availability options.
7. Migrate the validated Compose deployment to Docker Swarm.
