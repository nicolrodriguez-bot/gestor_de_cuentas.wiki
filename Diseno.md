# 4. Diseño

## 4.1 User flow (recorrido principal)
```mermaid
flowchart TD
    A([Inicio]) --> B{"¿Tiene cuenta?"}
    B -- No --> C[Registrarse]
    B -- Sí --> D[Iniciar sesión]
    C --> E[Mis grupos]
    D --> E
    E --> F[Crear grupo]
    E --> G[Abrir grupo]
    F --> G
    G --> H[Invitar miembro por correo]
    G --> I[Registrar gasto]
    H --> G
    I --> J[Ver balances]
    G --> J
    J --> K[Ver cómo saldar]
    K --> L[Marcar pago realizado]
    L --> J
    J --> M([Todo saldado])
```

## 4.2 Mock-ups
Prototipos de baja fidelidad de las pantallas clave. La interfaz implementada sigue esta estructura.

**Pantalla 1: Inicio de sesión / registro**
```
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
```
**Pantalla 2: Mis grupos**
```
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
```
**Pantalla 3: Detalle del grupo (balances y pagos sugeridos)**
```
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
```
**Pantalla 4: Nuevo gasto**
```
+-----------------------------------------+
|  Nuevo gasto                            |
|  [ Descripción                       ]  |
|  [ Monto                             ]  |
|  Pagó:  [ Ana              v ]          |
|  Dividir entre: [x] Ana  [x] Luis       |
|  (mensaje de error)                     |
|  [ Guardar gasto ]                      |
+-----------------------------------------+
```
**Pantalla 5: Historial de gastos e invitación**
```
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
```
> Para la entrega pueden reemplazar estos bocetos por capturas del prototipo funcional o por frames de Figma.

## 4.3 Diagramas

### Diagrama de clases
```mermaid
classDiagram
    class User {
        +int id
        +String name
        +String email
        -String passwordHash
        +registrar()
        +iniciarSesion()
    }
    class Group {
        +int id
        +String name
        +int ownerId
        +agregarMiembro(user)
        +calcularBalances()
        +simplificarDeudas()
    }
    class Expense {
        +int id
        +String description
        +int amountCents
        +int paidBy
        +Date createdAt
        +dividirEquitativamente()
    }
    class Split {
        +int expenseId
        +int userId
        +int shareCents
    }
    class Settlement {
        +int id
        +int fromUser
        +int toUser
        +int amountCents
        +Date createdAt
    }
    User "1..*" --o "0..*" Group : miembro de
    Group "1" *-- "0..*" Expense : contiene
    Group "1" *-- "0..*" Settlement : registra
    Expense "1" *-- "1..*" Split : se reparte en
    User "1" --> "0..*" Expense : paga
    User "1" --> "0..*" Split : debe
    User "1" --> "0..*" Settlement : envía o recibe
```

### Diagrama de secuencia: registrar un gasto
```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant A as API Express
    participant M as Middleware auth
    participant D as Base de datos
    U->>F: Completa descripción, monto, pagador y participantes
    F->>A: POST /api/groups/:id/expenses (Bearer token)
    A->>M: Verificar token y pertenencia al grupo
    M-->>A: Usuario autorizado
    A->>A: Validar datos y convertir monto a centavos
    A->>A: Calcular reparto equitativo
    A->>D: BEGIN
    A->>D: INSERT expense
    A->>D: INSERT splits (uno por participante)
    A->>D: COMMIT
    A-->>F: 200 ok
    F->>A: GET /api/groups/:id
    A->>D: Consultar gastos, reparto y pagos
    A->>A: Calcular balances y simplificar deudas
    A-->>F: Balances y pagos sugeridos
    F-->>U: Pantalla actualizada
```

### Diagrama entidad-relación
```mermaid
erDiagram
    USERS ||--o{ MEMBERS : pertenece
    GROUPS ||--o{ MEMBERS : tiene
    USERS ||--o{ GROUPS : crea
    GROUPS ||--o{ EXPENSES : contiene
    USERS ||--o{ EXPENSES : paga
    EXPENSES ||--|{ SPLITS : se_reparte
    USERS ||--o{ SPLITS : debe
    GROUPS ||--o{ SETTLEMENTS : registra
    USERS ||--o{ SETTLEMENTS : participa

    USERS {
        int id PK
        string name
        string email UK
        string password
    }
    GROUPS {
        int id PK
        string name
        int owner_id FK
    }
    MEMBERS {
        int group_id PK
        int user_id PK
    }
    EXPENSES {
        int id PK
        int group_id FK
        int paid_by FK
        int amount
        string description
        string created_at
    }
    SPLITS {
        int expense_id FK
        int user_id FK
        int share
    }
    SETTLEMENTS {
        int id PK
        int group_id FK
        int from_user FK
        int to_user FK
        int amount
        string created_at
    }
```
Los saldos no se guardan: se **derivan** de gastos, repartos y pagos, lo que evita inconsistencias.

## 4.4 Herramientas y tecnologías
| Capa | Tecnología | Por qué |
|---|---|---|
| Lenguaje | **JavaScript (Node.js 22)** | Un solo lenguaje en frontend y backend; el equipo lo aprende una vez; gran ecosistema |
| Backend | **Express** | Framework mínimo y muy documentado para construir la API REST |
| Base de datos | **SQLite (`node:sqlite`)** | Sin servidor que instalar, incluida en Node, transaccional y suficiente para el prototipo. Se descartó `better-sqlite3` porque exigía compilar en Windows. Migrable a PostgreSQL |
| Autenticación | **JWT + bcryptjs** | Sesiones sin estado y contraseñas cifradas; bcryptjs no requiere compilación |
| Configuración | **dotenv** | Variables de entorno sin exponer secretos en el código |
| Frontend | **HTML, CSS y JavaScript** | Interfaz ligera sin proceso de compilación, rápida de iterar y fácil de desplegar con el backend |
| Pruebas | **Node `assert`** | Suficiente para la lógica de reparto; ampliable a Jest |
| Contenedores | **Docker** | Entorno reproducible y despliegue idéntico en cualquier servidor |
| Despliegue | **Render** | Despliegue desde GitHub con disco persistente y variables de entorno |
| Control de versiones | **Git y GitHub** | Ramas, Pull Requests, wiki y tags de versión |
| Diseño y documentación | **Mermaid y Markdown** | Diagramas versionados junto al texto y renderizados por GitHub |