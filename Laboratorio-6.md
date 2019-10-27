# Libro de Mancilla pasar a miniespecificaciones
# 3.7 Diseñar un algoritmo para calcular el área de un triángulo
* Declaracion de variables 

base i[1-n], alt i[1-n], area d[1-n]

* Inicializacion de variables 

base<-0, alt<-0,area<-0

* Entrada de datos

Inicio 

<<"Ingrese la base del triangulo"

>>base

<<"Ingrese la altura del triangulo"

>>alt

area<-(base * alt)/2

<<"El area del triangulo es igual a:" +area

Fin
# 3.8 Diseñar un algoritmo para calcular la longitud de una circunferencia de radio r
* Declaracion de variables 

rad d[1-n], pi d[1-n], lon d[1-n]
* Inicializacion de variables 

rad<-0,pi<-3.14,lon<-0

* Entrada de datos 

Inicio

<<"Ingrese el radio de la circunferencia"

>>rad

lon<-2 x pi x rad 

<<"La longitud de la circunferencia es:" +lon

Fin
# 3.9 Diseñar un algoritmo para calcular el volumen de un cono
* Declaracion de variables

gen d[1-n], rad d[1-n], pi d[1-n], h d[1-n], vol d[1-n]
* Inicializacion de variables

gen<-0,rad<-0,pi<-3.14,h<-0,vol<-0
* Entrada de datos

Inicio

<<"Ingrese generatriz"

>>gen

<<"Ingrese radio"

>>rad

h<- √g * g -r * r

vol<-(pi x r x r x h)/3

>>"El volumen del cono es igual a:" +vol

Fin
# 3.10  Diseñar un algoritmo para calcular el numero total de conexiones entre los servidores de una red
* Declaracion de variables 

num i[1-n], ci i[1-n]
* Inicializacion de variables 

num<-0,c<-0
* Entrada de datos

Inicio

<<"Ingrese el numero de servidores"

>>num

c<-n*(n-1)/2

<<"Una cantidad de servidores n=" +n"Numero total de conexiones=" +c

Fin
# 3.11 Diseñar un algoritmo para calcular el  numero de metros cubicos contaminados por una pila
* Declaracion de variables

n i[1-n],mcc i[1-n]
* Inicializacion de variables

n<-0,mcc<-0
* Entrada de datos

Inicio

<<"Ingrese el numero de millones de personas"

>>n

mcc<-4*175*n

<<"Ciudad con numero de =" ,+n,"millones de habitaciones""contamina=" ,+mcc,"metros cubicos de H20"

Fin



