# Práctica UT1-A2: Documentación con sintaxis Markdown

En esta actividad, usaremos sintaxis Markdown y jugaremos un poco con las posibilidades que tenemos.

## 1. Formatos de texto y listas

`Texto en formato de código`: Poniendo al inicio y al final del texto a resaltar una comilla inversa
**Texto en negrita**: Poniendo al inicio y al final del texto a resaltar dos asteriscos 
*Texto en cursiva*: Poniendo al inicio y al final del texto a resaltar un asterisco
~~Texto Tachado~~: Poniendo al inicio y al final del texto a resaltar dos virguillas
También puntualizar que se pueden combinar estos de distintas maneras, como tener los tres formatos a la vez ~~***de esta manera***~~

### 1.1. Listas de herramientas y pasos de trabajo

**Herramientas habituales en desarrollo web (lista desordenada y anidada):

### 1.1. Listas de herramientas y pasos de trabajo

**Herramientas habituales en desarrollo web (lista desordenada y anidada):**
* Editores de código
  * Visual Studio Code
  * Sublime Text
* Sistemas de control de versiones
  * Git
  * GitHub
* Navegadores web con herramientas de desarrollador
* Gestores de paquetes (npm, Composer)
* Terminales de comandos (Bash, PowerShell)

**Flujo básico de trabajo con Git (lista ordenada):**
1. Modificar o crear los archivos del proyecto en local.
2. Comprobar el estado del repositorio con `git status`.
3. Añadir los cambios al área de preparación (*staging*) con `git add .`.
4. Confirmar los cambios en el historial mediante `git commit`.
5. Subir las confirmaciones al repositorio remoto con `git push`.

## 2. Ejemplos de código y recursos web

Para documentar proyectos técnicos es imprescindible incluir fragmentos de código con resaltado de sintaxis según el lenguaje utilizado.

### 2.1. Bloques de código en distintos lenguajes

**Bloque de código en python**
```python
print("Hello World!")

```

**En C:**
```c
#include <stdio.h>

int main() {
    printf("Hello World!");
    return 0;
}
```

**En C++:**
```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!";
    return 0;
}
```
## 3. Imagen 

![Logo de Markdown](img/images.png)

## 4. Tabla

Nombre | Apellidos | Edad | 
:--- | :---: | ---: |
Pablo | González Prieto | 19 |
Kevin | Parker | 40 |
Cristiano Ronaldo | Dos Santos Aveiro | 41 |
Mark | Evans | 15 |
Roberto | Iniesta Ojea | 63

Es de obligatoria importancia añadir una segunda fila para que sea una tabla, en esta línea además se especifica la alineación del texto

##  5. Cita

> Para hacer una cita debes usar el signo "mayor que" ">"
