# Analítica

Servicios de AWS para **reunir, preparar, analizar y visualizar datos**.

| Servicio | Qué hace | Ejemplo |
|---|---|---|
| **Amazon Athena** | Consulta con **SQL** archivos guardados en **S3**, sin servidores | Buscar errores en los logs de S3 |
| **AWS Glue** | **Prepara datos** (ETL: extraer, transformar y cargar), sin servidores | Limpiar y unir datos antes de analizarlos |
| **Amazon Kinesis** | Recoge y procesa datos en **tiempo real** | Analizar los clics de una web al momento |
| **Amazon EMR** | Procesa **big data** con Apache Spark y Hadoop | Procesar terabytes de datos |
| **Amazon Redshift** | ***Data warehouse*** para analizar datos con SQL | Comparar las ventas de los últimos 5 años |
| **Amazon OpenSearch Service** | **Busca** y analiza texto y logs | El buscador de una tienda online |
| **Amazon Quick** (antes QuickSight) | Crea **paneles y gráficos** | Un panel de ventas para dirección |

## Cómo encajan

```
Kinesis (recoge) → S3 (guarda) → Glue (prepara) → Athena o Redshift (analiza) → Quick (muestra)
```

## Athena vs. Redshift

- **Athena:** consultas puntuales sobre archivos que ya están en S3. Por defecto pagas por los datos que analizas.
- **Redshift:** análisis complejos y frecuentes sobre muchos datos (ver [[BDDs relacionales#Amazon Redshift|Redshift]]).

**Para recordarlo:**

- **SQL sobre S3** → Athena
- **ETL** → Glue
- **Tiempo real** → Kinesis
- **Spark o Hadoop** → EMR
- **Data warehouse** → Redshift
- **Búsquedas y logs** → OpenSearch
- **Paneles** → Quick

Ver también: [[Inteligencia Artificial]].
