# 5.- Monitorización del firewall pfSense/OPNsense de Roma

> [← Anterior: 4.- Servidor MariaDB de Londres](04-londres.md) · [Inicio](../README.md) · [Siguiente: 6.- Configuración de alertas →](06-alertas-telegram.md)

---

## Ficha técnica

| Parámetro | Valor |
| :--- | :--- |
| **Nodo** | `roma` (Proxmox) |
| **Dirección IP** | `172.26.2.214` |
| **Servicio** | Firewall **OPNsense** |
| **Exporter** | Plugin `os-node-exporter` (`:9100`, en *Services → Prometheus Exporter*) o `snmp_exporter` (`:9116`) |
| **Dashboard** | Dashboard 4 — Roma (OPNsense) |

---

## Métricas monitorizadas

| Métrica | Descripción |
| :--- | :--- |
| **Disponibilidad del firewall** | Estado `UP/DOWN` (`up`) |
| **CPU y memoria RAM** | Utilización de procesador y consumo de memoria |
| **Tráfico de interfaces de red** | Tráfico entrante y saliente en las interfaces del firewall |
| **Estados activos del firewall** | Número de estados activos en la tabla de estado (`pf`) |

---

## Configuración aplicada

- **OPNsense `26.7.11p2` (FreeBSD `15.1-RELEASE-p8`)** desplegado en `172.26.2.214`.
- **Plugin `os-node-exporter`** habilitado en *Services → Prometheus Exporter* escuchando en el puerto `9100` con 6 colectores activos (`boottime`, `netisr`, `netstat`, etc.).
- Dashboard configurado en Grafana (`4. Roma - OPNsense (Firewall)`).

---

## Dashboard en Grafana (`4. Roma - OPNsense (Firewall)`)

Panel de monitorización de OPNsense en `roma` (`172.26.2.214`) mostrando estado del firewall (`ACTIVO`), tiempo activo (*uptime*), paquetes TCP recibidos/s (`23.9 p/s`) y enviados/s (`38.0 p/s`), evolución del tráfico TCP, latencia de scrapeo por colector (`boottime`, `netisr`, `netstat`), hilos NetISR, colectores activos (`6`) y memoria del exportador:

![Dashboard 4 — Roma (OPNsense Firewall)](../img/roma/dashboard-roma.jpeg)

---

## Prueba de tráfico y análisis en Grafana

En la captura del dashboard [`4. Roma - OPNsense (Firewall)`](../img/roma/dashboard-roma.jpeg) se demuestra la monitorización del tráfico TCP en el firewall OPNsense (`172.26.2.214`) durante la prueba controlada:

### 1. Estado inicial (reposo)
- Entre las **10:00 y las 10:03**, el firewall registra un tráfico base bajo y estable en torno a **2–5 paquetes/s** tanto en recepción (Rx) como en envío (Tx), con latencias de scrapeo muy bajas (**7–20 µs**).

### 2. Pico durante la prueba de tráfico
- Al generar tráfico de red contra/a través del firewall (~**10:03–10:04**), las gráficas muestran un incremento pronunciado:
  - **Paquetes TCP recibidos (Rx):** suben desde una media de **6.30 p/s** hasta un pico de **23.9 p/s** (**24.1 p/s** en el resumen global).
  - **Paquetes TCP enviados (Tx):** suben desde una media de **9.10 p/s** hasta un pico de **38.0 p/s** (**38.2 p/s** en el resumen global).
  - **Latencia de scrapeo:** se aprecia un pico puntual coincidiendo con la ráfaga de tráfico, manteniéndose todos los colectores (**6 activos**) operativos con un consumo mínimo del exportador (**2.38 MiB**).

### 3. Recuperación y disponibilidad
- El firewall mantiene estado **`ACTIVO`** en todo momento (*uptime* continuo de **16.2 mins**), confirmando estabilidad en la inspección de paquetes y disponibilidad ininterrumpida del exportador en `:9100`.

---

> [← Anterior: 4.- Servidor MariaDB de Londres](04-londres.md) · [Inicio](../README.md) · [Siguiente: 6.- Configuración de alertas →](06-alertas-telegram.md)
