# BDDs no relacionales

## Amazon DynamoDB

**DynamoDB** es la base de datos NoSQL de AWS, de tipo **clave-valor y documentos**. Es *serverless*: no hay servidores que administrar, escala automáticamente y responde en milisegundos de un solo dígito, incluso con mucho tráfico.

- **Estructura:** los datos se guardan en tablas con ítems (parecidos a filas) y atributos (parecidos a columnas). Salvo la clave primaria, cada ítem puede tener atributos distintos.
- **Clave primaria:** una *partition key*, sola o combinada con una *sort key*. Identifica cada ítem.
- **Capacidad:** *on-demand* (pagas por petición) o *provisioned* (defines la capacidad de lectura y escritura).
- **Alta disponibilidad:** replica los datos automáticamente en 3 zonas de disponibilidad.
- **Consistencia:** las lecturas son *eventually consistent* por defecto; se pueden pedir *strongly consistent*.
- **Extras:** *Global Tables* (réplicas en varias regiones), *Streams* (registro de cambios) y *DAX* (caché en memoria).

**Ideal para:** carritos de compra, sesiones de usuario, videojuegos, IoT y aplicaciones con mucho tráfico y accesos por clave.

**Menos indicada para:** consultas con *joins*, informes complejos o búsquedas que no se conocen de antemano. Ahí suele encajar mejor una base relacional: [[BDDs relacionales]].
