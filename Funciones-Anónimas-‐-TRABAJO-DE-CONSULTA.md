Funciones Anónimas

Las funciones anónimas o también llamadas, en algunos lenguajes, como funciones lambdas. Se definen sin un nombre, especialmente útiles para la reducción de código y cálculos simples. Las podemos encontrar en leguajes que soporten el paradigma de programación funcional como son SCALA, PYTHON, JAVA y JAVASCRIPT.

COMO ESCRIBIRLAS - SINTAXIS
Para la sintaxis en el lenguaje SCALA se escriben de la siguiente manera
(parámetros) => operación 

Nota
=> nos hace referencia de que trata de una función.
"parámetros" Lo que enviamos a una función común, ya sea uno o mas enteros, una cadena, etc. 
"operación" Lo que va a hacer u devolver la función.

CARACTERÍSTICAS

1. No llevan un nombre al momento escribirlas.
2. De un solo uso.
3. Reducción de código a una línea.

EJEMPLOS
Se utilizara el lenguaje SCALA para los ejemplos

Suma de dos números

val RTA = (a: Int, b: Int) => a + b

NOTA
Declaramos la variable "val RTA" ponemos el igual "=" y seguimos la sintaxis menciona anteriormente
(a: Int, b: Int) = parámetros
"a + b" = operación

Resta de dos números

val RTA = (a: Int, b: Int) => a - b

NOTA
(a: Int, b: Int) = parámetros
"a - b" = operación

Multiplicación de dos números

val RTA = (a: Int, b: Int) => a * b

NOTA
(a: Int, b: Int) = parámetros
"a * b" = operación

División de dos números

val RTA = (a: Double, b: Double) => a / b

NOTA
(a: Double, b: Double) = parámetros
"a / b" = operación

VENATAJAS

1. Sintaxis compacta.
2. Código mas limpio y legible.
3. Uso de programación funcional.

DESVENTAJAS

1. No da puerta a la reutilización.
2. Difíciles de encontrar el error en operaciones largas.

COMPARACIÓN FUNCIONES ANÓNIMAS CONTRAS FUNCIONES NOMBRADAS
Se utilizara el lenguaje SCALA para la comparación entre los dos tipos de funciones




 