## Java

### Sincronización de Hilos

synchronized: Permite que solo un hilo acceda a una sección de código a la vez.
wait(), notify(), notifyAll(): Métodos para coordinar la ejecución de hilos. wait() hace que un hilo espere, mientras que notify() y notifyAll() despiertan a los hilos que están esperando.
Bloqueos explícitos

ReentrantLock: Proporciona más control sobre los bloqueos que synchronized, permitiendo características avanzadas como intentar bloquear con un tiempo de espera (tryLock).
ReadWriteLock: Permite múltiples hilos lectores o un solo hilo escritor a la vez, mejorando la eficiencia en situaciones donde las lecturas son más frecuentes que las escrituras.
Exchangers, Barriers, y otros utilitarios

Exchanger: Permite a dos hilos intercambiar datos de manera segura.
CyclicBarrier: Permite que un conjunto de hilos esperen entre sí en una barrera común antes de continuar.
CountDownLatch: Permite que un hilo espere hasta que otros hilos completen su trabajo.

![ExecutorFramework](https://github.com/JuanPabloS1610/Proyecto_PrimerBimestre/assets/116182097/b03d13ed-3759-4c4b-85a9-a9f735359d78)

## Go

Channels: Proporcionan una forma segura y sencilla de comunicarse entre goroutines. Un canal es una tubería a través de la cual puedes enviar y recibir valores.

Select: Permite esperar y recibir de múltiples canales al mismo tiempo. Esto es útil para manejar varias fuentes de entrada sin bloquear.

![golang-goroutine-wait-2](https://github.com/JuanPabloS1610/Proyecto_PrimerBimestre/assets/116182097/8fbc2366-850e-4063-bc69-611f652d71e9)

