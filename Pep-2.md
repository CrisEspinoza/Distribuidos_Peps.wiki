## ¡Desarrollo de la Pep 2! 

## Marco Teórico

Se realizara una pequeña descripción de las nuevas tecnologías que fueron utilizadas dentro de este desarrollo de la Pep.

* ***Kubernetes***: 

## Arquitectura

## Análisis

### Desde la mirada de un sistema distribuido

| Características | ¿ Qué significa? | ¿La arquitectura lo contiene? |
| -------- | -------- | -------- |
| Disponibilidad de los recursos     |   Facilitar a los usuarios y aplicaciones acceder recursos remotos de manera eficiente, es decir dispone de una disponibilidad de la información garantizada lo cual nos indica que la continuidad del negocio esta resguardada en un 99,99% o bien el porcentaje que proveedor provea | El sistema tiene una disponibilidad parcial en la web, si bien, el usuario puede acceder de cualquier parte eso no quiere decir que los recursos estén completamente disponibles, está en completa dependencia del distribuidor de servicios cloud, en este caso Google Cloud y de la zona en la que está corriendo el sistema, si este llega a fallar no se tiene ninguna estrategia de resguardo o replicación para que el sistema siga funcionando. Por ahora el sistema funciona en una sola máquina en la nube por lo tanto no se asegura la disponibilidad de los datos y recursos del sistema.
| Transparencia de la distribución  | Describe el hecho de esconder procesos y recursos que estén físicamente distribuidos en múltiples computadores. Además, usuarios y aplicaciones solo visualizan un único sistema. Finalmente, para lograr que un sistema distribuido sea transparente este debe contar y cumplir con las siguientes características: Concurrencia, Ubicación, Persistencia , Migración, Acceso, Falla, Re-localización y Réplicas. | Se puede dar a entender que actualmente el sistema que fue desarrollado no está cumpliendo con la transparencia de la solución, debido que el sistema completo está alojado y corriendo en una sola maquina virtual (Gcloud) y no en diversas cada uno de sus componentes. Además, al tener la utilización de la tecnología de Docker para el despliegue del backend y la respectiva base de datos que se esta utilizando estan siendo desplegadas en conjunto como se dijo anteriormente, por ende, se puede deducir y afirmar que no se contiene una distribución de trabajo al momento de realizar las distintas actividades que compromete al sistema (Crear formularios o bien validar si un formulario esta válido en un momento en específico).
| Apertura | Describe al sistema que ofrece servicios bajo reglas estándar (sintaxis, semántica). Se caracterizan por utilizar Interface Definition Language (IDL), el cual es un lenguaje de especificación de componentes de un sistema, ejemplos de estos son: Advanced Programming Interface (API) o llamadas a procedimientos remotos (RPC) | El sistema que se desarrolló cumple con la apertura, debido que se basa en la comunicación mediante una API REST. Si se describen las comunicaciones que existen, se puede destacar que las respuestas de las solicitudes se hacen mediante el formato Json para los distintos métodos, ya sea para el método de creación de un formulario o bien el metodo que permite validar un formulario, lo cual nos brinda una fácil migración a otro sistema, debido que las entradas y salidas que contiene los distintos métodos no cambian y se mantiene constante en el tiempo.
| Escalabilidad Horizontal y Vertical | Es la propiedad deseable de un sistema que indica su habilidad para reaccionar y adaptarse sin perder calidad, o bien manejar el crecimiento continuo de trabajo de manera fluida, o bien para estar preparado para hacerse más grande sin perder calidad en los servicios ofrecidos. Debemos tener en cuenta que esto se puede realizar de manera Horizontal en donde se aumenta la cantidad de recursos del sistema y en la escalabilidad vertical se tiene que se aumenta la capacidad de los recursos que se tiene actualmente | La arquitectura actual del sistema realizado no es escalable debido a que cada uno de los componentes que conforman al sistema no contienen réplicas asociadas, lo cual conlleva a que el sistema no pueda responder una cantidad de solicitudes de forma simultánea. Actualmente, estamos expuesto a que se produzcan cuellos de botella dentro del sistema, por distinta maniobras una de estas es que se realicen una cantidad de solicitudes simultáneo y no de a basto el sistema, ya que no se tiene un mecanismo de sistema de cache que evita consultar reiteradamente los datos a la base de datos y así poder aumentar el tiempo de respuesta en ciertas consultas que se realicen, por otro lado, no se cuenta con una base de datos que esté implementada de forma particionada para que se pueda brindar a distintas instancias de estas las distintas consultas que se le realizan al sistema. Finalmente, como equipo de trabajo este particularmente es un tema que nos interesa bastante, por lo cual se busca implementar algún método que nos permita poder mejorar el tiempo de respuesta de esto en particular, ya bien utilizando la tecnología de Kubernetes o algún otro método que nos provea poder asegurar dicha característica (Cache o particionamiento de la base de datos).

### Rendimiento

#### Descripción de los test

### Aplicación de los casos de prueba

## Resultados

## Conclusión



