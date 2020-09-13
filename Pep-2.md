## ¡Desarrollo de la Pep 2! 

## Marco Teórico

Se realizara una pequeña descripción de las nuevas tecnologías que fueron utilizadas dentro de este desarrollo de la Pep.

* ***Kubernetes***: Es una plataforma portable y extensible de código abierto para administrar cargas de trabajo y servicios. Kubernetes facilita la automatización y la configuración declarativa. Tiene un ecosistema grande y en rápido crecimiento. El soporte, las herramientas y los servicios para Kubernetes están ampliamente disponibles. [1] Principalmente, realizaremos una refinición de los conceptos basicos que debemos manejar dentro de kubernetes para tener un entendimiento del procedimiento que se realizara:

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
![despliege_solucion](https://ibb.co/5BFt3pY)

## Análisis

### Desde la mirada de un sistema distribuido

| Características | ¿ Qué significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- |
| Disponibilidad de los recursos  |   Facilitar a los usuarios y aplicaciones acceder recursos remotos de manera eficiente, es decir dispone de una disponibilidad de la información garantizada lo cual nos indica que la continuidad del negocio esta resguardada en un 99,99% o bien el porcentaje que proveedor provea | 2
| Transparencia de la distribución  | Describe el hecho de esconder procesos y recursos que estén físicamente distribuidos en múltiples computadores. Además, usuarios y aplicaciones solo visualizan un único sistema. Finalmente, para lograr que un sistema distribuido sea transparente este debe contar y cumplir con las siguientes características: Concurrencia, Ubicación, Persistencia , Migración, Acceso, Falla, Re-localización y Réplicas. | 2
| Apertura | Describe al sistema que ofrece servicios bajo reglas estándar (sintaxis, semántica). Se caracterizan por utilizar Interface Definition Language (IDL), el cual es un lenguaje de especificación de componentes de un sistema, ejemplos de estos son: Advanced Programming Interface (API) o llamadas a procedimientos remotos (RPC) | 2
| Escalabilidad Horizontal y Vertical | Es la propiedad deseable de un sistema que indica su habilidad para reaccionar y adaptarse sin perder calidad, o bien manejar el crecimiento continuo de trabajo de manera fluida, o bien para estar preparado para hacerse más grande sin perder calidad en los servicios ofrecidos. Debemos tener en cuenta que esto se puede realizar de manera Horizontal en donde se aumenta la cantidad de recursos del sistema y en la escalabilidad vertical se tiene que se aumenta la capacidad de los recursos que se tiene actualmente | 2

### Rendimiento

#### Descripción de los test

#### Aplicación de los casos de prueba

## Resultados

## Conclusión

## Referencias

* [1] https://kubernetes.io/es/docs/concepts/overview/what-is-kubernetes/
* [2] https://blog.desdelinux.net/docker-hub-aprendiendo-tecnologia-docker/
* [3] https://blog.mauriciovillagran.uy/2018/Docker-RancherOS-Capitulo1/
* [4] https://rockcontent.com/es/blog/digital-ocean/
* [5] https://www.redhat.com/es/topics/containers/what-is-kubernetes#:~:text=Pod%3A%20un%20grupo%20de%20uno,implementados%20en%20un%20nodo%20%C3%BAnico.&text=Kubelet%3A%20este%20servicio%20se%20ejecuta,l%C3%ADnea%20de%20comandos%20de%20Kubernetes.
