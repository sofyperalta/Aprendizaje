# Data Lifecycle Manager vs AWS Backup

Dos servicios para **automatizar copias de seguridad** y borrar las antiguas, para no pagar por copias que ya no necesitas.

- **Amazon Data Lifecycle Manager** (DLM): crea, conserva y borra automáticamente los **snapshots de EBS** y las imágenes (AMI) de EC2 basadas en ellos.
- **AWS Backup:** gestiona **desde un solo lugar** las copias de **muchos servicios**, como EBS, EC2, RDS, DynamoDB, EFS y S3.

> **Analogía:** Data Lifecycle Manager es un temporizador que solo hace copias de tus discos. AWS Backup es una empresa que se encarga de las copias de toda la casa.

## Versus

| | Data Lifecycle Manager | AWS Backup |
|---|---|---|
| **Qué copia** | Solo snapshots de EBS y AMI | Muchos servicios de AWS |
| **Gestión** | Reglas sencillas para EBS | Centralizada, también entre varias cuentas |
| **Informes de cumplimiento** | No | Sí |
| **Costo** | El servicio es gratis; pagas los snapshots guardados | Pagas las copias guardadas y las restauraciones |
| **Ejemplo** | Un snapshot diario de un disco, que se borra a los 7 días | Copias de todas las bases de datos y discos de la empresa |

**Para recordarlo:** **solo EBS** → **Data Lifecycle Manager**. **Varios servicios, todo centralizado** → **AWS Backup**.

Ver también: [[S3, EBS y EFS]].
