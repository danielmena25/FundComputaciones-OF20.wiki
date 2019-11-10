# 3.10 Ejercicios propuestos 
# 3.10.1 Condicionales
Realizado por Carlos Daniel Escudero Mena
# 1. Escriba instrucciones Si-Sino apropiadas para cada una de las siguientes condiciones:
* Si un angulo es igual a 90 grados, imprima el mensaje “Elangulo es un angulo recto”; de lo contrario imprima el mensaje “El ´angulo no es un angulo recto”.
Inicio

//Declaracion de variables

angulo,i[o-n]

//Inicializacion de variables

angul<- 0

//Entrada de datos

<<"Ingrese el valor del angulo"

>> angulo

Si angulo==90 entonces

<<"EL angulo es un angulo recto

Sino

<<"El angulo no es un angulo recto

Fin_Si

FIn

* Si la temperatura esta por encima de 100 grados, despliegue el mensaje
“arriba del punto de ebullicion del agua”; de lo contrario despliegue el
mensaje “abajo del punto de ebullicion del agua”.
Inicio

//Declaracion de variables

temp,d[0-n]

//Inicializacion de variables

temp<-0

//Entrada de datos

<<"Ingrese el valor de la temperatura"

>> temp

//Proceso

si temp>100 entonces

<<"Arriba del pounto de ebullicion"

Sino

<<"Abajo del punto de ebullicion"

Fin_SI

Fin
* Si el numero es positivo, sume al numero sumpos, sino sume el numero
a sumneg.
Inicio

//Declaracion de variables

n,d[0-n]

//Inicializacion de variable

n<-0

//Ingreso de datos

<<"Ingrese el numero"

>> n

//Proceso

//Tomamos A como sumatoria de los nuemor positivos y B como sumatoria de los numeros negativos

Si n>0 entonces

<<"A+n"

Sino

<<"B+n"

Fin_Si

Fin
* Si la pendiente es menor que 0.5, fije la variable flag en 0; de lo contrario fijar flag en 1.
Inicio

//Declaracion de variables

pen,d[0-n]

//Inicializacion de variables

pen<-0

//Ingreso de datos

<<"Ingrese el valor de la pendiente"

>> pen 

//Proceso

Si pen<0.5 entonces

flag<-0

Sino

flag<-1

Fin_Si

Fin
* Si la edad es mayor que 18, muestre el mensaje “La persona es mayor de
edad”; en caso contrario, muestre “La persona es menor de edad”.
Inicio

//declaracion de variables

edad,i[0-n]

//Inicializacion de variables

edad<-0

//Ingreso de datos

<<"Ingrese la edad"

>> edad

//Proceso

Si edad>=18 entonces

<<"La persona es mayor de edad"

Sino

<<"La persona es menor de edad"
* Si el ingreso es ‘F’, muestre el mensaje “Es una mujer”; en caso contrario,
“Es un hombre”.
Inicio
//Declaracion de variables

ing,X[A-Z]

//Inicualizacion de variable

ing<-0

//Ingreso de datos

<<"Ingrese la letra"

>> ing

Si ing==F entonces

<<"Es una mujer"

Sino

>> "Es hombre"

Fin_Si

Fin
* Si la diferencia entre voltios1 y voltios2 es menor que 0.001, la variable
aprox en 0, de lo contrario calcule aprox como la cantidad (voltios1-voltios2)/2.0.
Inicio

//Declaracion de variable

Volt1,volt2,aprox,d[0-n]

//Inicializacion de variable

Volt1<-0

volt2<-0

aprox<-0

//Ingreso de datos

<<"Ingrese el valor de voltio1"

>> vol1

<<"Ingrese el valor del voltio2"

>> vol2

//Proceso

Si (vol1-vol2)>0.001 entonces

aprox<-0

Sino

(voltios1-voltios2)/2.0

Fin_Si

Fin
*  Si la frecuencia es superior a 60, despliegue el mensaje “La frecuencia es
demasiado alta”.
Inicio

//Declaracion de variable

fre,d[0-n]

//Inicializacion de variable

fre<-0

//Entrada de datos

<<"Ingrese el valor de la frecuencia"

>> fre

Si fre>60 entonces

<<"La frecuencia es demaciada altas"

Sino

<<"La frecuencia es baja"

Fin_Si

Fin
* Si la diferencia entre temp1 y temp2 excede 2.4, calcule error como
(temp1 - temp2)*0.01.
Inicio

//Declaracion de variables

temp1,temp2,d[0-n]

//Inicializacion de variable

temp1<-0

temp2<-0

//Entrada de datos

<<"Ingrese el valor de la temperatura 1"

>> temp1

<<"Ingrese el valor de la temperatura 2"

>> temp2

//Proceso

Si (temp1-temp2)>2.4 entonces

error<-(temp1-temp2)*0.01
* Si la diferencia entre teorico y experimental excede en 5, calcule error
como (teorico - experimental)*100/teorico.
Inicio

//Declaración de variables

teorico,experimental,d[0-n]

//Inicialización de variables

teorico<-0

experimental<-0

//Entrada de datos

<<"Ingrese el valor de teorico"

>> teorico

<<"Ingrese el valor de experimental"

>> experimental

//Proceso

Si (teorico-experomental)>5 entonces

error<- (teorico-experimental)*100/teorico

Fin_Si

Fin
* Si x es mayor que y y z es menor que 20, lea un valor para p.
Inicio

//Declaracion de variables

x,y,z,p,i[0-n]

//Declaracion de inicializacion

x<-0

y<-0

z<-0

p<-0

//Entrada de datos

<<"Ingrese el valor de x: "

>> x

<<"Ingrese el valor de y: "

>> y

<<"Ingrese el valor de z: "

>> z

//Proceso

Si (x>y)&z<20 entonces

<<"Ingrese un valor para P"

>> P
* Si la distancia es mayor que 20 y es menor que 35, lea un valor para tiempo.
Inicializacion

//Declaracion de variables

distancia,tiempo,d[0-n]

//Inicializacion de variables

distancia<-0

tiempo<-0

//Entrada de datos

<<"Ingrese el valor de distancia"

>> distancia

//Proceso

Si 20<distancia<35 entonces

>> "Ingrese el valor de tiempo"

<<tiempo

Fin_Si

Fin
# 2. Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, de-termine si es correcta o incorrecta. Tenga en cuenta los años bisiestos.

# Entrada: El día, mes y año de una fecha.

# Salida: Deber´a decir si la fecha ingresada es valida o no.

