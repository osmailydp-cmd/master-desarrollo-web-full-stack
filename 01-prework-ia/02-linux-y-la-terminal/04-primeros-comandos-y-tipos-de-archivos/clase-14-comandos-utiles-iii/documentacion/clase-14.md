# LyT Clase 14 — Comandos útiles III

## 1. Introducción

En esta clase del módulo **Linux y la Terminal** se estudian comandos para buscar archivos, extraer información, empaquetar, comprimir, redireccionar datos y combinar operaciones desde la terminal.

**Repositorio:** https://github.com/ConquerBlocks/conquerblocks-linux-terminal

---

## 2. Comando `cut` — Extraer campos y caracteres

Permite obtener determinadas columnas o caracteres de un archivo de texto.

| Opción | Función |
|---|---|
| `-d` | Indica el carácter separador de los campos. |
| `-f` | Selecciona uno o varios campos. |
| `-c` | Selecciona posiciones de caracteres. |

**Ejemplos:**

```bash
cut -d ":" -f 1 /etc/passwd
cut -d ":" -f 1,3 /etc/passwd
cut -d ":" -f 1,6 /etc/passwd
cut -c 1-5 archivo.txt
```

| Ejemplo | Resultado |
|---|---|
| `-f 1` | Nombres de usuario. |
| `-f 1,3` | Nombre y UID. |
| `-f 1,6` | Nombre y directorio personal. |
| `-c 1-5` | Primeros cinco caracteres de cada línea. |

---

## 3. Comando `locate` — Búsqueda rápida de archivos

Busca archivos por su nombre utilizando una base de datos del sistema. Generalmente es más rápido que `find`, porque no necesita recorrer los directorios durante cada búsqueda.

### 3.1. Instalación y actualización

| Comando | Descripción / Uso |
|---|---|
| `sudo apt-get update` | Actualiza la lista de paquetes disponibles. |
| `sudo apt-get install mlocate` | Instala el paquete `mlocate` utilizado en el tutorial. |
| `sudo updatedb` | Actualiza la base de datos utilizada por `locate`. |

**Nota:** El tutorial utiliza `mlocate`. En Ubuntu también se utiliza `plocate` como alternativa.

### 3.2. Búsqueda de archivos

| Comando | Descripción / Uso |
|---|---|
| `locate my-file` | Busca rutas que contengan `my-file`. |
| `locate -r 'my-file$'` | Busca rutas que terminen en `my-file`. |
| `locate -c my-file` | Cuenta las coincidencias sin mostrar las rutas. |
| `locate -i my-file` | Busca sin distinguir mayúsculas y minúsculas. |
| `locate -e my-file` | Muestra solamente coincidencias que todavía existen. |

### 3.3. Opciones principales

| Opción | Función |
|---|---|
| `-r` | Permite utilizar expresiones regulares. |
| `$` | Indica el final de la cadena en una expresión regular. |
| `-c` | Muestra la cantidad de coincidencias. |
| `-i` | Ignora mayúsculas y minúsculas. |
| `-e` | Comprueba que las rutas encontradas existan. |

### 3.4. Diferencias entre `find` y `locate`

| Característica | `find` | `locate` |
|---|---|---|
| Método | Recorre directorios. | Consulta una base de datos. |
| Velocidad | Depende de los directorios examinados. | Generalmente más rápido. |
| Archivos recientes | Puede encontrarlos inmediatamente. | Depende de la actualización de la base de datos. |
| Criterios | Nombre, tipo, permisos, tamaño, fecha, propietario, etc. | Principalmente nombres y rutas. |

**Importante:** Si `locate` no encuentra un archivo recién creado, puede ser necesario actualizar su base de datos con `sudo updatedb`.

---

## 4. Comando `find` — Búsqueda avanzada en Linux

Permite buscar archivos y directorios utilizando criterios como nombre, tipo, fecha, propietario, tamaño y permisos.

**Sintaxis general:**

```bash
find [ruta] [opciones] [criterios]
```

### 4.1. Opciones principales

| Opción | Función |
|---|---|
| `-name` | Buscar por nombre. |
| `-iname` | Buscar sin distinguir mayúsculas y minúsculas. |
| `-type f` | Buscar archivos regulares. |
| `-type d` | Buscar directorios. |
| `-type l` | Buscar enlaces simbólicos. |
| `-L` | Seguir enlaces simbólicos durante la búsqueda. |
| `-exec` | Ejecutar una operación con los elementos encontrados. |

### 4.2. Búsqueda por nombre

| Comando | Descripción / Uso |
|---|---|
| `find / -name my-file` | Busca `my-file` en todo el sistema. |
| `find . -name my-file` | Busca desde el directorio actual. |
| `find ~ -name my-file` | Busca desde el directorio personal. |
| `find . -iname my-file` | Busca sin distinguir mayúsculas y minúsculas. |
| `find . -not -name my-file` | Excluye elementos llamados `my-file`. |
| `find . \! -name my-file` | Otra forma de excluir un nombre. |
| `find . -name "*.txt"` | Busca nombres que terminan en `.txt`. |
| `find . -name my-file -delete` | Busca y elimina elementos llamados `my-file`, sin pedir confirmación. |

**Precaución:** La opción `-delete` elimina los elementos encontrados.

### 4.3. Búsqueda por tipo

| Comando | Descripción / Uso |
|---|---|
| `find / -type d` | Busca directorios. |
| `find / -type f` | Busca archivos regulares. |
| `find / -type l` | Busca enlaces simbólicos. |
| `find / -type c` | Busca dispositivos de caracteres. |
| `find / -type b` | Busca dispositivos de bloques. |
| `find / -type f -name my-file` | Busca archivos regulares llamados `my-file`. |

### 4.4. Búsqueda por fecha

| Comando | Descripción / Uso |
|---|---|
| `find / -atime 1` | Archivos cuyo último acceso fue entre 24 y 48 horas atrás. |
| `find / -mtime +2` | Archivos modificados hace al menos tres días completos. |
| `find / -ctime -1` | Archivos cuyo estado cambió hace menos de 24 horas. |
| `find / -mmin -1` | Archivos modificados hace menos de un minuto. |
| `find / -newer my-file` | Archivos modificados después de `my-file`. |

**Opciones de tiempo:**

- `-atime`: último acceso.
- `-mtime`: última modificación del contenido.
- `-ctime`: último cambio de estado o metadatos.
- `-mmin`: modificación medida en minutos.
- `+N`: más de N períodos completos.
- `-N`: menos de N períodos.
- `N`: exactamente N períodos completos.

### 4.5. Búsqueda por propietario y grupo

| Comando | Descripción / Uso |
|---|---|
| `find / -user john` | Busca elementos pertenecientes al usuario `john`. |
| `find / -group classroom` | Busca elementos pertenecientes al grupo `classroom`. |
| `find ~ -user osmaily` | Busca elementos de `osmaily` en su directorio personal. |

### 4.6. Búsqueda por tamaño

| Comando | Descripción / Uso |
|---|---|
| `find / -size 10M` | Busca tamaños que se redondean a 10 MiB. |
| `find / -size +10M` | Busca tamaños que superan 10 unidades completas de MiB. |
| `find / -size -10M` | Busca tamaños inferiores a 10 unidades de MiB, según el redondeo. |
| `find / -size 100c` | Busca elementos de exactamente 100 bytes. |

**Unidades disponibles:**

| Unidad | Significado |
|---|---|
| `c` | Bytes. |
| `k` | Bloques de 1024 bytes (KiB). |
| `M` | Bloques de 1024² bytes (MiB). |
| `G` | Bloques de 1024³ bytes (GiB). |
| `b` | Bloques de 512 bytes. |

**Nota:** `-size` redondea hacia arriba según la unidad utilizada, excepto cuando se indican bytes (`c`).

### 4.7. Búsqueda por permisos

| Comando | Descripción / Uso |
|---|---|
| `find / -perm 644` | Busca permisos exactamente `644`. |
| `find / -perm -644` | Busca elementos que tengan todos los permisos incluidos en `644`. |
| `find / -perm 755` | Busca permisos exactamente `755`. |

**Ejemplo de permisos `644`:**

- Propietario: lectura y escritura (`rw-`).
- Grupo: lectura (`r--`).
- Otros usuarios: lectura (`r--`).

### 4.8. Otras opciones útiles

| Comando | Descripción / Uso |
|---|---|
| `find / -empty` | Busca archivos y directorios vacíos. |
| `find / -readable` | Busca elementos que el usuario actual puede leer. |
| `find / -executable` | Busca elementos ejecutables o directorios que se pueden atravesar. |
| `find . -type f -exec ls -l {} \;` | Ejecuta `ls -l` sobre cada archivo encontrado. |

**Sintaxis de `-exec`:**

```bash
find . -type f -exec ls -l {} \;
```

- `-exec`: ejecuta un comando.
- `{}`: representa cada elemento encontrado.
- `\;`: indica el final del comando.

### 4.9. Rutas utilizadas

| Ruta | Significado |
|---|---|
| `/` | Buscar desde la raíz del sistema. |
| `.` | Buscar desde el directorio actual. |
| `~` | Buscar desde el directorio personal. |

**Ejemplo de búsqueda combinada:**

```bash
find /home/osmaily -type f -name "*.txt" -user osmaily
```

Busca archivos `.txt` pertenecientes a `osmaily`.

---

## 5. Comando `tar` — Empaquetar y comprimir

Agrupa archivos y directorios en un único paquete. El formato `.tar` no comprime por sí solo, pero puede combinarse con gzip o bzip2.

### 5.1. Opciones principales

| Opción | Función |
|---|---|
| `-c` | Crear un paquete. |
| `-x` | Extraer archivos. |
| `-t` | Listar el contenido. |
| `-v` | Mostrar detalles de la operación. |
| `-f` | Indicar el nombre del paquete. |
| `-z` | Comprimir o descomprimir con gzip. |
| `-j` | Comprimir o descomprimir con bzip2. |

### 5.2. Empaquetar sin comprimir — `.tar`

| Comando | Función |
|---|---|
| `tar -cvf paquete.tar archivo1 archivo2` | Empaquetar varios archivos. |
| `tar -cvf paquete.tar directorio/` | Empaquetar un directorio completo. |
| `tar -tvf paquete.tar` | Mostrar el contenido del paquete. |
| `tar -xvf paquete.tar` | Extraer su contenido. |

### 5.3. Empaquetar y comprimir con gzip — `.tar.gz`

| Comando | Función |
|---|---|
| `tar -czvf paquete.tar.gz archivo1 archivo2` | Empaquetar y comprimir varios archivos. |
| `tar -czvf paquete.tar.gz directorio/` | Empaquetar y comprimir un directorio. |
| `tar -xzvf paquete.tar.gz` | Descomprimir y extraer el contenido. |

### 5.4. Empaquetar y comprimir con bzip2 — `.tar.bz2`

| Comando | Función |
|---|---|
| `tar -cjvf paquete.tar.bz2 archivo1 archivo2` | Empaquetar y comprimir varios archivos. |
| `tar -cjvf paquete.tar.bz2 directorio/` | Empaquetar y comprimir un directorio. |
| `tar -xjvf paquete.tar.bz2` | Descomprimir y extraer el contenido. |

**Importante:** Al extraer un paquete, pueden sobrescribirse archivos existentes con los mismos nombres.

---

## 6. Compresión — `gzip`, `bzip2` y ZIP

### 6.1. `gzip` — Comprimir archivos

Comprime archivos individuales en formato `.gz`, sin agrupar varios archivos.

| Comando | Función |
|---|---|
| `gzip -9 archivo` | Comprimir con nivel máximo. |
| `gzip -l archivo.gz` | Consultar información de compresión. |
| `gzip -d archivo.gz` | Descomprimir. |

### 6.2. `bzip2` — Comprimir archivos

Comprime archivos individuales en formato `.bz2`.

| Comando | Función |
|---|---|
| `bzip2 -z archivo` | Comprimir un archivo. |
| `bzip2 -t archivo.bz2` | Comprobar su integridad. |
| `bzip2 -d archivo.bz2` | Descomprimir. |

**Nota:** Si `bzip2 -t` verifica correctamente el archivo, normalmente no muestra ningún mensaje.

### 6.3. Diferencias entre formatos

| Formato | Función |
|---|---|
| `.tar` | Empaqueta sin comprimir. |
| `.gz` | Comprime un archivo con gzip. |
| `.bz2` | Comprime un archivo con bzip2. |
| `.tar.gz` | Empaqueta y comprime con gzip. |
| `.tar.bz2` | Empaqueta y comprime con bzip2. |

**ZIP:** aparece en el índice del material, aunque el PDF no desarrolla comandos específicos de este formato.

---

## 7. Redireccionamiento de entrada, salida y errores

Permite enviar los datos de un comando hacia archivos u otros destinos.

### Flujos estándar

| Número | Flujo | Significado |
|---|---|---|
| `0` | stdin | Entrada estándar. |
| `1` | stdout | Salida estándar. |
| `2` | stderr | Salida de errores. |

### Operadores principales

| Operador | Función | Ejemplo |
|---|---|---|
| `>` | Guardar la salida sobrescribiendo el archivo. | `ls -l > listado.txt` |
| `>>` | Añadir la salida al final del archivo. | `df -h >> listado.txt` |
| `<` | Utilizar un archivo como entrada. | `wc < listado.txt` |
| `2>` | Redireccionar errores. | `comando 2> errores.txt` |
| `2>&1` | Enviar errores al mismo destino que la salida estándar. | `comando 2>&1` |

**Diferencia:**

- `>` reemplaza el contenido anterior.
- `>>` conserva el contenido y añade información.

### Descartar información

```bash
comando > /dev/null
comando 2> /dev/null
```

`/dev/null` descarta la información que recibe.

---

## 8. Pipelines — Tuberías `|`

Permiten conectar comandos: la salida estándar de uno se convierte en la entrada estándar del siguiente.

| Operación | Comando |
|---|---|
| Mostrar un listado por páginas. | `ls -ltr \| more` |
| Filtrar archivos por un texto. | `ls -ltr \| grep futbol` |
| Aplicar dos filtros consecutivos. | `ls -ltr \| grep futbol \| grep txt` |
| Ordenar un archivo alfabéticamente. | `cat futbol.txt \| sort` |
| Ordenar y seleccionar la primera columna. | `cat futbol.txt \| sort \| cut -d " " -f 1` |
| Obtener solamente el primer resultado. | `cat futbol.txt \| sort \| cut -d " " -f 1 \| head -1` |

### Ejemplos combinados de pipelines y redirecciones

| Comando | Función |
|---|---|
| `cut -d ":" -f 1 /etc/passwd \| sort` | Extrae y ordena alfabéticamente los nombres de usuario. |
| `cut -d ":" -f 1 /etc/passwd \| sort > usuarios.txt` | Guarda los nombres ordenados en `usuarios.txt`, reemplazando su contenido si existe. |

**Diferencia:** `|` conecta comandos; `>` guarda el resultado en un archivo.

**Ejemplo adicional:**

```bash
cat archivo.txt | wc
```

Cuenta líneas, palabras y bytes de los datos recibidos.

---

## 9. Ejecutar comandos en segundo plano — `&`

Permite iniciar un comando en segundo plano y continuar utilizando la terminal.

```bash
firefox &
```

Inicia Firefox en segundo plano.

---

## 10. Ejecutar varios comandos — `&&`

Permite encadenar comandos en una misma línea.

El siguiente comando se ejecuta solamente si el anterior termina correctamente.

```bash
ls -ltr && cat futbol.txt && df -h
```

### Comparación de operadores

| Operador | Función |
|---|---|
| `\|` | Envía la salida de un comando al siguiente. |
| `&&` | Ejecuta el siguiente comando si el anterior tuvo éxito. |
| `&` | Ejecuta un comando en segundo plano. |

### Ejemplo de encadenamiento con `&&`

```bash
mkdir prueba && touch ./prueba/prueba.txt
```

Crea el directorio `prueba` y, si la operación se completa correctamente, crea dentro el archivo `prueba.txt`.

**Verificación:**

```bash
tree prueba
```

```text
prueba
└── prueba.txt
```

---

## 11. Otros comandos incluidos en el material

El PDF también repasa herramientas estudiadas anteriormente e incluye el comando `whereis`.

### 11.1. Comando `whereis` — Localizar ejecutables

Permite localizar archivos binarios, páginas del manual y archivos de código fuente asociados a un programa.

**Sintaxis:**

```bash
whereis [opciones] nombre_programa
```

| Comando | Descripción / Uso |
|---|---|
| `whereis firefox` | Busca ejecutables y archivos relacionados con Firefox. |
| `whereis bash` | Busca las ubicaciones asociadas a Bash. |
| `whereis -b firefox` | Busca únicamente archivos binarios. |
| `whereis -m bash` | Busca páginas del manual de Bash. |
| `whereis -s bash` | Busca archivos de código fuente, si están disponibles. |

**Opciones principales:**

| Opción | Función |
|---|---|
| `-b` | Buscar archivos binarios. |
| `-m` | Buscar páginas del manual. |
| `-s` | Buscar archivos de código fuente. |

**Ejemplo:**

```bash
whereis firefox
```

Posible resultado:

```text
firefox: /usr/bin/firefox
```

*El resultado puede variar según la instalación.*

### 11.2. Diferencias entre `find`, `locate` y `whereis`

| Comando | Uso principal |
|---|---|
| `find` | Buscar archivos y directorios utilizando criterios específicos. |
| `locate` | Localizar rápidamente nombres y rutas mediante una base de datos. |
| `whereis` | Localizar ejecutables, manuales y archivos fuente de programas. |

### 11.3. Otros comandos de repaso

| Comando | Función |
|---|---|
| `grep` | Buscar texto mediante patrones. |
| `sort` | Ordenar líneas de texto. |
| `less` | Visualizar archivos y desplazarse por ellos. |
| `tree -L 3` | Mostrar un árbol limitado a tres niveles. |
| `cat -n` | Mostrar líneas numeradas. |
| `wc -m` | Contar caracteres. |

### 11.4. Opciones destacadas de `grep`

| Opción | Función |
|---|---|
| `-n` | Mostrar números de línea. |
| `-i` | Ignorar mayúsculas y minúsculas. |
| `-v` | Mostrar líneas que no coinciden. |
| `-r` | Buscar recursivamente. |
| `-c` | Contar líneas coincidentes. |
| `-w` | Buscar palabras completas. |

---

## 12. Resumen general

| Comando / operador | Uso principal |
|---|---|
| `cut` | Extraer campos y caracteres. |
| `locate` | Buscar nombres rápidamente. |
| `find` | Buscar archivos con criterios. |
| `whereis` | Localizar ejecutables y archivos relacionados. |
| `tar` | Empaquetar y extraer archivos. |
| `gzip` | Comprimir en formato `.gz`. |
| `bzip2` | Comprimir en formato `.bz2`. |
| `tar.gz` | Empaquetar y comprimir con gzip. |
| `tar.bz2` | Empaquetar y comprimir con bzip2. |
| `>` | Sobrescribir una salida en un archivo. |
| `>>` | Añadir información a un archivo. |
| `<` | Leer la entrada desde un archivo. |
| `2>` | Redireccionar errores. |
| `\|` | Conectar comandos. |
| `&` | Ejecutar en segundo plano. |
| `&&` | Encadenar comandos según su resultado. |

---

## 13. Conclusión

La Clase 14 introduce herramientas que amplían las posibilidades de la terminal de Linux: permiten realizar búsquedas avanzadas, localizar ejecutables, extraer información específica, empaquetar y comprimir archivos, controlar las entradas y salidas de los programas y combinar varios comandos para resolver tareas más complejas.
