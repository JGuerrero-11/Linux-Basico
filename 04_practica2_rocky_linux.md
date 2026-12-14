# Práctica 2: Ampliación — Estudio de Rocky Linux (Instalación de paquetes)

> [!NOTE]
> **Estado:** Completada en el laboratorio de máquinas virtuales (**Rocky Linux 10.3 *Red Quartz***, máquina virtual `Rocky-Linux`, hostname **`JGuerrero`**).

## Objetivos

- Configurar e identificar el entorno base de **Rocky Linux 10.3 (*Red Quartz*)** en VirtualBox fijando el hostname **`JGuerrero`** mediante `hostnamectl` y verificando kernel y versión del sistema.
- Administrar repositorios y paquetes en la familia **RHEL/Enterprise Linux** utilizando `dnf` y `rpm`, incluyendo la activación del repositorio externo **EPEL** (*Extra Packages for Enterprise Linux*).
- Consultar metadatos, firmas GPG, archivos instalados y desinstalación limpia de paquetes (`dnf search`, `dnf info`, `dnf install`, `rpm -qi`, `rpm -ql`, `dnf remove`).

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

![Verificación del sistema Rocky Linux 10.3 y hostname JGuerrero](img/p2_01_sistema_hostname.png)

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

![Listado de repositorios oficiales y comprobación de actualizaciones con dnf](img/p2_02_dnf_repolist_update.png)

### 2.2.- Activación del repositorio EPEL (`epel-release`)

El repositorio **EPEL (*Extra Packages for Enterprise Linux*)**, mantenido por el proyecto Fedora, amplía el catálogo oficial con miles de herramientas de administración y desarrollo. Se instala mediante `dnf install -y epel-release` y se verifica su activación:

```bash
dnf install -y epel-release
dnf repolist
```

Durante la instalación se importa automáticamente la clave GPG oficial de Rocky Linux 10 (`0x2EBBA43F`), se instala el paquete `epel-release-10-9.el10.noarch` y el repositorio **`epel` (`Extra Packages for Enterprise Linux 10 - x86_64`)** pasa a aparecer activo en `dnf repolist`.

![Instalación de epel-release y verificación del repositorio EPEL activo](img/p2_03_epel_repo.png)

### 2.3.- Búsqueda, información e instalación de paquetes desde EPEL (`dnf`)

Para validar el funcionamiento conjunto de `dnf` y el repositorio `epel`, se busca, inspecciona e instala el monitor interactivo de procesos **`htop`**:

```bash
dnf search htop | head -n 6
dnf info htop | head -n 12
dnf install -y htop
```

- **`dnf info htop`** confirma la versión `3.3.0-5.el10_0` (`x86_64`, `196 k`, licencia `GPL-2.0-or-later`) procedente del repositorio `epel`.
- **`dnf install -y htop`** importa la clave GPG de EPEL 10 (`0xE37ED158` — `Fedora (epel10) <epel@fedoraproject.org>`) y resuelve automáticamente las dependencias necesarias (`hwloc-libs`, `libpciaccess`, `ocl-icd`).

![Búsqueda, información e instalación de htop desde EPEL con dnf](img/p2_04_dnf_instalacion.png)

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

![Consultas de metadatos y ficheros con rpm y desinstalación con dnf remove](img/p2_05_rpm_consultas.png)

---

[⬅️ Volver al índice](README.md) · [Anterior: Práctica 1](03_practica1_repaso_linux.md) · [Siguiente: Bibliografía](05_bibliografia.md)
