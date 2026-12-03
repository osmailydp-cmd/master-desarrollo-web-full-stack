# LyT Clase 12 — Comandos útiles II

## 1. Introducción

En esta clase del módulo **Linux y la Terminal** aprendimos a trabajar con archivos desde la terminal, utilizando comandos para crear, editar, visualizar y analizar su contenido, así como consultar el espacio ocupado y disponible en el sistema.

### Contenidos de la clase

- `nano`: editor de texto desde la terminal.
- `cat`: mostrar el contenido de archivos.
- `head`: mostrar las primeras líneas de un archivo.
- `tail`: mostrar las últimas líneas de un archivo.
- `more`: visualizar archivos progresivamente por páginas.
- `file`: identificar el tipo de archivo.
- `du`: consultar el espacio ocupado por archivos y directorios.
- `df`: consultar el espacio disponible en los sistemas de archivos.
- `touch`: crear archivos vacíos y actualizar sus marcas de tiempo.
- `wc`: contar líneas, palabras y bytes.

**Repositorio del curso:**

https://github.com/ConquerBlocks/conquerblocks-linux-terminal

---

## 2. Editor de texto Nano

`nano` es un editor de texto que permite crear, abrir y modificar archivos directamente desde la terminal.

### Abrir o crear un archivo

```bash
nano mi_primer_fichero.txt
```

Si el archivo no existe, Nano permite crearlo. Si ya existe, permite modificar su contenido.

### Atajos principales

| Atajo | Función |
|---|---|
| `Ctrl + O` | Guardar el archivo. |
| `Enter` | Confirmar el nombre del archivo. |
| `Ctrl + X` | Salir de Nano. |
| `Ctrl + W` | Buscar texto. |
| `Ctrl + \` | Buscar y reemplazar. |

### Práctica realizada

Creamos y modificamos dos archivos:

```bash
nano mi_primer_fichero.txt
nano otro_fichero.txt
```

Contenido de `mi_primer_fichero.txt`:

```text
permite escribir ficheros de texto
modificar el fichero.
```

Contenido de `otro_fichero.txt`:

```text
prueba
```

Comprobamos su existencia mediante:

```bash
tree
```

Resultado:

```text
.
├── mi_primer_fichero.txt
└── otro_fichero.txt

0 directories, 2 files
```

---

## 3. Visualizar archivos con cat

El comando `cat` permite mostrar directamente en la terminal el contenido de uno o varios archivos.

### Sintaxis

```bash
cat nombre_archivo
```

### Ejemplos realizados

```bash
cat mi_primer_fichero.txt
cat otro_fichero.txt
```

También utilizamos `cat` para consultar un archivo de configuración del sistema:

```bash
cat /etc/passwd
```

Este archivo contiene información de las cuentas de usuario de Linux.

Cada línea representa una cuenta y sus campos están separados por dos puntos (`:`).

Ejemplo:

```text
osmaily:x:1000:1000:Osmaily,,,:/home/osmaily:/bin/bash
```

Los campos principales son:

1. Nombre del usuario.
2. Indicador de contraseña almacenada en otro archivo.
3. UID: identificador del usuario.
4. GID: identificador del grupo principal.
5. Información descriptiva.
6. Directorio personal.
7. Shell de inicio.

**Importante:** las contraseñas cifradas no se almacenan directamente en `/etc/passwd`, sino que se gestionan mediante `/etc/shadow`.

---

## 4. Identificar el tipo de archivo con file

El comando `file` permite identificar el tipo de contenido de un archivo.

### Sintaxis

```bash
file nombre_archivo
```

### Prácticas realizadas

Identificar un archivo:

```bash
file mi_primer_fichero.txt
```

Resultado:

```text
mi_primer_fichero.txt: ASCII text
```

Consultar todos los elementos del directorio:

```bash
file *
```

Consultar los nombres que contienen un punto:

```bash
file *.*
```

Ambos archivos fueron identificados como archivos de texto ASCII.

**Importante:** `file` identifica el contenido del archivo y no se limita a interpretar su extensión.

---

## 5. Consultar información y tamaños con ls

También practicamos las opciones de `ls` para visualizar información de los archivos.

### Listado detallado

```bash
ls -l
```

Muestra información como:

- Permisos.
- Propietario.
- Grupo.
- Tamaño en bytes.
- Fecha de modificación.
- Nombre del archivo.

### Tamaños legibles

```bash
ls -lh
```

La opción `-h` (*human-readable*) permite mostrar los tamaños en unidades fáciles de interpretar, como KB, MB y GB.

### Resultado obtenido

| Archivo | Tamaño |
|---|---:|
| mi_primer_fichero.txt | 57 bytes |
| otro_fichero.txt | 8 bytes |

---

## 6. Consultar espacio ocupado con du

El comando `du` (*Disk Usage*) permite conocer cuánto espacio ocupan los archivos y directorios.

### Mostrar el espacio resumido

```bash
du -s /home/osmaily/
```

Resultado:

```text
378896    /home/osmaily/
```

La opción `-s` muestra únicamente el resumen, sin detallar cada subdirectorio.

### Mostrar el espacio en unidades legibles

```bash
du -sh /home/osmaily/
```

Resultado:

```text
371M    /home/osmaily/
```

La opción `-h` presenta el tamaño en unidades legibles para las personas.

### Diferencias

| Opción | Función |
|---|---|
| `-s` | Mostrar solamente el resumen. |
| `-h` | Mostrar tamaños en unidades legibles. |

---

## 7. Consultar espacio disponible con df

El comando `df` (*Disk Free*) permite consultar el espacio total, ocupado y disponible en los sistemas de archivos.

### Comando utilizado

```bash
df -h
```

La opción `-h` permite visualizar los tamaños en KB, MB o GB.

### Resultados obtenidos en Ubuntu

| Sistema de archivos | Tamaño | Usado | Disponible | Uso |
|---|---:|---:|---:|---:|
| `/dev/sda2` | 19 GB | 13 GB | 5,2 GB | 71% |
| `Compartida-Ubuntu` | 263 GB | 166 GB | 97 GB | 64% |
| `/dev/sr0` | 51 MB | 51 MB | 0 | 100% |

También aparecieron diferentes sistemas de archivos temporales (`tmpfs`).

### Interpretación

- `/dev/sda2`: partición donde está instalado Ubuntu.
- `Compartida-Ubuntu`: unidad compartida entre Ubuntu y Windows mediante VirtualBox.
- `/dev/sr0`: unidad virtual donde están montadas las Guest Additions de VirtualBox.
- `tmpfs`: sistema de archivos temporal que utiliza memoria.

### Diferencia entre du y df

| Comando | ¿Qué permite consultar? |
|---|---|
| `du` | Espacio ocupado por archivos y directorios. |
| `df` | Espacio total, ocupado y disponible en los sistemas de archivos. |

---

## 8. Crear archivos vacíos con touch

El comando `touch` permite crear archivos vacíos cuando todavía no existen.

También permite actualizar las marcas de tiempo de un archivo existente.

### Comando utilizado

Desde el directorio personal:

```bash
touch ficherovacio.txt
```

Después comprobamos su existencia:

```bash
ls
```

El archivo `ficherovacio.txt` apareció en el listado del directorio personal.

Para consultar su tamaño:

```bash
ls -l ficherovacio.txt
```

Si es un archivo recién creado y vacío, su tamaño será de 0 bytes.

**Nota:** este archivo se creó en `/home/osmaily/`, no dentro de `Practica-Clase-12`.

---

## 9. Contar líneas, palabras y bytes con wc

El comando `wc` (*Word Count*) permite contar líneas, palabras y bytes de uno o varios archivos.

### Consultar el manual

```bash
man -L es wc
```

### Contar líneas, palabras y bytes

```bash
wc mi_primer_fichero.txt
```

Resultado:

```text
2  8  57 mi_primer_fichero.txt
```

Interpretación:

- 2: cantidad de líneas.
- 8: cantidad de palabras.
- 57: cantidad de bytes.

### Opciones principales

**Contar líneas:**

```bash
wc -l mi_primer_fichero.txt
```

Resultado:

```text
2 mi_primer_fichero.txt
```

**Contar palabras:**

```bash
wc -w mi_primer_fichero.txt
```

Resultado:

```text
8 mi_primer_fichero.txt
```

**Contar bytes:**

```bash
wc -c mi_primer_fichero.txt
```

Resultado:

```text
57 mi_primer_fichero.txt
```

### Resumen de opciones

| Opción | Función |
|---|---|
| `-l` | Cuenta líneas. |
| `-w` | Cuenta palabras. |
| `-c` | Cuenta bytes. |

### Utilizar comodines con wc

También practicamos el uso de `*.txt` para seleccionar varios archivos.

```bash
wc -w *.txt
```

Resultado:

```text
 8 mi_primer_fichero.txt
 1 otro_fichero.txt
 9 total
```

Se contaron las palabras de cada archivo y se obtuvo el total.

También ejecutamos:

```bash
wc *.txt
```

Resultado:

```text
 2  8 57 mi_primer_fichero.txt
 2  1  8 otro_fichero.txt
 4  9 65 total
```

### Resumen de los resultados

| Archivo | Líneas | Palabras | Bytes |
|---|---:|---:|---:|
| mi_primer_fichero.txt | 2 | 8 | 57 |
| otro_fichero.txt | 2 | 1 | 8 |
| **Total** | **4** | **9** | **65** |

**Nota:** `-c` cuenta bytes, no necesariamente caracteres. Los caracteres acentuados pueden ocupar más de un byte en UTF-8.

---

## 10. Aplicar wc a archivos del sistema

Se utilizó `wc` para contar los registros de archivos de configuración de Ubuntu.

### Contar cuentas de usuario

```bash
wc -l /etc/passwd
```

Resultado:

```text
49 /etc/passwd
```

El archivo contiene 49 líneas correspondientes a cuentas del sistema y usuarios.

### Contar grupos

```bash
wc -l /etc/group
```

Resultado:

```text
78 /etc/group
```

El archivo contiene 78 líneas correspondientes a registros de grupos.

Esto permite aplicar `wc` no solamente a nuestros archivos, sino también a archivos de configuración del sistema.

---

## 11. Mostrar las primeras líneas con head

El comando `head` permite mostrar las primeras líneas de un archivo.

### Comando utilizado

```bash
head /etc/passwd
```

Por defecto, muestra las primeras 10 líneas.

### Indicar la cantidad de líneas

Se puede especificar cuántas líneas queremos visualizar mediante la opción `-n`.

```bash
head -n 3 /etc/passwd
```

Resultado obtenido:

```text
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

En este caso se visualizaron únicamente las primeras 3 líneas del archivo.

---

## 12. Mostrar las últimas líneas con tail

El comando `tail` permite mostrar las últimas líneas de un archivo.

### Comando utilizado

```bash
tail /etc/passwd
```

Por defecto, muestra las últimas 10 líneas.

### Indicar la cantidad de líneas

También se puede especificar la cantidad de líneas mediante `-n`.

```bash
tail -n 3 /etc/passwd
```

Resultado obtenido:

```text
gdm:x:128:134:Gnome Display Manager:/var/lib/gdm3:/bin/false
osmaily:x:1000:1000:Osmaily,,,:/home/osmaily:/bin/bash
vboxadd:x:999:1::/var/run/vboxadd:/bin/false
```

En este caso se visualizaron únicamente las últimas 3 líneas del archivo.

### Diferencia entre head y tail

| Comando | Función |
|---|---|
| `head archivo` | Muestra las primeras 10 líneas. |
| `head -n 3 archivo` | Muestra las primeras 3 líneas. |
| `tail archivo` | Muestra las últimas 10 líneas. |
| `tail -n 3 archivo` | Muestra las últimas 3 líneas. |

**Conclusión:** ambos comandos permiten consultar una parte específica de un archivo sin necesidad de mostrar todo su contenido.

---

## 13. Visualizar archivos por páginas con more

El comando `more` permite visualizar progresivamente el contenido de archivos extensos, avanzando pantalla por pantalla.

### Comando utilizado

```bash
more /etc/passwd
```

A diferencia de `cat`, que muestra directamente todo el contenido, `more` permite recorrer el archivo progresivamente.

### Teclas útiles

| Tecla | Función |
|---|---|
| `Espacio` | Avanzar una pantalla. |
| `Enter` | Avanzar una línea. |
| `q` | Salir del visor. |
| `b` | Retroceder una pantalla cuando está disponible. |

Es especialmente útil para consultar archivos extensos sin mostrar todo su contenido de una sola vez.

---

## 14. Comparación de comandos para visualizar archivos

| Comando | Función |
|---|---|
| `cat` | Mostrar todo el contenido. |
| `head` | Mostrar las primeras 10 líneas por defecto. |
| `tail` | Mostrar las últimas 10 líneas por defecto. |
| `more` | Mostrar el contenido progresivamente por páginas. |

Ejemplos:

```bash
cat /etc/passwd
head /etc/passwd
tail /etc/passwd
more /etc/passwd
```

---

## 15. Resumen general de comandos

| Comando | Función principal | Ejemplo |
|---|---|---|
| `nano` | Crear y editar archivos de texto. | `nano archivo.txt` |
| `cat` | Mostrar contenido de archivos. | `cat archivo.txt` |
| `head` | Mostrar las primeras líneas. | `head archivo.txt` |
| `tail` | Mostrar las últimas líneas. | `tail archivo.txt` |
| `more` | Visualizar archivos por páginas. | `more archivo.txt` |
| `file` | Identificar el tipo de archivo. | `file archivo.txt` |
| `ls -l` | Mostrar listado detallado. | `ls -l` |
| `ls -lh` | Mostrar tamaños legibles. | `ls -lh` |
| `du -s` | Mostrar espacio ocupado resumido. | `du -s carpeta/` |
| `du -sh` | Mostrar espacio ocupado legible. | `du -sh carpeta/` |
| `df -h` | Consultar espacio disponible. | `df -h` |
| `touch` | Crear archivos vacíos. | `touch archivo.txt` |
| `wc` | Contar líneas, palabras y bytes. | `wc archivo.txt` |
| `wc -l` | Contar líneas. | `wc -l archivo.txt` |
| `wc -w` | Contar palabras. | `wc -w archivo.txt` |
| `wc -c` | Contar bytes. | `wc -c archivo.txt` |

---

## 16. Registro de prácticas realizadas

### Comandos y funcionalidades practicados

- [x] Consultar manuales con `man`.
- [x] Consultar el manual de `wc` en español.
- [x] Crear archivos con Nano.
- [x] Modificar archivos con Nano.
- [x] Guardar y salir del editor.
- [x] Visualizar archivos con `cat`.
- [x] Consultar `/etc/passwd`.
- [x] Identificar archivos con `file`.
- [x] Listar archivos con `ls -l` y `ls -lh`.
- [x] Consultar espacio ocupado con `du -s`.
- [x] Consultar espacio ocupado con `du -sh`.
- [x] Consultar espacio disponible con `df -h`.
- [x] Crear archivos vacíos con `touch`.
- [x] Contar líneas con `wc -l`.
- [x] Contar palabras con `wc -w`.
- [x] Contar bytes con `wc -c`.
- [x] Utilizar comodines con `wc *.txt`.
- [x] Aplicar `wc` a `/etc/passwd` y `/etc/group`.
- [x] Mostrar las primeras líneas con `head`.
- [x] Mostrar las últimas líneas con `tail`.
- [x] Controlar la cantidad de líneas con `head -n`.
- [x] Controlar la cantidad de líneas con `tail -n`.
- [x] Visualizar archivos por páginas con `more`.

---

## 17. Conclusión

En esta clase ampliamos nuestros conocimientos sobre la administración de archivos y la consulta de información desde la terminal de Ubuntu.

Aprendimos a crear y modificar archivos con Nano, consultar su contenido con `cat`, identificar su tipo con `file`, conocer sus tamaños con `ls`, analizar el espacio ocupado con `du`, comprobar el espacio disponible con `df` y contar líneas, palabras y bytes mediante `wc`.

También practicamos la visualización selectiva de archivos mediante `head` y `tail`, así como la consulta progresiva de archivos extensos utilizando `more`.

Además, aplicamos estos conocimientos a archivos reales de configuración de Linux, como `/etc/passwd` y `/etc/group`.

La siguiente clase, **Clase 13 — Relación de ejercicios**, permitirá poner en práctica e integrar los comandos estudiados, comprobar su funcionamiento y reforzar los conocimientos adquiridos.
