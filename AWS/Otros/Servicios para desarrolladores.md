# Servicios para desarrolladores

Herramientas de AWS para **escribir, compilar, publicar y supervisar** aplicaciones.

## Entran en el Cloud Practitioner

| Servicio             | Qué hace                                                                     |
| -------------------- | ---------------------------------------------------------------------------- |
| **AWS CodeBuild**    | **Compila** el código y ejecuta las pruebas                                  |
| **AWS CodePipeline** | **Automatiza** todos los pasos, desde el código hasta la publicación (CI/CD) |
| **AWS X-Ray**        | **Sigue el recorrido** de cada petición para encontrar errores y lentitud    |

## Otros servicios

| Servicio             | Qué hace                                                              |
| -------------------- | --------------------------------------------------------------------- |
| **AWS CodeCommit**   | **Guarda el código** en repositorios Git privados, parecido a GitHub  |
| **AWS CodeArtifact** | **Guarda paquetes** y dependencias, como los de npm, pip o Maven      |
| **AWS AppConfig**    | **Cambia la configuración** de una aplicación sin volver a publicarla |
| **AWS CloudShell**   | **Terminal en el navegador**, lista para usar comandos de AWS         |

## Cómo encajan

```
CodeCommit (guarda) → CodeBuild (compila y prueba) → publicación → X-Ray (supervisa)
└─────────── CodePipeline (automatiza) ────────────┘
```

**Para recordarlo:**

- **Build** → compilar
- **Pipeline** → automatizar todo el proceso
- **X-Ray** → una radiografía de tu aplicación
- **Commit** → guardar código
- **Artifact** → guardar paquetes
- **Shell** → terminal
