Welcome to the javacurso wiki!

# Curso Git

Abrir Git Bash y meter un proyecto bajo el control de git. 

(ir al directorio donde estan los archivos del proyecto).  
$ cd Adexus/javacurso.    (este es el working Directory)

## Hacer Git dentro del directorio de trabajo.  
(1) $ git init [enter]. (el directorio pasa al controlo de Git). 
  
Git Status para ver los files que no se han agregado con add ni commit). 
 
$ git status. 

## Agregar archivos bajo el control de Git. 

(2) $ git add _archivo1.ext archivo2.ext_. 
(Hacer git status para ver si estan en verde). 

$ git add . [enter] (poner punto si se quiere agregar todos los files "rojos" de una vez). 

Nota: git add solo coloca los archivos en el stagging area. 
## Para hacer commit primero crear un suario con su correo. 
$ git config --global user.email _"martinrome@gmail.com"_.  
 
$ git config --global user.name _"martinrome"_.  
 
**(3) $ git commit -m "_Este es mi primer commit_"**.  
Con el commit se han agregado los archivos al Repositorio local.  

## Para ver el mensaje de commit y el estado despues del commit. 

(4) $ git log. 

$ git reflog.  (para ver los IDs de los commits). 

## Para descartar cambios en un archivo. 

$ git checkout -- _nombrearchivo.extension_.
 
(5) $ git restore _archivo.extension_. (usar esta). 

$ git status.  (debe salir -nothing to commit). 

## Cuando se modifica un archivo (de texto) y se quiere ver la diferencia con la version que esta ya en el repositorio. 

(6) $ git diff _archivo.extension_. 


## Si se borra un archivo se puede recuperar. 

$ git status [enter] (para ver el archivo borrado). 

(7) $ get restore _archivo.extension_ [enter]. 

## Hacer cambios en archivos y guardar en el repositorio como nueva version (o snapshot). 

(8) Hacer los cambios en los archivos, luego:  

$ git status. 

$ git add _archivo.extn_ [enter]. 

$ git commit -m "_cambios en los archivos de codigo_" [enter]. 

## Para ver la ultima version y la anterior. 

(9) $ git log (muestra el ultimo commit y los anteriores con sus mensajes -m de referencia). 

Donde dice (HEAD -> Master) es donde estamos. 

## (10) El archivo .gitignore. 

Crear el archivo dentro del directorio de trabajo y agregar los archivos y carpetas que no se quiere poner bajo el control de git o que no se quiere que forme parte del proyecto. 

$ git status (aparece .gitignore en rojo, hay que agregarlo con add al stagging area)

$ git add .gitignore [enter]. 

$ git commit -m "_se ha agregado un .gitignore_" [enter]. 

## Branch - para crear una version alternativa del programa. 

$ git branch _nombre_new_branch_ (se crea el nuevo branch). 

Crear las carpetas y modicifar los archivos que se requieren, estos cambios no afectan al master todavia.  

$ git checkout _nombre_new_branch_ (cambiamos al ambito del branch). 

$ git add . [enter] (agrega todos los cambios alambito del branch en el que estamos ahora, no afectan al master). 

$ git commit -m "cambios del Nuevo Branch" [enter] (los cambios pasan al repositorio local pero pertenecen al nuevo branch, el master no se ha modificado). 

# Usar GitHub  

- (12) Crear Repositorio en la nube. 
- Click enb New -> nombrar "javacurso". 
- Public. 
- click en "Crear repositorio" (boton verde). 

Se crea repositorio en la nube. 
- Ver el URL en el comando "git remote add origin < URL >. 
- Copiar todo el comando en el gitbash. 

(13) $ git remote add origin < URL > [enter] (Para indicar donde se van a guardar los archivos).
 
$ git push -u origin master [enter] (para actualizar el repositorio remoto creado en la nube, hacerlo estando en el branch "master"). 

Luego refrescar la pagina web para ver los archivos subidos.  

# Clonar un proyecto. 

Desde el Git Bash. Ir al directorio donde estaba el proyecto o a cualquier otro donde se quiere bajar el proyecto. 
  
Copiar de GitHub el < URL > del repositorio. 
Boton "Code" -> Boton Copy. 

(14) $ git clone < URL > [enter] (Se vuelve a crear la carpeta donde estaba el codigo y los archivos que se hiso add/commit en su momento). 

Nota: No incliue los archivos del otro Branch alterno.  



 





 








 




 



