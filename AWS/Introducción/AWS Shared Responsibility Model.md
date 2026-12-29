# AWS Shared Responsibility Model

El **modelo de responsabilidad compartida** define **qué parte de la seguridad le toca a AWS y qué parte te toca a ti**.

- **AWS:** seguridad **de** la nube (*of the cloud*). Protege la infraestructura.
- **Cliente:** seguridad **en** la nube (*in the cloud*). Protege lo que pone y configura en ella.

> **Analogía:** en un edificio de alquiler, el dueño cuida la estructura y la puerta principal. Tú cierras tu piso con llave y decides quién entra.

```mermaid
flowchart TD
    subgraph C["CLIENTE: seguridad EN la nube"]
        C1["Datos y su cifrado"]
        C2["Usuarios y permisos (IAM)"]
        C3["Sistema operativo y firewall en EC2"]
    end
    subgraph A["AWS: seguridad DE la nube"]
        A1["Software de los servicios gestionados"]
        A2["Hardware y red"]
        A3["Regiones, zonas de disponibilidad y edge locations"]
    end
    C ~~~ A
```

## Depende del servicio

Cuanto más gestionado es el servicio, menos te toca a ti.

| | EC2 | RDS | S3 |
|---|---|---|---|
| **Hardware y centros de datos** | AWS | AWS | AWS |
| **Parches del sistema operativo** | Cliente | AWS | AWS |
| **Permisos y acceso** | Cliente | Cliente | Cliente |
| **Tus datos** | Cliente | Cliente | Cliente |

## Controles compartidos

En algunos temas, cada uno se ocupa de su parte:

- **Parches:** AWS actualiza la infraestructura; tú, el sistema operativo de tus EC2 y tus aplicaciones.
- **Configuración:** AWS configura sus equipos; tú, tus recursos.
- **Formación:** AWS forma a sus empleados; tú, a los tuyos.

**Para recordarlo:** los **datos** y los **permisos** son siempre cosa tuya. El **hardware** y los **edificios**, siempre de AWS.

Ver también: [[Computación en la Nube]] y [[Dentro de la VPC]].
