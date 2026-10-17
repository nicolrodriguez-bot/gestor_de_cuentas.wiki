# Cuentas Claras

Plataforma web para repartir gastos en grupo y llevar las cuentas de todos, al estilo Splitwise.

## Contenido de la wiki
1. [[Contexto del trabajo|Contexto-del-Trabajo]]
2. [[Historias de usuario|Historias-de-Usuario]]
3. [[Requerimientos no funcionales|Requerimientos-No-Funcionales]]
4. [[Diseño (user flow, mock-ups, diagramas, herramientas)|Diseno]]
5. [[Interacción con stakeholders|Interaccion-con-Stakeholders]]
6. [[Gestión de la configuración (GCS/SCM)|Gestion-de-Configuracion]]
7. [[Gestión de riesgos|Gestion-de-Riesgos]]

## Resumen técnico
- **Backend:** Node.js + Express + SQLite (`node:sqlite`)
- **Frontend:** HTML, CSS y JavaScript servidos por Express
- **Autenticación:** correo y contraseña (bcrypt) con sesión por JWT
- **Despliegue:** Docker / Render, con variables de entorno (`PORT`, `JWT_SECRET`, `DB_PATH`)

## Estado del prototipo
Funcionalidad aproximada: **55%**. Versión actual: `v0.1.0`. El detalle de qué está hecho y qué falta está en las [[historias de usuario|Historias-de-Usuario]].

## Equipo
| Integrante | Rol |
|---|---|
| _completar_ | _completar_ |