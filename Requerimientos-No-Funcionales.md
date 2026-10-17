# 3. Requerimientos no funcionales

Clasificados según los atributos de calidad de **ISO/IEC 25010**, en orden de prioridad (1 = más importante).
Estado: ✅ cumplido en el prototipo · 🟡 parcial · ⏳ pendiente.

| Prioridad | ID | Requerimiento | Atributo de calidad | Métrica / verificación | Estado |
|---|---|---|---|---|---|
| 1 | RNF-01 | Los cálculos de reparto, balances y simplificación de deudas deben ser exactos: se trabaja con montos enteros en centavos y la suma de las partes es igual al total | Adecuación funcional (corrección) | Pruebas automáticas (`npm test`); suma de balances = 0 | ✅ |
| 2 | RNF-02 | Las contraseñas se almacenan cifradas (bcrypt) y nunca en texto plano | Seguridad (confidencialidad) | Revisión de la base de datos | ✅ |
| 3 | RNF-03 | Cada petición protegida exige un token válido que expira (7 días) y el usuario solo accede a sus grupos | Seguridad (autenticidad y control de acceso) | Intentar acceder a un grupo ajeno devuelve 403 | ✅ |
| 4 | RNF-04 | Los secretos y la configuración se manejan con variables de entorno y no se suben al repositorio | Seguridad / Mantenibilidad | `.env` en `.gitignore`; `.env.example` documentado | ✅ |
| 5 | RNF-05 | Los datos persisten tras reiniciar el servidor y las operaciones compuestas son atómicas (transacciones) | Fiabilidad (recuperabilidad, integridad) | Reiniciar y comprobar datos; gasto y reparto se guardan juntos o no se guardan | ✅ |
| 6 | RNF-06 | La interfaz es clara y con mensajes de error comprensibles; un usuario nuevo registra su primer gasto en menos de 3 minutos | Usabilidad (aprendizaje, protección ante errores) | Prueba con usuarios | 🟡 |
| 7 | RNF-07 | La interfaz se adapta a celulares y computadores y respeta el modo claro y oscuro | Usabilidad / Compatibilidad | Probar en Chrome, Firefox y Edge y en pantalla de 360 px | 🟡 |
| 8 | RNF-08 | Las operaciones comunes responden en menos de 1 segundo con hasta 50 usuarios concurrentes | Eficiencia de desempeño | Prueba de carga básica | ⏳ |
| 9 | RNF-09 | El sistema puede desplegarse con un solo comando o configuración (Docker / Render) | Portabilidad (instalabilidad) | Despliegue exitoso desde cero | ✅ |
| 10 | RNF-10 | El código está organizado, probado y versionado con ramas y commits convencionales | Mantenibilidad (modularidad, analizabilidad) | Revisión de PR; documentación en [[GCS|Gestion-de-Configuracion]] | 🟡 |
| 11 | RNF-11 | La disponibilidad objetivo es del 95% en horario académico | Fiabilidad (disponibilidad) | Monitoreo del servicio desplegado | ⏳ |
| 12 | RNF-12 | Se limita el número de intentos de inicio de sesión para frenar ataques de fuerza bruta | Seguridad (resistencia a ataques) | Bloqueo tras 5 intentos fallidos | ⏳ |
| 13 | RNF-13 | La interfaz cumple pautas básicas de accesibilidad (contraste, foco visible, etiquetas) | Usabilidad (accesibilidad) | Revisión con Lighthouse | 🟡 |

## Notas
- El orden refleja el riesgo: en una aplicación de dinero, un error de cálculo o una fuga de datos pesa más que el rendimiento.
- Los riesgos asociados están en [[Gestión de riesgos|Gestion-de-Riesgos]].