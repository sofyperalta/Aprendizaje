# Escalabilidad vs Elasticidad en AWS

- **Escalabilidad en AWS:** poder **aumentar la capacidad de tus recursos** cuando hay más carga, con instancias más grandes o con más instancias.
- **Elasticidad en AWS:** que esa capacidad **aumente y disminuya automáticamente** según la demanda, para pagar solo lo que necesitas.

## Escalabilidad

| | Vertical | Horizontal |
|---|---|---|
| **Qué haces** | Cambias el tamaño de la instancia | Añades más instancias |
| **Ejemplo** | De `t3.micro` a `t3.large` | De 2 a 6 instancias EC2 |
| **Parada** | Normalmente sí | No |
| **Límite** | El tamaño más grande que exista | Mucho mayor: sigues añadiendo instancias |

## Elasticidad

En EC2 se consigue con **EC2 Auto Scaling**. Otros servicios ya son elásticos **sin configurar servidores**, como **Lambda** o **S3**.

## EC2 Auto Scaling

**Amazon EC2 Auto Scaling** **añade instancias EC2 cuando sube la demanda y las elimina cuando baja**. También **sustituye las que fallan**, para que siempre haya las necesarias.

> **Analogía:** es el encargado de un supermercado, que abre más cajas cuando hay cola y las cierra cuando se vacía.

Las instancias se organizan en un **Auto Scaling group**, con tres valores:

- **Mínimo:** las instancias que siempre habrá.
- **Deseado:** las que debe haber en este momento. Auto Scaling lo va ajustando.
- **Máximo:** el tope, para controlar el gasto.

**Elastic Load Balancing** (ELB) lo complementa: **reparte el tráfico** entre las instancias que haya en cada momento.

```mermaid
flowchart LR
    U["Usuarios"] --> L["Elastic Load<br/>Balancing"]
    subgraph G["Auto Scaling group"]
        A["EC2"]
        B["EC2"]
        C["EC2 añadida<br/>por la demanda"]
    end
    L --> A
    L --> B
    L -.-> C
```

**Ejemplo:** una tienda funciona con 2 instancias. En Black Friday, Auto Scaling sube hasta 10, y al día siguiente vuelve a 2.

### Formas de escalar

| Tipo           | Cuándo actúa                           | Ejemplo                                  |
| -------------- | -------------------------------------- | ---------------------------------------- |
| **Dinámico**   | Cuando **cambia la demanda**           | Mantener el uso de CPU cerca del 50 %    |
| **Programado** | A una **hora fijada** por ti           | Añadir instancias cada lunes a las 8:00  |
| **Predictivo** | **Antes** del pico, según el historial | Prepararse para la subida de cada mañana |

**Costo:** el servicio es gratis; pagas las instancias y los demás recursos que uses.

**Para recordarlo:** **Auto Scaling** decide **cuántas** instancias hay; **ELB** decide **a cuál** va cada petición.

## Versus

| | Escalabilidad | Elasticidad |
|---|---|---|
| **Qué es** | Poder aumentar la capacidad | Ajustarla automáticamente, hacia arriba y hacia abajo |
| **Cómo se hace en AWS** | Cambiando el tipo de instancia o añadiendo más | Con EC2 Auto Scaling o servicios *serverless* |
| **Beneficio** | Soportar más carga | No pagar capacidad que no usas |

**Para recordarlo:** más grande o más instancias → **escalabilidad**. Añadir y quitar automáticamente → **elasticidad**, con **Auto Scaling**.

Ver también: [[EC2#Escalar verticalmente|Escalar verticalmente]] y [[Modelos de precio]].
