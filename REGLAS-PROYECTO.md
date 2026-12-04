# Reglas del proyecto — Sistema de restaurante

**Versión 1.6 — 19 de noviembre de 2026**

Este archivo define las restricciones y convenciones que la IA (y cualquier
desarrollador) debe respetar al generar o modificar código en este proyecto.
Súbelo a un Proyecto de Claude (o pégalo al inicio de una conversación) para
que las respuestas sean consistentes con esta arquitectura.

## 1. Stack tecnológico

- **Lenguaje**: Java 21 (LTS)
- **Interfaz gráfica**: JavaFX 21
- **Gestor de dependencias/build**: Maven
- **Base de datos**: MySQL 8
- **Acceso a datos**: JDBC puro con `PreparedStatement` (sin ORM por ahora,
  para aprender el flujo completo antes de introducir JPA/Hibernate)

## 2. Módulos del sistema

1. Mesas, pedidos (de mesa y para llevar) y reservas
2. Menú, precios, promociones y combos
3. Empleados y sesión (login por rol: administrador, cajero, mesero)
4. Comandas de cocina (impresión), pre-cuenta y facturación/pagos (con división de cuenta)
5. Cajas (apertura y cierre de caja)
6. Inventario por ingrediente
7. Configuración del restaurante (datos fiscales, impuesto)
8. Gastos y reportes
9. Auditoría

El detalle de cada módulo y en qué fase se construye vive en
`ARQUITECTURA.md` — este archivo no debe repetir ese detalle, solo
reflejar la lista vigente. Cualquier módulo nuevo debe encajar en la
arquitectura en capas descrita abajo, no crear excepciones.

## 3. Arquitectura: capas obligatorias

```
Presentación (JavaFX)
        ↓
Lógica de negocio (Service)
        ↓
Acceso a datos (DAO)
        ↓
Base de datos (MySQL)
```

Reglas estrictas:

- Los **controladores JavaFX** (`*Controller.java`) solo manejan eventos de
  UI y llaman a la capa de servicio. **Nunca** contienen SQL ni reglas de
  negocio.
- La **capa de servicio** (`*Service.java`) contiene las reglas del negocio
  (ej. "no se puede facturar una mesa sin pedidos", "una caja no puede tener dos turnos de caja abiertos a la vez"). No conoce JavaFX ni SQL directamente.
- La **capa DAO** (`*Dao.java`) es la única que ejecuta SQL. Siempre usa
  `PreparedStatement`, nunca concatena strings para construir queries.
- Los **modelos** (`*.java` en `model/`) son clases simples (POJOs) sin
  lógica de negocio ni de acceso a datos.

**Componentes transversales** (no pertenecen a una sola capa):

- **Sesión** (`session/`): guarda el usuario y rol autenticado durante la
  ejecución. La presentación la consulta para mostrar/ocultar
  pantallas; el servicio también valida el rol antes de operaciones
  sensibles (nunca confiar solo en que la UI ocultó un botón).
- **Impresión** (`printing/`): interfaces `ComandaPrinter` y
  `TiquetePrinter`, con una implementación simulada (archivo/consola)
  mientras no haya impresora física. El resto del sistema depende de la
  interfaz, nunca de la implementación concreta.

**Regla de negocio obligatoria:** el `Pedido` es la cuenta de la mesa y una
mesa tiene como máximo uno activo (`ABIERTO` o `FACTURADO`). Una línea de
`DetallePedido` con `comanda_id` (ya enviada a cocina) es **inmutable**: el
`service` no permite editarla ni quitarla; solo se puede cancelar siguiendo la regla de cancelaciones más abajo. Las líneas sin
`comanda_id` (borradores) sí se pueden editar y quitar. En la Fase 1, un pedido con una factura abierta no admite líneas nuevas; desde la Fase 2, un pedido admite líneas nuevas hasta que esté `CERRADO` o `CANCELADO`. No implementar un método
`actualizarLineaEnviada` ni similar.

**Regla de negocio obligatoria:** "Enviar a cocina" es una sola transacción
de base de datos: crear la `Comanda`, asignar su `comanda_id` a las líneas
borrador y descontar el inventario se confirman juntos o no se confirma
nada. La impresión se intenta **después** del commit; si falla, la comanda
queda `fallida` y no se deshace nada. Sin líneas borrador, el envío se rechaza. El envío **nunca** se rechaza por
falta de stock: antes de enviar, el `service` devuelve la lista de
ingredientes que quedarían en negativo para que la presentación advierta al
empleado, que decide si envía de todos modos o cancela el envío.

**Regla de negocio obligatoria:** el `service` de pagos rechaza cualquier `Pago`
(efectivo, tarjeta o transferencia) si la `Caja` indicada no tiene un
`CierreCaja` de tipo `turno` en estado `abierto` con su `monto_inicial` ya
declarado. Una misma `Caja` no puede tener dos `CierreCaja` tipo `turno`
abiertos a la vez. Solo el rol `ADMINISTRADOR` puede cerrar un `CierreCaja`
abierto por otro empleado; el sistema siempre registra quién abrió
(`empleado_apertura_id`) y quién cerró (`empleado_cierre_id`).

**Regla de negocio obligatoria:** el `service` de empleados **no expone
ningún método** para que un empleado cambie su propia contraseña. Solo el
rol `ADMINISTRADOR` puede crear cuentas y definir o restablecer contraseñas,
desde la pantalla de gestión de empleados y sobre cualquier cuenta. No
implementar una pantalla ni un método `cambiarMiContrasena` ni similar.
Además, el `service` rechaza desactivar al último `ADMINISTRADOR` activo ni cambiarle el rol.

**Regla de negocio obligatoria:** todo método del `service` que cambie una
entidad dentro del alcance de auditoría definido en `ARQUITECTURA.md`
(cambios administrativos y acciones operativas sensibles) debe insertar un
registro en `Auditoria` (empleado, entidad, acción, detalle, fecha) **en la
misma transacción** que el cambio, desde la Fase 1. Los cambios a recetas y a los grupos y opciones de un combo se registran sobre el producto o combo dueño. No implementar el cambio sin la
auditoría "para después". El campo `detalle` nunca incluye contraseñas ni
hashes.

**Regla de negocio obligatoria:** el `service` de pedidos valida que
todo `ingrediente_id` en `DetallePedidoIngredienteExcluido` pertenezca a
la receta (`ProductoIngrediente`) de su `producto_id` (el de la línea o, en un
combo, uno de los productos elegidos) — rechazar si no. `DetallePedido.precio_unitario` nunca se recalcula por
exclusiones. El cálculo de descuento de inventario y de
`costo_unitario_estimado` siempre debe restar los ingredientes excluidos
de la receta completa, no solo sumarlos aparte.

**Regla de negocio obligatoria:** toda fila de `DetallePedido` debe
tener **exactamente uno** de `producto_id` o `combo_id` (nunca ambos,
nunca ninguno) — el `service` lo valida antes de guardar. Una línea de combo exige una fila de `DetallePedidoSeleccion` por cada
`ComboGrupo` del combo, con un `producto_id` que sea una de sus opciones activas. El inventario, el costo y los reportes por producto de un combo se derivan de esas selecciones y de las recetas de los productos elegidos, nunca de una receta propia del combo. Un combo que ya tiene ventas no cambia su composición: se crea uno nuevo.

**Regla de negocio obligatoria:** la columna `Mesa.estado` guarda solo
`LIBRE` u `OCUPADA`. `RESERVADA` se calcula en el `service` al consultar la
mesa (reserva `CONFIRMADA` dentro de la ventana configurada en
`ConfiguracionRestaurante`) y nunca se persiste. Sentar a un cliente en una
mesa que se muestra `RESERVADA` devuelve una advertencia, no un error.

**Regla de negocio obligatoria:** un pedido sin líneas enviadas lo pueden descartar
el mesero o el administrador (pasa a `CANCELADO` y libera la mesa). Cancelar un pedido o
una línea que ya tiene `comanda_id` solo lo permite el rol `ADMINISTRADOR`, con motivo obligatorio.
Una línea enviada nunca se borra: se incrementa `cantidad_cancelada`. Cada
cancelación exige indicar si ya se preparó (`merma`, sin tocar el stock) o
no (`devolucion`, que suma el stock), imprime una `Comanda` de tipo
`cancelacion` y se audita en la misma transacción. Un pedido `FACTURADO` no
se cancela: primero se anulan sus facturas.

**Regla de negocio obligatoria:** solo el rol `ADMINISTRADOR` puede anular una
`Factura`, con motivo obligatorio y solo mientras todos los `CierreCaja` de
sus `Pago` sigan `abierto`. Anular nunca borra ni modifica `Pago` ni
`FacturaDetalle`: la factura pasa a `ANULADA`, el `Pedido` vuelve a
`FACTURADO` y la mesa a `OCUPADA` (se rechaza si la mesa ya tiene otro pedido
activo). Los totales de caja y los reportes consideran únicamente los `Pago`
de facturas `CERRADA`. Anular no toca el inventario, y se audita en la misma
transacción.

**Regla de negocio obligatoria (Fase 2):** las promociones del catálogo las
aplica automáticamente el `service` de facturación al generar la factura, con
las reglas de vigencia y alcance definidas en `ARQUITECTURA.md` (la vigencia de
producto y combo se evalúa con `Comanda.fecha_creacion` de la línea). Solo el
`ADMINISTRADOR` crea o edita `Promocion` y crea `PromocionAplicada` manuales
(`promocion_id` vacío, con motivo obligatorio y `empleado_id`), y solo mientras
la factura esté `ABIERTA`. Un `MESERO` nunca crea, modifica ni elimina una
`Promocion` ni una `PromocionAplicada`. `Factura.descuento_total` siempre es la
suma de los `monto_descontado` de sus `PromocionAplicada`, nunca excede el
subtotal, y todo descuento manual se audita (acción `descontar`).

**Regla de negocio obligatoria:** el `service` de facturación valida que la
suma de `FacturaDetalle.cantidad` de cada línea, en facturas no `ANULADA`,
nunca exceda `cantidad − cantidad_cancelada`. Por eso una línea no puede
cancelarse más allá de su cantidad aún no facturada.

**Regla de negocio obligatoria:** solo los roles `CAJERO` y `ADMINISTRADOR`
pueden registrar un `Pago`, generar una `Factura`, descartar una factura
abierta, abrir o cerrar su propia caja y consultar facturas. Un `MESERO` nunca
puede: el `service` lo rechaza aunque la pantalla no se lo muestre. El mesero
y el cajero nunca crean ni modifican descuentos. La atribución de ventas y
propinas por empleado usa `Pedido.empleado_id` (el mesero que tomó el
pedido), no `Factura.empleado_id` (quien cobró). La pre-cuenta no crea ni
modifica ninguna factura ni el estado del pedido, y la puede imprimir el
mesero, el cajero y el administrador.

**Regla de negocio obligatoria:** `Pedido.tipo` define las reglas del pedido.
`MESA` exige `mesa_id` y admite una sola cuenta activa por mesa; `PARA_LLEVAR`
no tiene mesa, exige `cliente_nombre` y recibe un `numero_llevar` consecutivo
por día, asignado en la misma transacción que crea el pedido y protegido con
una restricción única por día y número. `mesa_id` debe estar lleno si y solo
si el tipo es `MESA` (validarlo en el `service` y con un `CHECK`). El `MESERO`
y el `ADMINISTRADOR` crean pedidos para llevar; el `CAJERO` solo los ve y los
cobra. Solo en un pedido `PARA_LLEVAR` se pueden facturar líneas que aún no se
enviaron a cocina; el pedido pasa a `CERRADO` cuando toda su cantidad efectiva
está facturada y todas sus líneas están enviadas.

## 4. Estructura de carpetas

```
restaurante/
├── pom.xml
├── REGLAS-PROYECTO.md
├── ARQUITECTURA.md
├── DISENO-VISTAS.md
└── src/
    └── main/
        ├── java/
        │   └── com/turestaurante/
        │       ├── App.java                  (punto de entrada JavaFX)
        │       ├── model/                     (POJOs: Mesa, Reserva, Pedido, DetallePedido,
        │       │                                DetallePedidoIngredienteExcluido, Comanda,
        │       │                                Producto, Promocion, PromocionAplicada, Combo,
        │       │                                ComboGrupo, ComboOpcion, DetallePedidoSeleccion, Factura,
        │       │                                FacturaDetalle, Pago, Caja, CierreCaja, Ingrediente,
        │       │                                ProductoIngrediente, MovimientoInventario, Empleado,
        │       │                                Gasto, ConfiguracionRestaurante, Auditoria)
        │       ├── dao/                       (interfaces + implementaciones JDBC)
        │       │   ├── MesaDao.java
        │       │   ├── PedidoDao.java
        │       │   └── ...
        │       ├── service/                   (lógica de negocio)
        │       │   ├── PedidoService.java
        │       │   └── ...
        │       ├── controller/                (controladores JavaFX, uno por vista FXML)
        │       │   ├── MesasController.java
        │       │   └── ...
        │       ├── session/                    (usuario y rol autenticado)
        │       │   └── Sesion.java
        │       ├── printing/                    (impresión de comandas/tiquetes)
        │       │   ├── ComandaPrinter.java       (interfaz)
        │       │   ├── ComandaPrinterSimulado.java
        │       │   ├── TiquetePrinter.java        (interfaz)
        │       │   └── TiquetePrinterSimulado.java
        │       └── util/                      (conexión a BD, utilidades)
        │           └── ConexionBD.java
        └── resources/
            └── com/turestaurante/
                ├── fxml/                       (archivos .fxml, uno por pantalla)
                ├── css/                         (estilos)
                └── db/
                    └── schema.sql               (script de creación de la base de datos)
```

## 5. Convenciones de nombres

- Paquetes: minúsculas, sin guiones (`com.turestaurante.dao`)
- Clases e interfaces: `PascalCase` (`PedidoService`, `MesaDao`)
- Métodos y variables: `camelCase` (`obtenerPedidosActivos`)
- Tablas SQL: `snake_case` en plural (`pedidos`, `detalles_pedido`)
- Columnas SQL: `snake_case`, con las claves foráneas como `<entidad>_id` (`fecha_creacion`, `empleado_id`) — igual que en `ARQUITECTURA.md`
- Constantes: `MAYUSCULAS_CON_GUION_BAJO`
- **Estados como enums, nunca strings sueltos:** todo valor enumerado
  listado en el catálogo de enums de `ARQUITECTURA.md` (sección 6) se
  modela como un `enum` de Java en `model/`, no como `String` — así el
  compilador impide escribir un valor que no existe. Los nombres de las
  constantes van en `MAYUSCULAS` y deben ser identificadores válidos de
  Java (por ejemplo, la promoción "2x1" se implementa como `DOS_POR_UNO`,
  porque un identificador no puede empezar con un número).

## 6. Reglas de base de datos

- Toda tabla tiene clave primaria `id` autoincremental, salvo dos excepciones
  documentadas en `ARQUITECTURA.md`: las tablas de relación
  (`ProductoIngrediente`, `ComboOpcion`, `FacturaDetalle`,
  `DetallePedidoSeleccion`, `DetallePedidoIngredienteExcluido`) usan clave primaria
  compuesta por sus claves foráneas, y `ConfiguracionRestaurante` es una
  sola fila con `id` fijo en 1.
- **Los registros con historial no se borran, se desactivan:** `Producto`,
  `Mesa`, `Empleado`, `Caja`, `Ingrediente`, `Combo` y `Promocion` llevan un
  campo `activo`/`activa`. Las pantallas operativas solo muestran los
  activos, y el borrado físico queda prohibido si existe cualquier
  referencia histórica. La única excepción es una `Factura` `ABIERTA` sin ningún `Pago` (un borrador), que el cajero o el administrador pueden descartar y se elimina junto con sus `FacturaDetalle` y `PromocionAplicada`.
- **`Ingrediente.stock_actual` solo cambia mediante un
  `MovimientoInventario`.** Ningún método de DAO o service actualiza el
  stock directamente sin registrar el movimiento correspondiente en la
  misma transacción. La columna admite valores negativos (`DECIMAL(12,3)`
  con signo y sin `CHECK (stock_actual >= 0)`), y el descuento se hace con un
  `UPDATE ... SET stock_actual = stock_actual - ?` atómico, nunca leyendo el
  valor, restando en Java y guardando.
- **Dinero y cantidades nunca como `float`/`double`:** se manejan como
  `BigDecimal` en Java y `DECIMAL` en MySQL, con esta precisión: montos
  (precios, totales, impuestos, pagos, gastos) `DECIMAL(12,2)`; costos
  unitarios y `costo_promedio` `DECIMAL(14,4)` (el promedio ponderado pierde
  exactitud si se redondea a centavos en cada compra); cantidades de
  ingredientes `DECIMAL(12,3)`; porcentajes `DECIMAL(5,2)`. Los errores de
  redondeo de punto flotante se acumulan y descuadran el cierre de caja.
- Las relaciones usan claves foráneas explícitas con `ON DELETE`/`ON UPDATE`
  definidos a propósito (no dejar el comportamiento por defecto sin pensarlo).
- Nunca concatenar valores de usuario en una consulta SQL (prevención de
  inyección SQL) — siempre `PreparedStatement` con parámetros `?`.
- Los cambios al esquema se documentan en `src/main/resources/.../db/schema.sql`.
- Las contraseñas de `Empleado` se guardan con hash (BCrypt), **nunca**
  en texto plano ni con hashes reversibles.
- Los campos "snapshot" (`Factura.porcentaje_impuesto`,
  `DetallePedido.costo_unitario_estimado`, y en general cualquier campo
  documentado como copia de un valor de configuración al momento del
  registro) **no se recalculan retroactivamente**. Un cambio futuro en
  la configuración nunca debe alterar un registro histórico ya guardado.

## 7. Dependencias permitidas en `pom.xml`

- `org.openjfx:javafx-*` (controls, fxml)
- `mysql:mysql-connector-j` (driver JDBC)
- `io.github.mkpaz:atlantafx-base` (tema visual moderno, tema `PrimerLight` por defecto — ver `DISENO-VISTAS.md`)
- Una librería de BCrypt para el hash de contraseñas (por ejemplo `at.favre.lib:bcrypt`) — requerida por la regla de la sección 6; no implementar hashing a mano
- `org.junit.jupiter:*` (pruebas, cuando se agreguen)

No agregar librerías adicionales (ORMs, frameworks de inyección de
dependencias, etc.) sin discutirlo explícitamente primero — el objetivo es
aprender los fundamentos antes de automatizarlos.

## 8. Qué pedirle a la IA en cada etapa

- Al pedir código nuevo, indicar siempre en qué capa va (DAO, service,
  controller) para que respete la separación.
- Al pedir revisión, pegar el código actual y pedir que se valide contra
  este archivo, no que se reescriba desde cero.
- Preguntar siempre el "por qué" de una sugerencia de diseño, no solo
  aceptar el código.

## 9. Mantener sincronizado con `ARQUITECTURA.md`

Este archivo describe **cómo escribir el código**; `ARQUITECTURA.md`
describe **qué se está construyendo y por qué**. Cuando `ARQUITECTURA.md`
cambie (nuevo módulo, nueva entidad, nueva decisión de diseño), este
archivo debe revisarse en la misma sesión para reflejar el cambio en la
estructura de carpetas, convenciones o reglas de negocio que correspondan
— no esperar a que la desincronización cause un error de código. Cada cambio de diseño se registra además en la sección 11 de `ARQUITECTURA.md` (control de cambios).
