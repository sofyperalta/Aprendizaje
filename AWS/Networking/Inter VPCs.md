# Inter VPCs

Formas de conectar varias [[VPC]] entre sí de manera privada.

## VPC Peering

**VPC Peering** es una **conexión privada y directa entre dos VPC**. Permite que sus recursos se comuniquen usando IP privadas, como si estuvieran en la misma red, sin pasar por Internet.

> **Analogía:** si cada [[VPC]] es una urbanización privada, el peering es un camino privado que une dos de ellas sin salir a la vía pública.

**Ejemplo:** la aplicación está en una VPC y necesita consultar una base de datos que está en otra.

### Cómo se configura

1. Una VPC envía la **solicitud** de peering y la otra la **acepta**.
2. En **ambas** VPC se añade una ruta hacia el rango de IP de la otra.
3. Los Security Groups y las Network ACL deben **permitir el tráfico** (ver [[Dentro de la VPC]]).

| Tabla de rutas de     | Destino       | Enviar a            |
| --------------------- | ------------- | ------------------- |
| VPC A (`10.0.0.0/16`) | `10.1.0.0/16` | Conexión de peering |
| VPC B (`10.1.0.0/16`) | `10.0.0.0/16` | Conexión de peering |

### Características

- **Entre cuentas y regiones:** las VPC pueden ser de distintas cuentas de AWS y de distintas regiones.
- **Rangos sin solaparse:** los CIDR de las dos VPC no pueden coincidir ni solaparse.
- **Coste:** crear la conexión es gratis; se paga la transferencia de datos entre zonas de disponibilidad o regiones.

### No es transitivo

```
VPC A ←──peering──→ VPC B ←──peering──→ VPC C

A y C NO se comunican a través de B
```

Para que A y C se comuniquen, necesitan su propio peering. Por eso se complica al crecer: conectar 10 VPC entre sí requiere 45 conexiones. Con muchas VPC suele ser mejor **Transit Gateway**, que las conecta a través de un punto central.

**Para recordarlo:** VPC Peering es ideal para conectar **pocas VPC**, siempre de dos en dos, y **no es transitivo**.
