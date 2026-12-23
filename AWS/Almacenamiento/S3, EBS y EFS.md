# S3, EBS y EFS

Los tres servicios principales de almacenamiento de AWS.

- **Amazon S3** (*Simple Storage Service*): guarda **objetos** (archivos) en *buckets*. Se accede por Internet o por API, y su capacidad es prácticamente ilimitada.
- **Amazon EBS** (*Elastic Block Store*): **disco virtual** para una instancia EC2. Ahí se instala, por ejemplo, el sistema operativo.
- **Amazon EFS** (*Elastic File System*): **carpeta compartida** que varias instancias Linux pueden usar a la vez. Crece automáticamente.

> **Analogía:** S3 es como Google Drive, EBS es el disco duro de tu ordenador y EFS es la carpeta compartida de una oficina.

## S3 vs. EBS vs. EFS

| | S3 | EBS | EFS |
|---|---|---|---|
| **Tipo** | Objetos | Bloques | Archivos |
| **Lo usan** | Cualquier aplicación, por API | Normalmente, una instancia EC2 | Muchas instancias a la vez |
| **Alcance** | Una región | Una zona de disponibilidad | Una región |
| **Capacidad** | Prácticamente ilimitada | La defines tú | Crece sola |
| **Úsalo para** | Imágenes, backups, webs estáticas | Sistema operativo, bases de datos | Archivos compartidos |

**Para recordarlo:** archivos por API → **S3**. Disco de una instancia → **EBS**. Carpeta compartida → **EFS**.
