# Diseño de vistas — Sistema de restaurante

**Versión 1.6 — 19 de noviembre de 2026**

Este documento complementa a `ARQUITECTURA.md` y `REGLAS-PROYECTO.md`.
Define **qué contiene cada pantalla** y **el sistema de diseño** que las
hace ver modernas y consistentes entre sí. No es un mockup pixel-perfect:
es la referencia que guía cómo se construye cada vista en JavaFX + CSS.

## 1. Sistema de diseño

**Librería base:** [AtlantaFX](https://github.com/mkpaz/atlantafx), tema
**PrimerLight** (inspirado en el diseño de GitHub — limpio, plano, sin
efectos anticuados). Se agrega como dependencia Maven
(`io.github.mkpaz:atlantafx-base`) y se aplica una vez en `App.java`
sobre toda la aplicación; las pantallas heredan el tema automáticamente,
no hay que estilizar cada control a mano.

**Paleta de color (según PrimerLight):**

| Uso | Color | Ejemplo |
|---|---|---|
| Acento principal (botones primarios, enlaces) | Azul (`#0969DA` aprox.) | "Enviar a cocina", "Cobrar" |
| Éxito | Verde | Mesa `LIBRE`, pago confirmado |
| Advertencia | Amarillo/ámbar | Stock bajo, comanda pendiente de imprimir |
| Peligro | Rojo | Mesa `OCUPADA`, anular factura, cancelar pedido |
| Neutral | Grises | Texto secundario, bordes, fondos de tarjeta |

**Tipografía:** la fuente del sistema (Segoe UI / San Francisco / Inter,
según el SO) en dos pesos únicamente — regular para texto, semibold para
títulos y montos. Tamaños: 22px para título de pantalla, 16px para
texto normal, 13px para texto secundario/ayuda.

**Botones — tres variantes, sin inventar más:**
- **Primario** (`Button` con estilo `ACCENT` de AtlantaFX): una sola acción principal por pantalla (ej. "Cobrar", "Enviar a cocina", "Guardar").
- **Secundario** (`Button` estilo `FLAT` o con borde): acciones alternativas (ej. "Cancelar", "Volver").
- **Peligro** (`Button` estilo `DANGER` si el tema lo soporta, o rojo aplicado por CSS): acciones destructivas (ej. "Anular factura", "Cancelar pedido").
- Bordes redondeados (`-fx-background-radius: 6px`), tamaño mínimo de toque 40px de alto — importante porque se usa en una pantalla táctil o con mouse rápido en un ambiente de restaurante, no un formulario de oficina.

**Tarjetas y contenedores:** fondo blanco, borde sutil de 1px, esquinas
redondeadas de 8-12px, sin sombras pronunciadas — plano, no
`skeuomorphic`.

**Estados de mesa (código de color en el mapa de mesas):**
- `LIBRE` → verde
- `OCUPADA` → rojo/coral
- `RESERVADA` → amarillo/ámbar

## 2. Pantallas — Fase 1 (MVP)

### 2.1 Login
Pantalla simple y centrada: logo/nombre del restaurante (desde
`ConfiguracionRestaurante`), campo de usuario, campo de contraseña,
botón primario "Iniciar sesión". Sin selector de rol — el rol lo
determina el usuario que inicia sesión.

### 2.2 Mapa de mesas (pantalla principal)
Cuadrícula de tarjetas, una por `Mesa`, mostrando el número y coloreada
según su `estado` (verde/rojo/ámbar de la sección 1). Tocar una mesa
`LIBRE` abre un pedido nuevo; tocar una `OCUPADA` abre el pedido activo
de esa mesa. El mesero y el administrador abren pedidos; el cajero solo consulta: al tocar una mesa ocupada ve su cuenta en solo lectura, con el botón "Cobrar cuenta", y las mesas libres no se pueden abrir. La navegación general (ver 2.10) vive en una barra lateral.
A partir de la Fase 2, una mesa se muestra en ámbar (`RESERVADA`)
automáticamente dentro de la ventana de tiempo de su reserva (ver
`ARQUITECTURA.md`); al tocarla se ofrece "Atender reserva", o "Sentar sin
reserva" con una advertencia que el empleado debe confirmar. En la Fase 1
solo existen verde y rojo.

### 2.3 Pedido (crear / agregar productos)
Lista de productos del menú a la izquierda (agrupados por categoría, con
buscador), y a la derecha el detalle del pedido actual con cantidad y
subtotal por línea. Al tocar una línea del pedido, se abre un pequeño
panel con los ingredientes de la receta de ese producto como checkboxes
marcados por defecto — desmarcar uno lo excluye ("sin cebolla"); no hay
forma de agregar ingredientes nuevos, ni el precio de la línea cambia al
desmarcar. A partir de la Fase 2, los combos aparecen como tarjetas en una categoría "Combos": al tocar uno se abre un panel donde se elige una opción en cada grupo (por ejemplo la bebida) y se pueden desmarcar ingredientes de cada producto, con el mismo criterio. Las líneas ya enviadas a cocina se muestran bloqueadas (en gris, con un
icono de candado, agrupadas por comanda) y no se pueden editar; las líneas
nuevas aparecen como borradores editables. Botón primario grande "Enviar a
cocina" fijo en la parte inferior, habilitado solo si hay líneas borrador. Si algún ingrediente quedaría sin stock, aparece un aviso con la lista de ingredientes y dos botones: "Enviar de todos modos" y "Volver" (las líneas siguen como borradores).
Si el cliente pide algo más después de enviar, simplemente se agregan
líneas nuevas y se vuelve a enviar (ver la regla de líneas inmutables en
`REGLAS-PROYECTO.md`). En la Fase 1, mientras la cuenta tenga una factura abierta no se agregan líneas; el cajero o el administrador descartan esa factura con el botón "Deshacer factura" (ver 2.5) para poder agregar algo. Desde la Fase 2 se pueden agregar líneas hasta que la cuenta se cierre. Mientras la cuenta no tenga líneas enviadas, un botón
secundario "Descartar pedido" permite corregir una mesa abierta por error
(pasa a `CANCELADO` y libera la mesa). Cuando hay líneas enviadas, el mesero ve un botón secundario "Imprimir pre-cuenta", que imprime un resumen no fiscal del total para que el cliente pague en caja (no crea la factura ni cambia el pedido). El botón "Cobrar cuenta", que abre la pantalla de Cobro (2.5), aparece solo para el cajero y el administrador; el cajero ve esta pantalla en solo lectura, sin menú de productos ni forma de agregar líneas.

### 2.4 Comandas pendientes (respaldo de impresión)
Lista simple de comandas en estado `fallida`, con botón secundario
"Reimprimir" por cada una. Solo debería tener contenido cuando algo
salió mal — en el flujo normal, esta pantalla está vacía.

### 2.5 Cobro / Facturación (cajero y administrador)
Resumen del pedido con el subtotal, el descuento, el impuesto, la propina y
el total. En la Fase 1 hay una sola factura por pedido; a partir de la Fase 2
hay un botón "Dividir cuenta" que abre el modal descrito abajo, y un campo de propina. Cada factura se cubre con uno o más pagos (botón "+ Agregar
pago" para el caso mixto). Cada pago lleva un selector de caja (solo lista
cajas con un `CierreCaja` de turno `abierto` — ver 2.8; si no hay ninguna, el
cobro queda deshabilitado con un mensaje para abrir una caja primero), un
selector de método (Efectivo, Tarjeta o Transferencia — estos dos últimos solo
se reportan, el sistema no los procesa) y el monto; para efectivo, además, un
campo de monto recibido con el cambio calculado automáticamente y mostrado en
grande. Botón primario "Cobrar e imprimir tiquete", deshabilitado hasta que la
suma de los pagos cuadre con el total. A partir de la Fase 2, los descuentos de las promociones vigentes se calculan solos y aparecen como líneas de la factura (por ejemplo "Promo 2x1: −$18.000"); el cajero los ve pero no puede cambiarlos. Solo el administrador ve el botón "Agregar descuento" (manual o cortesía, con motivo obligatorio) mientras la factura esté abierta.

Mientras la factura esté abierta y sin ningún pago, un botón secundario
"Deshacer factura" (disponible para el cajero y el administrador) la descarta y devuelve
la cuenta a edición.

**Dividir cuenta (Fase 2):** un modal con las líneas y sus cantidades sin
asignar a la izquierda y, a la derecha, las cuentas que se vayan creando;
botones para pasar una unidad o una línea entera de un lado al otro. Cada
cuenta termina en su propia factura, que se cobra con el flujo normal y puede
cobrarse en un momento distinto mientras la cuenta siga abierta. No hay
división en partes iguales ni de platos compartidos.

### 2.6 Consulta de facturas (cajero y administrador)
Tabla con filtros (fecha, mesa, empleado, estado) arriba, resultados
abajo. Cada fila tiene acciones secundarias "Ver" y "Reimprimir". (Desde la Fase 2, el administrador ve además "Anular" en las facturas de una caja aún abierta.)

### 2.7 (Admin) Gestión de productos, mesas, empleados, ingredientes y cajas
Cinco pantallas de estructura similar: tabla con los registros
existentes y botón primario "+ Nuevo" que abre un formulario modal
simple. La acción secundaria por fila es **"Desactivar"**, no
"Eliminar" — `Producto`, `Mesa`, `Empleado`, `Caja` e `Ingrediente` nunca se borran físicamente si ya tienen historial asociado (`activo`/`activa`); solo dejan de aparecer en las pantallas operativas. En el formulario de
empleado, el administrador define directamente el usuario y la
contraseña (sin invitación por correo ni autoservicio) — el empleado la
recibe verbalmente o por escrito de manera externa al sistema. El
formulario de producto incluye una sección para armar su receta: lista
de ingredientes ya creados con un campo de cantidad requerida por cada
uno (`ProductoIngrediente`), con un botón "+ Nuevo ingrediente"
accesible desde ahí mismo para no obligar a salir del formulario. En la tabla de ingredientes, un stock negativo se muestra en rojo.

### 2.8 (Cajero/Admin) Apertura y cierre de caja
Si el empleado va a cobrar y no hay ninguna caja con turno abierto, el
sistema lo dirige primero a un formulario simple: seleccionar la `Caja` y
declarar el `monto_inicial` (fondo). Sin esta apertura, el selector de caja
en la pantalla de Cobro (2.5) no muestra opciones.

Al final del turno, un formulario de cierre pide el efectivo contado y
muestra la diferencia calculada (verde si sobra, rojo si falta) antes de
confirmar. El cierre también muestra, solo como información, los totales
reportados con tarjeta y con transferencia. El administrador también puede
cerrar una caja que dejó abierta otro empleado.

### 2.9 (Admin) Configuración del restaurante
Formulario único (no lista): nombre, NIT, dirección, teléfono, tipo y
porcentaje de impuesto (y, desde la Fase 2, la ventana de tiempo de las reservas). Botón primario "Guardar cambios".

### 2.10 Navegación general
Barra lateral fija, con las secciones según el rol. El **mesero** ve **Mesas**
y **Comandas pendientes**, que muestra un indicador ámbar con el número de
comandas fallidas cuando hay alguna. El **cajero** ve **Mesas** (solo para
consultar cuentas), **Facturas** y **Caja**. El **administrador** ve todo, más
una sección **Administración** (productos, mesas, empleados, ingredientes,
cajas y configuración). En la parte inferior de la barra, el nombre del
empleado activo y el botón "Cerrar sesión". Ocultar secciones según el rol es
solo comodidad: el `service` valida el rol de todos modos. En la Fase 2 se
suma **Reservas** para el mesero y el administrador, y **Auditoría** y
**Cierre del día** para el administrador.

## 3. Pantallas — Fase 2 (se detallan al llegar a esa fase)

- Reservas (calendario/lista de reservas por mesa)
- Pedidos para llevar (mesero, cajero y administrador): un panel "Para llevar" dentro de Mesas con la lista de pedidos activos (número de turno, cliente, hora de recogida, total, cobrado o por cobrar, enviado o por enviar) y el botón "Nuevo pedido para llevar", que pide nombre, teléfono y hora de recogida y abre la pantalla de pedido sin mesa; el cajero los ve y los cobra, pero no los crea
- Cierre general del día (administrador): consolida los cierres de turno de todas las cajas
- Gestión de promociones (admin): tipo, valor, alcance (producto, combo o cuenta) y vigencia (fechas, días de la semana y horario)
- Gestión de combos (admin): nombre, precio y grupos (por ejemplo Hamburguesa, Acompañante y Bebida), cada uno con su cantidad y los productos entre los que se elige; el formulario muestra el ahorro frente a comprar por separado y la receta de inventario resultante, solo para revisar; la composición de un combo con ventas no se edita, se crea uno nuevo
- Pantalla de inventario avanzada (movimientos, ajustes, alertas de bajo stock — el catálogo básico ya es de Fase 1)
- Cancelaciones y anulaciones (modal sobre las pantallas existentes, no una pantalla nueva): solo para el administrador, pide motivo obligatorio, la cantidad a cancelar y, por cada línea, "¿ya se preparó? Sí / No"; las líneas canceladas se muestran tachadas. La anulación de una factura la ofrece solo al administrador la consulta de facturas (2.6), únicamente en facturas de una caja aún abierta, y también pide motivo obligatorio
- Registro de gastos operativos (admin), necesario para las devoluciones posteriores al cierre
- Consulta de auditoría (admin): tabla con filtros por fecha, empleado, entidad afectada y tipo de acción

## 4. Pantallas — Fase 3 (se detallan al llegar a esa fase)

- Reportes (paneles con métricas y gráficos: ventas, productos más vendidos, empleados, mesas, horarios, inventario, ingresos/gastos/ganancias)

## 5. Nota sobre fidelidad de los bocetos

Durante el diseño se hicieron bocetos en HTML del mapa de mesas y de la
pantalla de pedido para acordar la estructura y el estilo; no forman parte de
este repositorio y no son el JavaFX final. Cuando se construyan las vistas
reales en FXML + AtlantaFX, el resultado será visualmente similar pero con las
particularidades propias de los controles nativos de JavaFX.
