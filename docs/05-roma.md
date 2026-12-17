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

- *(Pendiente de finalizar el despliegue de OPNsense en `172.26.2.214`, confirmar si se utiliza `os-node-exporter` o SNMP y documentar la configuración).*
- Dashboard exportado: `dashboards/04-roma-opnsense.json` *(pendiente de subir)*.

---

## Dashboard en Grafana (`4. Roma - OPNsense (Firewall)`)

Panel de monitorización de OPNsense en `roma` (`172.26.2.214`) mostrando estado del firewall (`ACTIVO`), tiempo activo (*uptime*), paquetes TCP recibidos/s (`23.9 p/s`) y enviados/s (`38.0 p/s`), evolución del tráfico TCP, latencia de scrapeo por colector (`boottime`, `netisr`, `netstat`), hilos NetISR, colectores activos (`6`) y memoria del exportador:

![Dashboard 4 — Roma (OPNsense Firewall)](../img/roma/dashboard-roma.jpeg)

---

## Prueba de tráfico (`iperf3`)

### 1. Estado inicial
*(Pendiente de añadir captura en `../img/roma/` mostrando el tráfico base).*

### 2. Generación de tráfico entre redes
*(Pendiente de documentar el comando `iperf3` ejecutado y la captura del aumento de tráfico y estados en Grafana).*

### 3. Recuperación posterior
*(Pendiente de añadir captura y análisis tras detener `iperf3`).*

---

> [← Anterior: 4.- Servidor MariaDB de Londres](04-londres.md) · [Inicio](../README.md) · [Siguiente: 6.- Configuración de alertas →](06-alertas-telegram.md)
