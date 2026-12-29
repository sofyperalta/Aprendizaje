# Responsabilidades en AWS

En AWS, **cuánto trabajo te toca a ti depende del servicio**. Según lo que gestiona AWS, hay tres niveles:

- **No gestionado** (*unmanaged*): AWS cuida el equipo físico y tú, **casi todo lo demás**, incluido el sistema operativo. Ejemplo: **EC2**.
- **Gestionado** (*managed*): AWS cuida también el **sistema operativo y el software**. Tú eliges la configuración y la capacidad. Ejemplo: **RDS**.
- **Totalmente gestionado** (*fully managed*): **no ves ni administras servidores**, y la capacidad se ajusta sola. Tú pones el código o los datos. Ejemplo: **Lambda**.

> **Analogía:** es como comer pizza. No gestionado: te dan la cocina y la preparas tú. Gestionado: la compras hecha y la horneas. Totalmente gestionado: vas al restaurante y solo comes.

```mermaid
flowchart LR
    A["No gestionado<br/>EC2"] -->|menos trabajo<br/>menos control| B["Gestionado<br/>RDS"]
    B -->|menos trabajo<br/>menos control| C["Totalmente<br/>gestionado<br/>Lambda"]
```

## Versus

| | No gestionado (EC2) | Gestionado (RDS) | Totalmente gestionado (Lambda) |
|---|---|---|---|
| **Equipo físico** | AWS | AWS | AWS |
| **Sistema operativo y parches** | Tú | AWS | AWS |
| **Software base** | Tú | AWS (motor de base de datos) | AWS (entorno de ejecución) |
| **Capacidad y escalado** | Tú | Tú la eliges; AWS facilita el cambio | AWS, automático |
| **Permisos y acceso** | Tú | Tú | Tú |
| **Datos y código** | Tú | Tú | Tú |
| **Cuándo conviene** | Necesitas control total del servidor | Quieres menos mantenimiento, pero elegir la configuración | Quieres centrarte solo en tu aplicación |

> La línea entre *managed* y *fully managed* no es exacta: AWS a veces usa los dos términos para el mismo servicio. Lo importante es **quién se encarga de cada tarea**.

**Para recordarlo:** cuanto más gestionado, **menos trabajo y menos control**. Los **datos** y los **permisos** son siempre cosa tuya.

Ver también: [[AWS Shared Responsibility Model]], [[EC2]] y [[BDDs relacionales]].
