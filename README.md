# Sistema POS para Restaurantes

Sistema de punto de venta (POS) de escritorio desarrollado en Java, diseñado para gestionar las operaciones de un restaurante desde una aplicación centralizada.

El sistema busca facilitar la administración de mesas, pedidos, comandas, ventas, inventario, empleados y operaciones de caja, manteniendo una separación clara entre la interfaz gráfica, la lógica de negocio y el acceso a datos.

**Estado del proyecto:** En desarrollo.

---

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Java 21 | Lenguaje de programación |
| JavaFX 21 | Interfaz gráfica |
| Maven | Gestión de dependencias y construcción |
| MySQL 8 | Base de datos |
| JDBC | Conexión y acceso a datos |
| AtlantaFX | Sistema de diseño visual |
| CSS | Personalización de interfaces |

---

## Funcionalidades del sistema

El proyecto contempla los siguientes módulos:

- **Gestión de mesas:** administración y seguimiento del estado de las mesas.
- **Gestión de pedidos:** creación y administración de pedidos para mesas y para llevar.
- **Comandas de cocina:** generación e impresión de órdenes para cocina.
- **Gestión de productos:** administración del menú, categorías y precios.
- **Gestión de empleados:** administración de usuarios y permisos.
- **Gestión de inventario:** control de existencias por ingrediente y movimientos de inventario.
- **Facturación y pagos:** generación de tiquetes, registro de pagos y división de cuentas.
- **Gestión de cajas:** apertura, cierre y control de turnos.
- **Reservas:** administración de reservas de mesas.
- **Promociones y descuentos:** configuración y aplicación de promociones.
- **Reportes:** información operativa y financiera.
- **Auditoría:** registro de operaciones administrativas y acciones sensibles.

> Las funcionalidades se desarrollan progresivamente siguiendo las fases definidas en la documentación de arquitectura.

---

## Arquitectura del proyecto

El sistema utiliza una arquitectura en capas para separar responsabilidades y facilitar el mantenimiento y crecimiento del software.

```text
Presentación (JavaFX)
        |
        v
Lógica de negocio (Service)
        |
        v
Acceso a datos (DAO)
        |
        v
Base de datos (MySQL)
```

### Responsabilidades

- **Controller:** gestiona los eventos de la interfaz gráfica y comunica las vistas con los servicios.
- **Service:** contiene las reglas y validaciones del negocio.
- **DAO:** administra las operaciones de acceso a datos mediante JDBC.
- **Model:** contiene las entidades y modelos del sistema.
- **Session:** administra el usuario autenticado y su rol.
- **Printing:** abstrae la generación e impresión de comandas y tiquetes.
- **Util:** contiene utilidades generales y componentes de conexión.

### Comunicación entre estaciones

Cada estación ejecuta una instancia de la aplicación JavaFX y se conecta mediante JDBC a un servidor MySQL compartido dentro de la red local del restaurante.

---

## Roles de usuario

El sistema contempla tres roles principales:

| Rol | Responsabilidades |
|---|---|
| Administrador | Control general del sistema, configuración, empleados, productos, inventario, caja y reportes. |
| Cajero | Gestión de cobros, facturas y operaciones de caja. |
| Mesero | Gestión de mesas, pedidos, comandas y reservas. |

Los permisos se validan en la capa de servicios, además de controlar la visibilidad de las opciones de la interfaz.

---

## Estructura del proyecto

```text
restaurante/
│
├── pom.xml
├── ARQUITECTURA.md
├── REGLAS-PROYECTO.md
├── DISENO-VISTAS.md
│
└── src/
    └── main/
        ├── java/
        │   └── com/turestaurante/
        │       ├── App.java
        │       ├── model/
        │       ├── dao/
        │       ├── service/
        │       ├── controller/
        │       ├── session/
        │       ├── printing/
        │       └── util/
        │
        └── resources/
            └── com/turestaurante/
                ├── fxml/
                ├── css/
                └── db/
                    └── schema.sql
```

*La estructura representa la organización arquitectónica definida para el proyecto.*

---

## Requisitos previos

Para trabajar con el proyecto necesitas:

- JDK 21.
- Apache Maven.
- MySQL Server 8.
- Visual Studio Code, IntelliJ IDEA u otro IDE compatible con Java.
- Git.

---

## Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

### 2. Entrar al directorio

```bash
cd restaurante
```

### 3. Configurar la base de datos

- Instalar y ejecutar MySQL Server 8.
- Crear la base de datos del sistema.
- Ejecutar el script `schema.sql` cuando esté disponible en el proyecto.
- Configurar los parámetros de conexión en el componente correspondiente.

**Importante:** utiliza un usuario de MySQL con permisos limitados. No utilices el usuario `root` para la conexión habitual de la aplicación.

### 4. Compilar el proyecto

```bash
mvn clean install
```

La ejecución de la aplicación dependerá de la configuración de JavaFX y del plugin definido en `pom.xml`.

---

## Documentación del proyecto

El repositorio cuenta con documentos que sirven como referencia para el desarrollo y mantenimiento:

| Documento | Descripción |
|---|---|
| `ARQUITECTURA.md` | Define el alcance, las entidades, las decisiones arquitectónicas y las fases de desarrollo. |
| `REGLAS-PROYECTO.md` | Establece las convenciones de código, restricciones y reglas de negocio obligatorias. |
| `DISENO-VISTAS.md` | Define el diseño visual, las pantallas y los componentes de la interfaz. |

Estos documentos deben mantenerse actualizados conforme evolucione el sistema.

---

## Principios de desarrollo

El proyecto sigue los siguientes principios:

- Separación de responsabilidades mediante arquitectura en capas.
- Uso de `PreparedStatement` para las consultas SQL.
- Validación de las reglas de negocio en la capa Service.
- Control de acceso basado en roles.
- Uso de transacciones para operaciones críticas.
- Preservación del historial de las operaciones.
- Código organizado, mantenible y escalable.
- Consistencia entre la arquitectura, las reglas de negocio y las interfaces.

---

## Alcance y evolución

El desarrollo está organizado en tres fases:

- **Fase 1 — MVP:** funcionalidades fundamentales para la operación del restaurante.
- **Fase 2 — Ampliación funcional:** reservas, pedidos para llevar, promociones, combos, inventario avanzado, cancelaciones y auditoría.
- **Fase 3 — Pulido y reportes:** costeo de inventario, reportes completos y evaluación de la evolución arquitectónica.

---

## Consideraciones

- Cada restaurante tendrá su propia instalación y base de datos.
- La comunicación entre estaciones se realiza mediante una red local.
- La impresión física de comandas y tiquetes se integrará mediante implementaciones de las interfaces de impresión.
- La facturación contemplada actualmente corresponde a tiquetes tradicionales de caja, no a facturación electrónica.

---

## Autor

**Jainer Roberto Campo Piñeres**

Proyecto de desarrollo de software orientado a la gestión y automatización de operaciones de restaurantes.

---

*Proyecto en desarrollo. La documentación técnica constituye la referencia principal para las decisiones de implementación.*
