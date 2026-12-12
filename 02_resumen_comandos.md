# 02. Resumen de Comandos Esenciales en Linux

Chuleta técnica de referencia rápida para administración de sistemas en **Debian / Ubuntu** y **RHEL / Rocky Linux**.

---

## 1. Navegación y ayuda

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `pwd` | `pwd` | Muestra la ruta absoluta del directorio actual. | `pwd` |
| `ls` | `ls [opciones] [ruta]` | Lista archivos y directorios (`-l` detalle, `-a` ocultos, `-h` tamaño legible). | `ls -lah /var/log` |
| `cd` | `cd [ruta]` | Cambia de directorio (`~` home, `-` anterior, `..` padre). | `cd /etc/ssh` |
| `tree` | `tree [opciones] [ruta]` | Muestra la estructura en árbol (`-L N` limita profundidad). | `tree -L 2 /etc` |
| `find` | `find ruta [criterios]` | Busca archivos por nombre, tipo, tamaño o permisos. | `find /var/log -name "*.log" -type f` |
| `which` | `which comando` | Muestra la ruta del ejecutable en el `$PATH`. | `which systemctl` |
| `man` | `man [sección] comando` | Abre el manual oficial del comando. | `man 5 fstab` |
| `apropos` | `apropos palabra` | Busca comandos relacionados por descripción en los manuales. | `apropos partition` |

---

## 2. Archivos, directorios, compresión y permisos

### Gestión de archivos y enlaces

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `mkdir` | `mkdir [-p] directorio` | Crea directorios (`-p` crea rutas padres si no existen). | `mkdir -p /srv/web/proyecto` |
| `touch` | `touch archivo` | Crea un archivo vacío o actualiza su marca de tiempo. | `touch notas.txt` |
| `cp` | `cp [opciones] origen destino` | Copia archivos o directorios (`-r` recursivo, `-a` preserva permisos/atributos). | `cp -a /etc/fstab /etc/fstab.bak` |
| `mv` | `mv origen destino` | Mueve o renombra archivos y directorios. | `mv informe.txt informe_final.txt` |
| `rm` | `rm [opciones] ruta` | Elimina archivos o directorios (`-r` recursivo, `-f` sin confirmación). | `rm -rf /tmp/prueba` |
| `ln` | `ln [-s] origen enlace` | Crea enlaces duros o simbólicos (`-s`). | `ln -s /var/www/html /home/admin/web` |
| `stat` | `stat archivo` | Muestra metadatos completos (inodo, tamaño, permisos, fechas). | `stat /etc/passwd` |

### Permisos y propiedad

- **Valores octales:** lectura `r = 4`, escritura `w = 2`, ejecución `x = 1`.
- **Grupos de permisos:** Usuario propietario (`u`), Grupo (`g`), Otros (`o`), Todos (`a`).

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `chmod` | `chmod modo archivo` | Cambia permisos en modo octal o simbólico (`-R` recursivo). | `chmod 640 secreto.txt` / `chmod u+x script.sh` |
| `chown` | `chown [-R] usuario[:grupo] ruta` | Cambia el propietario y/o grupo de un archivo o carpeta. | `chown -R www-data:www-data /var/www/html` |
| `chgrp` | `chgrp [-R] grupo ruta` | Cambia únicamente el grupo propietario. | `chgrp adm /var/log/syslog` |
| `umask` | `umask [máscara]` | Consulta o define la máscara de permisos por defecto al crear archivos. | `umask 027` |

### Compresión y empaquetado

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `tar` | `tar [opciones] archivo.tar.gz ruta` | Empaqueta y comprime (`-c` crear, `-x` extraer, `-z` gzip, `-v` detalle, `-f` fichero). | `tar -czvf backup_etc.tar.gz /etc` |
| `tar` (extraer) | `tar -xzvf archivo.tar.gz [-C ruta]` | Descomprime un `.tar.gz` en el directorio actual o indicado con `-C`. | `tar -xzvf backup_etc.tar.gz -C /tmp` |
| `gzip` / `gunzip` | `gzip archivo` / `gunzip archivo.gz` | Comprime o descomprime un único archivo en formato `.gz`. | `gzip registros.log` |
| `zip` / `unzip` | `zip -r out.zip dir` / `unzip out.zip` | Comprime o extrae archivos en formato `.zip`. | `zip -r web.zip /var/www/html` |

---

## 3. Visualización, redireccionamiento y filtros

### Redireccionamientos y tuberías

| Operador | Significado | Ejemplo real |
| :--- | :--- | :--- |
| `>` | Redirige la salida estándar (`stdout`) sobrescribiendo el archivo. | `ls -l > listado.txt` |
| `>>` | Redirige la salida estándar añadiendo al final del archivo. | `date >> registro.log` |
| `2>` | Redirige la salida de error (`stderr`). | `find / -name "*.conf" 2> errores.txt` |
| `&>` | Redirige `stdout` y `stderr` al mismo archivo. | `apt update &> update.log` |
| `<` | Toma la entrada estándar (`stdin`) desde un archivo. | `sort < nombres.txt` |
| `\|` | Conecta la salida de un comando con la entrada del siguiente (*pipe*). | `ps aux \| grep sshd` |

### Lectura y procesamiento de texto

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `cat` | `cat [-n] archivo` | Muestra el contenido completo (`-n` numera líneas). | `cat -n /etc/hosts` |
| `less` | `less archivo` | Paginador interactivo para archivos grandes (`q` para salir, `/` buscar). | `less /var/log/syslog` |
| `head` / `tail` | `head -n N` / `tail -n N [-f]` | Muestra primeras/últimas `N` líneas (`-f` sigue cambios en vivo). | `tail -n 30 -f /var/log/auth.log` |
| `grep` | `grep [opciones] patrón archivo` | Filtra líneas (`-i` ignora mayús., `-n` línea, `-r` recursivo, `-E` regex extendida). | `grep -rn "PermitRootLogin" /etc/ssh/` |
| `cut` | `cut -d 'sep' -f campos` | Extrae columnas delimitadas por un carácter. | `cut -d ':' -f 1,7 /etc/passwd` |
| `sort` | `sort [opciones] archivo` | Ordena líneas (`-n` numérico, `-r` inverso, `-k N` por columna). | `sort -t ':' -k 3 -n /etc/passwd` |
| `uniq` | `uniq [-c] [-d]` | Elimina líneas duplicadas adyacentes (`-c` cuenta ocurrencias; usar tras `sort`). | `sort ips.txt \| uniq -c \| sort -nr` |
| `wc` | `wc [-l \| -w \| -c] archivo` | Cuenta líneas (`-l`), palabras (`-w`) o bytes (`-c`). | `wc -l /var/log/syslog` |
| `tr` | `tr 'origen' 'destino'` | Sustituye o elimina caracteres (`-d` borra). | `echo "hola" \| tr 'a-z' 'A-Z'` |
| `sed` | `sed 's/patron/reemplazo/g' archivo` | Editor de flujo para sustituciones o borrado de líneas. | `sed -i 's/http:/https:/g' enlaces.txt` |
| `awk` | `awk '{print $1,$3}' archivo` | Procesa texto por columnas y patrones. | `awk -F ':' '$3 >= 1000 {print $1}' /etc/passwd` |
| `tee` | `comando \| tee [-a] archivo` | Muestra la salida por pantalla y a la vez la guarda en un archivo. | `ip a \| tee red.txt` |

---

## 4. Red y administración remota

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `ip` | `ip a` / `ip r` | Muestra o configura interfaces/IP (`a`) y tabla de rutas (`r`). | `ip -br a` |
| `ss` | `ss -tulnp` | Lista puertos TCP/UDP en escucha y procesos asociados. | `ss -tulnp \| grep :80` |
| `ping` | `ping [-c N] destino` | Comprueba conectividad ICMP (`-c` limita el número de paquetes). | `ping -c 4 8.8.8.8` |
| `traceroute` | `traceroute destino` | Traza los saltos de red hasta el destino. | `traceroute debian.org` |
| `dig` | `dig [@dns] dominio [tipo]` | Consulta registros DNS detallados. | `dig @1.1.1.1 github.com A` |
| `curl` | `curl [opciones] URL` | Realiza peticiones HTTP/HTTPS (`-I` cabeceras, `-L` redirecciones). | `curl -I http://localhost` |
| `wget` | `wget [opciones] URL` | Descarga archivos desde HTTP/HTTPS/FTP. | `wget https://example.com/archivo.tar.gz` |
| `ssh` | `ssh [-p puerto] usuario@host` | Inicia sesión remota cifrada por SSH. | `ssh admin@192.168.1.50` |
| `scp` | `scp [-r] origen destino` | Copia archivos de forma segura sobre SSH. | `scp backup.tar.gz admin@192.168.1.50:/tmp/` |
| `rsync` | `rsync -avz origen destino` | Sincroniza archivos incrementalmente local o remotamente. | `rsync -avz /var/www/ admin@192.168.1.50:/backup/www/` |
| `ufw` / `firewall-cmd` | `ufw allow 22/tcp` / `firewall-cmd --list-all` | Gestión de cortafuegos (Ubuntu/Debian vs. RHEL/Rocky). | `sudo ufw status verbose` |

---

## 5. Sistema, procesos y discos

### Sistema, procesos y servicios (`systemd`)

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `uname` | `uname -a` | Muestra arquitectura, versión del kernel y nombre del host. | `uname -a` |
| `hostnamectl` | `hostnamectl [set-hostname nombre]` | Consulta o cambia el nombre de máquina. | `sudo hostnamectl set-hostname Debian-Hanoi` |
| `uptime` | `uptime` | Tiempo encendido del sistema y carga media (*load average*). | `uptime` |
| `ps` | `ps aux` | Instantánea de todos los procesos en ejecución. | `ps aux \| grep apache2` |
| `top` / `htop` | `top` / `htop` | Monitor interactivo de CPU, RAM y procesos en tiempo real. | `htop` |
| `kill` / `pkill` | `kill [-9] PID` / `pkill nombre` | Envía señales a procesos (`SIGTERM` 15, `SIGKILL` 9). | `kill -15 1234` |
| `systemctl` | `systemctl acción servicio` | Controla servicios (`status`, `start`, `stop`, `restart`, `enable`). | `sudo systemctl enable --now ssh` |
| `journalctl` | `journalctl [-u servicio] [-f]` | Consulta registros del sistema gestionados por `systemd`. | `journalctl -u ssh -n 50 --no-pager` |
| `free` | `free -h` | Muestra el uso de memoria RAM y *swap* en formato legible. | `free -h` |

### Discos y sistemas de archivos

| Comando | Sintaxis | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `df` | `df -hT` | Espacio libre/usado y tipo de sistema de archivos por partición. | `df -hT` |
| `du` | `du -sh ruta` | Calcula el tamaño ocupado por un directorio o archivo. | `du -sh /var/log/*` |
| `lsblk` | `lsblk -f` | Lista discos, particiones, UUID y puntos de montaje. | `lsblk -f` |
| `fdisk` | `sudo fdisk -l [dispositivo]` | Muestra o edita tablas de particiones MBR/GPT. | `sudo fdisk -l /dev/sda` |
| `mkfs` | `sudo mkfs.ext4 /dev/sdb1` | Formatea una partición con un sistema de archivos. | `sudo mkfs.ext4 /dev/sdb1` |
| `mount` / `umount` | `sudo mount dev punto` / `sudo umount punto` | Monta o desmonta sistemas de archivos. | `sudo mount /dev/sdb1 /mnt/datos` |

---

## 6. Gestión de paquetes

### Familia Debian / Ubuntu (`apt` y `dpkg`)

| Acción | Comando |
| :--- | :--- |
| Actualizar índice de repositorios | `sudo apt update` |
| Actualizar paquetes instalados | `sudo apt upgrade -y` |
| Instalar un paquete | `sudo apt install nombre_paquete` |
| Eliminar paquete (conservando config.) | `sudo apt remove nombre_paquete` |
| Eliminar paquete y su configuración | `sudo apt purge nombre_paquete` |
| Limpiar dependencias huérfanas | `sudo apt autoremove` |
| Buscar paquete en repositorios | `apt search palabra` |
| Instalar paquete `.deb` local | `sudo apt install ./paquete.deb` (o `sudo dpkg -i paquete.deb`) |
| Listar paquetes instalados | `dpkg -l` |

### Familia RHEL / Rocky Linux (`dnf` y `rpm`)

| Acción | Comando |
| :--- | :--- |
| Comprobar actualizaciones | `sudo dnf check-update` |
| Actualizar sistema | `sudo dnf upgrade -y` |
| Instalar un paquete | `sudo dnf install nombre_paquete` |
| Eliminar un paquete | `sudo dnf remove nombre_paquete` |
| Buscar paquete en repositorios | `dnf search palabra` |
| Instalar paquete `.rpm` local | `sudo dnf install ./paquete.rpm` |
| Listar paquetes instalados | `rpm -qa` |

---

[⬅️ Anterior: Introducción a Linux](01_introduccion_linux.md) · [Índice](README.md) · [Siguiente: Práctica 1 ➡️](03_practica1_repaso_linux.md)
