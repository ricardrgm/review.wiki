# Git CLI (cliente GIT)
* Comprobar si tenemos instalado el cliente GIT.`$ git --version`, resultado esperado `git version 2.20.1`
* Si no tenemos instalado el cliente GIT [ free and open source distributed version]( http://git-scm.com/)
# Comandos Básicos
* `$ git init` convierte cualquier directorio en un repositorio de Git. Enlace: [git init](https://github.com/git-guides/git-init)  
* ` $ git clone https://github.com/ricardrgm/recepta.git`  
~~~
Cloning into 'recepta'...
remote: Enumerating objects: 40, done.
remote: Counting objects: 100% (40/40), done.
remote: Compressing objects: 100% (22/22), done.
Receiving objects:  50% (20/40)sed 40 (delta 8), pack-reused 0   eiving objects:  47% (19/40)
Receiving objects: 100% (40/40), 1.51 MiB | 3.24 MiB/s, done.
Resolving deltas: 100% (8/8), done.
situarse en el directorio (master)
~~~
* `$ git status`
~~~
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
si se realiza algún cambio git status
~~~
* `$ git add (fichero modificado | . (todos))`
~~~
$ git add .
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html
~~~
* `$ git commit -m “motivo del update”`
~~~
$ git commit -m "primer cambio de pruebas"
Author identity unknown
*** Please tell me who you are.

Run
Omit --global to set the identity only in this repository.

$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html
~~~
* `$ git push | git push origin master || git push origin new_branch`
* `$ git checkout -b <otrarama>`: Pasar de una rama a otra   
El comando checkout tiene la posibilidad de permitirte crear una rama nueva y moverte a ella en un único paso
* `$ git remote -v` Para saber si tenemos conectado el git local con el remote.
* `$ git remote add origin https://github.com/ricardrgm/Nombrel.git` Conectar GIT local a remote
* `$ git remote rm origin` Desconectar GIT local del remote
* `$ git repo create https//github.com/[repositorio]/[proyecto]` Crear un repositorio Git desde linea de comandos


# Conectar un directorio (project) local a GitHub.
1. `$ echo "# smooth-scroll" >> README.md`
1. `$ git init`
1. `$ git add .`
1. `$ git commit -m "first commit"`
1. `$ git branch -M main`
1. `$ git remote add origin https://github.com/ricardrgm/smooth-scroll.git`
1. `$ git push -u origin main`








