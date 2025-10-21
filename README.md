# 🧭 Plan de montaje de discos para Debian + Windows

| Disco      | Dispositivo | Punto de montaje | Sistema de archivos | Tamaño aprox | Propósito / Notas                                                   |
| :--------- | :---------- | :--------------- | :------------------ | :----------- | :------------------------------------------------------------------ |
| **Disk 0** | `/dev/sda1` | `/mnt/storage`   | `ext4`              | 465 GB       | HDD viejo → datos no críticos (proyectos, backups, descargas, etc.) |
| **Disk 1** | `/dev/sdb1` | `/home`          | `ext4`              | 1 TB         | Carpeta personal de usuario (`/home`)                               |
|            | `/dev/sdb2` | `swap`           | `swap`              | 16 GB        | Memoria virtual (opcional)                                          |
| **Disk 2** | `/dev/sdc1` | `/`              | `ext4`              | 111 GB       | Sistema Debian (root, SO principal)                                 |
| **Disk 3** | `/dev/sdd1` | `/boot/efi`      | `vfat`              | 100 MB       | Partición EFI compartida con Windows (**no formatear**)             |
|            | `/dev/sdd2` | *(sin montar)*   | `ntfs`              | 953 GB       | Windows 11 (no modificar)                                           |

>[!IMPORTANT]
>Durante la instalación, elige el modo “Manual Partitioning” y verifica los tamaños para no confundir discos.
Debian los listará como /dev/sda, /dev/sdb, /dev/sdc, /dev/sdd — confirma por tamaño antes de formatear.

🧰 Ejemplo de /etc/fstab correspondiente
# <file system>                         <mount point>     <type>  <options>         <dump> <pass>
UUID=<UUID-SDA1>                        /mnt/storage      ext4    defaults          0      2
UUID=<UUID-SDB1>                        /home             ext4    defaults          0      2
UUID=<UUID-SDB2>                        none              swap    sw                0      0
UUID=<UUID-SDC1>                        /                 ext4    errors=remount-ro  0      1
UUID=<UUID-SDD1>                        /boot/efi         vfat    umask=0077        0      1
# Partición Windows (solo lectura opcional)
# UUID=<UUID-SDD2>                      /mnt/windows      ntfs-3g defaults,ro       0      0


>[!NOTE]
>Usa el comando sudo blkid en Debian después de instalar para obtener los valores reales de UUID.
Sustituye cada <UUID-XXXX> en el fichero /etc/fstab.

⚙️ Configuración durante la instalación

Selecciona cada disco según la tabla y crea las particiones.

No formatees /boot/efi ni ninguna partición NTFS.

Asegúrate de que el instalador detecte /dev/sdd1 como EFI System Partition.

Instala GRUB en la partición EFI, no en MBR (modo UEFI).

>[!WARNING]
>Si accidentalmente formateas /boot/efi o la partición de Windows, perderás el arranque dual.
Asegúrate de que Debian solo monte, no reformatee, la EFI de Windows.

💾 Uso del HDD viejo (Disk 0)

>[!TIP]
>Este disco puede fallar en cualquier momento, así que úsalo solo para datos no esenciales.
Puedes montarlo como /mnt/storage o /mnt/projects para almacenar:

Juegos, descargas, builds grandes, máquinas virtuales

Backups personales o de /home

Cachés de Docker o de compilación

El sistema Debian seguirá arrancando sin problemas si este disco deja de funcionar.

💡 Resumen visual del sistema
/dev/sda1  →  /mnt/storage     (HDD viejo - proyectos y backups)
/dev/sdb1  →  /home            (Usuarios)
/dev/sdb2  →  swap             (Memoria virtual)
/dev/sdc1  →  /                (Sistema Debian)
/dev/sdd1  →  /boot/efi        (EFI compartido con Windows)
/dev/sdd2  →  [Windows 11]


>[!NOTE]
>✅ Con este esquema, Debian y Windows convivirán perfectamente en dual boot UEFI.
Debian podrá reinstalarse o actualizarse sin afectar tus datos, y el HDD puede retirarse sin romper el arranque.
