# 2. Historias de usuario

Formato: **Como** [rol] **quiero** [acción] **para** [beneficio].
Prioridad según MoSCoW (Must, Should, Could). Estado: ✅ implementada en `v0.1.0` · ⏳ pendiente.

## Resumen
| ID | Historia | Prioridad | Estado |
|---|---|---|---|
| HU-01 | Registrarme | Must | ✅ |
| HU-02 | Iniciar sesión | Must | ✅ |
| HU-03 | Crear un grupo | Must | ✅ |
| HU-04 | Invitar miembros | Must | ✅ |
| HU-05 | Registrar un gasto equitativo | Must | ✅ |
| HU-06 | Ver balances | Must | ✅ |
| HU-07 | Ver cómo saldar las deudas | Must | ✅ |
| HU-08 | Marcar un pago como realizado | Must | ✅ |
| HU-09 | Eliminar un gasto | Should | ✅ |
| HU-10 | Cerrar sesión | Should | ✅ |
| HU-11 | Iniciar sesión con Google | Should | ⏳ |
| HU-12 | Dividir un gasto de forma desigual | Should | ⏳ |
| HU-13 | Editar un gasto | Should | ⏳ |
| HU-14 | Categorizar gastos | Could | ⏳ |
| HU-15 | Exportar el historial | Could | ⏳ |
| HU-16 | Recibir notificaciones | Could | ⏳ |

---

### HU-01 · Registrarme
**Como** visitante **quiero** crear una cuenta con mi nombre, correo y contraseña **para** poder usar la plataforma con mis datos.
**Criterios de aceptación**
- Dado que completo nombre, un correo no registrado y una contraseña de 6 o más caracteres, cuando envío el formulario, entonces se crea mi cuenta y entro a "Mis grupos".
- Dado que el correo ya existe, cuando intento registrarme, entonces veo el mensaje "Ese correo ya está registrado".
- Dado que dejo campos vacíos o la contraseña es corta, entonces veo un mensaje de error y no se crea la cuenta.

### HU-02 · Iniciar sesión
**Como** usuario registrado **quiero** iniciar sesión con mi correo y contraseña **para** acceder a mis grupos y gastos.
- Dado que ingreso credenciales correctas, entonces accedo a "Mis grupos".
- Dado que las credenciales son incorrectas, entonces veo "Correo o contraseña incorrectos" sin indicar cuál falló.
- Dado que mi sesión expiró, cuando uso la aplicación, entonces se me pide iniciar sesión de nuevo.

### HU-03 · Crear un grupo
**Como** usuario **quiero** crear un grupo con un nombre **para** organizar los gastos de un conjunto de personas.
- Dado que escribo un nombre, cuando pulso "Crear grupo", entonces el grupo se crea y yo quedo como miembro.
- Dado que dejo el nombre vacío, entonces veo un mensaje y no se crea el grupo.
- Dado que tengo grupos, entonces los veo listados en "Mis grupos".

### HU-04 · Invitar miembros
**Como** miembro de un grupo **quiero** agregar a otra persona por su correo **para** que participe en los gastos compartidos.
- Dado que el correo pertenece a un usuario registrado, entonces pasa a ser miembro del grupo.
- Dado que el correo no está registrado, entonces veo un mensaje indicando que la persona debe registrarse primero.
- Dado que no pertenezco al grupo, entonces no puedo agregar miembros ni ver su información.

### HU-05 · Registrar un gasto equitativo
**Como** miembro **quiero** registrar un gasto indicando descripción, monto, quién pagó y entre quiénes se divide **para** que cada uno sepa cuánto le corresponde.
- Dado que ingreso datos válidos, entonces el gasto se divide en partes iguales entre los participantes seleccionados.
- Dado que el monto no se divide exacto, entonces los centavos sobrantes se reparten y la suma de las partes es igual al monto total.
- Dado que el monto es 0 o negativo, o no hay participantes, entonces veo un mensaje de error.

### HU-06 · Ver balances
**Como** miembro **quiero** ver cuánto debe o le deben a cada integrante **para** conocer la situación del grupo en cualquier momento.
- Dado que hay gastos, entonces cada miembro muestra "le deben" (positivo) o "debe" (negativo) con su monto.
- Dado que se registra un gasto o un pago, entonces los balances se actualizan al instante.
- Dado que se suman los balances de todos los miembros, entonces el total es cero.

### HU-07 · Ver cómo saldar las deudas
**Como** miembro **quiero** ver una lista de pagos sugeridos **para** saldar todas las cuentas con el menor número de transferencias.
- Dado que hay deudas, entonces se listan los pagos "A paga a B: monto".
- Dado que todas las cuentas están en cero, entonces veo "Todo está saldado".
- Dado que aplico todos los pagos sugeridos, entonces todos los balances quedan en cero.

### HU-08 · Marcar un pago como realizado
**Como** deudor **quiero** registrar que ya pagué una deuda **para** que el balance del grupo se actualice.
- Dado que soy quien debe, entonces veo el botón "Marcar pagado" en mi pago sugerido.
- Dado que lo pulso, entonces se registra el pago y los balances cambian.
- Dado que el destinatario no es miembro del grupo, entonces el pago se rechaza.

### HU-09 · Eliminar un gasto
**Como** miembro **quiero** eliminar un gasto registrado por error **para** corregir las cuentas.
- Dado que pulso eliminar, entonces se me pide confirmación.
- Dado que confirmo, entonces el gasto y su reparto desaparecen y los balances se recalculan.

### HU-10 · Cerrar sesión
**Como** usuario **quiero** cerrar sesión **para** proteger mi cuenta en un dispositivo compartido.
- Dado que pulso "Salir", entonces se borra mi sesión local y vuelvo a la pantalla de inicio de sesión.

### HU-11 · Iniciar sesión con Google
**Como** usuario **quiero** entrar con mi cuenta de Google **para** no tener que recordar otra contraseña.
- Dado que elijo "Continuar con Google" y autorizo, entonces entro a la aplicación con mi cuenta.
- Dado que es mi primera vez, entonces se crea mi perfil automáticamente con mi nombre y correo de Google.

### HU-12 · Dividir un gasto de forma desigual
**Como** pagador **quiero** repartir un gasto por montos o porcentajes **para** reflejar que no todos consumieron lo mismo.
- Dado que elijo montos o porcentajes, entonces la suma de las partes debe igualar el total.
- Dado que no cuadra, entonces no puedo guardar y veo cuánto falta o sobra.

### HU-13 · Editar un gasto
**Como** miembro **quiero** corregir la descripción, el monto o los participantes de un gasto **para** no tener que borrarlo y repetirlo.
- Dado que edito un gasto, entonces el reparto y los balances se recalculan.

### HU-14 · Categorizar gastos
**Como** miembro **quiero** asignar una categoría (comida, transporte, alojamiento) **para** entender en qué se va el dinero.
- Dado que elijo una categoría, entonces aparece en el listado y puedo filtrar por ella.

### HU-15 · Exportar el historial
**Como** miembro **quiero** descargar los gastos del grupo en CSV **para** guardarlos o analizarlos.
- Dado que pulso "Exportar", entonces descargo un archivo con fecha, descripción, monto y pagador.

### HU-16 · Recibir notificaciones
**Como** miembro **quiero** recibir un aviso cuando alguien agrega un gasto o un pago **para** estar al tanto sin entrar a la plataforma.
- Dado que se registra un gasto que me involucra, entonces recibo una notificación por correo.