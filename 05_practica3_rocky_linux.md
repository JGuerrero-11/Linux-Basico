# Práctica 3: Estudio práctico de Rocky Linux

> [!NOTE]
> **Estado:** Completada en el laboratorio de máquinas virtuales (**Rocky Linux 10.3 *Red Quartz***, máquina virtual `Rocky-Linux`, hostname **`JGuerrero`**, interfaz `enp0s3` con IP `10.0.2.15/24` en modo NAT).

## Objetivos

- Configurar e identificar el entorno base de **Rocky Linux 10.3 (*Red Quartz*)** en VirtualBox fijando el hostname **`JGuerrero`** mediante `hostnamectl` y verificando kernel y versión del sistema.
- Administrar repositorios y paquetes en la familia **RHEL/Enterprise Linux** utilizando `dnf` y `rpm`, incluyendo la activación del repositorio externo **EPEL** (*Extra Packages for Enterprise Linux*).
- Consultar metadatos, firmas GPG, archivos instalados y desinstalación limpia de paquetes (`dnf search`, `dnf info`, `dnf install`, `rpm -qi`, `rpm -ql`, `dnf remove`).
- Configurar, inspeccionar y verificar la red del sistema con **NetworkManager** tanto por línea de comandos (`nmcli`) como mediante su interfaz textual interactiva (`nmtui` / `nmtui-edit`).

---

## 1.- Sistema inicial y configuración del hostname

Tras iniciar la máquina virtual **`Rocky-Linux`** en Oracle VirtualBox (4 vCPUs, 4 GB de RAM y adaptador de red NAT), se establece el nombre de host del sistema a **`JGuerrero`** y se verifica la versión de distribución y núcleo Linux:

```bash
hostnamectl set-hostname JGuerrero
hostnamectl
grep -E "^(PRETTY_NAME|VERSION_ID|ID)=" /etc/os-release
uname -r; whoami; hostname
```

| Parámetro | Valor observado en `JGuerrero` |
| :--- | :--- |
| **Distribución** | `Rocky Linux 10.3 (Red Quartz)` (`ID="rocky"`, `VERSION_ID="10.3"`) |
| **Kernel Linux** | `6.12.0-264.16.1.el10_3.x86_64` |
| **Arquitectura / Chasis** | `x86_64` / `vm` (VirtualBox) |
| **Soporte oficial (EOL)** | `Thu 2035-05-31` |
| **Hostname estático** | `JGuerrero` |

![Verificación del sistema Rocky Linux 10.3 y hostname JGuerrero](img/p3_01_sistema_hostname.png)

---

## 2.- Gestión de repositorios y paquetes (`dnf`, `rpm` y EPEL)

### 2.1.- Repositorios base y comprobación de actualizaciones (`dnf repolist`, `dnf check-update`)

En Rocky Linux (familia Red Hat), el gestor de paquetes de alto nivel es **`dnf`** (sucesor de `yum`), equivalente funcional a `apt` en Debian. Por defecto incorpora los repositorios oficiales `baseos`, `appstream` y `extras`:

```bash
dnf repolist
dnf check-update | head -n 18
```

- **`baseos` (`Rocky Linux 10 - BaseOS`):** paquetes esenciales del sistema operativo y el kernel (`6.12.0-264.25.1.el10_3` disponible en actualización).
- **`appstream` (`Rocky Linux 10 - AppStream`):** aplicaciones de usuario, entornos de ejecución y utilidades adicionales.
- **`extras` (`Rocky Linux 10 - Extras`):** paquetes complementarios mantenidos por Rocky Linux, incluido `epel-release`.

![Listado de repositorios oficiales y comprobación de actualizaciones con dnf](img/p3_02_dnf_repolist_update.png)

### 2.2.- Activación del repositorio EPEL (`epel-release`)

El repositorio **EPEL (*Extra Packages for Enterprise Linux*)**, mantenido por el proyecto Fedora, amplía el catálogo oficial con miles de herramientas de administración y desarrollo. Se instala mediante `dnf install -y epel-release` y se verifica su activación:

```bash
dnf install -y epel-release
dnf repolist
```

Durante la instalación se importa automáticamente la clave GPG oficial de Rocky Linux 10 (`0x2EBBA43F`), se instala el paquete `epel-release-10-9.el10.noarch` y el repositorio **`epel` (`Extra Packages for Enterprise Linux 10 - x86_64`)** pasa a aparecer activo en `dnf repolist`.

![Instalación de epel-release y verificación del repositorio EPEL activo](img/p3_03_epel_repo.png)

### 2.3.- Búsqueda, información e instalación de paquetes desde EPEL (`dnf`)

Para validar el funcionamiento conjunto de `dnf` y el repositorio `epel`, se busca, inspecciona e instala el monitor interactivo de procesos **`htop`**:

```bash
dnf search htop | head -n 6
dnf info htop | head -n 12
dnf install -y htop
```

- **`dnf info htop`** confirma la versión `3.3.0-5.el10_0` (`x86_64`, `196 k`, licencia `GPL-2.0-or-later`) procedente del repositorio `epel`.
- **`dnf install -y htop`** importa la clave GPG de EPEL 10 (`0xE37ED158` — `Fedora (epel10) <epel@fedoraproject.org>`) y resuelve automáticamente las dependencias necesarias (`hwloc-libs`, `libpciaccess`, `ocl-icd`).

![Búsqueda, información e instalación de htop desde EPEL con dnf](img/p3_04_dnf_instalacion.png)

### 2.4.- Consultas de bajo nivel con `rpm` y desinstalación (`dnf remove`)

Mientras `dnf` gestiona repositorios y dependencias, **`rpm`** actúa directamente sobre la base de datos local de paquetes instalados (equivalente a `dpkg` en Debian):

```bash
rpm -qi htop | head -n 12
rpm -ql htop | head -n 8
dnf remove -y htop
```

- **`rpm -qi htop`** muestra los metadatos detallados del paquete instalado (tamaño `459149` bytes, firma `RSA/SHA256`, `Source RPM` y fecha de compilación).
- **`rpm -ql htop`** enumera la ruta exacta de cada fichero desplegado en el sistema (`/usr/bin/htop`, `/usr/share/applications/htop.desktop`, documentación en `/usr/share/doc/htop/`).
- **`dnf remove -y htop`** desinstala `htop` junto con sus tres dependencias huérfanas (`hwloc-libs`, `libpciaccess`, `ocl-icd`).

| Operación | Debian (`apt` / `dpkg`) | Rocky Linux (`dnf` / `rpm`) |
| :--- | :--- | :--- |
| Actualizar índice / comprobar mejoras | `apt update` / `apt list --upgradable` | `dnf makecache` / `dnf check-update` |
| Instalar paquete y dependencias | `apt install <paquete>` | `dnf install <paquete>` |
| Eliminar paquete y dependencias sin uso | `apt autoremove --purge <paquete>` | `dnf remove <paquete>` |
| Consultar metadatos de paquete instalado | `dpkg -s <paquete>` | `rpm -qi <paquete>` |
| Listar archivos instalados por un paquete | `dpkg -L <paquete>` | `rpm -ql <paquete>` |

![Consultas de metadatos y ficheros con rpm y desinstalación con dnf remove](img/p3_05_rpm_consultas.png)

---

## 3.- Configuración de red con NetworkManager (`nmcli` y `nmtui`)

### 3.1.- Inspección de estado, dispositivos y perfiles (`nmcli`, `ip`)

En Rocky Linux la gestión de red recae íntegramente en **NetworkManager**. Mediante `nmcli` e `ip` se audita el estado global del servicio, las interfaces físicas y los perfiles de conexión activos:

```bash
nmcli general status
nmcli device status
nmcli connection show
ip -c -br a; ip -c r
```

- **`nmcli general status`:** estado `conectado`, conectividad `total`.
- **`nmcli device status` / `nmcli connection show`:** interfaz Ethernet `enp0s3` conectada bajo el perfil `enp0s3` (UUID `046128f4-24e2-3217-a7a0-c655abf68c5a`).
- **Direccionamiento y ruta (`ip`):** IPv4 `10.0.2.15/24` obtenida por DHCP sobre la red NAT de VirtualBox, con puerta de enlace predeterminada `10.0.2.2`.

![Estado de NetworkManager, perfiles nmcli e interfaces ip en JGuerrero](img/p3_06_nmcli_estado.png)

### 3.2.- Configuración interactiva mediante interfaz textual (`nmtui`)

Para administrar perfiles de red de forma guiada sin entorno gráfico completo (ideal en servidores y sesiones SSH), NetworkManager incluye la herramienta TUI **`nmtui`** (y el acceso directo al editor de perfiles **`nmtui-edit`**):

```bash
nmtui
nmtui-edit enp0s3
```

1. **Menú principal (`nmtui`):** permite modificar conexiones, activar/desactivar perfiles, cambiar el nombre de anfitrión (*hostname*) y gestionar interfaces de radio.

![Menú principal de NetworkManager TUI (nmtui) en JGuerrero](img/p3_07_nmtui_menu.png)

2. **Editor de conexión (`nmtui-edit enp0s3`):** muestra el perfil `enp0s3` asociado al dispositivo `enp0s3 (08:00:27:82:1F:EA)`, la configuración IPv4/IPv6 (`<Automático>`) y las opciones de autoconexión al arranque.

![Editor interactivo de conexión enp0s3 en nmtui](img/p3_08_nmtui_red.png)

### 3.3.- Modificación de DNS con `nmcli` y verificación de conectividad

Se añaden servidores DNS públicos (`1.1.1.1` y `8.8.8.8`) al perfil `enp0s3` mediante `nmcli`, se reactiva la conexión para aplicar los cambios y se verifica la configuración resultante en `/etc/resolv.conf`, la resolución de nombres y la conectividad ICMP:

```bash
nmcli con mod enp0s3 ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con up enp0s3
nmcli device show enp0s3 | grep -E "GENERAL\.(DEVICE|STATE|CONNECTION)|IP4\.(ADDRESS|GATEWAY|DNS)"
cat /etc/resolv.conf
ping -c 2 8.8.8.8 && ping -c 2 rockylinux.org
getent hosts rockylinux.org | head -n 2
```

- **`nmcli device show enp0s3`** y **`/etc/resolv.conf`** reflejan los tres servidores DNS activos (`1.1.1.1`, `8.8.8.8` y el DNS DHCP `192.168.0.1`).
- **`ping`** hacia `8.8.8.8` y `rockylinux.org` (`76.223.126.88`) finalizan con `0% packet loss`, confirmando salida a Internet y resolución DNS operativas.

![Verificación de DNS en nmcli, /etc/resolv.conf y conectividad en JGuerrero](img/p3_09_red_verificacion.png)

---

[⬅️ Volver al índice](README.md) · [Anterior: Práctica 2](04_practica2_discos_red_remota.md) · [Siguiente: Bibliografía](06_bibliografia.md)
