# Lambda

**AWS Lambda** **ejecuta tu código sin que administres servidores** (*serverless*). Subes una función, y AWS la ejecuta cuando ocurre un evento. Los servidores existen, pero los gestiona AWS.

> **Analogía:** EC2 es tener un coche, que mantienes tú. Lambda es pedir un taxi: aparece cuando lo necesitas y pagas solo el trayecto.

**Ejemplo:** cada vez que un usuario sube una foto a S3, una función crea su miniatura.

```mermaid
flowchart LR
    U["Usuario"] -->|Sube una foto| S[("S3")]
    S -->|Activa| L["Función<br/>Lambda"]
    L -->|Guarda la miniatura| D[("Otro bucket<br/>de S3")]
```

- **Se activa con eventos** (*triggers*): un archivo nuevo en S3, un mensaje en SQS, una petición web o una hora programada.
- **Escala sola:** si llegan muchos eventos a la vez, ejecuta muchas copias de la función.
- **Pago por uso:** pagas por número de peticiones y por tiempo de ejecución. Si no se ejecuta, no pagas por ella.
- **Límite de 15 minutos:** cada ejecución puede durar eso como máximo.
- **Varios lenguajes:** Python, Node.js, Java y otros.

## EC2 vs. Lambda

| | EC2 | Lambda |
|---|---|---|
| **Qué administras** | El servidor y el sistema operativo | Solo tu código y sus permisos |
| **Cuándo funciona** | Mientras la instancia esté encendida | Solo cuando ocurre un evento |
| **Escalado** | Lo configuras, con Auto Scaling | Automático |
| **Pago** | Por el tiempo que está encendida | Por peticiones y tiempo de ejecución |
| **Duración** | Sin límite | 15 minutos por ejecución |
| **Ideal para** | Aplicaciones que funcionan sin parar o necesitan control total | Tareas cortas que responden a eventos |

**Para recordarlo:** código corto, por eventos y sin servidores → **Lambda**. Si tarda **más de 15 minutos**, busca otra opción.

Ver también: [[Responsabilidades en AWS]], [[EC2]] y [[Messaging and Queuing]].
