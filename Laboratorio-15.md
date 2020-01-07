# 1. Realice un algoritmo que lea un vector de N valores enteros y, sin usar vectores auxiliares, invierta el contenido de este y muéstrelo.

Entrada: A =[4, 2, 6, 3, 7, 2].

Salida: El vector invertido es [2, 7, 3, 6, 2, 4].

Inicio

 i,j,n,limite[0-n]

i<-0, n<-0, limite<-0

<<”Ingrese el límite del arreglo”

>>limite

A[n],i[0-n]

J<-n-1

Limite<-div(n/2)

Para(i<-0; i<limite; i++) Hacer

      <<”Ingrese el numero “, +i ”del arreglo”

       >>A[i]	

 Fin_Para

 Para(i<-0;i<lim;i++)hacer

auxiliar <- A[i]

A[i]<- A[j]

j <- j-1

 Fin_Para

Fin
# 2. Dado una serie de notas de alumnos, almacenelas en un vector, calcule la media y determine cuantos alumnos superan la media y cuantos están por debajo de esta.

# Entrada: A =[4.4, 2.2, 4.6, 3.1, 5.0, 2.1]. 

# Salida: 3 notas que superan la media; 3 notas están por debajo de esta.

Inicio noSuperaMed, superaMed, n ,i,i[0-n]

sum, med, d[0-n]

not[n], d[0-n]

<<”¿Cuántos números quiere ingresar?”

>>n

Para(i<-0 ; i<n ; i++) hacer

	<<”Ingrese la nota”,  +i

	>>not

	Sum <- sum + not[i]

Fin_Para

Med <- sum / n

superaMed

   Para(i<-0 ; i<n ; i++) hacer

          Si(not[i] > med) entonces

             superaMed<- not[i]

                  Sino

	             noSuperaMed<- not[i]
Fin_Si

<<”No supera la media: “, +noSuperanMed, “notas. Si supera la media: “, +superanMed, “notas. ”

Fin
# 6. Dado un array unidimensional y un número, muestre los elementos que son mayores que este numero.

# Entrada: A =[4, 2, 6, 3, 7, 2], x =4.

# Salida: Los elementos mayores que 4 son 6,7.

Inicio

i,n,numero,i[0-n]

i<-0, numero<-0

    <<”Ingrese el límite del arreglo”

    >>n

     A[n],i[0-n]

      <<”Ingrese el numero a verificar”

     >>numero

        Para(i<-0;i<n;i++)hacer

           Si (A[i]>numero) entonces

	       <<”El nemero mayor es: “.+A[i]

	        <<”Y esta en la posición “, i, “ posicion”

            Fin_Si

         Fin_Para
Fin
# 7. Muestre el mínimo elemento de un array dado.

# Entrada: A =[4, 2, 6, 3, 7, 2].

# Salida: El elemento mínimo es 2.

Inicio

n, i, numero,i[0-n]

mini,i[0-n]

vect[n],i[0-n]

   <<”¿Cuántos números quiere ingresar?”

>>n

Para(i<-0 ; i<n ; i++) hacer

	<<”Ingrese el numero: ”,  +i

	>>numero

Fin_Para

Para(i<-0 ; i<n ; i++) hacer

	Si(vect[i]< numero) entonces

	<<"El numero mayor es: ", A[i]

            <<"y esta en la", +i "posicion"-
Fin_Para

<<”El valor minimo del vector es : “, +mini 

Fin