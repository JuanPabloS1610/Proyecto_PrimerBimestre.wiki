# Data Race Condition
* Java: Evita que dos o más hilos accedan a los mismos datos al mismo tiempo usando synchronized y bloqueos explícitos (Lock).

* Go: Utiliza canales para pasar datos entre goroutines, evitando el acceso simultáneo a variables compartidas. Go también ofrece una herramienta (go run -race) para detectar condiciones de carrera durante la ejecución.

# Deadlock
* Java: Evita el bloqueo mutuo donde dos o más hilos se quedan esperando indefinidamente. Esto se puede hacer evitando ciclos de dependencia y usando tryLock con tiempos de espera.

* Go: Evita dependencias cíclicas en el uso de canales y diseña el código para minimizar la necesidad de bloqueos.

# Livelock
* Java: Evita situaciones donde los hilos cambian de estado constantemente sin hacer progreso útil, utilizando estrategias de retroceso y reintento.

* Go: Diseña algoritmos de forma que eviten estados de espera mutua perpetua.

# Resource Starvation
* Java: Asegura que todos los hilos tengan acceso justo a los recursos utilizando fair locks (ReentrantLock con el constructor fair).

* Go: Diseña la selección de goroutines de forma justa para evitar que algunas goroutines acaparen los recursos y otras se queden sin acceso.

# Priority Inversion
* Java: Utiliza protocolos de inversión de prioridad en sistemas de tiempo real para manejar situaciones donde un hilo de baja prioridad bloquea a un hilo de alta prioridad.

* Go: No tiene un control explícito de prioridad para goroutines, por lo que este problema es menos común. Las goroutines tienden a ejecutarse de manera equitativa.