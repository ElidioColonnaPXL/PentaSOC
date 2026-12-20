<p align="center">
  <img src="./images/PentaSOCv2.png" alt="PentaSOC logo" width="42%" />
</p>

![PentaSOC architecture and data flows](images/pentasoc-diagram.png)

<h1 align="center">PentaSOC</h1>
<p align="center"><strong>Exploit • SIEM • Detection Engineering • Monitoring</strong></p>

<p align="center">
  A homelab where I rebuild new exploits in a controlled environment, study what they leave behind,
  and turn that evidence into tested detection rules.
</p>

## Overview

PentaSOC runs on four Raspberry Pi 5 nodes, a Proxmox host for vulnerable targets and an attack laptop.
Every target sends its logs to Wazuh, so each exercise can be followed from the first request to the final alert.

The diagram shows the complete design. [Status](#status) lists what runs today and what comes next.

---

## Workflow

| Step | What happens | Where |
|------|--------------|-------|
| 1. New exploit | Pick a recent vulnerability and study how it works | Penta-Station |
| 2. Build the target | Clone the template and install the vulnerable version | Pentasploit |
| 3. Connect the SIEM | Enroll the target in Wazuh and confirm its logs arrive | Penta-Wazuh |
| 4. Exploit the target | Run the attack under controlled conditions | Penta-Station |
| 5. Analyse the logs | Build a timeline from the evidence | Penta-Wazuh |
| 6. Write detection rules | Base decoders and rules on what was actually logged | Penta-Wazuh |
| 7. Test the rules | Repeat the attack, then check normal use for false positives | All |
| 8. Report | Document the exploit, the evidence, the rule and its limits | GitHub |

---

## Dashboards

### Grafana: lab health

Node status, resource use, targets, storage health, backups and alerts in one view.
A second, touch-friendly dashboard runs on the display in the rack.

![Grafana overview dashboard](images/dashboard-grafana.png)

### Wazuh: Disney API

The Disney API is my own Spring Boot application and one of the first targets in the lab.
Custom rules turn its access log into alerts for failed logins, forbidden requests and brute force.

![Wazuh dashboard for the Disney API](images/dashboard-wazuh.png)

<sub>Internal addresses are covered in the screenshots.</sub>

---

## Nodes

| Node | Main Purpose | Services |
|------|--------------|----------|
| Penta-Wazuh | SIEM and log analysis | Wazuh manager, indexer and dashboard |
| Penta-Monitor | Monitoring and display | Prometheus, Alertmanager, Grafana, rack touchscreen |
| Penta-Vault | Storage and backups | Nextcloud, Restic repositories, Proxmox backups |
| Penta-Sensor | Network sensor and remote entry | Tailscale |
| Pentasploit | Target host, switched on for tests | Proxmox VE, one container per target |
| Penta-Station | Attack and administration | Testing tools, dashboards |

---

## Hardware

<img src="./images/pentasoc-rack.jpg" alt="PentaSOC rack" width="38%" align="right" />

| Device | Specs | Role |
|--------|-------|------|
| Raspberry Pi 5 | 16 GB RAM, 500 GB SSD | SIEM |
| Raspberry Pi 5 | 8 GB RAM, 256 GB SSD | Network sensor |
| Raspberry Pi 5 | 8 GB RAM, 256 GB SSD | Monitoring and dashboards |
| Raspberry Pi 5 | 4 GB RAM, 2 TB SSD | Storage and backups |
| HP EliteDesk 800 G6 Mini | Core i7, 16 GB RAM, 2 × 256 GB SSD | Proxmox target host |
| Laptop | Ryzen AI 9, 64 GB RAM, 2 × 1 TB SSD | Attack and administration |
| PoE+ switch | 5-port gigabit | Powers and connects the Pis |
| Main switch | 8-port gigabit | Connects the rest of the lab |

Full parts list: [HARDWARE.md](HARDWARE.md)

<br clear="both" />

---

## Status

| Part | Status |
|------|--------|
| Wazuh SIEM with agents on the Pis and the targets | Running |
| Prometheus, Grafana, alert rules and rack touchscreen | Running |
| Daily backups of SOC nodes and targets | Running |
| Proxmox with a template that enrolls new targets in Wazuh | Running |
| Targets: basic web server and Disney API | Running |
| Suricata network detection on Penta-Sensor | Planned |
| Active Directory target environment | Planned |
| Memory and storage upgrade for Pentasploit | Planned |
| First published exploit-to-detection report | Planned |

---

## Design Choices

| Component | Decision |
|-----------|----------|
| SIEM | Wazuh on its own node, so tests cannot slow it down |
| Targets | Proxmox containers from one template: start, snapshot, test and reset per target |
| Monitoring | Separate from the SIEM, so one can report on the other |
| Remote access | Tailscale |
| Kubernetes | Not planned for now |

---

## About This Repository

This repository describes the lab and its results. Configuration, addresses and credentials are kept private.
All testing happens on systems I own.
