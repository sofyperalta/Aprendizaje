# Interactuando con AWS

Hay tres formas principales de usar AWS. Las tres hacen lo mismo por debajo: envían peticiones a las **API** de AWS.

- **Consola de administración** (*AWS Management Console*): la **página web** de AWS. Creas y gestionas recursos con botones y menús.
- **AWS CLI** (*Command Line Interface*): permite usar AWS **escribiendo comandos en una terminal**. Los comandos se pueden guardar en *scripts* para automatizar tareas.
- **AWS SDK** (*Software Development Kit*): **librerías para usar AWS desde el código** de una aplicación, en lenguajes como Python, Java o JavaScript.

> **Analogía:** es como pedir comida. La consola es elegir en la carta con fotos, la CLI es dictar el pedido por teléfono y el SDK es una aplicación que hace el pedido por ti.

## Versus

| | Consola | AWS CLI | AWS SDK |
|---|---|---|---|
| **Cómo se usa** | Navegador | Terminal | Código |
| **Ideal para** | Aprender, explorar y tareas puntuales | Automatizar tareas repetitivas | Integrar AWS en una aplicación |
| **Cómo te identificas** | Usuario y contraseña, mejor con MFA | Credenciales de acceso | Credenciales de acceso |
| **Ejemplo** | Crear tu primera instancia EC2 | Listar tus buckets con `aws s3 ls` | Una app que guarda en S3 las fotos de sus usuarios |

**Para recordarlo:** **clics** → Consola. **Comandos** → CLI. **Código** → SDK.

Ver también: [[Computación en la Nube]] y [[EC2]].
