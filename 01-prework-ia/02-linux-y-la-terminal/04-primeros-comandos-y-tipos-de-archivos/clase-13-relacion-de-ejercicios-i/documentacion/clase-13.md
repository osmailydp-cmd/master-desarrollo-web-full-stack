# LyT Clase 13 — Relación de ejercicios I

## 1. Introducción

En esta clase del módulo **Linux y la Terminal** realizaremos la primera relación de ejercicios prácticos del curso.

El objetivo es poner en práctica los conocimientos adquiridos en las clases anteriores, reforzando el manejo de archivos, directorios, usuarios, grupos, enlaces simbólicos y comodines.

**Material del profesor:**

[Relación de ejercicios I — GitHub](https://github.com/ConquerBlocks/conquerblocks-linux-terminal/blob/master/01_clases/LyT%20Clase%2013%20-%20Relaci%C3%B3n%20de%20ejercicios%20I.md)

[Repositorio del curso](https://github.com/ConquerBlocks/conquerblocks-linux-terminal)

## 2. Preparación del entorno

El profesor utiliza `usuario` como nombre de referencia. En nuestra práctica utilizaremos nuestro usuario real:

- Usuario: `osmaily`
- Directorio personal: `/home/osmaily`

Los ejercicios se realizarán desde Ubuntu, utilizando la terminal.

## 3.Ejercicio 1. Uso básico de comandos de manejo de ficheros y directorios

**Objetivo:** practicar la navegación, creación, copia y consulta de archivos y directorios.

| Estado | Enunciado | Respuesta / Comando |
|:---:|---|---|
| ☑ | Situarnos en el directorio `/home/osmaily`. | `cd ~` |
| ☑ | Comprobar el directorio de trabajo actual. | `pwd` → `/home/osmaily` |
| ☑ | Crear un directorio llamado `conquer`. | `mkdir conquer` |
| ☑ | Situarnos en el directorio `conquer`. | `cd conquer` |
| ☑ | Crear el fichero vacío `prueba1.txt`. | `touch prueba1.txt` |
| ☑ | Copiar `prueba1.txt` como `prueba2.txt` y `prueba3.txt`. | `cp prueba1.txt prueba2.txt`<br>`cp prueba1.txt prueba3.txt` |
| ☑ | Situarnos en el directorio `/home/osmaily`. | `cd ~` |
| ☑ | Copiar el directorio `conquer` como `conquer_copia`. | `cp -r conquer/ conquer_copia` |
| ☑ | Comprobar o listar desde `/home/osmaily` el contenido de ambos directorios en formato largo. | `ls -l /home/osmaily/conquer`<br>`ls -l /home/osmaily/conquer_copia/` |

**Resultado de la comprobación:**

Ambos directorios contienen los siguientes archivos:

- `prueba1.txt`
- `prueba2.txt`
- `prueba3.txt`

Los seis archivos son ficheros vacíos (0 bytes), tal como se solicitó.

## 4. Ejercicio 2 — Ficheros de usuarios y grupos

**Objetivo:** identificar los campos que contienen los archivos de configuración de usuarios y grupos de Linux.

Indicar qué representa cada campo (separado por `:`) y en qué archivo aparece cada una de las siguientes líneas:

**Primera línea:**

```text
usuario:x:1000:1000:usuario,,,:/home/usuario:/bin/bash
```

- [x] Identificar todos los campos.
- [x] Identificar el archivo donde aparece esta información.

**Segunda línea:**

```text
adm:x:4:usuario
```

- [x] Identificar todos los campos.
- [x] Identificar el archivo donde aparece esta información.

**Comandos y conceptos:** `/etc/passwd`, `/etc/group`, UID, GID y estructura de los archivos de configuración.

### Los siete campos de `/etc/passwd`

**Ejemplo de registro:**

```text
osmaily:x:1000:1000:Osmaily,,,:/home/osmaily:/bin/bash
```

Cada campo está separado por dos puntos (`:`).

| N.º | Valor | Significado |
|---:|---|---|
| 1 | `osmaily` | Nombre del usuario. |
| 2 | `x` | Indica que la contraseña cifrada se almacena en `/etc/shadow`, no directamente en `/etc/passwd`. |
| 3 | `1000` | **UID:** identificador numérico del usuario. |
| 4 | `1000` | **GID:** identificador del grupo principal del usuario. |
| 5 | `Osmaily,,,` | Información descriptiva del usuario (campo GECOS). |
| 6 | `/home/osmaily` | Directorio personal del usuario. |
| 7 | `/bin/bash` | Shell asignada al usuario para iniciar sesión. |

**Importante:** la `x` no representa la contraseña; señala que la información de contraseña se gestiona mediante `/etc/shadow`.

### Los cuatro campos de `/etc/group`

**Ejemplo:**

```text
adm:x:4:usuario
```

| N.º | Valor | Significado |
|---:|---|---|
| 1 | `adm` | Nombre del grupo. |
| 2 | `x` | La contraseña del grupo, si existe, se gestiona en `/etc/gshadow`. |
| 3 | `4` | **GID:** identificador numérico del grupo. |
| 4 | `usuario` | Usuario que pertenece al grupo como miembro adicional. |

**Nota:** `/etc/group` contiene información sobre los grupos de Linux y sus miembros adicionales.

### 4.1. Buscar información en archivos con `grep`

| ¿Qué necesito hacer? | Comando |
|---|---|
| Buscar un texto dentro de un archivo. | `grep 'texto' archivo` |
| Buscar un texto e indicar el número de línea. | `grep -n 'texto' archivo` |
| Buscar líneas que comiencen por un texto. | `grep -n '^texto' archivo` |
| Buscar un registro que comience exactamente por `adm:`. | `grep -n '^adm:' /etc/group` |

### 4.2. Mostrar líneas específicas con `sed`

| ¿Qué necesito hacer? | Comando |
|---|---|
| Mostrar solamente la línea 5. | `sed -n '5p' archivo` |
| Mostrar solamente la línea 33. | `sed -n '33p' archivo` |
| Mostrar las líneas 5 y 33. | `sed -n '5p;33p' archivo` |
| Mostrar desde la línea 10 hasta la 15. | `sed -n '10,15p' archivo` |

### 4.3. Significado de los símbolos y opciones

| Símbolo / opción | Significado |
|---|---|
| `^` | Principio de la línea. |
| `$` | Final de la línea. |
| `-n` en grep | Mostrar el número de línea. |
| `-n` en sed | Evitar la impresión automática de todas las líneas. |
| `p` en sed | Imprimir la línea seleccionada. |

### 4.4. Diferencia entre `grep` y `sed`

- **grep:** busca información por su contenido, aunque no conozcamos el número de línea.
- **sed:** permite seleccionar y mostrar líneas específicas cuando conocemos su número.

### 4.5. Ejemplo práctico

Buscar el grupo `adm` en `/etc/group` e identificar su número de línea:

```bash
grep -n '^adm:' /etc/group
```

Si el resultado indica que está en la línea 4, mostrar exclusivamente esa línea:

```bash
sed -n '4p' /etc/group
```

**Conclusión:** `grep` permite localizar información y `sed` permite mostrar líneas específicas sin recorrer todo el archivo.

## 5. Ejercicio 3 — Enlaces a ficheros

**Objetivo:** aprender a crear y consultar enlaces simbólicos.

**Comandos y conceptos:** `cd`, `mkdir`, `nano`, `ln -s`, `ls -l`, `file`.

**Estado: Completado (8/8)**

| Estado | Enunciado | Respuesta / Comando |
|:---:|---|---|
| ☑ | Situarnos en `/home/osmaily`. | `cd ~` |
| ☑ | Crear el directorio `ejercicio3`. | `mkdir ejercicio3` |
| ☑ | Entrar en `ejercicio3` mediante direccionamiento relativo. | `cd ejercicio3/` |
| ☑ | Crear `texto.txt` con el contenido «Este es el ejercicio 3». | `nano texto.txt` |
| ☑ | Comprobar el contenido de `texto.txt`. | `cat texto.txt` |
| ☑ | Crear un enlace simbólico `enlace.lnk` que apunte a `texto.txt`. | `ln -s texto.txt enlace.lnk` |
| ☑ | Mostrar el listado de `ejercicio3` en formato largo. | `ls -l ejercicio3/` (desde `/home/osmaily`) |
| ☑ | Mostrar los tipos de ficheros contenidos en `ejercicio3`. | `file texto.txt enlace.lnk` |

**Resultados verificados:**

Contenido del archivo:

```text
Este es el ejercicio 3
```

Tipos de ficheros:

```text
texto.txt:  ASCII text
enlace.lnk: symbolic link to texto.txt
```

**Concepto aprendido:** `ln -s` crea un enlace simbólico que apunta a otro archivo sin duplicar su contenido.

## 6. Ejercicio 4 — Uso básico de comandos de manejo de ficheros y directorios

**Objetivo:** practicar la creación de estructuras de directorios, edición, copia y movimiento de archivos.

**Comandos y conceptos:** `mkdir`, `cd`, `nano`, `cp`, `mv`, `tree`.

**Estado: Completado**

| Estado | Enunciado | Respuesta / Comando |
|:---:|---|---|
| ☑ | Situarnos en `/home/osmaily`. | `cd ~` |
| ☑ | Comprobar el directorio actual. | `pwd` → `/home/osmaily` |
| ☑ | Crear el directorio `Practica2`. | `mkdir Practica2` |
| ☑ | Entrar en `Practica2` y crear `Primera`, `Segunda` y `Tercera`. | `cd Practica2/` y `mkdir Primera Segunda Tercera` |
| ☑ | Entrar en `Primera` y crear `EV1` y `EV2`. | `cd Primera/` y `mkdir EV1 EV2` |
| ☑ | Crear `f1.txt` dentro de `EV1` con Nano. | `nano EV1/f1.txt` |
| ☑ | Comprobar el contenido de `f1.txt`. | `cat EV1/f1.txt` → `ejercicio 4` |
| ☑ | Acceder a `Tercera` mediante una ruta relativa. | `cd ../Tercera/` |
| ☑ | Copiar `f1.txt` a `Tercera` como `f2.txt`. | Desde `Practica2`: `cp Primera/EV1/f1.txt Tercera/f2.txt` |
| ☑ | Mover `f2.txt` a `Segunda`. | `mv Tercera/f2.txt Segunda/` |
| ☑ | Mostrar el árbol de `/home/osmaily`. | `cd ~` y `tree` |

**Resultado final de la práctica:**

```text
Practica2/
├── Primera/
│   ├── EV1/
│   │   └── f1.txt
│   └── EV2/
├── Segunda/
│   └── f2.txt
└── Tercera/

5 directories, 2 files
```

## 7. Ejercicio 5 — Manejo de comodines

**Objetivo:** practicar la selección de archivos mediante patrones y comodines.

**Comandos y conceptos:** `touch`, `cp`, `mkdir`, comodines `*`, patrones de selección y `ls -lR`.

### Ejercicio 5 — Manejo de comodines

**Estado: Completado (15/15)**

| Estado | Enunciado | Respuesta / Comando |
|:---:|---|---|
| ☑ | Situarnos en `/home/osmaily`. | `cd ~` |
| ☑ | Crear el directorio `ejercicio5`. | `mkdir ejercicio5` |
| ☑ | Entrar en `ejercicio5` mediante una ruta relativa. | `cd ejercicio5/` |
| ☑ | Crear el fichero vacío `texto1.txt`. | `touch texto1.txt` |
| ☑ | Copiar `texto1.txt` como `texto2.txt`. | `cp texto1.txt texto2.txt` |
| ☑ | Copiar `texto1.txt` como `texto3.txt`. | `cp texto1.txt texto3.txt` |
| ☑ | Copiar `texto1.txt` como `texto4.txt`. | `cp texto1.txt texto4.txt` |
| ☑ | Copiar `texto1.txt` como `texto5.txt`. | `cp texto1.txt texto5.txt` |
| ☑ | Crear el directorio `ficheros1`. | `mkdir ficheros1` |
| ☑ | Copiar todos los archivos `.txt` a `ficheros1`. | `cp *.txt ficheros1/` |
| ☑ | Crear el directorio `ficheros2`. | `mkdir ficheros2` |
| ☑ | Copiar los archivos que comienzan por `texto` y terminan en `.txt` a `ficheros2`. | `cp texto*.txt ficheros2/` |
| ☑ | Crear el directorio `ficheros3`. | `mkdir ficheros3` |
| ☑ | Copiar los archivos `texto1.txt`, `texto2.txt` y `texto3.txt` a `ficheros3`. | `cp texto[123].txt ficheros3/` |
| ☑ | Listar `ejercicio5` y sus subdirectorios en formato largo. | `ls -lR` |

**Resultado final verificado:**

```text
ejercicio5/
├── ficheros1/
│   ├── texto1.txt
│   ├── texto2.txt
│   ├── texto3.txt
│   ├── texto4.txt
│   └── texto5.txt
├── ficheros2/
│   ├── texto1.txt
│   ├── texto2.txt
│   ├── texto3.txt
│   ├── texto4.txt
│   └── texto5.txt
├── ficheros3/
│   ├── texto1.txt
│   ├── texto2.txt
│   └── texto3.txt
├── texto1.txt
├── texto2.txt
├── texto3.txt
├── texto4.txt
└── texto5.txt

3 directories, 18 files
```

## 8. Resumen de comandos y conceptos de la clase

| Comando / concepto | Aplicación |
|---|---|
| `cd` | Navegar entre directorios. |
| `pwd` | Consultar la ubicación actual. |
| `mkdir` | Crear directorios. |
| `touch` | Crear archivos vacíos. |
| `cp` | Copiar archivos y directorios. |
| `mv` | Mover o renombrar archivos. |
| `ls -l` | Listar archivos en formato largo. |
| `ls -lR` | Listar recursivamente en formato largo. |
| `nano` | Crear y editar archivos de texto. |
| `ln -s` | Crear enlaces simbólicos. |
| `file` | Identificar tipos de archivos. |
| `tree` | Visualizar estructuras de directorios. |
| `/etc/passwd` | Consultar información de usuarios. |
| `/etc/group` | Consultar información de grupos. |
| `*` | Seleccionar archivos mediante comodines. |

## 9. Registro de progreso

| Ejercicio | Tema | Estado |
|---|---|---|
| 1 | Archivos y directorios | Pendiente |
| 2 | Usuarios y grupos | Pendiente |
| 3 | Enlaces simbólicos | Pendiente |
| 4 | Estructuras y movimiento de archivos | Pendiente |
| 5 | Comodines | Pendiente |

## 10. Objetivo final

Completar los cinco ejercicios comprendiendo el funcionamiento de cada comando y verificando los resultados directamente en Ubuntu.

Al finalizar, documentaremos los comandos utilizados, los resultados obtenidos, las explicaciones de los conceptos nuevos y las capturas de pantalla que permitan demostrar las prácticas realizadas.

**Estado de la clase:** En proceso.

**Siguiente paso:** comenzar el Ejercicio 1.
