# UT1-A3 Práctica guiada de Git y GitHub I

# 1. Comandos que debes conocer

| Comando       | Función                           |
|---------------|-----------------------------------|
| `git clone`   | Clonar un repositorio             |
| `git status`  | Consultar el estado               |
| `git add`     | Añadir cambios al staging         |
| `git commit`  | Crear un commit                   |
| `git push`    | Subir cambios                     |
| `git pull`    | Descargar e integrar cambios      |
| `git fetch`   | Descargar información remota      |
| `git branch`  | Consultar/gestionar ramas         |
| `git switch`  | Cambiar de rama                   |
| `git merge`   | Fusionar ramas                    |
| `git log`     | Consultar historial               |
| `git diff`    | Ver diferencias                   |
| `git remote`  | Gestionar repositorios remotos    |
| `git restore` | Recuperar/restaurar archivos      |

# 2. Conceptos fundamentales

Antes de comenzar, debemos diferenciar varios conceptos.

### 2.1 Git

Git es un **sistema de control de versiones distribuido**.

Permite guardar la evolución de un proyecto mediante commits.

Git funciona principalmente en nuestro ordenador.

### 2.2 GitHub

GitHub es una plataforma que permite alojar repositorios Git y colaborar
con otras personas.

``` text
                 GITHUB
                   │
        ┌──────────┴──────────┐
        │                     │
   Repositorio A         Repositorio B
        │                     │
     Alumno A              Alumno B
```

Git y GitHub **no son lo mismo**.

Git es la herramienta de control de versiones.

GitHub es una plataforma que puede alojar repositorios Git y
proporcionar herramientas de colaboración.


# 3. Preparación

Necesitas:

-   Un ordenador con Git instalado.
-   Una cuenta de GitHub.
-   Acceso a Internet.
-   Un editor de texto.
-   Una terminal.

Comprueba que Git está instalado.

``` bash
git --version
```

### Resultado obtenido

``` text
git version 2.43.0
```


# 4. Configuración inicial de Git

Git necesita conocer nuestra identidad.

Configura tu nombre.

``` bash
git config --global user.name "TU NOMBRE"
```

Configura el correo electrónico asociado a GitHub.

``` bash
git config --global user.email "TU_CORREO_DE_GITHUB"
```

Comprueba la configuración.

``` bash
git config --global --list
```


### Evidencia

``` text
credential.helper=store
user.email=pabloglezprieto2007@gmail.com
user.name=Pablo González Prieto
```


# 5. Crear un repositorio de prueba en GitHub

Crea un nuevo repositorio en GitHub con las siguientes características:

- Nombre del repositorio: giteando_nombrealumno
- Visibilidad: público
- Descripción: Repositorio para practicar GIT
- Licencia: Apache

### Evidencia

![Repositorio creado](img/primerpaso.png)



# 6. Clonar un repositorio

Clonar significa crear en nuestro ordenador una copia de un repositorio
remoto.

Primero crea una carpeta para las prácticas. La crearemos en el home del usuario:

``` bash
mkdir -p ~/practicas-git
```

Entra en ella:

``` bash
cd ~/practicas-git
```

Ahora clona el repositorio:

``` bash
git clone URL_DEL_REPOSITORIO
```
>NOTA: recueda que hemos configurado claves y por lo tanto debes usar la url que corresponde a SSH y no ha HTTPS



Comprueba qué directorio se ha creado:

``` bash
ls
```

Entra en el repositorio:

``` bash
cd giteando_nombrealumno
```

Comprueba que estás dentro:

``` bash
pwd
```


# 7. Comprobar el estado del repositorio

Uno de los comandos más importantes de Git es:

``` bash
git status
```

Este comando permite conocer el estado actual del repositorio.

Si acabamos de clonar el repositorio, deberíamos tener un estado limpio.

### Evidencia

``` text
En la rama main
Tu rama está actualizada con 'origin/main'.

nada para hacer commit, el árbol de trabajo está limpio
```


# 8. Examinar el repositorio remoto

Utiliza:

``` bash
git remote -v
```

### Evidencia

``` text
origin	git@github.com:pabloglez9/giteando_nombrealumno.git (fetch)
origin	git@github.com:pabloglez9/giteando_nombrealumno.git (push)
```

### ¿Qué significa `origin`?

`origin` es simplemente el nombre que Git asigna normalmente al
repositorio remoto desde el que hemos clonado.

No es obligatorio llamarlo `origin`, pero es la convención habitual.

### Evidencia

``` text
origin	git@github.com:pabloglez9/giteando_nombrealumno.git (fetch)
origin	git@github.com:pabloglez9/giteando_nombrealumno.git (push)
```


# 9. Consultar las ramas

Ejecuta:

``` bash
git branch
```

La rama actual aparecerá marcada con `*`.

También puedes utilizar:

``` bash
git branch -a
```

Este comando muestra las ramas locales y las ramas remotas conocidas.

### Evidencia

``` text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
ets@ets-VirtualBox:~/pr
```


# 10. Consultar el historial

Ejecuta:

``` bash
git log
```

Puede aparecer bastante información.

Para obtener un historial más compacto:

``` bash
git log --oneline
```

Una versión especialmente útil:

``` bash
git log --oneline --graph --decorate --all
```

### Evidencia

``` text
* 70df5f7 (HEAD -> main, origin/main, origin/HEAD) Initial commit
```


# 11. Crear nuestro primer cambio

Vamos a modificar el proyecto.

Comprueba primero los archivos:

``` bash
ls -la
```

Abre el proyecto con tu editor.

Por ejemplo, si utilizas VS Code:

``` bash
code .
```

Crea un archivo llamado:

``` text
alumno.md
```

Dentro escribe:

``` markdown
# Datos del alumno

- Nombre:
- Apellidos:
- Usuario de GitHub:
- Curso:
```

Completa tus datos.


# 12. Comprobar qué ha cambiado

Ejecuta:

``` bash
git status
```

Git debería indicar que existe un archivo nuevo.

### Evidencia

``` text
En la rama main
Tu rama está actualizada con 'origin/main'.

Archivos sin seguimiento:
  (usa "git add <archivo>..." para incluirlo a lo que será confirmado)
	alumno.md

no hay nada agregado al commit pero hay archivos sin seguimiento presentes (usa "git add" para hacerles seguimiento)
```


# 13. Git y las tres zonas

Es importante comprender este concepto.

Git trabaja con diferentes estados:

``` text
            WORKING TREE
                 │
                 │ git add
                 ▼
          STAGING AREA
                 │
                 │ git commit
                 ▼
          REPOSITORY
```

Podemos comprobar los cambios con:

``` bash
git diff
```

Si el archivo todavía no está preparado para commit, Git puede mostrar
sus diferencias.


# 14. Añadir un archivo al staging

Ejecuta:

``` bash
git add alumno.md
```

Comprueba el estado:

``` bash
git status
```

Ahora el archivo debería aparecer preparado para realizar un commit.

### Evidencia

``` text
En la rama main
Tu rama está actualizada con 'origin/main'.

Cambios a ser confirmados:
  (usa "git restore --staged <archivo>..." para sacar del área de stage)
	nuevos archivos: alumno.md
```


# 15. Crear nuestro primer commit

Un commit representa un punto concreto en la historia del proyecto.

Ejecuta:

``` bash
git commit -m "Añadir información del alumno"
```

Comprueba el estado:

``` bash
git status
```

### Evidencia

``` text
[main 1989c64] Añadir información del alumno
 1 file changed, 8 insertions(+)
 create mode 100644 alumno.md

En la rama main
Tu rama está adelantada a 'origin/main' por 1 commit.
  (usa "git push" para publicar tus commits locales)

nada para hacer commit, el árbol de trabajo está limpio
```


# 16. Consultar nuestro commit

Ejecuta:

``` bash
git log --oneline -5
```

También:

``` bash
git show --stat
```

Y:

``` bash
git show
```

### Evidencia

``` text
1989c64 (HEAD -> main) Añadir información del alumno
70df5f7 (origin/main, origin/HEAD) Initial commit

commit 1989c642ce14deeba3e9e58ed81b12658fdda0c1 (HEAD -> main)
Author: Pablo González Prieto <pabloglezprieto2007@gmail.com>
Date:   Mon Nov 30 21:51:16 2026 +0000

    Añadir información del alumno

 alumno.md | 8 ++++++++
 1 file changed, 8 insertions(+)

commit 1989c642ce14deeba3e9e58ed81b12658fdda0c1 (HEAD -> main)
Author: Pablo González Prieto <pabloglezprieto2007@gmail.com>
Date:   Mon Nov 30 21:51:16 2026 +0000

    Añadir información del alumno

diff --git a/alumno.md b/alumno.md
new file mode 100644
index 0000000..4f57c3f
--- /dev/null
+++ b/alumno.md
@@ -0,0 +1,8 @@
+```markdown
+# Datos del alumno
+
+- Nombre: Pablo
+- Apellidos: González Prieto
+- Usuario de GitHub: pabloglez9
+- Curso: 1 DAW
+```
```


# 17. Enviar nuestro commit a GitHub

Hasta ahora el commit existe solamente en nuestro repositorio local.

Para enviarlo al repositorio remoto:

``` bash
git push origin main
```


Comprueba GitHub.

### Evidencia

![Repositorio actualizado](img/segundopaso.png)


# 18. Crear una rama

Las ramas permiten trabajar en nuevas funcionalidades sin modificar
directamente la rama principal.

Vamos a crear una rama llamada:

``` text
mi-funcionalidad
```

Ejecuta:

``` bash
git branch mi-funcionalidad
```

Comprueba las ramas:

``` bash
git branch
```
### Evidencia

``` text
* main
  mi-funcionalidad
```

# 19. Cambiar a la nueva rama

Puedes cambiar de rama con:

``` bash
git switch mi-funcionalidad
```

Comprueba:

``` bash
git branch
```

También puedes comprobarlo mediante:

``` bash
git status
```


# 20. Crear una rama y cambiar a ella directamente

La operación anterior puede realizarse en un solo comando:

``` bash
git switch -c otra-funcionalidad
```

Como ya no necesitamos esa rama, vuelve a `main`:

``` bash
git switch main
```

Y elimina la rama de prueba:

``` bash
git branch -d otra-funcionalidad
```


# 21. Crear una funcionalidad en nuestra rama

Cambia a:

``` bash
git switch mi-funcionalidad
```

Crea un archivo:

``` text
presentacion.md
```

Contenido:

``` markdown
# Mi presentación

## Sobre mí

Escribe aquí una breve presentación.

## Tecnologías

- Git
- GitHub
- Linux
- Markdown
```

Comprueba:

``` bash
git status
```

Añade el archivo:

``` bash
git add presentacion.md
```

Crea el commit:

``` bash
git commit -m "Añadir presentación del alumno"
```


# 22. Consultar el historial de ramas

Ejecuta:

``` bash
git log --oneline --graph --decorate --all
```

Observa que el historial empieza a mostrar diferentes líneas de
desarrollo.

### Evidencia

``` text
* 0677fc6 (HEAD -> mi-funcionalidad) Añadir presentación del alumno
* 1989c64 (origin/main, origin/HEAD, main) Añadir información del alumno
* 70df5f7 Initial commit
```


# 23. Publicar nuestra rama en GitHub

Hasta ahora la rama solo existe localmente.

Publícala:

``` bash
git push -u origin mi-funcionalidad
```

El parámetro `-u` establece la relación entre nuestra rama local y la
rama remota.

A partir de ahora podremos utilizar simplemente:

``` bash
git push
```

y:

``` bash
git pull
```

### Evidencia

![Brach github](img/tercerpaso.png)


# 24. Fusionar una rama

Volvemos a la rama principal:

``` bash
git switch main
```

Actualizamos la información del remoto:

``` bash
git pull
```

Fusionamos la rama:

``` bash
git merge mi-funcionalidad
```

Comprueba:

``` bash
git status
```

Y:

``` bash
git log --oneline --graph --decorate --all
```


# 25. ¿Qué ha ocurrido?

Hemos pasado de:

``` text
main
  │
  ├── commit
  │
  └── mi-funcionalidad
          │
          └── commit
```

a integrar los cambios de la rama de funcionalidad en `main`.

Si Git puede realizar la integración automáticamente, no tendremos que
intervenir.


# 26. `.gitignore`

No todos los archivos deben formar parte de un repositorio.

Ejemplos:

``` text
.env
*.log
__pycache__/
node_modules/
.vscode/
.idea/
.DS_Store
```

Crea un archivo:

``` text
.gitignore
```

Añade:

``` gitignore
*.log
.env
.DS_Store
```


# 27. Comprobar `.gitignore`

Crea un archivo de prueba:

``` bash
touch prueba.log
```

Comprueba:

``` bash
git status
```

El archivo `prueba.log` no debería aparecer como archivo pendiente.

Comprueba también:

``` bash
git status --ignored
```

### Evidencia

``` text
En la rama main
Tu rama está adelantada a 'origin/main' por 1 commit.
  (usa "git push" para publicar tus commits locales)

Archivos sin seguimiento:
  (usa "git add <archivo>..." para incluirlo a lo que será confirmado)
	.gitignore

Archivos ignorados:
  (usa "git add -f <archivo>..." para incluirlo a lo que será confirmado)
	prueba.log

no hay nada agregado al commit pero hay archivos sin seguimiento presentes (usa "git add" para hacerles seguimiento)
```


# 28. Error frecuente: añadir un archivo sensible

Imagina que creamos:

``` text
configuracion.env
```

con:

``` text
PASSWORD=123456
```

**Esto NO debe subirse a GitHub.**

La solución correcta es utilizar `.gitignore`.

Añade:

``` gitignore
.env
```

Si el archivo nunca se añadió al repositorio, Git lo ignorará.


# 29. Recuperar un archivo antes del commit

Crea un archivo:

``` bash
echo "texto de prueba" > prueba.txt
```

Comprueba:

``` bash
git status
```

Ahora modifica el archivo:

``` bash
echo "segunda línea" >> prueba.txt
```

Comprueba:

``` bash
git diff
```

Si quieres descartar las modificaciones:

``` bash
git restore prueba.txt
```

Comprueba:

``` bash
git status
```

> **Cuidado:** `git restore` puede descartar cambios locales.


# 30. Quitar un archivo del staging

Crea:

``` bash
touch temporal.txt
```

Añádelo:

``` bash
git add temporal.txt
```

Comprueba:

``` bash
git status
```

Ahora quítalo del staging:

``` bash
git restore --staged temporal.txt
```

Comprueba:

``` bash
git status
```

El archivo seguirá existiendo, pero ya no estará preparado para commit.
