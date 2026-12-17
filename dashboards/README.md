# Dashboards de Grafana

En esta carpeta se almacenarán los **5 dashboards** exportados en formato JSON desde Grafana (*Dashboard → Share → Export → Save to file*):

| Archivo | Dashboard | Sistema |
| :--- | :--- | :--- |
| `01-sevilla-local.json` | Dashboard 1 — Sevilla (Local) | Prometheus, Grafana y Node Exporter |
| `02-hanoi-apache.json` | Dashboard 2 — Hanói (Web Apache2) | Servidor web Apache2 (`172.26.2.64`) |
| `03-londres-mariadb.json` | Dashboard 3 — Londres (MariaDB) | Base de datos MariaDB (`172.26.2.114`) |
| `04-roma-opnsense.json` | Dashboard 4 — Roma (OPNsense) | Firewall OPNsense (`172.26.2.214`) |
| `05-resumen-global.json` | Dashboard 5 — Resumen Global | Estado `UP/DOWN` y métricas clave de los 4 nodos |
