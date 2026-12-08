# UT4 Configuración básica de sistemas operativos

## 4.5. Gestión básica del sistema de archivos

Como hemos visto en unidades anteriores, un **sistema de archivos** es el conjunto de estructuras y mecanismos que permiten organizar, almacenar y acceder a los archivos y directorios de un dispositivo de almacenamiento.

En este apartado aprenderemos a utilizar las herramientas gráficas y los comandos de Windows y Ubuntu para gestionar discos, particiones, volúmenes y sistemas de archivos.

La estructura, organización y funcionamiento de los sistemas de archivos se estudiarán con mayor profundidad en la UT6. Sistemas de archivos y procesos.

### 4.5.1. Gestión de discos, particiones y volúmenes

#### Conceptos básicos

Los sistemas operativos proporcionan herramientas que permiten **gestionar los dispositivos de almacenamiento y organizar el espacio disponible**. Mediante estas herramientas podemos consultar la información de los discos, crear o eliminar particiones, formatear volúmenes y realizar otras operaciones relacionadas con el almacenamiento de datos.

Para comprender cómo funcionan estas herramientas, es importante distinguir tres conceptos: **disco, partición y volumen**.

**Disco**

Un **disco** es un dispositivo de almacenamiento que permite guardar información de forma permanente, incluso cuando el ordenador está apagado. Entre los dispositivos más habituales encontramos los discos duros (HDD) y las unidades de estado sólido (SSD).

Un disco puede utilizar todo su espacio como una única unidad de almacenamiento o dividirse en varias particiones.

**Partición**

Una **partición** es una división lógica del espacio de un disco que permite organizarlo en diferentes áreas independientes.

Por ejemplo, podemos dividir un disco de 500 GB en dos particiones: una de 150 GB para instalar el sistema operativo y otra de 350 GB para almacenar documentos.

Cada partición puede utilizar un sistema de archivos diferente, como NTFS, FAT32 o ext4, según las necesidades del usuario y del sistema operativo.

**Volumen**

Un **volumen** es una unidad lógica de almacenamiento que el sistema operativo reconoce y puede gestionar. Habitualmente, un volumen corresponde a una partición formateada con un sistema de archivos, aunque también puede estar formado por el espacio de varias particiones o discos.

Por ejemplo, en Windows, los volúmenes suelen identificarse mediante letras de unidad, como `C:` o `D:`. En Ubuntu, los sistemas de archivos de los volúmenes se hacen accesibles mediante directorios denominados **puntos de montaje**.

Por tanto, aunque los términos *partición* y *volumen* suelen utilizarse de forma similar, no significan exactamente lo mismo: **la partición divide el espacio de un disco, mientras que el volumen representa una unidad lógica de almacenamiento gestionada por el sistema operativo**.

#### Herramientas gráficas de gestión de discos

##### Administración de discos (Windows)

![disk-management](./img/disk-management.png)

La aplicación <u>Administración de discos</u> es una herramienta de Windows que permite consultar y gestionar los discos, particiones y volúmenes del ordenador mediante una interfaz gráfica.

Para acceder a ella, podemos hacer clic con el botón derecho sobre el botón **Inicio** y seleccionar **Administración de discos**. También podemos ejecutar `diskmgmt.msc`.

La herramienta muestra los dispositivos de almacenamiento disponibles, su capacidad, las particiones existentes y los sistemas de archivos utilizados. Esta información se presenta mediante una lista de volúmenes y una representación gráfica de los discos.

Entre las principales operaciones que permite realizar se encuentran:

- **Consultar los discos y volúmenes:** visualizar su capacidad, distribución, sistema de archivos y estado.
- **Crear y eliminar volúmenes:** utilizar el espacio disponible de un disco o liberar el espacio ocupado por un volumen.
- **Formatear volúmenes:** preparar un volumen para almacenar información utilizando un sistema de archivos.
- **Asignar o cambiar letras de unidad:** identificar los volúmenes mediante letras como `C:` o `D:`.
- **Ampliar o reducir volúmenes:** modificar su tamaño cuando las condiciones del disco y del sistema de archivos lo permitan.
- **Inicializar discos nuevos:** preparar un disco para su posterior particionado.

Las operaciones se mostrarán mediante demostraciones en clase. Para consultar los procedimientos concretos se utilizará la documentación oficial de Microsoft.

##### Discos (Ubuntu)

![Discos de Ubuntu](./img/Discos-Ubuntu.png)

La aplicación <u>Discos (GNOME Disks)</u> es una herramienta gráfica de Ubuntu que permite consultar y gestionar los dispositivos de almacenamiento, sus particiones y volúmenes.

Para acceder a ella, podemos abrir la vista de aplicaciones de Ubuntu, buscar **Discos** y ejecutar la aplicación.

La herramienta muestra los dispositivos de almacenamiento disponibles y permite consultar información como su capacidad, el tipo de tabla de particiones, los sistemas de archivos y el estado de los dispositivos. También presenta una representación gráfica de las particiones de cada disco.

Entre las principales operaciones que permite realizar se encuentran:

- **Consultar discos y particiones:** visualizar los dispositivos disponibles, su capacidad y la distribución de sus particiones.
- **Crear y eliminar particiones:** organizar el espacio disponible de los discos.
- **Formatear particiones:** preparar una partición para almacenar información mediante un sistema de archivos.
- **Montar y desmontar sistemas de archivos:** permitir o interrumpir el acceso a su contenido.
- **Modificar opciones de montaje:** configurar cómo y dónde se montan los sistemas de archivos.
- **Consultar el estado de los discos:** obtener información sobre el dispositivo y, cuando sea compatible, consultar sus datos SMART.

Las principales operaciones se mostrarán mediante demostraciones en clase. Para consultar los procedimientos concretos, se recomienda utilizar la **documentación oficial de Ubuntu**.

### 4.5.2. Gestión de sistemas de archivos específicos

Existen diferentes sistemas de archivos, como NTFS, FAT32, exFAT o ext4, cada uno con características, ventajas y limitaciones propias. Por ello, al formatear una partición o volumen, es importante seleccionar el sistema de archivos más adecuado según el sistema operativo, la compatibilidad con otros dispositivos y las necesidades de almacenamiento.

En este apartado estudiaremos los principales sistemas de archivos utilizados en Windows y Linux y aprenderemos a seleccionar y gestionar el más adecuado para cada situación.

#### Principales sistemas de archivos utilizados en Windows y Linux

Para conocer los principales sistemas de archivos utilizados en Windows y Linux, primero analizaremos los factores que debemos tener en cuenta a la hora de elegir uno y, después, estudiaremos sus características, limitaciones y usos recomendados.

##### Criterios para elegir un sistema de archivos

Los principales factores que debemos tener en cuenta son:


- **Compatibilidad con sistemas operativos:** debemos comprobar qué sistemas operativos pueden utilizar el sistema de archivos. Linux admite los sistemas de archivos habituales de Windows (FAT32, exFAT y NTFS), mientras que Windows no admite de forma nativa los sistemas de archivos habituales de Linux, como ext4.
- **Compatibilidad con dispositivos:** algunos dispositivos, como impresoras, televisores o reproductores multimedia, solo reconocen determinados sistemas de archivos. FAT32 destaca por su amplia compatibilidad, especialmente con dispositivos antiguos.
- **Tamaño máximo de archivo:** cada sistema de archivos establece un límite para el tamaño de los archivos que puede almacenar.
- **Capacidad del volumen:** cada sistema de archivos tiene límites de capacidad, que también pueden depender del sistema operativo y de su configuración.
- **Seguridad y permisos:** algunos sistemas permiten controlar el acceso a los archivos mediante permisos y otras funciones de protección.
- **Fiabilidad y recuperación:** determinados sistemas incorporan mecanismos que facilitan la recuperación ante fallos, como el *journaling*.
- **Uso previsto:** debemos considerar si el almacenamiento se utilizará para instalar un sistema operativo, guardar datos, intercambiar archivos entre equipos o atender otras necesidades.

##### Sistemas de archivos utilizados en Windows

Los principales sistemas de archivos utilizados en Windows son **FAT32, exFAT y NTFS**.

| Sistema de archivos | Características principales                                  | Limitaciones                                                 | Uso recomendado                                              |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **FAT32**           | Sistema sencillo y compatible con numerosos sistemas operativos y dispositivos. | No permite almacenar archivos de 4 GiB o más. No incorpora journaling ni permisos avanzados. | Memorias USB y dispositivos que requieren una amplia compatibilidad, especialmente antiguos. |
| **exFAT**           | Diseñado principalmente para almacenamiento extraíble. Permite almacenar archivos grandes y ofrece compatibilidad con Windows, Linux y macOS. | No incorpora journaling ni los mecanismos de permisos de NTFS. | Memorias USB y discos externos utilizados para intercambiar archivos grandes entre distintos sistemas operativos. |
| **NTFS**            | Sistema de archivos habitual de Windows. Admite archivos y volúmenes grandes, permisos de acceso, journaling y otras funciones avanzadas. | Su compatibilidad con determinados dispositivos externos es más limitada que la de FAT32 o exFAT. | Particiones del sistema Windows y unidades de almacenamiento utilizadas principalmente en Windows. |

##### Sistemas de archivos utilizados en Linux

Linux admite distintos sistemas de archivos. Entre los más representativos se encuentran **ext4, XFS y Btrfs**, aunque también existen otros más antiguos, como ext2 y ext3.

| Sistema de archivos | Características principales                                  | Limitaciones                                                 | Uso recomendado                                              |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **ext2**            | Sistema tradicional de Linux que no incorpora journaling.    | Menor capacidad de recuperación ante determinados fallos que sus sucesores. | Sistemas antiguos o situaciones específicas en las que no se necesita journaling. |
| **ext3**            | Evolución de ext2 que incorpora journaling.                  | Menores prestaciones y funcionalidades que ext4.             | Sistemas Linux antiguos que todavía lo utilizan.             |
| **ext4**            | Sistema habitual de Ubuntu. Estable, eficiente y con journaling. Admite archivos y volúmenes grandes. | No incorpora de forma nativa algunas funcionalidades avanzadas, como las instantáneas y la compresión transparente. | Instalaciones habituales de Linux y particiones de datos de uso general. |
| **XFS**             | Sistema de alto rendimiento, especialmente adecuado para archivos grandes y grandes volúmenes de datos. Incorpora journaling. | Su administración presenta algunas particularidades; por ejemplo, no permite reducir el tamaño del sistema de archivos. | Servidores y sistemas que trabajan con grandes cantidades de datos. |
| **Btrfs**           | Sistema moderno que incorpora instantáneas, compresión y mecanismos de comprobación de integridad. | Su configuración y administración pueden resultar más complejas. | Sistemas que necesitan instantáneas y funciones avanzadas de gestión del almacenamiento. |



##### Comparación de los principales sistemas de archivos

La siguiente tabla permite comparar los sistemas de archivos según su compatibilidad y sus límites de almacenamiento.

| Sistema de archivos | Windows   | Linux | Tamaño máximo de archivo         | Tamaño máximo de volumen       |
| ------------------- | --------- | ----- | -------------------------------- | ------------------------------ |
| **FAT32**           | Sí        | Sí    | 4 GiB menos 1 byte               | 2 TiB (habitual)               |
| **exFAT**           | Sí        | Sí    | Aproximadamente 16 EiB           | Hasta 128 PiB (teórico)        |
| **NTFS**            | Sí        | Sí    | Hasta 8 PB en Windows modernos   | Hasta 8 PB en Windows modernos |
| **ext2**            | No nativo | Sí    | 2 TiB                            | 16 TiB                         |
| **ext3**            | No nativo | Sí    | 2 TiB                            | 16 TiB                         |
| **ext4**            | No nativo | Sí    | 16 TiB                           | 1 EiB                          |
| **XFS**             | No nativo | Sí    | 8 EiB                            | Hasta 16 EiB (teórico)         |
| **Btrfs**           | No nativo | Sí    | 8 EiB (límite práctico en Linux) | Hasta 16 EiB (teórico)         |

**Notas:**

- Los valores son orientativos y pueden depender del sistema operativo, el tamaño de bloque y la configuración del sistema de archivos.
- En NTFS, el límite de 8 PB requiere versiones modernas de Windows y una configuración específica; con bloques habituales de 4 KiB, el límite es de 16 TB.
- Aunque Windows no admite de forma nativa ext2, ext3, ext4, XFS o Btrfs para el uso habitual, existen herramientas y mecanismos adicionales que permiten acceder a algunos de ellos.
- La compatibilidad con dispositivos como impresoras, televisores o reproductores multimedia depende de cada fabricante y modelo. FAT32 suele ofrecer la mayor compatibilidad con dispositivos antiguos.
- **GiB, TiB, PiB y EiB** son unidades de capacidad basadas en múltiplos de 1024.

#### Operaciones básicas de gestión de sistemas de archivos

Una vez elegido el sistema de archivos más adecuado, podemos utilizar las herramientas gráficas de Windows y Ubuntu, estudiadas en el apartado 4.5.1, para realizar las operaciones necesarias sobre las particiones y volúmenes.

Entre las principales operaciones se encuentran:

- **Formatear:** crear un sistema de archivos en una partición o volumen, seleccionando el tipo adecuado (NTFS, FAT32, exFAT, ext4, etc.).
- **Montar y desmontar:** permitir o interrumpir el acceso a un sistema de archivos. En Windows se utilizan habitualmente letras de unidad, mientras que en Linux se emplean puntos de montaje.
- **Consultar información:** identificar el sistema de archivos utilizado y comprobar la capacidad, el espacio ocupado y el espacio disponible.
- **Comprobar y reparar:** detectar y, cuando sea posible, corregir errores del sistema de archivos mediante las herramientas correspondientes.

> [!IMPORTANT]
>
> **Importante:** el formateo de una partición o volumen puede provocar la pérdida de los datos almacenados. Antes de realizar esta operación, debemos comprobar que hemos seleccionado la unidad correcta y que no contiene información que necesitemos conservar.

Estas operaciones se realizarán mediante demostraciones y actividades prácticas en clase.

#### Gestión de sistemas de archivos mediante comandos

Además de utilizar las herramientas gráficas estudiadas anteriormente, los sistemas operativos proporcionan comandos que permiten consultar y gestionar los sistemas de archivos de los dispositivos de almacenamiento.

##### Comandos en Windows

| Comando                       | Función                                                      |
| ----------------------------- | ------------------------------------------------------------ |
| `fsutil fsinfo drives`        | Muestra las unidades disponibles.                            |
| `fsutil fsinfo volumeinfo E:` | Muestra información sobre el volumen E: y su sistema de archivos. |
| `format E: /FS:NTFS`          | Formatea la unidad E: utilizando NTFS.                       |
| `format E: /FS:FAT32`         | Formatea la unidad E: utilizando FAT32, si su capacidad es compatible. |
| `format E: /FS:exFAT`         | Formatea la unidad E: utilizando exFAT.                      |
| `chkdsk E:`                   | Comprueba el estado del sistema de archivos de la unidad E:. |
| `chkdsk E: /f`                | Comprueba el sistema de archivos y corrige los errores detectados cuando es posible. |
| `mountvol`                    | Muestra los volúmenes y sus puntos de montaje.               |

La opción `/Q` del comando `format` permite realizar un formateo rápido.

Por ejemplo:

```cmd
format E: /FS:NTFS /Q
```

En Windows también existen herramientas de línea de comandos, como `diskpart`, que permiten gestionar discos, particiones, volúmenes y letras de unidad.

##### Comandos en Ubuntu

| Comando      | Función                                                      |
| ------------ | ------------------------------------------------------------ |
| `lsblk`      | Muestra los dispositivos de almacenamiento y sus particiones. |
| `lsblk -f`   | Muestra información sobre los dispositivos y sus sistemas de archivos. |
| `df -h`      | Muestra el espacio ocupado y disponible en los sistemas de archivos montados. |
| `df -hT`     | Muestra el espacio ocupado y disponible, incluyendo el tipo de sistema de archivos. |
| `sudo blkid` | Muestra los identificadores UUID y los tipos de sistemas de archivos. |
| `mkfs`       | Permite crear un sistema de archivos.                        |
| `mount`      | Permite montar sistemas de archivos.                         |
| `umount`     | Permite desmontar sistemas de archivos.                      |
| `findmnt`    | Muestra los sistemas de archivos montados y sus puntos de montaje. |
| `fsck`       | Permite comprobar y, cuando sea posible, reparar sistemas de archivos compatibles. |

###### Formateo de particiones

El comando `mkfs` permite crear un sistema de archivos en un dispositivo o partición.

**Sintaxis:**

```bash
sudo mkfs -t tipo_sistema_archivos dispositivo
```

Por ejemplo, para formatear una partición utilizando ext4:

```bash
sudo mkfs -t ext4 /dev/sdb1
```

También existen comandos específicos para crear los distintos tipos de sistemas de archivos:

| Comando                         | Sistema de archivos |
| ------------------------------- | ------------------- |
| `sudo mkfs.ext4 /dev/sdb1`      | ext4                |
| `sudo mkfs.ext3 /dev/sdb1`      | ext3                |
| `sudo mkfs.ext2 /dev/sdb1`      | ext2                |
| `sudo mkfs.fat -F 32 /dev/sdb1` | FAT32               |
| `sudo mkfs.exfat /dev/sdb1`     | exFAT               |
| `sudo mkfs.ntfs /dev/sdb1`      | NTFS                |
| `sudo mkfs.xfs /dev/sdb1`       | XFS                 |
| `sudo mkfs.btrfs /dev/sdb1`     | Btrfs               |

Algunos de estos comandos pueden requerir la instalación previa de los paquetes correspondientes.

> **Importante:** antes de formatear una partición, debemos comprobar que hemos seleccionado el dispositivo correcto y que su sistema de archivos no está montado. El formateo puede provocar la pérdida de los datos almacenados.

###### Montaje de sistemas de archivos

El comando `mount` permite montar un sistema de archivos en un directorio, denominado **punto de montaje**, para acceder a su contenido.

**Sintaxis:**

```bash
sudo mount dispositivo punto_de_montaje
```

Por ejemplo, supongamos que queremos montar la partición `/dev/sdb1` en el directorio `/mnt/datos`.

En primer lugar, creamos el directorio si todavía no existe:

```bash
sudo mkdir -p /mnt/datos
```

A continuación, montamos el sistema de archivos:

```bash
sudo mount /dev/sdb1 /mnt/datos
```

A partir de ese momento, podemos acceder al contenido de la partición a través del directorio `/mnt/datos`, siempre que dispongamos de los permisos necesarios.

Podemos comprobar que el sistema de archivos está montado mediante:

```bash
lsblk -f
```

O mediante:

```bash
findmnt
```

El montaje realizado mediante este procedimiento es temporal. Para configurar el montaje automático durante el arranque del sistema se utiliza el archivo `/etc/fstab`.

###### Desmontaje de sistemas de archivos

El comando `umount` permite desmontar un sistema de archivos, interrumpiendo el acceso a su contenido sin eliminar los datos almacenados.

Podemos indicar el dispositivo:

```bash
sudo umount /dev/sdb1
```

O su punto de montaje:

```bash
sudo umount /mnt/datos
```

Antes de desmontar un sistema de archivos, debemos cerrar los archivos y aplicaciones que estén utilizando su contenido.

###### Comprobación y reparación de sistemas de archivos

El comando `fsck` permite comprobar y, cuando sea posible, reparar determinados sistemas de archivos.

Por ejemplo, para comprobar un sistema de archivos ext4:

```bash
sudo fsck /dev/sdb1
```

Como norma general, debemos desmontar el sistema de archivos antes de realizar su comprobación o reparación.

No todos los sistemas de archivos utilizan las mismas herramientas de comprobación y reparación.

Las operaciones de formateo, montaje, desmontaje y comprobación de sistemas de archivos se realizarán mediante demostraciones y actividades prácticas, utilizando preferentemente discos adicionales en máquinas virtuales.

### 4.5.3. Documentos y carpetas

Los sistemas operativos permiten almacenar y organizar la información mediante archivos y directorios. Las interfaces gráficas facilitan la identificación, localización y organización de estos elementos.

#### Archivos y documentos

Un **archivo** es un conjunto de información almacenada en un dispositivo de almacenamiento e identificado mediante un nombre.

Un **documento** es un archivo que contiene información destinada a ser consultada, utilizada o modificada por el usuario.

Por tanto, todos los documentos digitales son archivos, pero no todos los archivos son documentos. Por ejemplo, los archivos ejecutables y las bibliotecas del sistema son archivos, pero normalmente no se consideran documentos.

#### Tipos de documentos

Dependiendo de la información que contienen y de su finalidad, podemos distinguir diferentes tipos de documentos:

| Tipo de documento               | Descripción                                                  | Extensiones habituales  |
| ------------------------------- | ------------------------------------------------------------ | ----------------------- |
| Documentos de texto plano       | Contienen texto sin formato.                                 | `.txt`                  |
| Documentos de texto con formato | Permiten incorporar estilos, imágenes, tablas y otros elementos. | `.docx`, `.odt`         |
| Hojas de cálculo                | Permiten organizar datos y realizar cálculos.                | `.xlsx`, `.ods`, `.csv` |
| Presentaciones                  | Contienen información organizada en diapositivas.            | `.pptx`, `.odp`         |
| Documentos PDF                  | Permiten distribuir documentos conservando su presentación.  | `.pdf`                  |
| Imágenes                        | Contienen información gráfica.                               | `.jpg`, `.png`, `.gif`  |
| Archivos de audio               | Contienen información sonora.                                | `.mp3`, `.wav`, `.ogg`  |
| Archivos de vídeo               | Contienen información audiovisual.                           | `.mp4`, `.avi`, `.mkv`  |

#### Formatos y extensiones de archivos

El **formato de un archivo** determina cómo se organiza y codifica la información que contiene.

La **extensión de un archivo** es la parte final de su nombre, normalmente separada mediante un punto, que permite identificar habitualmente su formato.

Por ejemplo, en el archivo `informe.pdf`:

- `informe` es el nombre base del archivo.
- `.pdf` es su extensión.

Los sistemas operativos pueden utilizar las extensiones y otros mecanismos para identificar el tipo de archivo y determinar con qué aplicación debe abrirse.

Cambiar la extensión de un archivo no implica convertir su contenido a otro formato.

#### Carpetas o directorios

Una **carpeta o directorio** es una estructura lógica del sistema de archivos que permite organizar archivos y otros directorios.

Las carpetas pueden contener otras carpetas, denominadas **subcarpetas o subdirectorios**, formando una estructura jerárquica que facilita la organización y localización de la información.

Tanto Windows como Ubuntu proporcionan carpetas destinadas a organizar los archivos personales del usuario, como:

- Documentos.
- Descargas.
- Imágenes.
- Música.
- Vídeos.
- Escritorio.

#### Herramientas gráficas de gestión de archivos y carpetas

Los sistemas operativos disponen de aplicaciones que permiten visualizar y gestionar los archivos y carpetas mediante una interfaz gráfica. Estas aplicaciones reciben el nombre de **gestores de archivos**.

- **Windows:** Explorador de archivos.
- **Ubuntu:** Archivos (Nautilus).

Estas herramientas permiten identificar los tipos de archivos, consultar sus propiedades, navegar por las carpetas y organizar la información almacenada en el equipo.

La estructura de los sistemas de archivos y las operaciones de gestión de archivos y directorios se estudiarán con mayor profundidad en unidades de trabajo posteriores.
