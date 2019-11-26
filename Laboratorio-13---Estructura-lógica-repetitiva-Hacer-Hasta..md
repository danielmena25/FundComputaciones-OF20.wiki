# Diseñe una miniespecificación que dé como salida todos los números pares del 2 al 100. Presentar cada número.
nicio

Par, limite,num,i(0-n)

Limite<-100

num<-0

<<” Ingrese el número”

>>numero

Hacer Si (numero%2==0) entonces

Par< - numero

Fin si

Numero<-numero+2

Hasta(numero>=limite)

<<numero

Fin

numero numero salida

2...........0+2..............2

2+2	4

4+2	6

6+2	8

8+2	10

10+2	12

12+2	14

14+2	16

16+2	18

18+2	20

20+2	22

# Diseñe una miniespecificación que dé como salida número en orden invertido del 25 al 0. Presentar cada número
Inicio

limite, num, i(0-n)

Limite<-100

num<-0

<<” Ingrese el número”

>>numero

Hacer

Numero<-numero-1

Hasta(numero>=limite)

<<numero

Fin

numero limite salida

15 0 15

	14

	13

	12

	11

	10

	9

	8

	7

	6

	5

	4

	3

	2

	1

	0

#  Diseñe una miniespecificación para Encontrar el número mayor de N números que ingrese el usuario.
Inicio

Contador=0

num=0

mayor =0

total=0

<<” digite total de números”

>>tot

Hacer

  <<” digite un número”

   >>numero

Si (numero>máximo) entonces

      máximo= numero

Fin si

Contador =contador+1

Hasta (contador<total)

<<” el número mayor es:”, máximo

fin

Total, de números numero Mayor salida

4 8 8

6	

4		

3		El número mayor es:8

# Diseñe una miniespecificación para resolver lo siguiente: Un vendedor ha realizado N ventas y desea saber cuántas fueron

# por 10,000 o menos, cuántas fueron por más de 10,000 pero por menos de 20,000, y cuánto fue el monto de las ventas de cada

# una y el monto global. Realice un algoritmo para determinar los totales.
Inicio

Menores10mil, menores20mil, suma10mil, suma20mil, total, i(0-n)

Menores10mil =0

menores20mil =0

suma10mil =0

suma20mil =0 total=0

monto=0

n=0 <<” ingrese el número de ventas”

>>nventas

Hacer

<<” Ingresar monto”

>>mont

Si(mont<=10000) entonces

Menores10mil=menores10mil+1

Suma10mil=suma10mil+mont

Fin_si

Si(mont>10000) &(mont<20000) entonces

Menores20mil=menores20mil+1

Suma20mil=suma20mil+mont

Fin_si

Total=total mont

Hasta(ventas=n)

<<” cantidad venta

s menores 10000:”, menores10mil

<<” mont ventas menores o igual 10000:”, sum10mil

<<” mont total ventas entre 10000 y 20000:”, menores20mil

<<” mont total de ventas:”, total

Fin

n mont Menore10mil Suma10mil Menores20mil Suma20mil Total salida

3 36000 0 0 0 0 0 0

	1	15000	

	1	9.000		
	
			2	12000+

15000=

27000 72.000 -Cantidad de ventas menor igual a 10000:1

-Suma de ventas menor igual a 1000:9000

-cantidad de ventas entre 10000 y 20000:2

-mont total de ventas entre 10000y2000:

27000

-mont total de ventas: 72000

# Realice una miniespecificación para leer las calificaciones de N alumnos y de- termine el número de aprobados y reprobados
Inicio

Notas, aprobado, reprobado, alumnos, i(0-n)

Notas, =0

Aprobado=0

reprobado, =0

alumnos, =0

<<ingresar el número de alumnos”

>>alum

Hacer

<<” ingresar nota”

>>not

Si (not >=7) entonces

Aprobado=Aprobado+1

Si no

Reprobado=reprobado+1

Fin si

Alumnos=alumnos+1

Hasta (not =alumnos)

<<” aprobados:”, aprobado

<<” reprobado:”, reprobado

Fin

alumnos not aprobado reprobado salida

5 6 1

Aprobados: 2

Reprobados: 3




