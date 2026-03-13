# Manual Técnico - Proyecto 1
## Sistema de Inventario Tienda De Ropa

*Curso:* Introducción a la Programación y Computación 1  
*Estudiante:* Jonathan Gaitán  
*Carnet:* 202300777  
*Lenguaje:* Java  
*Entorno de desarrollo:* NetBeans  
*Arquitectura:* Modelo - Vista - Controlador (MVC)  

---

# 1. Descripción General del Proyecto

El presente proyecto consiste en el desarrollo de un sistema de escritorio con interfaz gráfica en Java Swing, orientado a la gestión de inventario y ventas. El sistema permite registrar productos, buscar productos, eliminar productos, registrar ventas, generar reportes en formato HTML y mostrar los datos del estudiante.

El programa fue desarrollado utilizando el patrón de arquitectura *Modelo - Vista - Controlador (MVC)*, con el objetivo de separar la lógica del negocio, la interfaz gráfica y el control de eventos.

---

# 2. Objetivos del Sistema

- Administrar productos dentro de un inventario.
- Permitir búsquedas por diferentes criterios.
- Eliminar productos del inventario.
- Registrar ventas y actualizar automáticamente el stock.
- Generar reportes en formato HTML.
- Mostrar los datos del estudiante.

---

# 3. Tecnologías Utilizadas

- *Lenguaje:* Java
- *IDE:* NetBeans
- *Interfaz gráfica:* Java Swing
- *Patrón de diseño:* MVC
- *Persistencia de reportes:* Archivos HTML

---

# 4. Estructura del Proyecto

El proyecto se encuentra organizado en tres paquetes principales:

## 4.1 Paquete logica

Contiene las clases del modelo, encargadas de representar los datos y aplicar la lógica del sistema.

### Clases:
- Producto
- Inventario
- Venta
- GestorVentas
- Reportes

### Responsabilidades:
- Crear y representar objetos producto.
- Almacenar productos en vectores.
- Buscar productos por código, nombre o categoría.
- Eliminar productos del inventario.
- Registrar ventas y actualizar stock.
- Generar reportes HTML.
- Mostrar los datos del estudiante.

---

## 4.2 Paquete diseño

Contiene las vistas del sistema, es decir, las interfaces gráficas desarrolladas con JFrame Forms.

### Clases:
- Main
- MenuInicio
- AgregarProducto
- BuscarProducto
- EliminarProducto
- RegistrarVenta
- ReportesV

### Responsabilidades:
- Mostrar formularios y ventanas.
- Capturar datos del usuario.
- Exponer métodos para que los controladores conecten eventos.

---

## 4.3 Paquete controladores

Contiene los controladores encargados de enlazar la vista con el modelo.

### Clases:
- Controlador
- MIControlador
- AggControlador
- BPControlador
- EPControlador
- RVControlador
- RPTControlador

### Responsabilidades:
- Escuchar eventos de botones.
- Validar datos ingresados.
- Invocar métodos de la lógica.
- Mostrar resultados en la interfaz.

---

# 5. Aplicación del Patrón MVC

El sistema implementa el patrón *Modelo - Vista - Controlador (MVC)* de la siguiente forma:

- *Modelo:* Producto, Inventario, Venta, GestorVentas, Reportes
- *Vista:* MenuInicio, AgregarProducto, BuscarProducto, EliminarProducto, RegistrarVenta, ReportesV
- *Controlador:* MIControlador, AggControlador, BPControlador, EPControlador, RVControlador, RPTControlador

### Beneficios de MVC en este proyecto:
- Mayor organización del código.
- Separación clara de responsabilidades.
- Facilita el mantenimiento y futuras mejoras.
- Reduce el acoplamiento entre lógica e interfaz.

---

# 6. Estructuras de Datos Utilizadas

El proyecto utiliza exclusivamente *vectores (arreglos)*, cumpliendo con las restricciones establecidas.

### Ejemplo principal:

```java
private Producto[] productos;
private Venta[] ventas;