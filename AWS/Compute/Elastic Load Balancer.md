# Elastic Load Balancer

**Elastic Load Balancing** (ELB) es el servicio de AWS que **reparte el tráfico entre varios destinos**, como instancias EC2, contenedores o direcciones IP. Así ninguno se satura mientras otros están libres.

> **Analogía:** es la persona que recibe a los clientes en un restaurante y los sienta en la zona del camarero menos ocupado.

```mermaid
flowchart LR
    U["Usuarios"] --> L["Load<br/>Balancer"]
    L --> A["EC2 en zona A"]
    L --> B["EC2 en zona B"]
    L -.-x C["EC2 con fallo"]
```

- **Un solo punto de entrada:** los usuarios se conectan al balanceador, sin saber cuántas instancias hay detrás.
- **Comprueba el estado** (*health checks*): deja de enviar tráfico a las instancias que fallan.
- **Alta disponibilidad:** reparte entre varias zonas de disponibilidad de una región.
- **Gestionado por AWS:** escala automáticamente según el tráfico.

## Tipos

| Tipo | Tráfico | Cuándo conviene |
|---|---|---|
| **Application Load Balancer** (ALB) | HTTP y HTTPS (capa 7) | Webs y microservicios. Puede dirigir según la URL, como `/pedidos` o `/pagos` |
| **Network Load Balancer** (NLB) | TCP, UDP y TLS (capa 4) | Millones de peticiones por segundo con muy baja latencia, o IP fija |
| **Gateway Load Balancer** (GWLB) | Paquetes IP (capa 3) | Pasar el tráfico por firewalls u otros equipos de seguridad de terceros |

> También existe el **Classic Load Balancer**, de una generación anterior. No se recomienda para proyectos nuevos.

**Para recordarlo:** **A** de *Application* → webs (HTTP). **N** de *Network* → máximo rendimiento. **G** de *Gateway* → firewalls.

Ver también: [[Escalabilidad vs Elasticidad#EC2 Auto Scaling|EC2 Auto Scaling]] y [[EC2]].
