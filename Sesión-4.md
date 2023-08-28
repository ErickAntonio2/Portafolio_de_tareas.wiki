Sesion 4:

- Introduccion rapida a Python3
   -  Asignacion
   - Control de flujo
   - Manejo de datos
   - Funciones
- Lenguajes de programacion compilados e interpretado


Crear un crear un script en python que convierta de decimal a binario.

1- Obtener el # del decimal 
2- Dividir / 2
-Cociente 
-Residuo
3- Hasta que cociente = 1
4- Invertir el resultado
5- Imprimir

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
