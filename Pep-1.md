# ¡Desarrollo de la Pep 1! 

## Marco Teórico 

* ***Spring Boot***: Es un framework Open Source que facilita la creación de aplicaciones de todo tipo en Java, Kotlin y Groovy. Principalmente, se conoce como una insfraestructura ligera que elimina la mayor parte del trabajo de configurar las aplicaciones, centra su éxito en las caracteristica de Configuación, Resolución de dependencias, Despliegues, Méticas y Extensible. [1] 
* ***React***: Es una librería Javascript focalizada en el desarrollo de interfaces de usuario. Así se define la propia librería y evidentemente, esa es su principal área de trabajo. Sin embargo, lo cierto es que en React encontramos un excelente aliado para hacer todo tipo de aplicaciones web, SPA (Single Page Application) o incluso aplicaciones para móviles. Para ello, alrededor de React existe un completo ecosistema de módulos, herramientas y componentes capaces de ayudar al desarrollador a cubrir objetivos avanzados con relativamente poco esfuerzo. [2]
* ***Docker***: Es crear contenedores ligeros y portables para las aplicaciones software que puedan ejecutarse en cualquier máquina con Docker instalado, independientemente del sistema operativo que la máquina tenga por debajo, facilitando así también los despliegues. [3] 
* ***Apache***: Es un software de servidor web gratuito y de código abierto para plataformas Unix con el cual se ejecutan el 46% de los sitios web de todo el mundo. Es mantenido y desarrollado por la Apache Software Foundation. [4]
* ***Artillery***: Se trata de una herramienta implementada para realizar pruebas de estres al sistema en estudio, esta implementada en NodeJS que a través de la declaración de un fichero de configuración permite definir, entre otras cosas, el número de usuarios y peticiones que se van a simular y registrar los resultados de latencia y duración para el mínimo, el máximo, la mediana, el percentil 95 y el percentil 99. [5] Finalmente, se puede encontrar mas información al respecto a la tecnologia en su sitio web oficial: https://artillery.io/docs/.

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

### Desde la mirada de un sistema distribuido

| Características | ¿ Que significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- | 
| Disponibilidad de los recursos     |   Facilitar a los usuarios y aplicaciones acceder recursos   remotos de manera eficiente | a
| Transparencia de la distribución  | Describe el hecho de esconder procesos y recursos que estan fisicamente distribuidos en multiples computadores. Además, usuarios y aplicaciones solo visualizan un unico sistema.  | 
| Apertura | | 
| Escalabilidad Horizontal| |
| Escabilidad Vertical | | 


### Rendimiento
El sistema ha sido sometido a diferentes tests de esfuerzo pasando por diferentes escenarios posibles en un sistema real. En los puntos siguientes se explican y se detallan cada uno de ellos. 

#### Descripción de los test
Los test que se desarrollaron para probar el rendimiento del sistema estan relacionados con el número de usuarios concurrentes, las respuestas por segundo, el tiempo de respuesta y otras mediciones desarrolladas con scripts .yml con notaciones específicas para ser procesados y ejecutados en el software Artillery.
Cada test se compone de dos partes, la configuración o **config** en el script que detallan los ajustes del objetivo a probar y los **escenarios** que sería la descripción de lo que consultará cada usuario generado.

![Ejemplo de script de artillery](https://i.imgur.com/NPWNvrY.png)

*Figura 1: Ejemplo script artillery*

Por ejemplo en la figura 3, que se quiere probar la url 'example.com' generando una solicitud get y luego post.

Entonces, existen **4 test** que simulan la conexión de un grupo de usuarios de diferentes formas, que se diferencian en la sección  **config**, en los siguientes puntos se explican detallan cada uno de ellos:

- **Flujo Constante:** El test de flujo constante simula la llegada de un número de usuarios que no cambia con el tiempo. Es decir, en un intervalo de tiempo determinado se estarán realizando el mismo número de consultas.
La configuración en el script se describe como lo muestra la figura 2:

![Flujo constante](https://i.imgur.com/cetuuZC.png)

*Figura 2: Configuración del flujo constante*

En **'phases'** se describe el número de usuarios que consultarán al sistema un intervalo de tiempo determinado. En el caso que describe la figura 2, se tiene un número de usuarios **'usr_count'** en 60 segundos. Se determina una variable para dicho caso porque como se verá en el apartado siguiente, el número de usuarios cambia según el ambiente de carga que se quiere probar.

- **Flujo con aumento**: El test de flujo con aumento inicia como una carga constante de usuarios pero en cierto instante  ***t*** sufre un aumento repentino y constante en el número de consultas por intervalo de tiempo. Similar al comportamiento de una función escalón *(véase en la figura 2)*

![Función escalón](https://upload.wikimedia.org/wikipedia/commons/c/c9/Heaviside.png =250x)

*Figura 3: Función escalón*

![Flujo aumento](https://i.imgur.com/SRdcX2W.png)

*Figura 4: Configuración del flujo con aumento directo*

En la figura 4 se puedeobservar que el script generado es similar al de una configuración constante, pero tiene dos fases, donde los primeros 30 segundos se tienen **'usr_count_init'** usuarios pero luego, durante 30 segundos más sufre una subida repentina de usuarios a **'usr_count_up'** número de usuarios. 
- **Flujo con disminución**: El caso del flujo con disminución, mantiene un comportamiento similar al anterior (Con aumento) pero con la diferencia de que en vez de sufrir una crecida abrupta de solicitudes, sufre una disminución súbita de consultas por segundo para luego subir progresivamente hasta cierto número de usuarios. 

![Flujo disminuye](https://i.imgur.com/yLmjhkm.png)

*Figura 5: Configuración del flujo con disminución directa*

La configuración del script presentado en la figura 5 se tienen inicialmente **'usr_count_init'** número de usuarios durante 30 segundos, pasados los 30 segundos el número de usuarios cae a **cero** para luego, en los 30 segundos siguientes subir progresivamente hasta **'usr_count_target'**. 
- **Flujo creciente**: En el test de flujo creciente, el sistema recibe un número de consultas que están distribuidas en un intervalo de tiempo en específico, los usuarios van consultando al sistema poco a poco hasta llegar a un máximo de usuarios. En donde cada 10 segundos el número de consultas crece con respecto al número anterior. 

![Flujo gradual](https://i.imgur.com/VwCBdzk.png)

*Figura 6: Configuración del flujo con aumento gradual*

En el script de la figura 6 la prueba consta de 60 segundos, en donde el sistema aumenta progresivamente hasta llegar a **'usr_count_target'** usuarios consultando.
#### Ambientes de prueba

Los test descritos anteriormente son puestos a prueba en **4** ambientes distintos, que se diferencian en el nivel de carga a la que someten al sistema en cada uno de los test descritos en el apartado anterior. Los ambientes de prueba se describen en los siguientes puntos:

- **Bajo**: La configuración de pruebas en baja considera un ingreso pequeño de usuarios concurrentes en cada prueba, las configuraciones considerando las variables enunciadas en los apartados anteriormente se describen en los siguientes puntos
    - Flujo constante: 
        - usr_count: 100
    - Flujo con aumento:
        - usr_count_init: 25
        - usr_count_up: 50
    - Flujo con disminución:
        - usr_count_init: 50
        - usr_count_target: 25
    - Flujo con aumento: 
        - usr_count_target: 10
- **Medio**: El flujo con carga media considera una densidad al doble del flujo bajo.
    - Flujo constante: 
        - usr_count: 300
    - Flujo con aumento:
        - usr_count_init:75
        - usr_count_up:150
    - Flujo con disminución:
        - usr_count_init:150
        - usr_count_target:75
    - Flujo con aumento: 
        - usr_count_target: 30
- **Alto**: El flujo con carga Alta considera un flujo al quíntuple de la carga baja.
    - Flujo constante: 
        - usr_count: 500
    - Flujo con aumento:
        - usr_count_init: 125
        - usr_count_up: 250
    - Flujo con disminución:
        - usr_count_init: 250
        - usr_count_target: 125
    - Flujo con aumento: 
        - usr_count_target: 50
        
- **Extrema**: El flujo con carga Alta considera una condición extrema, considerando un flujo 10 veces más grande que la carga baja.
    - Flujo constante: 
        - usr_count: 1000
    - Flujo con aumento:
        - usr_count_init: 250
        - usr_count_up: 500
    - Flujo con disminución:
        - usr_count_init: 500
        - usr_count_target: 250
    - Flujo con aumento: 
        - usr_count_target: 100

### Aplicación de los casos de prueba
En la sección que aquí se detalla se presenta la aplicación de los tests definidos en las secciones anteriores en todos los ambientes definidos. En la 
#### Solicitud de permiso
Para el caso de la solicitud del permiso se configura el test para que el escenario lanzado corresponda a la solicitud de un usuario de un permiso en particular como se muestra en la figura 7.
El escenario establece que cada usuario creado por el script genere una solicitud post con rut, nombre, address y reason definidos anteriormente en un archivo csv, para obtener un permiso válido de circulación.

![Solicitud de permiso](https://i.imgur.com/0gFqfWh.png)

*Figura 7: Escenario de solicitud de permiso*

#### Verificación de un permiso
El sistema consta además de una sección de verificación de un permiso, para tal caso el escenario se configura de una forma diferente, puesto que la solicitud que en este caso se genera es un get como se puede apreciar en la figura 8.


*Figura 8: Escenario de verificación de permiso*

## Resultados
### Solicitud de permiso

#### Flujo Bajo (x1)

| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |

#### Flujo Medio (x3)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |

#### Flujo Alto (x5)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |

#### Flujo Extremo (x10)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |



### Verificación de un permiso
#### Flujo Bajo (x1)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |

#### Flujo Medio (x3)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |

#### Flujo Alto (x5)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |

#### Flujo Extremo (x10)
| Test    | Escenarios lanzados | Escenarios completados | Solicitudes completadas | Tiempo medio de respuesta (ms) | 200 | 400 | Errores |
| --- | ------------------- | ---------------------- | ----------------------- | ------------------------- | --- | --- | ------- | 
| Constante |                     |                        |                         |                           |     |     |         |
|Aumento|                     |                        |                         |                           |     |     |         |
|Decrecimiento|                     |                        |                         |                           |     |     |         |
|Aumento gradual|                     |                        |                         |                           |     |     |         |



## Conclusión



## Referencias

* [1] https://developer.ibm.com/es/tutorials/j-spring-boot-basics-perry/#:~:text=Spring%20Boot%20es%20una%20infraestructura,las%20aplicaciones%20basadas%20en%20Spring.&text=Observe%20que%2C%20para%20mis%20aplicaciones,1.5.2%20de%20Spring%20Boot.
* [2] https://desarrolloweb.com/articulos/que-es-react-motivos-uso.html
* [3] https://www.javiergarzas.com/2015/07/que-es-docker-sencillo.html
* [4] https://www.hostinger.es/tutoriales/que-es-apache/
* [5] https://www.adictosaltrabajo.com/2018/02/22/tests-de-rendimiento-con-artillery/
* [6] https://www.gob.cl/coronavirus/?gclid=EAIaIQobChMI2-WGst-x6wIVFA-RCh26oAJLEAAYASAAEgKYx_D_BwE