# 3.- Monitorización del servidor web de Hanói

> [← Anterior: 2.- Servidor de Sevilla](02-sevilla.md) · [Inicio](../README.md) · [Siguiente: 4.- Servidor MariaDB de Londres →](04-londres.md)

---

## Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | `hanoi` (Contenedor Proxmox) |
| **Sistema operativo** | Debian GNU/Linux 13 (`trixie`) |
| **Dirección IP** | `172.26.2.64` |
| **Servicio** | Apache2 (`:80`, con `mod_status` restringido a `localhost`) |
| **Exporters** | `prometheus-apache-exporter` (`:9117`), `prometheus-node-exporter` (`:9100`) |
| **Dashboard** | Dashboard 2 — Hanói (Web Apache2) |

---

## Métricas monitorizadas

| Métrica | Descripción |
| :--- | :--- |
| **Disponibilidad del servicio web** | Estado `UP/DOWN` (`up`, `apache_up`) |
| **Código de respuesta HTTP** | Códigos de estado devueltos por el servidor web (`2xx`, `4xx`, `5xx`) |
| **Tiempo de respuesta** | Latencia de respuesta de las peticiones HTTP |
| **Peticiones por segundo** | Tasa de solicitudes atendidas por Apache2 |
| **Peticiones erróneas** | Número o porcentaje de peticiones fallidas |
| **Recursos del contenedor** | CPU, RAM, disco y red (`node_exporter`) |

---

## Configuración aplicada

- **Apache2**: servicio activo en el puerto `80` con módulo `mod_status` accesible únicamente desde `127.0.0.1` (devuelve `403 Forbidden` desde el exterior por seguridad).
- **`prometheus-apache-exporter`**: activo en el puerto `9117`, exponiendo métricas reales (`apache_up 1`, `apache_accesses_total`, `apache_uptime_seconds_total`).
- **`prometheus-node-exporter`**: *(pendiente de activar en el puerto `9100`)*.
- Dashboard exportado: `dashboards/02-hanoi-apache.json` *(pendiente de subir)*.

---

## Dashboard en Grafana (`2. Hanoi - Servidor Web Apache2`)

Panel de monitorización de Apache2 en `hanoi` (`172.26.2.64`) mostrando estado del servicio (`ACTIVO`), tiempo activo (*uptime*), peticiones por segundo (con pico observado de `273 req/s`), workers ocupados vs. inactivos, ancho de banda saliente (`2.97 MB/s` máx.) y conexiones HTTP por estado:

![Dashboard 2 — Hanói (Servidor Web Apache2)](../img/hanoi/dashboard-hanoi.jpeg)

---

## Prueba de estrés web

### 1. Estado inicial
*(Pendiente de añadir captura en `../img/hanoi/` mostrando el tráfico base).*

### 2. Generación de carga HTTP
*(Pendiente de documentar la herramienta/comando de estrés web utilizado y captura del pico en Grafana).*

### 3. Recuperación posterior
*(Pendiente de añadir captura y análisis tras detener la prueba de carga).*

---

> [← Anterior: 2.- Servidor de Sevilla](02-sevilla.md) · [Inicio](../README.md) · [Siguiente: 4.- Servidor MariaDB de Londres →](04-londres.md)
