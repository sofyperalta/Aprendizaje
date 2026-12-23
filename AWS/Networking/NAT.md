# NAT

**NAT** (*Network Address Translation*) es una técnica que **traduce direcciones IP privadas a una IP pública**. En AWS permite que los recursos de una subred privada salgan a Internet, sin que nadie pueda iniciar una conexión hacia ellos desde fuera.

> **Analogía:** es como la recepción de una oficina. Los empleados llaman al exterior y siempre aparece el número de la recepción; si alguien de fuera quiere llamar directamente a un empleado, no puede.

**Ejemplo:** un servidor en una subred privada necesita descargar actualizaciones, pero no debe ser accesible desde Internet.

## Cómo funciona

```
Servidor (subred privada) → NAT (subred pública) → Internet Gateway → Internet
```

1. El servidor envía la petición, y la tabla de rutas de su subred la dirige al NAT.
2. El NAT cambia la IP privada por su IP pública y la envía a Internet.
3. Cuando llega la respuesta, el NAT se la devuelve al servidor.

## Opciones en AWS

- **NAT Gateway:** servicio gestionado por AWS. Escala automáticamente y es la opción recomendada. Se paga por hora y por GB procesado.
- **NAT Instance:** una instancia EC2 que configuras y mantienes tú. Puede salir más barata con poco tráfico, pero da más trabajo.

**Para recordarlo:** el **Internet Gateway** permite conexiones de entrada y salida; el **NAT** solo permite iniciar conexiones de salida.

Ver también: [[VPC]] y [[Seguridad de red]].
