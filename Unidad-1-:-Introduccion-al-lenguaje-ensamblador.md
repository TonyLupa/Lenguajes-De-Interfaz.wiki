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

![maxresdefault](https://user-images.githubusercontent.com/111895431/217985931-7f987764-5857-4345-9711-68bc89b54995.jpg)


### Historia de los procesadores ###

* Década de 1950 y 1960: Surgen los primeros y eran enormes , tenían pocas capacidades y velocidades limitadas, estos se usaron en computadoras mainframe y eran usados por personal especializado

* Década de 1970: Durante la década de 1970, los procesadores se hicieron más pequeños y. más accesibles para el público.

* Década de 1980: Aquí se introdujo la arquitectura de 16 bits, además que se crearon computadoras personales ya fuera para tu oficina o casa , de aqui se convirtieron en un objeto de la vida diaria
 
* Década de 1990: Aqui se introdujo la arquitectura de 32 bits , esto permitió un mayor avance en  rendimiento y eficiencia de este mismo 

* Década de 2000: Fue un período de gran evolución en la tecnología de los procesadores. También se desarrollaron procesadores multicore, un hito que permitió un mayor rendimiento y eficiencia energética.
Ambas empresas ofrecen una amplia gama de procesadores para una amplia variedad de aplicaciones, incluyendo computadoras de escritorio, portátiles y servidores.



![evolucion intel](https://user-images.githubusercontent.com/111895431/217969760-54f48c5e-75cd-47af-88c0-19f7eccec3f9.jpg)



Un microprocesador es un chip que contiene una CPU completa, incluida la arquitectura de la CPU, las unidades de ejecución, los registros y la unidad de control.

## Zoom al CPU ## 

Arquitectura de la CPU: la arquitectura de la CPU determina cómo funciona la CPU, incluida la cantidad de bits que se pueden procesar simultáneamente, la cantidad de registros y la organización de la canalización.

Unidad de Ejecución: La Unidad de Ejecución es Un procesador encargado de realizar operaciones matemáticas y lógicas y tambien de tomar decisiones.

Registros: Son pequeñas áreas de la memoria de la CPU que se utilizan para el almacenamiento temporal de información. Los registros son componentes de memoria rápidos en procesadores que almacenan y acceden a datos e instrucciones necesarios para ejecutar programas.

Buses: Son los canales de comunicación que permiten la transferencia de datos y comandos entre las diferentes partes de la CPU.

Control Unit: La unidad de control es el componente principal del procesador responsable de controlar y administrar el flujo de operaciones en el sistema.

Caché: es un área pequeña en la memoria de la CPU que se utiliza para almacenar datos y programas de uso frecuente para mejorar la velocidad de ejecución de la CPU. 
El caché es un tipo de RAM de alta velocidad que se utiliza para el almacenamiento temporal de datos. El caché está ubicado cerca del procesador y es mucho más rápido que la memoria principal (RAM) o los discos duros.

![vonNeuman](https://user-images.githubusercontent.com/111895431/217985176-c84837f9-f1fa-4c69-8378-f07008f16d05.jpg)

#  1.3 La Memoria Principal (RAM) # 

RAM (memoria de acceso aleatorio), también conocida como memoria de acceso aleatorio, es una memoria de acceso aleatorio que se utiliza para almacenar datos y programas en las computadoras. El acceso aleatorio se refiere a formas de almacenamiento de datos, como discos, cintas, etc., que permiten el acceso a los datos almacenados en orden aleatorio en lugar de secuencial. Tiene memoria no volátil, lo que significa que cuando apagas la computadora, su contenido se borra. La memoria RAM se destaca de otros tipos de memoria por ser más rápida, lo que permite un acceso rápido a datos y programas.

![download](https://user-images.githubusercontent.com/111895431/217985397-80875d88-4300-4a89-abd0-365c79cf0d62.jpg)


### Características ### 
* Capacidad: La cual se mide en Gigabytes (GB).
* Velocidad: Frecuencia con la que se pueden acceder a los datos que almacena, la cual se mide en MHz o GHz.
* Latencia: Tiempo en el que tarda la memoria en responder a una solicitud de datos.
* Configuración: Se puede configurar en módulos o barras individuales.

### Tipos de memorias RAM ### 
* SRAM.
* DRAM.
* SDRAM.
* DDR.
* DDR2 SDRAM.
* DDR3 SDRAM.
* DDR4 
* DDR5 y LPDDR5 

![memoria-ram](https://user-images.githubusercontent.com/111895431/217985672-9bed5f8e-c50f-4074-aaa1-f909493aa985.png)

# 1.4 El Concepto de Interrupciones # 

Una interrupción es una señal recibida por la CPU para detener temporalmente la ejecución de una tarea para procesar otra tarea más urgente. Estas interrupciones pueden ser causadas por varias razones y fuentes, como el teclado o el mouse. Cuando se recibe una interrupción, la CPU mantiene su estado actual y comienza a ejecutar un programa llamado "manejador de interrupciones", que determina la fuente de la interrupción y selecciona el software apropiado para manejarla. Cuando se atiende la interrupción, la CPU vuelve a su estado anterior y continúa ejecutando la tarea interrumpida. Este proceso se realiza muy rápidamente, lo que le permite realizar varias tareas al mismo tiempo.

### Tipos de Interrupciones ### 

* Interrupciones de hardware: son asincrónicas a la ejecución del procesador, es decir, pueden ocurrir en cualquier momento, independientemente de lo que esté haciendo la CPU en ese momento. Son generados por dispositivos externos a la CPU, como teclados, ratones, discos duros, etc.

* Interrupción de software: una interrupción generada por un programa en ejecución, como una excepción, una llamada al sistema, una interrupción programada, etc. Para generarlos, el código máquina contiene varias instrucciones que permiten al programador generar interrupciones.

* Interrupciones de alto nivel: Estas son interrupciones que tienen una prioridad alta y son manejadas inmediatamente por la CPU.
 
* Interrupciones de bajo nivel: son interrupciones que tienen una prioridad baja y se procesan en el orden en que se reciben. Interrupciones de servicio: son interrupciones que brindan servicios específicos a la CPU, como la administración del reloj o la E/S de datos.
 
* Interrupciones de tiempo: Estas son generadas por el reloj interno de la CPU para indicar que ha pasado una cierta cantidad de tiempo.

# 1.5 Llamadas a Servicios del Sistema # 

Una llamada al sistema es un método o función que un proceso puede llamar un servicio del sistema operativo. Debido a que acceder a ciertos recursos del sistema requiere que el código se ejecute en modo privilegiado, el sistema operativo proporciona un conjunto de métodos o funciones que los programas pueden usar para acceder a esos recursos. En otras palabras, el sistema operativo actúa como intermediario, proporcionando interfaces de programación (API) que los programas pueden usar en cualquier momento para solicitar recursos administrados por el sistema operativo.
 
Cuando se invoca una llamada al sistema, la ejecución del programa que la llamó se interrumpe y sus datos se guardan en la unidad de control de procesos, o PCB (process control unit), para que la ejecución pueda reanudarse más tarde.

**Algunos ejemplos de llamadas al sistema son las siguientes:**

* write: que se emplea para escribir un dato en un cierto dispositivo de Salida, tales como una pantalla 
* read: que es usada para leer de un dispositivo de entrada, tales como un teclado un disco magnético.
* open: que es usada para obtener un descriptor de un fichero del sistema, ese fichero suele pasarse a write.
* close: que se emplea para cerrar un descriptor de fichero

## Categorización de las llamadas al sistema. ## 

**Las llamadas al sistema se pueden agrupar en cinco categorías:**

1.  Control de proceso.- Consta de crear, cargar, ejecutar, abortar y terminar un proceso,   así  como   obtener   y   establecer   atributos,   liberar   memoria  o esperar un suceso.

1.  Manipulación de archivos.-  Esta categoría consiste de crear, abrir, leer, obtener atributos, establecer atributos, cerrar y eliminar archivos.

1.  Manipulación de periféricos. -  Cualquier acción que requiera utilizar un periférico,   como   solicitar,   escribir,   leer,   obtener   y   establecer   atributos   y liberar periférico pertenece a esta categoría.

1.  Manipulación de la información.-  Acciones que requieren obtener datos del sistema, como por ejemplo la fecha y hora pertenecen a esta categoría.

1.  Comunicaciones.- Esta categoría consta de las acciones relacionadas con mensajes, como es crear la conexión, enviar y recibir mensajes, transferir información de estado y eliminar la conexión.


# 1.6 Modos de Direccionamiento # 

Los modos de direccionamiento son formas diferentes de especificar operandos en instrucciones en lenguaje ensamblador. Los modos de direccionamiento determinan el cálculo de la dirección de memoria real para los operandos usando información contenida en registros y/o constantes contenidas en instrucciones de máquina o en otros lugares.

### Tipos de Dirrecionamiento ### 

* Direccionamiento inmediato: las instrucciones de modo inmediato tienen un campo de operando en lugar de un campo de dirección. El campo de operando contiene el operando actual que se utilizará con la operación especificada en la instrucción. Las declaraciones de estado inmediato son útiles para inicializar registros a valores constantes.
 
* Direccionamiento directo: Cuando la instrucción especifica la ubicación del operando. Según donde se encuentre el operando, puede ser: directamente en un registro o directamente en memoria.
  
* Direccionamiento relativo: esta instrucción especifica el desplazamiento del operando en relación con el puntero: el controlador calcula la dirección real sumando o restando el desplazamiento al puntero de referencia, que generalmente se encuentra en un registro. Hay diferentes estados dependiendo del marcador. 
  
* Direccionamiento indirecto: la ubicación especificada en la instrucción no es un operando, sino la dirección de memoria donde reside, y se requiere acceso a memoria adicional.
  
* Direccionamiento indirecto: en este modo de direccionamiento, no es necesario especificar ninguna dirección explícitamente porque la dirección del operando al que se accede o se utiliza se conoce en el propio código de operación. El que quieras operar. El programador necesita saber qué operando se está procesando.
  
* Direccionamiento de registro: se utiliza para especificar un operando en un registro. Registro de direccionamiento indirecto: en este modo, el campo de dirección de la instrucción proporciona la dirección donde se almacena la dirección real en la memoria. El controlador encuentra la instrucción de la memoria y usa la parte de la dirección para acceder a la memoria nuevamente y lee la dirección real.