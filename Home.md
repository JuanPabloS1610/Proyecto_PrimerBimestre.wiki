# Proyecto de investigacion
Dentro del mundo de la programacion existen varias forma en las que un desarrollador puede programar, por ejemplo, Programacion orientada a objetos, programacion reactiva, etc. En el presente proyecto se va a analizar una metodo de programacion llamado "Programacion Concurrente", en el cual se va a presentar informacion acerca de este tema junto con un ejemplo sobre como funciona el mismo.

 
![Go-Blog-1024x478](https://github.com/JuanPabloS1610/Proyecto_PrimerBimestre/assets/116182097/09c68109-8fee-44f8-b74e-7bf543a2123c)


## Modelos de programación concurrente en diferentes lenguajes

La programación concurrente permite la ejecución de múltiples tareas al mismo tiempo. En Java, se utiliza un modelo basado en hilos (threads), donde cada hilo es una unidad de ejecución independiente.

* Java: Modelo basado en Threads
En Java, los hilos son la base de la programación concurrente. Cada hilo se puede crear extendiendo la clase Thread o implementando la interfaz Runnable. El control de hilos incluye la sincronización con synchronized, wait(), notify(), y notifyAll() para coordinar la ejecución de los hilos.

* Go: Goroutines y Channels
Go utiliza goroutines y channels para la programación concurrente.

Goroutines: Son funciones que se pueden ejecutar concurrentemente con otras goroutines. Son más ligeras que los hilos tradicionales, permitiendo la creación de miles de goroutines sin un gran consumo de recursos.

Channels: Se utilizan para la comunicación segura entre goroutines. Permiten pasar datos de una goroutine a otra evitando la necesidad de utilizar variables compartidas y bloqueos manuales.

![image](https://github.com/JuanPabloS1610/Proyecto_PrimerBimestre/assets/116182097/11db445a-f0d8-459f-8ef7-3c9f04ddf0a8)





