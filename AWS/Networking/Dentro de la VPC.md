# Dentro de la VPC

Dentro de una [[VPC]] hay dos firewalls que controlan qué tráfico entra y sale: los **Security Groups**, que protegen cada recurso, y las **Network ACL**, que protegen la subred completa.

> **Analogía:** en una urbanización privada, la Network ACL es el control de acceso de cada calle, y el Security Group es la cerradura de cada casa.

## Recorrido del tráfico

Lo que llega desde fuera de la subred debe pasar **los dos** controles:

```mermaid
flowchart LR
    T["Tráfico de entrada"] --> N{"Network ACL<br/>de la subred"}
    N -->|Permite| S{"Security Group<br/>del recurso"}
    S -->|Permite| R["Instancia EC2"]
    N -->|Deniega| X["Bloqueado"]
    S -->|No lo permite| X
```

## Security Group

Es un firewall **a nivel de recurso**: se asocia a instancias EC2, bases de datos RDS, balanceadores, etc.

- **Solo permite:** sus reglas son únicamente de tipo *permitir*. Lo que no está permitido queda bloqueado.
- **Con estado (*stateful*):** si permites una petición, su respuesta también pasa, sin necesidad de otra regla.
- **Al crear uno nuevo:** bloquea toda la entrada y permite toda la salida.
- **Puede referenciar otro Security Group:** por ejemplo, permitir que solo los servidores web accedan a la base de datos.

## Network ACL

La **NACL** (*Network Access Control List*) es un firewall **a nivel de subred**: afecta a todo el tráfico que entra o sale de ella.

- **Permite y deniega:** sirve para bloquear direcciones IP concretas.
- **Sin estado (*stateless*):** hay que permitir por separado la petición y su respuesta.
- **Reglas numeradas:** se evalúan de menor a mayor número, y se aplica la primera que coincide.
- **Por defecto:** la NACL que viene con la VPC permite todo el tráfico; una personalizada lo bloquea todo hasta que añades reglas.

## Security Group vs. Network ACL

|                    | Security Group                       | Network ACL                                      |
| ------------------ | ------------------------------------ | ------------------------------------------------ |
| **Protege**        | Cada recurso                         | La subred completa                               |
| **Tipo de reglas** | Solo permitir                        | Permitir y denegar                               |
| **Estado**         | *Stateful*: la respuesta pasa sola   | *Stateless*: hay que permitir la respuesta       |
| **Evaluación**     | Se tienen en cuenta todas las reglas | Por orden numérico, gana la primera que coincide |
| **Asociación**     | Un recurso puede tener varios        | Una subred solo puede tener una                  |
| **Úsalo para**     | El control de acceso principal       | Una capa extra o bloquear IPs                    |

**Para recordarlo:** si necesitas **bloquear una IP concreta**, usa una Network ACL, porque el Security Group no puede denegar.
