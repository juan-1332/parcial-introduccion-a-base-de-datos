# Diseño de Base de Datos - Tienda de Libros

En este repositorio dejo el desarrollo del examen de Introducción a las Bases de Datos para una tienda de libros que maneja inventario, ventas y clientes.

## Archivos

- **`01_Normalizacion_3FN.xlsx`**: Aquí está todo el proceso de normalización paso a paso desde la tabla inicial (0FN) hasta la Tercera Forma Normal (3FN), con la explicación de cada paso y las decisiones que tomé.
- **`02_Diagrama_Conceptual_ER.md`** (y versión `.pdf`): Diagrama Conceptual Entidad-Relación donde muestro las entidades, cómo se relacionan, sus cardinalidades y las restricciones principales.
- **`03_Diagrama_UML_ER.md`** (y versión `.pdf`): Diagrama UML E-R con la estructura final de la base de datos, incluyendo los atributos, las claves primarias (`PK`), las claves foráneas (`FK`) y las cardinalidades.
- **`Diagramas_Tienda_Libros.pptx`**: Los diagramas los desarrollé principalmente en PowerPoint, pero con ayuda de la IA los pasé a archivos `.md`; en este archivo dejo evidencia de cómo los desarrollé en PowerPoint.

## Decisiones que tomé en el diseño

- Dejé el **`ISBN`** como clave primaria de `LIBRO` porque es un código único que ya identifica cada libro.
- Creé la tabla **`LIBRO_AUTOR`** porque un libro puede tener varios autores y un mismo autor puede escribir varios libros.
- Separé **`PEDIDO`** y **`DETALLE_PEDIDO`** para que en un solo pedido se puedan comprar varios libros y además guardar el precio al que se vendió en ese momento.
- Separé **`TRANSACCION`** y **`METODO_PAGO`** para llevar el control de cada pago sin tener que repetir el nombre del método de pago una y otra vez.
- Saqué **`EDITORIAL`** y **`CATEGORIA`** en tablas aparte para no repetir esos nombres en muchos libros y poder actualizarlos más fácil si cambian.
