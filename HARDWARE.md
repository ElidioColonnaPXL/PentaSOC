<h1 align="center">PentaSOC Hardware</h1>
<p align="center"><strong>Raspberry Pi cluster • Proxmox target host • Wired gigabit network</strong></p>

## Nodes

| Device | Specs | Role |
|--------|-------|--------------|
| Raspberry Pi 5 | 16 GB RAM, 500 GB NVMe SSD | **Penta-Wazuh**: core security node / SIEM |
| Raspberry Pi 5 | 8 GB RAM, 256 GB NVMe SSD | **Penta-Sensor**: network sensor and remote entry |
| Raspberry Pi 5 | 8 GB RAM, 256 GB NVMe SSD | **Penta-Monitor**: monitoring and dashboard node |
| Raspberry Pi 5 | 4 GB RAM, 2 TB NVMe SSD | **Penta-Vault**: NAS / storage node |
| HP EliteDesk 800 G6 Mini | Intel Core i7-10700, 16 GB RAM, 2 × 256 GB NVMe SSD | **Pentasploit**: Proxmox host for the targets |
| PCSpecialist Lafite Pro 16 | AMD Ryzen AI 9 HX 370, 64 GB RAM, 2 × 1 TB NVMe SSD | **Penta-Station**: attack and administration laptop |

---

## Network

| Device | Specs | Role |
|--------|-------|--------------|
| PoE+ Switch | NETGEAR GS305P, 5-port gigabit | Powers and connects the Raspberry Pi nodes |
| 8-Port Switch | TP-Link TL-SG608E, 8-port gigabit, Easy Smart | Main network switch |
| Patch panel | 12 ports | Cable management in the rack |

---

## Rack

| Device | Specs | Role |
|--------|-------|--------------|
| Touchscreen | GeeekPi 7.84-inch, 1280 × 400 | Live Grafana dashboard, driven by Penta-Monitor |
| PoE+ HAT | Waveshare, with temperature-controlled fan | Power and cooling for each Raspberry Pi 5 |

---

## Storage Models

| Node | SSD |
|------|-----|
| Penta-Wazuh | Patriot P400L 500 GB |
| Penta-Sensor | Patriot P300 256 GB |
| Penta-Monitor | Patriot P320 256 GB |
| Penta-Vault | Crucial P3 Plus 2 TB |
| Pentasploit | Micron 2300 256 GB (Proxmox), Lenovo 256 GB (targets) |
| Penta-Station | 2 × Corsair MP600 Elite 1 TB |
