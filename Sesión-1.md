Sesion 1:

- Presentacion de la materia

- Rubrica

- Dinamica de clase

Explicación: 

El primer día de clase, el profesor se presentó y brindó una introducción completa a su materia, explicó detalladamente la estructura del curso, incluyendo la forma en que se llevarían a cabo las clases, en particular, destacó el uso de dos herramientas importantes: Discord y la plataforma GitHub. Estas serían las principales vías de comunicación y entrega de trabajos, proyectos y materiales de clase a lo largo del semestre. Además, proporcionó información sobre cómo se organizarían las evaluaciones y cualquier otra dinámica relevante para el desarrollo del curso.


Sesion 2:

- Hardware y software 
- Partes de una computadora (Enlistas las parte de una computadora, hardware, software, perifericos, entrada y salida, etc …)
- Concepto de workstation (Agregas la definicion de workstation)
- Concepto de servidor (Agregas la definicion de servidor)
- Muestra de la raspberry pi, sniffercat, huntercat
- Definicion de lo que es una computadora (Degines una computadora en tus propias palabras o lo que hayas entendido)

   # Hardware y software 

- Conceptos

Hardware:

El hardware se refiere a los componentes físicos y tangibles de una computadora o dispositivo electrónico, estos componentes incluyen la unidad central de procesamiento (CPU), la memoria RAM, el disco duro, la tarjeta madre, la pantalla, el teclado, el ratón y cualquier otro dispositivo físico que forma parte de la estructura física de un sistema informático, el hardware es responsable de ejecutar tareas y procesar datos, y su funcionamiento está determinado por la interacción de sus componentes físicos.

Software:

El software es un conjunto de programas, aplicaciones y datos que proporcionan instrucciones a la computadora o dispositivo electrónico para que realice tareas específicas.

   # Partes de una computadora 

**Hardware**:

CPU (Unidad Central de Procesamiento): El cerebro de la computadora que ejecuta instrucciones y realiza cálculos.
Memoria RAM (Memoria de Acceso Aleatorio): Almacena temporalmente datos y programas en uso.
Disco Duro (HDD) / Unidad de Estado Sólido (SSD): Almacena datos y programas de forma permanente.
Tarjeta Madre (Placa Base): Conecta todos los componentes de hardware y permite la comunicación entre ellos.
GPU (Unidad de Procesamiento de Gráficos): Procesa gráficos y es esencial para la visualización en pantalla.


**Software**:

Sistema Operativo: Controla y administra el hardware, permitiendo que los programas se ejecuten. Ejemplos: Windows, macOS, Linux.
Software de Aplicación: Programas específicos para realizar tareas, como navegadores web, procesadores de texto, software de diseño gráfico, etc.

**Periféricos**:

Teclado: Permite la entrada de datos y comandos mediante la pulsación de teclas.
Ratón o Mouse: Dispositivo de entrada que permite el control del cursor en la pantalla.
Monitor: Muestra la información visual en la pantalla.
Impresora: Produce copias físicas de documentos y gráficos.
Altavoces y Auriculares: Proporcionan salida de audio para sonido y música.
Unidad de CD/DVD: Lee o escribe discos ópticos, como CD y DVD.


**Entrada y Salida**:

Dispositivos de Entrada: Incluyen teclados, ratones, cámaras web y micrófonos que ingresan datos o señales a la computadora.
Dispositivos de Salida: Incluyen monitores, impresoras y altavoces que presentan información o producen resultados.
Puertos de Conexión: Interfaces físicas (como USB, HDMI, Ethernet) que permiten la conexión de periféricos y dispositivos externos.
Dispositivos de Almacenamiento Externo: Incluyen unidades flash USB, discos duros externos y tarjetas de memoria utilizados para almacenar datos fuera de la computadora.


   # Concepto de workstation 

Es una categoría de computadora diseñada y configurada específicamente para realizar tareas de alto rendimiento y aplicaciones especializadas que requieren un poder de procesamiento significativo y una capacidad gráfica avanzada

   # Concepto de servidor

Un servidor es una computadora o sistema informático dedicado que proporciona servicios, recursos o datos a otras computadoras, conocidas como "clientes", a través de una red 

   # Muestra de la raspberry pi, sniffercat, huntercat

Se mostro en clases*

   # Definicion de lo que es una computadora 

Una computadora es una máquina electrónica capaz de procesar información y realizar una amplia variedad de tareas mediante la ejecución de programas y algoritmos, funciona mediante la entrada de datos, que pueden ser instrucciones o información, procesa estos datos de acuerdo con las reglas y directrices predefinidas (software), y produce resultados en forma de datos de salida o acciones.

Sesion 3:

- Sistema numerico binario 
- Sistema numerico decimal 
- Conversion binario decimal 
- Conversion decimal a binario 
- ¿Qué es una palabra en el CPU?



   # Sistema numerico binario 

El sistema binario es un sistema de numeración con solo dos dígitos, 0 y 1, se utiliza en electrónica y computación para representar datos en formato de encendido/apagado o verdadero/falso, cada posición en un número binario representa una potencia de 2.

   # Sistema numerico decimal 

El sistema decimal es el sistema de numeración que usamos en la vida cotidiana, se compone de diez dígitos: 0 al 9, cada posición en un número decimal representa una potencia de 10

   # Conversion binario decimal 


La conversión de binario a decimal implica tomar un número binario (compuesto por 0 y 1) y convertirlo a su equivalente en el sistema decimal (compuesto por 0 al 9), para hacerlo, se multiplica cada dígito binario por una potencia de 2 y se suma el resultado de todas las multiplicaciones para obtener el valor decimal correspondiente.


   # Conversion decimal a binario 

División Sucesiva por 2, repetición, ordenar los Residuos, ceros a la Izquierda

   # ¿Qué es una palabra en el CPU?

Es el tamaño de datos que puede procesar en una única operación, y su tamaño es un aspecto clave en el diseño y rendimiento de la CPU.

  
Sesion 4:

- Introduccion rapida a Python3
   -  Asignacion
   - Control de flujo
   - Manejo de datos
   - Funciones
- Lenguajes de programacion compilados e interpretado


   # Crear un crear un script en python que convierta de decimal a binario.

Script

decimal=int(input())
resultado=""
cociente= decimal 
while cociente !=1:
  
    residuo= cociente  %2
    
    cociente = cociente //2
    
    resultado =resultado+ str (residuo)

resultado = resultado + str(cociente)
resultado=resultado[::-1]
print (resultado)

![IMG_20230828_103635327](https://github.com/ErickAntonio2/Portafolio_de_tareas/assets/142247479/a2cc9b40-db9f-400b-b2a6-87b21bf8e716)










