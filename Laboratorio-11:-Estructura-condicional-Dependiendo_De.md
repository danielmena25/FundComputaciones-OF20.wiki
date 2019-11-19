# Ejercicio 1:
# Se desea realizar una miniespecificación que escriba los nombres de los días de la semana en función del valor de una variable DIA introducida por teclado.
Inicio

//Declaración de variables

dia,i[0-n]

dia1,dia2,dia3,dia4,dia5,dia6,dia7,x[(A-Z),(a-z)]

//Inicializacion de variables

dia<-0, dia1<-0, dia2<-0 ,dia3<-0, dia4<-0, dia5<-0, dia6<-0, dia7<-0

//Entrada de datos

<<”Dias de la semana”

<<”1: Lunes”

<<”2: Martes”

<<”3: Miércoles”

<<”4: Jueves”

<<”5: Viernes”

<<”6: Sábado”

<<”7: Domingo”

<<”Ingrese la opción del día que decé”

>> dia

Dependiendo_De (dia) haga

Opción 1

dia1<- Lunes

<<”El día que eligió es: “, +dia1

Fin

Opcion 2

Dia2<-Martes

<<”El día que eligió es: “, +dia2

Fin 

Opcion 3

Dia3<-Miércoles

<<”El día que eligió es: “, +dia3

Fin 

Opcion4

Dia<-Jueves 

<<”El día que eligió es: “, +dia4

Fin

Dia5<- Viernes

<<”El día que eligió es: “, +dia5

Fin 

Opcion 6

Dia6<-Sabado

<<”El día que eligió es: “, +dia6

Fin

Opcion 7

Dia7<-Domingo

<<”El día que eligió es: “, +dia7

Fin

FinDepende_De

Fin

# Prueba de Escritorio
![PRUEBA DE ESCRITORIO](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO.PNG)

# Ejercicio 2:
# Realice una miniespecificación que permitan determinar qué paquete se puede comprar una persona con el dinero que recibirá en diciembre, considerando lo siguiente:
# Paquete A. Si recibe 0,000 o más se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.
# Paquete B. Si recibe menos de 0,000 pero más (o igual) de 0,000, se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.
# Paquete C. Si recibe menos de 0,000 pero más (o igual) de 0,000, se comprará dos pares de zapatos, tres camisas y tres pantalones.
# Paquete D. Si recibe menos de 0,000, se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones.
Inicio

//Declaración de variables

paqueteA, paqueteB, paqueteC, paqueteD, i[0-n]

//Inicializacion de variables

paqueteA<-0

paqueteB<-0

paqueteC<-0

paqueteD<-0

//Entrada de datos

<<"Ingrese la cantidad de dinero que recibirá en Diciembre"

>>d

//Proceso

Depende_De (d) hacer

Opcion1

paqueteA<-(d>=50000)

<<” Podrá adquirir el paquete A que consta de una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.”

Opcion2

paqueteB<-((d>=20000)&(d<50000))

<<” Podrá adquirir el paquete B que consta de una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.”

Opcion3

paqueteC<-((d>=10000)&(d<20000))

<< "Podrá adquirir el paquete C que consta de dos pares de zapatos, tres camisas y tres pantalones."

Opcion4

paqueteD<-(d<10000)

<<” Podrá adquirir el paquete D que consta de un par de zapatos, dos camisas y dos pantalones."

FinDepende_De

Fin

# Prueba de Escritorio
![PRUEBA DE ESCRITORIO 2](https://raw.githubusercontent.com/danielmena25/FundComputaciones-OF20/master/PRUEBA%20DE%20ESCRITORIO%202.PNG)



