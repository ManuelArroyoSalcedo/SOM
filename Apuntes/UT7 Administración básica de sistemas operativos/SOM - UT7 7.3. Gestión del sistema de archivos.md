# UT7. Administración básica de sistemas operativos

## 7.3. Gestión del sistema de archivos

Un sistema operativo recién instalado contiene decenas de miles de archivos: programas, bibliotecas, controladores, archivos de configuración, registros, etc. A ellos se añaden los documentos y las aplicaciones de cada usuario. Para que todo funcione, cada archivo debe estar en un lugar determinado.

En la UT4 utilizamos las herramientas gráficas para gestionar discos, particiones y volúmenes, y en la UT6 estudiamos el funcionamiento de los sistemas de archivos. En este capítulo nos centraremos en su contenido: qué directorios crea el sistema operativo, qué se guarda en cada uno y qué herramientas gráficas podemos utilizar para explorarlos.

Conocer esta organización es necesario para administrar un equipo. Nos permite localizar un archivo de configuración o un registro, saber qué carpetas debemos incluir en una copia de seguridad, averiguar qué está ocupando el espacio del disco y evitar la eliminación de archivos necesarios para el sistema.

### 7.3.1. Organización y estructura de los archivos del sistema

Tanto Windows como Ubuntu organizan los archivos en una **estructura jerárquica** con forma de árbol. El punto de partida es el **directorio raíz**, que contiene archivos y otros directorios, los cuales pueden contener, a su vez, más archivos y directorios.

La posición de un archivo dentro de esta estructura se indica mediante su **ruta**. Por ejemplo, `C:\Windows\System32\notepad.exe` es una ruta de Windows y `/etc/passwd` es una ruta de Ubuntu.

> [!NOTE]
> Los términos **directorio** y **carpeta** se utilizan con el mismo significado. Es más habitual hablar de carpetas en el entorno gráfico y de directorios en la línea de comandos.

#### Estructura de directorios en Windows

En Windows, cada volumen tiene su propia estructura de directorios y se identifica normalmente mediante una letra. El sistema operativo suele estar instalado en la unidad `C:`, por lo que su directorio raíz es `C:\`.

De forma simplificada, la estructura de la unidad del sistema es la siguiente:

~~~text
C:\
├── Archivos de programa
├── Archivos de programa (x86)
├── ProgramData
├── Usuarios
│   ├── Acceso público
│   ├── Default
│   └── ana
└── Windows
    ├── Fonts
    ├── System32
    ├── SysWOW64
    ├── Temp
    └── WinSxS
~~~

El contenido de los principales directorios es el siguiente:

| Directorio               | Contenido                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `C:\Windows`             | Archivos del sistema operativo.                                                             |
| `C:\Program Files`       | Aplicaciones instaladas para todos los usuarios.                                            |
| `C:\Program Files (x86)` | Aplicaciones de 32 bits instaladas en un Windows de 64 bits.                                |
| `C:\ProgramData`         | Datos y configuración de las aplicaciones comunes a todos los usuarios. Está oculto.        |
| `C:\Users`               | Perfiles de los usuarios, que estudiamos en el apartado 7.2.7.                              |

Algunos directorios tienen un nombre real en inglés, pero el Explorador de archivos los muestra traducidos. Por ejemplo, `C:\Users` aparece como **Usuarios** y `C:\Program Files`, como **Archivos de programa**. En la línea de comandos debemos utilizar el nombre real.

Dentro de `C:\Windows` se encuentran otros directorios importantes:

| Directorio                       | Contenido                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------ |
| `C:\Windows\System32`            | Programas, bibliotecas y otros componentes esenciales del sistema.                         |
| `C:\Windows\System32\drivers`    | Controladores de dispositivos.                                                             |
| `C:\Windows\System32\config`     | Archivos del Registro de Windows.                                                          |
| `C:\Windows\SysWOW64`            | Componentes que permiten ejecutar aplicaciones de 32 bits en un Windows de 64 bits.        |
| `C:\Windows\WinSxS`              | Almacén de componentes, que se utiliza al instalar actualizaciones y características.      |
| `C:\Windows\Fonts`               | Tipos de letra instalados.                                                                 |
| `C:\Windows\Temp`                | Archivos temporales del sistema.                                                           |

Los nombres `System32` y `SysWOW64` pueden resultar confusos. En un Windows de 64 bits, `System32` contiene los componentes de 64 bits y `SysWOW64`, los de 32 bits. El nombre `System32` se ha mantenido por compatibilidad con las aplicaciones antiguas.

En la raíz de la unidad también hay archivos ocultos que utiliza el propio sistema:

| Archivo        | Función                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------ |
| `pagefile.sys` | Archivo de paginación. Windows lo utiliza como apoyo a la memoria RAM.                           |
| `hiberfil.sys` | Guarda el contenido de la memoria cuando el equipo hiberna. También se utiliza en el inicio rápido. |

Después de actualizar Windows a una nueva versión puede aparecer el directorio `C:\Windows.old`, que contiene la instalación anterior y permite volver a ella durante unos días. Pasado ese plazo, Windows lo elimina automáticamente.

> [!WARNING]
> No debemos borrar, mover ni cambiar de nombre los archivos de `C:\Windows` o `C:\Program Files` para liberar espacio o desinstalar un programa. El sistema o las aplicaciones podrían dejar de funcionar. Para estas tareas existen herramientas específicas.

#### Estructura de directorios en Ubuntu

En Ubuntu no existen letras de unidad. Todo el sistema forma un único árbol cuyo directorio raíz se representa mediante el símbolo `/`. Los demás discos, particiones y memorias USB se incorporan a este mismo árbol en un directorio denominado **punto de montaje**.

La mayoría de las distribuciones de Linux siguen el **estándar de jerarquía del sistema de archivos** (*Filesystem Hierarchy Standard*, **FHS**), que establece el nombre y la finalidad de los principales directorios. Gracias a él, los archivos se encuentran en lugares similares aunque utilicemos distribuciones diferentes.

De forma simplificada, la estructura es la siguiente:

~~~text
/
├── boot
├── dev
├── etc
├── home
│   ├── ana
│   └── manuel
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── srv
├── sys
├── tmp
├── usr
│   ├── bin
│   ├── lib
│   ├── local
│   ├── sbin
│   └── share
└── var
    ├── cache
    ├── log
    └── www
~~~

El contenido de los principales directorios es el siguiente:

| Directorio | Contenido                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------- |
| `/boot`    | Archivos necesarios para el arranque, como el núcleo de Linux y la configuración de GRUB.     |
| `/dev`     | Archivos que representan los dispositivos, como `/dev/sda`.                                   |
| `/etc`     | Archivos de configuración del sistema y de los servicios.                                     |
| `/home`    | Directorios personales de los usuarios.                                                       |
| `/media`   | Puntos de montaje automáticos de dispositivos extraíbles, como las memorias USB.              |
| `/mnt`     | Punto de montaje para montar sistemas de archivos temporalmente de forma manual.              |
| `/opt`     | Aplicaciones adicionales que no siguen la distribución habitual de directorios.               |
| `/root`    | Directorio personal del usuario `root`.                                                       |
| `/srv`     | Datos de los servicios que ofrece el equipo.                                                  |
| `/tmp`     | Archivos temporales. Se pueden borrar al reiniciar el equipo.                                 |
| `/usr`     | Programas, bibliotecas y documentación. Contiene la mayor parte del software instalado.       |
| `/var`     | Datos que cambian durante el funcionamiento del sistema, como registros, cachés y colas.      |

No debemos confundir el **directorio raíz** (`/`) con el directorio `/root`, que es el directorio personal del superusuario.

Dentro de `/usr` y `/var` se encuentran otros directorios que conviene conocer:

| Directorio   | Contenido                                                                       |
| ------------ | ------------------------------------------------------------------------------- |
| `/usr/bin`   | La mayoría de los comandos y programas del sistema.                             |
| `/usr/sbin`  | Programas destinados principalmente a la administración del sistema.            |
| `/usr/lib`   | Bibliotecas que utilizan los programas.                                         |
| `/usr/share` | Archivos comunes, como iconos, documentación y páginas de manual.               |
| `/usr/local` | Programas que el administrador instala por su cuenta, sin el gestor de paquetes. |
| `/var/log`   | Archivos de registro (*logs*) del sistema y de los servicios.                   |
| `/var/cache` | Datos que los programas guardan para no tener que obtenerlos de nuevo.          |

En la raíz también aparecen `/bin`, `/sbin` y `/lib`. En las versiones actuales de Ubuntu no son directorios independientes, sino **enlaces simbólicos** a `/usr/bin`, `/usr/sbin` y `/usr/lib`. Se mantienen por compatibilidad.

Por último, los directorios `/proc`, `/sys` y `/run` son especiales, ya que su contenido no se almacena en el disco:

- **`/proc`:** proporciona información sobre los procesos y el estado del sistema. Por ejemplo, `/proc/cpuinfo` muestra las características del procesador.
- **`/sys`:** proporciona información sobre los dispositivos y los controladores.
- **`/run`:** contiene datos temporales que utilizan los servicios desde que se inicia el equipo.

#### Comparación entre ambas estructuras

Aunque los nombres son diferentes, los dos sistemas operativos tienen que guardar el mismo tipo de información. En la siguiente tabla se muestran las ubicaciones equivalentes. La equivalencia es aproximada, ya que cada sistema se organiza a su manera:

| Contenido                                | Windows                                    | Ubuntu                        |
| ---------------------------------------- | ------------------------------------------ | ----------------------------- |
| Directorio raíz                          | `C:\`, y uno más por cada volumen          | `/`, único para todo el sistema |
| Archivos personales de los usuarios      | `C:\Users`                                 | `/home`                       |
| Programas y componentes del sistema      | `C:\Windows\System32`                      | `/usr/bin`, `/usr/sbin` y `/usr/lib` |
| Aplicaciones instaladas                  | `C:\Program Files`                         | `/usr`, `/opt` y `/snap`      |
| Configuración del sistema                | Registro de Windows                        | `/etc`                        |
| Archivos temporales                      | `C:\Windows\Temp` y `%TEMP%`               | `/tmp`                        |
| Registros del sistema                    | `C:\Windows\System32\winevt\Logs`          | `/var/log`                    |
| Dispositivos extraíbles                  | Una letra de unidad, como `E:`             | Un directorio de `/media`     |

Además de la ubicación de los archivos, existen otras diferencias importantes:

- **Separador de las rutas:** Windows utiliza la barra invertida (`\`) y Ubuntu, la barra normal (`/`).
- **Mayúsculas y minúsculas:** Windows no las distingue normalmente en los nombres. Ubuntu sí, por lo que `Notas.txt` y `notas.txt` son dos archivos diferentes.
- **Archivos ocultos:** en Windows, un archivo está oculto cuando tiene activado un atributo; en Ubuntu, cuando su nombre comienza por un punto.
- **Distribución de las aplicaciones:** en Windows, cada aplicación suele tener su propia carpeta. En Ubuntu, los archivos de una aplicación instalada con `apt` se reparten entre varios directorios según su función.

### 7.3.2. Herramientas gráficas para la gestión del sistema de archivos

La estructura que acabamos de estudiar puede explorarse mediante herramientas gráficas. La principal es el **gestor de archivos**, que muestra el contenido de los directorios y permite trabajar con él. Junto a esta herramienta, los sistemas operativos ofrecen otras que ayudan a saber en qué se emplea el espacio de almacenamiento.

Con un gestor de archivos podemos realizar las siguientes operaciones:

- Recorrer la estructura de directorios y conocer la ruta de un archivo.
- Crear, copiar, mover, cambiar de nombre y eliminar archivos y carpetas.
- Buscar archivos por su nombre y por otras características.
- Consultar las propiedades de un elemento, como su tamaño, su tipo, sus fechas y sus permisos.
- Acceder a unidades extraíbles y a carpetas compartidas en la red.

#### El Explorador de archivos de Windows

El **Explorador de archivos** es el gestor de archivos de Windows. Se puede abrir desde la barra de tareas o mediante la combinación de teclas **Windows + E**.

Su ventana se divide en varias zonas:

- **Panel de navegación:** se encuentra a la izquierda. Proporciona acceso a las carpetas más utilizadas, a **Este equipo**, donde aparecen las unidades, y a **Red**. Al desplegar sus elementos se observa la estructura de directorios en forma de árbol.
- **Barra de direcciones:** muestra la ubicación actual. Si hacemos clic en una zona vacía de la barra, veremos la ruta completa, que podemos copiar o modificar.
- **Barra de comandos:** contiene los botones para las operaciones más habituales, como crear una carpeta, copiar, ordenar o cambiar la vista.
- **Panel de contenido:** muestra los archivos y las carpetas de la ubicación actual.
- **Cuadro de búsqueda:** busca en la carpeta actual y en sus subcarpetas.

La vista **Detalles** es especialmente útil para las tareas de administración, ya que muestra en columnas el tamaño, el tipo y la fecha de modificación de cada archivo, y permite ordenarlos por cualquiera de estos datos.

Para obtener más información sobre un elemento, podemos hacer clic sobre él con el botón derecho y seleccionar **Propiedades**. En la ventana que aparece se muestran, entre otros datos, los siguientes:

| Pestaña       | Información                                                                              |
| ------------- | ---------------------------------------------------------------------------------------- |
| **General**   | Tipo, ubicación, tamaño, fechas y atributos, como **Solo lectura** y **Oculto**.         |
| **Seguridad** | Permisos que tienen sobre el elemento los distintos usuarios y grupos.                   |

En las propiedades de una unidad, como `C:`, se muestran también su sistema de archivos, el espacio utilizado y el espacio disponible.

Cuando intentamos modificar una carpeta protegida, como `C:\Windows`, el Explorador solicita confirmación o deniega la operación. Es una medida de protección relacionada con los privilegios y con el UAC, que vimos en el apartado 7.2.1.

#### El gestor de archivos de Ubuntu

El gestor de archivos de Ubuntu se denomina **Archivos**, aunque también se conoce por su nombre original, **Nautilus**. Se abre desde el icono del Dock o buscando «Archivos» en la vista de aplicaciones.

Al abrirse muestra la **Carpeta personal** del usuario. Desde la barra lateral podemos acceder a los archivos recientes, a las carpetas personales, a la **Papelera** y a los dispositivos conectados.

Para explorar el resto del sistema debemos situarnos en el directorio raíz. En Ubuntu 24.04 se accede a él desde **Otras ubicaciones → Ubuntu** en la barra lateral. También podemos pulsar **Ctrl + L**, que permite escribir una ruta, e introducir `/`.

> [!NOTE]
> En versiones de Ubuntu posteriores a la 24.04, el elemento **Otras ubicaciones** ya no aparece en la barra lateral. En ellas se puede utilizar la combinación **Ctrl + L**.

La aplicación permite mostrar el contenido como iconos o como lista. La vista de lista muestra el tamaño y la fecha de modificación de los elementos, y facilita su ordenación.

En las **Propiedades** de un elemento, a las que se accede con el botón derecho, podemos consultar su tipo, su tamaño, su ubicación y sus fechas. Desde el apartado **Permisos** se puede ver quién es el propietario, a qué grupo pertenece y qué puede hacer cada uno con él.

Un usuario normal puede consultar gran parte de los directorios del sistema, pero solo puede modificar los elementos sobre los que tiene permiso, que normalmente se encuentran en su directorio personal. Los directorios a los que no puede acceder aparecen señalados con un símbolo. Para modificar archivos del sistema se utiliza normalmente la terminal con `sudo`.

#### Visualización de archivos ocultos y protegidos del sistema

Los sistemas operativos no muestran todos los archivos de forma predeterminada. Ocultan los que no suele necesitar el usuario para simplificar la vista y evitar que se modifiquen o eliminen por error. Sin embargo, durante las tareas de administración puede ser necesario verlos.

> [!IMPORTANT]
> Ocultar un archivo no es una medida de seguridad. Cualquier usuario puede mostrar los archivos ocultos. Lo que protege su contenido son los permisos.

##### Archivos ocultos en Windows

En Windows podemos distinguir dos casos:

- **Elementos ocultos:** tienen activado el atributo **Oculto**, como la carpeta `AppData` de los perfiles o `C:\ProgramData`.
- **Archivos protegidos del sistema operativo:** tienen activados los atributos **Oculto** y **Sistema**, como `pagefile.sys`.

En Windows 11, los elementos ocultos se muestran desde el menú del Explorador de archivos:

**Ver → Mostrar → Elementos ocultos**

Los archivos protegidos seguirán sin aparecer. Para mostrarlos, debemos abrir las **Opciones** desde el botón **Ver más** (los tres puntos de la barra de comandos) y, en la pestaña **Ver**, desactivar la casilla **Ocultar archivos protegidos del sistema operativo (recomendado)**. Como indica su nombre, es recomendable volver a activarla cuando terminemos.

En el mismo menú **Ver → Mostrar** se encuentra la opción **Extensiones de nombre de archivo**. Conviene tenerla activada, ya que permite conocer el tipo real de un archivo. Si las extensiones están ocultas, un programa malicioso llamado `factura.pdf.exe` se mostraría como `factura.pdf` y podría parecer un documento.

##### Archivos ocultos en Ubuntu

En Ubuntu, los archivos y directorios cuyo nombre comienza por un punto están ocultos, como `.bashrc` o `.config`. Para mostrarlos u ocultarlos en el gestor de archivos se utiliza la combinación de teclas **Ctrl + H**.

Por tanto, para ocultar un archivo basta con cambiar su nombre y añadir un punto al principio.

Ubuntu no tiene una categoría equivalente a los archivos protegidos del sistema operativo de Windows. Los archivos del sistema, como los de `/etc` o `/usr`, normalmente son visibles, pero están protegidos por sus permisos: solo puede modificarlos el administrador.

#### Análisis de la ocupación del almacenamiento

Cuando un disco se queda sin espacio, el equipo puede volverse inestable, no instalar las actualizaciones o no permitir guardar archivos. Antes de borrar nada, conviene averiguar qué está ocupando el espacio. Con un gestor de archivos habría que consultar las carpetas una a una, por lo que resulta más práctico utilizar las herramientas de análisis que incorporan los sistemas operativos.

##### Almacenamiento en Windows

En Windows 11, la ocupación del disco se consulta en:

**Configuración → Sistema → Almacenamiento**

Esta pantalla clasifica el espacio utilizado por categorías, como aplicaciones instaladas, archivos temporales, documentos o imágenes. Al seleccionar una categoría se muestra información más detallada.

Desde ella se accede también a dos herramientas para liberar espacio:

- **Recomendaciones de limpieza:** propone elementos que podrían eliminarse, como archivos temporales, archivos grandes o aplicaciones que no se utilizan. El usuario decide cuáles quiere borrar.
- **Sensor de almacenamiento:** elimina de forma automática archivos que no son necesarios, como los temporales o los que llevan cierto tiempo en la Papelera de reciclaje.

Antes de confirmar una limpieza debemos revisar los elementos seleccionados, ya que entre ellos pueden encontrarse, por ejemplo, archivos de la carpeta Descargas que queramos conservar.

##### Analizador de uso de disco en Ubuntu

Ubuntu dispone de la aplicación **Analizador de uso de disco**, también conocida como **Baobab**. Si no está instalada en el equipo, se puede instalar mediante el siguiente comando:

~~~bash
sudo apt install baobab
~~~

Al abrirla podemos elegir entre analizar un disco completo o una carpeta concreta. La aplicación recorre su contenido y muestra los directorios ordenados según el espacio que ocupan, junto con un gráfico que facilita la localización de los más grandes. Desde los resultados podemos abrir una carpeta en el gestor de archivos para examinarla.

Esta herramienta permite relacionar la ocupación del disco con la estructura que hemos estudiado. Por ejemplo, si `/home` ocupa mucho espacio, probablemente se deba a los archivos de los usuarios; si es `/var`, puede deberse a los registros o a las cachés.

> [!WARNING]
> Que un directorio ocupe mucho espacio no significa que se pueda borrar. Antes de eliminar un elemento debemos saber qué contiene y para qué se utiliza.

##### Comparación de las herramientas

En la siguiente tabla se resumen las herramientas gráficas que hemos visto en este apartado:

| Tarea                                         | Windows                                       | Ubuntu                         |
| --------------------------------------------- | --------------------------------------------- | ------------------------------ |
| Explorar y gestionar archivos                 | Explorador de archivos                        | Archivos (Nautilus)            |
| Mostrar archivos ocultos                      | **Ver → Mostrar → Elementos ocultos**         | **Ctrl + H**                   |
| Consultar las propiedades de un elemento      | Botón derecho → **Propiedades**               | Botón derecho → **Propiedades** |
| Analizar la ocupación del disco               | **Configuración → Sistema → Almacenamiento**  | Analizador de uso de disco     |
| Gestionar discos y particiones (UT4)          | Administración de discos                      | Discos                         |

### Demostración y actividades prácticas

Las herramientas de este capítulo se utilizarán en clase mediante demostraciones y actividades prácticas en Windows y Ubuntu. Como material de consulta se utilizará la documentación oficial:

- [Explorador de archivos en Windows](https://support.microsoft.com/es-es/windows/experience/fileexplorer/file-explorer-in-windows)
- [Liberar espacio en unidades de disco en Windows](https://support.microsoft.com/es-es/windows/experience/storage-filemanagement/free-up-drive-space-in-windows)
- [Guía del escritorio de Ubuntu 24.04 LTS](https://help.ubuntu.com/24.04/ubuntu-help/index.html.es)
- [Estándar de jerarquía del sistema de archivos, FHS 3.0 (en inglés)](https://specifications.freedesktop.org/fhs/latest)
