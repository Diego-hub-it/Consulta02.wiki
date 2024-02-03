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
| Sink | lazyFutureSink | Difiere la creación y materialización de un Sink hasta que exista un primer elemento. |
| Sink | lazyInitAsync | Obsoleto por Sink.lazyFutureSink |
| Sink | lazySink | Difiere la creación y materialización de un Sink hasta que exista un primer elemento. |
| Sink | never | Siempre la contrapresión, nunca cancele y nunca consuma ningún elemento de la corriente. |
| Sink | onComplete | Invoca una devolución de llamada cuando la transmisión se haya completado o haya fallado. |
| Sink | preMaterialize | Materializa este Sink, devolviendo inmediatamente (1) su valor materializado y (2) un nuevo Sink que puede consumir elementos "into" el prematerializado. |
| Sink | queue | Materialice un SinkQueue que pueda extraerse para activar la demanda a través del receptor. |
| Sink | reduce | Apply a reduction function on the incoming elements and pass the result to the next invocation. |
| Sink | seq | Recopile los valores emitidos desde la secuencia en una colección. |
| Sink | setup | Aplazar la creación de un Sink hasta su materialización y acceder a ActorMaterializer y Attributes |
| Sink | takeLast | Recopile los últimos n valores emitidos por la secuencia en una colección. |

**ADDITIONAL SINK AND SOURCE CONVERTERS**

Las fuentes y receptores para la integración con java.io.InputStream y java.io.OutputStream se pueden encontrar en StreamConverters. Como bloquean API, las implementaciones de estos operadores se ejecutan en un despachador separado configurado a través de akka.stream.blocking-io-dispatcher.

_Warning_

Tenga en cuenta que asInputStream y asOutputStream materializan InputStream y OutputStream respectivamente como implementación de API de bloqueo. Bloquearán el hilo hasta que los datos estén disponibles desde arriba. Debido a la naturaleza del bloqueo, estos objetos no se pueden utilizar en la sección mapMaterializeValue ya que provoca un bloqueo en el proceso de materialización de la secuencia. Por ejemplo, el siguiente fragmento incluirá una excepción de tiempo de espera:

`...
.toMat(StreamConverters.asInputStream().mapMaterializedValue { inputStream =>
        inputStream.read()  // this could block forever
        ...
}).run()`

|                  | Operators | Descripcion |
|------------------|-----------|-------------|
| StreamConverters | asInputStream | Cree un sumidero que se materialice en un InputStream que se pueda leer para activar la demanda a través del sumidero. |
| StreamConverters | asJavaStream | Cree un receptor que se materialice en Java 8 Stream que se pueda ejecutar para activar la demanda a través del receptor. |
| StreamConverters | asOutputStream | Cree una fuente que se materialice en un OutputStream. |
| StreamConverters | fromInputStream | Crear una fuente que envuelva un InputStream. |
| StreamConverters | fromJavaStream | Cree una fuente que incluya un java.util.stream.Stream de Java 8. |
| StreamConverters | fromOutputStream | Cree un receptor que envuelva un OutputStream. |
| StreamConverters | javaCollector | Cree un sumidero que se materialice en un futuro que se completará con el resultado de las operaciones de transformación y reducción de Java 8 Collector. |
| StreamConverters | javaCollectorParallelUnordered | Cree un sumidero que se materialice en un futuro que se completará con el resultado de las operaciones de transformación y reducción de Java 8 Collector. |

**FILE IO SINKS AND SOURCES**

Las fuentes y receptores para leer y escribir archivos se pueden encontrar en FileIO.

|        | Operators | Descripcion |
| ------ |-----------|-------------|
| FileIO | fromFile | Emite el contenido de un archivo. |
| FileIO | fromPath | Emite el contenido de un archivo desde la ruta indicada. |
| FileIO | toFile | Cree un receptor que escribirá los ByteString entrantes en un archivo determinado. |
| FileIO | toPath | Cree un receptor que escribirá los ByteString entrantes en una ruta de archivo determinada. |

**SIMPLE OPERATORS**

Estos operadores pueden transformar la tasa de elementos entrantes, ya que hay operadores que emiten múltiples elementos para una sola entrada (por ejemplo, mapConcat) o consumen múltiples elementos antes de emitir una salida (por ejemplo, filter). Sin embargo, estas transformaciones de tasas se basan en datos, es decir, son los elementos entrantes los que definen cómo se ve afectada la tasa. Esto contrasta con los operadores independientes que pueden cambiar su comportamiento de procesamiento dependiendo de si reciben o no contrapresión del flujo descendente.

|      | Operators | Descripcion |
|------|-----------|-------------|
| Flow | asFlowWithContext | Extrae datos de contexto de los elementos de un flujo para que puedan convertirse en un FlowWithContext que pueda propagar ese contexto por elemento a lo largo de una secuencia. |
| Source/Flow | collect | Aplique una función parcial a cada elemento entrante; si la función parcial está definida para un valor, el valor devuelto se pasa en sentido descendente. |
| Source/Flow | colletType | Transforme este flujo probando el tipo de cada uno de los elementos en los que el elemento es una instancia del tipo proporcionado a medida que pasan por este paso de procesamiento. |
| Flow | completionStageFlow | Transmite los elementos a través del flujo futuro dado una vez que se completa con éxito. |
| Flow | contramap | Transforme este flujo aplicando una función a cada elemento ascendente entrante antes de pasar al flujo. |
| Source/Flow | detach | Separe la demanda ascendente de la demanda descendente sin separar las tasas de flujo. |
| Source/Flow | drop | Suelte n elementos y luego pase cualquier elemento posterior en sentido descendente. |
| Source/Flow | dropWhile | Elimine elementos siempre que una función de predicado devuelva verdadero para el elemento |
| Source/Flow | filter | Filtra los elementos entrantes usando un predicado. |
| Source/Flow | filterNot | Filtra los elementos entrantes usando un predicado. |
| Flow | flattenOptional | Recopile el valor de Opcional de todos los elementos que pasan por este flujo, se filtra el Opcional vacío. |
| Source/Flow | fold | Comience con el valor actual cero y luego aplique el valor actual y el siguiente a la función dada. Cuando se completa el flujo ascendente, el valor actual se emite en sentido descendente. |
| Source/Flow | foldAsync | Es como doblar pero recibe una función que da como resultado un Futuro para el siguiente valor. |
| Source/Flow | fromMaterializer | Aplazar la creación de una Fuente/Flujo hasta su materialización y acceder al Materializador y Atributos |
| Flow | futureFlow | Transmite los elementos a través del flujo futuro dado una vez que se completa con éxito. |
| Source/Flow | grouped | Acumule eventos entrantes hasta que se haya acumulado la cantidad especificada de elementos y luego pase la colección de elementos en sentido descendente. |
| Source/Flow | groupedWeighted | Acumule eventos entrantes hasta que el peso combinado de los elementos sea mayor o igual al peso mínimo y luego pase la colección de elementos aguas abajo. |
| Source/Flow | intersperse | Flujo intercalado con el elemento proporcionado similar a List.mkString. |
| Flow | lazyCopletionStageFlow | Difiere la creación y materialización de un Flujo hasta que exista un primer elemento. |
| Flow | lazyFlow | Difiere la creación y materialización de un Flujo hasta que exista un primer elemento. |
| Flow | lazyFutureFlow | Difiere la creación y materialización de un Flujo hasta que exista un primer elemento. |
| Flow | lazyIntAsync | Obsoleto por Flow.lazyFutureFlow en combinación con prefixAndTail. |
| Source/Flow | limit | Limite el número de elementos desde aguas arriba hasta el número máximo dado. |
| Source/Flow | limitWeighted | Limitar el peso total de los elementos entrantes. |
| Source/Flow | log | Registre los elementos que fluyen a través de la secuencia, así como la finalización y los errores. |
| Source/Flow | logWithMarker | Registre los elementos que fluyen a través de la secuencia, así como la finalización y los errores. |
| Source/Flow | map | Transforme cada elemento en la secuencia llamando a una función de mapeo con él y pasando el valor devuelto en sentido descendente.|
| Source/Flow | mapConcat | Transforme cada elemento en cero o más elementos que se pasan individualmente aguas abajo. |
| Source/Flow | mapWithResource | Mapee elementos con la ayuda de un recurso que se puede abrir, transformar cada elemento (de forma de bloqueo) y cerrar. |
| Source/Flow | preMaterialize | Materializa este Gráfico, devolviendo inmediatamente (1) su valor materializado y (2) un nuevo Gráfico prematerializado.|
| Source/Flow | reduce | Comience con el primer elemento y luego aplique el valor actual y el siguiente a la función dada; cuando se completa en sentido ascendente, el valor actual se emite en sentido descendente. |
| Source/Flow | scan | Emite su valor actual, que comienza en cero, y luego aplica el valor actual y el siguiente a la función dada, emitiendo el siguiente valor actual. |
| Source/Flow | scanAsync | Es como scan, pero recibe una función que da como resultado un futuro para el siguiente valor. |
| Source/Flow | setup | Aplazar la creación de una Source/Flow hasta su materialización y acceder al Materializador y Atributos. |
| Source/Flow | sliding | Proporcione una ventana deslizante sobre la corriente entrante y pase las ventanas como grupos de elementos corriente abajo. |
| Source/Flow | statefulMap | Transforma cada elemento de la corriente con la ayuda de un estado. |
| Source/Flow | statefulMapConcat | Transform each element into zero or more elements that are individually passed downstream. |
| Source/Flow | take | Pase n elementos entrantes aguas abajo y luego complete |
| Source/Flow | takeWhile | Pase elementos en sentido descendente siempre que una función de predicado devuelva verdadero y luego se complete. |
| Source/Flow | throttle | Limite el rendimiento a un número específico de elementos por unidad de tiempo, o un costo total específico por unidad de tiempo, donde se debe proporcionar una función para calcular el costo individual de cada elemento. |

**FLOW OPERATORS COMPOSED OF SINKS AND SOURCES**

|      | Operator | Descripcion |
|------|----------|-------------|
| Flow | fromSinkAndSource | Crea un flujo a partir de un receptor y una fuente donde la entrada del flujo se enviará al receptor y la salida del flujo provendrá de la fuente. |
| Flow | fromSinkAndSourceCoupled | Permite la terminación del acoplamiento (cancelación, finalización, error) de Sumideros y Fuentes mientras se crea un Flujo entre ellos. |

**ASYNCHRONOUS OPERATORS**

Estos operadores encapsulan un cálculo asincrónico, manejando adecuadamente la contrapresión y al mismo tiempo cuidando la operación asincrónica (generalmente manejando la finalización de un Future).

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | mapAsync | Pasar elementos entrantes a una función que devuelve un resultado futuro. |
| Source/Flow | mapAsynPartitioned | Pase los elementos entrantes a una función que extrae una clave de partición del elemento, luego a una función que devuelve un resultado Future, limitando el número de Futures incompletos por clave de partición. |
| Surce/Flow | mapAsyncUnordered | Como mapAsync, pero los resultados futuros se transmiten en sentido descendente a medida que llegan, independientemente del orden de los elementos que los activaron. |

**TIME DRIVEN OPERATORS**

Estos operadores procesan elementos utilizando temporizadores, retrasando, soltando o agrupando elementos durante ciertos períodos de tiempo.

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | delay | Retrasa cada elemento pasado con una duración específica. |
| Source/Flow | delayWith | Retrasa cada elemento pasado con una duración que se pueda controlar dinámicamente. |
| Source/Flow | dropWithin | Suelta elementos hasta que se haya agotado el tiempo de espera. |
| Source/Flow | groupedWeightedWithin | Divida este flujo en grupos de elementos recibidos dentro de una ventana de tiempo, o limitados por el peso de los elementos, lo que suceda primero. |
| Source/Flow | groupedWithin | Divida este flujo en grupos de elementos recibidos dentro de un período de tiempo, o limitado por la cantidad de elementos, lo que suceda primero. |
| Source/Flow | initialDealy | Retrasa el elemento inicial durante la duración especificada. |
| Source/Flow | takeWithin | Pase elementos en sentido descendente dentro de un tiempo de espera y luego complete. |

**BACKPRESSURE AWARE OPERATORS**

Estos operadores son conscientes de la contrapresión proporcionada por sus aguas abajo y pueden adaptar su comportamiento a esa señal.

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | aggregateWithBoundary | Agregue y emita hasta que se cumpla la condición de límite personalizada. |
| Source/Flow | batch | Permita un flujo descendente más lento pasando elementos entrantes y un resumen a una función agregada siempre que haya contrapresión y aún no se alcance una cantidad máxima de elementos por lotes. |
| Source/Flow | batchWeighted | Permitir un flujo descendente más lento pasando elementos entrantes y un resumen a una función agregada siempre que haya contrapresión y aún no se alcance un peso máximo de elementos por lotes. |
| Source/Flow | buffer | Permita eventos ascendentes temporalmente más rápidos almacenando en búfer elementos de tamaño. |
| Source/Flow | conflate | Permita un flujo descendente más lento pasando elementos entrantes y un resumen a una función agregada siempre que haya contrapresión. |
| Source/Flow | conflateWithSeed | Permita un flujo descendente más lento pasando elementos entrantes y un resumen a una función agregada siempre que haya contrapresión. |
| Source/Flow | expand | Como extrapolar, pero no tiene el argumento inicial, y el iterador también se usa en lugar del elemento original, lo que permite reescribirlo y/o filtrarlo. |
| Source/Flow | extrapolate | Permita un flujo descendente más rápido expandiendo el último elemento emitido a un iterador. |

**NESTING AND FLATTENING OPERATORS**

Estos operadores toman una secuencia y la convierten en una secuencia de secuencias (nesting) o toman una secuencia que contiene secuencias anidadas y las convierten en una secuencia de elementos (flattening).

See the Substreams page for more detail and code samples.

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | flatMapConcat | Transforme cada elemento de entrada en una Fuente cuyos elementos luego se aplanan en el flujo de salida mediante concatenación. |
| Source/Flow | flatMapMerge | Transforme cada elemento de entrada en una Fuente cuyos elementos luego se aplanan en el flujo de salida mediante la fusión. |
| Source/Flow | flatMapPrefix | Utilice los primeros n elementos de la secuencia para determinar cómo procesar el resto. |
| Source/Flow | groupBy | Demultiplexa el flujo entrante en flujos de salida separados. |
| Source/Flow | prefixAndTail | Tome hasta n elementos de la secuencia (menos de n solo si la secuencia ascendente se completa antes de emitir n elementos) y devuelve un par que contiene una secuencia estricta del elemento tomado y una secuencia que representa los elementos restantes. |
| Source/Flow | splitAfter | End the current substream whenever a predicate returns true, starting a new substream for the next element. |
| Source/Flow | splitWhen | Divida los elementos en una nueva subsecuencia cada vez que una función de predicado devuelva verdadero. |

**Time aware operators**

Esos operadores operan teniendo en cuenta el tiempo.

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | backpressureTimeout | Si el tiempo entre la emisión de un elemento y la siguiente demanda descendente excede el tiempo de espera proporcionado, la secuencia falla con una TimeoutException. |
| Source/Flow | completionTimeout | Si la finalización de la transmisión no ocurre hasta el tiempo de espera proporcionado, la transmisión falla con una TimeoutException. |
| Source/Flow | idleTimeout | Si el tiempo entre dos elementos procesados ​​excede el tiempo de espera proporcionado, la transmisión falla con una TimeoutException. |
| Source/Flow | initialTimeout | Si el primer elemento no ha pasado por estos operadores antes del tiempo de espera proporcionado, la secuencia falla con una TimeoutException. |
| Source/Flow | keepAlive | Injects additional (configured) elements if upstream does not emit for a configured amount of time. |

**FAN-IN OPERATORS**

Estos operadores toman múltiples flujos como entrada y proporcionan una única salida que combina los elementos de todas las entradas de diferentes maneras.

|             | Operator | Descripcion |
|-------------|----------|-------------|
|             | MergeSequence | Fusionar una secuencia lineal dividida en múltiples fuentes. |
| Source/Flow | concat | After completion of the original upstream the elements of the given source will be emitted. |
| Source/Flow | concatAllLazy | Después de completar el flujo ascendente original, los elementos de las fuentes dadas se emitirán secuencialmente. |
| Source/Flow | concatLazy | Una vez completada la corriente ascendente original, se emitirán los elementos de la fuente dada. |
| Source/Flow | interleave | Emite una cantidad especificada de elementos de la fuente original, luego de la fuente proporcionada y se repite. |
| Source/Flow | interleaveAll | Emite una cantidad especificada de elementos de la fuente original, luego de las fuentes proporcionadas y se repite. |
| Source/Flow | merge | Fusionar múltiples fuentes. |
| Source/Flow | mergeAll | Fusionar múltiples fuentes. |
| Source/Flow | mergeLatest | Fusionar múltiples fuentes. |
| Source/Flow | mergePreferred | Fusionar múltiples fuentes. |
| Source/Flow | mergePrioritized | Fusionar múltiples fuentes. |
| Source/Flow | mergePrioritizedN | Fusionar múltiples fuentes con prioridades. |
| Source/Flow | mergeSorted | Fusionar múltiples fuentes. |
| Source/Flow | orElse | Si la fuente primaria se completa sin emitir ningún elemento, se emiten los elementos de la fuente secundaria. |
| Source/Flow | prepend | Antepone la fuente dada al flujo, consumiéndola hasta su finalización antes de que se consuma la fuente original. |
| Source/Flow | prependLazy | Antepone la fuente dada al flujo, consumiéndola hasta su finalización antes de que se consuma la fuente original. |
| Source/Flow | zip | Combina elementos de cada una de las múltiples fuentes en tuplas y pasa las tuplas en sentido descendente. |
| Source/Flow | zipAll | Combina elementos de dos fuentes en tuplas que manejan la finalización temprana de cualquiera de las fuentes. |
| Source/Flow | zipLastest | Combina elementos de cada una de las múltiples fuentes en tuplas y pasa las tuplas hacia abajo, seleccionando siempre el último elemento de cada una. |
| Source/Flow | zipLastestWith | Combina elementos de múltiples fuentes a través de una función de combinación y pasa el valor devuelto en sentido descendente, seleccionando siempre el último elemento de cada uno. |
| Source/Flow | zipWith | Combina elementos de múltiples fuentes a través de una función combinada y pasa el valor devuelto en sentido descendente. |
| Source/Flow | zipWithIndex | Comprime elementos del flujo de corriente con sus índices. |

**FAN-OUT OPERATORS**

Estos tienen una entrada y múltiples salidas. Podrían enrutar los elementos entre diferentes salidas o emitir elementos en varias salidas al mismo tiempo.

There is a number of fan-out operators for which currently no ‘fluent’ is API available. To use those you will have to use the Graph DSL. 

|             | Operator | Descripcion |
|-------------|----------|-------------|
|             | Balance | Distribuya la transmisión en varias transmisiones. |
|             | Broadcast | Emite cada elemento entrante cada una de las n salidas. |
|             | Partition | Distribuya la transmisión en varias transmisiones. |
|             | Unzip | Toma un flujo de tuplas de dos elementos y descomprime los dos elementos en dos flujos descendentes diferentes. |
|             | UnzipWith | Divide cada elemento de entrada en múltiples aguas abajo usando una función |
| Source/Flow | alsoTo | Adjunta el sumidero dado a este flujo, lo que significa que los elementos que pasan a través de este flujo también se enviarán al sumidero. |
| Source/Flow | alsoToAll | Adjunta las Sources dadas a este Flow, lo que significa que los elementos que pasan por este Flujo también se enviarán a todos esos Sinks. |
| Source/Flow |  diverTo | Cada elemento ascendente se desviará al sumidero dado o al consumidor descendente de acuerdo con la función de predicado aplicada al elemento. |
| Source/Flow | wireTap | Adjunta el Fregadero dado a este Flujo como un grifo, es decir, los elementos que pasen también serán enviados al Fregadero del grifo, sin que este último afecte el flujo principal. |

**WHATCHING STATUS OPERATORS**

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | monitor | Se materializa en un FlowMonitor que monitorea los mensajes que fluyen o completan los operadores. |
| Source/Flow | watchTermination | Se materializa un Futuro que se completará con Hecho o Fallido dependiendo de si el upstream de los operadores ha sido completado o fallado. |

**ACTOR INTEROP OPERATORS**

Operadores destinados a la interoperabilidad entre Akka Streams y Actors:

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | actorRef | Materializar un ActorRef de la API de actores clásicos; enviarle mensajes los emitirá en la transmisión. |
| Sink | actorRef | Envía los elementos del flujo a un ActorRef de la API de actores clásica. |
| ActorSource | actorRef | Materializar un ActorRef[T] de la API de nuevos actores; enviarle mensajes los emitirá en la transmisión solo si son del mismo tipo que la transmisión. | 
| ActorSink | actorRef | Envía los elementos de la secuencia al ActorRef[T] dado de la API de nuevos actores, sin considerar la contrapresión. |
| Source | actorRefWithBackpressure | Materializar un ActorRef de la API de actores clásicos; enviarle mensajes los emitirá en la transmisión. La fuente acusa recibo después de emitir un mensaje, para proporcionar contrapresión por parte de la fuente. |
| Sink | actorRefWithBackpressure | Envíe los elementos de la transmisión a un ActorRef (de la API de actores clásica) que luego debe acusar recibo después de completar un mensaje, para proporcionar contrapresión sobre el receptor. |
| ActorSource | actorRefWithBackpressure | Materializar un ActorRef[T] de la API de nuevos actores; enviarle mensajes los emitirá en la transmisión. La fuente acusa recibo después de emitir un mensaje, para proporcionar contrapresión por parte de la fuente. |
| ActorSink | actorRefWithBackpressure | Envía los elementos del flujo al ActorRef[T] dado de la API de nuevos actores con contrapresión, para poder señalar la demanda cuando el actor está listo para recibir más elementos. |
| Source/Flow | ask | Utilice el "Ask Pattern" para enviar un mensaje de solicitud-respuesta al actor de referencia de destino (de la API de actores clásica). |
| ActorFlow | ask | Utilice el "Ask Pattern" para enviar cada elemento de la transmisión como una pregunta al actor objetivo (de la API de los nuevos actores) y espere una respuesta que se emitirá en sentido descendente. |
| ActorFlow | askWithContext | Utilice el "Ask Pattern" para enviar cada elemento de la secuencia (sin el contexto) como una pregunta al actor objetivo (de la API de los nuevos actores) y espere una respuesta que se emitirá en sentido descendente. |
| ActorFlow | askWithStatus | Utilice el "Ask Pattern" para enviar cada elemento de la secuencia como una solicitud al actor objetivo (de la API de los nuevos actores) y espere una respuesta de tipo StatusReply[T] donde la T se desenvolverá y se emitirá en sentido descendente. |
| ActorFlow | askWithStatusAndContext | Utilice el "Patrón de pregunta" para enviar cada elemento de la secuencia (sin el contexto) como una solicitud al actor objetivo (de la API de los nuevos actores) y espere una respuesta de tipo StatusReply[T] donde la T se desenvolverá y se emitirá en sentido descendente. | 
| PubSub | sink | Un receptor que publicará los mensajes emitidos en un Topic |
| PubSub | source | Una fuente que se suscribirá a un Topic y transmitirá mensajes publicados sobre el tema. |
| Source/Flow | watch | Observe un ActorRef específico y señale una falla en sentido descendente una vez que el actor termine. |

**COMPRESSION OPERATORS**

Operadores de flujo para (des) comprimir.

|             | Operator | Descripcion |
|-------------|----------|-------------|
| Compression | deflate | Crea un flujo que desinfla y comprime un flujo de ByteStrings. |
| Compression | gunzip | Crea un flujo que descomprime con gzip un flujo de ByteStrings. |
| Compression | gzip | Crea un flujo que comprime con gzip un flujo de ByteStrings. |
| Compression | inflate | Crea un flujo que desinfla y descomprime un flujo de ByteStrings. |

**ERROR HANDLING**
 
|             | Operator | Descripcion |
|-------------|----------|-------------|
| Source/Flow | mapError | Si bien es similar a la recuperación, estos operadores se pueden usar para transformar una señal de error en otra diferente sin registrarla como un error en el proceso. |
| Source/Flow | onErrorComplete | Permite completar la transmisión cuando ocurre un error ascendente. |
| Source/Flow | onFailuresWithBackoff | Envuelva la Source dada con una Source que la reiniciará cuando falle usando un retroceso exponencial. Tenga en cuenta que esta Source no se reiniciará al finalizar el flujo ajustado. |
| RestartSource | onFailuresWithBackoff | Envuelva el flujo dado con un flujo que lo reiniciará cuando falle usando un retroceso exponencial. Tenga en cuenta que este flujo no se reiniciará al finalizar el flujo ajustado. |
| Source/Flow | recover | Permitir el envío de un último elemento aguas abajo cuando se haya producido un fallo aguas arriba. |
| Source/Flow | recorverWith | Permitir el cambio a una fuente alternativa cuando se produzca una falla en el sentido ascendente. |
| Source/Flow | recorverWithRetries | RecoverWithRetries permite cambiar a una fuente alternativa en caso de falla del flujo. |
| RestartSource | withBackoff | Envuelva la Fuente dada con una Fuente que la reiniciará cuando falle o se complete usando un retroceso exponencial. |
| RestartFlow | withBackoff | Envuelva el flujo dado con un flujo que lo reiniciará cuando falle o se completará mediante un retroceso exponencial. |
| RestartSink | withBackoff | Envuelva el Sink dado con un Sink que lo reiniciará cuando falle o lo completará usando un retroceso exponencial. |
| RetryFlow | withBackoff | Envuelva el flujo dado y vuelva a intentar elementos individuales en esa secuencia con un retroceso exponencial. Una función de decisión prueba cada elemento emitido y puede devolver un nuevo elemento para enviarlo al flujo empaquetado para otro intento. |
| RetryFlow | withBackoffAndContext | Envuelva el FlowWithContext dado y vuelva a intentar elementos individuales en esa secuencia con un retroceso exponencial. Una función de decisión prueba cada elemento emitido y puede devolver un nuevo elemento para enviarlo al flujo empaquetado para otro intento. |

## 7. Ejemplo usando programacion reactiva

En el archivo build.sbt coloco las dependencias adecuadas con las que voy a trabajar:

![image](https://github.com/Diego-hub-it/Consulta02/assets/116037421/03c2b9de-19fe-4caf-bee0-0b685c2a61ac)

Luego implementamos el código que tiene la finalidad de leer un archivo .txt y pasarlo en mayúsculas a otro archivo del mismo:

![image](https://github.com/Diego-hub-it/Consulta02/assets/116037421/5ee21384-5a21-4d81-a8cd-d3c35e5d8ead)

## 8. Bibliografia

* https://www.reactivemanifesto.org/es
* https://profile.es/blog/que-es-la-programacion-reactiva-una-introduccion/
* https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/que-es-el-patron-observer/
* https://radiomichi.com/programacion-reactiva-ventajas-y-desventa/
* https://openwebinars.net/blog/frameworks-java-para-un-desarrollo-eficiente/#:~:text=de%20software%20moderno!-,Qu%C3%A9%20es%20un%20framework%20Java,en%20este%20lenguaje%20de%20programaci%C3%B3n.
* https://www.umatr.io/post/scala-frameworks-which-one-to-choose
* https://www.unir.net/ingenieria/revista/frameworks-javascript/
* https://profile.es/blog/mejores-frameworks-python/
* https://doc.akka.io/docs/akka/current/stream/operators/index.html
*https://decidesoluciones.es/programacion-reactivo-funcional-con-akka-y-scala-y-su-aplicacion-a-la-optimizacion-combinatoria/
* https://doc.akka.io/docs/akka/current/stream/index.html