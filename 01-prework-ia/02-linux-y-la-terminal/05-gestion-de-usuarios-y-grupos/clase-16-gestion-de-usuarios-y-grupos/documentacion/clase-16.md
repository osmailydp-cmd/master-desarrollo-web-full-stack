# LyT Clase 16 — Gestión de usuarios y grupos

## 1. Introducción

GNU/Linux es un sistema **multiusuario** que permite administrar diferentes cuentas, grupos y permisos de acceso.

Cada usuario tiene:

- **UID:** identificador único del usuario.
- **GID:** identificador de su grupo principal.
- **Grupo primario:** grupo principal al que pertenece.
- **Grupos secundarios:** grupos adicionales a los que puede pertenecer.

**Repositorio:** https://github.com/ConquerBlocks/conquerblocks-linux-terminal

---

## 2. Tipos de usuarios

| Tipo | Características |
|---|---|
| **Root** | Superusuario con privilegios de administración. UID `0`, directorio `/root`. |
| **Usuarios del sistema** | Cuentas utilizadas por servicios y programas. Generalmente UID `1–999` y sin inicio de sesión interactivo. |
| **Usuarios normales** | Cuentas personales, normalmente con UID desde `1000` y directorio `/home/usuario`. |

---

## 3. Archivos de configuración de usuarios y grupos

| Archivo | Función |
|---|---|
| `/etc/passwd` | Almacena los datos de las cuentas de usuario. |
| `/etc/shadow` | Almacena los hashes de contraseñas y datos de caducidad. |
| `/etc/group` | Contiene los grupos y sus miembros secundarios. |
| `/etc/gshadow` | Guarda información protegida de los grupos. |
| `/etc/default/useradd` | Valores predeterminados de `useradd`. |
| `/etc/adduser.conf` | Configuración predeterminada de `adduser`. |
| `/etc/deluser.conf` | Configuración predeterminada de `deluser`. |
| `/etc/shells` | Lista de shells válidos. |

### 3.1. Estructura de `/etc/passwd`

```text
usuario:x:UID:GID:información:directorio_personal:shell
```

Ejemplo:

```text
osmaily:x:1000:1000:Osmaily,,,:/home/osmaily:/bin/bash
```

La `x` indica que la contraseña no se guarda directamente en este archivo.

### 3.2. Estructura de `/etc/group`

```text
grupo:x:GID:usuarios_secundarios
```

Ejemplo:

```text
adm:x:4:syslog,osmaily
```

Los miembros secundarios aparecen separados por comas.

---

## 4. Gestión de usuarios y grupos

### 4.1. Comandos `sudo`, `su` y `exit`

| Comando | Función |
|---|---|
| `sudo comando` | Ejecuta un comando con permisos de administrador, si está autorizado. |
| `su usuario` | Cambia de usuario sin cargar completamente su entorno de inicio de sesión. |
| `su - usuario` | Cambia de usuario cargando su entorno de inicio de sesión. |
| `su` | Intenta cambiar al superusuario root. |
| `su -` | Intenta iniciar sesión como root con su entorno. |
| `exit` | Finaliza la sesión actual. |
| `Ctrl + D` | Envía fin de entrada; normalmente permite salir de la shell. |

### 4.2. Crear usuarios — `adduser`

| Comando | Función |
|---|---|
| `sudo adduser usuario1` | Crea un usuario, su grupo principal y su directorio personal. |
| `sudo adduser usuario1 grupo1` | Añade un usuario existente a un grupo secundario. |
| `sudo adduser usuario2 --ingroup grupo1` | Crea un usuario con un grupo principal existente. |
| `sudo adduser usuario3 --home /home/otros` | Crea un usuario con un directorio personal específico. |

### 4.3. Eliminar usuarios — `deluser`

| Comando | Función |
|---|---|
| `sudo deluser usuario1` | Elimina la cuenta del usuario. |
| `sudo deluser --remove-home usuario1` | Elimina el usuario y su directorio personal. |
| `sudo deluser --remove-all-files usuario1` | Elimina el usuario y sus archivos, incluso fuera de su carpeta personal. |

**Precaución:** las opciones `--remove-home` y `--remove-all-files` eliminan archivos.

### 4.4. Contraseñas — `passwd`

| Comando | Función |
|---|---|
| `passwd` | Cambia la contraseña del usuario actual. |
| `sudo passwd usuario1` | Establece o cambia la contraseña de otro usuario. |

### 4.5. Crear y eliminar grupos

| Comando | Función |
|---|---|
| `sudo addgroup grupo1` | Crea un grupo. |
| `sudo delgroup grupo1` | Elimina un grupo que no sea primario de algún usuario. |

---

## 5. Modificar usuarios y grupos

### 5.1. Comando `usermod`

Modifica los datos de un usuario existente.

| Comando | Función |
|---|---|
| `sudo usermod -d /home/nuevo usuario1` | Cambia la ruta del directorio personal. |
| `sudo usermod -g grupo1 usuario1` | Cambia el grupo primario. |
| `sudo usermod -u 1500 usuario1` | Cambia el UID. |
| `sudo usermod -l nuevo_usuario usuario1` | Cambia el nombre de la cuenta. |

**Nota:** `-d` cambia la ruta configurada, pero no mueve automáticamente los archivos. Para ello puede utilizarse también `-m`.

### 5.2. Comando `groupmod`

| Comando | Función |
|---|---|
| `sudo groupmod -n grupo_nuevo grupo1` | Cambia el nombre del grupo. |
| `sudo groupmod -g 1500 grupo1` | Cambia su GID. |

### 5.3. Consultar información

| Comando | Función |
|---|---|
| `id osmaily` | Muestra UID, GID y grupos del usuario. |
| `groups osmaily` | Muestra los grupos a los que pertenece. |
| `chfn usuario1` | Modifica información personal de la cuenta, según permisos. |
| `finger usuario1` | Consulta información del usuario, si el programa está instalado. |

---

## 6. Crear usuarios con `useradd`

`useradd` permite crear usuarios con opciones de configuración más específicas que `adduser`.

| Opción | Función |
|---|---|
| `-g` | Grupo primario. |
| `-d` | Directorio personal. |
| `-s` | Shell de inicio. |
| `-m` | Crear el directorio personal. |
| `-k` | Utilizar archivos de plantilla, normalmente `/etc/skel`. |
| `-p` | Recibir un hash de contraseña ya generado, no una contraseña en texto plano. |

**Ejemplo del material:**

```bash
sudo addgroup usuarios
sudo useradd -g usuarios -d /home/usuario2 -s /bin/bash -m -k /etc/skel usuario2
sudo passwd usuario2
```

Este procedimiento crea el grupo, configura el nuevo usuario y establece su contraseña.

---

## 7. Cambiar propietarios — `chown` y `chgrp`

Todos los archivos y directorios tienen un usuario propietario y un grupo asociado.

### 7.1. Comando `chown`

| Comando | Función |
|---|---|
| `sudo chown alumno:alumno fichero.txt` | Cambia el propietario y el grupo. |
| `sudo chown -R alumno:alumno directorio/` | Aplica el cambio a todo el directorio y su contenido. |

### 7.2. Comando `chgrp`

| Comando | Función |
|---|---|
| `sudo chgrp grupo1 texto.txt` | Cambia el grupo de un archivo. |
| `sudo chgrp -R grupo1 directorio/` | Cambia el grupo recursivamente. |

**Opción `-R`:** aplica los cambios de forma recursiva.

---

## 8. Permisos de archivos y directorios

Linux divide los permisos en tres categorías de usuarios:

| Símbolo | A quién se aplica |
|---|---|
| `u` | Usuario propietario. |
| `g` | Grupo. |
| `o` | Otros usuarios. |
| `a` | Todos. |

### 8.1. Tipos de permisos

| Permiso | Archivo | Directorio |
|---|---|---|
| `r` — Lectura | Leer el contenido. | Listar sus nombres. |
| `w` — Escritura | Modificar el contenido. | Crear o eliminar entradas, según los demás permisos. |
| `x` — Ejecución | Ejecutar el archivo. | Acceder o atravesar el directorio. |

### 8.2. Consultar permisos con `ls -l`

```bash
ls -l
```

Ejemplo:

```text
-rw-rw-r-- 1 alumno alumno 11 ene 28 2014 texto.txt
```

| Elemento | Significado |
|---|---|
| `-` | Archivo regular (`d` directorio, `l` enlace simbólico). |
| `rw-` | Permisos del propietario. |
| `rw-` | Permisos del grupo. |
| `r--` | Permisos de otros usuarios. |
| `1` | Número de enlaces duros. |
| `alumno alumno` | Propietario y grupo. |
| `11` | Tamaño en bytes. |
| `ene 28 2014` | Fecha de modificación mostrada. |
| `texto.txt` | Nombre del archivo. |

---

## 9. Comando `chmod` — Cambiar permisos

Permite modificar los permisos de archivos y directorios utilizando dos métodos: **simbólico** y **numérico (octal)**.

### 9.1. Método simbólico

| Símbolo | Función |
|---|---|
| `+` | Añadir permisos. |
| `-` | Quitar permisos. |
| `=` | Establecer exactamente los permisos indicados. |

**Ejemplos:**

| Comando | Función |
|---|---|
| `chmod u+x archivo.sh` | Añade ejecución al propietario. |
| `chmod u-x archivo.sh` | Quita ejecución al propietario. |
| `chmod g+w fichero.txt` | Añade escritura al grupo. |
| `chmod g-rwx fichero.txt` | Quita todos los permisos al grupo. |
| `chmod o-r fichero.txt` | Quita lectura a otros usuarios. |
| `chmod u+wx,g+w,o+w fichero.txt` | Añade permisos diferentes a cada categoría. |
| `chmod a=r fichero.txt` | Deja únicamente lectura para todos. |

### 9.2. Método numérico (octal)

Cada permiso tiene un valor:

| Permiso | Valor |
|---|---|
| Lectura `r` | 4 |
| Escritura `w` | 2 |
| Ejecución `x` | 1 |
| Ninguno `-` | 0 |

Los valores se suman:

| Valor | Permisos |
|---|---|
| `7` | `rwx` |
| `6` | `rw-` |
| `5` | `r-x` |
| `4` | `r--` |
| `0` | `---` |

**Ejemplos:**

| Comando | Resultado |
|---|---|
| `chmod 644 fichero.txt` | Propietario `rw-`, grupo `r--`, otros `r--`. |
| `chmod 664 fichero.txt` | Propietario `rw-`, grupo `rw-`, otros `r--`. |
| `chmod 755 archivo.sh` | Propietario `rwx`, grupo `r-x`, otros `r-x`. |
| `chmod 775 archivo.sh` | Propietario `rwx`, grupo `rwx`, otros `r-x`. |

**Opción recursiva:**

```bash
chmod -R 775 directorio/
```

Aplica permisos al directorio y a su contenido. Debe utilizarse con cuidado, porque también modifica los permisos de los archivos interiores.

---

## 10. Resumen general de comandos

| Comando | Función principal |
|---|---|
| `sudo` | Ejecutar comandos con privilegios administrativos. |
| `su` | Cambiar de usuario. |
| `exit` | Cerrar una sesión de shell. |
| `adduser` | Crear usuarios o añadirlos a grupos. |
| `deluser` | Eliminar usuarios. |
| `passwd` | Cambiar contraseñas. |
| `addgroup` | Crear grupos. |
| `delgroup` | Eliminar grupos. |
| `usermod` | Modificar cuentas de usuario. |
| `groupmod` | Modificar grupos. |
| `id` | Consultar UID, GID y grupos. |
| `groups` | Consultar grupos de un usuario. |
| `chfn` | Modificar información personal. |
| `finger` | Consultar información de usuarios. |
| `useradd` | Crear usuarios con opciones específicas. |
| `chown` | Cambiar propietario y grupo de archivos. |
| `chgrp` | Cambiar el grupo de archivos. |
| `chmod` | Cambiar permisos. |
| `ls -l` | Consultar permisos, propietario y grupo. |

---

## 11. Conclusión

La Clase 16 permite comprender cómo GNU/Linux administra usuarios, grupos y permisos, y cómo controlar el acceso a archivos y directorios mediante comandos de la terminal.

Los comandos principales de esta clase son **`adduser`, `deluser`, `usermod`, `groupmod`, `chown`, `chgrp` y `chmod`**.
