# Containers y Orquestación

## Containers

Un **container** (contenedor) es un **paquete con tu aplicación y todo lo que necesita para funcionar**, como librerías y configuración. Así funciona igual en tu ordenador, en pruebas y en producción. La herramienta más conocida para crearlos es **Docker**.

> **Analogía:** es como un contenedor de barco. Da igual lo que lleve dentro: cualquier barco, tren o camión puede transportarlo.

La plantilla con la que se crea un container se llama **imagen**.

### Máquina virtual vs. container

| | Máquina virtual (EC2) | Container |
|---|---|---|
| **Incluye** | Un sistema operativo completo | Solo la aplicación y sus dependencias |
| **Sistema operativo** | Uno propio | Comparte el núcleo del servidor donde se ejecuta |
| **Tamaño** | Más grande | Más ligero |
| **Arranque** | Normalmente, minutos | Normalmente, segundos |

## Orquestación

Con pocos containers puedes gestionarlos a mano; con cientos, no. La **orquestación** **automatiza su gestión**: decide dónde se ejecuta cada uno, sustituye los que fallan y añade o quita según la demanda.

> **Analogía:** los containers son los músicos, y el orquestador es el director que indica quién toca y cuándo.

## Servicios de AWS

- **Amazon ECR** (*Elastic Container Registry*): **guarda las imágenes** de tus containers.
- **Amazon ECS** (*Elastic Container Service*): **orquestador propio de AWS**, más sencillo.
- **Amazon EKS** (*Elastic Kubernetes Service*): orquestador basado en **Kubernetes**, el sistema de código abierto más usado.
- **AWS Fargate:** **ejecuta los containers sin que administres servidores**. No es un orquestador: se usa con ECS o EKS.

```mermaid
flowchart LR
    R["ECR<br/>guarda la imagen"] --> O{"Orquestador<br/>ECS o EKS"}
    O -->|Tú administras<br/>los servidores| E["EC2"]
    O -->|Sin administrar<br/>servidores| F["Fargate"]
```

## ECS vs. EKS

| | ECS | EKS |
|---|---|---|
| **Tecnología** | Propia de AWS | Kubernetes |
| **Dificultad** | Más sencillo | Más complejo |
| **Úsalo si** | Empiezas o solo trabajas en AWS | Ya usas Kubernetes o quieres poder moverte a otras nubes |

## EC2 vs. Fargate

| | EC2 | Fargate |
|---|---|---|
| **Servidores** | Los administras tú | Los administra AWS |
| **Pago** | Por las instancias encendidas | Por la CPU y la memoria que pide cada container |
| **Úsalo si** | Necesitas control del servidor | Quieres centrarte en la aplicación |

**Para recordarlo:**

- **Guardar imágenes** → ECR
- **Orquestar, fácil y de AWS** → ECS
- **Orquestar con Kubernetes** → EKS (la **K** es de Kubernetes)
- **Containers sin servidores** → Fargate

Ver también: [[EC2]], [[Lambda]] y [[Responsabilidades en AWS]].
