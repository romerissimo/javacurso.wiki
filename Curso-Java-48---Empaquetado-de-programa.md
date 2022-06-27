# Crear el file MANIFESTO.MF

Con el editor cear un nuevo archivo, ingresar estas lineas, respetar los espacios. Al final de la linea de comentario dar ENTER y dejar alli. Es importante por que sino no funciona. Ejemplo de MANIFEST.MF

> Manifest-Version: 1.0

> Created-By: Martin Romero

> Main-class: Bienvenida

> X-COMMENT: Curso Java - dar enter despues de este comentario

> 

# Crear el empaquetado

Colocarse dentro del directorio del Proyecto. Colocar en el comando todas las clases y las imagenes que componen el programa:

**C:\Adexus\javacurso\javacurso\Proyecto>jar cvfm Sistema.jar manifest.mf Bienvenida.class Licencia.class Principal.class images/coca-logo-blanco.png images/coca-logo-trans.png images/icon.png images/logo-coca.png**

manifiesto agregado

agregando: Bienvenida.class(entrada = 3426) (salida = 1926)(desinflado 43%)

agregando: Licencia.class(entrada = 4761) (salida = 2631)(desinflado 44%)

agregando: Principal.class(entrada = 10045) (salida = 4709)(desinflado 53%)

agregando: images/coca-logo-blanco.png(entrada = 18342) (salida = 18347)(desinflado 0%)

agregando: images/coca-logo-trans.png(entrada = 21733) (salida = 21743)(desinflado 0%)

agregando: images/icon.png(entrada = 2837) (salida = 1282)(desinflado 54%)

agregando: images/logo-coca.png(entrada = 84183) (salida = 15554)(desinflado 81%)

**C:\Adexus\javacurso\javacurso\Proyecto>java -jar Sistema.jar**

(se ejecuta el programa. Cerrarlo. Ver que se ha creado el archivo Sistema.jar ejecutable) 

ir al directorio del Proyecto y dar doble click al programa Sistema.jar que es un ejecutable.

