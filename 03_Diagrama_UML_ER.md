# Diagrama UML E-R

```mermaid
classDiagram
    class AUTOR {
        +PK INT id_autor
        +VARCHAR nombre
        +VARCHAR apellido
    }

    class EDITORIAL {
        +PK INT id_editorial
        +UK VARCHAR nombre
    }

    class CATEGORIA {
        +PK INT id_categoria
        +UK VARCHAR nombre
    }

    class LIBRO {
        +PK VARCHAR ISBN
        +VARCHAR titulo
        +DATE fecha_publicacion
        +DECIMAL precio
        +INT stock
        +FK INT id_editorial
        +FK INT id_categoria
    }

    class LIBRO_AUTOR {
        +PK_FK VARCHAR ISBN
        +PK_FK INT id_autor
    }

    class CLIENTE {
        +PK INT id_cliente
        +VARCHAR nombre
        +VARCHAR apellido
        +UK VARCHAR correo
        +VARCHAR direccion
        +VARCHAR telefono
    }

    class PEDIDO {
        +PK INT id_pedido
        +FK INT id_cliente
        +DATE fecha_pedido
    }

    class DETALLE_PEDIDO {
        +PK_FK INT id_pedido
        +PK_FK VARCHAR ISBN
        +INT cantidad
        +DECIMAL precio_unitario
    }

    class METODO_PAGO {
        +PK INT id_metodo_pago
        +UK VARCHAR nombre
    }

    class TRANSACCION {
        +PK INT id_transaccion
        +FK INT id_pedido
        +FK INT id_metodo_pago
        +DECIMAL monto
        +DATE fecha_transaccion
    }

    EDITORIAL "1" -- "0..*" LIBRO : publica
    CATEGORIA "1" -- "0..*" LIBRO : clasifica
    LIBRO "1" -- "1..*" LIBRO_AUTOR : tiene
    AUTOR "1" -- "0..*" LIBRO_AUTOR : escribe

    CLIENTE "1" -- "0..*" PEDIDO : realiza
    PEDIDO "1" -- "1..*" DETALLE_PEDIDO : contiene
    LIBRO "1" -- "0..*" DETALLE_PEDIDO : en

    PEDIDO "1" -- "1..*" TRANSACCION : genera
    METODO_PAGO "1" -- "0..*" TRANSACCION : usa
```
