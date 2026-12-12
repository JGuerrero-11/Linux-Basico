# Práctica 2: Administración de discos, configuración de red y administración remota

> [!NOTE]
> **Estado:** Completada en el laboratorio de máquinas virtuales (**Debian 13 Trixie**, máquina virtual `Debian-Hanoi`, hostname **`JGuerrero`**, IP `192.168.0.142/16`).

## Objetivos

- Inventariar dispositivos de bloque, particiones, sistemas de archivos, UUID y espacio ocupado/disponible en Debian mediante `lsblk`, `fdisk`, `df`, `du` y `/etc/fstab`.
- Realizar un flujo completo de particionado MBR (`sfdisk`), formateo en `ext4` (`mkfs.ext4`), montaje manual (`mount`), verificación de escritura y desmontaje seguro usando una imagen de disco virtual (`losetup`).
- Analizar la configuración de red del sistema (`ip`, `/etc/network/interfaces`, `nmcli`), la resolución de nombres (`/etc/resolv.conf`, `/etc/hosts`, `getent`) y verificar conectividad y puertos en escucha (`ping`, `ss`).
- Auditar y gestionar la administración remota segura mediante **OpenSSH** (`systemctl`, `sshd -T`, sesiones activas, sockets TCP `:22`, generación de pares de claves Ed25519 con `ssh-keygen`, transferencia segura `scp`/`sftp` y revisión de registros con `journalctl`).

---

## 1.- Administración de discos, particiones y sistemas de archivos

### 1.1.- Inventario de dispositivos de bloque y tabla de particiones (`lsblk`, `fdisk`)

Para inspeccionar la topología física y lógica del almacenamiento en `JGuerrero` se emplean `lsblk -f` (muestra árbol de dispositivos, tipo de sistema de archivos, etiqueta, UUID, espacio disponible y punto de montaje) y `fdisk -l /dev/sda` (detalla la geometría del disco y su tabla de particiones):

```bash
lsblk -f
fdisk -l /dev/sda
```

| Dispositivo | Tamaño | Tipo / FS | Etiqueta / Rol | UUID | Punto de montaje |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/dev/sda` | `40 GiB` | Disco `dos` (MBR) | `VBOX HARDDISK` (`0x419a7c44`) | — | — |
| `/dev/sda1` | `18,6 GiB` | `ext4` (`1.0`) | Sistema raíz (bootable `*`) | `a6acdc57-07a9-46c6-a6bd-87fc5598fba0` | `/` |
| `/dev/sda2` | `18,6 GiB` | `ext4` (`1.0`) | Directorios personales | `8b4e43bd-03d6-475d-bca6-b45b0af4f238` | `/home` |
| `/dev/sda3` | `2,7 GiB` | `swap` (`1`) | Memoria de intercambio | `97199e90-020f-4be5-85cd-9f3d1f28b24a` | `[SWAP]` |
| `/dev/sr0` | — | Unidad óptica | CD/DVD virtual | — | `/media/cdrom0` (bajo demanda) |

![Inventario de discos y particiones con lsblk y fdisk en JGuerrero](img/p2_01_discos_lsblk_fdisk.png)

### 1.2.- Uso de espacio y tabla de montaje persistente (`df`, `du`, `/etc/fstab`)

Mientras que `df -hT` informa del espacio libre y ocupado por **sistema de archivos montado**, `du -sh` calcula el tamaño real ocupado por **directorios concretos**. Por su parte, `/etc/fstab` define qué particiones (identificadas de forma persistente por su `UUID`) se montan automáticamente al arrancar el sistema:

```bash
df -hT / /home
du -sh /var/log /home /etc 2>/dev/null
grep -vE "^(#|$)" /etc/fstab
```

- **`/` (`/dev/sda1`, `ext4`):** `19G` totales, `5,0G` usados (`29%`), `13G` disponibles; montado con opción `errors=remount-ro` (pase `fsck` `1`).
- **`/home` (`/dev/sda2`, `ext4`):** `19G` totales, `27M` usados (`1%`), `18G` disponibles; montado con opción `defaults` (pase `fsck` `2`).
- **Directorios analizados (`du -sh`):** `/var/log` (`42M`), `/home` (`25M`), `/etc` (`11M`).

![Uso de disco con df, du y contenido de /etc/fstab en JGuerrero](img/p2_02_espacio_df_du_fstab.png)

### 1.3.- Práctica de particionado, formateo `ext4` y montaje (`losetup`, `sfdisk`, `mkfs.ext4`, `mount`)

Para practicar el ciclo completo de preparación de un nuevo disco sin alterar el almacenamiento principal `/dev/sda`, se crea una imagen de disco de `200 MiB` (`/var/tmp/disco_p2.img`), se asocia a un dispositivo de bucle (*loopback*), se crea una tabla de particiones MBR con una partición Linux primaria, se formatea en `ext4` con la etiqueta `DATOS_P2` y se monta en `/mnt/datos_p2`:

```bash
dd if=/dev/zero of=/var/tmp/disco_p2.img bs=1M count=200 status=none
LOOP=$(losetup -f --show /var/tmp/disco_p2.img)
printf "label: dos\n,,L\n" | sfdisk -q "$LOOP"
losetup -d "$LOOP"
LOOP=$(losetup -fP --show /var/tmp/disco_p2.img)

mkfs.ext4 -q -L DATOS_P2 "${LOOP}p1"
mkdir -p /mnt/datos_p2 && mount "${LOOP}p1" /mnt/datos_p2
echo "Prueba de montaje en $(hostname) - $(date +%F)" > /mnt/datos_p2/prueba_p2.txt

lsblk -f "$LOOP"
df -hT /mnt/datos_p2
cat /mnt/datos_p2/prueba_p2.txt
```

Se comprueba que `/dev/loop1p1` queda montado en `/mnt/datos_p2` como `ext4` (`181M` útiles, `167M` disponibles, etiqueta `DATOS_P2`) y que el archivo `prueba_p2.txt` se escribe y lee correctamente. Finalmente se desmonta y limpia el recurso temporal:

```bash
umount /mnt/datos_p2
losetup -D
rm -f /var/tmp/disco_p2.img
rmdir /mnt/datos_p2
```

![Particionado, formateo ext4 y montaje de disco virtual en JGuerrero](img/p2_03_particionado_montaje.png)

---

## 2.- Configuración de red, DNS y pruebas de conectividad

### 2.1.- Interfaces, direccionamiento IP y tabla de enrutamiento (`ip`)

Mediante el conjunto de herramientas moderno `iproute2` (`ip`) se consultan las interfaces de red activas, las direcciones IPv4/IPv6 asignadas y las rutas del sistema:

```bash
hostname
ip -c -br a
ip -c -4 a show enp0s3
ip -c r
```

- **Interfaz `lo` (loopback):** `127.0.0.1/8` y `::1/128`.
- **Interfaz `enp0s3` (Adaptador Puente):** estado `UP`, IPv4 `192.168.0.142/16` (broadcast `192.168.255.255`, asignada por DHCP) e IPv6 `fdbb:64a4:62a6:1:...` más enlace local `fe80::a00:27ff:fe14:a228/64`.
- **Puerta de enlace predeterminada (`default`):** `192.168.0.1` a través de `enp0s3` (`proto dhcp metric 100`).

![Interfaces de red, direcciones IP y tabla de rutas en JGuerrero](img/p2_04_red_ip_rutas.png)

### 2.2.- Ficheros de configuración de red y resolución DNS

En Debian con entorno de escritorio, `/etc/network/interfaces` gestiona únicamente la interfaz `lo` (`auto lo` / `iface lo inet loopback`), delegando la interfaz cableada `enp0s3` a **NetworkManager** (`Wired connection 1`):

```bash
grep -vE "^(#|$)" /etc/network/interfaces
nmcli device status
cat /etc/resolv.conf
cat /etc/hosts
```

- **`/etc/resolv.conf`:** generado automáticamente por NetworkManager con los servidores DNS `192.168.0.1` (IPv4) y `fdbb:64a4:62a6:1::1` (IPv6).
- **`/etc/hosts`:** resolución local estática para `127.0.0.1 localhost` y `127.0.1.1 JGuerrero`.

![Configuración de red, NetworkManager, resolv.conf y hosts en JGuerrero](img/p2_05_red_config_dns.png)

### 2.3.- Pruebas de conectividad, resolución de nombres y puertos en escucha

Se verifica la conectividad por capas (puerta de enlace local, salida a Internet por IP pública, resolución DNS externa) y se auditan los servicios que escuchan en red mediante `ss -tulnp`:

```bash
ping -c 2 192.168.0.1 && ping -c 2 8.8.8.8
getent hosts debian.org
ss -tulnp
```

| Protocolo | Dirección y puerto local | Servicio / Proceso | Ámbito |
| :--- | :--- | :--- | :--- |
| `TCP` | `0.0.0.0:22` y `[::]:22` | `sshd` | Todas las interfaces (acceso remoto SSH) |
| `TCP` | `*:80` | `apache2` | Todas las interfaces (servidor web HTTP) |
| `TCP` | `127.0.0.1:631` y `[::1]:631` | `cupsd` | Solo local (sistema de impresión) |
| `UDP` | `0.0.0.0:5353` y `[::]:5353` | `avahi-daemon` | Red local (descubrimiento mDNS) |

![Pruebas de conectividad ICMP, DNS y puertos en escucha con ss](img/p2_06_red_conectividad_puertos.png)

---

## 3.- Administración remota mediante OpenSSH

### 3.1.- Estado del servicio, directivas efectivas y sesiones activas

Se comprueba el estado de la unidad `ssh.service`, los parámetros efectivos del demonio (`sshd -T`), los usuarios conectados (`who`) y las conexiones TCP establecidas en el puerto `22`:

```bash
systemctl status ssh --no-pager -l | head -n 14
sshd -T | grep -E "^(port|permitrootlogin|passwordauthentication|pubkeyauthentication) "
who
ss -tnp | grep :22
```

- **`ssh.service`:** activo (`Main PID: 2961`), consumiendo ~`5,1M` de memoria y aceptando autenticación por clave pública (`Accepted publickey for root from 192.168.0.217 ... ssh2: ED25519`).
- **Directivas clave:** `port 22`, `permitrootlogin without-password` (solo permite acceso directo a `root` mediante clave pública, bloqueando contraseña), `pubkeyauthentication yes` y `passwordauthentication yes`.
- **Sesiones (`who` y `ss`):** se distinguen las sesiones locales (`tty2`, `tty3`) de las sesiones remotas (`sshd pts/0`, `sshd pts/1`) y sus sockets TCP en estado `ESTAB` sobre `192.168.0.142:22`.

![Estado de ssh.service, directivas sshd -T y sesiones SSH activas](img/p2_07_ssh_servicio_config.png)

### 3.2.- Autenticación por clave pública (Ed25519), transferencia segura y registros

Para reforzar la seguridad y automatizar conexiones sin contraseña se utiliza criptografía asimétrica **Ed25519**. La clave privada debe mantener permisos restrictivos (`600`, `-rw-------`) y la clave pública (`.pub`, `644`) se copia al archivo `~/.ssh/authorized_keys` del servidor destino (por ejemplo mediante `ssh-copy-id`):

```bash
ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519_p2 -N "" -C "admin@JGuerrero"
ls -la /root/.ssh/id_ed25519_p2*
cat /root/.ssh/id_ed25519_p2.pub
journalctl -u ssh -n 6 --no-pager
```

Para la transferencia cifrada de archivos sobre el mismo canal SSH (puerto `22`) se utilizan `scp` o `sftp`:

```bash
# Copiar un archivo desde el cliente Windows/Linux hacia JGuerrero
scp informe.txt usuario@192.168.0.142:/home/usuario/

# Descargar un archivo desde JGuerrero al equipo local
scp usuario@192.168.0.142:/var/log/apache2/access.log ./
```

Por último, `journalctl -u ssh` permite auditar todos los intentos de inicio de sesión, métodos de autenticación empleados (`publickey`), IPs de origen y cierre de sesiones PAM.

![Generación de clave Ed25519 y auditoría de registros SSH con journalctl](img/p2_08_ssh_claves_logs.png)

---

[⬅️ Volver al índice](README.md) · [Anterior: Práctica 1](03_practica1_repaso_linux.md) · [Siguiente: Práctica 3](05_practica3_rocky_linux.md)
