# 4.- Monitorización del servidor MariaDB de Londres

> [← Anterior: 3.- Servidor web de Hanói](03-hanoi.md) · [Inicio](../README.md) · [Siguiente: 5.- Firewall pfSense/OPNsense de Roma →](05-roma.md)

---

## Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | `londres` (Contenedor Proxmox) |
| **Sistema operativo** | Debian GNU/Linux 13 (`trixie`) |
| **Dirección IP** | `172.26.2.114` |
| **Servicio** | MariaDB (`127.0.0.1:3306`) |
| **Exporters** | `prometheus-mysqld-exporter` (`:9104`, usuario `exporter`), `prometheus-node-exporter` (`:9100`) |
| **Dashboard** | Dashboard 3 — Londres (MariaDB) |

---

## Métricas monitorizadas

| Métrica | Descripción |
| :--- | :--- |
| **Disponibilidad del servicio** | Estado `UP/DOWN` (`up`, `mysql_up`) |
| **Conexiones activas** | Hilos/conexiones abiertas (`mysql_global_status_threads_connected`) |
| **Consultas por segundo** | Tasa de queries ejecutadas sobre MariaDB |
| **Conexiones fallidas o abortadas** | Intentos fallidos y conexiones abortadas |
| **Tiempo de funcionamiento (*uptime*)** | Tiempo activo continuo del servicio (`mysql_global_status_uptime`) |
| **Recursos del contenedor** | CPU, RAM, disco y red (`node_exporter`) |

---

## Configuración aplicada

- **MariaDB**: servicio activo en `127.0.0.1:3306` con usuario dedicado `exporter` de solo lectura para monitorización.
- **`prometheus-mysqld-exporter`**: activo en el puerto `9104`, exponiendo métricas reales (`mysql_up 1`, `mysql_global_status_threads_connected`, `mysql_global_status_uptime`).
- **`prometheus-node-exporter`**: *(pendiente de activar en el puerto `9100`)*.
- Dashboard exportado: `dashboards/03-londres-mariadb.json` *(pendiente de subir)*.

---

## Dashboard en Grafana (`3. Londres - Base de Datos MariaDB`)

Panel de monitorización de MariaDB en `londres` (`172.26.2.114`) mostrando estado del servicio (`ACTIVO`), tiempo activo (*uptime*), conexiones activas, hilos en ejecución, consultas por segundo (`QPS`, con pico de `7.38 qps`), tráfico de red de MariaDB (recibido vs. enviado) y actividad de hilos:

![Dashboard 3 — Londres (Base de Datos MariaDB)](../img/londres/dashboard-londres.jpeg)

---

## Prueba de carga concurrente y análisis en Grafana

En la captura del dashboard [`3. Londres - Base de Datos MariaDB`](../img/londres/dashboard-londres.jpeg) queda reflejado el comportamiento del servidor MariaDB (`172.26.2.114`) durante la ejecución de consultas simultáneas:

### 1. Estado inicial (reposo)
- Entre las **09:54 y las 10:07**, MariaDB opera con una carga base constante de ~**1.91 qps**, **1 conexión activa**, tráfico recibido de **254 B/s** de media y enviado de **9.75 kB/s**.

### 2. Pico durante la prueba de carga
- Al lanzar la batería de consultas concurrentes (~**10:07–10:08**), se registra un incremento claro en las métricas de actividad:
  - **Consultas por segundo (QPS):** se multiplican casi por cuatro, pasando de **1.91 qps** a un pico de **7.38 qps**.
  - **Tráfico de red MariaDB:** el tráfico recibido salta de ~254 B/s hasta **5.23 kB/s** y el enviado alcanza un máximo de **11.8 kB/s**.

### 3. Recuperación y disponibilidad
- En el [Dashboard 5 — Resumen Global](../img/global/dashboard-global.jpeg) se verifica la vuelta a valores normales (**1.80 qps**), manteniendo el servicio **`ACTIVO`** en todo momento (`mysql_up == 1`, *uptime* continuo de **56.0 mins** sin interrupciones).

---

> [← Anterior: 3.- Servidor web de Hanói](03-hanoi.md) · [Inicio](../README.md) · [Siguiente: 5.- Firewall pfSense/OPNsense de Roma →](05-roma.md)
