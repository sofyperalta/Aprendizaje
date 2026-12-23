# ML Frameworks e Infraestructura

Un **framework de Machine Learning** es un conjunto de herramientas de código para **crear y entrenar modelos** sin programar todo desde cero. Estos tres son de código abierto:

| Framework | Origen | Destaca por |
|---|---|---|
| **TensorFlow** | Google | Llevar modelos a producción, también en móviles y web |
| **PyTorch** | Meta | Ser flexible y fácil de usar; muy popular en investigación y en AI generativa |
| **Apache MXNet** | Apache | Entrenar en varias máquinas a la vez. **Proyecto retirado** en 2023 |

## Dónde se ejecutan en AWS

- **[[Machine Learning#Amazon SageMaker|Amazon SageMaker]]:** AWS gestiona los servidores.
- **Amazon EC2:** tú gestionas los servidores, con GPU o con chips de AWS: **Trainium** (pensado para entrenar) e **Inferentia** (para hacer predicciones).
- **Deep Learning AMIs y Containers:** imágenes con frameworks ya instalados.

**Para recordarlo:** el **framework** es la herramienta para crear el modelo; la **infraestructura** es donde se ejecuta.
