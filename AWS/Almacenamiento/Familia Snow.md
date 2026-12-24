# Familia Snow

La **familia Snow** son **dispositivos físicos que AWS envía** para mover grandes cantidades de datos a la nube **sin usar Internet**.

> **Analogía:** si copiar los datos por Internet tardaría meses, es más rápido guardarlos en un disco y mandarlo por mensajería.

> **Ya no se puede contratar:** no admite clientes nuevos, y AWS termina el soporte de Snowball el 31 de diciembre de 2026. Aún aparece en mucho material de estudio.

## Cómo funciona

```
AWS envía el dispositivo → copias tus datos → lo devuelves → AWS carga los datos en S3
```

## Dispositivos

| Dispositivo | Tamaño | Capacidad aproximada |
|---|---|---|
| **Snowcone** | Pequeño y portátil | Hasta 14 TB |
| **Snowball Edge** | Como una maleta | Hasta 210 TB. También puede procesar datos sin conexión |
| **Snowmobile** | Un camión | Hasta 100 PB |

## Qué usar ahora

- **AWS DataSync:** copia los datos **por la red**.
- **AWS Data Transfer Terminal:** llevas tus discos a un **local de AWS** y los subes desde allí.
- **AWS Outposts:** para **procesar datos** en tus propias instalaciones.

**Para recordarlo:** muchos datos y poca conexión → **Snow**. De menor a mayor: **cono, bola, camión**.

Ver también: [[Storage Gateway]] y [[S3, EBS y EFS]].
