# Monitorización de Servicios — DevOps RC, S.A.

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Apache2](https://img.shields.io/badge/Apache2-D22128?style=for-the-badge&logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

Repositorio oficial de documentación, configuraciones y dashboards de la **Práctica final: Prometheus y Grafana** (Unidad 3 — *Monitorización de sistemas*, RA 3a, 3b, 3c, 3d, 3e) para **DevOps RC, S.A.** (Coria del Río, Sevilla).

---

## Índice de documentación

Cada apartado del proyecto está organizado en su propio documento dentro de [`docs/`](docs/):

| Apartado | Documento | Contenido principal |
| :-: | :--- | :--- |
| **1** | [**1.- Introducción**](docs/01-introduccion.md) | Empresa, integrantes, reparto de roles, arquitectura general y dashboards |
| **2** | [**2.- Monitorización del servidor de Sevilla**](docs/02-sevilla.md) | Servidor central (Prometheus, Grafana, Node Exporter) y prueba `stress-ng` |
| **3** | [**3.- Monitorización del servidor web de Hanói**](docs/03-hanoi.md) | Contenedor `hanoi` (`172.26.2.64`), Apache2, exporters y prueba de estrés web |
| **4** | [**4.- Monitorización del servidor MariaDB de Londres**](docs/04-londres.md) | Contenedor `londres` (`172.26.2.114`), MariaDB, exporters y carga concurrente |
| **5** | [**5.- Monitorización del firewall pfSense/OPNsense de Roma**](docs/05-roma.md) | Contenedor `roma` (`172.26.2.214`), OPNsense, métricas y prueba `iperf3` |
| **6** | [**6.- Configuración de alertas (Telegram)**](docs/06-alertas-telegram.md) | Contact Point de Telegram en Grafana, reglas de alerta, pruebas y recuperación |

---

## Arquitectura de infraestructura

![Arquitectura de monitorización — DevOps RC, S.A.](img/arquitectura-infraestructura.jpg)

---

## Estructura del repositorio

```text
Monitorizacion-Servicios/
├── docs/
│   ├── 01-introduccion.md           # Empresa, equipo, arquitectura y 5 dashboards
│   ├── 02-sevilla.md                # Monitorización servidor central (Sevilla)
│   ├── 03-hanoi.md                  # Monitorización Apache2 (172.26.2.64)
│   ├── 04-londres.md                # Monitorización MariaDB (172.26.2.114)
│   ├── 05-roma.md                   # Monitorización OPNsense (172.26.2.214)
│   └── 06-alertas-telegram.md       # Configuración y pruebas de alertas en Telegram
├── config/
│   ├── prometheus/
│   │   └── prometheus.example.yml   # Plantilla de scrape_configs con las IPs reales
│   └── exporters/                   # Configuraciones de exporters
├── dashboards/
│   └── README.md                    # Exportación JSON de los 5 dashboards de Grafana
├── img/                             # Capturas de pantalla organizadas por apartado
│   ├── sevilla/
│   ├── hanoi/
│   ├── londres/
│   ├── roma/
│   ├── global/
│   └── alertas/
├── .gitignore
├── LICENSE
└── README.md
```

---

## Equipo

| Integrante | GitHub | Responsabilidad |
| :--- | :--- | :--- |
| **David López Pizano** | [`@davidlpizano`](https://github.com/davidlpizano) | Gestión de GitHub y documentación |
| **Jose Vizuete González** | [`@eljoviz`](https://github.com/eljoviz) | Servidor central **Sevilla** (Prometheus, Grafana y alertas) |
| **Álvaro** | [`@alvaroasir-24`](https://github.com/alvaroasir-24) | Contenedores en **Proxmox** (Hanói, Londres y Roma) |

---

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
