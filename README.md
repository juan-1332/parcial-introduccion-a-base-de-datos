# Diseño de Base de Datos — Tienda de Libros

Repositorio con el desarrollo del examen de Introducción a las Bases de Datos para una tienda de libros (inventario, ventas y clientes).

## Archivos

- **`01_Normalizacion_3FN.xlsx`**: Proceso de normalización paso a paso (0FN, 1FN, 2FN y 3FN) con sus justificaciones y decisiones de diseño.
- **`02_Diagrama_Conceptual_ER.pdf`**: Diagrama Conceptual Entidad-Relación con entidades, relaciones, cardinalidades y restricciones.
- **`03_Diagrama_UML_ER.pdf`**: Diagrama UML E-R con la estructura final, atributos, claves primarias (`PK`), claves foráneas (`FK`) y cardinalidades.

## Decisiones de diseño

- Se usa **`ISBN`** como clave primaria de `LIBRO` por ser un código único para cada edición.
- Se crea **`LIBRO_AUTOR`** porque un libro puede tener varios autores y un autor puede escribir varios libros.
- Se separa **`PEDIDO`** y **`DETALLE_PEDIDO`** para permitir varios libros por pedido y conservar el precio del momento de la venta.
- Se separa **`TRANSACCION`** y **`METODO_PAGO`** para registrar cada pago sin repetir los métodos de pago.
- Se crean **`EDITORIAL`** y **`CATEGORIA`** para no repetir nombres y facilitar su actualización.
