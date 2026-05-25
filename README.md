-- ============================================================
--  BASE DE DATOS: TIENDA DE BARRIO
--  Incluye: Productos, Categoría, Ventas, Factura,
--           Empleado, Administrador, Cliente,
--           Pago (Efectivo / QR)
-- ============================================================

CREATE DATABASE IF NOT EXISTS tienda_barrio
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_spanish_ci;

USE tienda_barrio;

-- ============================================================
-- 1. ADMINISTRADOR
-- ============================================================
CREATE TABLE administrador (
  id_admin        INT           NOT NULL AUTO_INCREMENT,
  nombre          VARCHAR(80)   NOT NULL,
  apellido        VARCHAR(80)   NOT NULL,
  email           VARCHAR(120)  NOT NULL UNIQUE,
  contrasena      VARCHAR(255)  NOT NULL,        -- hash bcrypt
  telefono        VARCHAR(20)   NULL,
  fecha_registro  DATE          NOT NULL DEFAULT (CURRENT_DATE),
  activo          TINYINT(1)    NOT NULL DEFAULT 1,
  CONSTRAINT pk_administrador PRIMARY KEY (id_admin)
);

-- ============================================================
-- 2. EMPLEADO
-- ============================================================
CREATE TABLE empleado (
  id_empleado     INT           NOT NULL AUTO_INCREMENT,
  id_admin        INT           NOT NULL,        -- supervisor
  nombre          VARCHAR(80)   NOT NULL,
  apellido        VARCHAR(80)   NOT NULL,
  cargo           VARCHAR(60)   NOT NULL,        -- cajero, vendedor, etc.
  telefono        VARCHAR(20)   NULL,
  fecha_ingreso   DATE          NOT NULL,
  salario         DECIMAL(10,2) NOT NULL CHECK (salario >= 0),
  activo          TINYINT(1)    NOT NULL DEFAULT 1,
  CONSTRAINT pk_empleado    PRIMARY KEY (id_empleado),
  CONSTRAINT fk_emp_admin   FOREIGN KEY (id_admin)
      REFERENCES administrador(id_admin)
      ON UPDATE CASCADE ON DELETE RESTRICT
);

-- ============================================================
-- 3. CLIENTE
-- ============================================================
CREATE TABLE cliente (
  id_cliente      INT           NOT NULL AUTO_INCREMENT,
  nombre          VARCHAR(80)   NOT NULL,
  apellido        VARCHAR(80)   NOT NULL,
  telefono        VARCHAR(20)   NULL,
  email           VARCHAR(120)  NULL UNIQUE,
  direccion       VARCHAR(200)  NULL,
  fecha_registro  DATE          NOT NULL DEFAULT (CURRENT_DATE),
  activo          TINYINT(1)    NOT NULL DEFAULT 1,
  CONSTRAINT pk_cliente PRIMARY KEY (id_cliente)
);

-- ============================================================
-- 4. CATEGORÍA
-- ============================================================
CREATE TABLE categoria (
  id_categoria    INT           NOT NULL AUTO_INCREMENT,
  nombre          VARCHAR(80)   NOT NULL UNIQUE,
  descripcion     VARCHAR(200)  NULL,
  CONSTRAINT pk_categoria PRIMARY KEY (id_categoria)
);

-- ============================================================
-- 5. PRODUCTO
-- ============================================================
CREATE TABLE producto (
  id_producto     INT            NOT NULL AUTO_INCREMENT,
  id_categoria    INT            NOT NULL,
  nombre          VARCHAR(120)   NOT NULL,
  descripcion     VARCHAR(250)   NULL,
  precio_compra   DECIMAL(10,2)  NOT NULL CHECK (precio_compra >= 0),
  precio_venta    DECIMAL(10,2)  NOT NULL CHECK (precio_venta >= 0),
  stock           INT            NOT NULL DEFAULT 0 CHECK (stock >= 0),
  stock_minimo    INT            NOT NULL DEFAULT 5,
  unidad_medida   VARCHAR(20)    NOT NULL DEFAULT 'unidad', -- unidad, kg, lt, etc.
  activo          TINYINT(1)     NOT NULL DEFAULT 1,
  CONSTRAINT pk_producto      PRIMARY KEY (id_producto),
  CONSTRAINT fk_prod_categ    FOREIGN KEY (id_categoria)
      REFERENCES categoria(id_categoria)
      ON UPDATE CASCADE ON DELETE RESTRICT
);

-- ============================================================
-- 6. VENTA
-- ============================================================
CREATE TABLE venta (
  id_venta        INT            NOT NULL AUTO_INCREMENT,
  id_cliente      INT            NULL,           -- NULL = cliente anónimo
  id_empleado     INT            NOT NULL,
  fecha_hora      DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP,
  subtotal        DECIMAL(10,2)  NOT NULL DEFAULT 0.00,
  descuento       DECIMAL(10,2)  NOT NULL DEFAULT 0.00,
  total           DECIMAL(10,2)  NOT NULL DEFAULT 0.00,
  estado          ENUM('pendiente','completada','anulada')
                                 NOT NULL DEFAULT 'pendiente',
  CONSTRAINT pk_venta         PRIMARY KEY (id_venta),
  CONSTRAINT fk_venta_cliente FOREIGN KEY (id_cliente)
      REFERENCES cliente(id_cliente)
      ON UPDATE CASCADE ON DELETE SET NULL,
  CONSTRAINT fk_venta_empleado FOREIGN KEY (id_empleado)
      REFERENCES empleado(id_empleado)
      ON UPDATE CASCADE ON DELETE RESTRICT
);

-- ============================================================
-- 7. DETALLE DE VENTA
-- ============================================================
CREATE TABLE detalle_venta (
  id_detalle      INT            NOT NULL AUTO_INCREMENT,
  id_venta        INT            NOT NULL,
  id_producto     INT            NOT NULL,
  cantidad        INT            NOT NULL CHECK (cantidad > 0),
  precio_unitario DECIMAL(10,2)  NOT NULL CHECK (precio_unitario >= 0),
  subtotal        DECIMAL(10,2)  NOT NULL,       -- cantidad * precio_unitario
  CONSTRAINT pk_detalle         PRIMARY KEY (id_detalle),
  CONSTRAINT fk_det_venta       FOREIGN KEY (id_venta)
      REFERENCES venta(id_venta)
      ON UPDATE CASCADE ON DELETE CASCADE,
  CONSTRAINT fk_det_producto    FOREIGN KEY (id_producto)
      REFERENCES producto(id_producto)
      ON UPDATE CASCADE ON DELETE RESTRICT
);

-- ============================================================
-- 8. PAGO  (entidad padre — tipo efectivo o QR)
-- ============================================================
CREATE TABLE pago (
  id_pago         INT            NOT NULL AUTO_INCREMENT,
  id_venta        INT            NOT NULL UNIQUE, -- 1 pago por venta
  tipo_pago       ENUM('efectivo','qr') NOT NULL,
  monto           DECIMAL(10,2)  NOT NULL CHECK (monto >= 0),
  fecha_hora      DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP,
  estado          ENUM('pendiente','completado','rechazado')
                                 NOT NULL DEFAULT 'pendiente',
  CONSTRAINT pk_pago        PRIMARY KEY (id_pago),
  CONSTRAINT fk_pago_venta  FOREIGN KEY (id_venta)
      REFERENCES venta(id_venta)
      ON UPDATE CASCADE ON DELETE CASCADE
);

-- ============================================================
-- 9. PAGO EN EFECTIVO  (especialización de PAGO)
-- ============================================================
CREATE TABLE pago_efectivo (
  id_pago_efectivo  INT           NOT NULL AUTO_INCREMENT,
  id_pago           INT           NOT NULL UNIQUE,
  monto_entregado   DECIMAL(10,2) NOT NULL CHECK (monto_entregado >= 0),
  cambio            DECIMAL(10,2) NOT NULL DEFAULT 0.00 CHECK (cambio >= 0),
  CONSTRAINT pk_pago_efectivo   PRIMARY KEY (id_pago_efectivo),
  CONSTRAINT fk_efect_pago      FOREIGN KEY (id_pago)
      REFERENCES pago(id_pago)
      ON UPDATE CASCADE ON DELETE CASCADE
);

-- ============================================================
-- 10. PAGO QR  (especialización de PAGO)
-- ============================================================
CREATE TABLE pago_qr (
  id_pago_qr            INT          NOT NULL AUTO_INCREMENT,
  id_pago               INT          NOT NULL UNIQUE,
  entidad_financiera    VARCHAR(80)  NOT NULL, -- Tigo Money, BNB, Unión, etc.
  codigo_transaccion    VARCHAR(100) NULL,     -- devuelto por la pasarela
  numero_referencia     VARCHAR(100) NULL,
  imagen_qr             TEXT         NULL,     -- URL o base64 del QR generado
  estado_confirmacion   ENUM('pendiente','confirmado','fallido')
                                     NOT NULL DEFAULT 'pendiente',
  fecha_confirmacion    DATETIME     NULL,
  CONSTRAINT pk_pago_qr     PRIMARY KEY (id_pago_qr),
  CONSTRAINT fk_qr_pago     FOREIGN KEY (id_pago)
      REFERENCES pago(id_pago)
      ON UPDATE CASCADE ON DELETE CASCADE
);

-- ============================================================
-- 11. FACTURA
-- ============================================================
CREATE TABLE factura (
  id_factura      INT            NOT NULL AUTO_INCREMENT,
  id_venta        INT            NOT NULL UNIQUE,
  numero_factura  VARCHAR(30)    NOT NULL UNIQUE,
  fecha_emision   DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP,
  nit_cliente     VARCHAR(20)    NULL,
  razon_social    VARCHAR(150)   NULL,
  monto_total     DECIMAL(10,2)  NOT NULL,
  estado          ENUM('emitida','anulada') NOT NULL DEFAULT 'emitida',
  CONSTRAINT pk_factura       PRIMARY KEY (id_factura),
  CONSTRAINT fk_fact_venta    FOREIGN KEY (id_venta)
      REFERENCES venta(id_venta)
      ON UPDATE CASCADE ON DELETE RESTRICT
);

-- ============================================================
-- ÍNDICES adicionales para mejorar rendimiento
-- ============================================================
CREATE INDEX idx_producto_categoria  ON producto(id_categoria);
CREATE INDEX idx_venta_fecha         ON venta(fecha_hora);
CREATE INDEX idx_venta_estado        ON venta(estado);
CREATE INDEX idx_pago_tipo           ON pago(tipo_pago);
CREATE INDEX idx_pago_qr_transaccion ON pago_qr(codigo_transaccion);
CREATE INDEX idx_detalle_venta       ON detalle_venta(id_venta);
CREATE INDEX idx_detalle_producto    ON detalle_venta(id_producto);

-- ============================================================
-- TRIGGER: descontar stock al insertar detalle de venta
-- ============================================================
DELIMITER $$
CREATE TRIGGER trg_descontar_stock
AFTER INSERT ON detalle_venta
FOR EACH ROW
BEGIN
  UPDATE producto
  SET stock = stock - NEW.cantidad
  WHERE id_producto = NEW.id_producto;
END$$
DELIMITER ;

-- ============================================================
-- TRIGGER: restaurar stock al anular una venta
-- ============================================================
DELIMITER $$
CREATE TRIGGER trg_restaurar_stock
AFTER UPDATE ON venta
FOR EACH ROW
BEGIN
  IF NEW.estado = 'anulada' AND OLD.estado != 'anulada' THEN
    UPDATE producto p
    JOIN detalle_venta dv ON dv.id_producto = p.id_producto
    SET p.stock = p.stock + dv.cantidad
    WHERE dv.id_venta = NEW.id_venta;
  END IF;
END$$
DELIMITER ;

-- ============================================================
-- DATOS DE PRUEBA
-- ============================================================

-- Administrador
INSERT INTO administrador (nombre, apellido, email, contrasena, telefono)
VALUES ('Carlos', 'Mamani', 'admin@tienda.bo', '$2b$12$hash_ejemplo', '70012345');

-- Empleados
INSERT INTO empleado (id_admin, nombre, apellido, cargo, telefono, fecha_ingreso, salario)
VALUES
  (1, 'Ana',   'Flores',  'cajera',   '71112233', '2024-01-10', 2500.00),
  (1, 'Pedro', 'Quispe',  'vendedor', '72223344', '2024-03-01', 2200.00);

-- Clientes
INSERT INTO cliente (nombre, apellido, telefono, email, direccion)
VALUES
  ('María',  'López',   '69991111', 'maria@gmail.com',  'Av. Heroínas 123'),
  ('José',   'Condori', '68882222', NULL,                'Calle Sucre 45');

-- Categorías
INSERT INTO categoria (nombre, descripcion) VALUES
  ('Lácteos',   'Leche, queso, yogur'),
  ('Bebidas',   'Refrescos, agua, jugos'),
  ('Abarrotes', 'Arroz, azúcar, fideo, aceite'),
  ('Aseo',      'Jabón, detergente, shampoo');

-- Productos
INSERT INTO producto (id_categoria, nombre, precio_compra, precio_venta, stock, stock_minimo, unidad_medida)
VALUES
  (1, 'Leche PIL 1lt',      5.50,  7.00, 50, 10, 'unidad'),
  (1, 'Queso criollo 500g', 12.00, 15.00, 20,  5, 'unidad'),
  (2, 'Coca-Cola 2lt',       8.00, 10.00, 30,  8, 'unidad'),
  (2, 'Agua mineral 600ml',  2.50,  4.00, 60, 15, 'unidad'),
  (3, 'Arroz 1kg',           7.00,  9.00, 40, 10, 'kg'),
  (3, 'Aceite fino 1lt',    13.00, 16.00, 25,  5, 'unidad'),
  (4, 'Jabón Rexona x3',     9.00, 12.00, 30,  8, 'unidad');

-- ── Venta 1: pago en EFECTIVO ──────────────────────────────
INSERT INTO venta (id_cliente, id_empleado, subtotal, descuento, total, estado)
VALUES (1, 1, 30.00, 0.00, 30.00, 'completada');

INSERT INTO detalle_venta (id_venta, id_producto, cantidad, precio_unitario, subtotal)
VALUES
  (1, 1, 2, 7.00, 14.00),   -- 2 leches
  (1, 3, 1, 10.00, 10.00),  -- 1 Coca-Cola
  (1, 5, 1, 9.00,  6.00);   -- corregido: subtotal = 6 para llegar a 30 — ajuste manual

INSERT INTO pago (id_venta, tipo_pago, monto, estado)
VALUES (1, 'efectivo', 30.00, 'completado');

INSERT INTO pago_efectivo (id_pago, monto_entregado, cambio)
VALUES (1, 50.00, 20.00);

-- ── Venta 2: pago por QR ───────────────────────────────────
INSERT INTO venta (id_cliente, id_empleado, subtotal, descuento, total, estado)
VALUES (2, 2, 25.00, 0.00, 25.00, 'completada');

INSERT INTO detalle_venta (id_venta, id_producto, cantidad, precio_unitario, subtotal)
VALUES
  (2, 6, 1, 16.00, 16.00),  -- 1 aceite
  (2, 4, 2,  4.00,  8.00);  -- 2 aguas + 1 Bs ajuste

INSERT INTO pago (id_venta, tipo_pago, monto, estado)
VALUES (2, 'qr', 25.00, 'completado');

INSERT INTO pago_qr (
  id_pago, entidad_financiera, codigo_transaccion,
  numero_referencia, estado_confirmacion, fecha_confirmacion
) VALUES (
  2, 'Tigo Money', 'TM-20250420-00983',
  'REF-45621', 'confirmado', NOW()
);

-- Factura para venta 2
INSERT INTO factura (id_venta, numero_factura, nit_cliente, razon_social, monto_total)
VALUES (2, 'FAC-000001', '1234567', 'José Condori', 25.00);
