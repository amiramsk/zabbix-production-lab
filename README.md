# Zabbix Production-Like Monitoring Lab

A production-like monitoring infrastructure built with Zabbix, PostgreSQL, Docker Compose, and Rocky Linux.

This project is a practical DevOps lab focused on infrastructure monitoring, deployment, troubleshooting, and automation.

## Architecture

The lab consists of four Rocky Linux virtual machines.

| VM | IP Address | Role |
|---|---|---|
| zabbix-01 | 192.168.56.10 | PostgreSQL Database |
| zabbix-02 | 192.168.56.11 | Zabbix Proxy |
| zabbix-03 | 192.168.56.12 | Zabbix Agent and Test Services |
| zabbix-server | 192.168.56.13 | Zabbix Server and Web Frontend |

## Technology Stack

- Rocky Linux 10.2
- Docker Engine
- Docker Compose
- PostgreSQL 18
- Zabbix 8.0
- Zabbix Agent 2
- Nginx
- Git and GitHub

## Deployment Status

| Component | Status |
|---|---|
| PostgreSQL 18 | Deployed |
| Zabbix Server | Deployed |
| Zabbix Web Frontend | Deployed |
| Zabbix Agent 2 on zabbix-server | Deployed and monitored |
| Zabbix Proxy | Planned |
| Agent and test services on zabbix-03 | Planned |
| Docker Swarm migration | Planned |

## Repository Structure

```text
.
├── compose/
│   ├── database/
│   │   └── compose.yaml
│   └── server/
│       └── compose.yaml
├── docs/
│   ├── installation/
│   └── operations/
├── .env.example
├── .gitignore
└── README.md
```

## Getting Started

1. Clone the repository.
2. Create a local `.env` file based on `.env.example`.
3. Set the required database credentials in `.env`.
4. Deploy the database using Docker Compose.
5. Deploy the Zabbix Server and Web Frontend.

Deployment instructions will be documented in the `docs/` directory.

## Security

- Environment files containing credentials are excluded from Git.
- Never commit passwords, private keys, certificates, or other secrets.
- `.env.example` contains placeholder values only.

## Project Roadmap

- [x] Deploy PostgreSQL using Docker Compose.
- [x] Deploy Zabbix Server and Web Frontend.
- [x] Install and configure Zabbix Agent 2 on the server VM.
- [x] Verify agent connectivity and host metrics.
- [ ] Deploy Zabbix Proxy.
- [ ] Configure monitoring on the test-services VM.
- [ ] Configure email and SMS notifications.
- [ ] Implement and validate monitoring scenarios.
- [ ] Migrate the deployment to Docker Swarm.
- [ ] Explore high availability (HA).

## Author

Amir Sehat

GitHub: [amiramsk](https://github.com/amiramsk)
