# Mastered — Gestor Operativo y Financiero para Músicos, Bandas y DJs

> Repositorio público de documentación, capturas y lanzamientos de **Mastered** (proyecto comercial de código fuente privado desarrollado por [Kevin Ramírez — El Cuervo](https://koryx-systems.com/portafolio/cuervo) en [Koryx Systems](https://koryx-systems.com)).

**Mastered** es una aplicación web y de escritorio para Windows diseñada para centralizar proyectos de audio, ensayos, calendario de eventos y control financiero de músicos, bandas y DJs desde un solo lugar.

---

## Capturas del sistema

### Panel principal (Estudio, DJ y Bandas)
![Dashboard Bento de Mastered](assets/mastered-dashboard.webp)

### Control financiero y reportes PDF / Excel
![Módulo financiero de Mastered](assets/mastered-finanzas.webp)

### Catálogo de proyectos musicales, BPM y versiones
![Catálogo de proyectos de Mastered](assets/mastered-proyectos.webp)

---

## Funcionalidades principales

- **Multi-perfil estricto (DJ vs. Bandas):** separa proyectos, eventos y movimientos financieros por contexto sin mezclar información.
- **Finanzas integradas:** registro automático de anticipos y liquidaciones de eventos hacia el libro de ingresos y gastos.
- **Reportes ejecutivos:** exportación filtrable por fechas a **PDF (ReportLab)**, **Excel (`.xlsx`)** y **CSV**.
- **Catálogo de producción:** seguimiento de tracks, BPM, tonalidad, avances y versiones de estudio.
- **Operación local o en la nube:** compatible con **SQLite** local y **PostgreSQL**, con auto-migración al iniciar.
- **Instalador Windows y Docker:** empaquetado listo para instalar en PC con **PyInstaller + Inno Setup**, además de despliegue en contenedor **Docker**.

---

## Stack técnico

| Capa | Tecnología |
| --- | --- |
| Backend | Python · Flask 3.0 · Flask-Login · CSRF & Rate Limiting |
| Base de datos | SQLite (local) / PostgreSQL (nube) |
| Reportes | ReportLab (PDF) · OpenPyXL (Excel) · CSV |
| Distribución | PyInstaller · Inno Setup (Windows) · Docker |
| Calidad | Pruebas automatizadas con `pytest` y sanitización XSS (`bleach`) |

---

## Contacto y demostraciones

¿Necesitas un sistema a la medida para tu proyecto o negocio?

- **Portafolio:** [koryx-systems.com/portafolio/cuervo](https://koryx-systems.com/portafolio/cuervo)
- **Sitio oficial:** [koryx-systems.com](https://koryx-systems.com)
- **Correo:** `cuervo@koryx-systems.com`

---

<sub>© 2026 Kevin de Jesús Ramírez López · Koryx Systems. Todos los derechos reservados. El código fuente se mantiene privado para proteger la propiedad intelectual del producto y de los clientes.</sub>
