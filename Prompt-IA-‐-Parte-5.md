### PROMPT:
crear una base de datos en sqlserver que contenga una estructura para mantener adecuadamente los datos para venta de calzado de dama y caballero, con detalle de marca, modelo, tipo, talles desde el numero 35 al 44 , cantidad disponible, precio. Tambien se deben mantener, clientes con nombre apellido, correo, contraseña, calle, localidad, provincia,pais. Se debe tambien mantener la emisión de facturas con fechas, importes, nro, datos impositivos, detalle de impuestos y descuentos, gastos de envio. Tambien mantener los datos de pedidos y despachos de zapatos vendidos.

### RESPUESTA:
Voy a ayudarte con el diseño de una base de datos en SQL Server que cubra todos los requisitos que mencionaste. A continuación se detalla la estructura de las tablas necesarias para gestionar la información de ventas de calzado, clientes, pedidos y facturas.

### Estructura de la base de datos

#### Tabla: `Productos`
Almacena la información de los calzados disponibles para la venta.

```sql
CREATE TABLE Productos (
    ProductoID INT PRIMARY KEY IDENTITY,
    Marca NVARCHAR(50) NOT NULL,
    Modelo NVARCHAR(50) NOT NULL,
    Tipo NVARCHAR(50) NOT NULL, -- Ej. Deportivo, Casual, etc.
    Talle INT CHECK (Talle BETWEEN 35 AND 44),
    CantidadDisponible INT NOT NULL CHECK (CantidadDisponible >= 0),
    Precio DECIMAL(10, 2) NOT NULL CHECK (Precio >= 0)
);
```

#### Tabla: `Clientes`
Contiene los datos personales de los clientes.

```sql
CREATE TABLE Clientes (
    ClienteID INT PRIMARY KEY IDENTITY,
    Nombre NVARCHAR(50) NOT NULL,
    Apellido NVARCHAR(50) NOT NULL,
    Correo NVARCHAR(100) UNIQUE NOT NULL,
    Contraseña NVARCHAR(256) NOT NULL, -- Hashed
    Calle NVARCHAR(100) NOT NULL,
    Localidad NVARCHAR(50) NOT NULL,
    Provincia NVARCHAR(50) NOT NULL,
    Pais NVARCHAR(50) NOT NULL
);
```

#### Tabla: `Pedidos`
Mantiene los datos de cada pedido realizado por un cliente.

```sql
CREATE TABLE Pedidos (
    PedidoID INT PRIMARY KEY IDENTITY,
    ClienteID INT FOREIGN KEY REFERENCES Clientes(ClienteID),
    FechaPedido DATETIME DEFAULT GETDATE(),
    Estado NVARCHAR(20) CHECK (Estado IN ('Pendiente', 'Procesando', 'Despachado', 'Entregado')),
    GastosEnvio DECIMAL(10, 2) DEFAULT 0
);
```

#### Tabla: `DetallePedidos`
Relaciona los productos y cantidades dentro de cada pedido.

```sql
CREATE TABLE DetallePedidos (
    DetallePedidoID INT PRIMARY KEY IDENTITY,
    PedidoID INT FOREIGN KEY REFERENCES Pedidos(PedidoID),
    ProductoID INT FOREIGN KEY REFERENCES Productos(ProductoID),
    Cantidad INT NOT NULL CHECK (Cantidad > 0),
    PrecioUnitario DECIMAL(10, 2) NOT NULL
);
```

#### Tabla: `Facturas`
Registra los datos de facturación para cada pedido.

```sql
CREATE TABLE Facturas (
    FacturaID INT PRIMARY KEY IDENTITY,
    PedidoID INT FOREIGN KEY REFERENCES Pedidos(PedidoID),
    FechaEmision DATETIME DEFAULT GETDATE(),
    ImporteTotal DECIMAL(10, 2) NOT NULL,
    NumeroFactura NVARCHAR(50) UNIQUE NOT NULL,
    Descuento DECIMAL(10, 2) DEFAULT 0,
    Impuestos DECIMAL(10, 2) DEFAULT 0
);
```

#### Tabla: `Impuestos`
Mantiene los datos de cada tipo de impuesto aplicado.

```sql
CREATE TABLE Impuestos (
    ImpuestoID INT PRIMARY KEY IDENTITY,
    FacturaID INT FOREIGN KEY REFERENCES Facturas(FacturaID),
    TipoImpuesto NVARCHAR(50) NOT NULL,
    Monto DECIMAL(10, 2) NOT NULL
);
```

#### Tabla: `Despachos`
Almacena la información de los despachos y el estado del envío.

```sql
CREATE TABLE Despachos (
    DespachoID INT PRIMARY KEY IDENTITY,
    PedidoID INT FOREIGN KEY REFERENCES Pedidos(PedidoID),
    FechaDespacho DATETIME DEFAULT GETDATE(),
    EmpresaEnvio NVARCHAR(100),
    NumeroSeguimiento NVARCHAR(50),
    Estado NVARCHAR(20) CHECK (Estado IN ('En camino', 'Entregado', 'Cancelado'))
);
```

### Relaciones y Explicación

1. **Productos:** Contiene todos los productos en inventario con su talla, cantidad disponible y precio.
2. **Clientes:** Almacena los datos de contacto y de acceso de los clientes.
3. **Pedidos y DetallePedidos:** Representan los pedidos realizados por los clientes, con el detalle de productos y cantidades.
4. **Facturas e Impuestos:** Incluyen la información de facturación y cualquier tipo de impuesto aplicado.
5. **Despachos:** Gestiona el seguimiento de envíos, con el estado del despacho y número de seguimiento.

Cada tabla está relacionada para cubrir el flujo de compra, desde la creación del pedido hasta el despacho y facturación del producto. 

Si necesitas realizar ajustes o añadir algún detalle, no dudes en comentarlo.
