# COMANDOS DE GIT
>git init: inicializar el git.
>
>git config --global user.name "nombre y apellido" : nos deja "registrarnos" con nuestro nombre y apellido.
>
>git config --global user.email "email@example.com" : nos deja "registrarnos" con nuestro correo. IMPORTANTE QUE SEA EL MISMO QUE EL QUE ESTA EN GITHUB.
>
>git config --global user.name : nos enseña el nombre y apellido que hay en nuestro git.
>
>git config --global user.email : nos enseña el email que hay en nuestro git.
>
>git brach (nombre de nueva rama): crear una nueva rama.
>
>git checkout (nombre de la rama): moverse a una nueva rama creada anteriormente.
>
>nano nombre_del_archivo.md/.txt : crear un nuevo archivo en git.
>
>git status: nos enseña los git que han sido creados, los cuales pueden estar añadidos o no, si no estan añadidos aparecen en rojo, si estan añadidos aparecen en verde.ç
>
>git add . : equivalente a git add all (añade todo los archivos que estan en rojo.
>
>git commit -m "descripcion del commit" : tras haber hecho el add al hacer el commit utilizamos este comando.
>
>git log: nos enseña todos los logs que hay en el momento, es decir todos los commits que hemos hecho hasta el momento.
>
>git log --oneline: nos enseña todos los commits que hemos hecho hasta el momento pero nos lo resume en una linea.
>
>git push origin nombre_de_la_rama: podemos subir el archivo a github (a nuestro repositorio).
>
>git clone "link del repositorio": nos permite descargar el repositorio en el lugar donde hagamos el clone. NO HACE FALTA HACER GIT INIT
>
>git pull origin master: una vez asociado nuestro repositorio podemos descargar el repositorio desde github de nuevo con este comando.
>
>git merge nombre de la otra rama: nos permite unir nuestra rama con la otra rama. Por ejemplo si estamos en la rama master tras haber hecho el checkout desde otra rama (en este caso lo llamamos prueba) al hacer "git merge prueba" nos une la rama master con la rama prueba por lo que todos los archivos de prueba pasan a master.
>
>git reset --hard: borra el commit, el add y el archivo en general. No se puede restaurar el archivo.
>
>git reset --mixed: nos deja el archivo en rojo, sin hacer el add. Para volverlo a subir habria que hacer el add y luego el commit.
>
>git reset --soft: nos deja el archivo en add, esta en verde pero el commit desaparece.
>
>![](https://i.stack.imgur.com/qRAte.jpg)
>
>git fetch: bajamos el archivo a la rama origin master.
>
>git pull: es una fusion entre el fetch y el merge ya que descarga el archivo al directorio y hace el merge con la rama en la que estes. Para tener el repositorio en la rama master hay que hacer el checkout a la rama master y hacer el merge con el.
>
>mkdir nombre del directorio: sirve para crear un nuevo directorio en el lugar en el que estemos.
>
>git rm -r one-of-the-directories: elminar un directorio que no queramos.
>Ejemplo:
>![](https://cdn-13.anonfile.com/X2N9da94n5/31e481a6-1571906961/etcc.png)
>
>git remote add origin (link): enlaza el directorio de github con el git bash. (equivalente a hacer git clone --link-- con >un repositorio vacio)