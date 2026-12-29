# SNS vs SES

- **Amazon SNS** (*Simple Notification Service*): envía **notificaciones** a muchos destinos a la vez. Publicas un mensaje en un *topic* (tema) y lo reciben todos sus suscriptores.
- **Amazon SES** (*Simple Email Service*): envía **correos electrónicos** a tus clientes, con diseño y a gran escala.

> **Analogía:** SNS es como un grupo de avisos, donde un mensaje llega a todos los que se han unido. SES es como una empresa de correo, que entrega cartas con tu diseño a cada cliente.

Así reparte SNS un mensaje:

```mermaid
flowchart LR
    M["Mensaje"] --> T(("Topic"))
    T --> E["Email"]
    T --> S["SMS"]
    T --> L["Lambda"]
    T --> Q["SQS"]
```

## Versus

| | SNS | SES |
|---|---|---|
| **Qué envía** | Notificaciones | Correos electrónicos |
| **Destinos** | Email, SMS, notificaciones push, SQS, Lambda, HTTP | Solo email |
| **Quién lo recibe** | Los suscriptores del *topic* | Cualquier dirección que indiques |
| **Formato del email** | Texto simple | HTML, imágenes y adjuntos |
| **Ejemplo** | Avisar al equipo de que un servidor ha fallado | Enviar la confirmación de un pedido o una newsletter |

**Para recordarlo:** **N** de *Notification* → avisos a varios destinos. **E** de *Email* → correos a clientes.
