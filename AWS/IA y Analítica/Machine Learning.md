# Machine Learning

Servicios de AWS relacionados con Machine Learning: **SageMaker**, para crear tus propios modelos, y **CodeWhisperer**, un asistente que ayuda a programar.

## Amazon SageMaker

**Amazon SageMaker** es el servicio de AWS para **crear, entrenar y desplegar tus propios modelos de Machine Learning**. AWS gestiona los servidores. Desde diciembre de 2024 se llama **Amazon SageMaker AI**.

> **Analogía:** los servicios de [[Inteligencia Artificial]] son comida preparada; SageMaker es una cocina equipada para hacer tu propia receta.

### Cómo se usa

1. **Preparar** los datos.
2. **Entrenar** el modelo con esos datos.
3. **Desplegar** el modelo para que haga predicciones.

**Ejemplo:** un banco entrena un modelo con sus propias transacciones para detectar fraudes.

**Para recordarlo:** AI lista para usar → **Rekognition, Polly, Lex**, etc. Modelo propio → **SageMaker**.

## Amazon CodeWhisperer

**Amazon CodeWhisperer** es un **asistente de programación con AI**: sugiere código en el editor mientras escribes, a partir de tus comentarios y del código que ya tienes.

> **Analogía:** es como el texto predictivo del móvil, pero para programar.

**Ejemplo:** escribes el comentario "función que suba un archivo a S3" y te propone el código.

### Qué pasó con CodeWhisperer

- **2024:** pasó a formar parte de **Amazon Q Developer**.
- **Mayo de 2026:** Q Developer dejó de admitir registros nuevos.
- **Abril de 2027:** termina el soporte de sus extensiones para editores. AWS recomienda pasar a **Kiro**.

### CodeWhisperer vs. CodeGuru

- **CodeWhisperer:** ayuda a **escribir** código.
- **CodeGuru:** **revisa** código ya escrito (ver [[Inteligencia Artificial]]).

Ver también: [[AI vs Machine Learning]] y [[ML Frameworks e Infraestructura]].
