# Sesion 1:

- Presentacion de la materia

- Rubrica

- Dinamica de clase

Explicación: 

El primer día de clase, el profesor se presentó y brindó una introducción completa a su materia, explicó detalladamente la estructura del curso, incluyendo la forma en que se llevarían a cabo las clases, en particular, destacó el uso de dos herramientas importantes: Discord y la plataforma GitHub. Estas serían las principales vías de comunicación y entrega de trabajos, proyectos y materiales de clase a lo largo del semestre. Además, proporcionó información sobre cómo se organizarían las evaluaciones y cualquier otra dinámica relevante para el desarrollo del curso.


# Sesion 2:

- Hardware y software 
- Partes de una computadora (Enlistas las parte de una computadora, hardware, software, perifericos, entrada y salida, etc …)
- Concepto de workstation (Agregas la definicion de workstation)
- Concepto de servidor (Agregas la definicion de servidor)
- Muestra de la raspberry pi, sniffercat, huntercat
- Definicion de lo que es una computadora (Degines una computadora en tus propias palabras o lo que hayas entendido)

   ## Hardware y software 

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


   ## Concepto de workstation 

Es una categoría de computadora diseñada y configurada específicamente para realizar tareas de alto rendimiento y aplicaciones especializadas que requieren un poder de procesamiento significativo y una capacidad gráfica avanzada

   ## Concepto de servidor

Un servidor es una computadora o sistema informático dedicado que proporciona servicios, recursos o datos a otras computadoras, conocidas como "clientes", a través de una red 

   ## Muestra de la raspberry pi, sniffercat, huntercat
Se mostro en clases*

   ## Definicion de lo que es una computadora 

Una computadora es una máquina electrónica capaz de procesar información y realizar una amplia variedad de tareas mediante la ejecución de programas y algoritmos, funciona mediante la entrada de datos, que pueden ser instrucciones o información, procesa estos datos de acuerdo con las reglas y directrices predefinidas (software), y produce resultados en forma de datos de salida o acciones.

# Sesion 3:

- Sistema numerico binario 
- Sistema numerico decimal 
- Conversion binario decimal 
- Conversion decimal a binario 
- ¿Qué es una palabra en el CPU?



   ## Sistema numerico binario 

El sistema binario es un sistema de numeración con solo dos dígitos, 0 y 1, se utiliza en electrónica y computación para representar datos en formato de encendido/apagado o verdadero/falso, cada posición en un número binario representa una potencia de 2.

   ## Sistema numerico decimal 

El sistema decimal es el sistema de numeración que usamos en la vida cotidiana, se compone de diez dígitos: 0 al 9, cada posición en un número decimal representa una potencia de 10

   ## Conversion binario decimal 


La conversión de binario a decimal implica tomar un número binario (compuesto por 0 y 1) y convertirlo a su equivalente en el sistema decimal (compuesto por 0 al 9), para hacerlo, se multiplica cada dígito binario por una potencia de 2 y se suma el resultado de todas las multiplicaciones para obtener el valor decimal correspondiente.


   ## Conversión decimal a binario 

División Sucesiva por 2, repetición, ordenar los Residuos, ceros a la Izquierda

   ## ¿Qué es una palabra en el CPU?

Es el tamaño de datos que puede procesar en una única operación, y su tamaño es un aspecto clave en el diseño y rendimiento de la CPU.

  
# Sesión 4:

- Introducción rápida a Python3
   -  Asignación
   - Control de flujo
   - Manejo de datos
   - Funciones
- Lenguajes de programacion compilados e interpretado


   ## Crear un crear un script en python que convierta de decimal a binario.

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

# Sesión 6

- Operadores logicos 
- Tabla de verdad
- Leyes Conmutativa, Asociativa y Distributiva
- Diagrama de circuito integrado de AND, OR, NOT

   ## Operadores logicos

En lógica, una conectiva lógica, o también conectiva es un símbolo o palabra que se utiliza para conectar dos fórmulas bien formadas o sentencias, de modo que el valor de verdad de la fórmula compuesta depende del valor de verdad de las fórmulas componentes. 

NOT - AND - OR

   ## Tabla de verdad 

V V = V
V F = F
F V = V
F F = V


**NOT**

Q - Q
0 - 1
1 - 0

**AND**

P - q - p ^ q
1 - 1 - 1
1 - 0 - 0
0 - 1 - 0
0 - 0 - 0

**OR** 

A - B - X
0 - 0 - 0
0 - 1 - 1
1 - 0 - 1
1 - 1 - 1

   ## Leyes Conmutativa, Asociativa y Distributiva

**Ley Conmutativa:**

La ley conmutativa se aplica a las operaciones de suma y multiplicación y establece que el orden de los números no afecta el resultado

Para la suma: 
a+b=b+a
Para la multiplicación:
a⋅b=b⋅a

**Ley Asociativa:**

La ley asociativa también se aplica a las operaciones de suma y multiplicación y establece que puedes agrupar los números de cualquier manera y aún así obtener el mismo resultado.

Para la suma: 
(a+b)+c=a+(b+c)
Para la multiplicación:
(a⋅b)⋅c=a⋅(b⋅c)

Ley Distributiva:
La ley distributiva se aplica a la multiplicación y la suma o resta, establece que puedes distribuir un número en una suma o resta multiplicándolo por cada término dentro de los paréntesis.

Para la multiplicación y suma: 
a⋅(b+c)=(a⋅b)+(a⋅c)
Para la multiplicación y resta: 
a⋅(b−c)=(a⋅b)−(a⋅c)

- Diagrama de circuito integrado de AND, OR, NOT

Circuito Integrado AND (CI AND):

Función: Un CI AND (compuerta AND) toma dos o más señales de entrada y produce una señal de salida que es "1" (o alta) si y solo si todas las señales de entrada son "1" (o altas).
Símbolo: El símbolo para una compuerta AND suele ser un triángulo con una entrada en la parte izquierda y dos o más entradas en la parte derecha, y una única salida en la parte inferior del triángulo.
Ejemplo: Si se tiene una compuerta AND de dos entradas con las entradas A y B, la salida será "1" solo si ambas A y B son "1"; en caso contrario, la salida será "0".
Circuito Integrado OR (CI OR):

Función: Un CI OR (compuerta OR) toma dos o más señales de entrada y produce una señal de salida que es "1" (o alta) si al menos una de las señales de entrada es "1".
Símbolo: El símbolo para una compuerta OR suele ser un óvalo con una entrada en la parte izquierda y dos o más entradas en la parte derecha, y una única salida en la parte inferior del óvalo.
Ejemplo: Si se tiene una compuerta OR de dos entradas con las entradas X y Y, la salida será "1" si al menos una de las señales X o Y es "1"; si ambas son "0", la salida será "0".
Circuito Integrado NOT (CI NOT):

Función: Un CI NOT (compuerta NOT) toma una señal de entrada y produce una señal de salida que es la inversa de la señal de entrada. Es decir, si la entrada es "1", la salida será "0", y si la entrada es "0", la salida será "1".
Símbolo: El símbolo para una compuerta NOT suele ser un triángulo con una única entrada en la parte izquierda y una única salida en la parte derecha del triángulo.
Ejemplo: Si se tiene una compuerta NOT con una entrada A, la salida será "1" si A es "0", y la salida será "0" si A es "1".

![Picsart_23-08-30_10-57-09-537](https://github.com/ErickAntonio2/Portafolio_de_tareas/assets/142247479/81cbc157-6a5a-4264-b7a3-f89532969978)
![Picsart_23-08-30_10-56-59-043](https://github.com/ErickAntonio2/Portafolio_de_tareas/assets/142247479/50922142-aeb4-4a83-bb93-ce966889b347)












