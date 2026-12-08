# UT4 Configuración básica de sistemas operativos

## 4.7. Herramientas útiles del sistema operativo

Los sistemas operativos incorporan diferentes herramientas y utilidades que facilitan la realización de tareas habituales y permiten consultar y modificar la configuración del equipo.

### 4.7.1. Herramientas de búsqueda

Los sistemas operativos disponen de herramientas que permiten localizar aplicaciones, archivos, directorios y opciones de configuración.

**Windows:**

- **Búsqueda de Windows:** permite localizar aplicaciones, documentos y opciones de configuración desde la barra de tareas o el menú Inicio.
- **Explorador de archivos:** permite buscar archivos y directorios en una ubicación determinada.

**Ubuntu:**

- **Búsqueda de GNOME:** permite localizar aplicaciones, archivos y opciones de configuración desde la vista de Actividades.
- **Archivos (Nautilus):** permite buscar archivos y directorios dentro de las unidades de almacenamiento.

### 4.7.2. Aplicaciones y utilidades básicas del sistema

Los sistemas operativos suelen incorporar diferentes aplicaciones y utilidades que permiten realizar tareas habituales sin necesidad de instalar software adicional.

**Windows:**

- **Calculadora:** realización de operaciones matemáticas y conversiones de unidades.
- **Bloc de notas:** creación y edición de archivos de texto plano.
- **Paint:** creación y edición básica de imágenes.
- **Recortes:** realización de capturas de pantalla.
- **Reloj:** utilización de alarmas, temporizadores y cronómetros.

**Ubuntu:**

- **Calculadora:** realización de operaciones matemáticas y conversiones de unidades.
- **Editor de textos:** creación y edición de archivos de texto plano.
- **Visor de imágenes:** visualización de archivos de imagen.
- **Captura de pantalla:** realización de capturas y grabaciones de pantalla.
- **Visor de documentos:** visualización de documentos, como archivos PDF.

### 4.7.3. Herramientas de configuración del sistema

Los sistemas operativos disponen de herramientas gráficas que centralizan el acceso a diferentes opciones de configuración del equipo.

**Windows:**

- **Configuración:** aplicación principal de Windows que permite acceder a las opciones de configuración del sistema, dispositivos, red, personalización, aplicaciones, cuentas y actualizaciones.
- **Panel de control:** herramienta tradicional de Windows que proporciona acceso a diferentes opciones de configuración y administración del sistema.

**Ubuntu:**

- **Configuración:** aplicación que centraliza el acceso a diferentes opciones de configuración, como la red, los dispositivos, la pantalla, el sonido, la apariencia y las cuentas de usuario.

Algunas de las opciones disponibles en estas herramientas ya se han estudiado en apartados anteriores, como la configuración del entorno personal. Otras, como la configuración de las actualizaciones del sistema operativo o del acceso a redes, se estudiarán en unidades de trabajo posteriores.

### 4.7.4. Identificación del hardware instalado

Los sistemas operativos proporcionan diferentes herramientas que permiten identificar los componentes físicos instalados en el equipo y consultar información sobre sus características.

Estas herramientas resultan útiles para:

- Conocer las características técnicas del equipo.
- Comprobar si el sistema operativo reconoce correctamente los dispositivos.
- Verificar si el equipo cumple los requisitos de una aplicación o sistema operativo.
- Identificar posibles problemas relacionados con el hardware.

Entre los principales componentes que podemos identificar se encuentran el procesador, la memoria RAM, los dispositivos de almacenamiento, la tarjeta gráfica, los adaptadores de red y otros dispositivos periféricos.

#### Herramientas gráficas en Windows

Windows dispone de diferentes herramientas para consultar información sobre el hardware instalado.

##### Configuración del sistema

Desde **Configuración > Sistema > Acerca de**, podemos consultar información básica sobre el equipo, como el modelo del procesador, la cantidad de memoria RAM instalada y el tipo de sistema.

##### Información del sistema

La aplicación **Información del sistema** permite consultar información detallada sobre el hardware y el software del equipo.

Podemos acceder a esta herramienta mediante el buscador de Windows o ejecutando el comando `msinfo32`.

La información se organiza en diferentes categorías, entre las que se encuentran los recursos de hardware, los componentes y el entorno de software.

##### Administrador de dispositivos

El **Administrador de dispositivos** es una herramienta que permite consultar los dispositivos de hardware detectados por Windows, organizados por categorías.

Permite identificar los dispositivos, consultar sus propiedades, obtener información sobre sus controladores y detectar posibles problemas de funcionamiento.

Podemos acceder a esta herramienta haciendo clic con el botón derecho sobre el botón Inicio y seleccionando Administrador de dispositivos, o ejecutando el comando `devmgmt.msc`.

#### Herramientas gráficas en Ubuntu

##### Configuración del sistema

Desde **Configuración > Sistema > Acerca de**, podemos consultar información básica sobre el equipo, como el procesador, la memoria RAM, la tarjeta gráfica y la capacidad del disco.

##### Discos

Como hemos estudiado anteriormente, la aplicación **Discos (GNOME Disks)** permite identificar los dispositivos de almacenamiento instalados y consultar información sobre sus características, capacidad y estado.

##### Herramientas adicionales

Ubuntu también permite instalar aplicaciones adicionales destinadas a consultar información detallada sobre el hardware del equipo, como HardInfo.

#### Identificación del hardware mediante comandos en Ubuntu

Linux dispone de diferentes comandos que permiten consultar información sobre los componentes físicos del equipo.

| Comando          | Función                                                      |
| ---------------- | ------------------------------------------------------------ |
| `lshw`           | Muestra información detallada sobre el hardware del equipo.  |
| `lscpu`          | Muestra información sobre el procesador y su arquitectura.   |
| `free -h`        | Muestra información sobre la memoria RAM y el espacio de intercambio. |
| `lsblk`          | Muestra los dispositivos de almacenamiento de bloques y sus particiones. |
| `lspci`          | Muestra los dispositivos conectados mediante buses PCI y PCI Express. |
| `lsusb`          | Muestra los dispositivos USB detectados por el sistema.      |
| `sudo dmidecode` | Muestra información del hardware proporcionada por el firmware del equipo mediante SMBIOS. |

Algunos comandos requieren permisos de administrador para obtener información completa sobre el hardware.

Por ejemplo, para obtener un resumen de los componentes físicos del equipo podemos ejecutar:

    sudo lshw -short

Algunas de estas herramientas pueden requerir su instalación previa.

#### Demostración y actividades prácticas

Las principales herramientas gráficas y comandos de identificación del hardware se mostrarán mediante demostraciones en Windows y Ubuntu.

Los alumnos deberán ser capaces de identificar los principales componentes físicos del equipo y consultar sus características utilizando las herramientas disponibles en cada sistema operativo.

---

### Demostración y actividades prácticas

Las principales herramientas y utilidades de Windows y Ubuntu se mostrarán mediante demostraciones en clase. Los alumnos realizarán las actividades propuestas utilizando las herramientas disponibles en ambos sistemas operativos.

Como material de consulta se utilizará la documentación oficial:

- [Ayuda y soporte técnico de Windows](https://support.microsoft.com/es-es/windows).
- [Guía del escritorio de Ubuntu](https://help.ubuntu.com/stable/ubuntu-help/index.html.es).
