# Libro de Mancilla pasar a miniespecificaciones
# 3.7 Diseñar un algoritmo para calcular el área de un triángulo
* Declaracion de variables 

Base i[1-n], Alt i[1-n], Area d[1-n]

* Inicializacion de variables 

Base<-0, Alt<-0, Area<-0

* Entrada de datos

Inicio 

<<"Ingrese la base del triangulo"

>>Base

<<"Ingrese la altura del triangulo"

>>Alt

Area<-(Base * Alt)/2

<<"El area del triangulo es igual a:" +Area

Fin
# 3.8 Diseñar un algoritmo para calcular la longitud de una circunferencia de radio r
* Declaracion de variables 

Rad d[1-n], Pi d[1-n], Lon d[1-n]
* Inicializacion de variables 

Rad<-0,Pi<-3.14,Lon<-0

* Entrada de datos 

Inicio

<<"Ingrese el radio de la circunferencia"

>>Rad

Lon<-2 x Pi x Rad 

<<"La longitud de la circunferencia es:" +Lon

Fin
# 3.9 Diseñar un algoritmo para calcular el volumen de un cono
* Declaracion de variables

Gen d[1-n], Rad d[1-n], Pi d[1-n], H d[1-n], Vol d[1-n]
* Inicializacion de variables

Gen<-0,Rad<-0,Pi<-3.14,H<-0,Vol<-0
* Entrada de datos

Inicio

<<"Ingrese generatriz"

>>Gen

<<"Ingrese radio"

>>Rad

H<- √g * g -r * r

Vol<-(pi x r x r x h)/3

>>"El volumen del cono es igual a:" +Vol

Fin
# 3.10  Diseñar un algoritmo para calcular el numero total de conexiones entre los servidores de una red
* Declaracion de variables 

Num i[1-n], Ci i[1-n]
* Inicializacion de variables 

Num<-0,c<-0
* Entrada de datos

Inicio

<<"Ingrese el numero de servidores"

>>Num

C<-n*(n-1)/2

<<"Una cantidad de servidores n=" +n"Numero total de conexiones=" +C

Fin
# 3.11 Diseñar un algoritmo para calcular el  numero de metros cubicos contaminados por una pila
* Declaracion de variables

N i[1-n],Mcc i[1-n]
* Inicializacion de variables

N<-0,Mcc<-0
* Entrada de datos

Inicio

<<"Ingrese el numero de millones de personas"

>>N

Mcc<-4x175xn

<<"Ciudad con numero de =" ,+N,"millones de habitaciones""contamina=" ,+Mcc,"metros cubicos de H20"

Fin
# 3.12 Diseñar un algoritmo para calcular la resistencia total de un circuito en paralelo
* Declaracion de variables 

R1 d[1-n],R2 d[1-n],Rt d[1-n]
* Inicializacion de variables

R1<-0,R2<-0,Rt<-0
* Entrada de datos

Inicio

<<"Ingrese la resistencia 1"

>>R1

<<"Ingrese la resistencia 2"

>>R2

Rt<-1/((1/R1) + (1/R2))

<<Circuito con 2 resistencias=" ,+R1, "," ,+R2, "Paralelo, resistencia total es=" +Rt

Fin
# 3.13 Diseñar un algoritmo para calcular el area del trapecio circular
* Declaracion de variables

Rma i[1-n],Rme i[1-n],G i[1-n],Pi i[1-n],Area i[1-n]
* Inicializacion de variables

Rma<-0,Rme<-0,G<-0,Pi<-3.14,Area<-0
* Entrada de datos

Inicio

<<"Ingrese el radio mayor"

>>Rma

<<"Ingrese el radio menor"

>>Rme

<<"Ingrese la amplitud en grado"

>>G

Area<-Pi * (Rma * Rma * Rme * Rme)*G)/360

<<"Trapecio de radio mayor y menor iguales a=" ,+Rma,"," ;+Rme"el trapecio contiene amplitud en grados="),+G, "Area del trapecio circular es =" +Area 

Fin





