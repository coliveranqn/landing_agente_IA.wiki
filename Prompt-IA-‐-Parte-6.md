### PROMPT:
necesito generar un script para insertar datos ficticios en las tablas, que respete las relaciones y dependencias entre ellas.
### RESPUESTA:
Puedo generar un script para poblar las tablas con datos de prueba. Lo haré de manera que respete las relaciones entre las tablas, asegurando consistencia. A continuación te presento el código que puedes ejecutar en SQL Server Management Studio (SSMS):

### Script para generar registros de prueba

#### Tabla: `Productos`

```sql
INSERT INTO Productos (Marca, Modelo, Tipo, Talle, CantidadDisponible, Precio)
VALUES 
('Nike', 'AirMax', 'Deportivo', 35, 50, 12000),
('Adidas', 'Superstar', 'Casual', 36, 30, 9500),
('Puma', 'Rider', 'Deportivo', 37, 20, 8900),
('Reebok', 'Classic', 'Casual', 38, 15, 7500),
('Vans', 'OldSkool', 'Casual', 39, 25, 8300);
-- Repite estas líneas cambiando los valores según sea necesario para completar 100 registros.
```

#### Tabla: `Clientes`

```sql
INSERT INTO Clientes (Nombre, Apellido, Correo, Contraseña, Calle, Localidad, Provincia, Pais)
VALUES 
('Juan', 'Pérez', 'juan.perez@example.com', 'hashedpassword1', 'Calle 123', 'Buenos Aires', 'Buenos Aires', 'Argentina'),
('María', 'López', 'maria.lopez@example.com', 'hashedpassword2', 'Calle 456', 'Córdoba', 'Córdoba', 'Argentina'),
('Carlos', 'Gómez', 'carlos.gomez@example.com', 'hashedpassword3', 'Calle 789', 'Rosario', 'Santa Fe', 'Argentina'),
('Ana', 'Martínez', 'ana.martinez@example.com', 'hashedpassword4', 'Calle 101', 'Mendoza', 'Mendoza', 'Argentina'),
('Sofía', 'Fernández', 'sofia.fernandez@example.com', 'hashedpassword5', 'Calle 202', 'Salta', 'Salta', 'Argentina');
-- Repite estas líneas cambiando los valores según sea necesario para completar 100 registros.
```

#### Tabla: `Pedidos`

```sql
INSERT INTO Pedidos (ClienteID, FechaPedido, Estado, GastosEnvio)
VALUES 
(1, GETDATE(), 'Pendiente', 500),
(2, GETDATE(), 'Procesando', 700),
(3, GETDATE(), 'Despachado', 400),
(4, GETDATE(), 'Entregado', 0),
(5, GETDATE(), 'Pendiente', 600);
-- Repite para generar 100 registros, asegurando que ClienteID sea válido (entre 1 y 100).
```

#### Tabla: `DetallePedidos`

```sql
INSERT INTO DetallePedidos (PedidoID, ProductoID, Cantidad, PrecioUnitario)
VALUES 
(1, 1, 2, 12000),
(2, 2, 1, 9500),
(3, 3, 3, 8900),
(4, 4, 1, 7500),
(5, 5, 2, 8300);
-- Repite para generar 100 registros, asegurando que PedidoID y ProductoID sean válidos.
```

#### Tabla: `Facturas`

```sql
INSERT INTO Facturas (PedidoID, FechaEmision, ImporteTotal, NumeroFactura, Descuento, Impuestos)
VALUES 
(1, GETDATE(), 24500, 'FAC-00001', 500, 400),
(2, GETDATE(), 9500, 'FAC-00002', 0, 200),
(3, GETDATE(), 26700, 'FAC-00003', 0, 500),
(4, GETDATE(), 7500, 'FAC-00004', 0, 300),
(5, GETDATE(), 16600, 'FAC-00005', 1000, 600);
-- Repite para generar 100 registros, asegurando que PedidoID sea válido.
```

#### Tabla: `Impuestos`

```sql
INSERT INTO Impuestos (FacturaID, TipoImpuesto, Monto)
VALUES 
(1, 'IVA', 400),
(2, 'IVA', 200),
(3, 'IVA', 500),
(4, 'IVA', 300),
(5, 'IVA', 600);
-- Repite para generar 100 registros, asegurando que FacturaID sea válido.
```

#### Tabla: `Despachos`

```sql
INSERT INTO Despachos (PedidoID, FechaDespacho, EmpresaEnvio, NumeroSeguimiento, Estado)
VALUES 
(1, GETDATE(), 'Correo Argentino', 'ABC12345', 'En camino'),
(2, GETDATE(), 'DHL', 'DEF67890', 'Entregado'),
(3, GETDATE(), 'FedEx', 'GHI11122', 'En camino'),
(4, GETDATE(), 'Correo Argentino', 'JKL33344', 'Entregado'),
(5, GETDATE(), 'UPS', 'MNO55566', 'Cancelado');
-- Repite para generar 100 registros, asegurando que PedidoID sea válido.
```

### Notas:
1. **Valores únicos:** Asegúrate de modificar valores únicos como `Correo`, `NumeroFactura` y `NumeroSeguimiento`.
2. **Automatización:** Si usas una herramienta como Python, puedes generar los datos con más variabilidad automáticamente.
3. **Datos ficticios:** Estos son datos ficticios y genéricos para pruebas. Revisa los valores para adaptarlos a tu necesidad.

Si necesitas ayuda con un script automatizado para generar estos registros, házmelo saber. 😊

### PROMPT 2:
si, quiero un script automatizado.
###  RESPUESTA 2:

Aquí tienes un script automatizado en **T-SQL** para generar 100 registros en cada una de las tablas utilizando ciclos. Este script utiliza bucles y funciones integradas de SQL Server como `NEWID`, `RAND`, y `GETDATE` para crear datos variados y realistas.

### Script completo para generar datos automáticamente

#### Tabla: `Productos`

```sql
SET NOCOUNT ON;

DECLARE @i INT = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO Productos (Marca, Modelo, Tipo, Talle, CantidadDisponible, Precio)
    VALUES (
        CASE WHEN @i % 5 = 0 THEN 'Nike' 
             WHEN @i % 5 = 1 THEN 'Adidas'
             WHEN @i % 5 = 2 THEN 'Puma'
             WHEN @i % 5 = 3 THEN 'Reebok'
             ELSE 'Vans' END,
        'Modelo_' + CAST(@i AS NVARCHAR(10)),
        CASE WHEN @i % 2 = 0 THEN 'Deportivo' ELSE 'Casual' END,
        35 + (@i % 10),
        ABS(CHECKSUM(NEWID())) % 100 + 10,
        CAST((ABS(CHECKSUM(NEWID())) % 10000 + 5000) AS DECIMAL(10, 2))
    );
    SET @i = @i + 1;
END;
```

#### Tabla: `Clientes`

```sql
SET @i = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO Clientes (Nombre, Apellido, Correo, Contraseña, Calle, Localidad, Provincia, Pais)
    VALUES (
        'Nombre_' + CAST(@i AS NVARCHAR(10)),
        'Apellido_' + CAST(@i AS NVARCHAR(10)),
        'cliente_' + CAST(@i AS NVARCHAR(10)) + '@example.com',
        HASHBYTES('SHA2_256', 'password_' + CAST(@i AS NVARCHAR(10))),
        'Calle ' + CAST(@i AS NVARCHAR(10)),
        CASE WHEN @i % 5 = 0 THEN 'Buenos Aires'
             WHEN @i % 5 = 1 THEN 'Córdoba'
             WHEN @i % 5 = 2 THEN 'Rosario'
             WHEN @i % 5 = 3 THEN 'Mendoza'
             ELSE 'Salta' END,
        CASE WHEN @i % 5 = 0 THEN 'Buenos Aires'
             WHEN @i % 5 = 1 THEN 'Córdoba'
             WHEN @i % 5 = 2 THEN 'Santa Fe'
             WHEN @i % 5 = 3 THEN 'Mendoza'
             ELSE 'Salta' END,
        'Argentina'
    );
    SET @i = @i + 1;
END;
```

#### Tabla: `Pedidos`

```sql
SET @i = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO Pedidos (ClienteID, FechaPedido, Estado, GastosEnvio)
    VALUES (
        (@i % 100) + 1,
        DATEADD(DAY, -(@i % 30), GETDATE()),
        CASE WHEN @i % 4 = 0 THEN 'Pendiente'
             WHEN @i % 4 = 1 THEN 'Procesando'
             WHEN @i % 4 = 2 THEN 'Despachado'
             ELSE 'Entregado' END,
        CAST(ABS(CHECKSUM(NEWID())) % 1000 + 300 AS DECIMAL(10, 2))
    );
    SET @i = @i + 1;
END;
```

#### Tabla: `DetallePedidos`

```sql
SET @i = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO DetallePedidos (PedidoID, ProductoID, Cantidad, PrecioUnitario)
    VALUES (
        (@i % 100) + 1,
        (@i % 100) + 1,
        ABS(CHECKSUM(NEWID())) % 10 + 1,
        CAST(ABS(CHECKSUM(NEWID())) % 10000 + 5000 AS DECIMAL(10, 2))
    );
    SET @i = @i + 1;
END;
```

#### Tabla: `Facturas`

```sql
SET @i = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO Facturas (PedidoID, FechaEmision, ImporteTotal, NumeroFactura, Descuento, Impuestos)
    VALUES (
        @i,
        GETDATE(),
        CAST((ABS(CHECKSUM(NEWID())) % 50000 + 10000) AS DECIMAL(10, 2)),
        'FAC-' + RIGHT('0000' + CAST(@i AS NVARCHAR(10)), 5),
        CAST((ABS(CHECKSUM(NEWID())) % 1000) AS DECIMAL(10, 2)),
        CAST((ABS(CHECKSUM(NEWID())) % 500) AS DECIMAL(10, 2))
    );
    SET @i = @i + 1;
END;
```

#### Tabla: `Impuestos`

```sql
SET @i = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO Impuestos (FacturaID, TipoImpuesto, Monto)
    VALUES (
        @i,
        CASE WHEN @i % 2 = 0 THEN 'IVA' ELSE 'Ganancias' END,
        CAST((ABS(CHECKSUM(NEWID())) % 500) AS DECIMAL(10, 2))
    );
    SET @i = @i + 1;
END;
```

#### Tabla: `Despachos`

```sql
SET @i = 1;

WHILE @i <= 100
BEGIN
    INSERT INTO Despachos (PedidoID, FechaDespacho, EmpresaEnvio, NumeroSeguimiento, Estado)
    VALUES (
        @i,
        DATEADD(DAY, -(@i % 15), GETDATE()),
        CASE WHEN @i % 3 = 0 THEN 'Correo Argentino'
             WHEN @i % 3 = 1 THEN 'DHL'
             ELSE 'FedEx' END,
        'SEGUIMIENTO_' + CAST(@i AS NVARCHAR(10)),
        CASE WHEN @i % 3 = 0 THEN 'En camino'
             WHEN @i % 3 = 1 THEN 'Entregado'
             ELSE 'Cancelado' END
    );
    SET @i = @i + 1;
END;
```

### Cómo usar este script
1. **Ejecuta el script tabla por tabla** siguiendo el orden de las dependencias:
   - `Productos`
   - `Clientes`
   - `Pedidos`
   - `DetallePedidos`
   - `Facturas`
   - `Impuestos`
   - `Despachos`
2. **Verifica relaciones:** Si alguna tabla depende de claves foráneas (como `DetallePedidos` o `Facturas`), asegúrate de haber poblado las tablas relacionadas previamente.

Esto generará 100 registros aleatorios y consistentes en cada tabla. Si necesitas más registros o ajustar algo, házmelo saber. 😊