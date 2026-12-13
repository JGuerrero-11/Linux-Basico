# 02. Resumen de Comandos Esenciales en Linux (ASIR)

Chuleta técnica unificada para **Debian / Ubuntu** (y equivalencias en **RHEL / Rocky Linux**), estructurada estrictamente en **3 columnas** (`Comando`, `Descripción`, `Ejemplo`).

## Índice
1. [Archivos importantes del sistema](#1-archivos-importantes-del-sistema)
2. [Información del sistema, discos y montaje](#2-información-del-sistema-discos-y-montaje)
3. [Ayuda e historial](#3-ayuda-e-historial)
4. [Primeros comandos, sesión, apagado, alias y editores](#4-primeros-comandos-sesión-apagado-alias-y-editores)
5. [Navegación, ficheros, directorios, inodos y búsqueda](#5-navegación-ficheros-directorios-inodos-y-búsqueda)
6. [Empaquetado y compresión](#6-empaquetado-y-compresión)
7. [Visualización, redirecciones y filtros de texto](#7-visualización-redirecciones-y-filtros-de-texto)
8. [Permisos y propiedad](#8-permisos-y-propiedad)
9. [Procesos y servicios (systemd)](#9-procesos-y-servicios-systemd)
10. [Red, recursos compartidos y SSH](#10-red-recursos-compartidos-y-ssh)
11. [Variable PATH y gestión de paquetes](#11-variable-path-y-gestión-de-paquetes)

---

## 1. Archivos importantes del sistema

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `journalctl -f` | Muestra los logs del sistema en tiempo real (`systemd`). | `journalctl -u apache2.service`<br>`journalctl -u ssh -n 50 --no-pager` |
| `/var/log/syslog` | Fichero tradicional de logs del sistema (requiere instalar `rsyslog` en Debian 12+). | `sudo apt install rsyslog`<br>`tail -f /var/log/syslog` |
| `dmesg` | Muestra los registros del kernel durante el arranque del sistema. | `sudo dmesg \| grep -i usb` |
| `/etc/network/interfaces`<br>`/etc/resolv.conf` | Configuración de red y servidores DNS en Debian. | `sudo systemctl restart networking.service` |
| `/etc/netplan/50-cloud-init.yaml` | Configuración de red mediante Netplan en Ubuntu Server. | `sudo netplan apply` |
| `/etc/hostname` | Archivo que define el nombre del equipo. | `cat /etc/hostname` |
| `/etc/hosts` | Resolución DNS estática local (IP → nombre). | `192.168.0.35 debian1` |
| `/etc/fstab` | Tabla de puntos de montaje automáticos al iniciar el sistema. | `cat /etc/fstab` |
| `/etc/apt/sources.list` | Configuración de repositorios de paquetes en Debian/Ubuntu. | `cat /etc/apt/sources.list` |
| `~/.bashrc`<br>`~/.bash_profile`<br>`~/.bash_logout` | Archivos de configuración e inicio/cierre del terminal del usuario. | `source ~/.bashrc` |

---

## 2. Información del sistema, discos y montaje

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `lsb_release -a` | Muestra la versión y distribución del sistema operativo. | `cat /etc/os-release` |
| `gnome-shell --version` | Muestra la versión instalada del entorno de escritorio GNOME. | `gnome-shell --version` |
| `uname -a` | Muestra información del sistema operativo, versión del kernel y arquitectura. | `uname -a` |
| `hostnamectl` | Consulta o cambia el nombre del equipo (*hostname*). | `sudo hostnamectl set-hostname Debian-Server` |
| `uptime` | Muestra el tiempo encendido del sistema y la carga media (*load average*). | `uptime` |
| `free` | Muestra el uso de memoria RAM y *swap* (`-m` en MB, `-h` legible). | `free -m`<br>`free -h` |
| `df -hT` | Muestra espacio libre/usado y tipo de sistema de archivos montados. | `df -hT` |
| `du -h` | Calcula el tamaño ocupado por un directorio o archivo (`-s` solo total). | `du -h /var/log`<br>`du -sh /home` |
| `lsblk` / `fdisk -l` | Lista discos, particiones, tablas MBR/GPT y puntos de montaje. | `lsblk -f`<br>`sudo fdisk -l /dev/sda`<br>`sudo blkid -s UUID` |
| `mkfs` | Formatea una partición con un sistema de archivos concreto. | `sudo mkfs.ext4 /dev/sdb1` |
| `mount` / `umount` | Monta o desmonta sistemas de archivos en un directorio. | `sudo mount /dev/sda1 /mnt`<br>`sudo umount /mnt` |
| `chroot` | Cambia el directorio raíz (`/`) para operar dentro de otro sistema montado. | `sudo chroot /mnt` |

---

## 3. Ayuda e historial

> **Atajos dentro de `man`:** `q` salir · `Av/Re Pág` avanzar/retroceder · `g` 1.ª línea · `G` última línea · `h` ayuda · `/cadena` buscar (`n` siguiente, `N` anterior).

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `man` | Abre el manual oficial de un comando o archivo de configuración. | `man 5 passwd`<br>`man 5 fstab` |
| `whatis` | Muestra una breve descripción en una línea del comando indicado. | `whatis chmod` |
| `apropos` | Lista comandos cuya descripción en el manual contiene la palabra indicada. | `apropos partition` |
| `which` | Muestra la ruta completa del ejecutable dentro del `$PATH`. | `which systemctl` |
| `history` | Muestra el historial de comandos ejecutados en el terminal. | `history` |
| `!Nº` | Ejecuta directamente el comando situado en la posición `Nº` del historial. | `!42` |
| `Ctrl + R` | Búsqueda inversa interactiva en el historial (pulsar de nuevo busca la siguiente coincidencia). | `Ctrl + R` → escribir `ssh` |
| `history -c` | Limpia el historial de la sesión actual del terminal. | `history -c` |

---

## 4. Primeros comandos, sesión, apagado, alias y editores

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `clear` | Limpia la pantalla del terminal. | `clear` |
| `pwd` | Muestra la ruta absoluta del directorio actual. | `pwd` |
| `whoami` | Indica el nombre del usuario actual. | `whoami` |
| `tty` | Muestra el terminal virtual en el que nos encontramos. | `tty` |
| `who` | Lista los usuarios conectados actualmente al sistema. | `who` |
| `last` | Muestra el historial de las últimas conexiones realizadas. | `last -n 10` |
| `cmd1 ; cmd2` | Ejecuta el primer comando y a continuación el segundo (haya error o no). | `cd /tmp ; ls -la` |
| `cmd1 && cmd2` | Ejecuta el segundo comando solo si el primero finalizó sin errores. | `sudo apt update && sudo apt upgrade -y` |
| `exit` / `Ctrl + D` | Cierra la sesión actual del terminal. | `exit` |
| `Super (Win) + L` | Bloquea la sesión gráfica actual. | `Win + L` |
| `shutdown` | Programa o ejecuta el apagado (`-h`), reinicio (`-r`) o cancelación (`-c`). | `sudo shutdown -r now`<br>`sudo shutdown -h now`<br>`sudo shutdown -h +15 "Aviso de apagado"`<br>`sudo shutdown -h 23:30`<br>`sudo shutdown -c` |
| `poweroff` | Apaga el equipo inmediatamente (`-f` fuerza el apagado). | `sudo poweroff`<br>`sudo poweroff -f` |
| `reboot` | Reinicia el equipo inmediatamente. | `sudo reboot` |
| `alias` | Lista los alias del usuario o crea uno temporal (para hacerlo permanente, añadir a `~/.bashrc`). | `alias limpiar='clear'`<br>`alias fecha='date'` |
| `unalias` | Elimina un alias de forma temporal. | `unalias limpiar` |
| `nano` | Editor de texto sencillo en consola (configuración global en `/etc/nanorc`). | `nano /etc/hosts` |
| `vi` / `vim` | Editor de texto modal avanzado disponible en prácticamente cualquier Unix/Linux. | `vim /etc/ssh/sshd_config` |

---

## 5. Navegación, ficheros, directorios, inodos y búsqueda

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `cd` | Cambia de directorio (`~` home, `..` padre, `.` actual, `-` anterior, `/` raíz). | `cd /etc/ssh`<br>`cd ..`<br>`cd -` |
| `ls` | Lista contenido (`-l` largo, `-a` ocultos, `-h` legible, `-R` recursivo, `-d` solo el directorio, `-i` inodo). | `ls -lah /var/log`<br>`ls -R /etc/apt`<br>`ls -ld /etc` |
| `tree` | Muestra la estructura de directorios en formato árbol (`-L N` limita profundidad). | `tree -L 2 /etc` |
| `mkdir` | Crea directorios (`-p` crea también los directorios padres/intermedios). | `mkdir -p /srv/web/proyecto` |
| `touch` | Crea un archivo vacío o actualiza su fecha de modificación. | `touch notas.txt` |
| `cp` | Copia archivos o directorios (`-r` recursivo, `-a` preserva permisos y atributos). | `cp -r origen/ destino/`<br>`cp -a /etc/fstab /etc/fstab.bak` |
| `mv` | Mueve o renombra archivos y directorios. | `mv informe.txt informe_final.txt` |
| `rm` | Elimina archivos o directorios (`-r` recursivo, `-f` sin confirmación). | `rm -rf /tmp/prueba` |
| `stat` | Muestra metadatos completos (inodo, tamaño, permisos, fechas). | `stat /etc/passwd` |
| `ls -i` | Muestra el número de inodo asignado a un archivo. | `ls -i notas.txt` |
| `ln` | Crea un enlace duro/físico o simbólico/blando (`-s`). | `ln origen.txt enlace_duro.txt`<br>`ln -s /var/www/html ~/web` |
| `find` | Busca archivos por ruta/criterio (`-name`, `-iname`, `-type`) y puede ejecutar acciones (`-exec`). | `find /var/log -name "*.log" -type f`<br>`find / -iname "joe*" -exec cp {} /home/heidi \;` |

---

## 6. Empaquetado y compresión

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `zip` / `unzip` | Comprime, visualiza (`-v`) y extrae (`-d` destino) archivos `.zip`. | `zip -r archivo.zip carpeta/`<br>`unzip -v archivo.zip`<br>`unzip archivo.zip -d /tmp/destino` |
| `tar` (`.tar.gz`) | Empaqueta y comprime con **gzip** (`-c` crear, `-t` listar, `-x` extraer, `-z` gzip, `-v` detalle, `-f` archivo). | `tar -czvf backup.tar.gz /etc`<br>`tar -ztvf backup.tar.gz`<br>`tar -xzvf backup.tar.gz -C /tmp` |
| `tar` (`.tar.bz2`) | Empaqueta y comprime con **bzip2** (`-j` indica compresión bzip2). | `tar -cjvf backup.tar.bz2 /etc`<br>`tar -jtvf backup.tar.bz2`<br>`tar -jxvf backup.tar.bz2 -C /tmp` |
| `gzip` / `gunzip` | Comprime o descomprime un único archivo en formato `.gz`. | `gzip registros.log`<br>`gunzip registros.log.gz` |

---

## 7. Visualización, redirecciones y filtros de texto

### Redireccionamientos y tuberías

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `>` | Redirige la salida estándar (`stdout`) sobrescribiendo el archivo destino. | `ls -l > listado.txt` |
| `>>` | Redirige la salida estándar añadiendo al final sin borrar lo anterior. | `date >> registro.log` |
| `2>` | Redirige únicamente la salida de error (`stderr`). | `find / -name "*.conf" 2> errores.txt` |
| `&>` | Redirige tanto `stdout` como `stderr` al mismo archivo. | `sudo apt update &> update.log` |
| `<` | Toma la entrada estándar (`stdin`) desde un archivo. | `sort < nombres.txt` |
| `\|` | Conecta la salida de un comando con la entrada del siguiente (*pipe*). | `ps aux \| grep sshd` |
| `tee` | Muestra la salida por pantalla y simultáneamente la guarda en un archivo (`-a` añade). | `ip a \| tee -a red.txt` |

### Lectura y procesamiento de texto

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `cat` | Muestra el contenido completo de un fichero (`-n` numera las líneas). | `cat -n /etc/hosts` |
| `less` | Paginador interactivo para archivos grandes (`q` salir, `/` buscar). | `less /var/log/syslog` |
| `head` | Visualiza las primeras líneas de un fichero (10 por defecto, `-n` especifica cuántas). | `head -n 5 prueba.txt` |
| `tail` | Visualiza las últimas líneas (`-n` cantidad, `-f` sigue cambios en vivo). | `tail -n 5 prueba.txt`<br>`tail -f /var/log/auth.log` |
| `diff` | Muestra las diferencias entre dos ficheros (`-y` en dos columnas). | `diff -y fichero1.txt fichero2.txt` |
| `wc` | Cuenta líneas (`-l`), palabras (`-w`) y bytes/caracteres (`-c`). | `wc archivo.txt`<br>`wc -l /var/log/syslog` |
| `sort` | Ordena líneas (`-t` separador, `-k` campo, `-n` numérico, `-r` inverso). | `sort -t',' -k2 prueba.csv`<br>`sort -t':' -k2,4 prueba.txt`<br>`sort -t':' -k3 -n /etc/passwd` |
| `uniq` | Elimina duplicados adyacentes (`-c` cuenta ocurrencias, `-d` solo duplicados; usar tras `sort`). | `sort ips.txt \| uniq -c \| sort -nr` |
| `tr` | Sustituye o elimina caracteres (`-s` comprime repetidos, `-c` complemento, `-d` elimina). | `echo "hola" \| tr 'a-z' 'A-Z'`<br>`tr -s ' ' < texto.txt` |
| `sed` | Editor de flujo para sustituir cadenas (`g` todas las apariciones por línea, `-i` edita el fichero). | `sed 's/cadena1/cadena2/g' archivo.txt`<br>`sed -i 's/http:/https:/g' enlaces.txt` |
| `grep` | Busca coincidencias (`-i` sin mayús., `-v` invertido, `-c` cuenta, `-r` recursivo, `-w` palabra exacta, `-n` línea). | `grep -rn "PermitRootLogin" /etc/ssh/`<br>`cat archivo.txt \| grep -iv "error"` |
| `cut` | Extrae columnas delimitadas (`-d` separador, `-f` campos). | `cut -d':' -f1,3,5 /etc/passwd`<br>`cut -d':' -f3-5 prueba.txt` |
| `paste` | Une varios archivos línea por línea (`-d` separador entre columnas). | `paste -d':' fichero1.txt fichero2.txt` |
| `join` | Une dos ficheros por un campo común (ambos deben estar previamente ordenados por ese campo). | `join -t':' -1 1 -2 1 fich1.txt fich2.txt` |
| `awk` | Extrae y procesa campos según condiciones (`-F` separador, `$0` toda la línea, `&&` Y, `\|\|` O). | `awk -F':' '{print $5 "-" $4}' fichero`<br>`awk -F':' '$1 == 1000 {print $2}' fichero`<br>`awk -F':' '$5 > 100 && $5 <= 200 {print $8}' fichero`<br>`awk -F':' '$2 != "ES" {print $1}' fichero` |

---

## 8. Permisos y propiedad

> **Octales:** Lectura `r = 4` · Escritura `w = 2` · Ejecución `x = 1` · **Entidades:** Usuario (`u`), Grupo (`g`), Otros (`o`), Todos (`a`).

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `id` | Muestra el `UID`, `GID` y los grupos a los que pertenece un usuario. | `id`<br>`id www-data` |
| `chmod` | Cambia permisos en modo octal o simbólico (`-R` recursivo). | `chmod 746 agua.txt`<br>`chmod u=rwx,g+r agua.txt`<br>`chmod -R 755 /var/www/html` |
| `chown` | Cambia el usuario propietario y/o grupo de un archivo o directorio (`-R` recursivo). | `sudo chown -R www-data:www-data /var/www/html` |
| `chgrp` | Cambia únicamente el grupo propietario de un archivo o directorio. | `sudo chgrp adm /var/log/syslog` |
| `umask` | Consulta o define la máscara de permisos por defecto (permanente en `~/.bashrc`). | `umask`<br>`umask 027` |
| `chmod o+t` | Aplica el **Sticky bit** a un directorio: solo el propietario (o root) puede borrar sus archivos dentro. | `chmod o+t /srv/compartido` |

---

## 9. Procesos y servicios (systemd)

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `ps` | Muestra una instantánea de los procesos en ejecución. | `ps aux \| grep apache2` |
| `top` / `htop` | Monitor interactivo de CPU, RAM y procesos en tiempo real. | `htop` |
| `kill` / `pkill` | Envía señales a procesos (`-15` SIGTERM amable, `-9` SIGKILL forzado). | `kill -15 1234`<br>`pkill -9 firefox` |
| `systemctl` | Controla servicios (`status`, `start`, `stop`, `restart`, `enable`, `disable`). | `sudo systemctl enable --now ssh`<br>`systemctl status apache2` |

---

## 10. Red, recursos compartidos y SSH

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `smb://IP/carpeta` | Conecta desde el gestor de archivos a una carpeta compartida por Samba/SMB. | `smb://192.168.2.10/compartida` |
| `ip` | Muestra o configura interfaces/IP (`a`) y tabla de rutas (`r`). | `ip -br a`<br>`ip r` |
| `ss` | Lista puertos TCP/UDP en escucha y procesos asociados. | `ss -tulnp \| grep :80` |
| `ping` | Comprueba conectividad ICMP (`-c` limita el número de paquetes). | `ping -c 4 8.8.8.8` |
| `traceroute` | Traza los saltos de red hasta el destino. | `traceroute debian.org` |
| `dig` | Realiza consultas detalladas de registros DNS. | `dig @1.1.1.1 github.com A` |
| `curl` / `wget` | Peticiones HTTP/HTTPS (`-I` cabeceras) o descarga directa de archivos. | `curl -I http://localhost`<br>`wget https://example.com/archivo.tar.gz` |
| `ssh` | Inicia sesión remota cifrada por SSH (`-p` puerto). | `ssh admin@192.168.1.50` |
| `ssh-keygen` | Genera un par de claves criptográficas pública y privada para autenticación SSH. | `ssh-keygen -t ed25519` |
| `ssh-copy-id` | Copia la clave pública al servidor remoto para acceder sin contraseña. | `ssh-copy-id -i ~/.ssh/id_ed25519.pub root@192.168.1.50` |
| `scp` | Copia archivos de forma segura a través de SSH (`-r` recursivo). | `scp backup.tar.gz admin@192.168.1.50:/tmp/` |
| `rsync` | Sincroniza archivos de forma incremental local o remotamente. | `rsync -avz /var/www/ admin@192.168.1.50:/backup/www/` |
| `ufw` / `firewall-cmd` | Gestión del cortafuegos (Debian/Ubuntu vs. RHEL/Rocky). | `sudo ufw allow 22/tcp`<br>`sudo ufw status verbose`<br>`sudo firewall-cmd --list-all` |

---

## 11. Variable PATH y gestión de paquetes

### Variable `PATH`

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `echo $PATH` | Muestra la lista de directorios donde el sistema busca los ejecutables. | `echo $PATH` |
| `export PATH=...` | Añade un directorio nuevo al `$PATH` (al final o al principio con prioridad). | `export PATH=$PATH:/mi/directorio`<br>`export PATH=/mi/directorio:$PATH` |

### Familia Debian / Ubuntu (`apt`, `apt-get` y `dpkg`)

> **Caché de paquetes descargados:** `/var/cache/apt/archives`

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `apt update` | Actualiza el índice local de repositorios. | `sudo apt-get update` |
| `apt upgrade` / `dist-upgrade` | Actualiza paquetes instalados (`dist-upgrade` resuelve cambios de dependencias). | `sudo apt-get upgrade -y`<br>`sudo apt-get dist-upgrade` |
| `apt install` | Instala un paquete o reinstala uno existente (`--reinstall`). | `sudo apt-get install apache2`<br>`sudo apt-get install --reinstall apache2` |
| `apt remove` / `purge` | Elimina un paquete (`--purge` borra también sus archivos de configuración). | `sudo apt-get remove apache2`<br>`sudo apt-get remove --purge apache2` |
| `apt autoremove` | Elimina dependencias huérfanas que ya no se necesitan. | `sudo apt autoremove` |
| `apt clean` / `autoclean` | Limpia la caché de paquetes `.deb` descargados en `/var/cache/apt/archives`. | `sudo apt-get clean`<br>`sudo apt-get autoclean` |
| `apt-cache search` / `apt search` | Busca paquetes disponibles en los repositorios por palabra clave. | `apt-cache search rsyslog` |
| `apt show` / `apt policy` | Muestra información detallada o versiones instaladas/candidatas de un paquete. | `apt show apache2`<br>`apt policy apache2` |
| `dpkg` | Instala paquetes `.deb` locales (`-i`) o lista todos los instalados (`-l`). | `sudo dpkg -i paquete.deb`<br>`dpkg -l` |

### Familia RHEL / Rocky Linux (`dnf` y `rpm`)

| Comando | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `dnf check-update` / `upgrade` | Comprueba actualizaciones y actualiza los paquetes del sistema. | `sudo dnf upgrade -y` |
| `dnf install` / `remove` | Instala o elimina paquetes desde los repositorios. | `sudo dnf install httpd`<br>`sudo dnf remove httpd` |
| `dnf search` | Busca un paquete en los repositorios. | `dnf search nginx` |
| `rpm` | Instala un paquete `.rpm` local (`-i`) o lista los paquetes instalados (`-qa`). | `sudo dnf install ./paquete.rpm`<br>`rpm -qa` |

---

[⬅️ Anterior: Introducción a Linux](01_introduccion_linux.md) · [Índice](README.md) · [Siguiente: Práctica 1 ➡️](03_practica1_repaso_linux.md)
