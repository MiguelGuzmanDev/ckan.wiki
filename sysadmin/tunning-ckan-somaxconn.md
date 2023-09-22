# Sysadmin Ckan

## Tunning Ckan

> Troubleshooting

## CKAN version

2.10

## Describe the bug
En los logs de Ckan se encuentra el error:

```bash
- *** uWSGI listen queue of socket "127.0.0.1:42011" (fd: 4) full !!! (100/100) ***
```

### Steps to reproduce
Cargar el Ckan sitio web en el navegador, no carga

### Expected behavior
Que el sitio Ckan cargue via web

### Additional details

N/A

### Solutión

> Este texto incluye la información adicional sobre el entorno de esquema de balanceo de carga de CKAN, cómo se solucionó utilizando el comando `sysctl`, y la recomendación de ajustar el valor de `somaxconn` según las necesidades específicas del entorno.

Resolviendo el Error "uWSGI listen queue of socket" en un Esquema Load Balancer de CKAN

En este artículo, abordaremos un error común que puede encontrar al trabajar con aplicaciones web basadas en uWSGI en un entorno de esquema de balanceo de carga con CKAN. El error en cuestión es:

```
uWSGI listen queue of socket exceeded while connecting to ...
```

Este error puede ocurrir cuando uWSGI no puede manejar la cantidad de conexiones pendientes en la cola de escucha de un socket. A continuación, explicaremos las posibles causas de este problema y cómo solucionarlo.

#### Causas del Error

El error "uWSGI listen queue of socket" suele ocurrir debido a la configuración predeterminada del kernel de Linux para el parámetro `somaxconn`. Este parámetro limita la cantidad de conexiones pendientes en la cola de escucha del socket.

#### Solución

Para solucionar este error, es necesario aumentar el valor de `somaxconn`. Aquí están los pasos para hacerlo:

validar parámetro actual:

```bash
sysctl net.core.somaxconn
```

1. Edite `/etc/sysctl.conf`

Abra el archivo `/etc/sysctl.conf` en su servidor usando su editor de texto preferido:

```bash
vim /etc/sysctl.conf
```

2. Agregar lo siguiente al final:

```bash
# Cantidad de conexiones pendientes en la cola de escucha del socket.
# Ckan en este server con 8 CPUs y 8 G en RAM podemos usarlo hasta en 500
# usarlo a discración, es importante realizar pruebas y ajustes en función 
# de la carga de trabajo real y el rendimiento del sistema, un valor muy alto puede consumir más recursos del sistema.
# Un valor de 200 o incluso 500 podría ser apropiado para este server.
net.core.somaxconn = 250
```

También se puede usar el comando sysctl -w net.core.somaxconn=250 establecerá el valor en 250 de forma inmediata, pero no persistirá después de un reinicio del sistema.

El valor predeterminado de net.core.somaxconn puede variar según la distribución de Linux y la versión del kernel que estés utilizando. Sin embargo, en muchas distribuciones Linux, el valor predeterminado es 128.

3. Aplicar configuración:

```bash
sysctl -p
```

Esto recargará la configuración del kernel y establecerá el nuevo valor de somaxconn.

4. Reiniciar el uWSGI del ckan:

```bash
systemctl restart ckan-uwsgi.service
```

Con estos pasos se debe resolver el error "uWSGI listen queue of socket" en tu esquema de balanceo de carga de CKAN. Ahora, uWSGI podrá manejar un mayor número de conexiones pendientes en la cola de escucha de sockets.

Es importante mencionar que el valor de somaxconn puede variar según las necesidades específicas de tu entorno y la carga de trabajo de CKAN. Ajustar este valor según sea necesario para garantizar un rendimiento óptimo.

¡Esperamos que esta guía te haya ayudado a resolver este problema común en entornos de CKAN con balanceo de carga!

### Conclusión

El ajuste de net.core.somaxconn puede ayudar a optimizar el rendimiento de uWSGI y resolver problemas de la cola de escucha del socket. Sin embargo, es importante realizar pruebas y ajustes en función de la carga de trabajo real y el rendimiento del sistema.

Recuerda que los valores recomendados pueden variar según tu entorno específico, por lo que es esencial realizar un seguimiento y ajustar estos valores según sea necesario.