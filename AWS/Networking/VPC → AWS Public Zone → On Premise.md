# VPC → AWS Public Zone → On Premise

Cómo conectar una [[VPC]] con una red **on-premises**, es decir, la red local de una oficina o un centro de datos propio.

> **Analogía:** es un túnel vigilado que une la urbanización con la oficina, pasando por debajo de la vía pública.

**Ejemplo:** los empleados de una oficina necesitan acceder a una aplicación interna que está en una subred privada.

```mermaid
flowchart LR
    subgraph AWS["AWS"]
        V["VPC"] <--> G["Virtual Private<br/>Gateway"]
    end
    subgraph OP["On-premises"]
        C["Customer<br/>Gateway"] <--> R["Red local"]
    end
    G <==>|"VPN cifrada<br/>por Internet"| C
```

## Virtual Private Gateway

El **Virtual Private Gateway** (VGW) es la **puerta de la VPC hacia la red on-premises**: el extremo de la conexión VPN en el lado de AWS.

- **Se conecta a la VPC:** cada VPC solo puede tener uno conectado a la vez.
- **Necesita rutas:** la tabla de rutas de la subred debe enviar hacia él el tráfico destinado a la red on-premises.
- **Gestionado por AWS:** tiene alta disponibilidad.
- **Sin coste propio:** se paga la conexión VPN, no el gateway.

## VPN Connection

Una **VPN Connection** (*Site-to-Site VPN*) es la **conexión cifrada entre la VPC y la red on-premises**. Viaja por Internet, pero el tráfico va protegido con **IPsec**.

- **Dos túneles:** cada conexión incluye dos, para seguir funcionando si uno falla.
- **Customer Gateway:** representa en AWS el router o firewall de la red on-premises, que es el otro extremo de la conexión.
- **Rápida de montar:** se puede configurar en poco tiempo, porque usa la conexión a Internet que ya existe.
- **Rendimiento variable:** la velocidad y la latencia dependen de Internet.
- **Coste:** se paga por hora de conexión y por la transferencia de datos de salida.

**Para recordarlo:** el **Virtual Private Gateway** es la puerta en el lado de AWS, el **Customer Gateway** es la del lado on-premises, y la **VPN Connection** es el túnel cifrado que las une.

> Para conectar **muchas VPC** con la red on-premises, la VPN puede terminar en un [[Inter VPCs#Transit Gateway|Transit Gateway]] en lugar de un Virtual Private Gateway.

## Direct Connect

**Direct Connect** (DX) es una **conexión física y dedicada entre la red on-premises y AWS**. No pasa por Internet, así que su velocidad y su latencia son más estables.

> **Analogía:** si la VPN es un túnel por debajo de la vía pública, Direct Connect es una carretera privada construida solo para ti.

**Ejemplo:** una empresa que transfiere muchos terabytes al día entre su centro de datos y AWS.

- **Punto de conexión:** el enlace se hace en una *Direct Connect location*, un centro de datos donde AWS tiene sus equipos. Puedes contratarlo directamente o a través de un partner.
- **Tarda en estar listo:** requiere instalación física, así que suele llevar semanas o meses.
- **No va cifrado por defecto:** es privado, pero si necesitas cifrado puedes usar una VPN sobre Direct Connect, o MACsec en las conexiones compatibles.
- **Sin redundancia por defecto:** una sola conexión es un punto único de fallo. Se suele añadir una segunda, o una VPN como respaldo.
- **Coste:** se paga por hora de puerto y por la transferencia de datos de salida, que es más barata por GB que por Internet.

### Customer or partner router

Es el router que está en la *Direct Connect location* y **une la red on-premises con el router de AWS**. Es el extremo de tu lado en la conexión física.

```mermaid
flowchart LR
    R["Red<br/>on-premises"] <--> C
    subgraph DX["Direct Connect location"]
        C["Customer or<br/>partner router"] <==>|cross connect| A["Router<br/>de AWS"]
    end
    A <--> V["VPC"]
```

- **Recibe el enlace** que llega desde la oficina o el centro de datos.
- **Se conecta al router de AWS** con un cable de fibra dentro del mismo edificio, llamado *cross connect*.
- **Intercambia rutas con AWS** mediante el protocolo **BGP**, para que cada lado sepa qué redes hay en el otro. Según el servicio del partner, esta parte puede hacerla un router de tu propia red.

| | Customer router | Partner router |
|---|---|---|
| **De quién es** | Tuyo | De un partner de AWS, como un operador de telecomunicaciones |
| **Quién lo mantiene** | Tú | El partner |
| **Cuándo se usa** | Ya tienes equipos en esa *location* | No tienes presencia allí y contratas el enlace |
| **Tipo de conexión habitual** | *Dedicated*: un puerto de AWS solo para ti | *Hosted*: el partner te da una parte de su conexión |

> **No confundir con el Customer Gateway:** ese es el extremo on-premises de la **VPN**, que viaja por Internet. El customer or partner router forma parte de **Direct Connect**.

**Para recordarlo:** AWS solo llega hasta su router en la *Direct Connect location*; el customer or partner router lleva la conexión desde ahí hasta tu red.

## VPN vs. Direct Connect

| | VPN Connection | Direct Connect |
|---|---|---|
| **Conexión** | Por Internet | Física y dedicada |
| **Cifrado** | Sí, con IPsec | No por defecto |
| **Velocidad y latencia** | Variables | Estables |
| **Tiempo de puesta en marcha** | Minutos u horas | Semanas o meses |
| **Redundancia** | Dos túneles incluidos | Hay que añadirla |
| **Coste** | Bajo | Más alto |
| **Ideal para** | Empezar rápido, poco tráfico o como respaldo | Mucho tráfico y rendimiento constante |

**Para recordarlo:** rápido, barato y cifrado → **VPN**. Rendimiento estable y mucho tráfico → **Direct Connect**. Una combinación habitual es Direct Connect como conexión principal y VPN como respaldo.

Ver también: [[VPC → AWS Public Zone]] y [[Dentro de la VPC]].
