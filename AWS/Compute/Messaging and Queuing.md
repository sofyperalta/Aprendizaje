# Messaging and Queuing

Servicios de **mensajería y colas** que permiten que las partes de una aplicación **se comuniquen sin depender directamente unas de otras**. Si una falla o va lenta, las demás pueden seguir trabajando. Esto se llama **desacoplar** (*loose coupling*).

> **Analogía:** en una cafetería, el cajero deja los pedidos en una lista y el barista los prepara a su ritmo. El cajero no tiene que esperar a que termine cada café.

## Amazon SQS

**Amazon SQS** (*Simple Queue Service*) es una **cola de mensajes**. Una parte de la aplicación deja mensajes y otra los recoge **cuando puede**. Se guardan hasta que se procesan y se borran, o hasta que caducan (14 días como máximo).

```mermaid
flowchart LR
    A["Tienda"] -->|Deja el pedido| Q["Cola SQS"]
    Q -->|Lo recoge cuando puede| B["Procesador<br/>de pedidos"]
```

- **Standard:** rendimiento casi ilimitado, pero el orden puede variar y algún mensaje puede repetirse.
- **FIFO:** respeta el **orden** y evita duplicados.

## Amazon SNS

**Amazon SNS** (*Simple Notification Service*) **envía un mensaje a muchos destinos a la vez**. Se publica en un *topic* y lo reciben todos sus suscriptores: email, SMS, Lambda, SQS, etc.

```mermaid
flowchart LR
    A["Pedido pagado"] --> T(("Topic<br/>SNS"))
    T --> E["Email"]
    T --> S["SMS"]
    T --> Q["Cola SQS"]
```

## Amazon EventBridge

**Amazon EventBridge** **recibe eventos y los dirige al destino adecuado según reglas**. Un evento es algo que ha ocurrido, como "se ha detenido una instancia". Pueden venir de servicios de AWS, de tus aplicaciones o de otras empresas.

```mermaid
flowchart LR
    A["Servicios de AWS"] --> B{"EventBridge<br/>reglas"}
    C["Tu aplicación"] --> B
    D["Apps de terceros"] --> B
    B -->|Pedido creado| L["Lambda"]
    B -->|Instancia detenida| S["SNS"]
```

También puede ejecutar tareas **a una hora programada**, con EventBridge Scheduler.

## Versus

| | SQS | SNS | EventBridge |
|---|---|---|---|
| **Qué es** | Una cola | Un sistema de avisos | Un distribuidor de eventos |
| **Cómo llega el mensaje** | El receptor **lo recoge** (*pull*) | Se **envía** a todos (*push*) | Se **envía** según las reglas (*push*) |
| **Quién lo recibe** | Un consumidor procesa cada mensaje | Todos los suscriptores | Los destinos de cada regla que coincida |
| **Ejemplo** | Procesar pedidos sin perder ninguno en un pico | Avisar a la vez por email y SMS | Reaccionar cuando cambia algo en AWS |

**Para recordarlo:**

- **Cola, procesar a su ritmo** → SQS
- **Un mensaje para muchos** → SNS
- **Eventos y reglas** → EventBridge

Ver también: [[SNS vs SES]].
