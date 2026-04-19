CREATE DATABASE IF NOT EXISTS mi_tienda;
USE mi_tienda;

CREATE TABLE categorias (
  id_categoria INT AUTO_INCREMENT PRIMARY KEY,
  nombre_categoria VARCHAR(50) NOT NULL UNIQUE,
  descripcion TEXT
);

CREATE TABLE productos (
  id_producto INT AUTO_INCREMENT PRIMARY KEY,
  nombre_producto VARCHAR(100) NOT NULL,
  descripcion TEXT,
  precio_unit_producto DECIMAL(10,2) NOT NULL,
  stock_disponible INT NOT NULL,
  fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  id_categoria INT,
  FOREIGN KEY (id_categoria) REFERENCES categorias(id_categoria) ON DELETE SET NULL
);

INSERT INTO categorias (nombre_categoria, descripcion) VALUES
('Tecnología', 'Dispositivos electrónicos y accesorios');

INSERT INTO productos (nombre_producto, descripcion, precio_unit_producto, stock_disponible, id_categoria) VALUES
('Laptop', 'Laptop de alto rendimiento', 3200000.00, 7, 1),
('Mouse', 'Mouse inalámbrico', 50000.00, 25, 1),
('Teclado', 'Teclado mecánico', 120000.00, 18, 1),
('Monitor', 'Monitor Full HD', 800000.00, 10, 1),
('Audífonos', 'Audífonos inalámbricos', 150000.00, 12, 1);
