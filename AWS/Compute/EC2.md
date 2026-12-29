# EC2

**Amazon EC2** (*Elastic Compute Cloud*) ofrece **servidores virtuales en la nube**, llamados **instancias**. Tú eliges el sistema operativo, la CPU, la memoria y el almacenamiento, y puedes crearlas o eliminarlas en minutos.

> **Analogía:** es como alquilar un ordenador que está en un centro de datos de AWS. Lo usas a distancia y lo devuelves cuando ya no lo necesitas.

**Ejemplo:** alojar el servidor web de una tienda online.

## Compute as a Service

**Compute as a Service** (CaaS, computación como servicio) es el modelo en el que **alquilas capacidad de cómputo cuando la necesitas**, en lugar de comprar y mantener servidores. EC2 sigue este modelo.

|                                     | Servidores propios                 | Compute as a Service           |
| ----------------------------------- | ---------------------------------- | ------------------------------ |
| **Pago**                            | Compras los equipos por adelantado | Pagas por lo que usas          |
| **Puesta en marcha**                | Semanas o meses                    | Minutos                        |
| **Si te sobra capacidad**           | Ya la has pagado                   | La eliminas y dejas de pagarla |
| **Mantenimiento del equipo físico** | Tú                                 | AWS                            |

> **No confundir:** las siglas CaaS también se usan para *Containers as a Service* (contenedores como servicio).

## Multitenancy

La ***multitenancy*** (multiinquilino) significa que **varios clientes comparten el mismo servidor físico**, cada uno con sus propias instancias. Un programa llamado **hipervisor** reparte los recursos y **aísla** las instancias, así que ningún cliente puede ver las de otro.

> **Analogía:** es un edificio de apartamentos. Todos comparten el edificio, pero cada uno tiene su piso y su llave.

Es la opción por defecto en EC2. Si necesitas hardware que no compartas con otros clientes, existen **Dedicated Instances** y **Dedicated Hosts** (ver [[Modelos de precio]]).

## AMI

Una **AMI** (*Amazon Machine Image*) es la **plantilla con la que se crea una instancia**. Incluye el sistema operativo y, si quieres, programas y configuración ya instalados. Siempre eliges una al lanzar una instancia.

> **Analogía:** es un molde para galletas. Con un solo molde haces todas las galletas iguales que quieras.

**Ejemplo:** configuras un servidor web, creas una AMI a partir de él y lanzas otros diez idénticos.

**De dónde se obtienen:**

- **De AWS:** listas para usar, como Amazon Linux, Ubuntu o Windows Server.
- **Propias:** las creas a partir de una instancia que ya has configurado.
- **AWS Marketplace:** de otras empresas, con su software instalado. Algunas son de pago.
- **De la comunidad:** compartidas por otros usuarios. Conviene comprobar quién las publica.

Una AMI pertenece a **una región**, pero se puede **copiar** a otras.

**Para recordarlo:** la **AMI** define **qué trae** la instancia; la **familia y el tamaño**, **cuánta potencia** tiene.

## Familias de instancias

Cada familia está pensada para un tipo de trabajo, según el recurso que más necesita.

> **Analogía:** son como los vehículos. Un coche sirve para casi todo, pero para una carrera, una mudanza o una obra conviene uno especializado.

| Familia                                                  | Qué es                                         | Cuándo conviene                                                           | Ejemplos               |
| -------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------- | ---------------------- |
| **Uso general** (*General purpose*)                      | **Equilibrio** entre CPU, memoria y red        | Servidores web, aplicaciones pequeñas, desarrollo y pruebas               | `T`, `M`               |
| **Optimizada para cómputo** (*Compute optimized*)        | Más **CPU** en proporción a la memoria         | Procesamiento por lotes, servidores de videojuegos, codificación de vídeo | `C`                    |
| **Optimizada para memoria** (*Memory optimized*)         | Mucha **memoria RAM**                          | Bases de datos grandes, cachés, análisis de datos en memoria              | `R`, `X`               |
| **Computación acelerada** (*Accelerated computing*)      | Incluye **GPU** u otros chips especializados   | Machine Learning, IA generativa, gráficos 3D                              | `P`, `G`, `Inf`, `Trn` |
| **Optimizada para almacenamiento** (*Storage optimized*) | **Disco local** muy rápido o de gran capacidad | Muchas lecturas y escrituras en disco, *data warehouses*, big data        | `I`, `D`               |

> También existe la familia **HPC** (*High Performance Computing*, `Hpc`), para simulaciones científicas y de ingeniería a gran escala.

**Cómo leer el nombre:** en `m5.large`, `m` es la familia, `5` la generación y `large` el tamaño.

**Para recordarlo:**

- **No sé cuál elegir, o un poco de todo** → Uso general
- **Mucho cálculo** → Cómputo
- **Muchos datos en RAM** → Memoria
- **GPU** → Computación acelerada
- **Mucho disco local** → Almacenamiento

## Escalar verticalmente

**Escalar verticalmente** (*vertical scaling*) es **cambiar una instancia por un tamaño mayor o menor**, con más o menos CPU y memoria. Por ejemplo, pasar de `t3.micro` a `t3.large`.

> **Analogía:** es cambiar tu coche por uno más potente, en lugar de comprar un segundo coche.

- **Requiere una parada:** normalmente hay que detener la instancia para cambiar su tamaño.
- **Tiene un límite:** el tamaño de instancia más grande que exista.

No es lo mismo que **escalar horizontalmente**, que consiste en **añadir más instancias** para repartir el trabajo.

## Acceso con AWS Systems Manager

**AWS Systems Manager** sirve para administrar tus servidores desde un solo lugar. Su función **Session Manager** te permite **abrir una terminal en una instancia EC2 desde el navegador o la CLI**, sin conectarte por SSH.

> **Analogía:** en vez de dejar una puerta abierta a la calle y repartir llaves, llamas a recepción, comprueban quién eres y te acompañan dentro.

```mermaid
flowchart LR
    U["Tú"] -->|Permisos de IAM| S["Session<br/>Manager"]
    S <--> A
    subgraph EC2["Instancia EC2"]
        A["SSM Agent"]
    end
```

- **Sin puertos de entrada abiertos:** no hace falta abrir el 22 (SSH) ni el 3389 (RDP).
- **Sin claves SSH:** el acceso se controla con **IAM**.
- **Con registro:** CloudTrail registra quién inicia cada sesión, y puedes guardar lo que se hace en ella en S3 o CloudWatch Logs.

**Qué necesita la instancia:** el **SSM Agent** instalado (muchas AMI de AWS ya lo traen), **permisos de IAM** para usar Systems Manager y **salida** hacia el servicio, por Internet o por un [[VPC → AWS Public Zone#Interface Endpoint|Interface Endpoint]].

## Opciones de precio

| Opción | Qué es | Cuándo conviene |
|---|---|---|
| **On-Demand** | Pagas por lo que usas, sin compromiso | Cargas cortas o impredecibles |
| **Reserved Instances** | Descuento por comprometerte 1 o 3 años a una **configuración de instancia** | Cargas estables |
| **Savings Plans** | Descuento por comprometerte 1 o 3 años a un **gasto por hora** | Uso estable, con flexibilidad para cambiar |
| **Spot Instances** | El mayor descuento, pero AWS puede **recuperar la instancia** con 2 minutos de aviso | Tareas que se pueden interrumpir |
| **Capacity Reservations** | Reservas **capacidad** en una zona de disponibilidad, sin descuento | Eventos críticos |
| **Dedicated Instances** | Hardware que **no compartes** con otros clientes | Requisitos de aislamiento |
| **Dedicated Hosts** | Un **servidor físico completo** para ti | Licencias propias (BYOL) |

Los porcentajes de descuento, las comparaciones y un diagrama para elegir están en [[Modelos de precio]].

**Para recordarlo:** AWS cuida el equipo físico; tú te encargas de lo que hay dentro de la instancia, incluidos el sistema operativo y sus parches.

Ver también: [[Modelos de precio]], [[S3, EBS y EFS]] y [[AWS Shared Responsibility Model]].
