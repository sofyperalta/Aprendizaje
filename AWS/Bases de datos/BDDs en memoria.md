# BDDs en memoria

Guardan los datos en **memoria RAM** en lugar de disco, por lo que responden en microsegundos o muy pocos milisegundos. Se usan sobre todo como **caché**: evitan repetir consultas a la base principal y reducen su carga.

## Amazon ElastiCache

**ElastiCache** es el servicio gestionado de caché en memoria de AWS. Se coloca entre la aplicación y la base de datos, y funciona con cualquier base (RDS, Aurora, etc.).

- **Motores:** Valkey, Redis OSS y Memcached.
- **Valkey / Redis OSS:** estructuras de datos avanzadas, replicación, failover automático y backups.
- **Memcached:** más sencillo, multihilo y pensado para una caché simple.
- **Uso:** la aplicación debe gestionar la caché en su código (qué guardar, cuándo leerlo y cuándo invalidarlo).

**Ideal para:** resultados de consultas frecuentes, sesiones de usuario y rankings en tiempo real.

## DynamoDB Accelerator (DAX)

**DAX** es una caché en memoria gestionada y **exclusiva para DynamoDB**. Reduce las lecturas de milisegundos a **microsegundos**.

- **Uso:** es compatible con la API de DynamoDB, así que requiere pocos cambios en el código: se usa el cliente de DAX apuntando a su clúster.
- **Escrituras:** es *write-through*: escribe primero en DynamoDB y después en la caché.
- **Consistencia:** solo acelera lecturas *eventually consistent*. Las *strongly consistent* pasan directamente a DynamoDB.

**Ideal para:** aplicaciones con muchas lecturas repetidas sobre los mismos ítems.

## ElastiCache vs. DAX

| | ElastiCache | DAX |
|---|---|---|
| **Funciona con** | Cualquier base de datos | Solo DynamoDB |
| **Cambios en el código** | Hay que programar la lógica de caché | Mínimos |
| **Motor** | Valkey, Redis OSS o Memcached | Propio de AWS |
| **Elígelo si** | Usas RDS o Aurora, o necesitas una caché flexible | Ya usas DynamoDB y quieres acelerar lecturas |

Ver también: [[BDDs relacionales]] y [[BDDs no relacionales]].
