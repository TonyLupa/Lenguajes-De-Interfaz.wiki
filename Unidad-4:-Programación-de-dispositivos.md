# 4.1 El buffer de video en modo texto.
Un buffer (o búfer en español) es un espacio de memoria dedicado al almacenamiento temporal de información, en el cual se guardan datos durante el tiempo de espera antes de ser procesados. El ejemplo más común de un buffer es el streaming, que es la ejecución de audio o video sin descargarlo a la computadora o dispositivo en el que se quiere utilizar, ya que de no utilizar un búfer de video la posibilidad de que se corte la reproducción por un problema en el ancho de banda es mayor.

El modo texto es un modo de video en el cual el contenido de la pantalla se representa por medio de caracteres en vez de pixeles individuales. La pantalla se muestra como un plano el cual contiene celdas de caracteres, cada una de las cuales almacena un carácter para desplegarlo. Generalmente los caracteres de los que se dispone al utilizar el modo texto son los caracteres ASCII.

El uso del modo texto se extendió mayormente durante los 70’s cuando las terminales de texto orientados a video empezaron a extenderse  volverse el estándar.

El uso del modo texto respecto al grafico permite un menor consumo de memoria, una manipulación de pantalla más rápida y requisitos de ancho de banda menores en uso remoto, aunque tiene la desventaja de que solo puede desplegar los caracteres predefinidos que posee, lo que es el mayor limitante para su uso.

Ensamblador utiliza el modo texto para desplegar en pantalla, por lo que aunque puede ser muy eficiente para el manejo de recursos, no puede tener interfaces amigables con el usuario.

# 4.2 Acceso a discos en lenguaje ensamblador.
El acceso a discos desde ensamblador es complejo y requiere que se entiendan varios conceptos para poder utilizarlo.

El primero es que para poder escribir o leer desde un disco, se tiene que realizar en bloques de bytes y no byte por byte ya que el acceso implica movimientos mecánicos del disco y que la información en él se almacena por sectores. El proceso de acceso a disco  no es llevado a cabo por la UCP, ésta solo envía comandos a la interfaz que maneja la unidad de disco, la cual se encarga de leer o escribir información del área de acceso directo a memoria o DMA (Direct Memory Access), la cual es un espacio de memoria especial para estos procesos.

El segundo concepto importante es cómo está constituido un disco de almacenamiento. Los discos están conformados físicamente por discos a los que se les denomina caras, los cuales estan divididos en anillos concéntricos a los cuales se les denomina pistas (track) y está dividido en un numero determinado de sectores, los cuales son divisiones de las pistas, ver Figura 4.2.1.

![image](https://github.com/TonyLupa/Lenguajes-De-Interfaz/assets/111895431/869f5a87-fc06-4ffb-bbc5-6831b2bdf7f6)


En las siguientes páginas se presentan tres formas de utilizar el acceso a discos, siendo la primera lectura, la segunda escritura y la tercera calcular espacio libre en un disco.

**AbsoluteRead:**

Transfiere el contenido de uno o mas sectores del disco al buffer especificado, accesando directamente a los sectores lógicos. En caso de error, se enciende el bit de acarreo y AX contiene el código de error.

_AbsoluteRead PROC NEAR

ARG Buffer:DWORD,
Start:WORD,NumSect:WORD,
Drive:BYTE= ArgLen                         →          Inicializar búfer.

push bp                                               →           Almacenar en pila.

mov bp,sp                                           →          Almacenar valor bp.

push bx                                                 →          Permitir acceso a  los argumentos.

push cx                                                →           Salvar registros.

push dx                                                →           Salvar registros.

push ds                                                →           Salvar registros.

mov al,Drive                                        →           Mover valor de Drive a al.

mov cx,NumSect                                →        Mover valor de NumSect a cx.

mov dx,Start                                      →          Mover valor de Start a dx.

lds bx,Buffer                                      →           Preparar para lectura.

int 25h                                                 →          Ejecutar Interrupción 25h para lectura absoluta.

pop bx                                                  →           Quitar de la pila valor de bx.

pop ds                                                   →          Quitar de la pila valor de ds.

pop dx                                                  →           Recuperar registros.

pop cx                                                 →          Recuperar registros.

pop bx                                                →          Recuperar registros

pop bp                                                →           Recuperar registros.

ret ArgLen                                        →           Directiva de retorno.

_AbsoluteRead ENDP                     →          Fin del procedimiento _AbsoluteRead

 

**_AbsoluteWrite:**

Transfiere el contenido del búfer especificado a uno o más sectores de disco, accesando directamente a los sectores lógicos. En caso de error, se enciende el bit de acarreo y AX contiene el código de error.

_AbsoluteWrite PROC NEAR

ARG Buffer:DWORD,Start:WORD,NumSect:WORD,Drive:BYTE= ArgLen    à           Inicializar búfer.

push bp                                 →          Almacenar en pila.

mov bp,sp                                           →          Almacenar valor bp.

push bx                                               →           Permitir acceso a                                                                                                                                                              los argumentos.

push cx                                                 →         Salvar registros.

push dx                                                 →          Salvar registros.

push ds                                                 →           Salvar registros.

mov al,Drive                                       →          Mover valor de Drive a al.

mov cx,NumSect                               →          Mover valor de NumSect a cx.

mov dx,Start                                       →          Mover valor de Start a dx.

lds bx,Buffer                                       →          Preparar para escritura

int 26h                                                   →          Ejecutar Interrupción 26h para escritura absoluta.

pop bx                                                   →          Quitar de la pila valor de bx.

pop ds                                                   →          Quitar de la pila valor de ds.

pop dx                                                   →          Recuperar registros.

pop cx                                                   →           Recuperar registros.

pop bx                                                   →          Recuperar registros

pop bp                                                   →          Recuperar registros.

ret ArgLen                                           →           Directiva de retorno.

_AbsoluteWrite ENDP                     →          Fin del procedimiento _AbsoluteWrite

 

**_FreeDiskSpace:**

Devuelve en DX:AX el espacio libre en disco, expresado en Kilobytes. En caso de error, se enciende el bit de acarreo.

_FreeDiskSpace PROC NEAR

ARG Drive:BYTE= ArgLen                               →           Inicializar.

push bp                                                              →           Mover bp a pila.

mov bp,sp                                                           →          Salvar bp.

push bx                                                                 →          Permitir acceso a los argumentos.

push cx                                                                 →          Salvar registros.

mov ah,36h                                                         →           Cargar servicio 36h al registro ah.

mov dl,Drive                                                       →           Preparar para ejecución.

int 21h                                                                 →           Ejecutar servicio 36h de la interrupción 21h.

mul cx                                                                   →           Multiplicar por el valor en cx.

mov cx,1024                                                       →          Asignar 1024 a cx.

div cx                                                                     →         Dividir entre cx para obtener el resultado en Kb.

mul bx                                                                   →          Obtener espacio libre.

pop cx                                                                   →           Quitar cx de la pila.

pop bx                                                                   →          Recuperar registros.

pop bp                                                                 →           Recuperar registros.

ret ArgLen                                                           →          Directiva de retorno.

_FreeDiskSpace                                                 →          Fin del procedimiento.







# 4.3 Programación del puerto serial.
En lenguaje ensamblador se puede utilizar el puerto serial para el intercambio de datos, para lograrlo, se puede acudir a la interrupción 14H de la ROM-BIOS para configurar, leer, escribir o simplemente para conocer el estado del puerto; cada una de estas cuatro opciones es un servicio de la interrupción, y se seleccionan a través del registro AH, como se ve en la tabla 4.3.1.

![image](https://github.com/TonyLupa/Lenguajes-De-Interfaz/assets/111895431/8ad1441c-bacf-4876-808e-feea9d0b3521)

En todos los casos, el registro DX debe contener el número del puerto serie; el primero de ellos, COM1 se especifica como 00h.

Para configurar o inicializar el puerto serie, bastará con utilizar el servicio 00 de la interrupción, colocando en el registro AL los valores equivalentes a los parámetros, como se puede observar en las tablas 4.3.2 a 4.3.6. Con éste método es posible obtener frecuencias de transmisión que van desde los 110 hasta los 9600 baudios.

![image](https://github.com/TonyLupa/Lenguajes-De-Interfaz/assets/111895431/ca5edaa7-9789-4a4f-a701-e982f1e0a24c)
 

 

Para utilizar correctamente el puerto serial, es necesario conocer el significado de cada uno de sus bits, los cuales se pueden ver en la figura 4.3.1.

![image](https://github.com/TonyLupa/Lenguajes-De-Interfaz/assets/111895431/4fcfdce8-fa7f-4f2d-aa54-98afee23bdd1)


# 4.4 Programación del puerto paralelo.
Es necesario saber que antes de utilizarlo, que el puerto paralelo se compone de los siguientes tipos de pines:
De estado:

Dan información al sistema al igual que el de control.

**De datos:**

Que son los más importantes, ya que por estos sale información crucial, la cual es la que se utiliza para mostrar las salidas de datos.

Cada uno de los pines del puerto paralelo cuenta con un identificador y una función como se puede ver en la figura 4.4.1.

![image](https://github.com/TonyLupa/Lenguajes-De-Interfaz/assets/111895431/456e7a0c-c906-4a53-be8c-9801b9e8328d)

En lenguaje ensamblador, se puede leer un dato del puerto mediante la instrucción IN ó escribir un dato en el puerto con la instrucción OUT ,  en ambos casos el registro AL debe participar activamente en la instrucción, bien sea como fuente (en operaciones de escritura) o destino (en operaciones de lectura) del dato, como en los siguientes casos:

out DX, AL          →         Lleva al puerto DX el contenido del registro AL

in   AL,DX           →            Lleva al registro AL, el contenido del puerto DX

Otra, exigencia, es que el número del puerto sobre el que se va a realizar la transferencia de datos debe estar señalado por el registro DX, a excepción de los casos en los cuales el número del puerto es inferior a 255 (FFh), en cuyo caso la instrucción que lee o escribe puede señalar directamente el puerto.

La utilización del puerto paralelo en lenguaje ensamblador en comparación con otras opciones de entrada y salida de datos es la más sencilla.

# 4.5 Programación hibrida.
La programación hibrida consiste en mezclar lenguaje ensamblador con lenguajes de alto nivel, creando programas que aprovechen las ventajas de cada uno de estos, con el fin de que sean mas rápidos y eficientes.

Para el siguiente ejemplo se utilizara lenguaje ensamblador y Turbo Pascal, el cual tiene compatibilidad directa con Turbo Ensamblador.

Turbo Pascal permite escribir procedimientos y funciones en código ensamblador e incluirlas como parte de programas escritos en Pascal, para lo cual utiliza dos palabras reservadas: Assembler y Asm.

Assembler permite indicarle a Turbo Pascal que la rutina o procedimiento que se está escribiendo está escrita en código ensamblador.

Ejemplo:

Procedure Limpia_Pantalla;                        →             Declaracion del procedimiento en Pascal.

Assembler;                                                        →             Instrucción que indica que el código estará escrito                                                                                            en ensamblador.

AsmMov AX,0600h                                          →            Mover 0600h al registro AX.

Int 10h                                                                →             Iniciar servicio 06h de la interrupción 10h, es decir,                                                                                           limpiar pantalla.

End                                                                      →            Fin del procedimiento.

El código del ejemplo anterior está escrito para Turbo Pascal, a pesar de que parece ser un programa de ensamblador.

# 4.6 Programación del puerto USB.
El Bus Universal en Serie o USB por sus siglas en inglés, es un bus estándar industrial que define los cables, conectores y protocolos utilizados en bus para conectar, comunicar y proveer de alimentación eléctrica a dispositivos y periféricos.

Fue creado por las empresas que buscaban unificar la forma de conectar periféricos a los equipos, y aunque su versión 1.0 se publicó en 1996, no fue sino hasta 1998 con la especificación 1.1 que se comenzó a utilizar de forma masiva.

La utilización del puerto USB en ensamblador es con los objetivos principales de reorientar la utilización de los periféricos para que tengan mejor rendimiento y utilizar al máximo sus capacidades, así como poder crear nuevos periféricos.
 