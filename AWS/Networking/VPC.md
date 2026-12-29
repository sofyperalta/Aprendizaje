# VPC

Una **VPC** (*Virtual Private Cloud*) es tu **red privada y aislada dentro de AWS**. En ella colocas recursos como servidores (EC2) o bases de datos (RDS), y decides cómo se comunican entre sí y con Internet.

> **Analogía:** la VPC es como una urbanización privada. Las subredes son sus calles, las tablas de rutas son las señales que indican por dónde ir, y el Internet Gateway es la puerta de entrada y salida.

## Conceptos básicos

- **Región:** cada VPC pertenece a una sola región, pero abarca todas sus zonas de disponibilidad.
- **Rango de IP (CIDR):** al crearla eliges sus direcciones IP privadas, por ejemplo `10.0.0.0/16`.
- **Aislamiento:** por defecto, una VPC no se comunica con otras.

## Rango CIDR

Un **rango CIDR** (*Classless Inter-Domain Routing*) es una forma corta de escribir **un conjunto de direcciones IP seguidas**. En una VPC define cuántas IP privadas tienes y cuáles son.

Tiene dos partes, por ejemplo `10.0.0.0/16`:

- **`10.0.0.0`:** la dirección donde empieza el rango.
- **`/16`:** cuántos bits quedan fijos, de los 32 que tiene una IP. El resto puede variar.

| CIDR          | Parte fija                  | Cantidad de IP | Uso típico                                       |
| ------------- | --------------------------- | -------------- | ------------------------------------------------ |
| `10.0.0.0/16` | `10.0.x.x`                  | 65.536         | Una VPC (el tamaño máximo permitido)             |
| `10.0.1.0/24` | `10.0.1.x`                  | 256            | Una subred                                       |
| `10.0.1.0/28` | De `10.0.1.0` a `10.0.1.15` | 16             | El tamaño mínimo permitido en AWS                |
| `10.0.1.5/32` | Todo                        | 1              | Una sola IP, en reglas de firewall               |
| `0.0.0.0/0`   | Nada                        | Todas          | "Cualquier lugar de Internet", en rutas y reglas |

**A tener en cuenta en AWS:**

- AWS **reserva 5 IP en cada subred**: una `/24` deja 251 utilizables, no 256.
- Las subredes de una misma VPC **no pueden solaparse**.
- Para conectar dos VPC mediante *peering*, sus rangos tampoco pueden solaparse.

**Para recordarlo:** cuanto **mayor** es el número tras la barra, **menos** IP hay. Se calcula con 2^(32 − número).

## Componentes principales

- **Subred:** una parte de la VPC, ubicada en una sola zona de disponibilidad.
	- **Pública:** tiene una ruta hacia el Internet Gateway. Ejemplo: un servidor web.
	- **Privada:** no tiene esa ruta directa. Ejemplo: una base de datos.
- **Tabla de rutas:** indica hacia dónde va el tráfico de cada subred.
- **Internet Gateway:** conecta la VPC con Internet.
- **NAT Gateway:** permite que los recursos de una subred privada salgan a Internet, sin que se pueda iniciar una conexión hacia ellos desde fuera.
- **Security Group:** firewall que protege cada recurso.
- **Network ACL:** firewall que protege la subred completa.

## VPC router

El **VPC router** es el router **virtual** que AWS incluye en cada VPC. Recibe el tráfico que sale de cada subred y decide hacia dónde enviarlo. Lo gestiona AWS: tú solo controlas las **tablas de rutas**, que son las instrucciones que sigue.

> **Analogía:** si las tablas de rutas son las señales de la urbanización, el VPC router es el guardia de tráfico que las lee y dirige cada coche.

**Ejemplo:** tabla de rutas de una subred pública.

| Destino | Enviar a | Significado |
|---|---|---|
| `10.0.0.0/16` | `local` | Lo que va a otra IP de la VPC se queda dentro |
| `0.0.0.0/0` | Internet Gateway | Todo lo demás sale a Internet |

- **Gana la ruta más específica:** el tráfico hacia `10.0.2.15` coincide con las dos rutas, pero usa `10.0.0.0/16` y se queda dentro de la VPC.
- **Ruta `local`:** viene incluida, no se puede eliminar y permite que las subredes se comuniquen entre sí. Los Security Groups y las Network ACL pueden bloquear ese tráfico.
- **Dirección IP:** en cada subred ocupa la segunda IP del rango. En `10.0.1.0/24` es `10.0.1.1`, una de las 5 que reserva AWS.

**Para recordarlo:** el **router** dirige el tráfico, la **tabla de rutas** le dice cómo hacerlo y el **Internet Gateway** es la puerta a Internet.

## VPC por defecto vs. personalizada

AWS incluye una **VPC por defecto** en cada región, lista para usar. Una **VPC personalizada** la creas y configuras tú.

|                                      | Por defecto                                | Personalizada                                               |
| ------------------------------------ | ------------------------------------------ | ----------------------------------------------------------- |
| **Quién la crea**                    | AWS, una por región                        | Tú, las que necesites (hay un límite por región, ampliable) |
| **Rango de IP**                      | Siempre `172.31.0.0/16`                    | Lo eliges tú                                                |
| **Subredes**                         | Una pública en cada zona de disponibilidad | Ninguna al inicio: las creas tú, públicas o privadas        |
| **Internet Gateway**                 | Incluido y conectado                       | Hay que crearlo y conectarlo                                |
| **Tabla de rutas**                   | Ya tiene ruta a Internet                   | Solo tiene la ruta interna (*local*)                        |
| **IP pública en las instancias EC2** | Se asigna automáticamente                  | No se asigna, salvo que lo actives                          |
| **Ideal para**                       | Pruebas y aprender                         | Producción                                                  |

> Esta tabla describe una VPC personalizada creada desde cero. La opción **"VPC and more"** de la consola de AWS puede crear también las subredes, las rutas y los gateways.

**Para recordarlo:** la VPC por defecto nace **conectada** a Internet; la personalizada nace **aislada**, y tú decides qué conectar. Aun con conexión, el Security Group sigue controlando qué tráfico puede entrar.

## Ejemplo sencillo

```mermaid
flowchart LR
    U["Usuarios en<br/>Internet"] <--> IGW["Internet<br/>Gateway"]
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph PUB["Subred pública 10.0.1.0/24"]
            WEB["Servidor web"]
        end
        subgraph PRI["Subred privada 10.0.2.0/24"]
            DB[("Base de datos")]
        end
    end
    IGW <--> WEB
    WEB --> DB
```

Los usuarios llegan al servidor web desde Internet, pero la base de datos solo es accesible desde dentro de la VPC.
