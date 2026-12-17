# 1.- Introducción

> [← Volver al inicio](../README.md) · [Siguiente: 2.- Servidor de Sevilla →](02-sevilla.md)

---

## Empresa y escenario

**DevOps RC, S.A.** es una empresa especializada en la monitorización de sistemas informáticos con sede en **Coria del Río (Sevilla)**. Desde el servidor central de la oficina —equipado con **Prometheus** y **Grafana**— se centraliza la supervisión de los cuatro sistemas de la infraestructura (el propio servidor central y tres servicios remotos desplegados como contenedores en **Proxmox**) junto con un sistema de alertas automáticas en **Telegram**.

---

## Integrantes y reparto de responsabilidades

| Integrante | Rol en el proyecto |
| :--- | :--- |
| **David López Pizano** (`@davidlpizano`) | Gestión del repositorio en GitHub, estructura del proyecto y documentación técnica |
| *(Compañero 2 — pendiente de nombre)* | Instalación y configuración del servidor central **Sevilla** (Prometheus, Grafana, Node Exporter, dashboards y alertas) |
| *(Compañero 3 — pendiente de nombre)* | Despliegue y administración de los contenedores en **Proxmox** (**Hanói**, **Londres** y **Roma**) |

---

## Esquema de infraestructura

| Nodo | Ubicación | Plataforma | Dirección IP | Servicio principal | Exporters y puertos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sevilla** | España (Sede central) | Equipo local | *(IP local)* | Prometheus (`:9090`) + Grafana (`:3000`) | `node_exporter` (`:9100`) |
| **`hanoi`** | Hanói (Vietnam) | Contenedor Proxmox (Debian 13) | `172.26.2.64` | Servidor web **Apache2** (`mod_status`) | `node_exporter` (`:9100`), `prometheus-apache-exporter` (`:9117`) |
| **`londres`** | Londres (Reino Unido) | Contenedor Proxmox (Debian 13) | `172.26.2.114` | Base de datos **MariaDB** | `node_exporter` (`:9100`), `prometheus-mysqld-exporter` (`:9104`) |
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

---

## Dashboards en Grafana

El proyecto contempla **cinco dashboards** organizados de forma modular (exportados en [`../dashboards/`](../dashboards/README.md)):

| # | Dashboard | Alcance |
| :-: | :--- | :--- |
| **1** | **Sevilla (Local)** | CPU, RAM, almacenamiento y tráfico de red del servidor central |
| **2** | **Hanói — Web Apache2** | Disponibilidad, tráfico web, peticiones/s, respuestas HTTP, latencia y recursos del contenedor |
| **3** | **Londres — MariaDB** | Disponibilidad, conexiones activas/abortadas, consultas/s, *uptime* y recursos del contenedor |
| **4** | **Roma — OPNsense** | Disponibilidad, CPU, RAM, tráfico de interfaces y estados activos del firewall |
| **5** | **Resumen Global de Servicios** | Estado `UP/DOWN` (`up`) de los 4 nodos y todos los exporters + métricas clave en una sola pantalla |

---

> [← Volver al inicio](../README.md) · [Siguiente: 2.- Servidor de Sevilla →](02-sevilla.md)
