🇧🇷 [Português](README.md) | 🇺🇸 English

# homelab-monitoring

An ISP/NOC-style observability lab running on Docker Compose, simulating how a real infrastructure is monitored: the host, the network (MikroTik over SNMP), and a second monitoring pillar (Zabbix) alongside Prometheus/Grafana.

Every stage of the lab is documented with stability criteria, execution evidence, and real troubleshooting runbooks — see `docs/` and `etapas/`.

## Stack

- **Prometheus**: collects and stores metrics (host + network)
- **Grafana**: dashboard visualization
- **Node Exporter**: exposes host metrics (CPU, memory, disk) for Prometheus to scrape
- **snmp_exporter**: translates SNMP metrics from network devices (MikroTik) for Prometheus
- **MikroTik hEX S**: physical router monitored over SNMP (interfaces, traffic, availability)
- **Zabbix** (server + web + PostgreSQL): second monitoring pillar, with automatic item discovery (LLD) over SNMP

## How to run

```
docker compose up -d
```

Access:

- Grafana: http://localhost:3001 (default user/password: admin / admin, change it on first login)
- Prometheus: http://localhost:9090
- Zabbix: http://localhost:8081 (default user: Admin, password changed on first access — see the security note below)
- snmp_exporter: http://localhost:9116

> **Security note:** the credentials in `docker-compose.yml` (Grafana `admin`/`admin`, Zabbix PostgreSQL `zabbix`/`zabbix`) are default values for a local lab environment. Never reuse them in production.

## Wiring Grafana to Prometheus

1. Open Grafana at `localhost:3001`
2. Go to Connections → Data sources → Add data source
3. Select Prometheus
4. URL: `http://prometheus:9090` (the Docker Compose service name, not `localhost`)
5. Click Save & Test

## Network monitoring (MikroTik over SNMP)

The MikroTik hEX S is monitored through two independent paths, documented in `docs/runbooks/snmp-troubleshooting-mikrotik.md`:

1. **Prometheus + snmp_exporter**: the `mikrotik-snmp` job in `prometheus/prometheus.yml`, using the `if_mib` module (standard MIB-II) via `snmp_exporter/snmp.yml`
2. **Zabbix**: the "MikroTik HomeLab" host with a direct SNMP interface, the "Network Generic Device by SNMP" template, and automatic discovery (LLD) of 75+ items

## Project roadmap

- Basic stack (Prometheus + Grafana + Node Exporter)
- MikroTik integrated over SNMP (Prometheus + snmp_exporter)
- Zabbix as a second monitoring pillar, with LLD over SNMP
- Alertmanager configured with real alerts via email and webhook
- Documented controlled incidents (real MTTD/MTTR)
- SRE runbooks for alert response and planned changes
- A real planned change executed and documented (physical relocation)
- Custom Grafana dashboard with network metrics (MikroTik)
- CI/CD (GitHub Actions) with automated validation and smoke tests
- Export metrics from one of the `devops-automation-scripts` scripts (e.g. healthcheck)

## How to stop and clean up

```
docker compose down          # stops the containers
docker compose down -v       # stops and deletes the volumes (saved data is lost)
```

## Execution evidence

Screenshots of the connected Prometheus data source, real CPU/memory dashboards from the ThinkCentre host, MikroTik interface traffic in Grafana, and the physical lab setup are in the [Portuguese README](README.md#evidência-de-execução).

## Further documentation

- `docs/inventory.md` — living inventory of everything being monitored
- `docs/stability-criteria.md` — stability criteria (SLI/SLO) per component, with validation history
- `docs/runbooks/` — documented real troubleshooting (SNMP/MikroTik, Zabbix)
- `etapas/` — record of each stage of the lab's evolution plan
- `CHANGELOG.md` — chronological history of changes
- `incidents/` — documented controlled incidents, with real MTTD/MTTR
