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

## ¿Cuál elegir?

```mermaid
flowchart TD
    A{"¿Necesitas hardware<br/>no compartido?"}
    A -->|Sí| B{"¿Licencias propias o<br/>control del servidor?"}
    B -->|Sí| DH["Dedicated Hosts"]
    B -->|No| DI["Dedicated Instances"]
    A -->|No| C{"¿Se puede<br/>interrumpir?"}
    C -->|Sí| SP["Spot Instances"]
    C -->|No| D{"¿Uso estable durante<br/>1 o 3 años?"}
    D -->|No| OD["On-Demand"]
    D -->|Sí| E{"¿A qué te<br/>comprometes?"}
    E -->|Configuración de instancia| RI["Reserved Instances"]
    E -->|Gasto por hora| SV["Savings Plans"]
```

**Capacity Reservations** no aparece porque responde a otra pregunta: si necesitas **garantizar capacidad**, se añade aparte.

## Parejas que se confunden

- **Reserved Instances vs. Savings Plans:** con Reserved te comprometes a una **configuración de instancia**; con Savings Plans, a un **gasto por hora** (por ejemplo, 10 $/hora). El tipo *Compute Savings Plans* es el más flexible: descuenta hasta el 66 % y también cubre **Fargate y Lambda**.
- **Reserved Instances vs. Capacity Reservations:** la primera sirve para **ahorrar**; la segunda, para **asegurar capacidad**, sin descuento por sí sola.
- **Dedicated Instances vs. Dedicated Hosts:** las dos usan hardware dedicado, pero solo con **Dedicated Hosts** ves y controlas el servidor físico, algo necesario para licencias por *socket* o por núcleo.

## Convertible RI vs. Savings Plans

Los dos exigen un compromiso de 1 o 3 años. Cambia **a qué te comprometes** y cómo te adaptas si tus necesidades varían.

- **Convertible Reserved Instance:** te comprometes a una **configuración de instancia**, pero puedes **intercambiarla** por otra de valor igual o mayor.
- **Savings Plans:** te comprometes a un **gasto por hora**, y el descuento se aplica **automáticamente** a lo que uses.

> **Analogía:** la Convertible RI es un abono para una clase de gimnasio que puedes cambiar por otra en recepción. Savings Plans es un bono de dinero que gastas en la clase que quieras.

| | Standard RI | Convertible RI | Compute Savings Plans |
|---|---|---|---|
| **Te comprometes a** | Una instancia concreta | Una instancia intercambiable | Un gasto por hora |
| **Descuento máximo** | 72 % | 66 % | 66 % |
| **Cambiar de familia** (de `m5` a `c5`) | No | Sí, con un intercambio | Sí, automático |
| **Cambiar de región** | No | No | Sí, automático |
| **Cubre Fargate y Lambda** | No | No | Sí |

> También existe **EC2 Instance Savings Plans**: descuenta hasta el 72 %, pero te limita a una familia de instancias en una región.

**Para recordarlo:**

- **Sin compromiso** → On-Demand
- **1 o 3 años, instancias concretas** → Reserved
- **1 o 3 años, con opción de intercambiar** → Convertible RI
- **1 o 3 años, gasto por hora** → Savings Plans
- **Lo más barato, se puede interrumpir** → Spot
- **Garantizar capacidad** → Capacity Reservations
- **Hardware no compartido** → Dedicated Instances
- **Licencias propias (BYOL)** → Dedicated Hosts
