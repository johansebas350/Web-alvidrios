create database alvidrios;
use alvidrios;


create table categoria_producto(
id_categoria_producto int primary key not null
auto_increment, nombre_categoria_producto
varchar(50) not null );


create table categoria_Ciudad(
    id_ciudad INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL);
    
    create table Usuario (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(45) NOT NULL,
    apellido VARCHAR(45) NOT NULL,
    documento_id VARCHAR(20) NOT NULL UNIQUE,
    correo VARCHAR(100) NOT NULL UNIQUE,
    telefono VARCHAR(20),
    metodo_pago_id INT,
    username_id INT,
    FOREIGN KEY (metodo_pago_id) REFERENCES Metodo_pago(id_metodo_pago),
    FOREIGN KEY (username_id) REFERENCES User_name(id_username) 
    );

create table Usuarios_has_Producto(
Usuarios_id_Usuarios INT auto_increment primary key,
Productos_idProductos INT auto_increment primary key
);

CREATE TABLE Producto (
    id_producto INT AUTO_INCREMENT PRIMARY KEY,
    descripcion VARCHAR(100) NOT NULL,
    codigo_producto VARCHAR(20) UNIQUE NOT NULL,
    precio_producto DECIMAL(10,2) NOT NULL,
    oficina_id INT,
    FOREIGN KEY (oficina_id) REFERENCES Oficina(id_oficina) 
    );
    
create table Valor_producto (
idValor_producto INT auto_increment primary key,
descripcion VARCHAR(45) not null,
codido_producto VARCHAR(45) not null
);


CREATE TABLE Servicio (
    id_servicio INT AUTO_INCREMENT PRIMARY KEY,
    descripcion VARCHAR(100) NOT NULL,
    precio_servicio DECIMAL(10,2) NOT NULL
);

CREATE TABLE Factura (
    id_factura INT AUTO_INCREMENT PRIMARY KEY,
    fecha DATE NOT NULL,
    descripcion TEXT,
    usuario_id INT,
    FOREIGN KEY (usuario_id) REFERENCES Usuario(id_usuario)
);

CREATE TABLE Factura_detalle (
    id_detalle INT AUTO_INCREMENT PRIMARY KEY,
    factura_id INT,
    producto_id INT,
    servicio_id INT,
    cantidad INT NOT NULL,
    subtotal DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (factura_id) REFERENCES Factura(id_factura),
    FOREIGN KEY (producto_id) REFERENCES Producto(id_producto),
    FOREIGN KEY (servicio_id) REFERENCES Servicio(id_servicio)
);
	create table metodo_pago (
    id_metodo_depago int auto_increment primary key,
    descripcion TEXT
    );
    
    CREATE TABLE User_name(
    id_username INT AUTO_INCREMENT PRIMARY KEY,
    user_name VARCHAR(45) not null,
    clave VARCHAR(45) not null
    ); 
    
