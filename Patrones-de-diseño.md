### Patrones de diseño implementados en el proyecto

Primero demos unas definiciones sobre patrones y sus beneficios.

_¿Qué es un Patrón de Diseño?_

Es una solución general reusable que puede ser aplicada a problemas que ocurren comúnmente en el desarrollo de software, es la descripción o plantilla de como resolver un problema que puede ser usada en diferentes situaciones.
Los patrones de diseño son soluciones probadas, expresivas y fáciles de mantener. Muchos developers esta familiarizados con los Patrones de diseño, así que podemos decir que es un tipo de estándar de desarrollo, también este una clasificaciones como patrones de creacionales, estructurales y de comportamiento

Los beneficios del uso de patrones son los siguientes:
* Te ahorran tiempo
* Te ayudan a estar seguro de la validez de tu código
* Establecen un lenguaje común

## Patrones usados para el proyecto

### Patron Singleton (Creación)
La idea del patrón Singleton es proveer un mecanismo para limitar el número de instancias de una clase. Por lo tanto el mismo objeto es siempre compartido por distintas partes del código. 

En este caso en el proyecto fue aplicado en la clases `UbicacionParqueo`.

### Patron Decorator (estructural)
Permite añadir responsabilidades a objetos concretos de forma dinámica. Los decoradores ofrecen una alternativa más flexible que la herencia para extender las funcionalidades.

En este caso en la clase `ServicioDecorator`.

### Patron Mediator (Comportamiento)
Un Mediator es un patrón de diseño que define un objeto que hace de procesador central, coordinando las relaciones entre sus asociados o participantes. Permite la interacción de varios objetos, sin generar acoples fuertes en esas relaciones. Todos los objetos se comunican con un mediador y es éste quién realiza la comunicación con el resto.

En este caso en la clase `PagoMediator`.


