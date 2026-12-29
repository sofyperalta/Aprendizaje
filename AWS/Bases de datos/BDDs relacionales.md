# BDDs relacionales

## Transaccionales (OLTP)

Pensadas para el día a día de una aplicación: muchas operaciones pequeñas y rápidas de lectura y escritura, como registrar un pedido o actualizar un usuario.

### Amazon RDS

**RDS** (*Relational Database Service*) es el servicio gestionado de AWS para bases de datos relacionales. AWS se encarga de la infraestructura, los parches, los backups y la recuperación ante fallos; tú te ocupas de los datos, el esquema y las consultas.

- **Motores:** PostgreSQL, MySQL, MariaDB, Oracle, SQL Server y Db2.
- **Multi-AZ:** mantiene una réplica en otra zona de disponibilidad y cambia a ella si falla la principal. Sirve para **alta disponibilidad**.
- **Read replicas:** copias de solo lectura con replicación asíncrona. Sirven para **escalar lecturas**.

#### Replicación síncrona vs. asíncrona

La diferencia está en **cuándo se confirma la escritura** a la aplicación.

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant P as Principal
    participant R as Réplica
    Note over A,R: Síncrona: espera a la réplica
    A->>P: Escribe
    P->>R: Copia el dato
    R-->>P: Copiado
    P-->>A: Confirmado
    Note over A,R: Asíncrona: no espera
    A->>P: Escribe
    P-->>A: Confirmado
    P->>R: Copia el dato después
```

|                                | Síncrona                                | Asíncrona                           |
| ------------------------------ | --------------------------------------- | ----------------------------------- |
| **Confirma la escritura**      | Cuando la réplica también tiene el dato | En cuanto lo guarda la principal    |
| **Velocidad de escritura**     | Algo más lenta                          | Casi no se ve afectada              |
| **Retraso de la réplica**      | Sin retraso en los datos confirmados    | Puede haberlo (*replica lag*)       |
| **Si falla la principal**      | No se pierden datos confirmados         | Pueden perderse los últimos cambios |
| **En RDS la usa**              | Multi-AZ (instancia *standby*)          | Read replicas                       |
| **¿La copia admite lecturas?** | No, solo sirve para el failover         | Sí                                  |
| **Objetivo**                   | Alta disponibilidad                     | Escalar lecturas                    |

> El despliegue Multi-AZ de tipo **clúster** es un caso intermedio: usa replicación *semisíncrona* (basta con que confirme una de sus dos copias) y ambas admiten lecturas.

### Amazon Aurora

**Aurora** es el motor relacional creado por AWS, compatible con **MySQL** y **PostgreSQL**. Forma parte de RDS, pero con una arquitectura propia que separa el cómputo del almacenamiento.

- **Almacenamiento:** crece automáticamente y guarda 6 copias de los datos repartidas en 3 zonas de disponibilidad.
- **Réplicas:** hasta 15 réplicas de lectura que comparten el mismo almacenamiento, con failover rápido.
- **Aurora Serverless:** ajusta la capacidad automáticamente según la demanda.

### ¿Cuál elegir?

|                    | RDS                                    | Aurora                                 |
| ------------------ | -------------------------------------- | -------------------------------------- |
| **Motores**        | Seis, incluidos Oracle y SQL Server    | Compatible con MySQL y PostgreSQL      |
| **Almacenamiento** | Volúmenes EBS asociados a la instancia | Distribuido y compartido en 3 zonas    |
| **Ideal para**     | Cargas sencillas o motores específicos | Alto rendimiento y alta disponibilidad |
| **Coste**          | Suele ser menor en cargas pequeñas     | Suele ser mayor                        |

## Analíticas (OLAP)

Pensadas para analizar grandes volúmenes de datos históricos: menos consultas, pero más complejas, como comparar las ventas de los últimos 5 años.

### Amazon Redshift

**Redshift** es el *data warehouse* (almacén de datos) gestionado de AWS. Reúne datos de distintas fuentes para analizarlos con **SQL**, a escala de petabytes. Está basado en PostgreSQL, pero optimizado para análisis y no para transacciones.

- **Almacenamiento por columnas:** lee solo las columnas que necesita la consulta y comprime mejor los datos.
- **Procesamiento en paralelo (MPP):** un nodo líder reparte cada consulta entre varios nodos de cómputo.
- **Redshift Serverless:** ajusta la capacidad automáticamente, sin administrar clústeres.
- **Redshift Spectrum:** consulta datos directamente en S3, sin cargarlos antes.

**Ideal para:** informes, *business intelligence* (por ejemplo, con QuickSight) y análisis de datos históricos.

**Menos indicada para:** ser la base de datos principal de una aplicación, con muchas escrituras pequeñas. Para eso, RDS o Aurora.

## Transaccionales vs. analíticas

| | Transaccionales (OLTP) | Analíticas (OLAP) |
|---|---|---|
| **Servicios** | RDS y Aurora | Redshift |
| **Almacenamiento** | Por filas | Por columnas |
| **Consultas** | Muchas, pequeñas y rápidas | Menos, complejas y sobre muchos datos |
| **Ejemplo** | Registrar un pedido | Analizar las ventas de 5 años |
