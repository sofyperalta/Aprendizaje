# Modelos de precio

Formas de contratar y pagar las instancias **EC2** (servidores virtuales).

> **Analogía:** es como alojarse en un hotel.

| Modelo                    | Qué es                                                                                                    | En el hotel                                                            | Úsalo para                                             |
| ------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------ |
| **On-Demand**             | Pagas por lo que usas, **sin compromiso**                                                                 | Pagas la tarifa normal por noche                                       | Cargas cortas o impredecibles                          |
| **Reserved Instances**    | **Descuento de hasta el 72 %** por comprometerte **1 o 3 años**                                           | Reservas a largo plazo y pagas menos                                   | Cargas estables, como una base de datos                |
| **Savings Plans**         | **Descuento de hasta el 72 %** por comprometerte a un **gasto por hora** durante **1 o 3 años**           | Te comprometes a gastar una cantidad fija y eliges habitación cada vez | Uso estable, pero con flexibilidad para cambiar        |
| **Spot Instances**        | **Descuento de hasta el 90 %** por usar capacidad libre. AWS puede **recuperarla con 2 minutos de aviso** | Habitación de última hora, que pueden pedirte dejar                    | Tareas que se pueden interrumpir                       |
| **Capacity Reservations** | **Garantizan capacidad** en una zona de disponibilidad. Pagas aunque no la uses                           | Pagas por tener la habitación guardada                                 | Eventos críticos que no pueden quedarse sin servidores |
| **Dedicated Instances**   | Instancias en hardware **que no compartes con otros clientes**                                            | Una planta solo para ti, sin elegir habitación                         | Requisitos de aislamiento                              |
| **Dedicated Hosts**       | Un **servidor físico completo** para ti, con control sobre él                                             | Alquilas el edificio entero                                            | **Licencias propias** (BYOL) o normativas estrictas    |

## Parejas que se confunden

- **Reserved Instances vs. Savings Plans:** con Reserved te comprometes a una **configuración de instancia**; con Savings Plans, a un **gasto por hora** (por ejemplo, 10 $/hora). El tipo *Compute Savings Plans* es el más flexible: descuenta hasta el 66 % y también cubre **Fargate y Lambda**.
- **Reserved Instances vs. Capacity Reservations:** la primera sirve para **ahorrar**; la segunda, para **asegurar capacidad**, sin descuento por sí sola.
- **Dedicated Instances vs. Dedicated Hosts:** las dos usan hardware dedicado, pero solo con **Dedicated Hosts** ves y controlas el servidor físico, algo necesario para licencias por *socket* o por núcleo.

**Para recordarlo:**

- **Sin compromiso** → On-Demand
- **1 o 3 años, instancias concretas** → Reserved
- **1 o 3 años, gasto por hora** → Savings Plans
- **Lo más barato, se puede interrumpir** → Spot
- **Garantizar capacidad** → Capacity Reservations
- **Hardware no compartido** → Dedicated Instances
- **Licencias propias (BYOL)** → Dedicated Hosts
