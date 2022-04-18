Welcome to the javacurso wiki!

# Curso Git

Abrir Git Bash y meter un proyecto bajo el control de git. 

(ir al directorio donde estan los archivos del proyecto).  
$ cd Adexus/javacurso.    (este es el working Directory)

## Hacer Git dentro del directorio de trabajo.  
(1) $ git init. (el directorio pasa al controlo de Git). 
  
Git Status para ver los files que no se han agregado con add ni commit). 
 
$ git status. 

## Agregar archivos bajo el control de Git. 

(2) $ git add archivo1.ext archivo2.ext. 
(Hacer git status para ver si estan en verde). 

$ git add . (poner punto si se quiere agregar todos los files "rojos" de una vez). 

Nota: git add solo coloca los archivos en el stagging area. 
## Para hacer commit primero crear un suario con su correo. 
$ git config --global user.email "martinrome@gmail.com".  
 
$ git config --global user.name "martinrome".  
 
**(3) $ git commit -m "Este es mi primer commit"**.  
Con el commit se han agregado los archivos al Repositorio local.  

## Para ver el mensaje de commit y el estado despues del commit. 

(4) $ git log. 

$ git reflog.  (para ver los IDs de los commits). 

## Para descartar cambios en un archivo. 

$ git checkout -- nombrearchivo.extension.
 
$ git restore archivo.extension. (usar esta). 

$ git status.  (debe salir -nothing to commit). 








 




 



