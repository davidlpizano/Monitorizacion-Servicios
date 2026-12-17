# Monitorización de servicios

Repositorio de documentación y configuración de la **Práctica final: Prometheus y Grafana** (Unidad 3 — *Monitorización de sistemas*, RA 3a, 3b, 3c, 3d, 3e).

## Índice

1. [Introducción](#1--introducción)
2. [Monitorización del servidor de Sevilla](#2--monitorización-del-servidor-de-sevilla)
3. [Monitorización del servidor web de Hanói](#3--monitorización-del-servidor-web-de-hanói)
4. [Monitorización del servidor MariaDB de Londres](#4--monitorización-del-servidor-mariadb-de-londres)
5. [Monitorización del firewall pfSense/OPNsense de Roma](#5--monitorización-del-firewall-pfsenseopnsense-de-roma)
6. [Configuración de alertas (Telegram, Discord u otro)](#6--configuración-de-alertas-telegram-discord-u-otro)

---

## 1.- Introducción

### Empresa

**DevOps RC, S.A.** es una empresa dedicada a la monitorización de sistemas informáticos, con sede en **Coria del Río (Sevilla)**. Desde el servidor central de la oficina, equipado con **Prometheus** y **Grafana**, se centraliza la supervisión de los cuatro sistemas de la infraestructura y la gestión de alertas ante incidencias.

### Integrantes

- David López Pizano (`@davidlpizano`)
- *(Integrante 2)*
- *(Integrante 3)*

### Esquema de infraestructura

| Ubicación | Sistema o servicio | Dirección IP | Rol |
| :--- | :--- | :--- | :--- |
| **Sevilla** | Prometheus y Grafana | *(IP del servidor central)* | Servidor central de monitorización, visualización y alertas |
| **Hanói** (Vietnam) | Servidor web | `172.26.2.50+x` | Servicio web remoto |
| **Londres** (Reino Unido) | MariaDB | `172.26.2.100+x` | Servidor de bases de datos |
| **Roma** (Italia) | pfSense / OPNsense | `172.26.2.200+x` | Firewall perimetral |

> **Nota:** `x` representa los dos últimos números identificativos del equipo asignado.

```mermaid
flowchart LR
    H["Hanói<br/>Servidor web<br/>172.26.2.50+x"] --> S["Sevilla<br/>Prometheus + Grafana<br/>Servidor central"]
    L["Londres<br/>MariaDB<br/>172.26.2.100+x"] --> S
    R["Roma<br/>pfSense / OPNsense<br/>172.26.2.200+x"] --> S
    S --> A["Alertas<br/>Telegram / Discord"]
```

### Dashboards en Grafana

El proyecto contempla **cinco dashboards**:

- Vista general de los cuatro sistemas (estado global de un vistazo).
- Servidor central de **Sevilla**.
- Servidor web de **Hanói**.
- Servidor MariaDB de **Londres**.
- Firewall pfSense / OPNsense de **Roma**.

---

## 2.- Monitorización del servidor de Sevilla

- **Objetivo:** Configurar la monitorización del servidor central (Prometheus y Grafana) y crear su dashboard en Grafana.
- **Métricas mínimas:**
  - Disponibilidad del servidor.
  - Porcentaje de utilización de CPU.
  - Memoria RAM utilizada y disponible.
  - Porcentaje de ocupación de disco.
  - Tráfico de red entrante y saliente.
- **Prueba de carga:** Ejecución controlada de carga de CPU y RAM (por ejemplo, con `stress-ng`) mostrando el estado inicial, el pico durante la prueba y la recuperación posterior.

*(Pendiente de documentar configuración, capturas y resultados).*

---

## 3.- Monitorización del servidor web de Hanói

- **Objetivo:** Monitorizar el servidor web remoto (`172.26.2.50+x`) y crear su dashboard en Grafana.
- **Métricas mínimas:**
  - Disponibilidad del servicio web.
  - Código de respuesta HTTP.
  - Tiempo de respuesta.
  - Número de peticiones por segundo.
  - Número o porcentaje de peticiones erróneas.
- **Prueba de estrés:** Generación controlada de peticiones web y análisis del comportamiento en las gráficas.

*(Pendiente de documentar configuración, capturas y resultados).*

---

## 4.- Monitorización del servidor MariaDB de Londres

- **Objetivo:** Monitorizar el servidor de bases de datos MariaDB (`172.26.2.100+x`) y crear su dashboard en Grafana.
- **Métricas mínimas:**
  - Disponibilidad del servicio.
  - Número de conexiones activas.
  - Consultas por segundo.
  - Conexiones fallidas o abortadas.
  - Tiempo de funcionamiento (*uptime*) del servicio.
- **Prueba de carga:** Ejecución de consultas y conexiones simultáneas y verificación en las gráficas.

*(Pendiente de documentar configuración, capturas y resultados).*

---

## 5.- Monitorización del firewall pfSense/OPNsense de Roma

- **Objetivo:** Monitorizar el firewall pfSense u OPNsense (`172.26.2.200+x`) y crear su dashboard en Grafana.
- **Métricas mínimas:**
  - Disponibilidad del firewall.
  - Utilización de CPU y memoria RAM.
  - Tráfico entrante y saliente de las interfaces de red.
  - Número de estados activos del firewall.
- **Prueba de tráfico:** Generación de tráfico entre redes (por ejemplo, con `iperf3`) y observación de métricas.

*(Pendiente de documentar configuración, capturas y resultados).*

---

## 6.- Configuración de alertas (Telegram, Discord u otro)

- **Objetivo:** Configurar dos alertas mediante Telegram, Discord u otro canal acordado.
- **Requisitos de cada aviso:**
  - Identificar el sistema afectado, la incidencia y el estado.
  - Demostración mediante pruebas controladas.
  - Envío de notificación de recuperación cuando el servicio vuelva a la normalidad.

*(Pendiente de documentar reglas, canal de notificación, pruebas y capturas).*

---

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
