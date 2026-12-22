# 🛡️ Auditoría de Seguridad AppSec — proyectoweb

Auditoría de seguridad de aplicaciones (**AppSec**) realizada sobre `proyectoweb`, un **Sistema de Gestión de Inventarios y Pedidos** desarrollado como proyecto de la facultad.

- **Stack auditado:** API REST en Node.js / Express 5 con Sequelize y PostgreSQL, y frontend SPA en Angular.
- **Tipo de evaluación:** Caja blanca (revisión estática del código fuente) + pruebas dinámicas (DAST) en un entorno local aislado.
- **Metodología:** OWASP Web Security Testing Guide (WSTG v4.2) y OWASP API Security Top 10 (2023).
- **Período:** 21 de agosto de 2026 – 8 de septiembre de 2026.
- **Auditor:** Daniel Palermo.

## 📌 Resumen de hallazgos

| ID | Vulnerabilidad | Severidad (CVSS v3.1) | Categoría OWASP |
|:---|:---|:---|:---|
| **VULN-001** | Bypass crítico de autenticación en el login con Google por falta de validación del ID Token | **CRÍTICA (9.8)** | API2:2023 – Broken Authentication |
| **VULN-002** | Exposición de hashes Bcrypt de contraseñas en respuestas de la API | **ALTA (6.5)** | API3:2023 – Broken Object Property Level Authorization |
| **VULN-003** | Escalación de privilegios por control de acceso roto a nivel de función (BFLA) | **ALTA (6.5)** | API5:2023 – Broken Function Level Authorization |
| **VULN-004** | API keys y secretos en texto plano en el código fuente versionado | **MEDIA (5.3)** | API8:2023 – Security Misconfiguration / CWE-798 |
| **VULN-005** | Acceso no autorizado a objetos (BOLA / IDOR) en la consulta de pedidos | **ALTA (7.5)** | API1:2023 – Broken Object Level Authorization |

> 🔒 Las claves de API citadas como evidencia en VULN-004 fueron reemplazadas por `[REDACTED]`.

## 💻 Proyecto auditado

El código del proyecto auditado, con las credenciales removidas, está disponible en:

👉 **[DanielPalermoo/proyectoweb](https://github.com/DanielPalermoo/proyectoweb)**

## 📄 Informe completo

👉 **[auditoria_proyectoweb.md](./auditoria_proyectoweb.md)**

El informe incluye la metodología, el entorno de pruebas, las herramientas utilizadas, el análisis de dependencias (SCA), el detalle de cada vulnerabilidad con su evidencia (capturas en [`imagenes/`](./imagenes)) y el código de remediación propuesto.

## 🔗 Otras auditorías

- Auditoría de seguridad de EasyEcommerce (Spring Boot 3): [informe_seguridad](https://github.com/DanielPalermoo/easyecommerce/tree/develop/informe_seguridad)
- Metodología y guías de estudio AppSec: [agente_appsec](https://github.com/DanielPalermoo/agente_appsec)
