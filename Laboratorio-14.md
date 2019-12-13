# 3.10.2 Ciclos
# 22. Describa la salida de los siguientes ciclos:
B) Proc

Entero: i, j, k

Para(i = 3, 1,−1)Haga 

 Para(j = 1, i, 1)Haga 

  Para(k = i, j,−1)Haga

  Escriba i,j,k

  Fin Para

 Fin Para

Fin Para

Fin proc

![PRUEBA DE ESCRITORIO](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2022.PNG)
# 23. Escriba instrucciones Para individuales para los siguientes casos:
# A) Al usar un contador i que tiene valor inicial de 1, un valor final de 20 y un incremento de 1.
Para( i<-1, i<=20, i++)
# B) Al usar un contador icuenta que tiene un valor inicial de 1, un valor final 20 y un incremento de 2.
Para( icuenta<-1, i<=20, i<-i+2)
# C) Al usar un contador j que tiene un valor inicial de 1, un valor final de 100 y un incremento de 5.
Para( j<-1, i<=100, i<-i+5)
# D) Al usar un contador icuenta que tiene valor inicial de 20, un valor final de 1 y un incremento de -1.
Para( icuenta<-20, i<=1, i<-i-1)
# E) Al usar un contador icuenta que tiene valor inicial de 20, un valor final de 1 y un incremento de -2.
Para( icuenta<-20, i<=1, i<-i-2)
# F) Al usar un contador cuenta que tiene valor inicial de 1.0, un valor final de 16.2 y un incremento de 0.2.
Para( cuenta<-1.0, i<=16.2, i<-0.2)
# G) Al usar un contador xcnt que tiene valor inicial de 20.0, un valor final de 10.0 y un incremento de -
Para( xcnt<-20.0, i<=10.0, i<-i-)
# 25. Determine el valor de la variable total despu´esqueseejecutacadaunodelos siguientes ciclos.
A) 
proc

Entero: total, i
 
total ← 0
    
    Para(i = 1, 10, 1)Haga 
      
      total ← total + 1
   
    Fin Para

Fin proc
# 25. Determine el valor de la variable total después que se ejecuta cada uno de los siguientes ciclos
# A) Proc

 Entero: total, i
 
 total ← 0
    
   Para(i = 1, 10, 1)Haga 
      
      total ← total + 1
    
    Fin Para

Fin proc
![PRUEBA DE ESCRITORIO](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2025.PNG)
# B) Proc

Entero: total, cuenta

 total ← 1

  Para(cuenta = 1, 10, 1)Haga 

    total ← total ∗ 2

  Fin Para

Fin proc
![EJERCICIO B](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2025%20B.PNG)
# C) Proc

  Entero: total, i

  total ← 0

    Para(i = 10, 15, 1)Haga 

      total ← total + i

    Fin Para

 Fin proc
![EJERCICIO C](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2025%20C.PNG)
# D) Proc

  Entero: total, i

  total ← 50

    Para(i = 1, 10, 1)Haga 

       total ← total − 1

    Fin Para

Fin proc
![EJERCICIO D](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2025%20D.PNG)
# E) Proc

  Entero: total, icnt

  total ← 1

    Para(icnt = 1, 8, 1)Haga 

      total ← total ∗ icnt

    Fin Para

 Fin proc
![EJERCICIO E](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2025%20E.PNG)
# F) Proc

   Entero: total, j

   total ← 1.0

     Para(j = 1, 5, 1)Haga 

      total ← total/2.0

     Fin Para

 Fin proc
![EJERCICIO F](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%20EJERCICIO%2025%20F.PNG)
# 27. Escriba un algoritmo que calcule y visualice el más grande, el más pequeño y la media de N números. El valor de N se solicitaría al principio del algoritmo y los números serán introducidos por el usuario.

Entrada: 1 2 3 2 3 5

Salida: Media: 2.66, Mayor: 5, Menor: 1

//Declaración de variables

n, mayor,menor,media numero,i[0-n]

//Inicialización de variables

n<- 0; mayor<- 0, numero <-0, media<-0, mayor<-0, menor<-0, media<-0

//Ingreso de Datos

<<”Ingrese el límite de los números: ”

>>n

Para(i<-0; i<n; i++)hacer

<<”Ingrese el número: “

>>numero

Suma = suma + num

Si(i == 0) entonces

	mayor<-numero

	menor<-numero

	Sino

		Si(numero>mayor)entonces

			mayor<-numero

			Sino

				Si(menor<-numero) entonces

					menor<-numero

				Fin_Si

		Fin_Si
Fin_Si

Fin_Para

media<- suma / n

<<”El número mayor es: “, +mayor

<<”El numero menor es: “, +menor

<<”La media es: “, +media
# 29. Calcule el factorial de un número leído utilizando las sentencias Mientras que y Para.

Entrada: 5

Salida: 120

//Declaración de variables

factorial, numero, contador,i[0-n]

//Inicialización de variables

factorial<-1, contador<-1, numero<-1

//Entrada de datos

<<”Ingrese el número a sacar el factorial: ”

>>numero

Mientras(contador<=numero)hacer

factorial<-factorial*contador

contador<- contador + 1

Fin_Mientras

//Declaracion de variables

factorial, numero,i[0-n]

//Inicializacion de variables

factorial<-1, numero<-1

//Entrada de datos

<<”El factorial del numero es: “, +factorial

//Proceso

Para(i<-1 ; i<=numero ; i++)

factorial<-factorial * i

Fin_Para

<<”El factorial del número es: “, +factorial
# 36. Construya un algoritmo que reciba como datos de entrada n números enteros y regrese como dato de salida el mayor de estos números.

Entrada: 4 6 2 7 3

Salida: El número mayor es: 7

//Declaración de variables

n, mayor, numero,i[0-n]

//Inicialización de variables

n<- 0; mayor<- 0, numero<-0

//Ingreso de Datos

<<”Ingrese el límite de los números: ”

>>n

Para(i<-0; i<n; i++)hacer

<<”Ingrese el número: “

>>numero

Si(i == 0) entonces

	mayor<-numero

	Sino

		Si(numero>mayor)entonces

			mayor<-numero

		Fin_Si

Fin_Si

Fin_Para

<<”El número mayor es: “, +mayor























