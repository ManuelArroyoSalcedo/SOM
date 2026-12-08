# UT4 Configuración básica de sistemas operativos

## 4.6. Instalación y desinstalación de utilidades del sistema

Los sistemas operativos permiten instalar nuevas aplicaciones y utilidades para ampliar sus funcionalidades, así como desinstalar aquellas que ya no necesitamos.

La **instalación de software** es el proceso mediante el cual se incorporan al sistema operativo los archivos y componentes necesarios para que una aplicación pueda funcionar correctamente.

La **desinstalación de software** consiste en eliminar una aplicación del sistema operativo, aunque pueden conservarse determinados archivos de configuración o datos del usuario.

Tanto Windows como Ubuntu ofrecen diferentes procedimientos para instalar y desinstalar aplicaciones, utilizando herramientas gráficas (GUI) o comandos desde una terminal (CLI).

En este apartado estudiaremos los conceptos básicos relacionados con la gestión del software y los principales procedimientos de instalación y desinstalación de aplicaciones en ambos sistemas operativos.

### 4.6.1. Conceptos básicos sobre la gestión de software

Los sistemas operativos proporcionan diferentes herramientas para gestionar el software instalado en el equipo. Para comprender su funcionamiento, es importante conocer algunos conceptos relacionados con la instalación y desinstalación de aplicaciones.

#### Instalación y desinstalación de aplicaciones

Como hemos visto anteriormente, instalar una aplicación consiste en incorporar al sistema los archivos y componentes necesarios para su funcionamiento, mientras que desinstalarla supone eliminar el software que ya no necesitamos.

Durante la instalación pueden realizarse diferentes operaciones, como copiar archivos, crear accesos directos, registrar componentes o configurar determinados parámetros del sistema.

La desinstalación permite retirar una aplicación y sus componentes, aunque en algunos casos pueden conservarse archivos de configuración o datos personales del usuario.

#### Paquetes de software y dependencias

Un **paquete de software** es una unidad de distribución que contiene los archivos y la información necesaria para instalar, actualizar o eliminar un programa o componente del sistema.

Los paquetes pueden contener aplicaciones, bibliotecas, controladores u otros componentes. Además, incluyen información denominada **metadatos**, como el nombre del paquete, su versión y las dependencias necesarias.

Una **dependencia** es otro paquete o componente de software que una aplicación necesita para funcionar correctamente.

Por ejemplo, una aplicación puede necesitar determinadas bibliotecas que no están instaladas en el equipo. En ese caso, será necesario instalar también esas dependencias.

Los gestores de paquetes modernos permiten detectar y resolver automáticamente muchas de estas dependencias.

#### Repositorios y gestores de paquetes

Un **repositorio de software** es un almacén organizado de paquetes que permite distribuir aplicaciones y otros componentes del sistema. Generalmente, los repositorios son accesibles a través de Internet o de una red local.

Un **gestor de paquetes** es una herramienta que permite instalar, actualizar y desinstalar paquetes de software, así como consultar información sobre ellos.

Los gestores de paquetes pueden ofrecer funciones como:

- **Buscar paquetes:** localizar aplicaciones disponibles para su instalación.
- **Instalar paquetes:** incorporar aplicaciones y componentes al sistema.
- **Resolver dependencias:** identificar e instalar otros paquetes necesarios para el funcionamiento del software.
- **Actualizar paquetes:** instalar versiones más recientes del software.
- **Desinstalar paquetes:** eliminar aplicaciones y componentes que ya no se necesitan.

Tanto Windows como Ubuntu disponen de herramientas para gestionar la instalación y desinstalación de software, mediante interfaces gráficas o comandos.

En los siguientes apartados estudiaremos los procedimientos disponibles en ambos sistemas operativos.

### 4.6.2. Instalación y desinstalación de software en Windows

Windows proporciona diferentes herramientas y procedimientos para instalar, actualizar y desinstalar aplicaciones. El procedimiento que debemos utilizar depende del formato y del medio de distribución del software.

#### Instalación de software

Los principales procedimientos para instalar aplicaciones en Windows son:

- **Archivos de instalación (`.exe` y `.msi`):** contienen los programas o paquetes de instalación que permiten incorporar una aplicación al sistema. Habitualmente, se descargan desde la página web del desarrollador y se ejecutan para iniciar el proceso de instalación.
- **Microsoft Store:** tienda de aplicaciones de Microsoft que permite buscar, descargar, instalar y actualizar aplicaciones mediante una interfaz gráfica.
- **Gestores de paquetes:** Windows dispone de herramientas como Windows Package Manager (`winget`), que permiten buscar, instalar, actualizar y desinstalar aplicaciones mediante comandos.

Durante la instalación de determinadas aplicaciones pueden solicitarse permisos de administrador, especialmente cuando es necesario modificar elementos de la configuración general del sistema.

Es recomendable descargar el software desde fuentes oficiales o de confianza para evitar la instalación de aplicaciones maliciosas.

#### Desinstalación de software

Windows dispone de diferentes herramientas gráficas para desinstalar las aplicaciones instaladas en el equipo:

- **Configuración:** permite consultar y desinstalar aplicaciones desde el apartado **Aplicaciones > Aplicaciones instaladas**.
- **Panel de control:** permite desinstalar programas de escritorio tradicionales mediante la herramienta **Programas y características**.
- **Menú Inicio:** permite desinstalar determinadas aplicaciones directamente desde su menú contextual.

La desinstalación de una aplicación no implica necesariamente la eliminación de todos sus archivos de configuración o de los datos personales del usuario.

#### Demostración y actividades prácticas

Los principales procedimientos de instalación y desinstalación de aplicaciones se mostrarán mediante demostraciones en clase. Los alumnos realizarán las actividades propuestas utilizando las herramientas gráficas de Windows.

Como material de consulta se utilizará la documentación oficial de Microsoft:

- [Cómo instalar programas de fuentes en línea en Windows](https://support.microsoft.com/es-es/windows/apps/how-to-install-programs-from-online-sources-on-windows).
- [Obtener aplicaciones desde Microsoft Store](https://support.microsoft.com/es-es/accounts-billing/get-trusted-apps-and-games-from-microsoft-store).
- [Desinstalar o quitar aplicaciones y programas en Windows](https://support.microsoft.com/es-es/windows/apps/uninstall-or-remove-apps-and-programs-in-windows).

### 4.6.3. Instalación y desinstalación de software en Ubuntu

Ubuntu proporciona diferentes herramientas y procedimientos para instalar, actualizar y desinstalar aplicaciones. A diferencia de la instalación tradicional mediante archivos ejecutables en Windows, en Ubuntu es habitual obtener el software desde repositorios mediante gestores de paquetes.

#### Instalación de software

Los principales procedimientos para instalar aplicaciones en Ubuntu son:

- **Centro de aplicaciones (App Center):** herramienta gráfica incluida en Ubuntu 24.04 que permite buscar, consultar e instalar aplicaciones. Permite acceder a paquetes tradicionales de Ubuntu y a paquetes Snap.
- **Archivos de paquetes (`.deb`):** contienen los archivos y la información necesaria para instalar software en distribuciones basadas en Debian, como Ubuntu. Pueden descargarse desde la página web del desarrollador e instalarse mediante herramientas compatibles.
- **Gestores de paquetes:** Ubuntu dispone de herramientas como `apt`, para gestionar paquetes tradicionales, y `snap`, para gestionar paquetes Snap, mediante comandos. También existen herramientas gráficas adicionales, como Synaptic, para gestionar paquetes tradicionales.

Los dos formatos de paquetes más habituales en Ubuntu son:

- **DEB:** formato tradicional de paquetes de Debian y Ubuntu. Las dependencias se gestionan habitualmente mediante APT.
- **Snap:** formato de distribución de software que suele incorporar muchas de las dependencias necesarias y permite actualizar automáticamente las aplicaciones. Los paquetes Snap se distribuyen habitualmente a través de Snap Store.

Durante la instalación de determinadas aplicaciones pueden solicitarse permisos de administrador.

Es recomendable utilizar los repositorios oficiales y otras fuentes de confianza para evitar la instalación de software malicioso.

#### Desinstalación de software

Ubuntu dispone de diferentes herramientas gráficas para desinstalar aplicaciones:

- **Centro de aplicaciones (App Center):** permite localizar las aplicaciones instaladas que gestiona esta herramienta y desinstalarlas.
- **Synaptic:** gestor gráfico de paquetes que permite consultar y desinstalar paquetes tradicionales y gestionar sus dependencias. Es una herramienta adicional que puede instalarse en Ubuntu.

También es posible desinstalar paquetes mediante los gestores de paquetes de línea de comandos, como `apt` y `snap`.

La desinstalación de una aplicación no implica necesariamente la eliminación de todos sus archivos de configuración o de los datos personales del usuario.

#### Demostración y actividades prácticas

Los principales procedimientos de instalación y desinstalación de aplicaciones se mostrarán mediante demostraciones en clase. Los alumnos realizarán las actividades propuestas utilizando las herramientas gráficas de Ubuntu.

Como material de consulta se utilizará la documentación oficial de Ubuntu:

- [Instalar y desinstalar programas](https://help.ubuntu.com/stable/ubuntu-help/addremove.html.es).
- [Instalar aplicaciones adicionales](https://help.ubuntu.com/stable/ubuntu-help/addremove-install.html.es).
- [Desinstalar una aplicación](https://help.ubuntu.com/stable/ubuntu-help/addremove-remove.html.es).
- [Gestión de software mediante Synaptic](https://help.ubuntu.com/stable/ubuntu-help/addremove-install-synaptic.html.es).

### 4.6.4. Gestión de paquetes mediante comandos en Ubuntu

Como hemos visto anteriormente, los gestores de paquetes permiten instalar, actualizar y desinstalar software, así como consultar información sobre los paquetes y resolver sus dependencias.

En este apartado estudiaremos los principales gestores de paquetes disponibles en Ubuntu y aprenderemos a instalar y desinstalar software mediante la línea de comandos.

#### Gestores de paquetes en Ubuntu: dpkg, apt y apt-get

Ubuntu, al ser una distribución basada en Debian, utiliza paquetes de software en formato `.deb`. Para gestionar estos paquetes dispone de diferentes herramientas, entre las que destacan `dpkg`, `apt` y `apt-get`.

**dpkg:** es un gestor de paquetes de bajo nivel que permite instalar, actualizar, desinstalar y consultar paquetes de software. Trabaja directamente con los paquetes locales, no descarga paquetes desde repositorios ni resuelve automáticamente las dependencias.

**APT (Advanced Package Tool):** es un conjunto de herramientas y bibliotecas que amplían las funcionalidades de `dpkg`, permitiendo acceder a los repositorios, descargar paquetes y resolver automáticamente sus dependencias. APT utiliza internamente `dpkg` para realizar la instalación y desinstalación efectiva de los paquetes.

Las dos principales herramientas de línea de comandos basadas en APT son:

- **apt:** herramienta más moderna, orientada al uso interactivo desde la terminal. Proporciona una presentación de la información más clara y sencilla.
- **apt-get:** herramienta que ofrece funcionalidades similares a `apt`, pero mantiene una interfaz más tradicional y se utiliza habitualmente en scripts de automatización.

La siguiente tabla resume las principales diferencias entre las tres herramientas:

| Herramienta | Acceso a repositorios | Resolución automática de dependencias |
| ----------- | --------------------- | ------------------------------------- |
| `dpkg`      | No                    | No                                    |
| `apt`       | Sí                    | Sí                                    |
| `apt-get`   | Sí                    | Sí                                    |

En esta unidad utilizaremos principalmente `apt` para gestionar los paquetes de software y `dpkg` para trabajar directamente con paquetes en formato `.deb`.

#### Gestión de paquetes mediante apt

El comando `apt` permite buscar, consultar, instalar, actualizar y desinstalar paquetes de software desde la línea de comandos. Además, permite descargar paquetes desde los repositorios configurados en el sistema y resolver automáticamente sus dependencias.

Las operaciones que modifican el software del sistema requieren normalmente permisos de administrador, por lo que se utiliza el comando `sudo`.

##### Actualización de la lista de paquetes (`apt update`)

Actualiza la información sobre los paquetes disponibles en los repositorios configurados en el sistema.

Es recomendable ejecutar este comando antes de instalar nuevos paquetes.

**Sintaxis:**

```bash
sudo apt update
```

> **Importante:** este comando no instala ni actualiza los paquetes del sistema, únicamente actualiza la información sobre los paquetes disponibles.

##### Búsqueda de paquetes (`apt search`)

Permite buscar paquetes disponibles en los repositorios a partir de su nombre o descripción.

**Sintaxis:**

```bash
apt search término_búsqueda
```

**Ejemplo:**

```bash
apt search vlc
```

##### Consulta de información de un paquete (`apt show`)

Muestra información detallada sobre un paquete, como su versión, descripción, tamaño y dependencias.

**Sintaxis:**

```bash
apt show nombre_paquete
```

**Ejemplo:**

```bash
apt show vlc
```

##### Consulta de paquetes instalados (`apt list --installed`)

Permite obtener una lista de los paquetes instalados en el sistema.

**Sintaxis:**

```bash
apt list --installed
```

También podemos comprobar si un determinado paquete está instalado.

**Ejemplo:**

```bash
apt list --installed vlc
```

##### Instalación de paquetes (`apt install`)

Permite instalar uno o varios paquetes de software. Si los paquetes necesitan dependencias, `apt` se encarga de resolverlas e instalarlas automáticamente, siempre que estén disponibles.

**Sintaxis:**

```bash
sudo apt install nombre_paquete
```

**Ejemplo:**

```bash
sudo apt install vlc
```

También es posible instalar varios paquetes mediante un único comando:

```bash
sudo apt install vlc gimp
```

Además, `apt` permite instalar paquetes en formato `.deb` que hayamos descargado previamente.

**Sintaxis:**

```bash
sudo apt install ./archivo.deb
```

En este caso, `apt` también intentará resolver las dependencias necesarias.

##### Desinstalación de paquetes (`apt remove`)

Permite desinstalar uno o varios paquetes de software, conservando los archivos de configuración del sistema gestionados por dichos paquetes.

**Sintaxis:**

```bash
sudo apt remove nombre_paquete
```

**Ejemplo:**

```bash
sudo apt remove vlc
```

##### Desinstalación de paquetes y su configuración (`apt purge`)

Permite desinstalar paquetes de software eliminando también los archivos de configuración del sistema gestionados por dichos paquetes.

**Sintaxis:**

```bash
sudo apt purge nombre_paquete
```

**Ejemplo:**

```bash
sudo apt purge vlc
```

También podemos realizar esta operación mediante:

```bash
sudo apt remove --purge vlc
```

Hay que tener en cuenta que los archivos de configuración y los datos almacenados en el directorio personal del usuario pueden conservarse.

##### Eliminación de dependencias innecesarias (`apt autoremove`)

Elimina los paquetes que fueron instalados automáticamente como dependencias y que ya no son necesarios.

Es recomendable revisar la lista de paquetes que se van a eliminar antes de confirmar la operación.

**Sintaxis:**

```bash
sudo apt autoremove
```

##### Limpieza de la caché de paquetes (`apt clean`)

Elimina los archivos de paquetes descargados y almacenados en la caché del sistema, permitiendo liberar espacio en disco.

Este comando no desinstala los paquetes instalados.

**Sintaxis:**

```bash
sudo apt clean
```

##### Resumen de comandos

| Comando                | Función                                                       |
| ---------------------- | ------------------------------------------------------------- |
| `apt update`           | Actualiza la lista de paquetes disponibles.                   |
| `apt search`           | Busca paquetes.                                               |
| `apt show`             | Muestra información sobre un paquete.                         |
| `apt list --installed` | Muestra los paquetes instalados.                              |
| `apt install`          | Instala paquetes.                                             |
| `apt remove`           | Desinstala paquetes conservando su configuración del sistema. |
| `apt purge`            | Desinstala paquetes y elimina su configuración del sistema.   |
| `apt autoremove`       | Elimina dependencias innecesarias.                            |
| `apt clean`            | Limpia la caché de paquetes.                                  |

La actualización de los paquetes instalados mediante `apt upgrade` se estudiará en la UT5. Configuración avanzada de sistemas operativos.

#### Gestión de paquetes mediante dpkg

El comando `dpkg` permite instalar, actualizar, desinstalar y consultar paquetes de software en sistemas basados en Debian.

A diferencia de `apt`, `dpkg` no descarga paquetes desde repositorios ni resuelve automáticamente las dependencias.

Las operaciones de instalación y desinstalación requieren permisos de administrador, por lo que utilizaremos el comando `sudo`.

##### Instalación de paquetes (`dpkg -i`)

Permite instalar un paquete de software a partir de un archivo local en formato `.deb`, que debemos haber descargado previamente.

La opción `-i` equivale a `--install`.

**Sintaxis:**

```bash
sudo dpkg -i archivo.deb
```

**Ejemplo:**

```bash
sudo dpkg -i programa_1.0_amd64.deb
```

Si el paquete necesita dependencias que no están instaladas en el sistema, `dpkg` no las instalará automáticamente y la instalación puede quedar incompleta.

En estos casos, podemos utilizar el siguiente comando para intentar resolver los problemas de dependencias:

```bash
sudo apt --fix-broken install
```

##### Desinstalación de paquetes (`dpkg -r`)

Permite desinstalar un paquete de software conservando sus archivos de configuración del sistema.

La opción `-r` equivale a `--remove`.

**Sintaxis:**

```bash
sudo dpkg -r nombre_paquete
```

**Ejemplo:**

```bash
sudo dpkg -r vlc
```

Para desinstalar un paquete debemos indicar el nombre del paquete instalado, no el nombre del archivo `.deb` utilizado durante la instalación.

##### Desinstalación de paquetes y su configuración (`dpkg -P`)

Permite desinstalar un paquete eliminando también los archivos de configuración del sistema gestionados por dicho paquete.

La opción `-P` equivale a `--purge`.

**Sintaxis:**

```bash
sudo dpkg -P nombre_paquete
```

**Ejemplo:**

```bash
sudo dpkg -P vlc
```

Los archivos de configuración y los datos almacenados en el directorio personal del usuario pueden conservarse.

##### Consulta de paquetes instalados (`dpkg -l`)

Permite consultar los paquetes registrados en el sistema y conocer su estado.

La opción `-l` equivale a `--list`.

**Sintaxis:**

```bash
dpkg -l
```

También podemos consultar el estado de un determinado paquete:

```bash
dpkg -l vlc
```

##### Resumen de comandos

| Comando   | Función                                                         |
| --------- | --------------------------------------------------------------- |
| `dpkg -i` | Instala un paquete a partir de un archivo `.deb`.               |
| `dpkg -r` | Desinstala un paquete conservando su configuración del sistema. |
| `dpkg -P` | Desinstala un paquete y elimina su configuración del sistema.   |
| `dpkg -l` | Consulta los paquetes registrados en el sistema y su estado.    |

#### Gestión de paquetes mediante snap

**Snap** es un sistema alternativo de gestión y distribución de paquetes de software desarrollado por Canonical, la empresa responsable de Ubuntu.

A diferencia de las herramientas `dpkg`, `apt` y `apt-get`, propias de Debian y sus distribuciones derivadas, Snap es un sistema independiente que puede utilizarse en diferentes distribuciones de Linux, como Ubuntu, Debian, Fedora o Arch Linux.

Snap utiliza su propio formato de paquetes (`.snap`). Estos paquetes incluyen la aplicación y gran parte de las dependencias necesarias para su funcionamiento, lo que facilita su distribución y utilización en diferentes distribuciones de Linux.

Los paquetes Snap se distribuyen principalmente a través de **Snap Store**, un repositorio central de software gestionado por Canonical.

Para gestionar estos paquetes, el sistema operativo debe disponer del servicio `snapd`, que Ubuntu incorpora de forma predeterminada.

El comando `snap` permite buscar, consultar, instalar, actualizar y desinstalar paquetes Snap desde la línea de comandos.

Las operaciones de instalación y desinstalación requieren normalmente permisos de administrador, por lo que utilizaremos el comando `sudo`.

##### Búsqueda de paquetes (`snap find`)

Permite buscar paquetes disponibles en Snap Store.

**Sintaxis:**

```bash
snap find término_búsqueda
```

**Ejemplo:**

```bash
snap find vlc
```

##### Consulta de información de un paquete (`snap info`)

Muestra información detallada sobre un paquete, como su descripción, desarrollador y versiones disponibles.

**Sintaxis:**

```bash
snap info nombre_paquete
```

**Ejemplo:**

```bash
snap info vlc
```

##### Instalación de paquetes (`snap install`)

Permite descargar e instalar un paquete disponible en Snap Store.

**Sintaxis:**

```bash
sudo snap install nombre_paquete
```

**Ejemplo:**

```bash
sudo snap install vlc
```

##### Desinstalación de paquetes (`snap remove`)

Permite desinstalar un paquete Snap del sistema.

**Sintaxis:**

```bash
sudo snap remove nombre_paquete
```

**Ejemplo:**

```bash
sudo snap remove vlc
```

##### Consulta de paquetes instalados (`snap list`)

Permite obtener una lista de los paquetes Snap instalados en el sistema.

**Sintaxis:**

```bash
snap list
```

También podemos consultar si un determinado paquete está instalado:

```bash
snap list vlc
```

##### Resumen de comandos

| Comando        | Función                                   |
| -------------- | ----------------------------------------- |
| `snap find`    | Busca paquetes disponibles en Snap Store. |
| `snap info`    | Muestra información sobre un paquete.     |
| `snap install` | Instala un paquete.                       |
| `snap remove`  | Desinstala un paquete.                    |
| `snap list`    | Muestra los paquetes instalados.          |

Los paquetes Snap se actualizan automáticamente de forma predeterminada. La gestión de sus actualizaciones se abordará en la UT5. Configuración avanzada de sistemas operativos.
