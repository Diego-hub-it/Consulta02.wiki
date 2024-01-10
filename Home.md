### Trabajo consulta 2do B
# Tema: Programación reactiva
## **1. Manifiesto reactivo**

Se necesita un enfoque coherente para la arquitectura de sistemas, y se cree que todos los aspectos necesarios ya han sido identificados por separado: queremos sistemas Responsivos, Resilientes, Elásticos y Orientados a Mensajes. Nosotros les llamamos Sistemas Reactivos.

Los sistemas construidos como Sistemas Reactivos son más flexibles, con bajo acoplamiento y escalables. Esto hace que sean más fáciles de desarrollar y abiertos al cambio. Son significativamente más tolerantes a fallos y cuando fallan responden con elegancia y no con un desastre. Los Sistemas Reactivos son altamente responsivos, dando a los usuarios un feedback efectivo e interactivo.

_LOS SISTEMAS REACTIVOS SON:_

**Responsivos**: El sistema responde a tiempo en la medida de lo posible. La responsividad es la piedra angular de la usabilidad y la utilidad, pero más que esto, responsividad significa que los problemas pueden ser detectados rápidamente y tratados efectivamente. Los sistemas responsivos se enfocan en proveer tiempos de respuesta rápidos y consistentes, estableciendo límites superiores confiables para así proporcionar una calidad de servicio consistente. Este comportamiento consistente, a su vez, simplifica el tratamiento de errores, aporta seguridad al usuario final y fomenta una mayor interacción.

**Resilientes**: El sistema permanece responsivo frente a fallos. Esto es aplicable no sólo a sistemas de alta disponibilidad o de misión crítica - cualquier sistema que no sea resiliente dejará de ser responsivo después de un fallo. La resiliencia es alcanzada con replicación, contención, aislamiento y delegación. Los fallos son manejados dentro de cada componente, aislando cada componente de los demás, y asegurando así que cualquier parte del sistema pueda fallar y recuperarse sin comprometer el sistema como un todo. La recuperación de cada componente se delega en otro componente (externo) y la alta disponibilidad se asegura con replicación allí donde sea necesario. El cliente de un componente no tiene que responsabilizarse del manejo sus fallos.

**Elásticos**: El sistema se mantiene responsivo bajo variaciones en la carga de trabajo. Los Sistemas Reactivos pueden reaccionar a cambios en la frecuencia de peticiones incrementando o reduciendo los recursos asignados para servir dichas peticiones. Esto implica diseños que no tengan puntos de contención o cuellos de botella centralizados, resultando en la capacidad de dividir o replicar componentes y distribuir las peticiones entre ellos. Los Sistemas Reactivos soportan algoritmos de escalado predictivos, así como Reactivos, al proporcionar relevantes medidas de rendimiento en tiempo real. La elasticidad se consigue de forma rentable haciendo uso de plataformas con hardware y software genéricos.

**Orientados a Mensajes**: Los Sistemas Reactivos confían en el intercambio de mensajes asíncrono para establecer fronteras entre componentes, lo que asegura bajo acoplamiento, aislamiento y transparencia de ubicación. Estas fronteras también proporcionan los medios para delegar fallos como mensajes. El uso del intercambio de mensajes explícito posibilita la gestión de la carga, la elasticidad, y el control de flujo, gracias al modelado y monitorización de las colas de mensajes en el sistema, y la aplicación de back-pressure cuando sea necesario. La mensajería basada en ubicaciones transparentes como medio de comunicación permite que la gestión de fallos pueda trabajar con los mismos bloques y semánticas a través de un cluster o dentro de un solo nodo. La comunicación No-bloqueante permite a los destinatarios consumir recursos sólo mientras estén activos, llevando a una menor sobrecarga del sistema.

![](https://www.reactivemanifesto.org/images/reactive-traits-es.svg)

## **2. Consulta sobre la programación reactiva**

La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona. Su concepción y evolución ha ido ligada a la publicación del Reactive Manifesto, que establecía las bases de los sistemas reactivos, los cuales deben ser:

_Responsivos_: aseguran la calidad del servicio cumpliendo unos tiempos de respuesta establecidos.

_Resilientes_: se mantienen responsivos incluso cuando se enfrentan a situaciones de error.

_Elásticos_: se mantienen responsivos incluso ante aumentos en la carga de trabajo.

_Orientados a mensajes_: minimizan el acoplamiento entre componentes al establecer interacciones basadas en el intercambio de mensajes de manera asíncrona.

La motivación detrás de este nuevo paradigma procede de la necesidad de responder a las limitaciones de escalado presentes en los modelos de desarrollo actuales, que se caracterizan por su desaprovechamiento del uso de la CPU debido al I/O, el sobreuso de memoria (enormes thread pools) y la ineficiencia de las interacciones bloqueantes.

El diagrama siguiente muestra una interacción típica entre microservicios: Service1 tiene que invocar dos servicios Service2 y Service3 independientes. La programación actual no permite la paralelización de las peticiones ni la composición de los resultados de una manera sencilla y eficiente.

![](https://profile.es/wp-content/media/post-reactiva01.png)

El modelo de programación reactiva ha evolucionado de manera significativa desde su concepción en 2010. Las librerías que lo implementan se clasifican en generaciones de acuerdo a su grado de madurez:

*Generación 0: java.util.Observable/Observer proporcionaban la base de uso del patrón Observer del Gang of Four. Tienen los inconvenientes de su simplicidad y falta de opciones de composición.

*1ª Generación: en 2010 Microsoft publica RX.NET, que en 2013 sería portado a entorno Java a través de la librería RxJava. Evolucionó el concepto de Observable/Observer incorporando la composición de operaciones, pero presentaba limitaciones arquitectónicas.

*2ª Generación: se solucionan los problemas de backpressure y se introducen dos nuevas interfaces: Subscriber y Producer.

*3ª y 4ª Generación: se caracterizan principalmente por haber eliminado la incompatibilidad entre las múltiples librerías del ecosistema reactive a través de la adopción de la especificación Reactive Streams, que fija dos clases base Publisher y Subscriber. Entran dentro de esta generación proyectos como RxJava 2.x, Project Reactor y Akka Streams.

El uso de Reactive Streams es similar al del patrón Iterator (incluyendo Java 8 Streams) con una clara diferencia, el primero es push-based mientras que el segundo es pull-based:

| Evento       | Iterable (push) | Reactive (pull)     |
|--------------|-----------------|---------------------|
|Obtener dato  | next()          | onNext(Object data) |
|Error         |throws Exception |onError(Exception)   |
|Fin           |!hasNext()       |onComplete()         |

Iterable delega en el desarrollador las llamadas para obtener los siguientes elementos. Por contra, los Publisher de Reactive Streams son los encargados de notificar al Subscriber la llegada de nuevos elementos de la secuencia.

Adicionalmente las librerías reactivas se han ocupado de mejorar los siguientes aspectos:

**Composición y legibilidad:** hasta el momento las única manera de trabajar con operaciones asíncronas en entorno Java consistía en el uso de Future, callbacks, o, desde Java 8, CompletableFuture. Todas ellas presentan el gran inconveniente de dificultar la comprensión del código y la composición de operaciones, pudiendo fácilmente degenerar hacia un callback hell.

**Operadores:** permiten aplicar transformaciones sobre los flujos de datos. Si bien no forman parte de la especificación Reactive Streams, todas las librerías que la implementan los soportan de manera completamente compatible.

**Backpressure:** debido al flujo push-based, se pueden dar situaciones donde un Publisher genere más elementos de los que un Subscriber puede consumir. Para evitarlo se han establecido los siguientes mecanismos:

-Los Subscriber pueden indicar el número de datos que quieren o pueden procesar mediante la operación subscriber.request(n), de manera que el Publisher nunca les enviará más de n elementos.

-Los Publisher pueden aplicar diferentes operaciones para evitar saturar a los subscriptores lentos (buffers, descarte de datos, etc.).

## 3. Patrón observer

El patrón de diseño Observer, Observer Pattern o patrón observador es uno de los patrones de diseño de software más populares. Esta herramienta ofrece la posibilidad de definir una dependencia uno a uno entre dos o más objetos para transmitir todos los cambios de un objeto concreto de la forma más sencilla y rápida posible. Para conseguirlo, puede registrarse en un objeto (observado) cualquier otro objeto, que funcionará como observador. El primer objeto, también llamado sujeto, informa a los observadores registrados cada vez que es modificado.

El patrón Observer trabaja con dos tipos de actores: por un lado, el sujeto, es decir, el objeto cuyo estado quiere vigilarse a largo plazo. Por otro lado, están los objetos observadores, que han de ser informados de cualquier cambio en el sujeto.

Sin el patrón Observer, los objetos observadores tendrían que solicitar al sujeto regularmente que les enviase actualizaciones acerca de su estado (status updates). Cada una de estas solicitudes conllevaría tiempo de computación y requeriría, además, ciertos recursos de hardware. El patrón Observer se basa en la idea de centralizar la tarea de informar en manos del sujeto. Para conseguirlo, existe una lista en la que los observadores pueden registrarse. En caso de modificación, el sujeto los informa uno tras otro, sin necesidad de que los observadores lo pidan activamente. Si, más adelante, un observador ya no necesita las actualizaciones automáticas, puede simplemente retirarse de la lista.

![](https://www.ionos.es/digitalguide/fileadmin/DigitalGuide/Schaubilder/representacion-grafica-del-patron-observer-uml.png)

## 4. Ventajas/Desventajas

**VENTAJAS**

Las ventajas de la programación reactiva son:

* Mejora la escalabilidad: La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar un gran número de solicitudes.

* Alta disponibilidad: La programación reactiva se diseña para asegurar que los sistemas estén disponibles durante los períodos de alta demanda.

* Mejora la eficiencia: La programación reactiva se diseña de tal manera que no se desperdicien recursos. Esto mejora la eficiencia y reduce los costos de computación.

* Simplifica la programación de aplicaciones concurrentes: La programación reactiva simplifica la creación de aplicaciones concurrentes, lo que permite a los desarrolladores centrarse en la lógica de negocios en lugar de administrar los hilos.

* Mejora el rendimiento: La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación. Esto permite que la aplicación responda rápidamente a las solicitudes del usuario.

**DESVENTAJAS**

* Mayor complejidad: La programación reactiva puede ser más complicada que otras formas de programación. Esto significa que los desarrolladores deben tener una comprensión más profunda de la programación para poder utilizarla de forma eficaz. Esto también significa que los errores pueden ser más difíciles de diagnosticar y corregir.

* Mayor curva de aprendizaje: Debido a la mayor complejidad de la programación reactiva, también hay una mayor curva de aprendizaje para los desarrolladores. Esto significa que los desarrolladores pueden necesitar pasar más tiempo aprendiendo y practicando los conceptos básicos antes de poder comenzar a escribir código.

* Falta de soporte: Debido a que la programación reactiva es relativamente nueva, todavía hay una falta de soporte en comparación con otras formas de programación más establecidas. Esto significa que los desarrolladores pueden tener dificultades para encontrar una amplia gama de documentación y recursos útiles si necesitan ayuda para construir aplicaciones con programación reactiva.

## 5. Frameworks reactivos

**FRAMEWORKS EN JAVA**

**Spring**: Spring es conocido por su amplia gama de características y módulos que facilitan el desarrollo de aplicaciones Java empresariales. Algunas de sus características más destacadas incluyen:

* Gestión de dependencias: Spring proporciona un contenedor de inversión de control (IoC) que facilita la gestión de dependencias entre los componentes de la aplicación. Esto promueve la modularidad y la reutilización de código.

* Seguridad integrada: Ofrece un sólido conjunto de herramientas para la implementación de medidas de seguridad, como autenticación y autorización, en las aplicaciones.

* Amplia integración: Spring se integra sin problemas con una variedad de tecnologías y frameworks, lo que lo hace adecuado para proyectos diversificados.

* Facilita la creación de aplicaciones empresariales: Spring Boot, una extensión de Spring, agiliza aún más el desarrollo al proporcionar configuraciones predeterminadas y plantillas para proyectos.

**Hibernate**: Hibernate es un framework Java ampliamente utilizado para el mapeo objeto-relacional (ORM) que simplifica la interacción entre las aplicaciones Java y las bases de datos relacionales. Sus características notables incluyen:

* Mapeo Objeto-Relacional (ORM): Hibernate permite a los desarrolladores trabajar con objetos Java en lugar de escribir consultas SQL directamente, lo que simplifica enormemente la interacción con bases de datos relacionales.

* Abstracción de bases de datos: Proporciona una capa de abstracción sobre la base de datos, lo que significa que los desarrolladores pueden interactuar con las bases de datos de una manera más orientada a objetos.

* Portabilidad entre sistemas de gestión de bases de datos: También es compatible con varios sistemas de gestión de bases de datos, lo que facilita la portabilidad de las aplicaciones entre diferentes bases de datos.

**FRAMEWORKS EN SCALA**

**Akka**: Akka es una biblioteca para crear aplicaciones altamente concurrentes y escalables. Proporciona un modelo de actor para gestionar la concurrencia y escalabilidad de aplicaciones. El modelo de actor de Akka permite a los desarrolladores escribir aplicaciones concurrentes y paralelas de una manera limpia e intuitiva. Con Akka, puede crear sistemas escalables y tolerantes a fallas dividiendo su aplicación en actores más pequeños que se comunican entre sí a través de mensajes.

**Slick**: Slick es una biblioteca de bases de datos moderna que facilita el trabajo con bases de datos relacionales en Scala. Proporciona una interfaz funcional para SQL y permite a los desarrolladores escribir consultas de bases de datos componibles y con seguridad de tipos. Con Slick, puede escribir las consultas de su base de datos en Scala y traducirlas automáticamente a SQL. También brinda soporte para varios sistemas de bases de datos, incluidos MySQL, PostgreSQL y SQLite.

**Scalaz**: Scalaz es una biblioteca que proporciona construcciones de programación funcional para Scala. Proporciona una amplia gama de abstracciones de programación funcional, incluidas mónadas, funtores aplicativos y monoides. Scalaz es una gran biblioteca para desarrolladores que desean escribir código funcional y componible en Scala. También proporciona un conjunto de abstracciones de alto nivel para trabajar con código concurrente y paralelo.

**FRAMEWORKS EN JAVASCRIPT**

**Angular**: Gestado por Google, Angular es uno de los frameworks de JS más potentes y la mejor opción cuando se pretende originar sitios web de una sola página con elementos interactivos. Entre sus funcionalidades destaca la posibilidad de actualización en tiempo real desde diferentes dispositivos. Es decir, cualquier diseño se cambia de manera simultánea en la web y en la aplicación.

Angular aporta todo lo necesario para adquirir un buen conocimiento de arquitectura por componentes y es una herramienta muy importante a nivel laboral. Una de sus principales ventajas es que una vez dominado, es más sencillo aprender otros frameworks, algo que no sucede a la inversa. Por eso, es una herramienta básica para los desarrolladores.

**Node JS**: La característica principal de Node JS es que no se ejecuta en el navegador, sino en el lado del servidor y tiene como finalidad construir fácilmente aplicaciones escalables. Es el framework ideal para crear apps que vayan a tener un tráfico muy elevado en tiempo real.

Las aplicaciones web de Netflix, PayPal o Uber han empleado Node en su desarrollo.

**Meteor**: Se suele usar en la generación de aplicaciones web en tiempo real y posee una estructura basada en eventos. Este framework se sitúa entre la base de datos y la interfaz del usuario, sincronizando una parte con la otra. Meteor es gratuito, de código abierto y facilita la creación rápida de prototipos.

Esta es solamente una pequeña muestra de la multitud de frameworks JavaScript que los desarrolladores web tienen a su alcance para mejorar la seguridad, eficiencia y productividad de sus trabajos. Es importante estar familiarizado con el uso de estas herramientas y mantenerse actualizado sobre las nuevas que vayan saliendo, ya que son requisitos fundamentales para trabajar como Full Stack Developer de manera competente.

**FRAMEWORKS EN PYTHON**

**Django**: Este framework web ha sido durante años el más popular para trabajar con Python. Como dice en su web, Django es una herramienta para “perfeccionistas con plazos de entrega ajustados”. Su comunidad es muy grande y activa, y cuenta con una gran cantidad de documentación de acceso gratuito. Está creado para que su manejo sea fácil y rápido, y consta de un sistema de templates y una interfaz de administración muy potentes. Ofrece formularios model-based, utiliza un ORM para asignar objetos a tablas de bases de datos y su código facilita la portabilidad entre diferentes tipos de bases de datos.

**Pyramid**: Las características principales de este framework de Python son la sencillez, la rapidez y la flexibilidad. En su instalación se pueden elegir los módulos que estarán activos dentro del framework, lo cual nos permite personalizarlo según de las necesidades que tengamos en cada proyecto. Su uso está recomendado para inicios rápidos, desarrollo de aplicaciones web grandes, desarrolladores que trabajan en proyectos con API o para prototipar un concepto. La comunidad en torno a Pyramid está creciendo mucho y podemos encontrar gran variedad de documentación para su manejo, lo que nos puede ayudar en su aprendizaje.

**Flask**: Flask se ha convertido en un framework simple y ágil. Es un micro-framework, un único archivo, un grupo de módulos. En vez de partir de un esqueleto o estructura, se parte de una página en blanco y está formado por componentes que se pueden intercambiar. Aunque no ofrece grandes funcionalidades, hay extensiones para agregar ORM, validación de formularios o manejo de carga. A veces esta herramienta puede resultar desesperante porque se pierde mucho tiempo decidiendo sobre aspectos poco relevantes como la base de datos o la estructura de carpetas; pero puede serle útil a aquellas personas que estén aprendiendo a programar, preocupadas por escribir un código elegante o en proyectos de API REST.

## 6. Operadores

**SOURCE OPERATORS**

Estas fuentes integradas están disponibles en akka.stream.scaladsl.Source:

|        | Operator            | Descripcion |
|--------|---------------------|-------------|
| Source | asSourceWithContext |Extrae datos de contexto de los elementos de una Fuente para que puedan convertirse en un SourceWithContext que pueda propagar ese contexto por elemento a lo largo de una secuencia. |
 Source | asSubscriber | Integración con Reactive Streams, se materializa en un Suscriber. | 
 Source | combine | Combine varias fuentes, utilizando una estrategia determinada, como fusionar o concat, en una sola fuente. |
 Source | completionStage | Envíe el valor único de CompletionStage cuando se complete y haya demanda. |
 Source | completionStageSource | Transmite los elementos de una fuente asincrónica una vez que se completa el operador de finalización proporcionado. |
 Source | cycle | Iterador de flujo en forma cíclica. |
 Source | empty | Complete de inmediato sin emitir ningún elemento. |
 Source | failed | Falla directamente con una excepción especificada por el usuario. |
 Source | apply | Transmita los valores de un inmutable.Seq. |
 Source | fromCompletionStage | Obsoleto por Source.completionStage. |
 Source | fromFuture | Obsoleto por Source.future. |
 Source | fromFutureSource | Obsoleto por Source.futureSource. |
 Source | fromIterator | Transmita los valores desde un iterador, solicitando el siguiente valor cuando haya demanda. |
 Source | fromJavaStream | Transmita los valores desde una secuencia Java 8, solicitando el siguiente valor cuando haya demanda. |
 Source | fromPublisher | Integración con Reactive Streams, suscríbete a un Publisher. |
 Source | fromSourceCompletionStage | Desaprobado por Source.completionStageSource. |
 Source | future | Enviar el valor único del Futuro cuando se complete y haya demanda. |
 Source | futureSource | Transmite los elementos de la fuente futura dada una vez que se completa con éxito. |
 Source | lazily | Obsoleto por Source.lazySource |
 Source | lazilyAsync |Obsoleto por Source.lazyFutureSource |
 Source | lazyCompletionStage | Pospone la creación de un futuro de fuente de un solo elemento hasta que haya demanda. |
 Source | lazyCompletionStageSource | Pospone la creación de una fuente futura hasta que haya demanda. |
 Source | lazyFuture | Pospone la creación de un futuro de fuente de un solo elemento hasta que haya demanda. |
 Source | lazyFutureSource | Difiere la creación y materialización de una Fuente hasta que haya demanda. |
 Source | lazySingle | Pospone la creación de una fuente de un solo elemento hasta que haya demanda. |
 Source | lazySource | Difiere la creación y materialización de una Source hasta que haya demanda. |
 Source | maybe | Cree una fuente que emita una vez que la Promesa materializada se complete con un valor. |
 Source | never | Nunca emitas ningún elemento, nunca completes y nunca falles. |
 Source | queue | Materialice un BoundedSourceQueue o SourceQueue en el que se puedan insertar elementos para su emisión desde la fuente. |
 Source | range | Emite cada número entero en un rango, con la opción de dar pasos mayores que 1. |
 Source | repeat | Transmita un solo objeto repetidamente. |
 Source | single | Transmita un solo objeto una vez. |
 Source | tick | Una repetición periódica de un objeto arbitrario. |
 Source | unfol | Transmita el resultado de una función siempre que devuelva Some. |
 Source | unfolAsync | Al igual que desplegar, pero la función plegar devuelve un Future. | 
 Source | unfoldResource | Envuelva cualquier recurso que se pueda abrir, consultar el siguiente elemento (de forma de bloqueo) y cerrar usando tres funciones distintas en una fuente. |
 Source | unfolResourceAsync | Wrap any resource that can be opened, queried for next element and closed in an asynchronous way. |
 Source | zipN | Combine los elementos de múltiples fuentes en una fuente de secuencias de valor. |
 Source | zipWithN | Combine los elementos de múltiples secuencias en una secuencia de secuencias utilizando una función combinadora. |

**SINK OPERATORS**

These built-in sinks are available from akka.stream.scaladsl.Sink :

|      | Operator | Descripcion |
|------|----------|-------------|
| Sink | asPublisher | La integración con Reactive Streams, se materializa en una org.reactivestreams.Publisher. |
| Sink | cancelled | Cancelar inmediatamente la transmisión |
| Sink | collect | Recopile todos los elementos de entrada usando Java Collector |
| Sink | collection | Recopile todos los valores emitidos desde la secuencia en una colección. |
| Sink | combine | Combine varios sumideros en uno usando una estrategia especificada por el usuario |
| Sink | completionStageSink | Transmite los elementos al receptor futuro determinado una vez que se completa con éxito. |
| Sink | fold | Doblar el elemento emitido con una función, donde cada invocación obtendrá el nuevo elemento y el resultado de la invocación de plegado anterior. |
| Sink | foreach | Invocar un procedimiento determinado para cada elemento recibido. |
| Sink | foreachAsync | Invoca un procedimiento determinado de forma asincrónica para cada elemento recibido. |
| Sink | fromMaterializer | Aplazar la creación de un Sink hasta su materialización y acceder al Materializador y Atributos |
| Sink | fromSubscriber | La integración con Reactive Streams envuelve un org.reactivestreams.Subscriber como un sumidero. |
| Sink | futureSink | Transmite los elementos al receptor futuro determinado una vez que se completa con éxito. |
| Sink | head | Se materializa en un Future que se completa con la llegada del primer valor, luego de esto se cancela el flujo. |
| Sink | headOption | Se materializa en Future[Option[T]] que se completa con el primer valor que llega envuelto en Some , o None si la secuencia se completa sin ningún elemento emitido. |
| Sink | ignore | Consume todos los elementos pero los descarta. |
| Sink | last | Se materializa en un futuro que se completará con el último valor emitido cuando se complete la transmisión. |
| Sink | lastOption | Materializar un Future[Option[T]] que se completa con el último valor emitido envuelto en Some cuando se completa la secuencia. |
| Sink | lazyCompletionStageSink | Difiere la creación y materialización de un Sink hasta que exista un primer elemento. |
