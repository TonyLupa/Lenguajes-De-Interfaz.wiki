#  2.1 Ensamblador (y ligador) a utilizar #
Aunque todos los ensambladores realizan básicamente las mismas tareas, podemos clasificarlos de acuerdo a características. Así podemos clasificarlos en: Ensambladores Cruzados (Cross-Assembler). Se denominan así los ensambladores que se utilizan en una computadora que posee un procesador diferente al que tendrán las computadoras donde va a ejecutarse el programa objeto producido. El empleo de este tipo de traductores permite aprovechar el soporte de medios físicos (discos, impresoras, pantallas, etc.), y de programación que ofrecen las máquinas potentes para desarrollar programas que luego los van a ejecutar sistemas muy especializados en determinados tipos de tareas. Ensambladores Residentes. Son aquellos que permanecen en la memoria principal de la computadora y cargan, para su ejecución, al programa objeto producido. Este tipo de ensamblador tiene la ventaja de que se puede comprobar inmediatamente el programa sin necesidad de transportarlo de un lugar a otro, como se hacía en cross-assembler, y sin necesidad de programas simuladores.+


Sin embargo, puede presentar problemas de espacio de memoria, ya que el traductor ocupa espacio que no puede ser utilizado por el programador. Asimismo, también ocupará memoria el programa fuente y el programa objeto. Esto obliga a tener un espacio de memoria relativamente amplio. Es el indicado para desarrollos de pequeños sistemas de control y sencillos automatismo empleando microprocesadores. La ventaja de estos ensambladores es que permiten ejecutar inmediatamente el programa; la desventaja es que deben mantenerse en la memoria principal tanto el ensamblador como el programa fuente y el programa objeto.

Macroensambladores. Son ensambladores que permiten el uso de macroinstrucciones (macros). Debido a su potencia, normalmente son programas robustos que no permanecen en memoria una vez generado el programa objeto. Puede variar la complejidad de los mismos, dependiendo de las posibilidades de definición y manipulación de las macroinstrucciones, pero normalmente son programas bastantes complejos, por lo que suelen ser ensambladores residentes.

Microensambladores. Generalmente, los procesadores utilizados en las computadoras tienen un repertorio fijo de instrucciones, es decir, que el intérprete de las mismas interpretaba de igual forma un determinado código de operación. El programa que indica al intérprete de instrucciones de la UCP cómo debe actuar se denomina microprograma. El programa que ayuda a realizar esta microprograma se llama microensamblador. Existen procesadores que permiten la modificación de sus microprogramas, para lo cual se utilizan microensambladores. Ensambladores de una fase. Estos ensambladores leen una línea del programa fuente y la traducen directamente para producir una instrucción en lenguaje máquina o la ejecuta si se trata de una pseudoinstrucción. También va construyendo la tabla de símbolos a medida que van apareciendo las definiciones de variables, etiquetas, etc. Debido a su forma de traducción, estos ensambladores obligan a definir los símbolos antes de ser empleados para que, cuando aparezca una referencia a un determinado símbolo en una instrucción, se conozca la dirección de dicho símbolo y se pueda traducir de forma correcta. Estos ensambladores son sencillos, baratos y ocupan poco espacio, pero tiene el inconveniente indicado. Ensambladores de dos fases. Los ensambladores de dos fases se denominan así debido a que realizan la traducción en dos etapas. En la primera fase, leen el programa fuente y construyen una tabla de símbolos; de esta manera, en la segunda fase, vuelven a leer el programa fuente y pueden ir traduciendo totalmente, puesto que conocen la totalidad de los símbolos utilizados y las posiciones que se les ha asignado. Estos ensambladores son los más utilizados en la actualidad. 

![image](https://user-images.githubusercontent.com/111895431/221326449-fbfb5de0-eb0a-48ca-b786-bd4d2b9df168.png)

# 2.2 Ciclos numéricos # 

La arquitectura de los procesadores x86 obliga al uso de segmentos de memoria
para manejar la información, el tamaño de estos segmentos es de 64kb.

La razón de ser de estos segmentos es que, considerando que el tamaño máximo
de un número que puede manejar el procesador esta dado por una palabra de 16
bits o registro, no sería posible accesar a más de 65536 localidades de memoria
utilizando uno solo de estos registros, ahora, si se divide la memoria de la pc en
grupos o segmentos, cada uno de 65536 localidades, y utilizamos una dirección
en un registro exclusivo para localizar cada segmento, y entonces cada dirección
de una casilla específica la formamos con dos registros, nos es posible accesar a
una cantidad de 4294967296 bytes de memoria, lo cual es, en la actualidad, más
memoria de la que veremos instalada en una PC.

Para que el ensamblador pueda manejar los datos es necesario que cada dato o
instrucción se encuentren localizados en el área que corresponde a sus
respectivos segmentos. El ensamblador accesa a esta información tomando en
cuenta la localización del segmento, dada por los registros DS, ES, SS y CS, y
dentro de dicho registro la dirección del dato específico.

Como en cualquier otro lenguaje de programación, hay ocasiones en las que es necesario hacer que el programa no siga una secuencia lineal, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa, es para esto que se utilizan los ciclos.
Existen 5 tipos de ciclos predefinidos en ensamblador, aunque también se pueden crear ciclos personalizados por medio de instrucciones de salto las cuales se verán en la sección 2.6 de este manual.
Los ciclos predefinidos de ensamblador son los siguientes:

* LOOP:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.
Ejemplo:
mov cx,25 :    Número de veces que se repetirá el ciclo, en este caso 25.
ciclo:  Etiqueta que se utilizará como referencia para el ciclo loop.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loop:  Ciclo loop que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero.
* LOOPE:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.
Ejemplo:
ciclo: Etiqueta que se utilizará como referencia para el ciclo loope.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loope: Ciclo loope que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a uno.


* LOOPNE:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loope.
Ejemplo:
ciclo: Etiqueta que se utilizará como referencia para el ciclo loopne.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loopne: Ciclo loopne que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a cero.
* LOOPZ:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.
Ejemplo:
ciclo: Etiqueta que se utilizará como referencia para el ciclo loopz.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loopz: Ciclo loopz que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a uno.
* LOOPNZ:
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loopz.

# 2.3 Captura básica de cadenas # 

Dentro del lenguaje ensamblador no existe el tipo de dato cadena (string en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.
El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:
* **MOVSB:**
Mueve un byte desde una localidad de memoria hasta otra.
* **MOVSW:**
Mueve una palabra desde una localidad de memoria hasta otra.
* **LODSB:**
Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.
* **LODSW:**
Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.

![image](https://user-images.githubusercontent.com/111895431/221326981-dc2577f6-ad20-4a3d-9445-ef99f22f0c23.png)


# 2.4 Comparación y prueba # 

La instrucción CMP pro lo común es utilizada para comparar dos campos de datos, uno de los cuales están contenidos en un registro. El formato general para CMP es:| [etiqueta:] | CMP | {registro/memoria}, {registro/memoria/inmediato}

Observe que la operación compara el primer operando con el segundo; por ejemplo, el valor del primer operando es mayor que, igual o menor que el valor del segundo operando?

La instrucción CMPS compara el contenido de una localidad de memoria (direccionada por DS:SI). Dependiendo de la bandera de dirección, CMPS incrementa o disminuye también losregistros SI y DI en 1 para bytes, en 2 para palabras y en 4 para palabras dobles. La operación establece las banderas AF, CF, OF, PF, SF y ZF. 

Cuando se combinan con un prefijo REP y una longitud en el CX, de manera sucesiva CMPS puede comparar cadenas de cualquier longitud. 

Pero observe que CMPS proporciona una comparación alfanumérica, esto es, una comparación de acuerdo a con los valores ASCII. Considere la comparación de dos cadenas que contienen JEAN y JOAN. 

Algunas derivaciones de CMPS son las siguientes: 
* CMPSB. Compara bytes 
* CMPSD. Compara palabras dobles
* CMPSW. Compara palabras

![image](https://user-images.githubusercontent.com/111895431/221327490-a9927747-a0a8-46a8-bced-30380bedf7be.png)

# 2.5 Salto # 

Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: condicionales e incondicionales.

**Saltos Incondicionales:**

Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

También se puede contar como un salto incondicional la instrucción CALL, la cual llama una procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inicio la llamada a procedimiento, pero eso se ve con más detalle en la sección 3.1.

**Ejemplo:**

Salto: Etiqueta a la que se hará referencia para el salto incondicional.
JMP Salto: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto.

**Saltos Condicionales:**

Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto, los saltos condicionales son los siguientes:

*  **JA (Jump if Above):**

Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).

* **JAE (Jump if Above or Equal):**

Salta cuando el valor es superior o igual, su condición es equivalente al salto JNB (Jump if Not Below).

* **JB (Jump if Below):**

Salta cuando el valor es menor, su condición es equivalente al salto JNAE (Jump if Not Above or Equal).

* **JBE (Jump if Below or Equal):**

Salta cuando el valor es menor o igual, su condición es equivalente al salto JNA (Jump if Not Above).

* **JE (Jump if Equal):**

Salta cuando el valor es igual.

* **JZ (Jump if Zero):**

Salta cuando el valor es cero.

* **JNE (Jump if Not Equal):**

Salta cuando el valor no es igual.

* **JNZ (Jump if Not Zero):**

Salta cuando el valor no es cero.

* **JG (Jump if Greater):**

Salta cuando el valor es mayor, su condición es equivalente al salto JNLE (Jump if Not Less or Equal).

* **JGE (Jump if Greater or Equal):**

Salta cuando el valor es mayor o igual, su condición es equivalente al salto JNL (Jump if Not Less).

* **JL (Jump if Less):**

Salta cuando el valor es menor, su condición es equivalente al salto JNGE (Jump if Not Greater or Equal).

* **JLE (Jump if Less or Equal):**

Salta cuando el valor es menor o igual, su condición es equivalente al salto JNG (Jump if Not Greater).

**Ejemplo:**

* Salto:  Etiqueta a la que se hará referencia para el salto condicional.
* CMP al, bl: Comparación entre el valor almacenado en al y el almacenado en bl.
* JG Salto: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto si el valor de al es mayor al de bl

![image](https://user-images.githubusercontent.com/111895431/221327889-6af38a5b-551c-4aa7-82ae-94557815c97f.png)

# 2.6 Ciclos condicionales #  
Dentro de la programación existen ocasiones en la que es necesario ejecutar una misma instrucción un cierto número de veces, el cual no siempre es conocido por el programador o puede cambiar durante la ejecución del programa, para lo que existen los ciclos condicionales, los cuales una vez se cumpla la condición que tienen establecida, dejaran de ejecutarse como ciclo y permitirán que el programa continúe con su flujo normal.
En ensamblador no existen de forma predefinida estos ciclos, pero pueden crearse haciendo uso de los saltos incondicionales, generando ciclos que se repetirán hasta que se cumpla la condición definida por el programador.

* **LOOP etiqueta**

La instrucción loop decrementa CX en 1, y transfiere el flujo del programa a la etiqueta dada como operando si CX es diferente a 1.

* **Instrucción LOOPE**

Propósito: Generar un ciclo en el programa considerando el estado de ZF

* **LOOPE etiqueta**

Esta instrucción decrementa CX en 1. Si CX es diferente a cero y ZF es igual a 1, entonces el flujo del programa se transfiere a la etiqueta indicada como operando.

* **Instrucción LOOPNE**

Propósito: Generar un ciclo en el programa, considerando el estado de ZF

* **LOOPNE etiqueta**

Esta instrucción decrementa en uno a CX y transfiere el flujo del programa solo si ZF es diferente a 0.

# 2.7 Incremento y decremento # 
En ensamblador existen dos instrucciones que cumplen con el propósito de aumentar o reducir el valor contenido dentro de un registro.

* INC:
Incrementa en uno el valor contenido dentro del registro que se le dé como parámetro.
* INC al: 
Aumenta en 1 el valor del registro al.
* DEC:
Reduce en uno el valor contenido dentro del registro que se le dé como parámetro.
* DEC al: 
Reduce en 1 el valor del registro al.

![image](https://user-images.githubusercontent.com/111895431/222640518-1c02cea7-d8fe-44a9-aaa3-d71f9d63671c.png)

# 2.8 Captura de cadenas con formato # 

El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones son las siguientes:

**MOVC:**

Esta instrucción permite transferir un carácter de una cadena.

**MOVW:**

Esta instrucción permite transferir una palabra de una cadena.

**CMPC:**

Este comando es utilizado para comparar un carácter de una cadena.

**CMPW:**

Esta instrucción es utilizada para comparar una palabra de una cadena.

**SCAC:**

Esta instrucción permite buscar un carácter de una cadena.

**SCAW:**

Esta instrucción se utiliza para buscar una palabra de una cadena.

**LODC:**

Esta instrucción permite cargar un carácter de una cadena.

**LODW:**

Esta instrucción es utilizada para cargar una palabra de una cadena.

**STOC:**

Esta instrucción permite guardar un carácter de una cadena.

**STOW:**

Esta instrucción es utilizada para guardar  una palabra de una cadena.

![image](https://user-images.githubusercontent.com/111895431/222812450-e02645f4-3f08-4f36-b64b-55ef5c8f9352.png)


# 2.9 Instrucciones aritméticas # 

* **ADC** 

Adición con acarreo. 

Sintaxis: ADC destino, fuente 
Lleva a cabo la suma de dos operandos y suma uno al resultado en caso de que la  bandera CF esté activada, esto es, en caso de que exista acarreo.  El resultado se guarda en el operando destino. 

* **ADD** 

Adición de los operandos. 

Sintaxis: ADD destino, fuente 
Suma los dos operandos y guarda el resultado en el operando destino. 

* **DIV**

División sin signo 

Sintaxis: DIV fuente 
El divisor puede ser un byte o palabra y es el operando que se le da a la instrucción.  Si el divisor es de 8 bits se toma como dividendo el registro de 16 bits AX y si el divisor es  de 16 bits se tomara como dividendo el registro par DX:AX, tomando como palabra alta  DX y como baja AX.  Si el divisor fue un byte el cociente se almacena en el registro AL y el residuo en AH, si fué 
una palabra el cociente se guarda en AX y el residuo en DX. 

* **IDIV**

División con signo 

Sintaxis: IDIV fuente Consiste basicamente en lo mismo que la instrucción DIV, solo que 
esta última realiza la operación con signo. 

* **MUL**

Multiplicación sin signo 

Sintaxis: MUL fuente El ensamblador asume que el multiplicando sera del mismo 
tamaño que el del multiplicador, por lo tanto multiplica el valor almacenado en el 
registro que se le da como operando por el que se encuentre contenido en AH si el 
multiplicador es de 8 bits o por AX si el multiplicador es de 16 bits.  Cuando se realiza una multiplicación con valores de 8 bits el resultado se almacena en el  registro AX y cuando la multiplicación es con valores de 16 bits el resultado se almacena  en el registro par DX:AX.}  

* **IMU** 

Multiplicación de dos enteros con signo. 

Sintaxis: IMUL fuente 
Este comando hace lo mismo que el anterior, solo que si toma en cuenta los signos de las 
cantidades que se multiplican.  Los resultados se guardan en los mismos registros que en la instrucción MUL. 

*  **SBB**

Sbstracción con acarreo 

Sintaxis: SBB destino, fuente 
Esta instrucción resta los operandos y resta uno al resultado si CF está activada. El 
operando fuente siempre se resta del destino.  Este tipo de substracción se utiliza cuando se trabaja con cantidades de 32 bits. 

*  **SUB**

Substracción 

Sintaxis: SUB destino, fuente 
Resta el operando fuente del destino.

![image](https://user-images.githubusercontent.com/111895431/222813257-39978a84-7ce5-4a72-b046-a49b865c47f1.png)

# 2.10 Manipulación de la pila # 

La pila es un grupo de localidades de memoria que se reservan para contar con un espacio de almacenamiento temporal cuando el programa se está ejecutando.

La pila es una estructura de datos del tipo LIFO (Last In First Out), esto quiere decir que el último dato que es introducido en ella, es el primero que saldrá al sacar datos de la pila.

Para la manipulación de la pila ensamblador cuenta con dos instrucciones especificas, las cuales son las siguientes:

**Push:**

Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila.

**Pop:**

Esta instrucción toma el último dato almacenado en la pila y lo carga al operando.

**Pop bx:**

El valor contenido en el último espacio de la pila se almacena en el registro

![image](https://user-images.githubusercontent.com/111895431/222814457-05738a74-ce27-4465-a38b-54a373a4c115.png)


# 2.11 Obtención de cadena con representación decimal # 

En este modo, los datos son proporcionados directamente como parte de la
instrucción.

Ejemplo:
Mov AX,34h ;Copia en AX el número 34h hexadecimal
Mov CX,10 ;Copia en CX el número 10 en decimal

# 2.12 Instrucciones lógicas # 

Ensamblador cuenta con un grupo de cuatro instrucciones lógicas a nivel de bit, las cuales con excepción de la primera requieren de dos operandos, estas son las siguientes:

![image](https://user-images.githubusercontent.com/111895431/224460847-e2929a12-6436-4626-bfc5-dff378f226b1.png)


**NOT:**

La instrucción NOT o negación requiere un solo operando y su función es cambiar el estado de los bits del mismo, es decir, cambiar los ceros por unos y los unos por ceros.

Ejemplo:

NOT ax  Se aplica la negación al valor del registro ax.

**AND:**

Esta instrucción también conocida como producto lógico requiere de dos operandos y su valor será igual a uno cuando los bits que se comparen ambos sean uno.

Ejemplo:

AND ax,bx  Se aplica el producto lógico a los valores de ax y bx.

**OR:**

La instrucción OR también conocida como suma lógica requiere de dos operandos y su valor será uno si alguno de los bits que compara es uno.

Ejemplo:

OR ax,bx Se aplica la suma lógica a los valores de ax y bx.

**XOR:**

La instrucción XOR o suma lógica exclusiva requiere dos operandos, los cuales se comparan y el resultado obtenido es uno cuando uno de los bits es uno y el otro cero.

Ejemplo:

XOR ax,bx  Se aplica la instrucción XOR a los valores de ax y bx.

# 2.13 Desplazamiento y rotación # 

Las instrucciones de corrimiento, que son parte de la capacidad lógica de la
computadora, pueden realizar las siguientes acciones:

* 1. Hacer referencia a un registro o dirección de memoria.
* 2. Recorre bits a la izquierda o a la derecha.
* 3. Recorre hasta 8 bits en un byte, 16 bits en una palabra y 32 bits en una palabra doble.
* 4. Corrimiento lógico (sin signo) o aritmético (con signo).

El segundo operando contiene el valor del corrimiento, que es una constante (un
valor inmediato) o una referencia al registro CL. Para los procesadores 8088/8086,
la constante inmediata solo puede ser 1; un valor de corrimiento mayor que 1 debe
estar contenido en el registro CL. Procesadores posteriores permiten constantes
de corrimiento inmediato hasta 31.

El formato general para el corrimiento es:

![image](https://user-images.githubusercontent.com/111895431/224461111-b4389ef5-0c87-4a32-870b-4ab7a81cdf81.png)

**DESPLAZAMIENTO O CORRIMIENTO DE BITS HACIA LA DERECHA.**

Los corrimientos hacia la derecha (SHR y SAR) mueven los bits hacia la derecha
en el registro designado. El bit recorrido fuera del registro mete la bandera de
acarreo. Las instrucciones de corrimiento a la derecha estipulan datos lógicos (sin
signo) o aritméticos (con signo):

![image](https://user-images.githubusercontent.com/111895431/224461151-461f22f0-b996-4891-8295-0f3a8bd218e2.png)

Las siguientes instrucciones relacionadas ilustran SHR y datos con signo:

![image](https://user-images.githubusercontent.com/111895431/224461205-2aee1b26-8454-4f47-872f-e9572f525a27.png)

El primer SHR desplaza el contenido de AL un bit hacia la derecha. El bit de mas a
la derecha es enviado a la bandera de acarreo, y el bit de mas a la izquierda se
llena con un cero. El segundo SHR desplaza tres bits más a AL. La bandera de
acarreo contiene de manera sucesiva 1, 1 y 0; además, tres bits 0 son colocados a
la izquierda del AL.

**SAR** se difiere de **SHR** en un punto importante: SAR utiliza el bit de signo para
llenar el bit vacante de más a la izquierda. De esta manera, los valores positivos y
negativos retienen sus signos. Las siguientes instrucciones relacionadas ilustran
SAR y datos con signo en los que el signo es un bit 1:

En especial, los corrimientos a la derecha son útiles para (dividir entre 2) obtener
mitades de valores y son mucho más rápidas que utilizar una operación de
división. Al terminar una operación de corrimiento, puede utilizar la instrucción JC
(Salta si hay acarreo) para examinar el bit desplazado a la bandera de acarreo. 

**DESPLAZAMIENTO O CORRIMIENTO DE BITS A LA IZQUIERDA.**

Los corrimientos hacia la izquierda (SHL y SAL) mueven los bits a la izquierda, en
el registro designado. SHL y SAL son idénticos en su operación. El bit desplazado
fuera del registro ingresa a la bandera de acarreo. Las instrucciones de
corrimiento hacia la izquierda estipulan datos lógicos (sin signo) y aritméticos (con
signo):

SHL: Desplazamiento lógico a la izquierda SAL: Desplazamiento aritmético a la
izquierda 

![image](https://user-images.githubusercontent.com/111895431/224461245-b168eb90-f1e9-487d-b6bd-66699577ab55.png)

**ROTACION DE BITS (DESPLAZAMIENTO CIRCULAR)**

Las instrucciones de rotación, que son parte de la capacidad lógica de la
computadora, pueden realizar las siguientes acciones:

* 1. Hacer referencia a un byte o a una palabra.
* 2. Hacer referencia a un registro o a memoria.
* 3. Realizar rotación a la derecha o a la izquierda. El bit que es desplazado fuera llena el espacio vacante en la memoria o registro y también se copia en la bandera de acarreo.
* 4. Realizar rotación hasta 8 bits en un byte, 16 bits en una palabra y 32 bits en una palabra doble.
* 5. Realizar rotación lógica (sin signo) o aritmética (con signo).

El segundo operando contiene un valor de rotación, el cual es una constante (un
valor inmediato) o una referencia al registro CL. Para los procesadores 8088/8086,
la constante inmediata solo puede ser 1; un valor de rotación mayor que 1 debe
estar contenido en el registro CL. Procesadores posteriores permiten constantes
inmediatas hasta el 31. El formato general para la rotación es:

**ROTACIÓN A LA IZQUIERDA DE BITS**

Las rotaciones a la izquierda (ROL y RCL) desplazan a la izquierda los bits del
registro designado. Las instrucciones de rotación a la izquierda estipulan datos
lógicos (sin signo) y aritméticos (con signo): 

![image](https://user-images.githubusercontent.com/111895431/224461364-7418b91e-2ead-4c4a-a655-ed8d0fc5cecc.png)


# 2.14 Obtención de una cadena con la representación hexadecimal # 

La conversión entre numeración binaria y hexadecimal es sencilla. Lo primero que
se hace para una conversión de un número binario a hexadecimal es dividirlo en
grupos de 4 bits, empezando de derecha a izquierda. En caso de que el último
grupo (el que quede más a la izquierda) sea menor de 4 bits se rellenan los
faltantes con ceros.

Tomando como ejemplo el número binario 101011 lo dividimos en grupos de 4 bits
y nos queda:

10; 1011

Rellenando con ceros el último grupo (el de la izquierda):

0010; 1011

después tomamos cada grupo como un número independiente y consideramos su
valor en decimal:

0010 = 2; 1011 = 11

Pero como no podemos representar este número hexadecimal como 211 porqué
sería un error, tenemos que sustituir todos los valores mayores a 9 por su
respectiva representación en hexadecimal, con lo que obtenemos:

2BH (Donde la H representa la base hexadecimal)

Para convertir un número de hexadecimal a binario solo es necesario invertir estos
pasos: se toma el primer dígito hexadecimal y se convierte a binario, y luego el
segundo, y así sucesivamente hasta completar el número. 

# 2.15 Captura y almacenamiento de datos numéricos # 

Esta representación esta basada en la notación científica, esto es, representar un
número en dos partes: su mantisa y su exponente.
Poniendo como ejemplo el número 1234000, podemos representarlo como
1.123*10^6, en esta última notación el exponente nos indica el número de
espacios que hay que mover el espacio hacia la derecha para obtener el resultado
original.

En caso de que el exponente fuera negativo nos estaría indicando el número de
espacios que hay que recorrer el punto decimal hacia la izquierda para obtener el
original.

Proceso de creación de un programa
Para la creación de un programa es necesario seguir cinco pasos: diseño del
algoritmo, codificación del mismo, su traducción a lenguaje máquina, la prueba del
programa y la depuración.

En la etapa de diseño se plantea el problema a resolver y se propone la mejor
solución, creando diagramas esquemáticos útilizados para el mejor planteamiento
de la solución.

La codificación del programa consiste en escribir el programa en algún lenguaje de
programación; en este caso específico en ensamblador, tomando como base la
solución propuesta en el paso anterior.

La traducción al lenguaje máquina es la creación del programa objeto, esto es, el
programa escrito como una secuencia de ceros y unos que pueda ser interpretado
por el procesador.

La prueba del programa consiste en verificar que el programa funcione sin errores,
o sea, que haga lo que tiene que hacer. 

# 2.16 Operaciones básicas sobre archivos de disco # 

Servicios de la interrupción 16h para manejo del teclado.

**Función 00h.** Lee un carácter. Esta función maneja las teclas del teclado de 83
teclas, pero no acepta entrada de las teclas adicionales en el teclado ampliado de
101 teclas. Retorna en al el carácter, ah el código de rastreo si al=0 es una tecla
de función extendida.

* **Función 01h.** Determina si un carácter esta presente.

* **Función 02h.** Regresa el estado actual de las teclas shift.

* **Función 10h.** Lectura de un carácter del teclado.

* **Función 11h.** Determina si esta presente un carácter.

* **MOVS.** Mueve un byte, palabra o palabra doble desde una localidad en memoria direccionada por SI a otra localidad direccionada por DI.
* **LODS.** Carga desde una localidad de memoria direccionada por SI un byte en AL, una palabra en AX o una palabra doble en EAX.
* **STOS.** Almacena el contenido de los registros AL, AX, o EAX en la memoria direccionada por SI.
* **CMPS.** Compara localidades de memoria de un byte, palabra o palabra doble direccionadas por SI, DI.
* **SCAS.** Compara el contenido de AL, AX o EAX con el contenido de una localidad de memoria direccionada por SI.
