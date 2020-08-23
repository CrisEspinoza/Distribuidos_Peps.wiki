# ¡Desarrollo de la Pep 1! 

## Marco Teórico 

* ***Spring Boot***: Es un framework Open Source que facilita la creación de aplicaciones de todo tipo en Java, Kotlin y Groovy. Principalmente, se conoce como una insfraestructura ligera que elimina la mayor parte del trabajo de configurar las aplicaciones, centra su éxito en las caracteristica de Configuación, Resolución de dependencias, Despliegues, Méticas y Extensible. [1] 
* ***React***: Es una librería Javascript focalizada en el desarrollo de interfaces de usuario. Así se define la propia librería y evidentemente, esa es su principal área de trabajo. Sin embargo, lo cierto es que en React encontramos un excelente aliado para hacer todo tipo de aplicaciones web, SPA (Single Page Application) o incluso aplicaciones para móviles. Para ello, alrededor de React existe un completo ecosistema de módulos, herramientas y componentes capaces de ayudar al desarrollador a cubrir objetivos avanzados con relativamente poco esfuerzo. [2]
* ***Docker***: Es crear contenedores ligeros y portables para las aplicaciones software que puedan ejecutarse en cualquier máquina con Docker instalado, independientemente del sistema operativo que la máquina tenga por debajo, facilitando así también los despliegues. [3]
* ***Apache***: Es un software de servidor web gratuito y de código abierto para plataformas Unix con el cual se ejecutan el 46% de los sitios web de todo el mundo. Es mantenido y desarrollado por la Apache Software Foundation. [4]
* ***Artillery***: Se trata de una herramienta implementada para realizar pruebas de estres al sistema en estudio, esta implementada en NodeJS que a través de la declaración de un fichero de configuración permite definir, entre otras cosas, el número de usuarios y peticiones que se van a simular y registrar los resultados de latencia y duración para el mínimo, el máximo, la mediana, el percentil 95 y el percentil 99. [5]

## Sistema

Es un sistema que simula a una institución federal de un pais en especifico, la cual esta encargada de dar y verificar permisos a los ciudadanos para realizar distinas actividades dentro de un contexto de pandemia, por ejemplo la actual pandemia que se vive en Chil, con nombre Covid-19. [6]

Dentro del sistema se posee una pagina principal en donde se pueden realizar dos acciones por parte de los usuarios, las cuales son

* Creación de un permiso: Esta acción representa la solicitud de un permiso mediante una serie de datos ingresados por parte del usuario (Rut, nombre y dirección de la persona y por último, se solicita el motivo de solicitud del permiso).
* Validación de un permiso: Esta acción representa la consulta por la validez de un permiso ya solicitado, haciendo alusión a verificar si esta dentro del marguen de tiempo otorgado para el permiso.

***

* Imagen de referencia del sistema de creación de permiso:

[[Imagen]]

***

* Imagen de referencia del sistema de validación de un permiso:

[[Imagen]]



## Arquitectura
![Arquitectura](https://i.imgur.com/szZHqPH.png)
La arquitectura propuesta e implementada, es algo simple. Consta de una máquina en la nube, configurada en GoogleCloud, dentro de la máquina existen 2 contenedores que comparten una red privada configurada en docker para la comunicación entre el módulo de backend y la base de datos. Además, el módulo de Frontend se despliega bajo un servicio de Apache 2. 
Los puertos de comunicación entre servicios se explican en la figura anterior.
La decisión de disponer el módulo de backend y la base de datos en contenedores Docker es tomada pensando en la posible necesidad de escalamiento del sistema, eventualmente podría ser más simple replicar y distribuir la carga del sistema.


## Análisis

#### Funcionalidad de creación de un permiso

##### Desde la mirada de un sistema distribuido



| Características | ¿ Que significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- | 
| Poner recursos a disposición     |      |      |
| Transparencia de la distribución  | | 
| Apertura | | 
| Escalabilidad Horizontal| |
| Escabilidad Vertical | | 




#### Test de esfuerzo
El sistema ha sido sometido a diferentes tests de esfuerzo pasando por diferentes escenarios posibles en un sistema real. En los puntos siguientes se explican y se detallan cada uno de ellos. 

#### Descripción de los test
Los test que se desarrollaron para probar el rendimiento del sistema estan relacionados con el número de usuarios concurrentes, las respuestas por segundo, el tiempo de respuesta y otras mediciones desarrolladas con scripts .yml con notaciones específicas para ser procesados y ejecutados en el software Artillery.
Existen **4 test** que simulan la conexión de un grupo de usuarios de diferentes formas, las configuraciones de los script varían en puntos 

- **Flujo Constante:** El test de flujo constante simula la llegada de un número de usuarios que no cambia con el tiempo. Es decir, en un intervalo de tiempo determinado se estarán realizando el mismo número de consultas.


- **Flujo con aumento**: El test de flujo con aumento inicia como una carga constante de usuarios pero en cierto instante  ***t*** sufre un aumento repentino y constante en el número de consultas por intervalo de tiempo. Similar al comportamiento de una función escalón *(véase en la figura 2)*
![Función escalón](https://upload.wikimedia.org/wikipedia/commons/c/c9/Heaviside.png =250x)
*Figura 2: Función escalón*
- **Flujo con disminución**: El caso del flujo con disminución, mantiene un comportamiento similar al anterior (Con aumento) pero con la diferencia de que en vez de sufrir una crecida abrupta de solicitudes, sufre una disminución súbita de consultas por segundo. 
- **Flujo creciente**: En el test de flujo creciente, el sistema recibe un número de consultas que están distribuidas en un intervalo de tiempo en específico, los usuarios van consultando al sistema poco a poco hasta llegar a un máximo de usuarios. El comportamiento de la llegada de usuarios al sistema, corresponde a una recta creciente, en donde cada 10 segundos el número de consultas crece con respecto al número anterior. 

#### Casos de prueba

Los test anteriores son puestos a prueba en **3** ambientes distintos, que se diferencian en el nivel de carga a la que someten al sistema en cada uno de los test descritos en el apartado anterior. Los casos de prueba se describen en los siguientes puntos:

- ***Bajo***: 
- ***Medio***: 
- ***Alto***: 

#### Funcionalidad de validación de un permiso

##### Desde la mirada de un sistema distribuido



| Características | ¿ Que significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- | 
| Poner recursos a disposición     |      |      |
| Transparencia de la distribución  | | 
| Apertura | | 
| Escalabilidad Horizontal| |
| Escabilidad Vertical | | 




#### Test de esfuerzo
El sistema ha sido sometido a diferentes tests de esfuerzo pasando por diferentes escenarios posibles en un sistema real. En los puntos siguientes se explican y se detallan cada uno de ellos. 

#### Descripción de los test
Los test que se desarrollaron para probar el rendimiento del sistema estan relacionados con el número de usuarios concurrentes, las respuestas por segundo, el tiempo de respuesta y otras mediciones desarrolladas con scripts .yml con notaciones específicas para ser procesados y ejecutados en el software Artillery.
Existen **4 test** que simulan la conexión de un grupo de usuarios de diferentes formas, las configuraciones de los script varían en puntos 

- **Flujo Constante:** El test de flujo constante simula la llegada de un número de usuarios que no cambia con el tiempo. Es decir, en un intervalo de tiempo determinado se estarán realizando el mismo número de consultas.


- **Flujo con aumento**: El test de flujo con aumento inicia como una carga constante de usuarios pero en cierto instante  ***t*** sufre un aumento repentino y constante en el número de consultas por intervalo de tiempo. Similar al comportamiento de una función escalón *(véase en la figura 2)*
![Función escalón](https://upload.wikimedia.org/wikipedia/commons/c/c9/Heaviside.png =250x)
*Figura 2: Función escalón*
- **Flujo con disminución**: El caso del flujo con disminución, mantiene un comportamiento similar al anterior (Con aumento) pero con la diferencia de que en vez de sufrir una crecida abrupta de solicitudes, sufre una disminución súbita de consultas por segundo. 
- **Flujo creciente**: En el test de flujo creciente, el sistema recibe un número de consultas que están distribuidas en un intervalo de tiempo en específico, los usuarios van consultando al sistema poco a poco hasta llegar a un máximo de usuarios. El comportamiento de la llegada de usuarios al sistema, corresponde a una recta creciente, en donde cada 10 segundos el número de consultas crece con respecto al número anterior. 

#### Casos de prueba

Los test anteriores son puestos a prueba en **3** ambientes distintos, que se diferencian en el nivel de carga a la que someten al sistema en cada uno de los test descritos en el apartado anterior. Los casos de prueba se describen en los siguientes puntos:

- ***Bajo***: 
- ***Medio***: 
- ***Alto***: 

## Conclusión



## Referencias

* [1] https://developer.ibm.com/es/tutorials/j-spring-boot-basics-perry/#:~:text=Spring%20Boot%20es%20una%20infraestructura,las%20aplicaciones%20basadas%20en%20Spring.&text=Observe%20que%2C%20para%20mis%20aplicaciones,1.5.2%20de%20Spring%20Boot.
* [2] https://desarrolloweb.com/articulos/que-es-react-motivos-uso.html
* [3] https://www.javiergarzas.com/2015/07/que-es-docker-sencillo.html
* [4] https://www.hostinger.es/tutoriales/que-es-apache/
* [5] https://www.adictosaltrabajo.com/2018/02/22/tests-de-rendimiento-con-artillery/
* [6] https://www.gob.cl/coronavirus/?gclid=EAIaIQobChMI2-WGst-x6wIVFA-RCh26oAJLEAAYASAAEgKYx_D_BwE