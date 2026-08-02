# Resumen de Git

## ¿Qué es Git y para qué sirve?
Git es una herramienta que se instala en la computadora para tener el control 
de las versiones o cambios que se realizan en los proyectos. En sí, funciona 
como un historial completo del proyecto que se está realizando.

Sirve para **conservar el historial del proyecto** y así poder volver a 
versiones anteriores de este. En caso de que surja algún problema, se puede 
regresar a una versión que sí funcionaba para corregirlo o modificarlo sin 
perder todo el progreso del código. Además, **facilita el trabajo colaborativo** 
sin que se sobreescriba el trabajo de los demás.

## ¿Qué diferencia hay entre el repositorio local y el repositorio remoto (GitHub)?
La diferencia principal es el lugar donde se guarda toda la información:

* **Repositorio local:** Es el que guarda la información en el disco duro de 
la computadora, donde se puede modificar y ver el proyecto sin necesidad de 
conexión a internet.
* **Repositorio remoto:** Es el que guarda la información en la nube. Funciona 
como un respaldo seguro en internet de todas las versiones del proyecto, lo que 
permite compartir el trabajo realizado con otras personas.

## ¿Cuáles son los pasos del flujo básico de Git (status, add, commit, push) y qué hace cada uno?
Son los pasos que se ejecutan en Git para trasladar todo el trabajo realizado 
de forma local hacia la nube:

* `git status`: Indica qué archivos han cambiado o qué hay de nuevo desde el 
último guardado.
* `git add`: Realiza la selección de los archivos que se van a incluir en el 
siguiente guardado.
* `git commit`: Guarda localmente esos cambios en el repositorio junto con un 
mensaje explicativo.
* `git push`: Toma todo lo guardado de forma local y se sube al repositorio 
remoto en GitHub como una copia de seguridad en la nube.
