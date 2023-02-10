# 1.1 Importancia de la programación en lenguaje ensamblador # 

El lenguaje ensamblador es un tipo de lenguaje de bajo nivel utilizado para escribir programas informáticos, y constituye la representación más directa del código máquina específico para cada arquitectura de microprocesador.

La importancia del lenguaje ensamblador es principalmente que se trabaja directamente con el microprocesador; por lo cual se debe de conocer el funcionamiento interno de este, tiene la ventaja de que en el se puede realizar cualquier tipo de programas que en los lenguajes de alto nivel nolo pueden realizar. Otro punto sería que los programas en ensamblador ocupan menos espacio en memoria.

Algunas de las razones por las que es importante: 
* Optimización de rendimiento
* Sistemas Embebidos
* Reversion de Ingeniería
* Entendimiento profundo de Hardware

#  1.2 El procesador y sus registros internos Componentes principales de una computadora # 

### Componentes principales de una computadora ### 

* Unidad Central de Procesamiento (CPU): Es el cerebro de la computadora y se encarga de realizar cálculos y ejecutar programas.

* Tarjeta Madre: Es el componente principal que conecta todos los componentes de la computadora y permite su comunicación.

* Memoria RAM: Almacena los datos y programas que se están utilizando en el momento.

* Disco Duro: Almacena los archivos y programas permanentes de la computadora.

* Tarjeta de Video: Se encarga de generar la señal de video para la pantalla.

* Fuente de Poder: Proporciona energía a todos los componentes de la computadora.

* Pantalla: Muestra la información en la computadora.

* Teclado y Mouse: Son los dispositivos de entrada principales para interactuar con la computadora.

### Historia de los procesadores ###

* Década de 1950 y 1960: Surgen los primeros y eran enormes , tenían pocas capacidades y velocidades limitadas, estos se usaron en computadoras mainframe y eran usados por personal especializado

* Década de 1970: Durante la década de 1970, los procesadores se hicieron más pequeños y. más accesibles para el público.

* Década de 1980: Aquí se introdujo la arquitectura de 16 bits, además que se crearon computadoras personales ya fuera para tu oficina o casa , de aqui se convirtieron en un objeto de la vida diaria
 
* Década de 1990: Aqui se introdujo la arquitectura de 32 bits , esto permitió un mayor avance en  rendimiento y eficiencia de este mismo 

* Década de 2000: Fue un período de gran evolución en la tecnología de los procesadores. También se desarrollaron procesadores multicore, un hito que permitió un mayor rendimiento y eficiencia energética.
Ambas empresas ofrecen una amplia gama de procesadores para una amplia variedad de aplicaciones, incluyendo computadoras de escritorio, portátiles y servidores.

![evolucion intel](https://user-images.githubusercontent.com/111895431/217969760-54f48c5e-75cd-47af-88c0-19f7eccec3f9.jpg)

### Evolucion del transistor ### 

Estas compuertas lógicas se combinaron para crear circuitos más complejos, como los flip-flops, que son dispositivos de memoria digital básicos que pueden mantener un bit de información.

Un microprocesador es un chip que contiene una CPU completa, incluida la arquitectura de la CPU, las unidades de ejecución, los registros y la unidad de control.

Zoom al CPU Las partes principales de un CPU son: Arquitectura de la CPU: La arquitectura de la CPU define la forma en que funciona la CPU, incluyendo la cantidad de bits que se pueden procesar a la vez, el número de registros y la organización del pipeline.

Arquitecturas más importantes en Orden cronológico: 

* Arquitectura Von Neumann :
Es una de las primeras arquitecturas de procesadores y se basa en la idea de que el procesador y la memoria son dos componentes distintos pero igualmente importantes de una computadora , esta arquitectura se caracteriza por tener una memoria central que almacena tanto los datos como las instrucciones para el procesador.

* Arquitectura Harvard :
Es una variante de la arquitectura Von Neumann y se caracteriza por tener dos bancos de memoria distintos, uno para los datos y otro para las instrucciones Arquitectura CISC La arquitectura CISC, o "Complex Instruction Set Computing", se caracteriza por tener un gran número de instrucciones complejas que pueden realizar múltiples tareas en una sola operación , esta arquitectura fue popular en la década de 1960 y 1970 y se utilizó en muchos de los primeros procesadores personales.

* Arquitectura RISC :
Se caracteriza por tener un número mucho más reducido de instrucciones simples. Esta arquitectura se diseñó para aumentar la eficiencia en la ejecución de instrucciones, ya que cada instrucción es más fácil de procesar que las instrucciones complejas de la arquitectura CISC, La arquitectura RISC fue popularizada en la década de 1980 y se utiliza en muchos de los procesadores modernos, Arquitectura VLIW La arquitectura VLIW, o "Very Long Instruction Word", se caracteriza por tener una instrucción muy larga que contiene información sobre múltiples operaciones.

* Arquitectura EPIC :
Es una arquitectura de procesador que se enfoca en la paralelización explícita de instrucciones , permite una mayor escalabilidad y flexibilidad en la ejecución de tareas paralelas, lo que la hace adecuada para aplicaciones que requieren una gran cantidad de cálculos simultáneos.

* Arquitectura x86 :
Es una arquitectura de procesador de 32 bits que fue desarrollada por Intel en 1978.
Esta arquitectura se ha convertido en un estándar de facto para los PC debido a su compatibilidad con una amplia variedad de sistemas operativos y aplicaciones.
A pesar de que la arquitectura x86 ha sido ampliamente utilizada en la industria de la computación personal, también ha sido ampliamente criticada debido a su complejidad y dificultad para la optimización.

