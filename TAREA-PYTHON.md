# Operadores Aritméticos:

Los valores numéricos son además el resultado de una serie de operadores aritméticos y matemáticos:

- Operador Suma:

El operador "+" suma los valores de tipo de datos numéricos.

Ejemplo:

6 + 4 = 10 

7 + 8 = 15

- Operador Resta:

El operador "-" asigna un valor negativo a un tipo de datos numéricos o simplemente realiza una resta de los valores numéricos.

Ejemplo:

15 - 5 = 10

-7 

- Operador Multiplicación:

El operador "*" multiplica los valores de tipo de datos numéricos.

Ejemplo: 

2 * 8 = 16

2 * 12 = 24

- Operador Exponente:

El operador "**" calcula el exponente entre valores de tipo de datos numéricos.

Ejemplo: 

2 ** 2 = 4

3 ** 3 = 27

- Operador División: 

El operador "/" calcula la división entre valores de tipo de datos numéricos y como resultado nos va a presentar como resultado un valor numérico.

Ejemplo: 

8 / 2 = 4

3.5 / 2 = 1.75

- Operador División entera:

El operador "//" el resultado que se devuelve es solo la parte entera de la división.

Ejemplo:

3.5 // 22 = 1.0

6 // 5 = 1

No obstante hay que tener en cuenta que si utilizamos dos operandos enteros, Python determinará que quiere que la variable 
resultado también sea un entero, por lo que el resultado de, por ejemplo, 3 / 2 y 3 // 2 sería el mismo: 1.
Si quisiéramos obtener los decimales necesitaríamos que al menos uno de los operandos fuera un número real, bien indicando los decimales:

r = 3.0 / 2

O bien utilizando la función float() para convertir a entero coma flotante o real:

r = float(3) / 2

- Operador Módulo:

El operador "%" no hace otra cosa que devolver el residuo de la división entre los dos operandos. En el ejemplo, 7 / 2 sería 3, con 1 de resto, luego el residuo es 1.

Ejemplo:

7 % 2 = 1

- Orden de precedencia

El orden de precedencia de ejecución de los operadores aritméticos es:
- Exponente: **
- Negación: -
- Multiplicación, División, División entera, Módulo: *, /, //, %
- Suma, Resta: +, -
Eso quiere decir que se debe usar así:

2**1/12 = 0.16666666666666666

Más igualmente usted puede omitir este orden de precedencia de ejecución de los operadores aritméticos usando paréntesis () anidados entre cada nivel calculo, por ejemplo:

2**(1/12) = 1.0594630943592953

## Operadores Relacionales:

Los valores booleanos son además el resultado de expresiones que utilizan operadores relacionales (comparaciones entre valores): 

- Operador (==):

El operador == evalúa que los valores sean iguales para varios tipos de datos.

Ejemplo: 

9 == 8 = False

10 == 10 = True

"Hola" == 5 = False

"Hola" == "Hola" = True

- Operador (!=):

El operador "!=" evalúa si los valores son distintos.

Ejemplo:

5 != 20 = True

"Comedy" != 10 = True

"Comedy" != "Comedy" = False

- Operador (<):

El operador "<" evalúa si el valor del lado izquierdo es menor que el valor del lado derecho.

Ejemplo:

80 < 5 = False

50 < 100 = True 

Operador (>):

El operador ">" evalúa si el valor del lado izquierdo es mayor que el valor del lado derecho.

Ejemplo: 

1000 > 15 = True

5990 > 8651 = False 

- Operador (<=):

El operador "<=" evalúa si el valor del lado izquierdo es menor o igual que el valor del lado derecho.

Ejemplo: 

5 <= 3 = False

85 <= 100 = True 

500 <= 500 = True

- Operador (>=):

El operador ">=" evalúa si el valor del lado izquierdo es mayor o igual que el valor del lado derecho. 

Ejemplo: 

10 >= 10 = True

52 >= 5 = True 

3 >= 2 = False

### Operadores Lógicos:

Estos son los distintos tipos de operadores con los que puede trabajar con valores booleanos, los llamados operadores lógicos o condicionales:

- Operador (and):

El operador "and" evalúa si el valor del lado izquierdo y el lado derecho se cumple.

Ejemplo: 

True and False = False

- Operador (or):

El operador "or" evalúa si el valor del lado izquierdo o el lado derecho se cumple.

Ejemplo: 

True or False = True

- Operador (not):

El operador "not" devuelve el valor opuesto la valor booleano.

Ejemplo: 

not True = False

not False = True

Bibliografia:

- Operadores aritméticos. (s.f.). Recuperado 7 noviembre, 2019, de https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion3/operadores_aritmeticos.html

- Operadores relacionales. (s.f.). Recuperado 7 noviembre, 2019, de https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion3/operadores_relacionales.html

- Operadores lógicos. (s.f.). Recuperado 7 noviembre, 2019, de https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion4/operadores_logicos.html










