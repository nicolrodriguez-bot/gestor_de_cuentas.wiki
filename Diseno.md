Diseño
 
nicolrodriguez-bot editó esta páginael 17 de octubre · 1 revisión
4. Diseño
4.1 Flujo de usuarios (recorrido principal)

4.2 Maquetas
Prototipos de baja fidelidad de las pantallas clave. La interfaz implementada sigue esta estructura.

Pantalla 1: Inicio de sesión / registro

+-----------------------------------------+
|  Cuentas Claras                         |
|                                         |
|  +-----------------------------------+  |
|  |  Inicia sesión                    |  |
|  |  Correo      [__________________] |  |
|  |  Contraseña  [__________________] |  |
|  |  (mensaje de error)               |  |
|  |  [ Entrar ]   [ Crear cuenta ]    |  |
|  +-----------------------------------+  |
+-----------------------------------------+
Pantalla 2: Mis grupos

+-----------------------------------------+
|  Cuentas Claras        Ana  [ Salir ]   |
|                                         |
|  Mis grupos                             |
|  ---------------------------------------|
|  > Viaje a Cartagena                    |
|  > Apartamento                          |
|                                         |
|  Nuevo grupo                            |
|  [ Ej. Viaje a Cartagena ] [ Crear ]    |
+-----------------------------------------+
Pantalla 3: Detalle del grupo (saldos y pagos sugeridos)

+-----------------------------------------+
|  < Mis grupos                           |
|  Viaje a Cartagena                      |
|                                         |
|  Balances                               |
|   Ana    le deben      $40.000,00  (+)  |
|   Luis   debe          $40.000,00  (-)  |
|                                         |
|  Cómo saldar                            |
|   Luis paga a Ana: $40.000,00           |
|                       [ Marcar pagado ] |
+-----------------------------------------+
Pantalla 4: Nuevo gasto

+-----------------------------------------+
|  Nuevo gasto                            |
|  [ Descripción                       ]  |
|  [ Monto                             ]  |
|  Pagó:  [ Ana              v ]          |
|  Dividir entre: [x] Ana  [x] Luis       |
|  (mensaje de error)                     |
|  [ Guardar gasto ]                      |
+-----------------------------------------+
Pantalla 5: Historial de gastos e invitación

+-----------------------------------------+
|  Gastos                                 |
|   Cena            $80.000,00  [ x ]     |
|   Pagó Ana                              |
|   Taxi            $20.000,00  [ x ]     |
|   Pagó Luis                             |
|                                         |
|  Invitar miembro                        |
|  [ correo@ejemplo.com ] [ Agregar ]     |
+-----------------------------------------+
Para la entrega pueden reemplazar estos bocetos por capturas del prototipo funcional o por frames de Figma.

4.3 Diagramas
Diagrama de clases

Diagrama de secuencia: registrar un gasto

Diagrama entidad-relación

Los saldos no se guardan: se derivan de gastos, repartos y pagos, lo que evita inconsistencias.

4.4 Herramientas y tecnologías
Capa	Tecnología	Por qué
Idioma	JavaScript (Node.js 22)	Un solo lenguaje en frontend y backend; el equipo lo aprende una vez; gran ecosistema
Backend	Express	Framework mínimo y muy documentado para construir la API REST
Base de datos	SQLite ( node:sqlite)	Sin servidor que instalar, incluido en Node, transaccional y suficiente para el prototipo. Se descartó better-sqlite3porque exigía compilar en Windows. Migrar un PostgreSQL
Autenticación	JWT + bcryptjs	Sesiones sin estado y contraseñas cifradas; bcryptjs no requiere compilación
Configuración	dotenv	Variables de entorno sin exponer secretos en el código
Frontend	HTML, CSS y JavaScript	Interfaz ligera sin proceso de compilación, rápida de iterar y fácil de desplegar con el backend
Pruebas	Nodoassert	Suficiente para la lógica de reparto; ampliable una broma
Contenedores	Docker	Entorno reproducible y despliegue idéntico en cualquier servidor
Despliegue	Renderizar	Despliegue desde GitHub con disco persistente y variables de entorno
Control de versiones	Git y GitHub	Ramas, Pull Requests, wiki y etiquetas de versión
Diseño y documentación	Sirena y Markdown	Diagramas versionados junto al texto y renderizados por GitHub