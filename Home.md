# Introducción
Vamos a explicar como esta implementado el código usado para resolver sudokus del usuario de github triska. Pero antes es necesario explicar como funciona la librería CLPZ

# Librería CLPZ
Es una librería que nos permitirá hacer operaciones aritméticas. Esta integrada en prolog con el nombre clpfd. Para usarla usaremos la sentencia: ":- use_module(library(clpfd))." o ":- use_module(library(clpz))."

### Reglas Básicas
        A #= B -  A es igual a B
        A #< B -  A es menor que B
        A #> B -  A es mayor que B
        A #\= B - A es distinto de B
Ejemplos:
        X #= 5+3.
        X = 8.

        2 #= X+9.
        X = -7.

### Dominios

Podemos hacer que una variable V, solo pueda tener un rango de valores.
Si queremos que solo pueda tener valores entre 0 y 1, lo expresamos así:

    V in 0..1.

Si intentamos asignarle valores superiores o inferiores a nuestro rango,
el sistema nos previene de unificar V con enteros que no son elementos de
su dominio. También podemos asignar un rango a todos elementos de una lista:

    [X,Y] ins 0..1.

Ejemplos:
        V in 0..1, V #= 2.
        false.

        V in 0..3, V #= X + 1.
        V in 0..3,
        X+1#=V,
        X in -1..2.

        [X,Y] ins 0..2, X #= Y+1.
        X in 1..2,
        Y+1#=X,
        Y in 0..1.

### Etiquetado
Ponemos una variable a todos los enteros asociados a su dominio mediante backtranking. De esta forma, podríamos etiquetar una lista de la siguiente forma:

Ejemplo:
        
        Con la función indomain() podemos saber todos los valores que estan 
        en el rango de V.
        V in 0..2, indomain(V).
        V = 0
        ;  V = 1
        ;  V = 2
        ;  false.

Etiquetar es una forma de etiquetado que siempre termina. Esto es de extrema importancia para poder acotar el análisis y así, permitirnos separar la parte de modelación respecto a la parte de búsqueda.

En la práctica, el orden en el que las variables son igualadas a valores concretos de sus dominios importa. Por esta razón, el Predicado_2, que es una generalización del Predicado_1, nos permite especificar diferentes estrategias cuando enumeramos valores admisibles. Una simple pero muy típica y efectiva heurística es siempre etiquetar cada variable con el elemento más pequeño de su dominio. Esta estrategia es llamada "primer-fallo", ya que estas variables suelen causar fallos en el proceso de etiquetado y tratarlas previamente puede podar un gran fragmaneto del árbol de  búsqueda. Esta disponible mediante la función: labeling([ff], Vars).
    
Ejemplo:
        
        [X,Y,Z] ins 0..4, labeling([ff],[X,Y,Z]).
        X = Y, Y = Z, Z = 0 .

        Con la función label() podemos darle un valor a una variable dentro de 
        su rango. Predicado_1
        [X,Y] ins 0..1, label([X,Y]).
        X = 0, Y = 0
        ;  X = 0, Y = 1
        ;  X = 1, Y = 0
        ;  X = 1, Y = 1
        ;  false.

        También podemos usar la función maplist(). Predicado_2
        X in 0..2, maplist(indomain,[X]).
        X = 0 ;
        X = 1 ;
        X = 2.

### Propagación de restricciones
Por lo que hemos visto en los ejemplos de arriba podemos combinar restricciones.

Ejemplos:

        [X,Y] ins 0..2, Z #= X + Y.
        X in 0..2,
        X+Y#=Z,
        Y in 0..2,
        Z in 0..4.

        X in 0..1, X #> 2.
        false.

Un conjunto de resitriccines y variables con unos dominios asociados se llama(globalmente) consistencia si todas las variables pueden ser simultaneamente limitadas (al menos) a un valor de su respectovo dominio de tal forma de que todas las restricciones sean satisfactorias. E general, todas las variables deben ser etiquetadas para descubrir  si un conjunto de restricciones es consistente. Sin embargo, existen consistencias menos robustas con son confiables sin el uso del etiquetado.

        Por ejemplo, la función all_different() no detecta la insatisfacción:
        [X,Y,Z] ins 0..1, all_different([X,Y,Z]).
        X in 0..1,
        all_different([X, Y, Z]),
        Y in 0..1,
        Z in 0..1.

        La función all_distinct(), por otro lado, detecta la insconsistencia sin el etiquetado de 
        ninguna varibale:
        [X,Y,Z] ins 0..1, all_distinct([X,Y,Z]).
        
Para garantizar la mayor consistencia, la función all_distinct() debe tener una mayor coste de propagación. Sin embargo, si las soluciones están relativamente dispersas, la poda adicional de all_distinct puede ayudar podando de forma efectiva zonas irrelevantes del espacio de búsqueda. Por otro lado, all_different presenta un mayor coste. Esto hace que sea prefirible usar all_distinct ya que suele ser lo suficientemente rápido y es preferible debido a una propagación mayor.

# **Sudoku**
Un sudoku tradicional tiene cuadrículas de 3x3 combinadas para formar una cuadrícula mayor de 9x9. En cada una de las posiciones del sudoku se puede representar un número del 1 al 9. Con la condición de que en una cuadríacula de 3x3 no puede haber ningún valor repetido y a su vez, en la fila y en la columna en la que se encuentra dicho número no se puede repetir. Por lo tanto, cuando colocamos un valor en el problema se crea una restricción que se pueded propagar. Prolog trabaja muy bien con este tipo de problemas. Creamos la función sudoku.

## Función sudoku

Es cierto si todas las filas, columnas y matrices 3x3 que conforman un sudoku unifican con una lista de valores distintos por separado

## Explicando el código
El código para resolver el problema es el siguiente:

      sudoku(Rows) :-
              length(Rows, 9),
              maplist(same_length(Rows), Rows),
              append(Rows, Vs), Vs ins 1..9,
              maplist(all_distinct, Rows),
              transpose(Rows, Columns),
              maplist(all_distinct, Columns),
              Rows = [As,Bs,Cs,Ds,Es,Fs,Gs,Hs,Is],
              blocks(As, Bs, Cs),
              blocks(Ds, Es, Fs),
              blocks(Gs, Hs, Is).

      blocks([], [], []).
      blocks([N1,N2,N3|Ns1], [N4,N5,N6|Ns2], [N7,N8,N9|Ns3]) :-
              all_distinct([N1,N2,N3,N4,N5,N6,N7,N8,N9]),
              blocks(Ns1, Ns2, Ns3).

Para poder explicar debidamente el código es necesario hacer unas aclaraciones.
   * Una fila no puede tener ningún valor repetido (9 celdas)
   * Una columna no puede tener ningún valor repetido (9 celdas)
   * Una cuadrículo 3x3 no puede tener ningún valor repetido (9 celdad)
En las estructurar mencionadas, siempre se está tratando el mismo problema. Tenemos que rellenar 9 celdas con un valor diferente en cada una, lo única es como esta estructurada las 9 celdas en el tablero. Empezamos con el código:

      sudoku(Rows) :-
              length(Rows, 9),
              maplist(same_length(Rows), Rows),
              append(Rows, Vs), Vs ins 1..9,

Cada Rows es una fila, la cúal debe tener una longitud de 9 celdas (length(Rows, 9)). Seguidamente, debemos darle algún valor a cada celda y para eso usamos (maplist(same_length(Rows), Rows)). Después, algo importante que debemos hacer es delimitar el número de posibles valores con los que va a trabajar Prolog. Con el objetivo de que pueda encontrar una solución mucho más rápido. Como los valores que usamos son del 1 al 9, tenemos que especificarlo (append(Rows, Vs), Vs ins 1..9). Le estamos diciendo a Prolog, que guarde todas las filas en una única variable con nombre Vs y luego acote todas esas variables con posibles valores entre 1 y 9. Con la estructura de datos creado ya podemos resolver el problema.

Para conseguir que cada fila no tenga valores repetidos, se podría hacer la siguente manera:

        P = [[1,_,_,8,_,4,_,_,_],    -     Rows = [Rs1|_], all distinct(Rs1),
             [_,2,_,_,_,_,4,5,6],    -     Rows = [_,Rs2|_], all distinct(Rs2),
             [_,_,3,2,_,5,_,_,_],    -     Rows = [_,_,Rs3|_], all distinct(Rs3),
             [_,_,_,4,_,_,8,_,5],    -                        ...
             [7,8,9,_,5,_,_,_,_],    -                        ...
             [_,_,_,_,_,6,2,_,3],    -                        ...
             [8,_,1,_,_,_,7,_,_],    -                        ...
             [_,_,_,1,2,3,_,8,_],    -                        ...
             [2,_,5,_,_,_,_,_,9]].   -                        ...

En la setencias escritas, Rs1, Rs2 y Rs3 representa una fila de todo el conjunto de filas. En cada línea especificamos que cada fila tiene que tener todos sus valores distintos. Una posible forma de hacerlo es esta, pero es mejor usar la función maplist() para resolver este mismo problema.

      maplist(all_distinct, Rows)

Aquí, la función maplist() esta haciendo que cada fila del conjunto no pueda tener valores repetidos. Ahora, debemos hacer lo mismo pero con las columnas. Para hacerlo, podriamos trabajar con las mismas igual que hacemos con las filas. Pero es mejor hacer lo siguiente. Es mejor adaptar las columnas y tratarlar como filas.Para hacer eso debemos de trasponer cada fila en una columna. 

      transpose(Rows, Columns),

Por lo tanto, si hacemos la traspuesta de Rows invertiremos cada fila en una columna. Almacenandola en la variable Columns. Y al igual que las filas, debemos hacer que cada columna no pueda tener valores repetidos.

      maplist(all_distinct, Columns)

A continuación, debemos tratar el último tipo de estructura. Las cuadrículas 3x3. Cada matriz esta formada por celdas de 3 filas diferentes. Por lo que vamos a etiquetar cada fila con un nombre.

        P = [[1,_,_,8,_,4,_,_,_], <-- As
             [_,2,_,_,_,_,4,5,6], <-- Bs
             [_,_,3,2,_,5,_,_,_], <-- Cs
             [_,_,_,4,_,_,8,_,5], <-- Ds
             [7,8,9,_,5,_,_,_,_], <-- Es
             [_,_,_,_,_,6,2,_,3], <-- Fs
             [8,_,1,_,_,_,7,_,_], <-- Gs
             [_,_,_,1,2,3,_,8,_], <-- Hs
             [2,_,5,_,_,_,_,_,9]]. <-- Is

En las filas As, Bs y Cs se encuentran 3 de estas matrices. Al igual que en las filas: [Ds, Es, Fs] y [Gs, Hs, Is].
Por lo que haremos lo siguiente:

      Rows = [As,Bs,Cs,Ds,Es,Fs,Gs,Hs,Is],
      blocks(As, Bs, Cs),
      blocks(Ds, Es, Fs),
      blocks(Gs, Hs, Is).

Especificamos que Rows es igual a nueve listas (que son las filas), y la introducimos en la función blocks

### Función blocks(R1,R2,R3)

Es cierto si los 3 primeros valores de las listas R1, R2 y R3 unifican con una lista de valores diferentes.

      blocks([], [], []).
      blocks([N1,N2,N3|Ns1], 
             [N4,N5,N6|Ns2], 
             [N7,N8,N9|Ns3]) :-
        all_distinct([N1,N2,N3,N4,N5,N6,N7,N8,N9]),
        blocks(Ns1, Ns2, Ns3).

El caso base de la función es verdad cuando todas las listas están vacías. Por otr lado, el siguiente nos encontramos que cogemos los 3 primeros números de cada fila (blocks([N1,N2,N3|Ns1], [N4,N5,N6|Ns2], [N7,N8,N9|Ns3]) :-) y luego comprobamos que todos sean distintos entre si (all_distinct([N1,N2,N3,N4,N5,N6,N7,N8,N9]),). Con esto hemos comprobado la primera matriz que forman estas 3 líneas. Por lo que debemos comprobar la siguiente, para ello llamamos de nuevo a blocks pero con filas que ahora almacenan 6 valores (blocks(Ns1, Ns2, Ns3)).

# Ejemplo práctico

Primero creamos un sudoku para hacer nuestro ejemplo:

      problem(1, P) :-
           P = [[1,_,_,8,_,4,_,_,_],
               [_,2,_,_,_,_,4,5,6],
               [_,_,3,2,_,5,_,_,_],
               [_,_,_,4,_,_,8,_,5],
               [7,8,9,_,5,_,_,_,_],
               [_,_,_,_,_,6,2,_,3],
               [8,_,1,_,_,_,7,_,_],
               [_,_,_,1,2,3,_,8,_],
               [2,_,5,_,_,_,_,_,9]].

El 1 representa el número del problema. Para resolver este sudoku debemos escribir la siguiente sentencia:

      problem(1, Rows), sudoku(Rows), maplist(portray_clause, Rows).

Cargamos en la varible Rows el sudoku 1, llamamos a la función sudoku para obtener el resultado. Y por último, usamos la función maplist con la condición portray_clause para cuando obtengamos el resultado, este se muestre fila a fila.
De este forma obtenemos lo siguiente:

      ?- problem(1, Rows), sudoku(Rows), maplist(portray_clause, Rows).
      [1, 5, 6, 8, 9, 4, 3, 2, 7].
      [9, 2, 8, 7, 3, 1, 4, 5, 6].
      [4, 7, 3, 2, 6, 5, 9, 1, 8].
      [3, 6, 2, 4, 1, 7, 8, 9, 5].
      [7, 8, 9, 3, 5, 2, 6, 4, 1].
      [5, 1, 4, 9, 8, 6, 2, 7, 3].
      [8, 3, 1, 5, 4, 9, 7, 6, 2].
      [6, 9, 7, 1, 2, 3, 5, 8, 4].
      [2, 4, 5, 6, 7, 8, 1, 3, 9].
      Rows = [[1, 5, 6, 8, 9, 4, 3, 2|...], [9, 2, 8, 7, 3, 1, 4|...], [4, 7, 3, 2, 6, 5|...], [3, 6, 2, 4, 1|...],                 [7, 8, 9, 3|...], [5, 1, 4|...], [8, 3|...], [6|...], [...|...]].




