🇧🇷 Português | [🇺🇸 English](README.en.md)

# homelab-monitoring

Laboratório de observabilidade estilo NOC/ISP, rodando via Docker Compose, simulando a operação de monitoramento de uma infraestrutura real: host, rede (MikroTik via SNMP) e um segundo pilar de monitoramento (Zabbix) ao lado do Prometheus/Grafana.

Cada etapa do laboratório é documentada com critérios de estabilidade, evidências de execução e runbooks de troubleshooting real — veja `docs/` e `etapas/`.

## Stack

- **Prometheus**: coleta e armazena métricas (host + rede)
- **Grafana**: visualização em dashboards
- **Node Exporter**: expõe métricas do host (CPU, memória, disco) para o Prometheus coletar
- **snmp_exporter**: traduz métricas SNMP de equipamentos de rede (MikroTik) para o Prometheus coletar
- **MikroTik hEX S**: roteador físico monitorado via SNMP (interfaces, tráfego, disponibilidade)
- **Zabbix** (server + web + PostgreSQL): segundo pilar de monitoramento, com descoberta automática (LLD) de itens via SNMP

## Como rodar

    docker compose up -d

Acessos:
- Grafana: http://localhost:3001 (usuário/senha padrão: admin / admin, troque no primeiro login)
- Prometheus: http://localhost:9090
- Zabbix: http://localhost:8081 (usuário padrão Admin, senha trocada no primeiro acesso — ver nota de segurança abaixo)
- snmp_exporter: http://localhost:9116

> **Nota de segurança:** as credenciais no `docker-compose.yml` (Grafana `admin`/`admin`, Postgres do Zabbix `zabbix`/`zabbix`) são valores padrão para ambiente local de laboratório. Nunca reutilize essas credenciais em um ambiente de produção.

## Configurar Grafana para usar o Prometheus

1. Acesse o Grafana em `localhost:3001`
2. Vá em Connections → Data sources → Add data source
3. Selecione Prometheus
4. URL: `http://prometheus:9090` (nome do serviço no Docker Compose, não `localhost`)
5. Clique em Save & Test

## Monitoramento de rede (MikroTik via SNMP)

O MikroTik hEX S é monitorado por dois caminhos independentes, documentados em `docs/runbooks/snmp-troubleshooting-mikrotik.md`:

1. **Prometheus + snmp_exporter**: job `mikrotik-snmp` em `prometheus/prometheus.yml`, usando o módulo `if_mib` (padrão MIB-II) via `snmp_exporter/snmp.yml`
2. **Zabbix**: host "MikroTik HomeLab" com interface SNMP direta, template "Network Generic Device by SNMP", descoberta automática (LLD) de 75+ itens

## Roadmap deste projeto

- [x] Stack básica (Prometheus + Grafana + Node Exporter)
- [x] MikroTik integrado via SNMP (Prometheus + snmp_exporter)
- [x] Zabbix como segundo pilar de monitoramento, com LLD via SNMP
- [x] Alertmanager configurado com alertas reais via e-mail e webhook
- [x] Incidentes controlados documentados (MTTD/MTTR reais)
- [x] Runbooks SRE de resposta a alerta e de mudança planejada
- [x] Mudança planejada real executada e documentada (realocação física)
- [ ] Dashboard customizado no Grafana com métricas de rede (MikroTik)
- [x] CI/CD (GitHub Actions) com validacao e smoke test automatizados
- [ ] Exportar métricas de um dos scripts do Scripts de automação (repositório ainda não publicado) (ex: healthcheck)

## Como parar e limpar

    docker compose down          # para os containers
    docker compose down -v       # para e apaga os volumes (perde dados salvos)

## Evidência de execução

**Data source do Prometheus conectado com sucesso:**

![data source conectado](./docs/datasource-connected.png)

**Dashboard com métricas reais de CPU e memória do ThinkCentre, capturadas pelo Node Exporter:**

![dashboard CPU e memória](./docs/dashboard-cpu-memory.png)

**Integração MikroTik → Prometheus → Grafana, tráfego real da interface ether2:**

![tráfego MikroTik via SNMP no Grafana](./docs/grafana-mikrotik-snmp-trafego.png)


**Ambiente físico do laboratório após a Mudança Planejada 01 (realocação do MikroTik e do ThinkCentre para espaço dedicado, com previsão de mini rack):**

![ambiente físico do laboratório](./docs/assets/ambiente-fisico-laboratorio.jpg)

> *Nota: esta foto reflete o estado físico do ambiente em 2026-09-13. Será atualizada conforme o laboratório evoluir (ex: instalação do mini rack).*

## Documentação adicional

- `docs/inventory.md` — inventário vivo de tudo que está sendo monitorado
- `docs/stability-criteria.md` — critérios de estabilidade (SLI/SLO) por componente, com histórico de validação
- `docs/runbooks/` — troubleshooting real documentado (SNMP/MikroTik, Zabbix)
- `etapas/` — registro de cada etapa do plano de evolução do laboratório
- `CHANGELOG.md` — histórico cronológico de mudanças
- [incidents/](incidents/) — incidentes controlados documentados, com MTTD/MTTR reais

## O que este projeto prova

Montagem e operação de monitoramento estilo NOC/ISP em laboratório: Prometheus, Grafana e Zabbix, com MikroTik monitorado via SNMP e troubleshooting documentado em runbooks.

## Como funciona

A stack sobe via Docker Compose; Prometheus coleta métricas do host e, via snmp_exporter, do MikroTik, o Grafana visualiza e o Zabbix monitora em paralelo (detalhes em "Stack" e "Monitoramento de rede" acima).

## Limitações

Laboratório caseiro (homelab), não ambiente de produção de provedor; credenciais padrão do Compose devem ser trocadas, como indicado na nota de segurança.

## Status

Em evolução, com etapas e evidências documentadas em `docs/` e `etapas/`.

## Autor

Feito por **Luciano Veiga** — Redes, Cloud e Segurança.

*Redes inteligentes. Pessoas conectadas.*
