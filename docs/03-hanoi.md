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

## Prueba de estrés web y análisis en Grafana

En la captura del dashboard [`2. Hanoi - Servidor Web Apache2`](../img/hanoi/dashboard-hanoi.jpeg) se observa la respuesta del servidor web `hanoi` (`172.26.2.64`) frente a una ráfaga controlada de peticiones HTTP:

### 1. Estado inicial (reposo)
- Entre las **09:50 y las 10:02**, Apache2 permanece estable en reposo con ~**0 req/s**, tráfico saliente cercano a **0 B/s** y una línea base de ~**50 workers** inactivos listos para atender conexiones.

### 2. Pico durante la prueba de estrés HTTP
- Al iniciar la generación masiva de peticiones web (~**10:02–10:03**), las gráficas muestran un salto vertical inmediato:
  - **Peticiones HTTP por segundo:** pasan de ~0 a un pico de **273 req/s** (media del periodo **9.24 req/s**).
  - **Ancho de banda saliente:** se dispara hasta **2.97 MB/s** (media **98.5 kB/s**).
  - **Workers de Apache2:** escalan dinámicamente hasta cerca de **100 workers** para absorber la concurrencia y se estabilizan en ~75 mientras se atienden las solicitudes.

### 3. Recuperación y disponibilidad
- Durante toda la prueba el servicio mantiene el estado **`ACTIVO`** (`apache_up == 1`, *uptime* continuo de **54.4 mins** sin reinicios ni caídas), confirmando que el servidor web absorbe la carga y normaliza los workers al cesar las peticiones.

---

> [← Anterior: 2.- Servidor de Sevilla](02-sevilla.md) · [Inicio](../README.md) · [Siguiente: 4.- Servidor MariaDB de Londres →](04-londres.md)
