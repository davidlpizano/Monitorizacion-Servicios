# 6.- Configuración de alertas (Telegram)

> [← Anterior: 5.- Firewall pfSense/OPNsense de Roma](05-roma.md) · [Inicio](../README.md)

---

## Arquitectura del sistema de alertas

- **Canal elegido:** Bot de **Telegram** configurado como *Contact Point* en **Grafana Alerting**.
- **Seguridad:** El *Bot Token* y el *Chat ID* se configuran exclusivamente en Grafana y nunca se almacenan en este repositorio.
- **Requisitos cubiertos en cada notificación:**
  - Identificación del sistema afectado.
  - Descripción clara de la incidencia.
  - Estado de la alerta (`FIRING` / `RESOLVED`).
  - Notificación automática de recuperación cuando el servicio vuelve a la normalidad.

---

## Reglas de alerta configuradas

| # | Regla | Condición prevista | Objetivo |
| :-: | :--- | :--- | :--- |
| **1** | **Caída de nodo o servicio** | `up == 0` | Detectar de inmediato la caída de cualquier servidor o exporter |
| **2** | **Uso elevado de recursos** | Umbral alto de CPU / RAM / Disco | Avisar ante saturación o sobrecarga sostenida |

---

## Configuración en Grafana

- *(Pendiente de añadir capturas en `../img/alertas/` de la configuración del Contact Point de Telegram, Notification Policy y reglas de alerta).*

---

## Pruebas controladas y evidencias

### Alerta 1 — Caída y recuperación de servicio
1. **Disparo (`FIRING`):** *(pendiente de captura en Grafana y mensaje recibido en Telegram)*.
2. **Recuperación (`RESOLVED`):** *(pendiente de captura tras restaurar el servicio)*.

### Alerta 2 — Sobrecarga de recursos y recuperación
1. **Disparo (`FIRING`):** *(pendiente de captura durante la prueba controlada y mensaje en Telegram)*.
2. **Recuperación (`RESOLVED`):** *(pendiente de captura tras finalizar la carga)*.

---

> [← Anterior: 5.- Firewall pfSense/OPNsense de Roma](05-roma.md) · [Inicio](../README.md)
