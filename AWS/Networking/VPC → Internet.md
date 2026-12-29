# VPC → Internet

Componentes que conectan una [[VPC]] con Internet: el **Internet Gateway**, para entrar y salir, y el **NAT**, solo para salir.

## Internet Gateway

Un **Internet Gateway** (IGW) es el componente que **conecta una [[VPC]] con Internet**. Permite el tráfico en ambos sentidos: los recursos pueden salir a Internet y también recibir conexiones desde fuera.

> **Analogía:** es la puerta principal de la urbanización. Sin ella, nadie entra ni sale.

**Ejemplo:** un servidor web en una subred pública, al que los usuarios acceden desde su navegador.

### Qué necesita un recurso para usarlo

1. Que la VPC tenga un Internet Gateway **conectado**.
2. Que la tabla de rutas de su subred tenga una **ruta hacia él** (`0.0.0.0/0` → Internet Gateway). Esto es lo que hace *pública* a la subred.
3. Que el recurso tenga una **IP pública**.
4. Que el Security Group y la Network ACL **permitan el tráfico** (ver [[Dentro de la VPC]]).

### Características

- **Uno por VPC:** cada VPC solo puede tener un Internet Gateway conectado, y cada Internet Gateway solo se conecta a una VPC.
- **Gestionado por AWS:** escala automáticamente y tiene alta disponibilidad.
- **Sin coste propio:** se pagan la transferencia de datos y las IP públicas (IPv4), no el gateway.

## NAT

**NAT** (*Network Address Translation*) es una técnica que **traduce direcciones IP privadas a una IP pública**. En AWS permite que los recursos de una subred privada salgan a Internet, sin que nadie pueda iniciar una conexión hacia ellos desde fuera.

> **Analogía:** es como la recepción de una oficina. Los empleados llaman al exterior y siempre aparece el número de la recepción; si alguien de fuera quiere llamar directamente a un empleado, no puede.

**Ejemplo:** un servidor en una subred privada necesita descargar actualizaciones, pero no debe ser accesible desde Internet.

### Cómo funciona

```mermaid
flowchart LR
    subgraph VPC["VPC"]
        subgraph PRI["Subred privada"]
            S["Servidor"]
        end
        subgraph PUB["Subred pública"]
            N["NAT Gateway"]
        end
    end
    S --> N --> I["Internet Gateway"] --> W["Internet"]
```

1. El servidor envía la petición, y la tabla de rutas de su subred la dirige al NAT.
2. El NAT cambia la IP privada por su IP pública y la envía a Internet.
3. Cuando llega la respuesta, el NAT se la devuelve al servidor.

### Opciones en AWS

- **NAT Gateway:** servicio gestionado por AWS. Escala automáticamente y es la opción recomendada. Se paga por hora y por GB procesado.
- **NAT Instance:** una instancia EC2 que configuras y mantienes tú. Puede salir más barata con poco tráfico, pero da más trabajo.

## Internet Gateway vs. NAT Gateway

| | Internet Gateway | NAT Gateway |
|---|---|---|
| **Conexiones** | De entrada y de salida | Solo se inician desde dentro |
| **Lo usan** | Subredes públicas | Subredes privadas |
| **IP pública** | La tiene cada recurso | La tiene el NAT Gateway |
| **Coste** | Gratis (se paga la transferencia de datos) | Por hora y por GB procesado |

**Para recordarlo:** si deben poder **entrar desde Internet**, usa un Internet Gateway; si el recurso solo necesita **salir**, usa un NAT.

Ver también: [[VPC]] y [[Dentro de la VPC]].
