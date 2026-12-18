# LyT Clase 15 — Relación de ejercicios II

## 1. Introducción

En esta clase se resolverán tres ejercicios prácticos para aplicar los comandos estudiados en el módulo **Linux y la Terminal**.

**Repositorio:** https://github.com/ConquerBlocks/conquerblocks-linux-terminal

**Material:** [Relación de ejercicios II](https://github.com/ConquerBlocks/conquerblocks-linux-terminal/blob/master/01_clases/LyT%20Clase%2015%20-%20Relaci%C3%B3n%20de%20ejercicios%20II.md)

**Usuario de Ubuntu:** `osmaily`

---

## 2. Ejercicio 1 — Operaciones con el contenido de un fichero

### Preparación 

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | Situarse en `/home/osmaily`. | `cd ~` |
| ☑ | Comprobar el directorio actual. | `pwd` |
| ☑ | Crear el directorio `ejercicio1`. | `mkdir ejercicio1` |
| ☑ | Acceder mediante direccionamiento relativo. | `cd ejercicio1/` |
| ☑ | Crear un fichero de texto con el siguiente contenido utilizando `nano`. | `nano texto.txt` |
| ☑ | Comprobar el contenido del fichero creado. | `cat texto.txt` |

**Contenido del fichero `texto.txt`:**

```text
Nombre;MME;SOM;REDES;APLOF;FOL
Miguel;6;5;7;8;9
Antonio;3;4;2;6;7
Luis;8;8;7;9;9
Sara;2;3;5;6;1
Maria;6;7;5;8;8
```

**Estado: Preparación completada y verificada.**

### Actividades — Ejercicio 1

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | **1.1.** Ordenar alfabéticamente las líneas y guardarlas en `orden.txt`. | `sort texto.txt > orden.txt && cat orden.txt` |
| ☑ | **1.2.** Extraer las columnas 1 y 5 en `notas_aplof.txt`. | `cut -d ";" -f 1,5 texto.txt > notas_aplof.txt && cat notas_aplof.txt` |
| ☑ | **1.3.** Extraer las columnas 1 y 4 en `notas_redes.txt`. | `cut -d ";" -f 1,4 texto.txt > notas_redes.txt && cat notas_redes.txt` |
| ☑ | **1.4.** Extraer las columnas 1 y 6 en `notas_fol.txt`. | `cut -d ";" -f 1,6 texto.txt > notas_fol.txt && cat notas_fol.txt` |
| ☑ | **1.5.** Extraer las columnas 1, 2 y 3, mostrando únicamente las notas de Miguel, en `notas_miguel.txt`. | `grep "^Miguel;" texto.txt \| cut -d ";" -f 1-3 > notas_miguel.txt && cat notas_miguel.txt` |
| ☑ | **1.6.** Mostrar las líneas que contienen `Antonio` en todos los archivos `.txt`. | `grep "Antonio" *.txt` |
| ☑ | **1.7.** Contar líneas, palabras y caracteres de todos los archivos `.txt`. | `wc -lwm *.txt` |

**Resultado de 1.5:**

```text
Miguel;6;5
```

**Resultado de 1.7:**

```text
31  31  395 total
```

**Estado: Ejercicio 1 completado y verificado (7/7 actividades).**

---

## 3. Ejercicio 2 — Información sobre usuarios y grupos

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | **2.1.** Mostrar `/etc/passwd` de forma paginada. | `more -n 5 /etc/passwd` |
| ☑ | **2.2.** Mostrar nombre de usuario, UID y shell de inicio de cada usuario. | `cut -d ":" -f 1,3,7 /etc/passwd` |
| ☑ | **2.3.** Contar los usuarios registrados en `/etc/passwd` utilizando filtros y `wc`. | `cut -d ":" -f 1 /etc/passwd \| wc -l` |
| ☑ | **2.4.** Contar los grupos registrados en el sistema. | `wc -l /etc/group` |
| ☑ | **2.5.** Mostrar únicamente el nombre y GID de cada grupo. | `cut -d ":" -f 1,3 /etc/group` |
| ☑ | **2.6.** Mostrar los miembros secundarios del grupo `osmaily`. | `grep 'osmaily:' /etc/group \| cut -d ":" -f 4` |

**Resultados verificados:**

- **Usuarios registrados:** 49.
- **Grupos registrados:** 78.
- **Usuario `osmaily`:** `osmaily:1000:/bin/bash`.
- **Grupo `osmaily`:** sin miembros secundarios registrados (cuarto campo vacío).

**Estado: Ejercicio 2 completado y verificado (6/6 actividades).**

---

## 4. Ejercicio 3 — Comandos

### Ejercicio 3 — Comandos

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | **3.1.** Localizar la ubicación del programa ejecutable `nano`. | `whereis nano` |
| ☑ | **3.2.** Desde `/home/osmaily`, listar `/etc/init.d` mediante ruta relativa como superusuario, esperar 3 segundos y mostrar el árbol de `/etc/rc2.d` como superusuario, todo en una misma línea. | `cd /home/osmaily && sudo ls ../../etc/init.d && sleep 3 && sudo tree ../../etc/rc2.d` |
| ☑ | **3.3.** Contar los archivos de `/etc` que terminan en `.conf`, utilizando tuberías y redirecciones. | `ls -1 /etc/*.conf \| wc -l > informacion.txt && cat informacion.txt` |
| ☑ | **3.4.** Crear `volcado.txt` con la cantidad de archivos de `/var/log` que terminan en `.log`. | `ls -l /var/log/*.log \| wc -l > volcado.txt && cat volcado.txt` |

**Resultados verificados:**

- **3.1:** ejecutable `nano` localizado en `/usr/bin/nano`.
- **3.2:** listado de `/etc/init.d` y árbol de `/etc/rc2.d` generados correctamente; el árbol mostró **24 enlaces simbólicos**.
- **3.3:** **34** archivos `.conf`.
- **3.4:** **11** archivos `.log`.

**Estado: Ejercicio 3 completado y verificado (4/4 actividades).**
