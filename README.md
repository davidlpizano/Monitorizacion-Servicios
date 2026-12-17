# Monitorización de Servicios — DevOps RC, S.A.

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Apache2](https://img.shields.io/badge/Apache2-D22128?style=for-the-badge&logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

Repositorio de documentación, configuraciones y dashboards de la **Práctica final: Prometheus y Grafana** (Unidad 3 — *Monitorización de sistemas*, RA 3a, 3b, 3c, 3d, 3e).

---

## Índice

1. [Introducción](#1--introducción)
2. [Monitorización del servidor de Sevilla](#2--monitorización-del-servidor-de-sevilla)
3. [Monitorización del servidor web de Hanói](#3--monitorización-del-servidor-web-de-hanói)
4. [Monitorización del servidor MariaDB de Londres](#4--monitorización-del-servidor-mariadb-de-londres)
5. [Monitorización del firewall pfSense/OPNsense de Roma](#5--monitorización-del-firewall-pfsenseopnsense-de-roma)
6. [Configuración de alertas (Telegram)](#6--configuración-de-alertas-telegram)

---

## 1.- Introducción

### Empresa y escenario

**DevOps RC, S.A.** es una empresa especializada en la monitorización de sistemas informáticos con sede en **Coria del Río (Sevilla)**. Desde el servidor central de la oficina —equipado con **Prometheus** y **Grafana**— se centraliza la supervisión de los cuatro nodos de la infraestructura (el propio servidor central y tres servicios remotos desplegados como contenedores en **Proxmox**) junto con un sistema de alertas automáticas en **Telegram**.

### Equipo y reparto de responsabilidades

| Integrante | Rol en el proyecto |
| :--- | :--- |
| **David López Pizano** (`@davidlpizano`) | Gestión del repositorio en GitHub, estructura del proyecto y documentación técnica |
| *(Compañero 2 — pendiente de nombre)* | Instalación y configuración del servidor central **Sevilla** (Prometheus, Grafana, Node Exporter, dashboards y alertas) |
| *(Compañero 3 — pendiente de nombre)* | Despliegue y administración de los contenedores en **Proxmox** (**Hanói**, **Londres** y **Roma**) |

### Arquitectura e infraestructura

| Nodo | Ubicación | Plataforma | Dirección IP | Servicio principal | Exporters y puertos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sevilla** | España (Sede central) | Equipo local | *(IP local)* | Prometheus (`:9090`) + Grafana (`:3000`) | `node_exporter` (`:9100`) |
| **`hanoi`** | Hanói (Vietnam) | Contenedor Proxmox | `172.26.2.64` | Servidor web **Apache2** (`mod_status`) | `node_exporter` (`:9100`), `prometheus-apache-exporter` (`:9117`) |
| **`londres`** | Londres (Reino Unido) | Contenedor Proxmox | `172.26.2.114` | Base de datos **MariaDB** | `node_exporter` (`:9100`), `prometheus-mysqld-exporter` (`:9104`) |
| **`roma`** | Roma (Italia) | Contenedor Proxmox | `172.26.2.214` | Firewall **OPNsense** | `os-node-exporter` (`:9100`) o `snmp_exporter` (`:9116`) |

```mermaid
flowchart LR
    subgraph PROXMOX["Infraestructura Proxmox"]
        direction TB
        H["hanoi — Apache2<br/>172.26.2.64<br/>:9100 · :9117"]
        L["londres — MariaDB<br/>172.26.2.114<br/>:9100 · :9104"]
        R["roma — OPNsense<br/>172.26.2.214<br/>:9100 / :9116"]
    end

    subgraph SEVILLA["Sevilla — Servidor Central"]
        direction TB
        NE["node_exporter<br/>:9100"]
        PROM["Prometheus<br/>:9090"]
        GRAF["Grafana<br/>:3000<br/>5 Dashboards"]
        NE --> PROM
        PROM --> GRAF
    end

    H -- "scrape HTTP" --> PROM
    L -- "scrape HTTP" --> PROM
    R -- "scrape HTTP / SNMP" --> PROM
    GRAF -- "Alerting (Contact Point)" --> TG["Telegram Bot<br/>Alertas y recuperación"]
```

### Dashboards en Grafana

El proyecto contempla **cinco dashboards** organizados de forma modular (exportados en [`dashboards/`](dashboards/README.md)):

| # | Dashboard | Alcance |
| :-: | :--- | :--- |
| **1** | **Sevilla (Local)** | CPU, RAM, almacenamiento y tráfico de red del servidor central |
| **2** | **Hanói — Web Apache2** | Disponibilidad, tráfico web, peticiones/s, respuestas HTTP, latencia y recursos del contenedor |
| **3** | **Londres — MariaDB** | Disponibilidad, conexiones activas/abortadas, consultas/s, *uptime* y recursos del contenedor |
| **4** | **Roma — OPNsense** | Disponibilidad, CPU, RAM, tráfico de interfaces y estados activos del firewall |
| **5** | **Resumen Global de Servicios** | Estado `UP/DOWN` (`up`) de los 4 nodos y todos los exporters + métricas clave en una sola pantalla |

### Estructura del repositorio

```text
Monitorizacion-Servicios/
├── config/
│   ├── prometheus/
│   │   └── prometheus.example.yml   # Plantilla de scrape_configs con las IPs reales
│   └── exporters/                   # Configuraciones de exporters (Apache, MariaDB, OPNsense)
├── dashboards/
│   └── README.md                    # Convención y exportación JSON de los 5 dashboards
├── docs/                            # Documentación técnica complementaria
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

## 2.- Monitorización del servidor de Sevilla

### Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | Sevilla (Servidor central local) |
| **Servicios** | Prometheus (`:9090`), Grafana (`:3000`) |
| **Exporter** | `node_exporter` (`:9100`) |
| **Dashboard** | Dashboard 1 — Sevilla (Local) |

### Métricas monitorizadas

- Disponibilidad del servidor (`up`).
- Porcentaje de utilización de CPU.
- Memoria RAM utilizada y disponible.
- Porcentaje de ocupación de disco.
- Tráfico de red entrante y saliente.

### Configuración aplicada

- Plantilla de referencia de Prometheus: [`config/prometheus/prometheus.example.yml`](config/prometheus/prometheus.example.yml).
- *(Pendiente de añadir la configuración definitiva `prometheus.yml` y la captura de targets `UP`).*

### Prueba de carga (`stress-ng`)

1. **Estado inicial:** *(pendiente de captura en `img/sevilla/`)*.
2. **Pico durante la prueba:** *(pendiente de captura y comando ejecutado)*.
3. **Recuperación posterior:** *(pendiente de captura y análisis)*.

---

## 3.- Monitorización del servidor web de Hanói

### Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | `hanoi` (Contenedor Proxmox) |
| **Dirección IP** | `172.26.2.64` |
| **Servicio** | Apache2 (con `mod_status` habilitado) |
| **Exporters** | `node_exporter` (`:9100`), `prometheus-apache-exporter` (`:9117`) |
| **Dashboard** | Dashboard 2 — Hanói (Web Apache2) |

### Métricas monitorizadas

- Disponibilidad del servicio web (`up` / estado de Apache2).
- Código de respuesta HTTP.
- Tiempo de respuesta.
- Número de peticiones por segundo.
- Número o porcentaje de peticiones erróneas.
- Recursos base del contenedor (CPU, RAM, disco y red).

### Configuración aplicada

- *(Pendiente de documentar la activación de `mod_status`, `prometheus-apache-exporter` y el target en Prometheus).*

### Prueba de estrés web

1. **Estado inicial:** *(pendiente de captura en `img/hanoi/`)*.
2. **Generación de carga HTTP:** *(pendiente de herramienta/comando y captura del pico en Grafana)*.
3. **Recuperación:** *(pendiente de captura y conclusiones)*.

---

## 4.- Monitorización del servidor MariaDB de Londres

### Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | `londres` (Contenedor Proxmox) |
| **Dirección IP** | `172.26.2.114` |
| **Servicio** | MariaDB |
| **Exporters** | `node_exporter` (`:9100`), `prometheus-mysqld-exporter` (`:9104`, usuario `exporter`) |
| **Dashboard** | Dashboard 3 — Londres (MariaDB) |

### Métricas monitorizadas

- Disponibilidad del servicio (`up` / `mysql_up`).
- Número de conexiones activas.
- Consultas por segundo.
- Conexiones fallidas o abortadas.
- Tiempo de funcionamiento (*uptime*) del servicio.
- Recursos base del contenedor (CPU, RAM, disco y red).

### Configuración aplicada

- *(Pendiente de documentar la creación del usuario `exporter` en MariaDB, `prometheus-mysqld-exporter` y el target en Prometheus).*

### Prueba de carga concurrente

1. **Estado inicial:** *(pendiente de captura en `img/londres/`)*.
2. **Consultas y conexiones simultáneas:** *(pendiente de comando y captura del pico en Grafana)*.
3. **Recuperación:** *(pendiente de captura y conclusiones)*.

---

## 5.- Monitorización del firewall pfSense/OPNsense de Roma

### Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | `roma` (Contenedor Proxmox) |
| **Dirección IP** | `172.26.2.214` |
| **Servicio** | OPNsense |
| **Exporter** | Plugin `os-node-exporter` (`:9100`, en *Services → Prometheus Exporter*) o `snmp_exporter` (`:9116`) |
| **Dashboard** | Dashboard 4 — Roma (OPNsense) |

### Métricas monitorizadas

- Disponibilidad del firewall (`up`).
- Utilización de CPU y memoria RAM.
- Tráfico entrante y saliente de las interfaces de red.
- Número de estados activos del firewall.

### Configuración aplicada

- *(Pendiente de confirmar método utilizado —`os-node-exporter` o SNMP— y documentar la configuración).*

### Prueba de tráfico (`iperf3`)

1. **Estado inicial:** *(pendiente de captura en `img/roma/`)*.
2. **Generación de tráfico entre redes:** *(pendiente de comando `iperf3` y captura en Grafana)*.
3. **Recuperación:** *(pendiente de captura y conclusiones)*.

---

## 6.- Configuración de alertas (Telegram)

### Arquitectura de alertas

- **Canal:** Bot de **Telegram** configurado como *Contact Point* en Grafana (sin almacenar tokens ni *Chat IDs* en el repositorio).
- **Reglas previstas:**
  1. Caída de nodo o servicio (`up == 0`).
  2. Umbral alto de recursos (CPU / RAM / Disco).
- **Requisitos cubiertos en cada aviso:**
  - Identificación del sistema afectado, incidencia y estado (`FIRING` / `RESOLVED`).
  - Notificación automática de recuperación cuando el servicio vuelve a la normalidad.

### Evidencias y pruebas controladas

- **Configuración del *Contact Point* y reglas en Grafana:** *(pendiente de capturas en `img/alertas/`)*.
- **Alerta 1 — Disparo y recuperación:** *(pendiente de capturas en Telegram y Grafana)*.
- **Alerta 2 — Disparo y recuperación:** *(pendiente de capturas en Telegram y Grafana)*.

---

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
