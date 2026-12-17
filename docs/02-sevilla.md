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

## Prueba de carga (`stress-ng`)

### 1. Estado inicial
*(Pendiente de añadir captura en `../img/sevilla/` mostrando el consumo base en reposo).*

### 2. Pico durante la prueba
*(Pendiente de documentar el comando `stress-ng` ejecutado y añadir captura del aumento de CPU y RAM en Grafana).*

### 3. Recuperación posterior
*(Pendiente de añadir captura tras finalizar la prueba y análisis de la vuelta a valores normales).*

---

> [← Anterior: 1.- Introducción](01-introduccion.md) · [Inicio](../README.md) · [Siguiente: 3.- Servidor web de Hanói →](03-hanoi.md)
