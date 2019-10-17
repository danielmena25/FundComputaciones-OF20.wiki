# Tarea Numero 3
![Tarea Numero 3](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/UTPL-INSTITUCIONAL-color.jpg)
## SISTEMAS DE NUMERACION
## CONVERSION DE DECIMAL A BINARIO 
Para hacer la conversión de decimal a binario, hay que ir dividiendo el número decimal entre dos y anotar en una columna a la derecha el resto (un 0 si el resultado de la división es par y un 1 si es impar).
La lista de ceros y unos leídos de abajo a arriba es el resultado.
PROCEDIMIENTO

1. Dividir entre 2 sucesivamente

2. Apuntar el resultado y el resto de cada operación

3. Apuntar a lista de ceros y unos de abajo a arriba

![Decimal a binario](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/descarga.png)
## EJEMPLOS:

1. Pasar a binario 79 decimos

79        1 (impar). Dividimos entre dos:

39        1 (impar). Dividimos entre dos:

19        1 (impar). Dividimos entre dos:
  
9         1 (impar). Dividimos entre dos:

4         0 (par). Dividimos entre dos:

2         0 (par). Dividimos entre dos:
 
1	  1 (impar).

Por lo tanto, 7910 = 10011112

2. Pasar a binario 874

Dividir 874 entre 2 cociente 437 residuo 0

Dividir 437 entre 2 cociente 218 residuo 1

Dividir 218 entre 2 cociente 109 residuo 0

Dividir 109 entre 2 cociente 54 residuo 1

Dividir 54 entre 2 cociente 27 residuo 0

Dividir 27 entre 2 cociente 13 residuo 0

Dividir 13 entre 2 cociente 6 residuo 1

Dividir 6 entre 2 cociente 3 residuo 0

Dividir 3 entre 2 cociente 1 residuo 1

Por lo tanto, 874 = 1101001010
## CONVERSION DE BINARIO A DECIMAL
Se basa en ir reemplazando cada dígito del número binario por el equivalente número decimal según la posición de dicho dígito en el número.
Primer paso: Lo primero que haremos será escribir las potencias de DOS (2) de derecha a izquierda debajo de nuestro número binario, dándole a la primera potencia 20 el valor UNO (1).
![CONVERSION DE BINARIO A DECIMAL](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/descarga%20(1).png)
Llegados a este punto anotaremos el resultado de la potencia correspondiente al dígito binario multiplicando este por su valor (0 o 1), es decir, si por ejemplo «El tercer dígito del número binario empezando por la derecha es UNO (1), multiplicaremos UNO (1) por la potencia de 22 y lo anotaremos».
![CONVERSION DE BINARIO A DECIMAL](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/descarga%20(2).png)
## EJEMPLOS:

1. Pasar de binario a decimal 1010

Así el numero 1010 es en realidad la suma de 1×8+1×2 = 10.
Respuesta: 1×8 + 0x4 + 1×2 + 0x1 = 10

2. Pasar de binario a decimal 11011001

El proceso seria: 1×2^7 + 1×2^6 + 0x2^5 + 1×2^4 + 1×2^3 +0x2^2 + 0x2^1 + 1×2^0 = 128 + 64 + 0 + 16 + 8 + 0 + 0 + 1 = 217
## OPERACIONES CON NUMEROS BINARIOS 
El sistema binario está compuesto por dos dígitos o elementos 0 y 1. También se le conoce como sistema base 2, ya que utilizan potencias de dos para representar los números.
## EJEMPLO:

1101 → 1 × 2^3 + 1 × 2^2 + 0 × 2^1 + 1 × 2^0

De forma decimal se expresaría:

8 + 4 + 1 = 13 = 1101

En el sistema binario 1101 representa el 13 en el sistema decimal.
## SUMA DE NÚMEROS BINARIOS
Debemos seguir las siguientes reglas:

0 + 0 = 0

0 + 1 = 1

1 + 0 = 1

1 + 1 = 10

## EJEMPLO:
![Suma](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/bin_000011_3.gif)

• Empezamos de derecha a izquierda, sumamos 1 + 1 = 10 colocamos el 0 y llevamos 1 (rojo).

• En la siguiente columna sumamos el 1(rojo) + 0 = 1 y 1 + 1 = 10, colocamos el cero y llevamos 1 (rojo)

• Tercera columna 1(rojo) + 1 = 10 y 10 + 0 = 10, colocamos el 0 y llevamos 1(rojo).

• Cuarta columna 1(rojo) + 1 = 10 y 10 + 1 = 11, colocamos 1 y llevamos 1(rojo).

• Quinta columna 1(rojo) + 1 = 10 y 10 + 0 = 10, colocamos 0 y llevamos 1(rojo).

• Sexta columna, 1 (rojo) + 0 = 1 y 1 + 1 = 10, colocamos 0 y llevamos 1(rojo).

• Séptima columna, 1(rojo) + 0 = 1 y 1 + 1 = 10, colocamos el 10 finalmente.
## RESTA DE NÚMEROS BINARIOS
La resta tiene las siguientes reglas:

0 – 0 = 0

1 – 0 = 1

1 – 1 = 0

0 – 1 = 1    se lleva 1
## EJEMPLO:
![Resta](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/Resta-binaria.jpg)

• Comenzamos de derecha a izquierda, restamos 1 – 0 = 1 colocamos 1.

• Siguiente columna 1 – 1 = 0 clocamos 0.

• Tercera columna 0 – 1 = 1 pero llevemos 1 (rojo) a la siguiente columna, colocamos 1.

• Cuarta columna 1 (rojo) – 0 = 1, pero llevamos 1 (rojo) a la siguiente columna, 1 – 1 = 0 colocamos 0.

• Quinta columna 1 (rojo) – 0 = 1 llevamos 1 (rojo) para la siguiente columna, 1 – 1 = 0 colocamos 0.

• Sexta columna 1 (rojo) – 1 = 0 y 0 – 0 = 0, colocamos 0.

• Séptima columna 1 – 0 = 1 colocamos 1.

• Octava columna 0 – 0 = 0 colocamos 0.

• Novena columna 0 – 0 = 0 colocamos 0 finalmente.
## MULTIPLICACIÓN DE NÚMEROS BINARIOS
La multiplicación de binarios se obtiene de la misma forma que la multiplicación decimal.
## EJEMPLO:
![Multiplicacion](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/multiplicacion-numeros-binarios.png)
## DIVISIÓN DE NÚMEROS BINARIOS
La división de números binarios tiene el mismo procedimiento del sistema decimal que conocemos.
## EJEMPLO:
![Division](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/maxresdefault.jpg)








