Welcome to the javacurso wiki!

# Curso Git

Abrir Git Bash y meter un proyecto bajo el control de git. 

(ir al directorio donde estan los archivos del proyecto).  
$ cd Adexus/javacurso    (este es el working Directory)

## Hacer Git dentro del directorio de trabajo.  
(1) $ git init [enter] (el directorio pasa al controlo de Git). 
  
Git Status para ver los files que no se han agregado con add ni commit). 
 
$ git status 

## Agregar archivos bajo el control de Git. 

(2) $ git add _archivo1.ext archivo2.ext_ 
(Hacer git status para ver si estan en verde). 

$ git add . [enter] (poner punto si se quiere agregar todos los files "rojos" de una vez). 

Nota: git add solo coloca los archivos en el stagging area. 
## Para hacer commit primero crear un suario con su correo 
$ git config --global user.email _"martinrome@gmail.com"_  
 
$ git config --global user.name _"martinrome"_  
 
**(3) $ git commit -m "_Este es mi primer commit_"**  
Con el commit se han agregado los archivos al Repositorio local  

## Para ver el mensaje de commit y el estado despues del commit 

(4) $ git log 

$ git reflog  (para ver los IDs de los commits)

## Para descartar cambios en un archivo 

$ git checkout -- _nombrearchivo.extension_
 
(5) $ git restore _archivo.extension_. (usar esta). 

$ git status.  (debe salir -nothing to commit). 

## Cuando se modifica un archivo (de texto) y se quiere ver la diferencia con la version que esta ya en el repositorio. 

(6) $ git diff _archivo.extension_


## Si se borra un archivo se puede recuperar. 

$ git status [enter] (para ver el archivo borrado). 

(7) $ git restore _archivo.extension_ [enter] 

## Hacer cambios en archivos y guardar en el repositorio como nueva version (o snapshot). 

(8) Hacer los cambios en los archivos, luego:  

$ git status 

$ git add _archivo.extn_ [enter]

$ git commit -m "_cambios en los archivos de codigo_" [enter] 

## Para ver la ultima version y la anterior. 

(9) $ git log (muestra el ultimo commit y los anteriores con sus mensajes -m de referencia). 

Donde dice (HEAD -> Master) es donde estamos. 

## (10) El archivo .gitignore. 

Crear el archivo dentro del directorio de trabajo y agregar los archivos y carpetas que no se quiere poner bajo el control de git o que no se quiere que forme parte del proyecto. 

$ git status (aparece .gitignore en rojo, hay que agregarlo con add al stagging area)

$ git add .gitignore [enter]. 

$ git commit -m "_se ha agregado un .gitignore_" [enter] 

## Branch - para crear una version alternativa del programa. 

$ git branch _nombre_new_branch_ (se crea el nuevo branch). 

Crear las carpetas y modicifar los archivos que se requieren, estos cambios no afectan al master todavia.  

$ git checkout _nombre_new_branch_ (cambiamos al ambito del branch). 

$ git add . [enter] (poner el punto, agrega todos los cambios alambito del branch en el que estamos ahora, no afectan al master). 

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
  
Copiar de GitHub el < URL > del repositorio 

Boton "Code" -> Boton Copy. 

(14) $ git clone < URL > [enter] (Se vuelve a crear la carpeta donde estaba el codigo y los archivos que se hiso add/commit en su momento). 

Nota: No incliue los archivos del otro Branch alterno.  

# Ramas y Branches

<img width="512" alt="image" src="https://user-images.githubusercontent.com/26863675/164138002-44115d9a-5097-4c1d-a24f-a7d728a772bc.png">

(15) Si cambio en GitHub, para que aparezca en el repositorio Local:  

$ git pull [enter] (estar en el branch "master"). 

## Fetch. Compara los archivos locales con los de GitHub. Si hay diferencias pide hacer un "git pull". 

$ git fetch [enter]  (puede que diga que todo está bien, hacer un "git pull" de todas maneras). 

# Como merge branches

- Alguien (otro) quiere hacer cambios en el codigo pero sin afectar todavia al master)
- (otro) hace los cambios en el archivo o los archivos
- Los archivos se marcan como "modificados" (git status) en "master"

Entonces (el otro) crea la rama: agregaTexto

$ git branch _agregaTexto_

Luego se mueve a la nueva rama:

(18) $ git checkout _agregaTexto_

$ git add .

$ git commit -m "_Se agrega texto_"

Luego el maste pruede seguir haciendo cambios a los archivos, hace add y commit tambien.

## Hacer merge desde el master

Hecho lo anterior, para juntar el codigo cambiado de la branch con el codigo del master se hace "merge"

$ git checkout master

(19) $ git merge _agregaTexto_ (hacerlo desde el "master" branch)

Si sale "conflicto", revise los archivos, aparece señalado el conflicto para que el "master" elija los cambios que se van a quedar. Luego hacer add y commit

$ git add .

$ git commit -m "_Se resuelve el conflicto_"

$ git push -u origin master (para subir los cambios ya revisados al repositorio en la nube)

# Agregar un colaborador

Entrar a GitHub como el master

- Ir al repositorio (ejemplo: javacurso)

- Ir a "Settings" (a pa derecha, arriba)

- Click en "Colaborators"

- Clickl en "add people"

Poner "nombre de usuario" No el correo.

Click en "add < _usuario_ > to this repository"

Se envia una invitación al correo del < _usuario_ > 

<usuario> acepta, y en si gitHub ya se ve el repositorio "javacurso"

# Revertir a un commit , eliminar cambios

(20) $ git reflog (para ver el historial de commits y sus IDs)

_NOTA: En MAC el simbolo "~" se obtiene con las teclas "<option> + Ñ"_

$ git reset --hard HEAD~2 (Elimina los ultimos 2 commits y sus archivos de registro)

 









 





 








 




 



