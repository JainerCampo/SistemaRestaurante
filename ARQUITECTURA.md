# Arquitectura del sistema — POS de restaurante

**Versión 1.6 — 19 de noviembre de 2026**

Este documento complementa a `REGLAS-PROYECTO.md`. Mientras que las reglas
definen *cómo* debe verse el código, este documento explica *qué* se está
construyendo, *por qué* se tomaron ciertas decisiones, y en *qué orden* se
va a construir.

**Historial de esta versión:** se simplificó de 4 pantallas/roles (admin,
mesero, cajero, cocina) a un modelo POS tradicional de **2 pantallas**
(administrador y mesero), donde la cocina ya no tiene pantalla y recibe
las órdenes por **comanda impresa**. Desde la versión 1.4 hay un tercer
rol, el **Cajero**: la caja y el cobro son exclusivos de él y del
administrador, y el mesero no tiene acceso a ellos.

## 1. Alcance del sistema

Sistema de punto de venta (POS) para un restaurante, instalable de forma
independiente por cada establecimiento (cada restaurante tiene su propia
base de datos y su propia instalación — no es un sistema multi-tenant
compartido). Dentro de un mismo restaurante, las estaciones de mesero, caja y
administración trabajan sobre la misma base de datos.

Funcionalidades cubiertas: gestión de mesas y reservas, pedidos con
impresión de comanda para cocina, menú, promociones y descuentos,
propinas, facturación con división de cuenta e impresión de tiquete,
pagos en efectivo, tarjeta y transferencia (estas dos últimas solo reportadas), inventario por ingrediente, y reportes
operativos y financieros.

**Nota sobre "factura":** en este sistema, "factura" significa un
**tiquete tradicional de máquina registradora** (como el que emite
cualquier caja de restaurante), impreso y guardado en la base de datos —
**no** es una factura electrónica ni un PDF con validez fiscal. Si más
adelante se necesita facturación electrónica (por ejemplo, por exigencia
legal según los ingresos del restaurante), sería una funcionalidad nueva
y separada, no una variación de esta.

## 2. Decisión de arquitectura: comunicación entre estaciones

**Decisión tomada:** cada estación (mesero, cajero, admin) es una instancia de la
misma aplicación JavaFX, conectada directamente por JDBC a un único
servidor MySQL compartido en la red del restaurante.

```
   [JavaFX - Mesero]   [JavaFX - Cajero]   [JavaFX - Administrador]
           \                |                 /
            \_______________|________________/
                    JDBC (red local)
                          |
                    [ MySQL Server ]
```

**Limitaciones conocidas y aceptadas de esta decisión:**

- Las credenciales de MySQL quedan almacenadas en cada estación. Mitigación
  mínima: un usuario de MySQL con permisos limitados (no root).
- Los permisos por rol se validan en la capa de servicio de cada cliente,
  no de forma centralizada.

**Camino de evolución futura:** si el sistema crece, el siguiente paso es
introducir un servidor de aplicación con API REST entre las estaciones y
la base de datos, sin cambiar el modelo de datos.

## 3. Arquitectura en capas (por estación)

```
Presentación (JavaFX)
        ↓
Lógica de negocio (Service)
        ↓
Acceso a datos (DAO)
        ↓
Base de datos (MySQL)
```

Dos componentes transversales que no encajan en una sola capa:

- **Sesión/Auth**: guarda qué usuario inició sesión y su rol. La
  presentación consulta la sesión para mostrar/ocultar pantallas y
  botones; el servicio también valida el rol antes de operaciones
  sensibles (no confiar solo en que la UI ocultó el botón).
- **Impresión (paquete `printing/`)**: usado en tres momentos distintos —
  (1) al enviar líneas a cocina, imprime la **comanda** (ítems, mesa, hora, exclusiones de ingredientes), y al cancelar lo ya enviado imprime una comanda de cancelación; (2) al cerrar una factura, imprime el **tiquete** de cobro; (3) a pedido del mesero o del cajero, imprime la **pre-cuenta**, un resumen no fiscal para que el cliente pague en caja. Los tres casos comparten la misma capa de servicio de impresión, pero con plantillas distintas. Como depende del modelo de impresora
  térmica del restaurante, se aísla detrás de una interfaz
  (`ComandaPrinter`, `TiquetePrinter`) para poder cambiar de
  implementación sin tocar el resto del sistema.
  **Decisión:** por ahora no hay impresora física disponible, así que la
  implementación inicial de `ComandaPrinter` escribe el contenido de la
  comanda en un archivo de texto (o la consola) en vez de enviarlo a una
  impresora. El resto del sistema no se entera de este detalle — cuando
  llegue la impresora física, solo se reemplaza esta implementación por
  una que hable el protocolo ESC/POS.

## 4. Roles y permisos

| Rol | Puede |
|---|---|
| Administrador | Todo lo que pueden el mesero y el cajero, y además: administrar productos, precios, mesas, cajas, empleados (incluidas sus contraseñas), inventario, promociones, gastos y reportes; aplicar descuentos manuales y cortesías; cerrar la caja de otro empleado; hacer el **cierre general del día**; y **cancelar pedidos o líneas ya enviados a cocina** |
| Cajero | Ver las mesas, sus cuentas y los pedidos para llevar (solo lectura: no crea pedidos ni agrega líneas); imprimir la pre-cuenta; **cobrar**: generar facturas, registrar pagos de cualquier método, descartar una factura abierta sin pagos, y consultar y reimprimir facturas; abrir y cerrar **su propia** caja. **Nunca** aplica, modifica ni quita descuentos |
| Mesero | Gestionar mesas, crear/editar pedidos de mesa y **pedidos para llevar** (puede quitar líneas borrador y descartar un pedido sin líneas enviadas), enviar comanda a cocina, reimprimir comandas pendientes, reservas, e imprimir la pre-cuenta para el cliente. **Nunca** accede a la caja ni al cobro (no abre cajas, no registra pagos, no genera ni consulta facturas) y **nunca** aplica, modifica ni quita descuentos |

**El efectivo solo lo maneja quien tiene caja.** Solo el cajero y el administrador cobran y registran pagos, de cualquier método; el mesero nunca. Si un cliente paga en la mesa, el mesero lleva el dinero al cajero y es el **cajero** quien registra el pago al recibirlo: mientras el dinero no llegue, la cuenta sigue abierta, y un faltante queda trazado a esa mesa y a ese mesero en lugar de caer sobre la caja del cajero. Las ventas y las propinas por empleado se atribuyen al mesero que tomó el pedido (`Pedido.empleado_id`); `Factura.empleado_id` registra quién cobró.

Todos los roles requieren usuario y contraseña. La contraseña se guarda
con hash (ej. BCrypt), nunca en texto plano. **Solo el administrador**
crea cuentas de empleado y define o restablece su contraseña — ningún empleado tiene una opción de "cambiar mi contraseña". El administrador define o restablece contraseñas desde la pantalla de gestión de empleados, sobre cualquier cuenta; si alguien la olvida, el administrador se la restablece manualmente.

## 5. Modelo de datos (entidades principales)

**Gestión de mesas**
- `Mesa` (id, numero, capacidad, estado, activa)
  - `estado` (guardado): `LIBRE` | `OCUPADA`. `RESERVADA` **no se guarda**: es un estado calculado al mostrar la mesa (ver abajo).
  - `activa`: si el restaurante retira una mesa físicamente, se marca `activa = false` en vez de borrarla, igual que `Producto.activo` — preserva el historial de `Pedido` que la referencian
  - Transiciones guardadas: `LIBRE → OCUPADA` y `OCUPADA → LIBRE`.
  - `OCUPADA` equivale a "tiene un `Pedido` activo": la mesa pasa a `OCUPADA` al crear su `Pedido` de tipo `MESA` y vuelve a `LIBRE` cuando ese pedido pasa a `CERRADO` o `CANCELADO`.
  - **`RESERVADA` calculada por ventana de tiempo:** una mesa `LIBRE` se muestra como `RESERVADA` cuando tiene una `Reserva` en estado `CONFIRMADA` y la hora actual está dentro de la ventana que va desde `reserva_anticipacion_minutos` antes de `fecha_hora` hasta `reserva_tolerancia_minutos` después (ambos valores los configura el administrador en `ConfiguracionRestaurante`). Fuera de esa ventana la mesa sigue `LIBRE` y se puede usar normalmente; pasada la tolerancia sin que llegue el cliente, la mesa vuelve a mostrarse `LIBRE` y el personal puede cancelar la reserva. No requiere ningún proceso programado: se calcula cada vez que se consulta la mesa.
  - Sentar a un cliente sin reserva en una mesa que se muestra `RESERVADA` solo genera una **advertencia** que el empleado confirma, no un bloqueo. Al atender al cliente de la reserva, el empleado usa "Atender reserva", que abre el `Pedido` y marca la `Reserva` como `COMPLETADA`.
- `Reserva` (id, mesa_id FK, cliente_nombre, cantidad_personas, fecha_hora, estado)
  - `estado`: `CONFIRMADA` (estado inicial: el personal registra las reservas directamente, no hay solicitudes por confirmar) | `CANCELADA` | `COMPLETADA`

**Pedidos**
- `Pedido` (id, tipo [`MESA`|`PARA_LLEVAR`], mesa_id FK nullable, numero_llevar nullable, cliente_nombre nullable, cliente_telefono nullable, hora_recogida nullable, empleado_id FK, estado, motivo_cancelacion nullable, fecha_creacion)
  - `tipo = MESA`: `mesa_id` es obligatorio y rige la regla de un solo pedido activo por mesa. `tipo = PARA_LLEVAR`: `mesa_id` queda vacío, el pedido no ocupa ninguna mesa y puede haber varios activos a la vez. `mesa_id` está lleno si y solo si el tipo es `MESA`.
  - Para llevar: `cliente_nombre` es obligatorio; `cliente_telefono` y `hora_recogida` son opcionales (pedidos telefónicos). `numero_llevar` es un número consecutivo **por día** (vuelve a 1 cada día), asignado al crear el pedido dentro de la misma transacción; se imprime en la comanda y en el tiquete para que cocina y cliente se entiendan sin mesa. Es único por día entre los pedidos para llevar.
  - Un `Pedido` es **la cuenta de la mesa** durante toda su ocupación: se abre al atender una mesa `LIBRE` y se cierra cuando termina el cobro. Una mesa tiene como máximo **un** `Pedido` de tipo `MESA` activo (`ABIERTO` o `FACTURADO`) a la vez. El pedido no representa un envío a cocina — eso es la `Comanda`.
  - `estado`: `ABIERTO` (cuenta en curso: se pueden seguir agregando líneas) → `FACTURADO` (ya se generó al menos una factura vigente; ver las reglas de líneas nuevas en "División de cuenta", sección 7) → `CERRADO` (toda la cantidad efectiva de sus líneas ya está cubierta por facturas `CERRADA` y, en un pedido para llevar, todas sus líneas ya se enviaron a cocina); también `CANCELADO`
  - No incluye un estado "enviado" ni "preparado": una cuenta puede enviar a cocina varias veces (una `Comanda` por envío), y al no existir pantalla de cocina nadie actualizaría un estado de preparación.
  - **Regla de edición (por línea, no por pedido):** una línea de `DetallePedido` sin `comanda_id` es un borrador y se puede editar o quitar libremente; una vez enviada a cocina (recibe `comanda_id`) queda **bloqueada**. Lo que el cliente pida después se agrega como líneas nuevas, que viajan en la siguiente comanda con sus propios movimientos de inventario. Así nunca hay que "revertir" un descuento de inventario ya aplicado.
- `DetallePedido` (id, pedido_id FK, comanda_id FK nullable, producto_id FK nullable, combo_id FK nullable, cantidad, cantidad_cancelada, precio_unitario, costo_unitario_estimado nullable)
  - `comanda_id` vacío = línea borrador (aún no enviada a cocina); con valor = línea enviada e inmutable.
  - `cantidad_cancelada` (por defecto 0): una línea enviada nunca se borra; cancelarla total o parcialmente (ej. 1 de 3 hamburguesas) aumenta este campo. La cantidad efectiva es `cantidad − cantidad_cancelada`, y es la que suma al total y la que se factura (`FacturaDetalle`). Permitir cancelaciones parciales evita tener que volver a enviar a cocina el resto de la línea.
  - **Exactamente uno** de `producto_id` o `combo_id` debe estar presente por línea — nunca ambos, nunca ninguno.
  - No tiene `factura_id`: la relación con las facturas vive en `FacturaDetalle`, porque una línea puede repartirse entre varias facturas por cantidad
  - `costo_unitario_estimado` se calcula y guarda al momento de enviar la comanda (queda vacío mientras la línea es un borrador; en un pedido para llevar cobrado antes de enviarse, el costo se completa al enviar y hasta entonces no suma al costo de insumos del reporte), sumando `ProductoIngrediente.cantidad_requerida × Ingrediente.costo_promedio` de esa receta **excepto** los ingredientes marcados en `DetallePedidoIngredienteExcluido` ; en una línea de combo, la misma suma sobre las recetas de los productos elegidos (`DetallePedidoSeleccion`, multiplicadas por la `cantidad` de cada grupo), con las mismas exclusiones — así el costo histórico de una venta no cambia si después sube el precio de los insumos, y refleja lo que realmente se usó
- `Comanda` (id, pedido_id FK, tipo [`pedido`|`cancelacion`], contenido, estado [`pendiente`|`impresa`|`fallida`], intentos, fecha_creacion, fecha_impresion)
  - `tipo = cancelacion`: comanda que se imprime para avisar a cocina que deje de preparar lo cancelado (cocina solo se entera por papel). Usa el mismo mecanismo de reintento y la misma pantalla de comandas pendientes.
  - Registra cada intento de impresión; permite el reintento automático y alimenta la pantalla de respaldo de comandas pendientes
  - Una `Comanda` agrupa las líneas que se enviaron juntas en un mismo "Enviar a cocina" (las líneas que apuntan a ella con `comanda_id`). Crear la comanda, asignar el `comanda_id` y descontar el inventario ocurren en **una sola transacción**; la impresión se intenta después de confirmarla, y si falla la comanda queda `fallida` sin deshacer lo anterior.
- `DetallePedidoIngredienteExcluido` (detalle_pedido_id FK, producto_id FK, ingrediente_id FK)
  - Permite personalizar un producto — o cada producto elegido en un combo — **quitando** ingredientes de su receta (ej. "sin cebolla"). **Solo se puede excluir, nunca agregar** — un producto nuevo con ingredientes extra se maneja como otro `Producto` del menú, no como una personalización.
  - `ingrediente_id` debe pertenecer a la receta (`ProductoIngrediente`) del `producto_id` indicado. En una línea de producto, ese es el `producto_id` de la línea; en una línea de combo, es uno de los productos elegidos (`DetallePedidoSeleccion`). El `service` valida esto antes de guardar.
  - **No afecta el precio**: `DetallePedido.precio_unitario` no cambia por excluir ingredientes, igual que en un restaurante real.
  - **Sí afecta inventario y costo**: al calcular el descuento de stock y el `costo_unitario_estimado` (ver más abajo), se recorre la receta completa `ProductoIngrediente` **excepto** los ingredientes marcados aquí.
  - Se imprime en la comanda como una línea adicional (ej. "Sin: cebolla, tomate") derivada de esta tabla, no como texto libre; en un combo, debajo del producto al que corresponde.

**Menú y promociones**
- `Producto` (id, nombre, categoria, precio, activo)
  - `activo`: los productos nunca se eliminan físicamente si ya aparecen en algún `DetallePedido` histórico — se marcan `activo = false` para dejar de mostrarlos en el menú, preservando el historial de ventas
- `Promocion` (id, nombre, tipo [`porcentaje`|`valor_fijo`|`2x1`], valor nullable, alcance [`PRODUCTO`|`COMBO`|`CUENTA`], producto_id FK nullable, combo_id FK nullable, fecha_inicio nullable, fecha_fin nullable, dias_semana nullable, hora_inicio nullable, hora_fin nullable, activa)
  - Solo el administrador crea y edita promociones; el mesero nunca las modifica ni las aplica.
  - `valor`: en `porcentaje`, de 0 a 100; en `valor_fijo`, el monto en pesos; en `2x1` no se usa (queda vacío): por cada 2 unidades efectivas de la línea se cobra 1.
  - `alcance`: `PRODUCTO` (usa `producto_id`), `COMBO` (usa `combo_id`) o `CUENTA` (descuento sobre toda la factura, sin producto ni combo). Debe estar lleno exactamente el campo que corresponde al alcance.
  - **Vigencia:** una promoción puede aplicarse solo si `activa = true` **y** se cumplen todas las restricciones de vigencia que tenga definidas; un campo vacío significa "sin restricción". `fecha_inicio` y `fecha_fin` (inclusive); `dias_semana` (conjunto de días; en MySQL, tipo `SET('LUN','MAR','MIE','JUE','VIE','SAB','DOM')`); `hora_inicio` y `hora_fin` (franja diaria, por ejemplo un "happy hour"; `hora_inicio` debe ser menor que `hora_fin`, y una franja que cruza la medianoche se registra como dos promociones).
  - **Momento que se evalúa:** para `PRODUCTO` y `COMBO`, el momento en que la línea se envió a cocina (`Comanda.fecha_creacion` de su `comanda_id`; si la línea aún no se envió, algo posible solo en un pedido para llevar cobrado antes de enviarse, se usa el momento de generar la factura), de modo que una promoción de franja horaria vale para lo pedido dentro de la franja aunque se cobre después; para `CUENTA`, el momento de generar la factura.
  - `activa`: una promoción ya aplicada en ventas históricas no se borra, se desactiva.
- `PromocionAplicada` (id, factura_id FK, detalle_pedido_id FK nullable, promocion_id FK nullable, monto_descontado, motivo nullable, empleado_id FK nullable)
  - Un descuento pertenece a una **factura**, no a una línea suelta: al dividir la cuenta, cada factura calcula su propio descuento con las cantidades que tiene en `FacturaDetalle`, y una factura anulada conserva sus descuentos sin recalcular nada.
  - `detalle_pedido_id` vacío = descuento sobre toda la factura (promoción de alcance `CUENTA` o descuento manual de cuenta).
  - `promocion_id` vacío = **descuento manual o cortesía**: exige `motivo` y `empleado_id` (el administrador que lo aplicó). En los descuentos automáticos esos dos campos quedan vacíos.
  - `Factura.descuento_total` = Σ `monto_descontado` de sus `PromocionAplicada`.
  - Es la base del reporte de "total de descuentos y promociones" (solo facturas `CERRADA`).
- `Combo` (id, nombre, precio, activo)
  - Un paquete de productos vendido como una sola línea a un precio especial (ej. "Combo Familiar" a $35.000, más barato que comprar sus productos por separado). El precio es fijo: todas las opciones de un grupo valen lo mismo, y si una opción debe costar más se crea otro combo.
  - **Composición congelada:** una vez que el combo tiene ventas, no se editan sus grupos ni sus opciones; se crea un combo nuevo y se desactiva el anterior. El nombre, el precio y `activo` sí se pueden cambiar.
  - Un combo se puede vender solo si cada uno de sus grupos tiene al menos una opción cuyo producto esté activo.
  - Al crearlo, el sistema muestra el ahorro frente a comprar sus productos por separado (usando la primera opción de cada grupo) y avisa si el precio del combo es mayor que esa suma. **Inventario y costo no se definen en el combo**: salen de los productos elegidos y de sus recetas.
- `ComboGrupo` (id, combo_id FK, nombre, cantidad)
  - Un combo se compone de uno o más grupos (ej. "Hamburguesa", "Acompañante", "Bebida"). `cantidad` es cuántas unidades del producto elegido lleva el combo en ese grupo (normalmente 1). Un grupo con una sola opción es un componente fijo.
- `ComboOpcion` (grupo_id FK, producto_id FK)
  - Los productos entre los que se elige en un grupo (ej. Bebida: gaseosa, jugo de mora, cerveza). Con una sola opción no hay nada que elegir.
- `DetallePedidoSeleccion` (detalle_pedido_id FK, grupo_id FK, producto_id FK)
  - Registra qué producto se eligió en cada grupo de una línea de combo: una fila por grupo, también cuando el grupo tiene una sola opción. Se guarda al agregar el combo al pedido, y el `producto_id` debe ser una de las opciones activas del grupo.
  - Una línea representa unidades idénticas: si dos combos del mismo pedido llevan elecciones o exclusiones distintas, van en líneas separadas.
  - Es la base del inventario, del costo y de los reportes por producto de lo vendido en combos, y conserva la historia aunque después cambien los combos.

**Facturación y pagos**
- `Factura` (id, pedido_id FK, empleado_id FK, subtotal, descuento_total, tipo_impuesto, porcentaje_impuesto, impuesto, propina, total, estado, fecha)
  - `estado`: `ABIERTA` | `CERRADA` | `ANULADA` — evita cobrar dos veces una factura ya `CERRADA`
  - Una factura `ABIERTA` **sin ningún `Pago`** se puede descartar: se elimina junto con sus `FacturaDetalle` y `PromocionAplicada`, porque nunca se imprimió ni movió dinero y no hay historial que conservar. Lo puede hacer el cajero o el administrador. Con algún pago registrado ya no se descarta: se anula (solo administrador, ver "Anulación de facturas").
  - `tipo_impuesto` y `porcentaje_impuesto` son una **copia** (snapshot) de la configuración vigente al momento de facturar — así, si el administrador cambia el porcentaje después, las facturas viejas no se alteran.
  - Cálculo: `base_gravable = subtotal − descuento_total`; `impuesto = base_gravable × porcentaje_impuesto`; `total = base_gravable + impuesto + propina`
- `Pago` (id, factura_id FK, cierre_caja_id FK, metodo_pago [`efectivo`|`tarjeta`|`transferencia`], monto, monto_recibido nullable, cambio nullable, fecha)
  - Una factura puede tener **varios** `Pago` (pago mixto: por ejemplo parte en efectivo y parte en tarjeta o transferencia).
  - **Tarjeta y transferencia son solo reportadas:** el sistema no las procesa ni las verifica (el datáfono y la app bancaria son externos); quien cobra indica el método y el monto. No se guarda referencia del voucher ni del comprobante, no hay conciliación con el datáfono y no se modela la comisión — ver sección 9.
  - **Quién lo registra:** solo un empleado con rol `CAJERO` o `ADMINISTRADOR`, y solo contra una caja abierta; un `MESERO` nunca registra un pago.
  - `cierre_caja_id` indica a **qué caja física y turno** llegó el dinero — no depende de qué empleado tomó el pedido ni de quién recibió el billete en la mesa: el pago lo registra siempre el cajero (o el administrador) que tiene esa caja abierta, al recibir el dinero. En tarjeta y transferencia, es la caja donde se reporta el pago. Si el mesero lleva el efectivo desde la mesa, el pago se registra recién cuando el cajero lo recibe.
  - `monto_recibido` y `cambio` solo aplican cuando `metodo_pago = efectivo` (para tarjeta y transferencia quedan `null`).
  - `monto` es el valor aplicado a la factura y nunca excede lo que falta por pagar; lo que el cliente entrega de más en efectivo existe solo como `monto_recibido` y se devuelve como `cambio` (`cambio = monto_recibido − monto`). Por eso los totales de caja suman `monto`, no `monto_recibido`.
  - Los totales de caja y los reportes consideran **solo los `Pago` de facturas `CERRADA`**: los de una factura `ANULADA` se conservan como historial, sin modificarlos ni borrarlos, pero no cuentan.
  - **Regla de cierre:** la suma de `Pago.monto` de una factura debe ser igual a `Factura.total` antes de poder pasarla a `CERRADA`. Si falta, el sistema no permite cerrarla.
- `FacturaDetalle` (factura_id FK, detalle_pedido_id FK, cantidad)
  - Permite repartir **cantidades** de una misma línea entre varias facturas (ej. 3 cervezas: 1 en la Factura A, 2 en la Factura B), no solo filas completas.
  - Un `Pedido` puede generar **varias** `Factura` a través de esta tabla (división de cuenta)
  - **Regla:** la suma de `FacturaDetalle.cantidad` de una línea, en facturas no `ANULADA`, nunca puede exceder su cantidad efectiva (`cantidad − cantidad_cancelada`). Una línea con cantidad facturada tampoco puede quitarse ni reducirse por debajo de esa cantidad, aunque todavía sea un borrador.

**Inventario (por ingrediente)**
- `Ingrediente` (id, nombre, unidad_medida, stock_actual, stock_minimo, costo_promedio, activo)
  - `activo`: un ingrediente con recetas o movimientos históricos no se borra, se desactiva (igual que `Producto.activo`).
  - `stock_actual` **solo cambia mediante un `MovimientoInventario`**, nunca editando el número directamente; el stock inicial al crear el ingrediente se registra como un movimiento `ajuste`.
  - `stock_actual` **puede quedar negativo**: el envío a cocina nunca se bloquea por falta de stock registrado (solo advierte), porque el registro puede estar desactualizado y no debe frenar el servicio. El stock negativo se corrige con un movimiento `ajuste`.
  - `costo_promedio` se recalcula con cada compra (promedio ponderado): `nuevo_promedio = (stock_actual*costo_promedio + cantidad_comprada*costo_unitario_compra) / (stock_actual + cantidad_comprada)`
- `ProductoIngrediente` (producto_id FK, ingrediente_id FK, cantidad_requerida)
- `MovimientoInventario` (id, ingrediente_id FK, tipo [`entrada`|`salida`|`ajuste`|`devolucion`|`merma`], cantidad, costo_unitario nullable, fecha, empleado_id FK, motivo)
  - `costo_unitario` es obligatorio solo cuando `tipo = entrada` (compra); alimenta el recálculo de `costo_promedio`
  - `salida`: cada envío a cocina genera una `salida` por ingrediente (cantidad de la receta × cantidad de la línea, sin los ingredientes excluidos), en la misma transacción que la comanda.
  - `devolucion` se usa al cancelar lo ya enviado a cocina cuando **no** se preparó: suma el ingrediente de vuelta a `stock_actual` (respetando las exclusiones de la línea).
  - `merma` se usa al cancelar lo ya enviado cuando **sí** se preparó: no modifica `stock_actual` (el descuento ya ocurrió al enviar) y solo registra y valora la pérdida, guardando el `costo_promedio` vigente en `costo_unitario` sin recalcular el promedio.

**Finanzas**
- `Gasto` (id, monto, categoria [`servicios`|`nomina`|`devolucion`|`otro`], fecha, descripcion, empleado_id FK)
  - Cubre solo gastos operativos. **No** incluye compra de insumos — ese costo ya se calcula desde el inventario, para no contarlo dos veces.
  - `devolucion`: dinero devuelto a un cliente por una venta de una caja que ya se cerró (ver "Anulación de facturas" en la sección 7).

**Fórmulas de reporte:**
```
Ingreso           = Σ (Factura.subtotal − Factura.descuento_total), solo facturas CERRADA
Costo de insumos  = Σ (FacturaDetalle.cantidad × DetallePedido.costo_unitario_estimado), solo facturas CERRADA
Gasto operativo   = Σ Gasto.monto
Merma             = Σ (MovimientoInventario.cantidad × costo_unitario), solo tipo merma
Ganancia          = Ingreso − Costo de insumos − Merma − Gasto operativo

Impuesto recaudado = Σ Factura.impuesto   (no es ingreso ni gasto propio: se le debe al Estado)
```
La propina y el impuesto quedan fuera del ingreso del restaurante: la
propina es del empleado, el impuesto se recauda por cuenta del Estado.

**Personal**
**Bootstrap del primer usuario:** como el sistema exige login para
cualquier acción (incluida la creación de empleados), el `schema.sql`
debe insertar un administrador por defecto (usuario y contraseña
conocidos, documentados solo en la instalación, nunca en este
documento). Ese administrador inicial es quien crea a los demás
usuarios desde la pantalla de gestión de empleados.

- `Empleado` (id, nombre, usuario, password_hash, rol, activo)
  - `rol`: `ADMINISTRADOR` | `CAJERO` | `MESERO`
  - `usuario` con restricción `UNIQUE` en la base de datos
  - El sistema nunca permite desactivar ni cambiar a otro rol al **último** `ADMINISTRADOR` activo.
- `Caja` (id, nombre, activa)
  - Representa cada punto de cobro físico (ej. "Caja 1", "Caja 2"). Un restaurante puede tener varias operando al mismo tiempo.
- `CierreCaja` (id, caja_id FK, tipo [`turno`|`dia`], empleado_apertura_id FK nullable, empleado_cierre_id FK nullable, estado [`abierto`|`cerrado`], monto_inicial, fecha_apertura, fecha_cierre, total_facturado_efectivo, total_facturado_tarjeta, total_facturado_transferencia, efectivo_contado, diferencia, observaciones)
  - Aquí "turno" significa una **sesión de caja**, de su apertura a su cierre; no existe una entidad de horarios de trabajo. Para saber quién abrió y quién cerró cada caja basta este registro.
  - Mientras `estado = abierto`, los campos de cierre (`empleado_cierre_id`, `fecha_cierre`, `efectivo_contado`, `diferencia` y los tres totales) están vacíos; los totales y la `diferencia` se calculan y se guardan al cerrar. `Pago.cierre_caja_id` solo puede apuntar a un `CierreCaja` de `tipo = turno`.
  - `empleado_apertura_id` es quien abre la caja y queda como **responsable** de ella durante el turno (declara el `monto_inicial`), sin importar quién haya registrado cada venta; es obligatorio en `tipo = turno` y queda vacío en `tipo = dia`. `empleado_cierre_id` es quien hace el conteo y cierra (queda vacío mientras la caja está `abierto`); normalmente es la misma persona, pero el administrador puede cerrar una caja que dejó abierta otro empleado.
  - **Regla:** una misma `Caja` no puede tener dos `CierreCaja` de tipo `turno` en estado `abierto` al mismo tiempo — un cajón, un responsable a la vez. Sí pueden estar abiertas varias cajas distintas simultáneamente.
  - `monto_inicial` es el fondo de caja con el que arranca el turno (ej. para dar cambio). **Obligatorio**: no se puede registrar ningún `Pago` (efectivo, tarjeta o transferencia) contra una caja que no tenga un `CierreCaja` tipo `turno` en estado `abierto` con `monto_inicial` ya declarado.
  - Los totales por método (`total_facturado_efectivo`, `total_facturado_tarjeta`, `total_facturado_transferencia`) se calculan sumando `Pago.monto` de esa caja por método (vía `Pago.cierre_caja_id`). Solo el efectivo se concilia (se cuenta físicamente y genera `diferencia`); los totales de tarjeta y transferencia son **informativos**, ya que esos pagos solo se reportan y no se verifican contra ninguna fuente externa.
  - `tipo = turno`: se abre y se cierra por caja individual, como se describió arriba. `diferencia = efectivo_contado − (monto_inicial + total_facturado_efectivo)` (positivo = sobrante, negativo = faltante).
  - `tipo = dia`: solo lo hace el administrador; consolida los cierres de turno de **todas las cajas** del día (`caja_id` queda `null` en este tipo) para un control general. Sus montos (`monto_inicial`, totales por método, `efectivo_contado` y `diferencia`) son la suma de los cierres de turno del día.

**Auditoría**
- `Auditoria` (id, empleado_id FK, entidad, entidad_id, accion [`crear`|`editar`|`eliminar`|`desactivar`|`anular`|`cancelar`|`cerrar`|`restablecer_clave`|`descontar`], detalle, fecha)
  - `entidad` es el nombre de la tabla/entidad afectada (ej. `Producto`, `Combo`, `Factura`, `Empleado`); `entidad_id` es el id del registro afectado.
  - `detalle` guarda qué cambió (ej. `"precio: 18000 → 20000"`), en texto simple — no hace falta un formato JSON estructurado para el alcance de este proyecto.
  - `fecha` es la marca de tiempo exacta (fecha y hora) del cambio — es el dato central de esta tabla, ya que su propósito es poder reconstruir *cuándo* pasó cada cosa, no solo *qué* y *quién*.
  - Se registra desde el `service`, no desde el controlador ni el DAO — así ningún cambio administrativo puede "olvidarse" de auditar sin importar desde qué pantalla se dispare. El registro se escribe en la **misma transacción** que el cambio: no puede existir un cambio sin su registro, ni un registro de un cambio que no se confirmó.
  - **Alcance — se audita:**
    1. Todo cambio hecho desde las pantallas de administración (crear, editar, desactivar o eliminar): `Producto`, `Ingrediente`, `Combo`, `Promocion`, `Mesa`, `Caja`, `Empleado`, `Gasto` y `ConfiguracionRestaurante`. Los cambios a recetas (`ProductoIngrediente`) y a los grupos y opciones de un combo (`ComboGrupo`, `ComboOpcion`) se registran como `editar` sobre el `Producto` o `Combo` dueño.
    2. Acciones operativas sensibles: anular una factura (`anular`), cancelar un pedido o una línea ya enviada (`cancelar`), cerrar la caja que abrió otro empleado (`cerrar`), restablecer la contraseña de un empleado (`restablecer_clave`) y aplicar un descuento manual o cortesía (`descontar`).
  - **Alcance — no se audita:** los registros transaccionales de alto volumen (`Pedido`, `DetallePedido`, `Comanda`, `Factura` al crearse, `Pago`, `MovimientoInventario`, `CierreCaja` propios, `Reserva`), porque ya guardan el empleado y la fecha de cada operación.
  - `detalle` **nunca** contiene contraseñas ni hashes: al restablecer una clave solo se anota que se restableció.

**Configuración**
- `ConfiguracionRestaurante` (id, nombre, nit, direccion, telefono, tipo_impuesto, porcentaje_impuesto, reserva_anticipacion_minutos, reserva_tolerancia_minutos) — una sola fila por instalación (`id` fijo en 1); el administrador define el tipo como texto libre (ej. `INC`, `IVA`, `Ninguno`; no es un enum) y el porcentaje, usados como valor por defecto al facturar y también en el encabezado de comandas y tiquetes

**Reportes**: sin tablas nuevas, se construyen con consultas SQL sobre las
tablas anteriores. Los reportes distinguen el tipo de pedido (`MESA` / `PARA_LLEVAR`) como canal de venta, y los reportes de mesas (como "mesas más usadas") consideran solo los pedidos de tipo `MESA`. Las unidades vendidas por producto incluyen lo vendido dentro de combos (vía `DetallePedidoSeleccion`); los ingresos de los combos se muestran aparte.

## 6. Catálogo de enums

Referencia única de todos los valores enumerados del sistema — en el
código, cada uno debe implementarse como `enum` de Java (ver regla en
`REGLAS-PROYECTO.md`), no como `String` suelto.

| Enum | Valores |
|---|---|
| `EstadoMesa` | `LIBRE`, `OCUPADA`, `RESERVADA` (esta última es calculada, no se guarda en la base de datos) |
| `EstadoReserva` | `CONFIRMADA`, `CANCELADA`, `COMPLETADA` |
| `EstadoPedido` | `ABIERTO`, `FACTURADO`, `CERRADO`, `CANCELADO` |
| `TipoPedido` | `MESA`, `PARA_LLEVAR` |
| `EstadoComanda` | `pendiente`, `impresa`, `fallida` |
| `TipoComanda` | `pedido`, `cancelacion` |
| `TipoPromocion` | `porcentaje`, `valor_fijo`, `2x1` |
| `AlcancePromocion` | `PRODUCTO`, `COMBO`, `CUENTA` |
| `EstadoFactura` | `ABIERTA`, `CERRADA`, `ANULADA` |
| `MetodoPago` | `efectivo`, `tarjeta`, `transferencia` |
| `TipoMovimientoInventario` | `entrada`, `salida`, `ajuste`, `devolucion`, `merma` |
| `CategoriaGasto` | `servicios`, `nomina`, `devolucion`, `otro` |
| `TipoCierreCaja` | `turno`, `dia` |
| `EstadoCierreCaja` | `abierto`, `cerrado` |
| `RolEmpleado` | `ADMINISTRADOR`, `CAJERO`, `MESERO` |
| `TipoAccionAuditoria` | `crear`, `editar`, `eliminar`, `desactivar`, `anular`, `cancelar`, `cerrar`, `restablecer_clave`, `descontar` |

**Nomenclatura:** los valores del catálogo escritos en minúscula o que empiezan con un número son nombres lógicos. En Java cada uno es una constante en MAYÚSCULAS con un identificador válido (`efectivo` → `EFECTIVO`, `valor_fijo` → `VALOR_FIJO`, `2x1` → `DOS_POR_UNO`), y en la base de datos se guarda el nombre de la constante. `EstadoMesa.RESERVADA` existe solo en Java: la columna `Mesa.estado` acepta únicamente `LIBRE` y `OCUPADA`.

## 7. Flujo principal (MVP)

1. El mesero (o el administrador) abre sesión → ve el mapa de mesas (`LIBRE`/`OCUPADA`/`RESERVADA`) → al atender una mesa `LIBRE` se crea su `Pedido` (la cuenta) en estado `ABIERTO` y la mesa pasa a `OCUPADA`.
2. Agrega productos y/o combos como líneas de `DetallePedido` (borradores, sin `comanda_id`; al agregar un combo se elige una opción en cada grupo y, si se quiere, se quitan ingredientes de sus productos), que se pueden editar o quitar libremente.
3. Al pulsar "Enviar a cocina" (solo si hay líneas borrador), el sistema primero verifica el stock: si algún ingrediente quedaría en negativo, **advierte** con la lista de ingredientes faltantes y el empleado decide entre "Enviar de todos modos" (el stock queda en negativo) o cancelar el envío (las líneas siguen como borradores). Si se envía, en una sola
   transacción se crea una `Comanda` en estado `pendiente`, se asigna su
   `comanda_id` a esas líneas (que quedan bloqueadas) y se descuenta el
   stock de ingredientes (vía `ProductoIngrediente`, **excluyendo** los
   ingredientes marcados en `DetallePedidoIngredienteExcluido` de cada
   línea). Después el sistema intenta imprimirla, incluyendo las
   exclusiones como "Sin: ..." en el contenido. Si falla, reintenta
   automáticamente un par de veces; si sigue fallando, la comanda queda
   `fallida` y aparece en la **pantalla de comandas pendientes** (visible
   para mesero y admin). El pedido sigue `ABIERTO`: si el cliente pide algo
   más, se agregan líneas nuevas y se repite este paso con una comanda nueva.
4. Cuando el cliente pide la cuenta, el mesero imprime la **pre-cuenta** (un resumen no fiscal con el total: no crea la factura ni cambia el estado del pedido). El cliente la lleva a la caja, o el mesero la lleva y vuelve con el dinero. El **cajero** (o el administrador) abre la cuenta de esa mesa y genera una o varias `Factura` (según
   si se divide la cuenta; con la primera, el `Pedido` pasa a `FACTURADO`), asignando cantidades de cada `DetallePedido`
   vía `FacturaDetalle`. Cada factura se cobra con uno o varios `Pago`
   (ej. parte en efectivo con cálculo de cambio, parte en tarjeta o
   transferencia, estas últimas solo reportadas),
   indicando siempre a **qué caja** llega el dinero (el pago lo registra el cajero al recibirlo, aunque el mesero haya llevado el efectivo desde la mesa), hasta
   completar el total; la factura pasa a `CERRADA`, y se **imprime el
   tiquete**. Cuando toda la cantidad efectiva de las líneas del pedido está cubierta por facturas `CERRADA`, el pedido pasa a `CERRADO` y la mesa vuelve a `LIBRE` (en la Fase 1, con una sola factura por pedido, esto ocurre al cerrar esa factura).

### Cancelaciones

- **Pedido sin líneas enviadas (Fase 1):** el mesero o el administrador pueden descartarlo; sin efecto en inventario. La mesa vuelve a `LIBRE`.
- **Pedido o líneas ya enviados a cocina (Fase 2):** solo el `ADMINISTRADOR` puede cancelarlos, con motivo obligatorio. Se puede cancelar una línea completa o solo parte de su cantidad (`cantidad_cancelada`).
- Por cada cancelación, el administrador indica **"¿ya se preparó?"**: si **no**, los ingredientes vuelven al inventario (`devolucion`); si **sí**, se registra una `merma` (pérdida valorada que resta de la ganancia) y el inventario no cambia.
- Cancelar con líneas enviadas imprime una **comanda de cancelación** (`Comanda.tipo = cancelacion`) para que cocina deje de preparar lo cancelado.
- **Pedido `FACTURADO`:** no se cancela directamente; primero se anulan sus facturas (el pedido queda `FACTURADO` sin facturas vigentes y entonces el administrador sí puede cancelarlo).
- Toda cancelación queda en `Auditoria` (acción `cancelar`), y un pedido cancelado guarda su `motivo_cancelacion` para el reporte de pedidos cancelados.

### Anulación de facturas (Fase 2)

- **Quién:** solo el `ADMINISTRADOR`, con motivo obligatorio; queda en `Auditoria` (acción `anular`).
- **Plazo:** solo mientras todos los `CierreCaja` donde se registraron los `Pago` de esa factura sigan `abierto`. Una vez cerrada la caja, la factura es **inmutable**: un día o un turno cerrado no se reescribe. Si hay que devolverle dinero a un cliente después, se registra un `Gasto` de categoría `devolucion`, que descuenta de la ganancia sin alterar las ventas ya contadas (mientras no se registren las salidas de efectivo del cajón, una devolución pagada en efectivo desde una caja abierta aparecerá como faltante en su cierre; ver sección 9).
- **Efecto:** la factura pasa a `ANULADA`. Sus `Pago` y `FacturaDetalle` no se borran ni se modifican; los pagos dejan de contar en los totales de caja y en los reportes, y las cantidades de sus líneas quedan libres para volver a facturarse.
- **La cuenta se reabre:** el `Pedido` vuelve a `FACTURADO` y la mesa a `OCUPADA`, para poder cobrar de nuevo (por ejemplo si se eligió mal el método de pago). Si la mesa ya tiene otro pedido activo, la anulación se rechaza.
- **Inventario:** anular **no** lo modifica, porque la comida ya se sirvió. Si además hay que devolver o desechar producto, se cancela después el pedido con la regla de "¿ya se preparó?".
- **Tarjeta y transferencia:** la devolución real del dinero se hace fuera del sistema (datáfono o banco), igual que el cobro.

### Descuentos y promociones (Fase 2)

- **Promociones automáticas:** al generar una factura, el sistema busca las promociones vigentes que correspondan a cada línea (con la cantidad que esa factura tiene en `FacturaDetalle`) y las aplica solo. Nadie las elige ni las modifica. Cada línea recibe como máximo **una** promoción de catálogo (la de mayor descuento); después, la factura puede recibir como máximo **una** promoción de alcance `CUENTA` (la de mayor descuento), calculada sobre el subtotal ya con los descuentos de línea.
- **Cálculo:** `porcentaje` = cantidad × precio × valor / 100; `valor_fijo` = valor por unidad efectiva (en `CUENTA`, una sola vez sobre la factura), sin pasar nunca del precio de la línea; `2x1` = ⌊cantidad / 2⌋ × precio unitario. Los montos se redondean a 2 decimales (mitad hacia arriba) por línea, y `descuento_total` nunca excede el subtotal.
- **Descuentos manuales y cortesías:** solo el `ADMINISTRADOR`, con motivo obligatorio y solo mientras la factura esté `ABIERTA`. Si está cobrando el cajero, genera la factura y el administrador agrega el descuento antes de que se registren los pagos. Se audita (acción `descontar`).
- **Mesero y cajero:** nunca aplican, modifican ni quitan descuentos; el cajero los ve como líneas de la factura.
- **Pre-cuenta:** calcula las promociones vigentes igual que la factura (sin crearla), para que el total que ve el cliente coincida con el que se cobrará.
- **Combos:** los productos que van dentro de un combo no reciben promociones de alcance `PRODUCTO`, porque el combo ya tiene su precio especial; un combo solo admite promociones de alcance `COMBO` o `CUENTA`.
- **División de cuenta:** cada factura calcula sus descuentos solo con lo que tiene en `FacturaDetalle`; por eso un `2x1` puede no aplicar si las dos unidades se cobran en facturas distintas (comportamiento aceptado).
- **Anulación y refacturación:** una factura nueva calcula sus descuentos desde cero: promociones de producto y combo según la hora de envío de cada línea, y de cuenta según el momento de la nueva factura.

### División de cuenta (Fase 2)

- **Cómo se divide:** solo por productos y cantidades: cada factura recibe, vía `FacturaDetalle`, las cantidades de las líneas que le asignan (ej. 3 cervezas: 1 en una cuenta y 2 en otra). No hay división en partes iguales ni de platos compartidos; si un grupo no necesita tiquetes separados, puede pagar una sola factura con un pago por persona (pago mixto).
- **Cada factura es independiente:** calcula su propio descuento, impuesto, propina y pagos, imprime su propio tiquete y puede cobrarse en momentos distintos. Como el impuesto se calcula por factura, la suma de los impuestos puede diferir unos centavos de la de una cuenta única (aceptado).
- **Líneas nuevas:** desde la Fase 2, un pedido admite líneas nuevas hasta que esté `CERRADO` o `CANCELADO`, aunque ya tenga facturas. Las líneas nuevas se envían a cocina como siempre y quedan sin facturar; el pedido no se cierra hasta que toda su cantidad efectiva esté cubierta por facturas `CERRADA`. En la **Fase 1**, con una sola factura por pedido que debe cubrir todas las líneas, no se agregan líneas mientras exista una factura abierta: se descarta la factura (ver `Factura`), se agrega lo que falte y se vuelve a facturar.
- **Descartar una factura abierta sin pagos** (Fase 1): el cajero o el administrador; si no queda ninguna otra factura vigente, el pedido vuelve a `ABIERTO`.
- **Cancelaciones:** una línea no puede cancelarse más allá de su cantidad aún no facturada (la regla de cantidades de `FacturaDetalle` lo impide).

### Pedidos para llevar (Fase 2)

- **Alcance:** pedidos en el mostrador (el cliente pide y espera) y pedidos telefónicos para recoger después. Los domicilios y las plataformas de reparto quedan fuera por ahora.
- **Quién:** el mesero (y el administrador) crean y editan los pedidos para llevar, y registran nombre, teléfono y hora de recogida; el cajero los ve y los cobra, pero no los crea. El pago siempre se hace en caja, como en cualquier otra cuenta.
- **Identificación:** cada pedido recibe su `numero_llevar` del día, que se imprime en la comanda (por ejemplo "PARA LLEVAR #12 · Juan") y en el tiquete.
- **Lista de pedidos para llevar:** un panel en la pantalla de Mesas muestra los pedidos para llevar activos, con su número, cliente, hora de recogida, total, si ya se cobraron y si ya se enviaron a cocina; desde ahí se crea uno nuevo.
- **Cobrar antes o después de enviar a cocina, sin obligar el orden:** en un pedido para llevar se pueden facturar líneas que todavía no se enviaron (en un pedido de mesa, no). El pedido pasa a `CERRADO` cuando toda su cantidad efectiva está facturada **y** todas sus líneas están enviadas. Una línea ya facturada no se puede quitar ni reducir, aunque sea un borrador.
- **Impuesto:** el mismo configurado en `ConfiguracionRestaurante`; el servicio para llevar tributa igual que el consumo en el local.
- **Empaques:** cajas, bolsas y cubiertos son productos o ingredientes normales, con su receta de inventario, que se agregan al pedido; si se cobran o no depende del precio del producto. Si se entregan bolsas plásticas, conviene confirmar con el contador si aplica el impuesto al consumo de bolsas.
- **Cliente que no recoge:** si el pedido no se cobró, el administrador lo cancela con la regla de cancelaciones, indicando si ya se preparó (`merma`). Si ya estaba cobrado, no hay acción en el sistema.
- **Pre-cuenta:** se puede imprimir también en un pedido para llevar.

## 8. Roadmap por fases

**Fase 1 — MVP (flujo mínimo funcional)**
- Login con 3 roles (administrador, cajero, mesero), con la caja y el cobro exclusivos del cajero y el administrador
- Gestión (admin) de productos, mesas, empleados, ingredientes y cajas: crear, editar y desactivar
- Registro de auditoría (`Auditoria`) desde el primer día: todo cambio administrativo, restablecer una contraseña y cerrar la caja de otro empleado se escriben en la misma transacción (la pantalla de consulta llega en la Fase 2), para no tener que modificar después cada servicio
- `ConfiguracionRestaurante` (nombre, NIT, dirección, teléfono para los tiquetes, y tipo/porcentaje de impuesto)
- Mesas (con estados) y pedidos (con estados)
- Estructura de datos de los pedidos para llevar desde el esquema inicial (`tipo`, mesa opcional, número de turno y datos del cliente), para no migrar después; las pantallas y los flujos llegan en la Fase 2
- Pre-cuenta: el mesero (o el cajero) imprime un resumen no fiscal de la cuenta para que el cliente pague en caja; no crea la factura
- Personalización de productos: excluir ingredientes de la receta (nunca agregar), sin afectar el precio
- Impresión de comanda de cocina: simulada por archivo/consola por ahora, con reintento automático y pantalla de respaldo de comandas pendientes
- Una factura por pedido (sin dividir cuenta todavía), con pagos en efectivo (con cálculo de cambio), tarjeta o transferencia — incluido el pago mixto — e impresión del tiquete (con `descuento_total` en 0 hasta la Fase 2); cada factura registra sus líneas en `FacturaDetalle` desde el principio, aunque haya una sola por pedido, para tener un único camino de cálculo
- Inventario simple: descuento de ingredientes al enviar comanda
- Catálogo básico de ingredientes (nombre, unidad de medida, costo inicial, stock inicial; el stock solo cambia con movimientos `ajuste` hasta que exista la pantalla de entradas de la Fase 2) y asignación de receta (`ProductoIngrediente`) al crear un producto — sin esto, el descuento de inventario del MVP no tiene con qué funcionar
- Cajas (`Caja`), apertura de caja (declarar fondo inicial) y cierre de caja por turno — obligatorio antes de poder cobrar, ya que `Pago` depende de esto desde el modelo base
- Quitar una línea borrador (sin `comanda_id`) antes de enviarla a cocina: sin efecto en inventario, solo se borra la línea
- Descartar un pedido sin líneas enviadas (pasa a `CANCELADO` y libera la mesa), para poder corregir una mesa abierta por error
- Descartar una factura abierta que todavía no tiene pagos (se elimina y el pedido vuelve a `ABIERTO`), para agregar algo a la cuenta o corregir una factura generada por error
- Consulta/historial de facturas (solo cajero y administrador): ver, filtrar (fecha, mesa, empleado, estado) y reimprimir el tiquete

**Fase 2 — Operación completa**
- Reservas de mesa (la mesa se muestra `RESERVADA` automáticamente dentro de una ventana de tiempo configurable alrededor de la hora de la reserva)
- División de cuenta en varias facturas, solo por productos y cantidades (`FacturaDetalle` ya existe desde la Fase 1); las cuentas con facturas admiten líneas nuevas hasta que se cierren
- Promociones del catálogo (alcance producto, combo o cuenta; vigencia por fechas, días de la semana y horario) aplicadas automáticamente al facturar, y descuentos manuales y cortesías solo del administrador — ver "Descuentos y promociones" en la sección 7
- Combos (paquetes de productos a precio especial, con grupos de opciones a elegir —por ejemplo la bebida— y personalización de ingredientes)
- Pedidos para llevar (mostrador y telefónico): creación por el mesero, lista en Mesas, número de turno, y cobro antes o después de enviar a cocina — ver "Pedidos para llevar" en la sección 7
- Propinas (se atribuyen al mesero que tomó el pedido, `Pedido.empleado_id`, no a quien cobró)
- Pantalla de registro de gastos operativos (`Gasto`), necesaria para registrar las devoluciones posteriores al cierre de caja
- Pantalla de inventario avanzada: entradas, salidas, ajustes, alertas de bajo stock y de stock negativo (el catálogo básico y la receta ya se crearon en la Fase 1)
- Cancelaciones después de enviada la comanda (solo administrador) y anulación de facturas (solo administrador, solo mientras siga abierta la caja del cobro) — ver las subsecciones de la sección 7
- Cierre general del día (administrador), consolidando los cierres de turno de todas las cajas (la apertura/cierre por turno ya es parte de la Fase 1)
- Pantalla de consulta de auditoría, y auditoría de las acciones que se incorporan en esta fase (anular factura, cancelar pedido o línea enviada, descuentos manuales)

**Fase 3 — Pulido y reportes**
- Registrar `costo_unitario` en las compras de inventario y mantener `costo_promedio` por ingrediente
- Reportes completos (ventas, productos más vendidos, empleados, mesas,
  horarios, inventario, ingresos/gastos/ganancias)
- Revisar si conviene migrar a arquitectura cliente-servidor (sección 2)

## 9. Riesgos y decisiones — estado actual

- **Impresora térmica — resuelto (temporal):** no hay impresora física
  todavía. `ComandaPrinter` se implementa simulando la impresión (archivo
  de texto o consola). Pendiente real: reemplazar esa implementación por
  una que hable ESC/POS cuando se consiga el hardware — no bloquea el
  resto del desarrollo.
- **Plan B si la impresora falla — resuelto:** reintento automático (2-3
  intentos) y, si sigue fallando, la comanda cae en una pantalla de
  respaldo ("comandas pendientes de imprimir") vía la entidad `Comanda`.
- **Concurrencia en inventario — resuelto:** el descuento es un `UPDATE`
  atómico relativo (`SET stock_actual = stock_actual − ?`), nunca
  leer-y-luego-escribir, así dos envíos simultáneos no pierden descuentos. La
  verificación de stock previa al envío es solo una advertencia y no bloquea.
- **Stock insuficiente al enviar a cocina — resuelto:** el sistema advierte
  con la lista de ingredientes faltantes y el empleado decide enviar de todos
  modos o cancelar el envío. El stock puede quedar en negativo y se corrige
  con un `ajuste`; las alertas de la Fase 2 incluyen los stocks negativos.
- **Facturación electrónica — fuera de alcance, anotado:** este sistema
  emite tiquetes tradicionales, no facturas electrónicas con validez
  fiscal. Dependiendo de los ingresos del restaurante, la normativa local
  (en Colombia, ante la DIAN) podría exigir facturación electrónica para
  un uso comercial real. No es un requisito de este proyecto de
  aprendizaje, pero queda anotado por si se usa en producción.
- **Gastos e ingresos para reportes financieros — resuelto:** ganancia
  completa (ingresos − costo real de insumos vendidos, con costeo
  promedio ponderado − merma − gastos operativos registrados en `Gasto`). La
  propina no cuenta como ingreso del restaurante. Ver fórmulas en la
  sección 5.
- **Impuesto en la factura — resuelto:** configurable por el
  administrador (`tipo_impuesto`, `porcentaje_impuesto` en
  `ConfiguracionRestaurante`), con snapshot en cada `Factura` para que
  cambios futuros no alteren facturas ya emitidas.
- **Control de venta de alcohol — fuera de alcance, por decisión
  consciente:** el restaurante vende bebidas alcohólicas, pero el
  control (edad, horarios) se maneja manualmente fuera del sistema. No
  se implementa ninguna restricción de este tipo en el software.
- **Pagos con tarjeta y transferencia — solo reportados, por decisión
  consciente:** el sistema no procesa estos pagos; el empleado elige el
  método y el sistema lo registra. Quedan fuera por ahora, y se pueden
  agregar después sin rediseñar (serían campos opcionales en `Pago`): la
  referencia del voucher/comprobante, la conciliación del cierre contra el
  total del datáfono, la comisión del datáfono en la ganancia, y el estado
  anulado de un pago (necesario para las anulaciones de Fase 2).
- **Anulación de facturas — resuelto:** solo administrador, solo
  mientras siga abierta la caja del cobro, con la cuenta reabierta y los
  pagos excluidos de totales y reportes sin borrarlos (ver sección 7). Una
  devolución posterior al cierre se registra como `Gasto` de categoría
  `devolucion`.
- **Salidas de efectivo del cajón — fuera de alcance, por decisión
  consciente:** el cierre de caja no registra el dinero que sale del cajón
  durante el turno (compras menores, pago a proveedores, devoluciones en
  efectivo, retiros a caja fuerte). Cualquier salida de este tipo aparecerá
  como faltante en `diferencia` y deberá explicarse en las `observaciones`
  del cierre. Cuando se quiera cubrir, la opción recomendada es agregar
  `Gasto.cierre_caja_id` ("pagado en efectivo desde esta caja") y restar esos
  gastos en la fórmula de `diferencia` (la pantalla de gastos ya está en la
  Fase 2).
- **Recuperación de la cuenta de administrador — resuelto:** el sistema
  nunca permite desactivar ni degradar al último administrador activo. Si se
  pierde el acceso de todos, se recupera con un procedimiento manual sobre la
  base de datos, documentado en la instalación.
- **Descuentos y promociones — resuelto:** promociones definidas por el
  administrador con vigencia por fechas, días y horario, aplicadas
  automáticamente al facturar; descuentos manuales y cortesías solo del
  administrador; el mesero nunca interviene. El descuento pertenece a la
  factura, lo que resuelve el reparto al dividir la cuenta (ver sección 7).
- **División de cuenta limitada a productos y cantidades — por decisión
  consciente:** no hay partes iguales ni platos compartidos. La alternativa
  es una sola factura con un pago por persona, con un solo tiquete.
- **Caja y cobro exclusivos del cajero — resuelto:** se agregó el rol
  `CAJERO`; el mesero no abre cajas ni registra pagos, y el pago lo registra
  quien recibe el dinero, para que un faltante no recaiga sobre la persona
  equivocada. En un local sin cajero, el administrador cobra. Con un datáfono
  portátil, el mesero que lo lleva no registra el pago: le entrega el
  comprobante al cajero, que lo registra.
- **Domicilios y plataformas de reparto — fuera de alcance, por decisión
  consciente:** exigirían dirección, costo de envío, repartidor y manejo de
  plataformas externas. Los pedidos para llevar cubren solo mostrador y
  teléfono.
- **Combos con opciones — resuelto:** un combo se compone de grupos con
  opciones a elegir (un grupo con una sola opción es un componente fijo);
  el inventario y el costo salen de los productos elegidos y sus recetas, sin
  receta propia del combo, y se pueden quitar ingredientes de cada producto.
  Límites aceptados: precio fijo por combo (sin recargo por opción), composición
  congelada una vez vendido, y una línea por cada combinación distinta de
  elecciones y exclusiones.
- **Envases retornables con depósito — no aplica:** confirmado que el
  restaurante no maneja este esquema, no se modela.

## 10. Estado de este documento

Esta versión se considera la **arquitectura de backend finalizada** para
iniciar la implementación: alcance, decisión de comunicación entre
estaciones, capas y componentes transversales, roles, modelo de datos
completo (25 entidades) con su catálogo de enums, flujo principal, y
roadmap por fases, con todos los riesgos identificados resueltos o
anotados conscientemente.

A partir de aquí, la construcción del código (schema.sql, clases Java,
pantallas FXML) queda en manos del usuario, con este documento y
`REGLAS-PROYECTO.md`/`DISENO-VISTAS.md` como referencia. Cambios de
diseño que surjan durante la implementación deben reflejarse aquí para
que los tres documentos no se desincronicen (ver sección 9 de
`REGLAS-PROYECTO.md`).

## 11. Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-11-06 | Arquitectura inicial completa: 24 entidades, roles administrador y mesero, pedido como cuenta de la mesa con comandas por envío, caja (apertura, cierre por turno y cierre general), pago mixto con tarjeta y transferencia solo reportadas, inventario por ingrediente con costeo promedio y merma, combos, promociones, reservas por ventana de tiempo, auditoría, cancelaciones y anulación de facturas. |
| 1.1 | 2026-11-07 | Revisión de consistencia entre los tres documentos: el rol administrador incluye lo del mesero; el pedido se cierra cuando toda su cantidad efectiva está facturada; regla de cantidades en `FacturaDetalle`; `ConfiguracionRestaurante` con `id`; auditoría de recetas vía el producto o combo dueño; el último administrador activo no se puede desactivar; auditoría y gestión de catálogos movidas a la Fase 1 y registro de gastos a la Fase 2; nomenclatura de enums; reparto de descuentos entre facturas anotado como pendiente de la Fase 2; las reservas nacen `CONFIRMADA` (sin `PENDIENTE`); el stock insuficiente al enviar a cocina advierte y permite. |
| 1.2 | 2026-11-10 | Descuentos y promociones definidos: alcance producto, combo o cuenta; vigencia por fechas, días de la semana y horario; aplicación automática al facturar; descuentos manuales y cortesías solo del administrador (acción de auditoría `descontar`); `PromocionAplicada` pasa a pertenecer a la factura, lo que resuelve el reparto del descuento al dividir la cuenta. |
| 1.3 | 2026-11-10 | División de cuenta definida: solo por productos y cantidades; desde la Fase 2 una cuenta con facturas admite líneas nuevas hasta que se cierre; una factura abierta sin pagos se puede descartar (cualquier empleado, desde la Fase 1). |
| 1.4 | 2026-11-14 | Nuevo rol `CAJERO`: la caja y el cobro son exclusivos del cajero y el administrador, y el mesero queda sin acceso a ellos. Nueva pre-cuenta no fiscal que imprime el mesero para que el cliente pague en caja. Ventas y propinas por empleado se atribuyen al mesero que tomó el pedido. |
| 1.5 | 2026-11-17 | Pedidos para llevar: `Pedido.tipo` (`MESA` / `PARA_LLEVAR`) con mesa opcional, número de turno diario y datos del cliente; los crea el mesero y se cobran siempre en caja; se puede cobrar antes o después de enviar a cocina; sin domicilios. La estructura de datos entra en el esquema de la Fase 1 y los flujos en la Fase 2. |
| 1.6 | 2026-11-19 | Combos rediseñados: grupos con opciones a elegir (`ComboGrupo`, `ComboOpcion`) y selección registrada por venta (`DetallePedidoSeleccion`); se elimina la receta propia del combo (`ComboIngrediente`) y `ComboProducto`: inventario y costo se derivan de los productos elegidos; se pueden quitar ingredientes dentro de un combo (`DetallePedidoIngredienteExcluido` gana `producto_id`); composición congelada una vez vendido; los productos dentro de un combo no reciben promociones de producto. |

Desde la versión 1.0, todo cambio de diseño se registra aquí con un nuevo
número de versión y se refleja en `REGLAS-PROYECTO.md` y
`DISENO-VISTAS.md` en la misma sesión.
