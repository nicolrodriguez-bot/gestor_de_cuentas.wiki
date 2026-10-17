# 1. Contexto del trabajo

## Problemática
Cuando varias personas comparten gastos (un viaje, un apartamento, una salida), alguien paga y los demás quedan debiendo. Llevar esas cuentas en la cabeza, en chats o en hojas de cálculo causa:
- **Errores de cálculo** al dividir montos y descontar pagos parciales.
- **Pérdida de trazabilidad:** nadie recuerda quién pagó qué ni cuándo.
- **Fricción social:** reclamar dinero a amigos o compañeros es incómodo, y las discusiones nacen de la falta de un registro claro.
- **Demasiados pagos cruzados:** sin un cálculo global, cada persona termina pagándole a varias.

## Relevancia
Es un problema cotidiano y frecuente para estudiantes, familias, compañeros de vivienda y grupos de viaje. Una herramienta compartida y transparente reduce los conflictos, ahorra tiempo y permite saldar deudas con el menor número posible de pagos.

## Qué se realizará
Una aplicación web donde los usuarios crean grupos, registran gastos compartidos y consultan en todo momento cuánto debe o le deben a cada integrante, junto con una sugerencia de pagos que saldan todas las cuentas con el menor número de transferencias.

**Objetivo general:** desarrollar una plataforma web que facilite repartir gastos y llevar las cuentas de equipos de personas.

**Objetivos específicos**
- Permitir el registro e inicio de sesión seguro de usuarios.
- Permitir crear grupos e incorporar miembros.
- Registrar gastos y dividirlos entre los participantes.
- Calcular balances individuales y simplificar las deudas.
- Registrar los pagos realizados para saldar cuentas.
- Desplegar la aplicación y documentarla con prácticas de gestión de configuración y de riesgos.

## A quién va dirigido
| Perfil | Necesidad |
|---|---|
| Estudiantes que comparten vivienda | Dividir arriendo, mercado y servicios |
| Grupos de amigos en viaje o paseo | Repartir transporte, comida y alojamiento |
| Familias y parejas | Llevar cuentas del hogar |
| Equipos de trabajo o de estudio | Repartir gastos de eventos o proyectos |

## Funcionalidades relevantes
| Funcionalidad | Estado en el prototipo |
|---|---|
| Registro e inicio de sesión | Hecho |
| Creación de grupos e invitación de miembros por correo | Hecho |
| Registro de gastos con división equitativa | Hecho |
| Eliminación de gastos | Hecho |
| Balances por persona | Hecho |
| Simplificación de deudas (sugerencia de pagos) | Hecho |
| Registro de pagos (liquidaciones) | Hecho |
| División desigual o por porcentajes | Pendiente |
| Inicio de sesión con Google o Auth0 | Pendiente |
| Edición de gastos, categorías y exportación | Pendiente |
| Notificaciones y recordatorios | Pendiente |

## Alcance
**Incluido en el prototipo:** gestión de usuarios, grupos, gastos equitativos, balances y pagos.
**Fuera del alcance por ahora:** pagos reales a través de pasarelas, multimoneda, aplicación móvil nativa y modo sin conexión.