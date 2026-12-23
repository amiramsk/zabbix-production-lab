# Zabbix Agent 2 Installation and Configuration

## 1. Overview

This document describes the installation and configuration of Zabbix Agent 2 on the `zabbix-server` Rocky Linux VM.

The Zabbix Server and Web Frontend run inside Docker containers, while Zabbix Agent 2 runs directly on the Rocky Linux host.

### Environment

| Component | Value |
|---|---|
| Operating System | Rocky Linux 10.2 |
| Zabbix Version | 8.0.1 |
| Agent | Zabbix Agent 2 |
| Host IP | 192.168.56.13 |
| Agent Port | 10050 |
| Server Port | 10051 |
| Docker Server IP | 172.18.0.2 |
| Docker Gateway | 172.18.0.1 |

## 2. Add the Official Zabbix Repository

Install the official Zabbix 8.0 repository package:

```bash
sudo rpm -Uvh https://repo.zabbix.com/zabbix/8.0/release/rhel/10/noarch/zabbix-release-latest.el10.noarch.rpm
```

Clean the DNF metadata:

```bash
sudo dnf clean all
```

Verify the enabled Zabbix repositories:

```bash
dnf repolist --enabled | grep -i zabbix
```

## 3. Check and Install Zabbix Agent 2

The PostgreSQL PGDG repositories caused a GPG signature issue during package discovery. Therefore, PGDG repositories were disabled for these package operations.

Check package availability:

```bash
dnf --disablerepo='pgdg*' list --available zabbix-agent2
```

Install Zabbix Agent 2:

```bash
sudo dnf --disablerepo='pgdg*' install zabbix-agent2
```

Verify the installed package:

```bash
rpm -qa | grep -i zabbix
```

## 4. Configure Zabbix Agent 2

The main configuration file is:

```text
/etc/zabbix/zabbix_agent2.conf
```

Create a backup before modifying it:

```bash
sudo cp -a /etc/zabbix/zabbix_agent2.conf \
/etc/zabbix/zabbix_agent2.conf.backup
```

Configure the following parameters:

```ini
Server=172.18.0.2
ServerActive=192.168.56.13:10051
Hostname=Zabbix server
```

Parameter descriptions:

| Parameter | Purpose |
|---|---|
| Server | Permitted source address for passive checks |
| ServerActive | Zabbix Server address for active checks |
| Hostname | Must match the Host name configured in Zabbix Frontend |

Apply the configuration:

```bash
sudo sed -i \
  -e 's/^Server=.*/Server=172.18.0.2/' \
  -e 's/^ServerActive=.*/ServerActive=192.168.56.13:10051/' \
  -e 's/^Hostname=.*/Hostname=Zabbix server/' \
  /etc/zabbix/zabbix_agent2.conf
```

Verify the parameters:

```bash
grep -nE '^(Server|ServerActive|Hostname)=' \
/etc/zabbix/zabbix_agent2.conf
```

## 5. Enable and Start the Agent

Enable the service at boot and start it immediately:

```bash
sudo systemctl enable --now zabbix-agent2
```

Check the service status:

```bash
sudo systemctl status zabbix-agent2 --no-pager
```

Check whether port 10050 is listening:

```bash
sudo ss -lntp | grep 10050
```

Expected result: Zabbix Agent 2 listens on TCP port 10050.

## 6. Test Connectivity from the Zabbix Server Container

The Zabbix Server container must be able to reach the Agent running on the host.

Check the Docker network address:

```bash
sudo docker inspect -f \
'{{range .NetworkSettings.Networks}}Network: {{.NetworkID}} IP: {{.IPAddress}} Gateway: {{.Gateway}}{{end}}' \
zabbix-server
```

Test the Agent using `zabbix_get`:

```bash
sudo docker exec zabbix-server zabbix_get \
  -s 172.18.0.1 \
  -p 10050 \
  -k agent.ping
```

Expected output:

```text
1
```

A result of `1` confirms that the Agent responds to the request.

## 7. Configure the Host in Zabbix Frontend

Navigate to:

**Data collection → Hosts → Zabbix server**

Configure the Agent interface:

| Parameter | Value |
|---|---|
| Type | Agent |
| IP address | 172.18.0.1 |
| Connect to | IP |
| Port | 10050 |

The Docker gateway address is used because the Zabbix Server runs inside a container and the Agent runs on the host.

## 8. Link the Linux Monitoring Template

Navigate to the Host's Templates tab and link:

```text
Linux by Zabbix agent
```

This template provides operating system monitoring items.

## 9. Verify Monitoring Data

Navigate to:

**Monitoring → Latest data**

Select the `Zabbix server` Host and check the received metrics.

Examples include:

- CPU utilization
- Memory utilization
- Free disk space
- System uptime
- Network interface metrics

The ZBX availability indicator should become green when communication is successful.

## 10. Important Notes

- Zabbix Agent 2 runs directly on the Rocky Linux host, not inside Docker.
- The Docker gateway and container IP addresses can change when Docker networks are recreated.
- The current `Server=172.18.0.2` setting depends on the current Zabbix Server container IP.
- A stable Docker network configuration should be considered before production deployment.
- Never commit credentials or private configuration files to Git.
