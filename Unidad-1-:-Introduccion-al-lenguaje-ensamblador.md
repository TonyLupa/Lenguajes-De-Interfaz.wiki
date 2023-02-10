# 1.1 Importancia de la programación en lenguaje ensamblador # 

![download (1)](https://user-images.githubusercontent.com/111895431/218004886-2f8e8f08-bbc5-4260-9daf-bb6b68781a4a.jpg)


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

![download (2)](https://user-images.githubusercontent.com/111895431/218004996-f26bc26a-e594-4310-bcb4-9fab2337dbbd.jpg)


Una interrupción es una señal recibida por la CPU para detener temporalmente la ejecución de una tarea para procesar otra tarea más urgente. Estas interrupciones pueden ser causadas por varias razones y fuentes, como el teclado o el mouse. Cuando se recibe una interrupción, la CPU mantiene su estado actual y comienza a ejecutar un programa llamado "manejador de interrupciones", que determina la fuente de la interrupción y selecciona el software apropiado para manejarla. Cuando se atiende la interrupción, la CPU vuelve a su estado anterior y continúa ejecutando la tarea interrumpida. Este proceso se realiza muy rápidamente, lo que le permite realizar varias tareas al mismo tiempo.

### Tipos de Interrupciones ### 

* Interrupciones de hardware: son asincrónicas a la ejecución del procesador, es decir, pueden ocurrir en cualquier momento, independientemente de lo que esté haciendo la CPU en ese momento. Son generados por dispositivos externos a la CPU, como teclados, ratones, discos duros, etc.

* Interrupción de software: una interrupción generada por un programa en ejecución, como una excepción, una llamada al sistema, una interrupción programada, etc. Para generarlos, el código máquina contiene varias instrucciones que permiten al programador generar interrupciones.

* Interrupciones de alto nivel: Estas son interrupciones que tienen una prioridad alta y son manejadas inmediatamente por la CPU.
 
* Interrupciones de bajo nivel: son interrupciones que tienen una prioridad baja y se procesan en el orden en que se reciben. Interrupciones de servicio: son interrupciones que brindan servicios específicos a la CPU, como la administración del reloj o la E/S de datos.
 
* Interrupciones de tiempo: Estas son generadas por el reloj interno de la CPU para indicar que ha pasado una cierta cantidad de tiempo.

# 1.5 Llamadas a Servicios del Sistema # 

![download](https://user-images.githubusercontent.com/111895431/218005116-5605757b-9eda-4f0e-84a9-928e6b07b79a.png)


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

![img5](https://user-images.githubusercontent.com/111895431/218005508-f0c537b2-ff95-4ccc-8330-a9ac637c2753.jpg)


Los modos de direccionamiento son formas diferentes de especificar operandos en instrucciones en lenguaje ensamblador. Los modos de direccionamiento determinan el cálculo de la dirección de memoria real para los operandos usando información contenida en registros y/o constantes contenidas en instrucciones de máquina o en otros lugares.

### Tipos de Dirrecionamiento ### 

* Direccionamiento inmediato: las instrucciones de modo inmediato tienen un campo de operando en lugar de un campo de dirección. El campo de operando contiene el operando actual que se utilizará con la operación especificada en la instrucción. Las declaraciones de estado inmediato son útiles para inicializar registros a valores constantes.
 
* Direccionamiento directo: Cuando la instrucción especifica la ubicación del operando. Según donde se encuentre el operando, puede ser: directamente en un registro o directamente en memoria.
  
* Direccionamiento relativo: esta instrucción especifica el desplazamiento del operando en relación con el puntero: el controlador calcula la dirección real sumando o restando el desplazamiento al puntero de referencia, que generalmente se encuentra en un registro. Hay diferentes estados dependiendo del marcador. 
  
* Direccionamiento indirecto: la ubicación especificada en la instrucción no es un operando, sino la dirección de memoria donde reside, y se requiere acceso a memoria adicional.
  
* Direccionamiento implicito: en este modo de direccionamiento, no es necesario especificar ninguna dirección explícitamente porque la dirección del operando al que se accede o se utiliza se conoce en el propio código de operación. El que quieras operar. El programador necesita saber qué operando se está procesando.
  
* Direccionamiento de registro: se utiliza para especificar un operando en un registro. 

* Direccionamiento de registro Indirecto: en este modo, el campo de dirección de la instrucción proporciona la dirección donde se almacena la dirección real en la memoria. El controlador encuentra la instrucción de la memoria y usa la parte de la dirección para acceder a la memoria nuevamente y lee la dirección real.

![Direccionamiento](https://user-images.githubusercontent.com/111895431/218005527-971a72c2-7323-4148-8b12-3b7cd4bc863f.jpg)



# 1.7 Proceso de ensamblado y ligado # 

Si desea construir una aplicación, deberá seguir un proceso de ensamblaje donde necesitará usar varias herramientas que se utilizarán en el proceso de construcción de dicha aplicación. Se señalan tres puntos principales: la edición, la compilación y la enlazador. 
 
* Edición. - Se requiere un editor para crear el código fuente del programa. Por ejemplo, puede usar el Bloc de notas 
  
* Compilación. - Se necesita un compilador para convertir el código fuente en código objeto (lenguaje máquina). 

* Enlazador. - Finalmente, se necesita un enlazador para leer el archivo de código objeto y comprobar que el programa no contiene llamadas a procedimientos en la biblioteca enlazada, lo que da como resultado un programa ejecutable. Preparar el programa para su ejecución. 

![proceso-de-ensamblado-l](https://user-images.githubusercontent.com/111895431/218005831-3d2f099d-2917-44d3-b9f9-0539b8fe61db.jpg)

## Preparación de un programa para su ejecución. ##  
 
Primero, para preparar el programa para su ejecución, escriba el código fuente en un editor de texto. Podemos usar Notepad, NotePad++ o Sublime Text, generalmente usamos lenguaje ensamblador, en otros casos C, Python o incluso bash. Hay que tener en cuenta el dominio del idioma que utilizamos. Cuando genere un archivo, guárdelo con la extensión de archivo ".asm" para que el compilador lo reconozca como lenguaje ensamblador.
 
## Cómo compilar un programa fuente. ## 

Cuando obtenemos el código fuente de una extensión que ya está construida con la extensión .asm, si estamos seguros de que está bien escrito y sin errores, procedemos a compilarlo en el ensamblador. El ensamblaje es el proceso de interpretar el código fuente en un código objeto que consiste en lenguaje de máquina. Podemos usar cualquier compilador, en este caso usaremos MASM (Microsoft Macro Assembler). MASM reconoce archivos de tipo .asm y a partir de esta fuente MASM genera un archivo con la extensión ".obj" 
 
## Ejecución del programa. ## 

Una vez que se compila el código objeto, los archivos .obj generados por el compilador deben vincularse y agregarse a las llamadas a procedimientos (si corresponde). Estos archivos .obj se generan como programas ejecutables con la extensión ".exe" o ".com" en otros casos 

## Caracteristicas del Proceso de Ensamblado y ligado. ## 

1. El programa utiliza un editor de texto para crear un archivo de texto ASCII, conocido como archivo de código fuente.

1. El ensamblador lee el archivo de código fuete y produce un archivo de código objeto, una traducción del programa a lenguaje máquina. De manera opcional, produce un archivo de listado. Si ocurre un error, el programador debe regresar al paso 1 y corregir el programa.
  
1. El enlazador lee el archivo de código objeto y verifica si el programa contiene alguna llamada a los procedimientos en una biblioteca de enlace. El enlazador copia cualquier procedimiento requerido de la biblioteca de enlace, lo combina con el archivo de código objeto y produce el archivo ejecutable. De manera opcional, el enlazador puede producir un archivo de mapa.

1. La herramienta cargador (loader) del sistema operativo lee el archivo ejecutable y lo carga en memoria, y bifurca la CPU hacia la dirección inicial del programa, para que éste empiece a ejecutarse.

# 1.8 Desplegado de Mensajes en el monitor # 

Para poder desplegar los mensajes en lenguaje ensamblador es preciso conocer primero la estructura del lenguaje ensamblador, la cual es:

* Palabras reservadas:
   * PAGE: designa el número máximo de líneas para listar en una página y el número máximo de caracteres en una línea.
   * TITLE: para hacer que un título en un programa se imprima en la línea 2 de cada página en el listado del programa.
   * SEGMENTS Y ENDS
   * ASSUME
* Identificadores: nombre que se le da a algunos elementos del programa.
* Operación.
* Operando.

 Todos los gráficos y el texto que se muestran en el monitor se escriben en la RAM de visualización de video, para después enviarlos al monitor mediante el controlador de video. El controlador de video es en sí un microprocesador de propósito especial, que libera a la CPU principal del trabajo de controlar el hardware de video.

 Un monitor de pantalla de cristal líquido (LCD) digital directo recibe un flujo de bits digitales directamente desde el controlador de video, y no requiere del barrido de trama.

![1 8li](https://user-images.githubusercontent.com/111895431/217998981-755f5392-dbc5-4a01-93b8-99cefd26bb0a.jpg)

