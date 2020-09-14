## ¡Desarrollo de la Pep 2! 

## Marco Teórico

Se realizara una pequeña descripción de las nuevas tecnologías que fueron utilizadas dentro de este desarrollo de la Pep.

* ***Kubernetes***: Es una plataforma portable y extensible de código abierto para administrar cargas de trabajo y servicios. Kubernetes facilita la automatización y la configuración declarativa. Tiene un ecosistema grande y en rápido crecimiento. El soporte, las herramientas y los servicios para Kubernetes están ampliamente disponibles.[1] Principalmente, realizaremos una refinición de los conceptos basicos que debemos manejar dentro de kubernetes para tener un entendimiento del procedimiento que se realizara:

  * Pods: Es un grupo de uno o más contenedores implementados en un nodo único. Todos los contenedores de un pod comparten la dirección IP, la IPC, el nombre del host y otros recursos. Los pods abstraen la red y el almacenamiento del contenedor subyacente. Esto le permite mover los contenedores por el clúster con mayor facilidad. [5]

  * Nodos: Estas son máquinas realizan las tareas requeridas y asignadas. El master de Kubernetes las controla. [5]

* ***Docker Hub***: Es un servicio proporcionado por Docker para encontrar y compartir imágenes de contenedores en nuestros ordenadores. El mismo, presenta las siguientes características o elementos principales [2]:
  * Repositorios.
  * Equipos y organizaciones.
  * Imágenes oficiales.
  * Imágenes de editores.
  * Creaciones.
  * Webhooks.

* ***Rancher***: Es una plataforma (PaaS, Platform as a Service) open source que corre en Docker. Permite desplegar aplicaciones en container en cualquier infraestructura en producción, apoyándose en herramientas open source. En la parte de orquestación de containers, implementa varias soluciones pudiendo elegir entre Docker Swarm, Kubernetes o Mesos. [3]

* ***DigitalOcean***: Es un proveedor de hospedaje en la nube y que cuenta con opciones superiores a métodos tradicionales. Considerada como una de las 3 mejores del giro a nivel mundial, su principal atractivo consiste en la escalabilidad, lo que te permite contar con más recursos a medida que tu presencia digital se fortalece. [4]

## Arquitectura
![](https://i.imgur.com/XJgukcl.png)

El despliegue de la soluciòn mantiene el uso de Docker como en la evaluación Pep I pero añadiendo tecnologías que permiten entregar la posibilidad de manejar la escalabilidad de una forma más simple, rápida y confiable. En el diagrama de despliegue expuesto en la figura anterior se destacan las tecnologías utilizadas, que corresponden a:

- Rancher: Utilizado para gestionar el número de nodos, pots y cualquier otra configuración de Kubernetes, se elige esta tecnología gracias a su facilidad de montar ambientes Kubernetes en poco tiempo y con alta confiabilidad, además de que el servidor de Rancher se puede desplegar como contenedor de docker a través de su imagen. 
- Kubernetes: Utilizado para la administración del clúster de servidores en el cual está desplegado el sistema Api de la aplicación. Útil a la hora de cambiar el número de pods, nodos y varias otras configuraciones que tienen relación con la escalabilidad, disponibilidad y varios otros tópicos que son de interés en un sistema distribuido. 
- Compute engine - Google Cloud: Utilizado para montar el ambiente de Rancher y Kubernetes 
- Digital Ocean Api: Utilizado por Rancher para la creación, modificación y eliminación de nodos virtuales. Rancher gestiona todas las las acciones con dichos nodos a través de una API de cliente que se enlaza a la cuenta en donde se facturan los usos.
- Digital Ocean Droplets: Similar a Compute engine de Google cloud los Droplets son servidores en la nube con ubuntu 16.04 en este caso y su utilización se concentra en mantener la API de la comisaría virtual en cada nodo.

Para poder evidenciar la implementación realizada se procede a dejar visualizaciones que indican el correcto funcionamiento del trabajo realizado.

![](https://i.imgur.com/3tkspRZ.png)

![](https://i.imgur.com/mizlaf4.png)

## Análisis

### Desde la mirada de un sistema distribuido

| Características | ¿ Qué significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- |
| Disponibilidad de los recursos  |   Facilitar a los usuarios y aplicaciones acceder recursos remotos de manera eficiente, es decir dispone de una disponibilidad de la información garantizada lo cual nos indica que la continuidad del negocio esta resguardada en un 99,99% o bien el porcentaje que proveedor provea | El sistema cuenta con una mayor disponibilidad en comparación con la entrega anterior, debido a la implementación de la tecnología de Kubernetes que se le implemento, ya que esto nos permite preservar de una mayor disponibilidad siempre y cuando contenga en ejecución tres o cinco nodos "etcd" [6], esto se produce ya que si uno de las instancia que contiene la aplicación en ejecución deja de funcionar o bien llega a su máximo de consultas en simultaneo, las demás instancia en ejecución pueden tomar esa responsabilidad y poder responder a la necesidad del negocio en dicho momento, provocando una mayor disponibilidad de los recursos hacia los usuarios.
| Transparencia de la distribución  | Describe el hecho de esconder procesos y recursos que estén físicamente distribuidos en múltiples computadores. Además, usuarios y aplicaciones solo visualizan un único sistema. Finalmente, para lograr que un sistema distribuido sea transparente este debe contar y cumplir con las siguientes características: Concurrencia, Ubicación, Persistencia , Migración, Acceso, Falla, Re-localización y Réplicas. | Al tener la implementación en un sistema de Kubernetes, podemos asegurar que las distintas instancias del backend que contiene el sistema se encuentra en ejecución en un servidor distinto a donde se despliega la base de datos y el frontend. Esto se produce debido que kubernetes se encarga de desplegar una cantidad de "n" replicaciones del sistema de backend en base a como el contexto del sistema lo necesite, con esto los referimos a que a medida que aumenta las solicitudes al sistema se realiza una mayor cantidad de replicas del sistema para poder satisfacer de mejor manera las necesidades que esta enfrentando, cada una de estas nuevas instancias que aparecen se despliegan en distintos servidores, lo cual nos hace tener una sistema de backend distribuido en red.
| Apertura | Describe al sistema que ofrece servicios bajo reglas estándar (sintaxis, semántica). Se caracterizan por utilizar Interface Definition Language (IDL), el cual es un lenguaje de especificación de componentes de un sistema, ejemplos de estos son: Advanced Programming Interface (API) o llamadas a procedimientos remotos (RPC) | El sistema mantiene las características anteriores para poder cumplir con la apertura del sistema, ya que a pesar de contener mas instancias del sistema, la comunicación se basa en API REST, la cual sigue teniendo la transferencia de información mediante un formato Json, ya sea para cuando se crea un nuevo formulario o se solicita la validación de uno. Lo anterior nos permite mantener la facilidad de poder migrar a otro sistema, ya que las entradas y salidas de los distintos servicios que se poseen se mantiene constante durante el tiempo.
| Escalabilidad Horizontal y Vertical | Es la propiedad deseable de un sistema que indica su habilidad para reaccionar y adaptarse sin perder calidad, o bien manejar el crecimiento continuo de trabajo de manera fluida, o bien para estar preparado para hacerse más grande sin perder calidad en los servicios ofrecidos. Debemos tener en cuenta que esto se puede realizar de manera Horizontal en donde se aumenta la cantidad de recursos del sistema y en la escalabilidad vertical se tiene que se aumenta la capacidad de los recursos que se tiene actualmente | El sistema actualmente contiene una escalabilidad horizontal, ya que es posible que este al tener un gran volumen de consultas de forma simultanea, puede realizar una replicación o bien abrir mas pods del servicio para poder atender mas consultas de forma concurrente, lo cual nos estaría brindando una escalabilidad de forma horizontal. Por parte, de la escalabilidad vertical tenemos que es posible implementarlo de la forma que tiene implementado el sistema actualmente, ya que sería posible poder aumentar la capacidad de los servidores en los cuales se tiene actualmente alojada la aplicación, sin embargo, esto no programado para que se haga de forma automática, además se tendría otra consecuencia que aumentaría el valor de mantención del servidor, ya que se tendría que contratar una cantidad mayor de memoria dentro de la instancia.

### Rendimiento

#### Descripción de los test
La descripción de los test que se aplican al sistema son los mismos que en la PEP 1. Véase en la sección Pep 1.1, donde el link para ingresar es el siguiente: 

- Link: https://github.com/CrisEspinoza/Distribuidos_Peps/wiki/Pep-1

#### Aplicación de los casos de prueba: Creación de formulario

**Clasificación de Medio de la creación de un permiso**

***Tráfico Constante***

![](https://i.imgur.com/qxkDWDb.png)
![](https://i.imgur.com/VbuSCx4.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 1500     |


***Tráfico Aumento***

![](https://i.imgur.com/OiHxmnJ.png)
![](https://i.imgur.com/FiobWUc.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 1552     |

***Tráfico Disminución***

![](https://i.imgur.com/k8i12t6.png)
![](https://i.imgur.com/3j0hazk.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 5127     |
| EHOSTUNREACH      | 2     |
| ECONNREFUSED      | 511     |
| ESOCKETTIMEDOUT      | 21     |


***Tráfico Gradual***

![](https://i.imgur.com/FdjAzSa.png)
![](https://i.imgur.com/7YKVmxB.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 473     |


**Clasificación de Alto**

***Tráfico Constante***

![constante-alta](https://i.imgur.com/2WKqlJv.png)
![](https://i.imgur.com/xc8hdI8.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 5120     |
| ETIMEDOUT      | 55     |
| ESOCKETTIMEDOUT      | 201    |

      
***Tráfico Aumento***

![](https://i.imgur.com/DjAGClk.png)
![](https://i.imgur.com/zEgiJ5V.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 8125     |
| ECONNRESET      | 345     |
| ECONNREFUSED      | 36    |
| ESOCKETTIMEDOUT      | 2083    |
| ETIMEDOUT      | 293    |


***Tráfico Disminución***

![](https://i.imgur.com/zQo9nfZ.png)
![](https://i.imgur.com/L2HSr23.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 689     |
| 400      | 1560     |
| ECONNRESET      | 157     |
| ECONNREFUSED      | 53    |
| ESOCKETTIMEDOUT      | 6743    |
| ETIMEDOUT      | 2127    |


***Tráfico Gradual***

![](https://i.imgur.com/tuWGuY0.png)
![](https://i.imgur.com/GXollpV.png)

Los resultados obtenidos fueron los siguientes:  

| Código   | Cantidad |
| -------- | -------- |
| 200      | 689     |
| 400      | 1560     |
| ESOCKETTIMEDOUT      | 912    |
| ETIMEDOUT      | 614    |

#### Aplicación de los casos de prueba: Validación de un formulario

***Clasificación medio de la validación***

***Tráfico Constante***

![](https://i.imgur.com/SlkBnHe.png)
![](https://i.imgur.com/RZgl4fS.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 241     |

***Tráfico Aumento***

![Uploading file..._i2rzy89ib]()

![]![](https://i.imgur.com/ZLKrRxo.png))

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 4795     |
| ECONNREFUSED      | 1942     |

***Tráfico Disminución***
![](https://i.imgur.com/Z3pnfHq.png)
![](https://i.imgur.com/P7PndLO.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 5096     |
| ECONNREFUSED      | 449     |
| ETIMEDOUT      | 39     |
| ESOCKETTIMEDOUT      | 53     |

#### Clasificación alta de la validación. 

***Tráfico Constante***
![](https://i.imgur.com/ctogFav.png)

![](https://i.imgur.com/rYtz17Y.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 3799     |
| EHOSTUNREACH      | 1189     |

***Tráfico Aumento***

![](https://i.imgur.com/4h8OQPH.png)
![](https://i.imgur.com/HgF8ijf.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 6544     |
| ECONNREFUSED      | 2716     |
| ECONNRESET      | 28     |
| ESOCKETTIMEDOUT      | 1877     |
| ETIMEDOUT      | 211     |

***Tráfico  Disminución***
![](https://i.imgur.com/4AHTZtK.png)

![](https://i.imgur.com/GsZg09H.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 6450     |
| ECONNRESET      | 231     |
| ESOCKETTIMEDOUT      | 2670     |
| ETIMEDOUT      | 311     |

***Tráfico Gradual***

![](https://i.imgur.com/QTd0kY7.png)
![](https://i.imgur.com/KkC34lW.png)

Los resultados obtenidos fueron los siguientes: 

| Código   | Cantidad |
| -------- | -------- |
| 200      | 1542     |

***Uso de CPU***

A continuación, se deja expuesto un gráfico que representa el uso de la CPU que se realiza al momento que se están realizando las pruebas al servidor.

![](https://i.imgur.com/dsiiTK2.png)

Para realizar un completo análisis en esta sección debemos primero dejar en claro que la totalidad de las CPU que contiene el servidor que se esta ocupando para realizar las pruebas contiene un total de 6, sin embargo, podemos observar que el máximo que se utiliza en el transcurso de las pruebas es un cercano a 2 CPU, acá es donde nos preguntamos ¿Por qué sucede este suceso?, bueno realizando estudios en nuestra investigación nos pudimos dar cuenta que sucede debido a un cuello de botella que se produce con la base de datos que se utiliza, en las secciones siguientes se realizara un análisis mas profundo de este suceso descrito.

## Resultados

Varias cosas han cambiado que proporcionan mejoras en los tópicos de interés de un sistema distribuido, mejoras que en teoría mejoran la tasa de respuesta, disponibilidad, número de consultas en concurrente y otros que proporcionan un mejor sistema resiliente a fallos, con mejor uso de sus recursos y más potente a la hora de proporcionar los servicios que tiene por objetivo disponibilizar. 
Pero, aún cuando se han implementado mejoras se ha encontrado una limitante que tiene relación con Postgresql ya que al realizar una seria de consultas de formas simultanea tenemos que se produce un cuello de botella proveniente desde las configuraciones internas que contiene Postgresql. En donde, nos dimos cuenta que la cantidad máxima de conexiones simultaneas en base a las características de nuestras características del servidor es de 100 consultas en simultaneo, en donde esto se puede evidenciar en la siguiente tabla

![](https://i.imgur.com/dRp0J8V.png)

Lo cual no provoca que el sistema de todas manera este limitado en responder acorde a la cantidad de solicitud que establece, sin poder aprovechar al máximo las características de un sistema distribuidos implementados con la tecnología de Kubernetes.

Aunque la base de datos genera un cuello de botella por su capacidad de conexiones en simultáneo, aun se encuentran diferencias considerables en el comportamiento del sistema al realizar la comparación entre las gráficas obtenidas luego de la ejecución de los test. Como por ejemplo los casos que se exponen en los puntos siguientes:

***Análisis de pruebas: Creación de formulario***

- Comparación con Medio - Flujo constante: 

**Flujo constante - medio - Pep 1**
![](https://i.imgur.com/osAs2R0.png)

**Flujo constante - medio - Pep 2**
![](https://i.imgur.com/c0In1VU.png)

Como se puede apreciar el comportamiento el número de usuarios concurrentes en el caso de la Pep 2 se ve más controlado, sin cambios repentinos en el flujo de usuarios concurrente, en donde se induce     que el sistema cuenta con más recursos y que no está tan dependiente de la liberación de éstos, por lo tanto le es fácil mantener un flujo constante.

***Análisis de pruebas: Validación de formulario***

El comportamiento en la validación de un permiso con un test de Aumento, es decir, que inicia con pocos usuarios y tiene una subida repentina muestra un comportamiento similar en los usuarios concurrentes que presenta en el sistema, aquellos que están pidiendo datos al mismo tiempo. 
![](https://i.imgur.com/i0LdaQ1.png)
*Usuarios concurrentes - Con aumento - Pep 1*
![](https://i.imgur.com/vl8BS2c.png)
*Usuarios concurrentes - Con aumento - Pep 2*
Pero al revisar el comportamiento de los códigos http por segundo respondidos por el sistema, existe un notorio cambio ya que el sistema en el caso de la Pep 2 demoró en comenzar a iniciar la respuesta a las solicitudes, no así el sistema simple de la Pep I que inició la respuesta a las solicitudes una vez encontró el cambio.
![](https://i.imgur.com/HOdAcOu.png)
*Códigos HTTP - Con aumento - Pep 1*
![](https://i.imgur.com/6tNgOj9.png)
*Códigos HTTP - Con aumento - Pep 2*

## Conclusión

Los objetivos del presente informes fueron desarrollados con éxito parcialmente, ya que se pudo generar la implementación de la tecnología de Kubernetes a nuestro sistema, en donde pudimos observar el comportamiento que le brinda, con esto nos refiramos a la facilidad de poder escalar el sistema para obtener una mayor disponibilidad de la información, pero por otro lado, ele sistema no mejoró sus métricas e inclusive en algún punto las empeoró debido al problema que se generó con la Base de datos al ocasionar un cuello de botella por las conexiones simultáneas y su dependencia con el tamaño de la Ram. 
Con respecto a la conclusión obtenida en la parte número 1 del laboratorio, que nos indicaba que el sistema sufría bajas debido a la gran utilización de la CPU que contenía, la cual se puede observar en la siguiente imagen

![](https://i.imgur.com/JHN1b9o.png)

Sin embargo, mediante la nueva arquitectura aplicada nos permite poder tener un uso de CPU que en ningún momento se ve sobrepasado como si sucedía en la implementación numero 1, sin embargo, esto nos permitió poder observar que no es el único problema que puede llegar a surgir, ya que en esta ocasión nos vimos limitado por parte de la base de datos que se esta utilizando, ya que contiene un limite acotado de consultas concurrente que puede atender, lo cual provocaba que el sistema no sufra fallas de caída por completo, pero si tener que entregar mensajes de errores de tiempo, que el principal motivo era tener un tiempo fuera de limite esperando la respuesta de la Base de Datos, ya que al tener un gran volumen de usuario de forma concurrente el sistema era capaz de atender a todos su solicitud, pero la base de datos tenia que ir particionando a los usuarios a atender, lo que provocaba que gran parte de ellos tuvieran que informar un error que consistía en no atender su solicitud en un determinado tiempo (Tiempo limite).

Además, el equipo cree que en el caso donde ha empeorado el rendimiento en algunos test se justifica con la distancia que tiene el backend de la base de datos, al estar en otro servidor distinto y no en el mismo donde está desplegado el sistema el tiempo de respuesta se ve empobrecido y también la cantidad de respuestas.

Finalmente, podemos afirmar como equipo de trabajo que esta herramienta permite entregar características valiosa a los sistema en un tiempo de desarrollo menor, sin embargo, los costos de implementación para poder contener un sistema que cumpla con los modelos de negocio del proyecto son bastante altos. Sin embargo, tiene la ventaja que se cobra por uso, por ende cuando mantiene un trafico bajo no debería tener un aumento considerable.

## Referencias

* [1] https://kubernetes.io/es/docs/concepts/overview/what-is-kubernetes/
* [2] https://blog.desdelinux.net/docker-hub-aprendiendo-tecnologia-docker/
* [3] https://blog.mauriciovillagran.uy/2018/Docker-RancherOS-Capitulo1/
* [4] https://rockcontent.com/es/blog/digital-ocean/
* [5] https://www.redhat.com/es/topics/containers/what-is-kubernetes#:~:text=Pod%3A%20un%20grupo%20de%20uno,implementados%20en%20un%20nodo%20%C3%BAnico.&text=Kubelet%3A%20este%20servicio%20se%20ejecuta,l%C3%ADnea%20de%20comandos%20de%20Kubernetes.
* [6] https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-node-deployments-with-rancher-2-1-kubernetes-and-docker-machine-on-ubuntu-18-04-es