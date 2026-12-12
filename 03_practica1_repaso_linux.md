# Práctica 1: Repaso de Linux

> [!NOTE]
> **Estado:** Completada en el laboratorio de máquinas virtuales (**Debian 13 Trixie**, máquina virtual `Debian-Hanoi`, hostname **`JGuerrero`**, IP `192.168.0.142`).

## Objetivos

- Instalar y configurar un sistema **Debian GNU/Linux 13 (Trixie)** en Oracle VirtualBox con particionado personalizado (`/`, `/home` y `Swap`) y servicio **OpenSSH**.
- Administrar usuarios, sesiones remotas, características del hardware/sistema y conectividad de red.
- Personalizar el entorno de shell Bash (`.bashrc`, alias, historial y variable `PS1`) y automatizar copias de seguridad comprimidas con `tar`.
- Procesar y filtrar registros del sistema y ficheros de datos mediante tuberías y herramientas de texto (`head`, `tail`, `grep`, `cut`, `sort`, `paste`, `join`, `awk`).
- Instalar, administrar y personalizar un servidor web **Apache HTTP Server (`apache2`)**, desplegando una plantilla web HTML5/CSS completa.
- Gestionar software desde repositorios externos (**Brave Browser**), incluyendo claves GPG, verificación de origen, purga completa y limpieza de dependencias.

---

## 1.- Instalación de Debian

### 1.1 - 1.3.- Máquina virtual, usuarios y particionado

Se ha creado la máquina virtual **`Debian-Hanoi`** en Oracle VirtualBox (40 GB de disco SATA, 4 vCPUs y ~4 GB de RAM) realizando la instalación de **Debian GNU/Linux 13 (Trixie)** con entorno gráfico GNOME y esquema de particionado manual con tres particiones:

- `sda1` (`18,6 GB`, `ext4`) montada en **`/`** (sistema raíz).
- `sda2` (`18,6 GB`, `ext4`) montada en **`/home`** (directorios personales).
- `sda3` (`2,7 GB`, `intercambio`) como **`Swap`**.

Durante la instalación se crearon los usuarios **`usuario`** y **`root`**.

![Configuración del nombre de máquina Debian-Hanoi en VirtualBox](img/Captura%20de%20pantalla%202026-12-12%20133335.png)

![Confirmación del particionado de discos en Debian 13](img/Captura%20de%20pantalla%202026-12-12%20140158.png)

### 1.4.- Servidor SSH. ¿Para qué se utiliza?

El servidor **OpenSSH (`openssh-server`)** permite la **administración remota segura** del equipo a través de la red mediante el protocolo SSH (puerto TCP `22` por defecto). Cifra tanto la autenticación (contraseña o clave pública) como todo el tráfico de la sesión (comandos, transferencia de archivos con `scp`/`sftp` y túneles).

En la comprobación inicial tras el arranque, el servicio no estaba activo (`Unit ssh.service could not be found`), por lo que se instaló y habilitó:

```bash
apt update
apt install -y openssh-server
systemctl is-active ssh
```

### 1.6.- ¿Cuántos usuarios se crean en la instalación? ¿Cuáles?

Durante la instalación estándar de Debian se crean **dos cuentas interactivas** humanas (además de los usuarios de sistema internos propios de los servicios, como `sshd`, `www-data`, etc.):

1. **`root`** (UID `0`): superusuario o administrador total del sistema.
2. **`usuario`** (UID `1000`): usuario estándar sin privilegios administrativos directos, utilizado para el trabajo diario.

### 1.7.- Cambio de hostname a `JGuerrero`

Se configura y verifica el nombre de host del sistema como **`JGuerrero`**:

```bash
hostnamectl set-hostname JGuerrero
hostnamectl
hostname
ip -4 a
systemctl is-active ssh
```

![Verificación del hostname JGuerrero, dirección IP y servicio SSH](img/p1_01_hostname.png)

---

## 2.- Acceso remoto

1. **Conexión desde el equipo anfitrión (Windows):** se conecta por SSH desde la terminal del host hacia la IP obtenida en modo Adaptador Puente (`192.168.0.142`):

   ```powershell
   ssh usuario@192.168.0.142
   ```

2. **Creación del usuario `heidi`:** tras escalar a `root` (`su -`), se crea el nuevo usuario:

   ```bash
   adduser heidi
   ```

3. **Usuarios conectados (`who`):** se consultan las sesiones activas en el sistema.
4. **Reconexión como `heidi`:** se cierra la sesión de `usuario` y se accede de forma remota como `heidi`:

   ```powershell
   ssh heidi@192.168.0.142
   ```

5. **Comprobación de identidad, host, sesiones y terminal (`tty`):**

   ```bash
   whoami
   hostname
   who
   tty
   ```

   - El terminal asignado a la sesión SSH es **`/dev/pts/0`** (pseudoterminal de red), mientras que las consolas locales aparecen como `tty2`/`tty3`.

![Sesión SSH remota como heidi en JGuerrero](img/p1_02_ssh.png)

---

## 3.- Características del servidor remoto

Se ejecutan como `root` (necesario para inspeccionar `/home/usuario` y `/home/heidi` sin restricciones de permisos) los comandos de inventario del sistema:

```bash
date +%d-%m-%Y
cat /etc/debian_version; grep PRETTY_NAME /etc/os-release
uname -r
free -h
lscpu | grep -E 'CPU\(s\)|Nombre del modelo' | head -n 3
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
df -h / /home
du -sh /home/usuario /home/heidi
```

| Característica | Valor observado en `JGuerrero` |
| :--- | :--- |
| **Fecha actual (Día-mes-año)** | `12-12-2026` |
| **Versión de Debian** | `13.8` (`Debian GNU/Linux 13 (trixie)`) |
| **Núcleo (Kernel)** | `6.12.121+deb13-amd64` |
| **Memoria RAM libre / disponible** | `2,0 GiB` libres (`2,7 GiB` disponibles de `3,8 GiB` totales) |
| **Tipo de CPU y núcleos** | `AMD Ryzen 7 5700X 8-Core Processor` — `4` núcleos asignados (`0-3`) |
| **Disco duro y capacidad** | `sda` de `40 GB` (`sda1` `18,6G` `/`, `sda2` `18,6G` `/home`, `sda3` `2,7G` `SWAP`) |
| **Capacidad libre en `/`** | `13 GB` libres (de `19 GB`, 29% usado) |
| **Capacidad libre en `/home`** | `18 GB` libres (de `19 GB`, 1% usado) |
| **Tamaño ocupado en `/home`** | `/home/usuario`: `25 MB` · `/home/heidi`: `32 KB` |

![Características de hardware, particiones y almacenamiento de JGuerrero](img/p1_03_caracteristicas.png)

---

## 4.- Red

Se inspecciona la configuración de red y la conectividad hacia la puerta de enlace, un servidor público por IP (`8.8.8.8`) y un dominio (`google.es`):

```bash
ip -4 a
ip route
cat /etc/resolv.conf
ping -c 3 192.168.0.1
ping -c 3 8.8.8.8
ping -c 3 google.es
```

| Parámetro de red | Valor observado |
| :--- | :--- |
| **Dirección IP** | `192.168.0.142/16` (interfaz `enp0s3`) |
| **Estática o dinámica (DHCP)** | **Dinámica** (indicado por `dynamic` en `ip -4 a` y `proto dhcp` en `ip route`) |
| **Puerta de enlace** | `192.168.0.1` |
| **Servidores DNS** | `192.168.0.1` y `fdbb:64a4:62a6:1::1` (en `/etc/resolv.conf`) |
| **Ping a la puerta de enlace (`192.168.0.1`)** | Exitoso (`0% packet loss`, RTT medio `3,928 ms`) |
| **Ping a `8.8.8.8`** | Exitoso (`0% packet loss`, RTT medio `11,590 ms`) |
| **Ping a `google.es`** | Exitoso (`172.217.20.227`, `0% packet loss`, resolución DNS correcta) |

![Configuración de red y pruebas de conectividad ICMP y DNS](img/p1_04_red.png)

---

## 5.- Directorios, ficheros y permisos

### Parte A: Usuario `heidi` (entorno Bash y personalización)

Desde `/home/heidi`, al listar todos los archivos incluidos los ocultos (`ls -la`), aparecen inicialmente los ficheros de perfil copiados de `/etc/skel`:

- **`.bashrc`**: se ejecuta cada vez que se inicia una **shell Bash interactiva sin inicio de sesión** (por ejemplo, al abrir una nueva terminal). Define alias, colores, opciones del historial, funciones y el formato del prompt (`PS1`).
- **`.profile`**: se lee **al iniciar una sesión de login** (por ejemplo, por SSH o TTY). Configura variables de entorno del usuario y suele invocar a `.bashrc` si la shell es Bash.
- **`.bash_logout`**: se ejecuta automáticamente **al cerrar una shell de inicio de sesión**, permitiendo realizar tareas de limpieza (como `clear_console`).

**Secuencia de arranque de sesión:** al iniciar sesión en Bash, el sistema lee primero `/etc/profile` (global), después `~/.profile` (del usuario), que a su vez carga `~/.bashrc`. Al cerrar la sesión se ejecuta `~/.bash_logout`.

#### Actividades con `.bashrc` e historial

1. **Copia de seguridad de `.bashrc`:**
   ```bash
   cp ~/.bashrc ~/.bashrc.ORIGINAL
   ```

2. **Saludo personalizado y alias en `~/.bashrc`:**
   ```bash
   echo "Hola, $USER. ¿Cómo estás?"
   echo "Bienvenido al servidor $(hostname)"
   echo "Hoy es $(date +%d/%m/%Y)"
   alias Fecha='date +%d-%m-%Y'
   alias Limpiar='clear && history -c'
   ```

3. **Recarga de configuración:**
   ```bash
   source ~/.bashrc
   ```

4. **Comprobación de `.bash_history` al cerrar y volver a iniciar sesión:**
   - Tras cerrar sesión y volver a entrar con `heidi`, se observa el saludo automático y al ejecutar `ls -la` **aparece el nuevo fichero oculto `.bash_history`**, donde Bash persiste el historial de comandos ejecutados al finalizar la sesión.
   - Se consulta tanto con `history` (historial en memoria de la sesión actual) como con `cat ~/.bash_history` (historial guardado en disco).

![Ficheros ocultos, saludo personalizado, alias y .bash_history de heidi](img/p1_05a_heidi_bashrc.png)

5. **Diferencia entre `history -c` y `history -w`:**
   - **`history -c`**: borra únicamente el historial **en memoria** de la sesión actual. Si se sale de la terminal sin guardar, los comandos previos almacenados en `~/.bash_history` volverán a cargarse al abrir una nueva sesión.
   - **`history -w`**: vuelca/sobrescribe el historial actual en memoria hacia el fichero **`~/.bash_history`** en disco. Si se ejecuta `history -c` seguido de `history -w`, el fichero en disco queda vacío y el borrado es permanente entre sesiones.

6. **Análisis del prompt actual (`heidi@JGuerrero:~$ `):**
   - `heidi`: usuario actual (`\u`).
   - `@`: separador literal.
   - `JGuerrero`: nombre corto del host (`\h`).
   - `:`: separador literal.
   - `~`: directorio de trabajo actual (`\w`, donde `~` representa `/home/heidi`).
   - `$`: indica usuario estándar (`#` sería `root`).

7. **Localización de la variable `PS1` con `grep -rn`:**
   ```bash
   grep -rn "PS1" ~/.bashrc
   ```
   Se encuentra en `~/.bashrc` en las líneas **60**, **62** y **69**:
   - Línea `60`: `PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '`
   - Línea `62`: `PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '`
   - Línea `69`: `PS1="\[\e]0;${debian_chroot:+($debian_chroot)}\u@\h: \w\a\]$PS1"`

8. **Personalización del prompt:**
   Se añade al final de `~/.bashrc` y se recarga con `source ~/.bashrc`:
   ```bash
   # Mi prompt personalizado
   PS1='[\u@\h \W]\$ '
   ```
   El prompt pasa a mostrarse como **`[heidi@JGuerrero ~]$ `**.

![Historial, localización de PS1 y nuevo prompt personalizado de heidi](img/p1_05b_heidi_prompt.png)

---

### Parte B: Usuario `root` (estructura, permisos y script de copias de seguridad)

1. **Creación de estructura de directorios y ficheros SQL en `/root`:**
   ```bash
   mkdir -p /root/basesDatos /root/CopiasSeguridad
   echo "CREATE TABLE clientes (id INT);" > /root/basesDatos/bd1.sql
   echo "CREATE TABLE pedidos (id INT);" > /root/basesDatos/bd2.sql
   echo "CREATE TABLE productos (id INT);" > /root/basesDatos/bd3.sql
   ```

2. **Creación del script `/root/crearCopias.sh`:**
   ```bash
   #!/bin/bash
   # Realizar una copia de seguridad de las bases de datos
   tar -czvf /root/CopiasSeguridad/copia-$(date +%H-%M-%d-%m-%Y).tar.gz /root/basesDatos/
   ```

3. **Ejecución inicial y análisis de permisos (`ls -l /root/crearCopias.sh`):**
   - Al crearse, presenta permisos **`-rw-r--r--`** (o `-rw-rw-r--` según la `umask`):
     - `-`: archivo regular.
     - `rw-`: el propietario (`root`) tiene lectura y escritura, **pero no ejecución**.
     - `r--`: el grupo (`root`) solo tiene lectura.
     - `r--`: el resto de usuarios solo tiene lectura.
   - Por ello, inicialmente debe ejecutarse con `sh /root/crearCopias.sh`.

4. **Asignación de permiso de ejecución y ejecución directa:**
   ```bash
   chmod +x /root/crearCopias.sh
   /root/crearCopias.sh
   ```

5. **Simulación de pérdida de datos y restauración desde copia:**
   ```bash
   rm -f /root/basesDatos/*.sql
   tar -tzvf /root/CopiasSeguridad/copia-*.tar.gz
   tar -xzvf /root/CopiasSeguridad/copia-*.tar.gz -C /
   ls -la /root/basesDatos/
   ```
   - **Importancia de `-C /`:** el archivo `.tar.gz` almacena las rutas relativas a la raíz (`root/basesDatos/bd1.sql`). Al indicar `-C /`, `tar` cambia el directorio de destino a la raíz `/` antes de extraer, restaurando los ficheros exactamente en `/root/basesDatos/` y evitando crear subcarpetas duplicadas dentro del directorio actual.

![Creación del script crearCopias.sh, permisos, borrado y restauración con tar](img/p1_05c_root_copias.png)

---

## 6.- Filtros (`registros.log`)

Trabajando en `/home/heidi/` con el fichero `registros.log`:

1. **Cinco primeras y cinco últimas líneas:**
   ```bash
   head -n 5 registros.log
   tail -n 5 registros.log
   ```

2. **Conteo de registros por tipo (`INFO`, `WARNING`, `ERROR`):**
   ```bash
   echo "INFO: $(grep -c 'INFO' registros.log) | WARNING: $(grep -c 'WARNING' registros.log) | ERROR: $(grep -c 'ERROR' registros.log)"
   ```
   Resultado: **`INFO: 7 | WARNING: 3 | ERROR: 5`**.

3. **Registros relacionados con errores de conexión SSH:**
   ```bash
   grep "ERROR" registros.log | grep -i "SSH"
   ```
   ```text
   2026-11-16 08:30:18 ERROR Error de conexion SSH
   2026-11-16 09:00:15 ERROR Error de conexion SSH
   ```

4. **Mensajes de error sin fecha, hora ni tipo, ordenados y sin duplicados:**
   ```bash
   grep "ERROR" registros.log | cut -d' ' -f4- | sort -u
   ```
   ```text
   Error de autenticacion
   Error de conexion SSH
   Servicio web detenido
   ```

5. **Generación de `informe_errores.txt`:**
   ```bash
   {
     echo "Fecha: $(date +%d-%m-%Y)"
     echo "Total de errores: $(grep -c 'ERROR' registros.log)"
     echo "Mensajes de error (sin duplicados):"
     grep "ERROR" registros.log | cut -d' ' -f4- | sort -u
   } > informe_errores.txt
   cat informe_errores.txt
   ```

![Filtros sobre registros.log y generación de informe_errores.txt](img/p1_06_filtros_log.png)

---

## 7.- Filtros (`nombres.txt`, `correos.txt`, `trabajadores.txt`, `salarios.txt`)

1. **Combinar `nombres.txt` y `correos.txt` separados por `:` en `empleados.txt`:**
   ```bash
   paste -d':' nombres.txt correos.txt > empleados.txt
   ```
   Salida: `Ana:ana@empresa.es`, `Pedro:pedro@empresa.es`, `Lucia:lucia@empresa.es`, `Carlos:carlos@empresa.es`.

2. **Relacionar `trabajadores.txt` y `salarios.txt` por identificador en `trabajadores_salarios.txt`:**
   ```bash
   join -t':' trabajadores.txt salarios.txt > trabajadores_salarios.txt
   ```
   Salida: `1001:Ana:1800`, `1002:Pedro:1650`, `1003:Lucia:1950`, `1004:Carlos:1750`.

3. **Mostrar únicamente nombres y salarios (sin ID):**
   ```bash
   cut -d':' -f2,3 trabajadores_salarios.txt
   ```

4. **Ordenar por salario de mayor a menor:**
   ```bash
   cut -d':' -f2,3 trabajadores_salarios.txt | sort -t':' -k2 -nr
   ```
   Salida: `Lucia:1950`, `Ana:1800`, `Carlos:1750`, `Pedro:1650`.

5. **Trabajadores que cobran más de `1750` €:**
   ```bash
   awk -F':' '$3 > 1750 {print $2 ":" $3}' trabajadores_salarios.txt
   ```
   Salida: `Ana:1800` y `Lucia:1950`.

![Combinación, ordenación y filtrado salarial de trabajadores](img/p1_07_filtros_trabajadores.png)

---

## 8.- Instalación y puesta en marcha de un servidor web (Apache)

1. **Localización de repositorios:** se consultan `/etc/apt/sources.list` y `/etc/apt/sources.list.d/`. Están configurados los repositorios oficiales de **Debian Trixie** (`deb.debian.org/debian trixie`, `trixie-updates` y `security.debian.org/debian-security trixie-security`, ramas `main` y `non-free-firmware`).
2. **Actualización de índice y comprobación de paquetes pendientes:**
   ```bash
   apt update && apt list --upgradable
   ```
3. **Inspección previa de `apache2`:**
   ```bash
   apt show apache2
   apt-cache policy apache2
   apt-cache depends apache2
   ```
   Versión disponible: `2.4.72-1~deb13u1` (procedente de `trixie-security/main`), estado inicial no instalado (`Instalados: (ninguno)`), dependencias principales: `apache2-bin`, `apache2-data`, `apache2-utils`, `media-types`, `procps`, `perl:any`.
4. **Instalación y verificación del servicio:**
   ```bash
   apt install -y apache2
   systemctl status apache2 --no-pager
   ```

![Configuración de repositorios, información de apache2 y estado del servicio](img/p1_08a_apache_cli.png)

Al acceder desde el navegador del host a `http://192.168.0.142`, se visualiza la página por defecto de Apache en Debian:

![Página por defecto de Apache2 en Debian 13](img/p1_08b_apache_default.png)

5. **Personalización de `/var/www/html/index.html`:** se realiza copia de respaldo (`index.html.bak`) y se sustituye el contenido por una página HTML5 propia identificando al servidor **`JGuerrero`** y la cuenta **`JGuerrero-11`**:

![Página HTML personalizada en Apache2](img/p1_08c_apache_custom.png)

6. **Detención y reinicio del servicio Apache:**
   - Al ejecutar `systemctl stop apache2` y recargar `http://192.168.0.142`, el navegador devuelve **`ERR_CONNECTION_REFUSED`** porque no hay ningún proceso escuchando en el puerto TCP `80`.
   - Tras ejecutar `systemctl start apache2`, el servicio vuelve a estar `active` y la web responde de nuevo con normalidad.

![Error ERR_CONNECTION_REFUSED al detener el servicio Apache2](img/p1_08d_apache_stopped.png)

---

## 9.- Despliegue de una página web con plantilla

> [!NOTE]
> Durante la realización de este punto, el servidor `https://freewebsitetemplates.com/` permaneció inaccesible (error de tiempo de espera agotado / *connection timeout* tanto desde la VM como desde el host). Para completar el despliegue manteniendo exactamente las mismas herramientas y pasos del guion (`wget`, `file`, `unzip`, `tree`, despliegue en `/var/www/html/` y personalización de `index.html`), se descargó la plantilla HTML5/CSS/JS libre equivalente **Start Bootstrap — Clean Blog**.

1. **Instalación de herramientas requeridas:**
   ```bash
   apt install -y apache2 wget unzip tree file
   ```

2. **Descarga, identificación de formato y descompresión:**
   ```bash
   wget --timeout=15 --tries=2 -O /root/plantilla.zip "https://github.com/StartBootstrap/startbootstrap-clean-blog/archive/refs/heads/gh-pages.zip"
   file /root/plantilla.zip
   # Salida: /root/plantilla.zip: Zip archive data, at least v1.0 to extract, compression method=store
   unzip -q -o /root/plantilla.zip -d /root/plantilla
   tree -L 2 /root/plantilla/startbootstrap-clean-blog-gh-pages
   ```

3. **Despliegue en `/var/www/html/` y personalización de `index.html`:**
   ```bash
   rm -rf /var/www/html/*
   cp -r /root/plantilla/startbootstrap-clean-blog-gh-pages/. /var/www/html/
   sed -i 's/<h1>Clean Blog<\/h1>/<h1>JGuerrero-11 — ASIR Debian 13<\/h1>/g' /var/www/html/index.html
   sed -i 's/A Blog Theme by Start Bootstrap/Servidor Web Apache en JGuerrero (192.168.0.142)/g' /var/www/html/index.html
   ```

![Verificación con file, estructura tree en /var/www/html y personalización de index.html](img/p1_09a_plantilla_cli.png)

4. **Comprobación desde el navegador del equipo anfitrión (`http://192.168.0.142`):** se cargan correctamente las hojas de estilo (`css/styles.css`), imágenes (`assets/img/`), navegación y el título personalizado **`JGuerrero-11 — ASIR Debian 13`**.

![Plantilla web desplegada y personalizada en Apache2](img/p1_09b_plantilla_web.png)

---

## 10.- Instalación de software desde repositorios externos (Brave)

1. **Instrucciones oficiales de Brave para Debian (`https://brave.com/linux/`) y función de cada comando:**
   - `apt install -y curl`: instala `curl` para poder descargar ficheros por HTTPS desde la terminal.
   - `curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg`: descarga la **clave pública GPG** oficial de Brave en `/usr/share/keyrings/` para que APT pueda verificar la autenticidad e integridad de los paquetes firmados.
   - `curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources https://brave-browser-apt-release.s3.brave.com/brave-browser.sources`: añade la definición del **repositorio externo** en formato DEB822 dentro de `/etc/apt/sources.list.d/`, enlazando la clave GPG mediante `Signed-By`.
   - `apt update`: actualiza la caché local de índices incluyendo el nuevo repositorio de Brave.
   - `apt install -y brave-browser`: instala el navegador `brave-browser` (`1.101.63`) junto con su dependencia `brave-keyring` (`1.20`).

2. **Verificación de clave GPG, repositorio, procedencia y versión instalada:**
   ```bash
   ls -la /usr/share/keyrings/brave* /etc/apt/sources.list.d/brave*
   cat /etc/apt/sources.list.d/brave-browser-release.sources
   apt-cache policy brave-browser
   brave-browser --version
   # Salida: Brave Browser 159.1.101.63
   ```

![Instalación de Brave desde repositorio externo, clave GPG, policy y versión](img/p1_10a_brave_install.png)

3. **Eliminación del repositorio (`10.5`):**
   ```bash
   rm -f /etc/apt/sources.list.d/brave-browser-release.sources
   apt update
   dpkg -l brave-browser | tail -n 2
   which brave-browser
   ```
   **¿Continúa instalado el navegador?** **Sí.** Eliminar el repositorio únicamente impide que APT conozca nuevas versiones o actualizaciones futuras del paquete; el binario y los archivos ya instalados en el sistema permanecen operativos hasta que se desinstalen explícitamente.

4. **Purga completa, eliminación de clave GPG y limpieza final (`10.6 - 10.7`):**
   ```bash
   apt purge -y brave-browser brave-keyring
   rm -f /usr/share/keyrings/brave-browser-archive-keyring.gpg
   apt autoremove --dry-run
   apt autoremove -y
   apt clean
   ```
   - `apt purge` elimina los paquetes **junto con sus archivos de configuración** del sistema.
   - `apt autoremove` revisa y elimina dependencias huérfanas que ya no son necesarias.
   - `apt clean` vacía la caché local de paquetes `.deb` descargados en `/var/cache/apt/archives/`.

![Eliminación del repositorio, comprobación de persistencia, purge, autoremove y apt clean](img/p1_10b_brave_purge.png)

---

[⬅️ Volver al índice](README.md) · [Anterior: Resumen de comandos](02_resumen_comandos.md) · [Siguiente: Práctica 2](04_practica2_discos_red_remota.md)
