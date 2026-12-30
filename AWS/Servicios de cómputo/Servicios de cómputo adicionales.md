# Servicios de cómputo adicionales

- **AWS Elastic Beanstalk:** **publica tu aplicación web sin que montes la infraestructura**. Subes el código, y crea y configura las instancias EC2, el balanceador y Auto Scaling. Puedes ver y modificar esos recursos.
- **AWS Batch:** ejecuta **trabajos por lotes** (*batch*), es decir, muchas tareas de cálculo que no necesitan respuesta inmediata. Las pone en cola y asigna la capacidad necesaria.
- **Amazon Lightsail:** **servidores virtuales sencillos con precio mensual fijo**. Incluye lo básico para una web pequeña, con plantillas como WordPress.
- **AWS Outposts:** AWS **instala sus propios equipos en tu centro de datos**, para usar servicios de AWS en tus instalaciones.

> **Analogía:** con la comida, Beanstalk es un chef que cocina con tus ingredientes. Batch es la cocina de un catering, que prepara cientos de platos por turnos. Lightsail es un menú del día a precio fijo. Outposts es que el restaurante monte su cocina en tu casa.

## Versus

| | Elastic Beanstalk | AWS Batch | Lightsail | Outposts |
|---|---|---|---|---|
| **Para qué sirve** | Publicar aplicaciones web | Procesar muchos trabajos | Webs y proyectos pequeños | Usar AWS en tus instalaciones |
| **Tú aportas** | El código | Los trabajos | La web o aplicación | El espacio, la electricidad y la red |
| **Pago** | Gratis; pagas los recursos que crea | Gratis; pagas los recursos que usa | Precio mensual fijo | Contrato de varios años (normalmente 3) |
| **Ejemplo** | Un equipo que quiere publicar su app sin configurar servidores | Un banco que analiza cada noche las operaciones del día | Un blog o la web de un negocio local | Una fábrica que necesita muy baja latencia, o datos que no pueden salir del edificio |

## AWS Outposts en detalle

Lo normal es usar los centros de datos de AWS. Con Outposts es al revés: **AWS lleva sus equipos a tu edificio**, y los usas con la misma consola, CLI y API que en la nube.

**Cómo funciona:**

1. Pides el equipo, y AWS lo entrega. Los racks también los instala AWS.
2. El Outpost queda conectado a una **región de AWS**, desde donde se gestiona.
3. Creas recursos como EC2 o EBS y eliges que se ejecuten en tu Outpost. No están disponibles todos los servicios.

**Quién se encarga de qué:**

- **AWS:** es dueña del equipo, lo mantiene y lo actualiza.
- **Tú:** pones el espacio, la electricidad, la red y la **seguridad física**. En el modelo normal, el edificio lo protege AWS (ver [[AWS Shared Responsibility Model]]).

**Cuándo conviene:**

- **Latencia muy baja:** máquinas de una fábrica que necesitan respuesta casi inmediata.
- **Datos que no pueden salir** del edificio o del país.
- **Sistemas locales** difíciles de mover, que deben trabajar junto a servicios de AWS.

**Formatos:** **racks** (armarios completos) y **servidores** individuales, para sitios pequeños.

> **No es para trabajar sin conexión:** necesita un enlace estable con la región de AWS.

**Para recordarlo:**

- **Subir código y que AWS monte el resto** → Elastic Beanstalk
- **Trabajos por lotes** → Batch
- **Sencillo y a precio fijo** → Lightsail
- **AWS en tu propio centro de datos** → Outposts

Ver también: [[EC2]], [[Lambda]] y [[Containers y Orquestación]].
