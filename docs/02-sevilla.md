# 2.- Monitorización del servidor de Sevilla

> [← Anterior: 1.- Introducción](01-introduccion.md) · [Inicio](../README.md) · [Siguiente: 3.- Servidor web de Hanói →](03-hanoi.md)

---

## Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | Sevilla (Servidor central local) |
| **Dirección IP** | *(IP local del servidor central)* |
| **Servicios** | Prometheus (`:9090`), Grafana (`:3000`) |
| **Exporter** | `node_exporter` (`:9100`) |
| **Dashboard** | Dashboard 1 — Sevilla (Local) |

---

## Métricas monitorizadas

| Métrica | Descripción |
| :--- | :--- |
| **Disponibilidad** | Estado `UP/DOWN` del servidor (`up`) |
| **CPU (%)** | Porcentaje de utilización de CPU |
| **Memoria RAM** | Memoria utilizada y disponible |
| **Disco (%)** | Porcentaje de ocupación del sistema de archivos |
| **Tráfico de red** | Tráfico entrante (RX) y saliente (TX) por interfaz |

---

## Configuración aplicada

- Plantilla de referencia de Prometheus: [`config/prometheus/prometheus.example.yml`](../config/prometheus/prometheus.example.yml).
- Dashboard exportado: `dashboards/01-sevilla-local.json` *(pendiente de subir)*.
- *(Pendiente de documentar la configuración definitiva de `prometheus.yml`, `node_exporter` y captura de `Status → Targets` en Prometheus).*

---

## Dashboard en Grafana (`1. Local - Sistema`)

Panel de monitorización del servidor central con estado del nodo (`ACTIVO`), porcentaje de CPU, memoria RAM libre y consumo en bytes (usada vs. disponible), ocupación de disco en `/`, carga media (1m / 5m), tráfico de red en `eno1` (Rx / Tx) y actividad de discos (`nvme0n1`, `sda`, `sdb`):

![Dashboard 1 — Sevilla (Local)](../img/sevilla/dashboard-sevilla.jpeg)

---

## Prueba de carga y análisis en Grafana

En la captura del dashboard [`1. Local - Sistema`](../img/sevilla/dashboard-sevilla.jpeg) se aprecia claramente el comportamiento del servidor central ante la prueba de carga:

### 1. Estado inicial (reposo)
- Entre las **09:49 y las 10:02**, el servidor mantiene un consumo estable con una media de **5.80 GiB de RAM usada** (~**9.14 GiB disponibles**), tráfico de red reducido en `eno1` (media de **62.9 kB/s** de descarga y **253 kB/s** de subida) y actividad de disco moderada en `nvme0n1` (**12.6 kB/s** de media).

### 2. Pico durante la prueba
- A partir de las **10:03**, al lanzar la carga controlada sobre el equipo local, las métricas reflejan el incremento de forma inmediata:
  - **Memoria RAM usada:** asciende hasta **7.84 GiB** (reduciendo la memoria disponible de **9.49 GiB** a **7.10 GiB**, **47.5 %** libre).
  - **Carga media del sistema:** sube a **2.34** (1 min) frente a **1.40** (5 min).
  - **Tráfico de red (`eno1`):** pico de **3.44 MB/s** en descarga (Rx) y **724 kB/s** en subida (Tx).
  - **Actividad de disco (`nvme0n1`):** pico de lectura de **226 kB/s** (y hasta **1.61 MB/s** en el resumen global).

### 3. Recuperación posterior
- Al detener la prueba, los indicadores vuelven progresivamente a su rango habitual: en el [Dashboard 5 — Resumen Global](../img/global/dashboard-global.jpeg) la memoria RAM libre se recupera hasta el **56.7 %** y el servidor mantiene estado **`ACTIVO`** en todo momento sin pérdida de disponibilidad.

---

> [← Anterior: 1.- Introducción](01-introduccion.md) · [Inicio](../README.md) · [Siguiente: 3.- Servidor web de Hanói →](03-hanoi.md)
