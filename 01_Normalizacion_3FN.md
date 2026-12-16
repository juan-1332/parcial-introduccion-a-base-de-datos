# Normalización de Base de Datos (0FN a 3FN) - Tienda de Libros

Versión en Markdown del archivo `01_Normalizacion_3FN.xlsx` para facilitar su visualización directa en GitHub.

## Contenido

- [0FN - Tabla Inicial](#0fn---tabla-inicial)
- [Primera Forma Normal (1FN)](#primera-forma-normal-1fn)
- [Segunda Forma Normal (2FN)](#segunda-forma-normal-2fn)
- [Tercera Forma Normal (3FN)](#tercera-forma-normal-3fn)
- [Decisiones de Diseño](#decisiones-de-diseño)

---

## 0FN - Tabla Inicial

| ISBN | Título | Autor | Fecha Publicación | Editorial | Categoría | Precio | Stock | Cliente | Correo Cliente | Dirección Cliente | Teléfono Cliente | Método Pago | Monto |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 978-3-16-148410-0 | El Principito | Antoine de Saint-Exupéry | 1943-04-06 | Gallimard | Infantil | 10 | 50 | Juan Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 | Tarjeta Crédito | 10 |
| 978-0-14-143960-0 | Orgullo y Prejuicio | Jane Austen | 1813-01-28 | Penguin Classics | Romance | 15 | 30 | María García | maria.garcia@email.com | Avenida Siempreviva 456 | 3109876543 | PayPal | 15 |
| 978-0-553-21311-7 | 1984 | George Orwell | 1949-06-08 | Signet Classics | Ciencia Ficción | 20 | 20 | Juan Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 | Tarjeta Crédito | 20 |

### Problemas identificados

- Se repiten los datos del cliente (Juan Pérez aparece en dos filas con la misma dirección, correo y teléfono).
- No se puede registrar un libro nuevo sin una venta ni un cliente sin un pedido.
- Si se borra una venta, se pierde la información del cliente y del libro.
- Nombre y apellido del autor y del cliente están juntos en una sola columna y falta un identificador de pedido.

---

## Primera Forma Normal (1FN)

> **Justificación:** Se separan nombre y apellido en Autor y Cliente para que cada celda tenga un solo dato. Se agregan `id_pedido`, `id_cliente` y `cantidad`, y se define la clave primaria compuesta `(id_pedido, ISBN)` para identificar cada registro.

### `VENTAS_1FN`

| id_pedido (PK) | ISBN (PK) | titulo | nombre_autor | apellido_autor | fecha_publicacion | editorial | categoria | precio | stock | id_cliente | nombre_cliente | apellido_cliente | correo_cliente | direccion_cliente | telefono_cliente | cantidad | metodo_pago | monto |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| 1 | 978-3-16-148410-0 | El Principito | Antoine | de Saint-Exupéry | 1943-04-06 | Gallimard | Infantil | 10 | 50 | 1 | Juan | Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 | 1 | Tarjeta Crédito | 10 |
| 2 | 978-0-14-143960-0 | Orgullo y Prejuicio | Jane | Austen | 1813-01-28 | Penguin Classics | Romance | 15 | 30 | 2 | María | García | maria.garcia@email.com | Avenida Siempreviva 456 | 3109876543 | 1 | PayPal | 15 |
| 3 | 978-0-553-21311-7 | 1984 | George | Orwell | 1949-06-08 | Signet Classics | Ciencia Ficción | 20 | 20 | 1 | Juan | Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 | 1 | Tarjeta Crédito | 20 |

---

## Segunda Forma Normal (2FN)

> **Justificación:** Se eliminan dependencias parciales. Los datos propios del libro dependen solo de `ISBN` (pasan a `LIBRO`); los datos generales de la compra dependen solo de `id_pedido` (pasan a `PEDIDO`); `cantidad` y `precio_unitario` dependen de ambos (quedan en `DETALLE_PEDIDO`).

### `LIBRO`

| ISBN (PK) | titulo | nombre_autor | apellido_autor | fecha_publicacion | editorial | categoria | precio | stock |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| 978-3-16-148410-0 | El Principito | Antoine | de Saint-Exupéry | 1943-04-06 | Gallimard | Infantil | 10 | 50 |
| 978-0-14-143960-0 | Orgullo y Prejuicio | Jane | Austen | 1813-01-28 | Penguin Classics | Romance | 15 | 30 |
| 978-0-553-21311-7 | 1984 | George | Orwell | 1949-06-08 | Signet Classics | Ciencia Ficción | 20 | 20 |

### `PEDIDO`

| id_pedido (PK) | fecha_pedido | id_cliente | nombre_cliente | apellido_cliente | correo_cliente | direccion_cliente | telefono_cliente | metodo_pago | monto |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | 2024-01-10 | 1 | Juan | Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 | Tarjeta Crédito | 10 |
| 2 | 2024-01-11 | 2 | María | García | maria.garcia@email.com | Avenida Siempreviva 456 | 3109876543 | PayPal | 15 |
| 3 | 2024-01-12 | 1 | Juan | Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 | Tarjeta Crédito | 20 |

### `DETALLE_PEDIDO`

| id_pedido (PK, FK) | ISBN (PK, FK) | cantidad | precio_unitario |
| :---: | :--- | :---: | :---: |
| 1 | 978-3-16-148410-0 | 1 | 10 |
| 2 | 978-0-14-143960-0 | 1 | 15 |
| 3 | 978-0-553-21311-7 | 1 | 20 |

---

## Tercera Forma Normal (3FN)

> **Justificación:** Se eliminan dependencias indirectas. De `PEDIDO` se separan `CLIENTE`, `TRANSACCION` y `METODO_PAGO` para no repetir datos del cliente ni del pago. De `LIBRO` se separan `EDITORIAL`, `CATEGORIA` y `AUTOR` (con la tabla intermedia `LIBRO_AUTOR` para permitir varios autores por libro).

### `AUTOR`

| id_autor (PK) | nombre | apellido |
| :---: | :--- | :--- |
| 1 | Antoine | de Saint-Exupéry |
| 2 | Jane | Austen |
| 3 | George | Orwell |

### `EDITORIAL`

| id_editorial (PK) | nombre |
| :---: | :--- |
| 1 | Gallimard |
| 2 | Penguin Classics |
| 3 | Signet Classics |

### `CATEGORIA`

| id_categoria (PK) | nombre |
| :---: | :--- |
| 1 | Infantil |
| 2 | Romance |
| 3 | Ciencia Ficción |

### `LIBRO`

| ISBN (PK) | titulo | fecha_publicacion | precio | stock | id_editorial (FK) | id_categoria (FK) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 978-3-16-148410-0 | El Principito | 1943-04-06 | 10 | 50 | 1 | 1 |
| 978-0-14-143960-0 | Orgullo y Prejuicio | 1813-01-28 | 15 | 30 | 2 | 2 |
| 978-0-553-21311-7 | 1984 | 1949-06-08 | 20 | 20 | 3 | 3 |

### `LIBRO_AUTOR`

| ISBN (PK, FK) | id_autor (PK, FK) |
| :--- | :---: |
| 978-3-16-148410-0 | 1 |
| 978-0-14-143960-0 | 2 |
| 978-0-553-21311-7 | 3 |

### `CLIENTE`

| id_cliente (PK) | nombre | apellido | correo (UK) | direccion | telefono |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | Juan | Pérez | juan.perez@email.com | Calle Falsa 123 | 3001234567 |
| 2 | María | García | maria.garcia@email.com | Avenida Siempreviva 456 | 3109876543 |

### `PEDIDO`

| id_pedido (PK) | id_cliente (FK) | fecha_pedido |
| :---: | :---: | :--- |
| 1 | 1 | 2024-01-10 |
| 2 | 2 | 2024-01-11 |
| 3 | 1 | 2024-01-12 |

### `DETALLE_PEDIDO`

| id_pedido (PK, FK) | ISBN (PK, FK) | cantidad | precio_unitario |
| :---: | :--- | :---: | :---: |
| 1 | 978-3-16-148410-0 | 1 | 10 |
| 2 | 978-0-14-143960-0 | 1 | 15 |
| 3 | 978-0-553-21311-7 | 1 | 20 |

### `METODO_PAGO`

| id_metodo_pago (PK) | nombre |
| :---: | :--- |
| 1 | Tarjeta Crédito |
| 2 | PayPal |

### `TRANSACCION`

| id_transaccion (PK) | id_pedido (FK) | id_metodo_pago (FK) | monto | fecha_transaccion |
| :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | 1 | 10 | 2024-01-10 |
| 2 | 2 | 2 | 15 | 2024-01-11 |
| 3 | 3 | 1 | 20 | 2024-01-12 |

---

## Decisiones de Diseño

| Decisión | Justificación |
| :--- | :--- |
| ISBN como clave primaria de `LIBRO` | Es un código único estándar para cada edición de libro. |
| Tabla intermedia `LIBRO_AUTOR` | Un libro puede tener varios autores y un autor puede escribir varios libros. |
| Separación de `PEDIDO` y `DETALLE_PEDIDO` | Permite comprar varios libros en un mismo pedido y guardar el precio del momento de la venta. |
| Separación de `TRANSACCION` y `METODO_PAGO` | Permite registrar los pagos de cada pedido sin repetir los nombres de los métodos de pago. |
| Tablas `EDITORIAL` y `CATEGORIA` | Evitan repetir nombres de editoriales y categorías en muchos libros y facilitan su actualización. |
