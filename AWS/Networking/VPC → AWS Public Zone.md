# VPC → AWS Public Zone

La **AWS Public Zone** es la zona de la red de AWS donde están los servicios con acceso público, como **S3, DynamoDB o SQS**. Está fuera de tu [[VPC]], pero no es Internet: es una red de AWS a la que se puede llegar desde Internet.

## VPC Endpoint

Un **VPC endpoint** es una **conexión privada entre tu VPC y esos servicios**. El tráfico no pasa por Internet, así que tus recursos no necesitan Internet Gateway, NAT ni IP pública para usarlos.

> **Analogía:** es una puerta privada que va de la urbanización directamente a un servicio de AWS, sin salir a la vía pública.

**Ejemplo:** un servidor en una subred privada necesita guardar archivos en S3.

```mermaid
flowchart LR
    S["Servidor en<br/>subred privada"] -->|Sin endpoint| N["NAT Gateway"]
    N --> I["Internet Gateway"] --> S3[("S3")]
    S ==>|Con endpoint| E["VPC endpoint"] ==> S3
```

- **Seguridad:** el tráfico se queda en la red de AWS, y puedes limitar el acceso con políticas (*endpoint policies*).
- **Ahorro:** si usas mucho S3 o DynamoDB desde subredes privadas, un Gateway Endpoint evita pagar el procesamiento del NAT Gateway.
- **No es VPC Peering:** el [[Inter VPCs#VPC Peering|VPC Peering]] conecta dos VPC completas; el endpoint conecta tu VPC con un servicio concreto.

Hay dos tipos principales: **Gateway Endpoint** e **Interface Endpoint**.

### Gateway Endpoint

Añade una **ruta en la tabla de rutas** que dirige el tráfico hacia el servicio. Solo sirve para **S3 y DynamoDB**, y es gratis.

### Interface Endpoint

Crea una **interfaz de red (ENI) con una IP privada** dentro de tu subred, y tus recursos llegan al servicio a través de ella. Usa **AWS PrivateLink** y sirve para la mayoría de servicios de AWS, y también para servicios de terceros.

## Gateway Endpoint vs. Interface Endpoint

|                                                 | Gateway Endpoint          | Interface Endpoint                            |
| ----------------------------------------------- | ------------------------- | --------------------------------------------- |
| **Servicios**                                   | Solo S3 y DynamoDB        | La mayoría de servicios de AWS, y de terceros |
| **Cómo funciona**                               | Ruta en la tabla de rutas | Interfaz de red con IP privada                |
| **Security Groups**                             | No se le asocian          | Sí                                            |
| **Acceso desde fuera de la VPC** (peering, VPN) | No                        | Sí                                            |
| **Coste**                                       | Gratis                    | Por hora y por GB procesado                   |

**Para recordarlo:** S3 o DynamoDB desde la propia VPC → **Gateway** (gratis). Casi todo lo demás → **Interface**.

Ver también: [[VPC → Internet]] y [[Dentro de la VPC]].
