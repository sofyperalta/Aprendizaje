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

```mermaid
flowchart LR
    A["VPC A"] <-->|peering| B["VPC B"]
    B <-->|peering| C["VPC C"]
```

Aunque las dos estén conectadas a B, **A y C no se comunican a través de ella**.

Para que A y C se comuniquen, necesitan su propio peering. Por eso se complica al crecer: conectar 10 VPC entre sí requiere 45 conexiones. Con muchas VPC suele ser mejor **Transit Gateway**, que las conecta a través de un punto central.

**Para recordarlo:** VPC Peering es ideal para conectar **pocas VPC**, siempre de dos en dos, y **no es transitivo**.

## Transit Gateway

Un **Transit Gateway** (TGW) es un **punto central que conecta muchas VPC y redes locales** (*on-premises*). Cada VPC se conecta una sola vez al Transit Gateway, y este dirige el tráfico entre todas.

> **Analogía:** si el peering es un camino privado entre dos urbanizaciones, el Transit Gateway es una rotonda central a la que se conectan todas.

**Ejemplo:** una empresa con 20 VPC y una oficina que necesitan comunicarse entre sí.

```mermaid
flowchart TD
    A["VPC A"] <--> T(("Transit<br/>Gateway"))
    B["VPC B"] <--> T
    T <--> C["VPC C"]
    T <-->|VPN| O["Oficina"]
```

### Cómo se configura

1. Se crea el Transit Gateway en una región.
2. Se conecta cada VPC mediante un ***attachment***, eligiendo una subred en cada zona de disponibilidad que se vaya a usar.
3. En la tabla de rutas de cada VPC se añade una ruta hacia las demás redes a través del Transit Gateway.
4. Los Security Groups y las Network ACL deben **permitir el tráfico** (ver [[Dentro de la VPC]]).

### Características

- **Es transitivo:** si A y C están conectadas al Transit Gateway, pueden comunicarse sin una conexión propia entre ellas.
- **Tablas de rutas propias:** permiten decidir qué redes se comunican. Por ejemplo, aislar desarrollo de producción.
- **Redes locales:** admite conexiones por VPN y Direct Connect.
- **Entre cuentas y regiones:** se comparte con otras cuentas mediante AWS RAM. Es un servicio regional: para unir regiones se conectan dos Transit Gateway entre sí.
- **Coste:** se paga por hora por cada conexión y por GB procesado.

## VPC Peering vs. Transit Gateway

| | VPC Peering | Transit Gateway |
|---|---|---|
| **Conexión** | Directa, de dos en dos | A través de un punto central |
| **Transitivo** | No | Sí |
| **Conectar 10 VPC entre sí** | 45 conexiones | 10 conexiones |
| **Redes locales (VPN, Direct Connect)** | No | Sí |
| **Coste** | Solo la transferencia de datos | Por hora por conexión y por GB procesado |
| **Ideal para** | Pocas VPC | Muchas VPC o redes híbridas |

**Para recordarlo:** pocas VPC y menor coste → **VPC Peering**. Muchas VPC o conexión con redes locales → **Transit Gateway**.
