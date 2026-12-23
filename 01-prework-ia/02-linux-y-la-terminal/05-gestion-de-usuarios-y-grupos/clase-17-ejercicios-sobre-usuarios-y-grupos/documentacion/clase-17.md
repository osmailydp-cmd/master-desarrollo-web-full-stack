# LyT Clase 17 — Ejercicios sobre gestión de usuarios y grupos

## 1. Introducción

En esta clase del módulo **Linux y la Terminal** se aplican los conocimientos sobre creación, modificación y eliminación de usuarios y grupos, así como la administración de propietarios y permisos.

**Usuario principal de Ubuntu:** `osmaily`

**Repositorio:** https://github.com/ConquerBlocks/conquerblocks-linux-terminal

---

## 2. Ejercicio 1 — Información sobre usuarios y grupos

**Objetivo:** Consultar los archivos de configuración y extraer información mediante filtros.

## 2. Ejercicio 1 — Información sobre usuarios y grupos

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | **1.1.** Mostrar `/etc/passwd` de forma paginada. | `more /etc/passwd` |
| ☑ | **1.2.** Mostrar nombre de usuario, UID y shell de inicio de cada usuario. | `cut -d ":" -f 1,3,7 /etc/passwd` |
| ☑ | **1.3.** Contar los usuarios registrados utilizando filtros y `wc`. | `cut -d ":" -f 1 /etc/passwd \| wc -l` |
| ☑ | **1.4.** Contar los grupos registrados en el sistema. | `wc -l /etc/group` |
| ☑ | **1.5.** Mostrar únicamente el nombre y GID de cada grupo. | `cut -d ":" -f 1,3 /etc/group` |
| ☑ | **1.6.** Mostrar los miembros secundarios del grupo `osmaily`. | `grep "osmaily:" /etc/group \| cut -d ":" -f 4` |

### Resultados verificados

- **Usuarios registrados:** 52.
- **Grupos registrados:** 81.
- **Grupo `osmaily`:** GID `1000`, sin miembros secundarios registrados.
- **Usuarios adicionales identificados:** `usurio1`, `usuario1` y `usuario2`.

**Estado: Ejercicio 1 completado y verificado (6/6 actividades).**

---

## 3. Ejercicio 2 — Crear usuarios y grupos en modo gráfico

**Objetivo:** Administrar usuarios desde la interfaz gráfica y comprobar cómo afectan los permisos al acceso a los archivos.

### 3.1. Creación y configuración

#### Herramienta gráfica utilizada: Users and Groups

La aplicación predeterminada **Configuración → Usuarios** de Ubuntu no ofrecía las opciones necesarias para gestionar grupos ni acceder a determinados ajustes avanzados.

Para disponer de estas funciones, se instaló una herramienta adicional:

1. Abrir el **Centro de aplicaciones** de Ubuntu.
2. Escribir `user` en el buscador.
3. Localizar e instalar la aplicación **Users and Groups**.
4. Abrir **Mostrar aplicaciones** desde el escritorio de Ubuntu.
5. Buscar `user` y ejecutar **Usuarios y grupos**.
6. Desde la ventana **Ajustes de los usuarios**, acceder a:
   - **Ajustes avanzados → Avanzado:** consultar y modificar el UID, directorio personal, shell y grupo principal.
   - **Gestionar grupos:** crear grupos, establecer su GID y seleccionar los usuarios miembros.

Esta herramienta permitió realizar las tareas de administración gráfica solicitadas en el ejercicio.

#### Actividades realizadas

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | Crear `usuario1cfgm`, nombre completo «Mi Usuario 1», UID `1101` y contraseña `usuario1cfgm`. | **Interfaz gráfica:** Configuración → Usuarios → Añadir usuario → Completar datos y contraseña → Añadir. **Terminal:** `sudo usermod -u 1101 usuario1cfgm && id -u usuario1cfgm`. |
| ☑ | Crear `usuario2cfgm`, nombre completo «Mi Usuario 2», UID `1102` y contraseña `usuario2cfgm`. | **Interfaz gráfica:** Configuración → Usuarios → Añadir usuario → Completar datos y contraseña → Añadir. **Terminal:** `sudo usermod -u 1102 usuario2cfgm && id -u usuario2cfgm`. |
| ☑ | Crear el grupo `cfgm1`, GID `1100`, y añadir como miembros a `usuario1cfgm` y `usuario2cfgm`. | **Users and Groups:** Gestionar grupos → Añadir → Nombre `cfgm1` → ID `1100` → Seleccionar ambos usuarios → Aceptar. |
| ☑ | Mostrar únicamente los usuarios de `/etc/passwd` cuyos nombres comienzan por `usuario`. | `grep "^usuario" /etc/passwd` |
| ☑ | Reiniciar la sesión y comprobar que aparecen los dos nuevos usuarios. | Pantalla de inicio de sesión de Ubuntu: aparecen «Mi Usuario 1» y «Mi Usuario 2». |

#### Resultados verificados

- **Usuario `usuario1cfgm`:** UID `1101`.
- **Usuario `usuario2cfgm`:** UID `1102`.
- **Grupo `cfgm1`:** creado con GID `1100` y ambos usuarios seleccionados como miembros.
- **Inicio de sesión:** ambos usuarios aparecen en la pantalla de Ubuntu.

**Estado: Apartado 3.1 completado (5/5 actividades).**

### 3.2. Propiedad y acceso a archivos

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☑ | Iniciar sesión como `usuario1cfgm` e identificar su carpeta personal. | **Interfaz gráfica:** en la pantalla de inicio de sesión, seleccionar «Mi Usuario 1» e iniciar sesión con su contraseña. Abrir **Archivos** y seleccionar **Carpeta personal** para acceder a `/home/usuario1cfgm`. |
| ☑ | Crear `ficherousuario1.txt` con nombre y apellidos. | **Terminal:** `nano ficherousuario1.txt` → `cat ficherousuario1.txt`. |
| ☑ | Cambiar gráficamente el grupo del archivo a `cfgm1`, con acceso de solo lectura. | **Archivos:** clic derecho en `ficherousuario1.txt` → Propiedades → Permisos → Grupo: `cfgm1` → Acceso del grupo: Solo lectura. |
| ☑ | Iniciar sesión como `usuario2cfgm` e identificar su carpeta personal. | **Interfaz gráfica:** cerrar la sesión de Mi Usuario 1. En la pantalla de inicio de sesión, seleccionar «Mi Usuario 2» e ingresar su contraseña. Abrir **Archivos** y seleccionar **Carpeta personal** para acceder a `/home/usuario2cfgm`. |
| ☑ | Comprobar si puede leer y modificar `ficherousuario1.txt`. | **Procedimiento:** abrir Archivos → presionar `Ctrl + L` → introducir `/home/usuario1cfgm` → presionar Enter. **Resultado:** Ubuntu muestra «No tiene los permisos suficientes para ver el contenido de usuario1cfgm». No puede acceder al directorio y, por tanto, tampoco leer ni modificar el archivo desde esa ubicación. |
| ☑ | Volver al usuario principal y comprobar si puede leer y modificar el mismo archivo. | **Interfaz gráfica:** cerrar la sesión de Mi Usuario 2 e iniciar sesión como Osmaily. Abrir Archivos → presionar `Ctrl + L` → introducir `/home/usuario1cfgm` → presionar Enter. **Resultado:** Ubuntu muestra nuevamente «No tiene los permisos suficientes para ver el contenido de usuario1cfgm». Tampoco puede acceder al directorio ni leer o modificar el archivo desde esa ubicación. |

**Conclusión:** tanto `usuario2cfgm` como `osmaily` tienen restringido el acceso al directorio personal de `usuario1cfgm`, debido a los permisos del directorio.

**Estado: 6 de 6 actividades completadas.**

---

## 4. Ejercicio 3 — Crear usuarios desde la terminal

**Objetivo:** Crear usuarios, asignar grupos primarios y secundarios, y consultar sus datos.

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☐ | 3.1. Crear `pepe` y mostrar su nombre y UID. | Pendiente |
| ☐ | 3.2. Identificar su grupo principal. | Pendiente |
| ☐ | 3.3. Añadir `pepe` al grupo secundario `grupo1cfgm` y comprobarlo. | Pendiente |
| ☐ | 3.4. Crear `juan` con grupo primario `grupo1cfgm`. | Pendiente |
| ☐ | 3.5. Crear `marilo` con grupo primario `grupo1cfgm` y directorio `/home/carpetamarilo`. | Pendiente |
| ☐ | 3.6. Añadir `marilo` al grupo secundario `pepe` y comprobarlo. | Pendiente |

---

## 5. Ejercicio 4 — Eliminar usuarios desde la terminal

**Objetivo:** Eliminar usuarios conservando o eliminando sus archivos y aprender a redireccionar errores.

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☐ | 4.1. Eliminar `marilo` junto con su directorio personal y verificarlo. | Pendiente |
| ☐ | 4.2. Iniciar sesión como `juan` y crear `fichero_juan.txt` con un listado largo de su carpeta personal. | Pendiente |
| ☐ | 4.3. Eliminar `juan` conservando su directorio personal y explicar el resultado. | Pendiente |
| ☐ | 4.4. Desde una sesión de `pepe`, intentar eliminarlo junto con sus archivos y guardar los errores en `error_eliminapepe.txt`. | Pendiente |

**Redirección de errores:**

```bash
comando 2> errores.txt
```

El operador `2>` guarda los mensajes de error en un archivo.

---

## 6. Ejercicio 5 — Añadir y eliminar usuarios y grupos

**Objetivo:** Practicar la creación, asignación y eliminación de usuarios y grupos, identificando posibles restricciones.

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☐ | 5.1. Crear `clase1` y consultar su GID. | Pendiente |
| ☐ | 5.2. Crear `luis` con grupo primario `clase1`. | Pendiente |
| ☐ | 5.3. Crear el grupo `clase2`. | Pendiente |
| ☐ | 5.4. Crear `daniel` con grupo primario `clase2`. | Pendiente |
| ☐ | 5.5. Crear `manuel` con grupo primario `clase2`. | Pendiente |
| ☐ | 5.6. Añadir `manuel` al grupo secundario `clase1`. | Pendiente |
| ☐ | 5.7. Añadir `daniel` al grupo secundario `clase1`. | Pendiente |
| ☐ | 5.8. Intentar eliminar `clase2` y explicar el resultado. | Pendiente |
| ☐ | 5.9. Intentar eliminar `clase1` y explicar el resultado. | Pendiente |
| ☐ | 5.10. Eliminar `luis` y su carpeta personal. | Pendiente |
| ☐ | 5.11. Volver a intentar eliminar `clase1` y comprobar qué ocurre con `daniel` y `manuel`. | Pendiente |
| ☐ | 5.12. Realizar las operaciones necesarias para eliminar `clase2`. | Pendiente |

---

## 7. Ejercicio 6 — Modificar datos de usuarios

**Objetivo:** Modificar el UID y los grupos de usuarios existentes.

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☐ | 6.1. Crear el grupo `grupo1`. | Pendiente |
| ☐ | 6.2. Crear `marcos` con grupo principal `grupo1`. | Pendiente |
| ☐ | 6.3. Añadir `marcos` al grupo secundario `grupo1cfgm`. | Pendiente |
| ☐ | 6.4. Cambiar el UID de `marcos` a `4000`. | Pendiente |
| ☐ | 6.5. Comprobar el cambio de UID de dos formas. | Pendiente |
| ☐ | 6.6. Intentar eliminar `grupo1` y explicar el resultado. | Pendiente |
| ☐ | 6.7. Cambiar el grupo principal de `marcos` a `grupo1cfgm`. | Pendiente |
| ☐ | 6.8. Eliminar `marcos` y todos sus archivos y carpetas. | Pendiente |
| ☐ | 6.9. Eliminar `grupo1` y explicar si es posible. | Pendiente |

---

## 8. Ejercicio 7 — Gestión completa de usuarios

**Objetivo:** Integrar creación de usuarios, grupos, cambio de sesión y administración de propietarios.

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☐ | 7.1. Crear el grupo `ofimatica`. | Pendiente |
| ☐ | 7.2. Crear el grupo `som`. | Pendiente |
| ☐ | 7.3. Crear `antonio` con grupo principal `ofimatica`. | Pendiente |
| ☐ | 7.4. Crear `roberto` con grupo principal `ofimatica`. | Pendiente |
| ☐ | 7.5. Crear `carlos` con grupo principal `som`. | Pendiente |
| ☐ | 7.6. Añadir `roberto` al grupo secundario `som` y comprobarlo. | Pendiente |
| ☐ | 7.7. Iniciar sesión como `antonio` y crear `f1.txt` con su nombre completo. | Pendiente |
| ☐ | 7.8. Comprobar el propietario y grupo de `f1.txt`. | Pendiente |
| ☐ | 7.9. Iniciar sesión como `roberto`, crear `f2.txt` con `gedit` o `nano` y comprobar su propietario y grupo. | Pendiente |
| ☐ | 7.10. Cambiar el propietario de `f2.txt` a `carlos` y su grupo a `som`. Verificarlo. | Pendiente |
| ☐ | 7.11. Consultar información de `roberto` con `finger`. | Pendiente |

---

## 9. Ejercicio 8 — Gestión de permisos de archivos

**Objetivo:** Cambiar permisos y comprobar el acceso de diferentes usuarios.

| Estado | Enunciado | Respuesta / Comando |
|---|---|---|
| ☐ | 8.1. Cambiar a `pepe` sin reiniciar el equipo. | Pendiente |
| ☐ | 8.2. Crear un archivo llamado `permisos pepe.txt` con `nano`. | Pendiente |
| ☐ | 8.3. Mostrar únicamente los permisos del grupo del archivo, utilizando filtros. | Pendiente |
| ☐ | 8.4. Asignar todos los permisos al propietario y lectura al grupo y otros usuarios. | Pendiente |
| ☐ | 8.5. Añadir `osmaily` al grupo de `pepe` como miembro secundario. | Pendiente |
| ☐ | 8.6. Cambiar a `osmaily`. | Pendiente |
| ☐ | 8.7. Intentar acceder al archivo y comprobar qué sucede. | Pendiente |
| ☐ | 8.8. Permitir que `osmaily` escriba en el archivo la frase «tengo permiso». | Pendiente |

---

## 10. Comandos principales que se utilizarán

| Comando | Función |
|---|---|
| `more` | Visualizar archivos por páginas. |
| `cut` | Extraer campos. |
| `grep` | Filtrar información. |
| `wc` | Contar líneas y otros elementos. |
| `adduser` | Crear usuarios o añadirlos a grupos. |
| `addgroup` | Crear grupos. |
| `deluser` | Eliminar usuarios. |
| `delgroup` | Eliminar grupos. |
| `usermod` | Modificar usuarios. |
| `id` | Consultar identificadores y grupos. |
| `groups` | Consultar grupos de un usuario. |
| `su` | Cambiar de usuario. |
| `sudo` | Ejecutar comandos con privilegios administrativos. |
| `nano` | Crear y editar archivos. |
| `ls -l` | Consultar permisos y propietarios. |
| `chown` | Cambiar propietarios y grupos de archivos. |
| `chgrp` | Cambiar el grupo de archivos. |
| `chmod` | Modificar permisos. |
| `finger` | Consultar información de usuarios. |
| `2>` | Redireccionar mensajes de error. |




