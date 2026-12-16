# Diagrama Conceptual Entidad-Relación (E-R)

```mermaid
flowchart TB
    AUTOR["AUTOR\n(id_autor*, nombre, apellido)"]
    EDITORIAL["EDITORIAL\n(id_editorial*, nombre)"]
    CATEGORIA["CATEGORIA\n(id_categoria*, nombre)"]
    LIBRO["LIBRO\n(ISBN*, titulo, fecha_publicacion, precio, stock)"]
    CLIENTE["CLIENTE\n(id_cliente*, nombre, apellido, correo, direccion, telefono)"]
    PEDIDO["PEDIDO\n(id_pedido*, fecha_pedido)"]
    TRANSACCION["TRANSACCION\n(id_transaccion*, monto, fecha_transaccion)"]
    METODO_PAGO["METODO_PAGO\n(id_metodo_pago*, nombre)"]

    R_ESCRIBE{"escribe"}
    R_PUBLICA{"publica"}
    R_PERTENECE{"pertenece a"}
    R_CONTIENE{"contiene\n[cantidad, precio_unitario]"}
    R_REALIZA{"realiza"}
    R_GENERA{"genera"}
    R_USA{"utiliza"}

    AUTOR ---|"M"| R_ESCRIBE
    R_ESCRIBE ---|"N"| LIBRO

    EDITORIAL ---|"1"| R_PUBLICA
    R_PUBLICA ---|"N"| LIBRO

    CATEGORIA ---|"1"| R_PERTENECE
    R_PERTENECE ---|"N"| LIBRO

    PEDIDO ---|"M"| R_CONTIENE
    R_CONTIENE ---|"N"| LIBRO

    CLIENTE ---|"1"| R_REALIZA
    R_REALIZA ---|"N"| PEDIDO

    PEDIDO ---|"1"| R_GENERA
    R_GENERA ---|"1..N"| TRANSACCION

    METODO_PAGO ---|"1"| R_USA
    R_USA ---|"N"| TRANSACCION
```

## Restricciones
- `ISBN` y `correo` del cliente deben ser únicos.
- `precio > 0`, `stock >= 0`, `cantidad >= 1`, `precio_unitario > 0` y `monto > 0`.
- Todo libro tiene al menos un autor, una editorial y una categoría; todo pedido pertenece a un cliente y contiene al menos un libro.
