# ¡Desarrollo de la Pep 1! 

## Marco Teórico 

* ***Spring Boot***: Es un framework Open Source que facilita la creación de aplicaciones de todo tipo en Java, Kotlin y Groovy. Principalmente, se conoce como una insfraestructura ligera que elimina la mayor parte del trabajo de configurar las aplicaciones, centra su éxito en las caracteristica de Configuación, Resolución de dependencias, Despliegues, Méticas y Extensible. [1] 
* ***React***: Es una librería Javascript focalizada en el desarrollo de interfaces de usuario. Así se define la propia librería y evidentemente, esa es su principal área de trabajo. Sin embargo, lo cierto es que en React encontramos un excelente aliado para hacer todo tipo de aplicaciones web, SPA (Single Page Application) o incluso aplicaciones para móviles. Para ello, alrededor de React existe un completo ecosistema de módulos, herramientas y componentes capaces de ayudar al desarrollador a cubrir objetivos avanzados con relativamente poco esfuerzo. [2]
* ***Docker***: Es crear contenedores ligeros y portables para las aplicaciones software que puedan ejecutarse en cualquier máquina con Docker instalado, independientemente del sistema operativo que la máquina tenga por debajo, facilitando así también los despliegues. [3] 
* ***Apache***: Es un software de servidor web gratuito y de código abierto para plataformas Unix con el cual se ejecutan el 46% de los sitios web de todo el mundo. Es mantenido y desarrollado por la Apache Software Foundation. [4]
* ***Artillery***: Se trata de una herramienta implementada para realizar pruebas de estres al sistema en estudio, esta implementada en NodeJS que a través de la declaración de un fichero de configuración permite definir, entre otras cosas, el número de usuarios y peticiones que se van a simular y registrar los resultados de latencia y duración para el mínimo, el máximo, la mediana, el percentil 95 y el percentil 99. [5] Finalmente, se puede encontrar mas información al respecto a la tecnologia en su sitio web oficial: https://artillery.io/docs/.

## Sistema

Es un sistema que simula a una institución federal de un pais en especifico, la cual esta encargada de dar y verificar permisos a los ciudadanos para realizar distinas actividades dentro de un contexto de pandemia, por ejemplo la actual pandemia que se vive en Chile, con nombre Covid-19. [6]

Dentro del sistema se posee una pagina principal en donde se pueden realizar dos acciones por parte de los usuarios, las cuales son

* Creación de un permiso: Esta acción representa la solicitud de un permiso mediante una serie de datos ingresados por parte del usuario (Rut, nombre y dirección de la persona y por último, se solicita el motivo de solicitud del permiso).
* Validación de un permiso: Esta acción representa la consulta por la validez de un permiso ya solicitado, haciendo alusión a verificar si esta dentro del marguen de tiempo otorgado para el permiso.

* El sistema se puede visualizar en la siguiente url: http://pepdistribuidoscm.tk/ , de todos modos, a continuación se dejan las vistas principales del mismo.

***

* Imagen de referencia del sistema de creación de permiso:

![Solicitud de permiso](https://i.imgur.com/qNp0iyE.png)


***

* Imagen de referencia del sistema de validación de un permiso:

![Verificacion de permiso](https://i.imgur.com/lN9Qqbw.png)

### Ejecución de pruebas
Para ejecutar las pruebas en el sistema, se debe ejecutar en la raíz del repositorio la siguiente instrucción en la terminal:
> sh ./runTest.sh
> 
De esta forma, la terminal muestra por pantalla el siguiente menú: 

![](https://i.imgur.com/AkCrK62.png)

Donde se debe seleccionar el caso de prueba a los cuales se quieren aplicar los test, se elige una opción y el sistema muestra otro menú:

![](https://i.imgur.com/8224ECX.png)

En este caso se debe elegir el nivel de carga que se quiere aplicar al sistema teniendo como opciones Baja, Media, Alta o Extrema.

Una vez seleccionadas las opciones, el sistema iniciará los test, una vez terminado uno de los 4 test despliegará automáticamente un dashboard en el navegador por defecto con los resultados obtenidos.

![](https://i.imgur.com/YAJMyvt.png =500x)

Además, la terminal se quedará a la espera de la reanudación de los test solicitando al usuario presionar Enter para continuar.

![](https://i.imgur.com/SWviNFv.png)

Una vez terminados los cuatro test, el sistema volverá al menú inicial luego de presionar enter.

## Arquitectura
![Arquitectura](https://i.imgur.com/szZHqPH.png)

La arquitectura propuesta e implementada, es algo simple. Consta de una máquina en la nube, configurada en GoogleCloud la cual sus caracteristicas recaen en un sistema operativo Ubuntu 18, cuenta con 1 vCPU y 3,75GB de memoria, por ultimo se da a conocer la ubicación de este la cual es en Zona us-central1-a, dentro de la máquina existen 2 contenedores que comparten una red privada configurada en docker para la comunicación entre el módulo de backend y la base de datos. Además, el módulo de Frontend se despliega bajo un servicio de Apache 2. 
Los puertos de comunicación entre servicios se explican en la figura anterior.
La decisión de disponer el módulo de backend y la base de datos en contenedores Docker es tomada pensando en la posible necesidad de escalamiento del sistema, eventualmente podría ser más simple replicar y distribuir la carga del sistema.


## Análisis

### Desde la mirada de un sistema distribuido

| Características | ¿ Que significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- | 
| Disponibilidad de los recursos     |   Facilitar a los usuarios y aplicaciones acceder recursos remotos de manera eficiente, es decir dispone de una disponibilidad de la información garantizada lo cual nos indica que la continuidad del negocio esta resguardada en un 99,99% o bien el porcentaje que proveedor provea | El sistema tiene una disponibilidad parcial en la web, si bien, el usuario puede acceder de cualquier parte eso no quiere decir que los recursos estén completamente disponibles, está en completa dependencia del distribuidor de servicios cloud, en este caso Google Cloud y de la zona en la que está corriendo el sistema, si este llega a fallar no se tiene ninguna estrategia de resguardo o replicación para que el sistema siga funcionando. Por ahora el sistema funciona en una sola máquina en la nube por lo tanto no se asegura la disponibilidad de los datos y recursos del sistema.
| Transparencia de la distribución  | Describe el hecho de esconder procesos y recursos que estan fisicamente distribuidos en multiples computadores. Además, usuarios y aplicaciones solo visualizan un unico sistema. Finalmente, para lograr que un sistema distribuido sea transparente este debe contar y cumplir con las siguientes caracteristicas: Concurrencia, Ubicación, Persistencia , Migración, Acceso, Falla, Re-localización y Replicas. | Se puede dar a entender que actualmente el sistema que fue desarrollado no esta cumpliendo con la transparencia de la solución, debido que el sistema completo esta alojado y corriendo en una sola maquina virtual (Gcloud) y no en diversas cada uno de sus componentes. Además, al tener la utilización de la tecnologia de Docker para el despliegue del backend y la respectiva base de datos que se esta utilizando estan siendo desplegadas en conjunto como se dijo anteriormente, por ende, se puede deducir y afirmar que no se contiene una distribución de trabajo al momento de realizar las distintas actividades que compromete al sistema (Crear formularios o bien validar si un formulario esta valido en un momento en especifico). 
| Apertura | Describe al sistema que ofrece servicios bajo reglas estándar (sintaxis, semántica). Se caracterizan por utilizar Interface Definition Language (IDL), el cual es un lenguaje de especificación de componenetes de un sistema, ejemplos de estos son: Advanced Programming Interface (API) o llamadas a procedimientos remotos (RPC) | El sistema que se desarrollo cumple con la apertura, debido que se basa en la comunicaión mediante una API REST. Si se describen las comunicaiones que existen, se puede destacar que las respuestas de las solicitudes se hacen mediante el formato Json para los distintos metodos, ya sea para el metodo de creación de un formulario o bien el metodo que permite validar un formulario, lo cual nos brinda una facil migración a otro sistema, debido que las entradas y salidas que contiene los distintos metodos no cambiaran y se mantiene constante en el tiempo.
| Escalabilidad Horizontal y Vertical | Es la propiedad deseable de un sistema que indica su habilidad para reaccionar y adaptarse sin perder calidad, o bien manejar el crecimiento continuo de trabajo de manera fluida, o bien para estar preparado para hacerse más grande sin perder calidad en los servicios ofrecidos. Debemos tener en cuenta que esto se puede realizar de manera Horizontal en donde se aumenta la cantidad de recursos del sistema y en la escalabilidad vertical se tiene que se aumenta la capacidad de los rescursos que se tiene actualmente | La arquitectura actual del sistema realizado no es escalable debido que cada uno de los componentes que conforman al sistema no contienen replicas asociadas, lo cual conlleva a que el sistema no pueda responder una cantidad de solicitudes de forma simultanea. Actualmente, estamos expuesto a que se produzcan cuellos de botella dentro del sistema, por distinta maniobras una de estas es que se realicen una cantidad de solicitudes simultaneo y no de a basto el sistema, ya que no se tiene un mecanismo de sistema de cache que evita consultar reiteradamente los datos a la base de datos y asi poder aumentar el tiempo de respuesta en ciertas consultas que se realicen, por otro lado, no se cuenta con una base de datos que este implementada de forma particionada para que se pueda brindar a distintas instancias de estas las distintas consultas que se le realizan al sistema. Finalmente, como equipo de trabajo este particularmente es un tema que nos interesa bastante, por lo cual se busca implementar algun metodo que nos permita poder mejorar el tiempo de respuesta de esto en particular, ya bien utilizando la tecnologia de Kubernetes o algún otro metodo que nos provea poder asegurar dicha caracteristica (Cache o partionamiento de la base de datos).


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

![Figura 8](https://i.imgur.com/osAkBFT.png)
*Figura 8: Escenario de verificación de permiso*

## Resultados
### Solicitud de permiso
En las siguientes tablas y gráficos se exponen los resultados de aplicar las pruebas descritas con anterioridad en la sección de solicitud de permiso bajo distintos ambientes. Por cosas prácticas y no sobrecargar de gráficas los resultados, se agregan las más representativas de los flujos medio y extremo para ver el contraste de un flujo normal y uno exigido.

#### Flujo Bajo (x1)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 500| 500| 500|383.5|406.1|500|0|NO|
| Aumento|2250|2250|2250|384.6|890.2|2250|0|NO|
| Decrecimiento   |1879|158|928|111727.9|112054.3|168|760|ESOCKETTIMEDOUT: 1721|
| Aumento gradual |293|76|152|119573.6|120077.8|152|0|ESOCKETTIMEDOUT: 217|
#### Flujo Medio (x3)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 1500| 1500| 1500|75205|76714.1|943|557|NO|
| Aumento|6750|6750|6750|3178.9|5951.9|6750|0|NO|
| Decrecimiento   |5654|5551|5551|44319|75381|5551|0|ECONNRESET: 92 - ETIMEDOUT: 1 - ESOCKETTIMEDOUT: 10|
| Aumento gradual |473|473|473|378.9|613.6|473|0|NO|

- Gráficas flujo constante: 

![](https://i.imgur.com/n2p364i.png)
![](https://i.imgur.com/4RZX7Jg.png)

- Gráficas flujo con aumento: 

![](https://i.imgur.com/rm9bZX2.png)
![](https://i.imgur.com/LCxehNC.png)

- Gráficas flujo con disminución: 

![](https://i.imgur.com/kPjer8K.png)

- Gráficas flujo creciente gradual: 

![](https://i.imgur.com/J1PWkeV.png)
![](https://i.imgur.com/Iwirboi.png)



#### Flujo Alto (x5)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 2500| 2500| 2500|360.8|770.9|2500|0|NO|
| Aumento|11250|10635|10636|64191.5|85350.2|10636|ECONNRESET: 246 - ESOCKETTIMEDOUT: 98 - ETIMEDOUT: 271|
| Decrecimiento   |9425|406|1212|119567.3|119843|520|692|ECONNRESET: 216 - ESOCKETTIMEDOUT: 8439 - ETIMEDOUT: 366|
| Aumento gradual |1522|0|0|NA|NA|NA|NA|NA|
#### Flujo Extremo (x10)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 5000| 5000| 5000|492.7|1013.3|5000|0|NO|
| Aumento|22500|13542|13554|92562.9|116284.7|13554|0|ECONNRESET: 1718 - ESOCKETTIMEDOUT: 2287 - ETIMEDOUT: 4953|
| Decrecimiento   |19071|260|1083|119234.6|121613.2|413|670|ECONNRESET: 2510 - ESOCKETTIMEDOUT: 11538 - ETIMEDOUT: 4766|
| Aumento gradual |1505|40|810|109178.2|109571.6|50|760|ESOCKETTIMEDOUT: 1465|

- Gráficas flujo constante: 

![](https://i.imgur.com/SkFU8oy.png)
![](https://i.imgur.com/rqAFJ6m.png)


- Gráficas flujo con aumento: 

![](https://i.imgur.com/z76tAQ3.png)
![](https://i.imgur.com/6QcKEwE.png)

- Gráficas flujo con disminución: 
![](https://i.imgur.com/ok13ONy.png)
![](https://i.imgur.com/6tVrU9I.png)


- Gráficas flujo creciente gradual: 
![](https://i.imgur.com/vOTdj0n.png)
![](https://i.imgur.com/yyekmlB.png)



- El sistema en varias oportunidades colapsó completamente, llegando al 100% de su capacidad de procesamiento de CPU según las métricas de Google Cloud. 
- Los resultados muestran que existe gran cantidad de solicitudes que terminan en estado de error por error interno del servidor. 
- Aún cuando en el caso del test gradual los escenarios lanzados son pocos, el rendimiento obtenido no es el esperado ya que muchas de las solicitudes quedan en estado de error.

### Verificación de un permiso
En las tablas y gráficos siguientes se exponen los resultados obtenidos tras realizar las pruebas detalladas a la sección de la verificación de un permiso. Para no sobrecargar de información la sección, se agregarán gráficas en los Flujos Medios y Altos para hacer un contraste del funcionamiento en condiciones normales y ya más sobrecargantes.

#### Flujo Bajo (x1)

| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 500| 500| 500|361.9|368|500|0|NO|
| Aumento|2250|2250|2250|374.7|898.5|2250|0|NO|
| Decrecimiento   |1899|1899|1899|3617|436.5|1899|0|NO|
| Aumento gradual |310|310|310|376.5|665.8|310|0|NO|

#### Flujo Medio (x3)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 1500| 1500| 1500|359.7|82.4|1500|0|NO|
| Aumento|6750|6750|6750|2478.3|5045.2|6750|0|NO|
| Decrecimiento   |5612|5488|5488|48561.8|75060|5488|0|ECONNRESET:111 - ETIMEDOUT:4 - ESOCKETTIMEDOUT:9|
| Aumento gradual |467|467|467|382|930.3|467|0|NO|

- Gráficas flujo constante: 

![](https://i.imgur.com/TIz7GrH.png)
![](https://i.imgur.com/MXxsBle.png)

- Gráficas flujo con aumento: 

![](https://i.imgur.com/yBcvvVY.png)
![](https://i.imgur.com/EqpFuj2.png)

- Gráficas flujo con disminución: 

![](https://i.imgur.com/ZP1tGBN.png)

- Gráficas flujo creciente gradual: 
 
![](https://i.imgur.com/MxJvrwb.png)
![](https://i.imgur.com/vRorbKv.png)




#### Flujo Alto (x5)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 2500| 2500| 2500|355.8|371.6|2500|0|NO|
| Aumento|11250|10939|10949|56650.6|89655.5|10668|0| ECONNRESET: 70 - ESOCKETTIMEDOUT: 240 - ETIMEDOUT: 1|
| Decrecimiento   |9371|9090|9091|82131.5|94757.1|9091|0|ECONNRESET: 177 - ESOCKETTIMEDOUT: 50 - ETIMEDOUT: 54|
| Aumento gradual |1515|1515|1515|363.7|402.3|1515|0|NO|

#### Flujo Extremo (x10)
| Test            | Escenarios lanzados | Escenarios completados | Solicitudes completadas | p99    | p95 | 200 | 400 | Errores |
| --------------- | ------------------- | ---------------------- | ----------------------- | --- | --- | --- | --- | ------- |
| Constante| 5000| 5000| 5000|438.9|903.5|5000|0|NO|
| Aumento|11219|10681|10681|70773.4|93041|10681|0|ECONNRESET: 269 - ESOCKETTIMEDOUT: 71 - ETIMEDOUT: 198|
| Decrecimiento   |19049|10803|10869|92652.8|119950|10869|0|ECONNRESET: 1197 - ETIMEDOUT: 3332 - ESOCKETTIMEDOUT: 3717|
| Aumento gradual |1522|1522|1522| 1368.1| 1522.4|1522|0|NO|

- Gráficas flujo constante: 
![](https://i.imgur.com/XkmFJWA.png)
![](https://i.imgur.com/838OnvO.png)


- Gráficas flujo con aumento: 
![](https://i.imgur.com/MjF5GEo.png)
![](https://i.imgur.com/wOVRFga.png)


- Gráficas flujo con disminución: 
![](https://i.imgur.com/yTVB66h.png)
![](https://i.imgur.com/nDCy3Q8.png)


- Gráficas flujo creciente gradual: 
![](https://i.imgur.com/omB8SqG.png)
![](https://i.imgur.com/7YVXrSt.png)


- Los resultados muestran un claro aumento en el tiempo de respuesta del sistema, desde milisegundos en el ambiente de prueba más ligero, hasta segundos inclusive de retardo en el ambiente más exigente.

- Existe un comportamiento que se repite entre  cada ambiente de prueba ya que hay una diferencia entre los test de Aumento y Decrecimiento en sus tiempos de respuesta, siendo el tiempo de Decrecimiento mayor que el de Aumento, se puede inferir que el sistema al ser estresado al principio y llevado a su límite demora un tiempo en liberar recursos para poder responder a las solicitudes pendietes generando un retraso en la respuesta. 

- Con respecto a los errores que nos surguieron durante la base de realización de las pruebas tenemos los siguientes:

    - ESOCKETTIMEDOUT: Este error se debe a la superación del tiempo de espera de lectura
    - ECONNRESET: Este error significa que el otro lado de la conversación TCP cerró abruptamente su extremo de la conexión
    - ETIMEDOUT: Este error se debe a la superación del tiempo de espera de conexión.


## Conclusión
- Dado que en la sección de verificación del permiso la solicitud corresponde a un simple get con la id que ordena al sistema buscar entre todos los permisos si el que se ha enviado está activo o no, es una consulta más simple y tarda menos en general en cada uno de los test ,en comparación con la solicitud de un permiso que realiza una escritura en la base de datos, dado que la escritura tiende a ser más laboriosa que la lectura al manejar una cantidad de datos reducida como la que se tenía en el momento de las pruebas. En los resultados se evidencian las dificultades que tuvo el sistema en soportar una alta exigencia de solicitudes de permisos en comparación a las verificaciones los mismos.

- Al momento de realizar las pruebas de estres se vio en mas de una oportunidad que la maquina virtual estaba siendo utilizada con su maxima capacidad, esto debido a la cantidad de test realizado y a la gran cantidad de solicitudes que se estaban realizando al sistema simultaneamente. Principalmente, en los test de clasificados como bajos y medios no poseian el potencial para poder dar de baja al servidor sin embargo, no era lo mismo al momento de ejecutar los test clasificados como altos y extremos, debido que en la mayor parte de las ejecuciones realizadas terminaban ya bien utilizando la capacidad maxima de la maquina o bien dejandolo inoperativa para el publico. Lo cual provoca que el sistema no este cumpliendo con uno de los principios de los sistemas distribuidos que es poseer alta disponiblidad de los datos.

![](https://i.imgur.com/HWYEGrc.png)

- Por otro lado, tenemos que el tiempo de recuperación del servidor utilizado proveniente de Gcloud, al momento de dejarlo inoperativo debido a la gran cantidad de solicitudes realizadas era bastante amplio, aproximadamente llegaba a los 20 minutos dependiento de la cantidad de consultas procesadas, esto se considera bastante interesante debido que el tiempo de recuperacion o liberacion de memoria que tiene es un tiempo no despreciable, debido que si hacemos el simil con una disponibilidad que se ocupa en grandes empresas que es del 99,99% (o bien llamada cuatro nueves) nos indica que el sistema posee una no disponibilidad de 4.38 minutos/mes o 52.6 minutos/año [7], lo anterior expone la cantidad de mejoras que se  pueden realizar a dicho proyecto, para poder cumplir con los mayores estandares de calidad que contiene los softwares que son desarrollados por las grandes empresas. Las mejoras pueden incluir nuevas configuraciones de la arquitectura, como también el implementar nuevas tecnologías que puedan ser un aporte al balanceo de cargas, replicación de datos o a cualquier otra característica de un sistema distribuido.

![](https://i.imgur.com/Nrrn9VB.png)



## Referencias

* [1] https://developer.ibm.com/es/tutorials/j-spring-boot-basics-perry/#:~:text=Spring%20Boot%20es%20una%20infraestructura,las%20aplicaciones%20basadas%20en%20Spring.&text=Observe%20que%2C%20para%20mis%20aplicaciones,1.5.2%20de%20Spring%20Boot.
* [2] https://desarrolloweb.com/articulos/que-es-react-motivos-uso.html
* [3] https://www.javiergarzas.com/2015/07/que-es-docker-sencillo.html
* [4] https://www.hostinger.es/tutoriales/que-es-apache/
* [5] https://www.adictosaltrabajo.com/2018/02/22/tests-de-rendimiento-con-artillery/
* [6] https://www.gob.cl/coronavirus/?gclid=EAIaIQobChMI2-WGst-x6wIVFA-RCh26oAJLEAAYASAAEgKYx_D_BwE
* [7] https://es.wikipedia.org/wiki/Alta_disponibilidad