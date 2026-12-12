# 01. Introducción a Linux

## 1. ¿Qué es GNU/Linux?

**GNU/Linux** es un sistema operativo tipo Unix, multiusuario, multitarea y de código abierto. Aunque coloquialmente se le denomina **Linux**, técnicamente es la combinación de dos proyectos fundamentales:

1. **Proyecto GNU (1983, Richard Stallman):** aportó las herramientas esenciales del sistema operativo (compilador GCC, intérprete de comandos Bash, utilidades base como `ls`, `cp`, `grep`, librerías C `glibc`) bajo la filosofía de **software libre** y la licencia **GPL** (*GNU General Public License*).
2. **Kernel Linux (1991, Linus Torvalds):** el núcleo del sistema operativo, encargado de gestionar directamente el hardware y los recursos de la máquina.

### Principios clave del software libre (GPL)

- **Libertad 0:** usar el programa con cualquier propósito.
- **Libertad 1:** estudiar cómo funciona el programa y adaptarlo a tus necesidades (acceso al código fuente).
- **Libertad 2:** distribuir copias del programa.
- **Libertad 3:** mejorar el programa y publicar esas mejoras para beneficio de la comunidad.

---

## 2. El Kernel Linux

El **kernel** (núcleo) es el componente central del sistema operativo que actúa como intermediario entre el hardware físico y las aplicaciones del usuario.

### Características técnicas

- **Arquitectura monolítica modular:** todo el núcleo se ejecuta en un único espacio de memoria privilegiado (*kernel space*), lo que ofrece alto rendimiento, pero permite cargar y descargar **módulos del kernel** (`.ko`) dinámicamente en tiempo de ejecución sin reiniciar el sistema (`lsmod`, `modprobe`).
- **Separación de espacios de privilegio:**
  - **Espacio de núcleo (*Kernel Space*):** acceso directo al hardware, CPU, RAM y dispositivos de E/S.
  - **Espacio de usuario (*User Space*):** donde se ejecutan las aplicaciones, servicios y shells con privilegios restringidos. Para solicitar recursos al hardware, los programas realizan **llamadas al sistema (*syscalls*)**.

### Funciones principales del kernel

| Subsistema | Responsabilidad |
| :--- | :--- |
| **Planificación de procesos** | Asigna tiempo de CPU a cada proceso/hilo (*scheduler* CFS/EEVDF), gestiona estados y prioridades. |
| **Gestión de memoria** | Administra la RAM, la memoria virtual, la paginación y el espacio de intercambio (*swap*). |
| **Sistema de archivos virtual (VFS)** | Proporciona una interfaz unificada para distintos sistemas de archivos (`ext4`, `xfs`, `btrfs`, `nfs`, `procfs`). |
| **Controladores de dispositivos (*Drivers*)** | Abstrae discos, tarjetas de red, GPU, USB y periféricos bajo ficheros en `/dev`. |
| **Pila de red** | Implementa protocolos TCP/IP, enrutamiento, *sockets* y filtrado de paquetes (`netfilter`). |
| **Seguridad y aislamiento** | Controla permisos POSIX, capacidades (*capabilities*), *namespaces* y *cgroups* (base de contenedores). |

---

## 3. Distribuciones Linux

Una **distribución (distro)** es un sistema operativo completo empaquetado alrededor del kernel Linux. Incluye:

- El **kernel Linux** (con parches y configuración específica).
- Las **utilidades GNU** y librerías base (`glibc`).
- Un **gestor de paquetes** para instalar, actualizar y eliminar software con resolución de dependencias.
- Un **sistema de inicio (*init*)**, actualmente **`systemd`** en la gran mayoría de distribuciones modernas.
- Opcionalmente, un entorno de escritorio (GNOME, KDE Plasma, XFCE) o perfil mínimo de servidor sin interfaz gráfica.

### Familias principales en Administración de Sistemas (ASIR)

| Familia | Distribuciones representativas | Formato y gestor | Uso habitual en ASIR |
| :--- | :--- | :--- | :--- |
| **Debian** | Debian, Ubuntu, Linux Mint | `.deb` · `dpkg` / `apt` | Servidores estables (Debian Stable), nube y estaciones de trabajo (Ubuntu LTS). |
| **Red Hat (RHEL)** | RHEL, **Rocky Linux**, AlmaLinux, Fedora | `.rpm` · `rpm` / `dnf` | Entornos corporativos, servidores empresariales y certificación RHCSA. |
| **SUSE** | SUSE Linux Enterprise (SLES), openSUSE | `.rpm` · `zypper` | Entornos empresariales europeos y sistemas SAP. |
| **Arch** | Arch Linux, Manjaro | `.pkg.tar.zst` · `pacman` | Sistemas *rolling release* orientados a usuarios avanzados y personalización. |

> [!TIP]
> En administración de servidores se priorizan distribuciones con **ciclo de soporte largo (LTS)** y **paquetes probados** como **Debian Stable** o **Rocky Linux**, frente a distribuciones *rolling release* donde los cambios frecuentes pueden romper servicios en producción.

---

## 4. Arquitectura básica del sistema

### Modelo por capas

```text
+-------------------------------------------------------+
|  Aplicaciones y Servicios de Red (Apache, SSH, Bash)  |  <- Espacio de usuario
+-------------------------------------------------------+
|  Librerías del sistema (glibc) y Systemd (PID 1)      |  <- Espacio de usuario
+=======================================================+  <- Llamadas al sistema (syscalls)
|  Kernel Linux (Procesos, Memoria, VFS, Red, Drivers)  |  <- Espacio de núcleo
+-------------------------------------------------------+
|  Hardware (CPU, RAM, Discos, NIC, Periféricos)        |  <- Nivel físico
+-------------------------------------------------------+
```

### Jerarquía estándar del sistema de archivos (FHS)

En Linux **todo se representa como un archivo** (ficheros regulares, directorios, enlaces, dispositivos, *sockets* y tuberías) bajo una única raíz **`/`**:

| Directorio | Propósito principal |
| :--- | :--- |
| `/` | Directorio raíz del sistema; origen de toda la jerarquía. |
| `/bin` y `/usr/bin` | Comandos esenciales disponibles para todos los usuarios (`ls`, `cp`, `cat`). |
| `/sbin` y `/usr/sbin` | Binarios de administración del sistema (`ip`, `fdisk`, `systemctl`). |
| `/boot` | Kernel (`vmlinuz`), imagen inicial (`initrd`/`initramfs`) y gestor de arranque (`GRUB`). |
| `/dev` | Archivos especiales de dispositivos de hardware (`sda`, `nvme0n1`, `tty`, `null`). |
| `/etc` | Archivos de configuración global del sistema y servicios (`/etc/fstab`, `/etc/ssh/sshd_config`). |
| `/home` | Directorios personales de los usuarios estándar (`/home/usuario`). |
| `/root` | Directorio personal del superusuario (`root`). |
| `/lib` y `/lib64` | Librerías compartidas y módulos del kernel (`/lib/modules`). |
| `/mnt` y `/media` | Puntos de montaje temporales (`/mnt`) y medios extraíbles (`/media`). |
| `/opt` | Software adicional o de terceros instalado manualmente. |
| `/proc` y `/sys` | Sistemas de archivos virtuales en memoria con información en vivo del kernel y procesos. |
| `/tmp` | Archivos temporales (suelen limpiarse al reiniciar). |
| `/usr` | Aplicaciones, librerías y documentación compartida del sistema. |
| `/var` | Datos variables: registros/logs (`/var/log`), colas, bases de datos y sitios web (`/var/www`). |

---

[⬅️ Volver al índice](README.md) · [Siguiente: Resumen de comandos ➡️](02_resumen_comandos.md)
