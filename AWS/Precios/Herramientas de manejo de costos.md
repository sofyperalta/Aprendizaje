# Herramientas de manejo de costos

Cuatro herramientas para **entender y controlar cuánto gastas en AWS**.

- **AWS Cost Explorer:** muestra tus costos en **gráficos**, para ver tendencias y filtrar por servicio, cuenta o región. También hace **previsiones** del gasto futuro.
- **AWS Cost and Usage Report** (CUR): genera el **informe más detallado** de costos y uso. Se guarda como archivos en **S3**, para analizarlos con otras herramientas.
- **AWS Budgets:** defines un **presupuesto** y te **avisa** por email o SNS cuando lo superas, o cuando se prevé que lo superes. También puede ejecutar acciones, como detener instancias.
- **AWS Billing Conductor:** crea una **factura personalizada** para repartir los costos entre equipos o clientes, con **tus propias tarifas**. No cambia lo que AWS te cobra.

> **Analogía:** Cost Explorer es el gráfico de gastos de la app de tu banco. El Cost and Usage Report es el extracto completo, con cada movimiento. Budgets es la alerta que te llega cuando gastas demasiado. Billing Conductor es dividir la cuenta del restaurante y decidir cuánto paga cada uno.

## Versus

| | Cost Explorer | Cost and Usage Report | Budgets | Billing Conductor |
|---|---|---|---|---|
| **Para qué sirve** | Visualizar | Analizar a fondo | Avisar y controlar | Repartir costos |
| **Qué ofrece** | Gráficos y filtros | Archivos con todos los datos | Alertas y acciones | Facturas con tus tarifas |
| **Nivel de detalle** | Resumido | El máximo, línea por línea | El del presupuesto que definas | Por grupo de cuentas |
| **Dónde se ve** | En la consola de AWS | En S3, con Athena, Redshift o Quick (ver [[Analítica]]) | En la consola, y en los avisos | En la consola, y en informes |
| **Ejemplo** | "¿Qué servicio me ha costado más este mes?" | "Quiero el costo por hora de cada recurso" | "Avísame si paso de 50 $ al mes" | "Quiero cobrar a cada departamento su parte" |

**Para recordarlo:**

- **Ver** gráficos y previsiones → **Cost Explorer**
- **El máximo detalle** → **Cost and Usage Report**
- **Recibir una alerta** → **Budgets**
- **Repartir costos con tus tarifas** → **Billing Conductor**

Ver también: [[Modelos de precio]].
