# PostgreSQL 18 Installation and Configuration

## 1. Overview

This document describes the deployment and configuration of PostgreSQL 18 using Docker Compose on the `zabbix-01` virtual machine.

PostgreSQL is the central database for this Zabbix monitoring environment. It stores application configuration, monitoring data, history, trends, and other Zabbix information.

PostgreSQL runs inside a Docker container and is accessed by the Zabbix Server and Web Frontend over the host-only network.

## 2. Architecture

### Environment

| Component | Configuration |
|---|---|
| Virtual Machine | zabbix-01 |
| Operating System | Rocky Linux 10.2 |
| Host-only IP | 192.168.56.10 |
| Database Engine | PostgreSQL 18 |
| Docker Image | postgres:18 |
| Container Name | zabbix-postgres |
| Database Name | zabbix |
| Database User | zabbix |
| PostgreSQL Port | 5432 |
| Docker Volume | zabbix_postgres_data |
| Deployment Method | Docker Compose |

### Network Architecture

The PostgreSQL container publishes port `5432` on the host-only IP address `192.168.56.10`.

The Zabbix Server and Web Frontend connect to PostgreSQL using:

- Database host: `192.168.56.10`
- Database port: `5432`

The database port is bound to the host-only interface rather than all host interfaces.

## 3. Project Structure

The PostgreSQL deployment files are organized as follows:

```text
zabbix-production-lab/
├── .env
├── .env.example
└── compose/
    └── database/
        └── compose.yaml
```

The `.env` file contains local database credentials and must not be committed to Git.

The `.env.example` file contains placeholder values and is safe to track in the repository.

## 4. Environment Variables

The PostgreSQL container receives its initialization settings from the `.env` file.

### 4.1 Create the Environment File

Run these commands on `zabbix-01`:

```bash
cd ~/zabbix-production-lab
cp .env.example .env
chmod 600 .env
vi .env
```

Configure the following variables:

```dotenv
POSTGRES_DB=zabbix
POSTGRES_USER=zabbix
POSTGRES_PASSWORD=CHANGE_ME
```

Replace `CHANGE_ME` with a strong, unique password.

### 4.2 Environment Variable Explanation

| Variable | Description |
|---|---|
| POSTGRES_DB | Database created during initial container initialization |
| POSTGRES_USER | PostgreSQL database user |
| POSTGRES_PASSWORD | Password assigned to the database user |

**Important:** These initialization variables are applied when PostgreSQL initializes an empty data directory. Changing `.env` later does not automatically change the password or database of an already initialized PostgreSQL instance.

### 4.3 Security

- Use a strong and unique database password.
- Keep `.env` permissions restricted.
- Never commit `.env` to Git.
- Never include real passwords in documentation or screenshots.
- Only `.env.example` with placeholder values should be tracked.

## 5. Docker Compose Configuration

### 5.1 Create the Configuration Directory and File

Run these commands on `zabbix-01`:

```bash
cd ~/zabbix-production-lab
mkdir -p compose/database
vi compose/database/compose.yaml
```

### 5.2 Compose Configuration

Add the following configuration to `compose/database/compose.yaml`:

```yaml
services:
  postgres:
    image: postgres:18
    container_name: zabbix-postgres
    restart: unless-stopped
    env_file:
      - ../../.env
    ports:
      - "192.168.56.10:5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

volumes:
  postgres_data:
    name: zabbix_postgres_data
```

### 5.3 Configuration Explanation

**Image**

`postgres:18` uses the official PostgreSQL Docker image with major version 18.

**Container Name**

`zabbix-postgres` provides a predictable container name for administration and troubleshooting.

**Restart Policy**

`unless-stopped` automatically restarts the container after a Docker daemon restart unless it was explicitly stopped.

**Environment File**

`env_file` loads database credentials and initialization variables from the project-level `.env` file.

**Port Mapping**

`192.168.56.10:5432:5432` publishes PostgreSQL on the VM's host-only network interface.

The format is:

`HOST_IP:HOST_PORT:CONTAINER_PORT`

**Persistent Volume**

`postgres_data` stores PostgreSQL data outside the container's writable layer.

The volume has an explicit name:

`zabbix_postgres_data`

For the PostgreSQL 18 image, the persistent data mount is `/var/lib/postgresql`.

**Health Check**

`pg_isready` checks whether PostgreSQL is accepting connections.

The `$$` syntax prevents Docker Compose from expanding the variables on the host. They are expanded inside the container instead.

## 6. Validate the Compose Configuration

Before deployment, validate the Compose file on `zabbix-01`:

```bash
cd ~/zabbix-production-lab
docker compose -f compose/database/compose.yaml config -q
```

If the command exits successfully without output, the Compose configuration is valid.

This check validates the Compose configuration. It does not start the container.

## 7. Deploy PostgreSQL

Start PostgreSQL in detached mode:

```bash
docker compose -f compose/database/compose.yaml up -d
```

Check the running containers:

```bash
docker ps
```

Check the PostgreSQL container logs:

```bash
docker logs zabbix-postgres
```

Follow the logs in real time:

```bash
docker logs -f zabbix-postgres
```

Press `Ctrl+C` to stop following the logs. This does not stop the container.

## 8. Health Check Verification

Inspect the container health status:

```bash
docker inspect --format='{{.State.Health.Status}}' zabbix-postgres
```

Expected result:

```text
healthy
```

A healthy status indicates that the configured PostgreSQL readiness check is succeeding.

If the container is unhealthy, inspect its logs and review the database configuration before proceeding.

## 9. Database Verification

### 9.1 Connect to PostgreSQL

Open a PostgreSQL interactive shell inside the container:

```bash
docker exec -it zabbix-postgres psql -U zabbix -d zabbix
```

### 9.2 Verify the PostgreSQL Version

Run:

```sql
SELECT version();
```

### 9.3 Verify the Current Database and User

Run:

```sql
SELECT current_database(), current_user;
```

Expected values:

```text
zabbix | zabbix
```

### 9.4 List Databases

```sql
\l
```

### 9.5 List Database Roles

```sql
\du
```

### 9.6 Exit the PostgreSQL Shell

```sql
\q
```

### 9.7 Run a Query Without Opening an Interactive Shell

```bash
docker exec zabbix-postgres psql -U zabbix -d zabbix \
  -c "SELECT current_database(), current_user;"
```

## 10. Network Connectivity Verification

Test TCP connectivity from the `zabbix-server` virtual machine:

```bash
nc -zv 192.168.56.10 5432
```

A successful connection confirms that the PostgreSQL TCP port is reachable from the Zabbix Server VM.

This test verifies network connectivity only. It does not verify database authentication or permissions.

The Zabbix Server and Web Frontend also use the configured database credentials to connect to PostgreSQL.

## 11. Persistent Storage

### 11.1 List Docker Volumes

```bash
docker volume ls
```

### 11.2 Inspect the PostgreSQL Volume

```bash
docker volume inspect zabbix_postgres_data
```

The named volume `zabbix_postgres_data` preserves database files independently of the container lifecycle.

Recreating the container does not normally remove this named volume.

**Warning:** Never remove this volume during routine maintenance. Removing it can permanently delete the database data.

Avoid using:

```bash
docker compose down -v
```

unless deleting the database and its persistent data is explicitly intended.

## 12. Troubleshooting

### 12.1 Container Is Not Running

Check all containers, including stopped containers:

```bash
docker ps -a
```

Inspect PostgreSQL logs:

```bash
docker logs zabbix-postgres
```

Review the error messages before attempting to restart the service.

### 12.2 PostgreSQL Is Not Healthy

Inspect the health status:

```bash
docker inspect --format='{{json .State.Health}}' zabbix-postgres
```

Review the container logs and verify the environment variables.

### 12.3 TCP Connection Fails

Check whether PostgreSQL is listening on the host:

```bash
sudo ss -lntp | grep 5432
```

Check the container status and verify the port mapping in the Compose file.

Also verify network connectivity and firewall rules between the virtual machines.

### 12.4 Database Authentication Fails

Verify the database name, username, and password.

Remember that changing PostgreSQL initialization variables does not automatically update credentials in an already initialized data directory.

Do not delete the persistent volume to troubleshoot authentication problems.

## 13. Security Considerations

- Store database credentials in the local `.env` file.
- Keep `.env` out of Git using `.gitignore`.
- Use a strong and unique database password.
- Bind the PostgreSQL port to the intended host-only interface.
- Restrict access through appropriate firewall rules.
- Do not expose PostgreSQL directly to untrusted networks.
- Back up database data before maintenance or upgrades.
- Never remove the persistent database volume during routine troubleshooting.
- Do not share database credentials in public repositories.

## 14. Maintenance Operations

Run these commands from the project directory on `zabbix-01`.

### 14.1 Check Container Status

```bash
docker ps --filter name=zabbix-postgres
```

### 14.2 View Recent Logs

```bash
docker logs --tail 100 zabbix-postgres
```

### 14.3 Restart PostgreSQL

```bash
docker compose -f compose/database/compose.yaml restart
```

### 14.4 Stop PostgreSQL

```bash
docker compose -f compose/database/compose.yaml stop
```

### 14.5 Start PostgreSQL

```bash
docker compose -f compose/database/compose.yaml start
```

These commands do not intentionally remove the named database volume.

Always plan and verify a database backup before performing upgrades, migrations, or destructive operations.

## 15. Deployment Status

PostgreSQL 18 has been deployed successfully on `zabbix-01` using Docker Compose.

The following deployment checks were completed:

- Docker Compose configuration validation
- PostgreSQL container startup
- Container health check
- Database and user verification
- TCP connectivity test from `zabbix-server`
- Database initialization and connection by the Zabbix application

The PostgreSQL deployment provides the database foundation for the Zabbix monitoring environment.
