# La diferencia básica entre next() y nextLine() es la siguiente:

- next(): Lee hasta que encuentra un espacio (para de leer en el primer espacio).

- nextLine(): Lee toda la línea (para de leer en el salto de línea).

- Ejemplo: 

System.out.println("Introduce un saludo");

Asignamos a este String "saludo" lo que introduce el usuario mediante un next():

String saludo = scanner.next()

Si el usuario introduce “Buenos días” el String "saludo" tendrá como valor únicamente “Buenos” ya que deja de leer cuando encuentra un espacio.

Para solucionar esto hemos de utilizar nextLine(), que leerá todo lo que introduzca el usuario hasta el salto de línea.

- Bibliografía: 

- ¿Cúal es la diferencia entre next() y nextLine() en Java? (2015, 13 junio). Recuperado 12 noviembre, 2019, de https://respuestasit.wordpress.com/2015/06/13/cual-es-la-diferencia-entre-next-y-nextline-en-java/

