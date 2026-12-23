# UT5. Configuración avanzada de sistemas operativos

## 5.3. Recuperación del sistema operativo

La **recuperación del sistema operativo** es el conjunto de métodos y procedimientos que permiten restablecer el funcionamiento del sistema cuando este presenta fallos o no puede arrancar correctamente.

Los problemas que hacen necesaria la recuperación pueden tener distintos orígenes. Por ejemplo, una actualización que no se ha completado correctamente o la instalación de un programa o controlador incompatible pueden provocar errores de funcionamiento. En otros casos, el problema se encuentra en los archivos del sistema, en una configuración incorrecta o en el propio proceso de arranque.

La forma de recuperar el sistema depende del origen y de la gravedad del fallo. En ocasiones basta con reparar los archivos dañados o corregir una configuración. En otras, es necesario reparar el sistema de arranque, desinstalar una actualización o un controlador problemático, o restaurar el sistema a un estado anterior en el que funcionaba correctamente.

En todos estos casos, el objetivo es devolver el sistema operativo a un estado funcional, evitando, siempre que sea posible, su reinstalación completa.

Los sistemas operativos actuales incorporan diferentes herramientas y mecanismos de recuperación. Tanto las herramientas disponibles como los procedimientos para acceder a ellas varían según el sistema operativo.

En los siguientes apartados se estudiarán las principales opciones de recuperación del sistema operativo en Windows y Ubuntu.

### 5.3.1. Opciones de recuperación en Windows

Windows incorpora un **entorno de recuperación**, denominado **Windows Recovery Environment (WinRE)**, que proporciona diferentes herramientas para diagnosticar y solucionar problemas del sistema operativo.

Este entorno permite realizar operaciones de recuperación sin necesidad de iniciar Windows de forma normal.

#### 5.3.1.1. Acceso a las herramientas de recuperación

Existen diferentes formas de acceder al entorno de recuperación de Windows, dependiendo del estado del sistema operativo.

##### 🟨 Desde el propio sistema operativo

Cuando Windows consigue arrancar, aunque presente errores o funcione de forma inestable, es posible acceder al entorno de recuperación desde la configuración del sistema.

Las rutas de acceso son:

- **Windows 10:** Configuración → Actualización y seguridad → Recuperación → Inicio avanzado.
- **Windows 11:** Configuración → Sistema → Recuperación → Inicio avanzado.

Al seleccionar la opción **Reiniciar ahora**, el equipo se reinicia y muestra un menú desde el que se puede acceder a las herramientas de recuperación.

Para acceder a estas herramientas, se debe seleccionar:

**Solucionar problemas → Opciones avanzadas**

También es posible acceder al entorno de recuperación manteniendo pulsada la tecla **Mayús (Shift)** mientras se selecciona la opción **Reiniciar** en el menú de apagado de Windows.

![](img/inicio_avanzado.png)

##### 🟨 Acceso automático al entorno de recuperación

Cuando Windows detecta determinados fallos durante el proceso de arranque, puede iniciar automáticamente el entorno de recuperación.

Esto puede ocurrir, por ejemplo, cuando se producen varios intentos consecutivos de arranque fallidos.

En estas situaciones, Windows puede intentar reparar automáticamente el problema o permitir al usuario acceder a las opciones avanzadas de recuperación.

Este mecanismo permite acceder a las herramientas de recuperación sin necesidad de utilizar un medio de instalación externo.

##### 🟨 Mediante un medio de instalación

Cuando Windows no puede arrancar y tampoco es posible acceder al entorno de recuperación integrado, se puede utilizar un medio de instalación del sistema operativo (USB o DVD).

El procedimiento consiste en:

1. Iniciar el equipo desde el medio de instalación de Windows.
2. Seleccionar la opción **Reparar el equipo**, en lugar de instalar Windows.
3. Acceder a las herramientas de recuperación mediante la opción **Solucionar problemas**.

Este método permite realizar tareas de recuperación aunque el sistema operativo instalado no pueda arrancar o su entorno de recuperación no esté disponible.

![](img/reparar_equipo.png)

#### 5.3.1.2. Herramientas de recuperación

El entorno de recuperación de Windows (WinRE) pone a disposición del usuario diferentes herramientas de recuperación, cada una de ellas orientada a resolver determinados problemas del sistema operativo.

La elección de la herramienta dependerá del origen y la gravedad del problema que se desea solucionar.

![](img/opciones_avanzadas.png)

##### Reparación de inicio

La **Reparación de inicio** permite solucionar problemas relacionados con el arranque del sistema operativo.

Esta herramienta intenta detectar y corregir automáticamente errores que impiden que Windows se inicie correctamente, como archivos de arranque dañados o configuraciones incorrectas del sistema de arranque.

Se utiliza principalmente cuando Windows no arranca o se bloquea durante el proceso de inicio.

##### Restaurar el sistema

La opción **Restaurar el sistema** permite devolver el sistema operativo a un estado anterior mediante la utilización de puntos de restauración.

Los **puntos de restauración** almacenan información sobre determinados archivos del sistema, el Registro de Windows, los controladores y la configuración del sistema operativo en un momento determinado.

Estos puntos pueden crearse manualmente o de forma automática, si la protección del sistema está habilitada, antes de realizar determinados cambios en el sistema.

Al restaurar el sistema se recuperan las configuraciones correspondientes al momento en el que se creó el punto de restauración. Esta operación no afecta a los archivos personales del usuario, aunque puede eliminar programas, controladores y actualizaciones instalados posteriormente.

Esta herramienta puede utilizarse tanto cuando Windows presenta errores o inestabilidad como cuando no puede arrancar correctamente. En ambos casos, es imprescindible disponer de un punto de restauración creado previamente.

###### Creación de puntos de restauración

Para poder utilizar los puntos de restauración es necesario que esté habilitada la **Protección del sistema** de Windows.

Esta funcionalidad permite configurar las unidades de almacenamiento que se desean proteger y establecer el espacio máximo que puede utilizarse para almacenar los puntos de restauración.

Aunque Windows puede crear puntos de restauración automáticamente, también es posible crearlos de forma manual. Esto resulta especialmente recomendable antes de realizar cambios importantes en el sistema, como instalar un controlador, instalar una aplicación o modificar determinados parámetros de configuración.

Para crear un punto de restauración de forma manual:

1. Buscar «Crear un punto de restauración» en el menú Inicio.
2. Acceder a la pestaña **Protección del sistema** de la ventana Propiedades del sistema.
3. Comprobar que la protección está habilitada en la unidad donde está instalado Windows. En caso contrario, habilitarla mediante el botón **Configurar**.
4. Pulsar el botón **Crear**.
5. Introducir una descripción que permita identificar el punto de restauración y confirmar su creación.

Una vez creado, el punto de restauración podrá utilizarse posteriormente para recuperar el estado del sistema.

> **Importante:** Un punto de restauración no sustituye a una copia de seguridad, puesto que no está diseñado para recuperar los archivos personales del usuario.

##### Configuración de inicio

La opción **Configuración de inicio** permite modificar temporalmente determinadas opciones de arranque de Windows.

Entre estas opciones destaca el **modo seguro** (*Safe Mode*), que permite iniciar Windows utilizando únicamente los controladores y servicios esenciales para su funcionamiento.

Al iniciar Windows con un conjunto reducido de controladores y servicios, resulta más sencillo identificar si un problema está provocado por una aplicación o un controlador. Desde el modo seguro se puede desinstalar software problemático, corregir configuraciones incorrectas y realizar tareas de diagnóstico y reparación que podrían resultar difíciles durante un arranque normal.

Windows permite iniciar el sistema en diferentes modalidades de modo seguro:

| Modalidad                           | Descripción                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
| Modo seguro                         | Inicia Windows con los controladores y servicios esenciales. |
| Modo seguro con funciones de red    | Añade los controladores y servicios necesarios para utilizar la red. |
| Modo seguro con símbolo del sistema | Utiliza una interfaz de línea de comandos en lugar del entorno gráfico habitual. |

##### Símbolo del sistema

El **Símbolo del sistema** proporciona acceso a una interfaz de línea de comandos desde el entorno de recuperación.

Permite ejecutar comandos para realizar tareas de diagnóstico, mantenimiento y reparación del sistema operativo.

Desde esta interfaz se pueden comprobar y reparar errores en los sistemas de archivos y en los archivos del sistema operativo, así como reparar determinados componentes del sistema de arranque.

Esta herramienta requiere conocimientos técnicos y resulta especialmente útil cuando las herramientas automáticas de recuperación no consiguen resolver el problema.

##### Recuperación de imagen del sistema

La **Recuperación de imagen del sistema** permite restaurar el sistema a partir de una imagen creada con anterioridad.

Una imagen del sistema contiene una copia de los volúmenes incluidos en ella, con el sistema operativo, las aplicaciones, las configuraciones y los datos almacenados en dichos volúmenes.

Al restaurar una imagen, los volúmenes afectados recuperan el estado que tenían en el momento en el que se creó la imagen.

Esta operación puede provocar la pérdida de los datos y cambios realizados después de la creación de la imagen en los volúmenes restaurados.

Para utilizar esta herramienta es necesario disponer de una imagen del sistema creada previamente.

##### Desinstalar las actualizaciones

La opción **Desinstalar las actualizaciones** permite eliminar determinadas actualizaciones recientes de Windows que puedan haber provocado errores o problemas de funcionamiento.

Según la versión instalada y las condiciones del sistema, Windows permite desinstalar la última actualización de calidad o la última actualización de características.

Esta herramienta resulta especialmente útil cuando, después de instalar una actualización, el sistema presenta problemas de funcionamiento o no arranca correctamente.

##### Restablecer este equipo

La opción **Restablecer este equipo** permite reinstalar Windows sin necesidad de realizar una instalación manual desde un medio de instalación.

Durante el proceso de restablecimiento, Windows ofrece dos opciones:

| Opción                | Descripción                                                  |
| --------------------- | ------------------------------------------------------------ |
| Mantener mis archivos | Reinstala Windows conservando los archivos personales del usuario, pero elimina las aplicaciones instaladas por el usuario y restablece la configuración. |
| Quitar todo           | Reinstala Windows eliminando los archivos personales, las aplicaciones y la configuración. |

Una vez elegida la opción de restablecimiento, también es posible seleccionar el origen de los archivos necesarios para reinstalar Windows. La **reinstalación local** utiliza los archivos disponibles en el propio equipo, mientras que la **descarga en la nube** obtiene los archivos necesarios desde los servidores de Microsoft.

Esta herramienta se utiliza cuando el sistema presenta problemas que no han podido resolverse mediante otros métodos de recuperación.

> **Importante:** Antes de restablecer el equipo, es recomendable realizar una copia de seguridad de los archivos importantes, siempre que sea posible, incluso si se selecciona la opción **Mantener mis archivos**.

Se puede acceder a ella desde la configuración de Windows o desde el menú **Solucionar problemas** del entorno de recuperación, siempre que esta opción esté disponible.

![](img/restablecer.png)

### 5.3.2. Opciones de recuperación en Ubuntu

Ubuntu dispone de diferentes herramientas y mecanismos que permiten diagnosticar y solucionar problemas del sistema operativo.

A diferencia de Windows, que dispone de un entorno de recuperación denominado WinRE, Ubuntu permite realizar tareas de recuperación desde el propio sistema instalado, mediante un modo de arranque especial denominado **modo de recuperación (Recovery Mode)** o utilizando un sistema iniciado en modo Live.

#### 5.3.2.1. Acceso a las herramientas de recuperación

El acceso a las herramientas de recuperación depende del origen y la gravedad del problema, así como de la capacidad del sistema operativo para arrancar.

##### 🟩 Desde el sistema instalado

Cuando Ubuntu consigue arrancar, aunque presente errores o funcione de forma inestable, es posible realizar tareas de recuperación desde el propio sistema operativo.

En este caso, tanto las herramientas gráficas como los comandos de la terminal permiten corregir configuraciones incorrectas, reparar instalaciones de paquetes y resolver problemas relacionados con las actualizaciones. También es posible consultar los registros del sistema y comprobar el estado de los servicios para identificar la causa de los errores.

Este método permite solucionar determinados problemas sin necesidad de utilizar modos especiales de arranque ni medios externos.

##### 🟩 Mediante el modo de recuperación (Recovery Mode)

Ubuntu dispone de un **modo de recuperación (Recovery Mode)** que permite iniciar el sistema con una configuración reducida y acceder a diferentes herramientas de mantenimiento y reparación.

Este modo es especialmente útil cuando el sistema operativo presenta problemas que impiden su arranque normal o el acceso al entorno gráfico.

Para acceder al modo de recuperación:

1. Iniciar o reiniciar el equipo.
2. Acceder al menú del gestor de arranque GRUB.
3. Seleccionar **Opciones avanzadas para Ubuntu** (*Advanced options for Ubuntu*).
4. Seleccionar una de las entradas del núcleo de Linux que incluya la indicación **recovery mode**.
5. Esperar a que aparezca el menú de recuperación.

Si el menú de GRUB no aparece automáticamente, normalmente puede mostrarse manteniendo pulsada la tecla Mayús (Shift) en sistemas BIOS o pulsando repetidamente la tecla Esc en sistemas UEFI durante el arranque.

Desde el menú de recuperación es posible acceder a diferentes herramientas para reparar paquetes, comprobar sistemas de archivos, liberar espacio de almacenamiento o acceder a una terminal con privilegios de administrador.

##### 🟩 Mediante un sistema Live (Live USB)

Cuando el sistema operativo instalado no puede arrancar y tampoco es posible utilizar el modo de recuperación, se puede iniciar el equipo desde un medio de instalación de Ubuntu, como una memoria USB.

El **modo Live** permite ejecutar Ubuntu sin necesidad de instalarlo ni utilizar el sistema operativo instalado en el disco.

Para acceder al modo Live:

1. Iniciar el equipo desde el medio de instalación de Ubuntu.
2. Seleccionar la opción **Probar Ubuntu** (*Try Ubuntu*).
3. Esperar a que se inicie el entorno de escritorio.

Desde este sistema temporal se puede acceder a los archivos almacenados en los dispositivos de almacenamiento y recuperar los archivos personales del usuario. También es posible comprobar y reparar sistemas de archivos, realizar tareas de diagnóstico y reparar determinados componentes del sistema operativo instalado, incluido el gestor de arranque.

Este método resulta especialmente útil cuando el sistema operativo instalado presenta fallos graves que impiden su arranque.

#### 5.3.2.2. Herramientas del sistema utilizadas para la recuperación en Ubuntu

Ubuntu dispone de diferentes herramientas de diagnóstico, mantenimiento y reparación que permiten solucionar problemas del sistema operativo.

Estas herramientas pueden utilizarse desde el propio sistema instalado, desde el modo de recuperación o desde un sistema iniciado en modo Live, dependiendo del problema que se desea solucionar.

##### 🔹 Herramientas del modo de recuperación

Al iniciar Ubuntu en modo de recuperación (Recovery Mode), se muestra un menú que permite acceder a diferentes herramientas de mantenimiento y reparación del sistema.

Las principales opciones de este menú son:

| Opción           | Descripción                                                  |
| ---------------- | ------------------------------------------------------------ |
| `resume`         | Continúa el proceso de arranque normal del sistema operativo. |
| `clean`          | Intenta liberar espacio de almacenamiento eliminando archivos y paquetes innecesarios. |
| `dpkg`           | Intenta reparar problemas relacionados con los paquetes instalados. |
| `fsck`           | Comprueba los sistemas de archivos e intenta reparar los errores detectados. |
| `grub`           | Actualiza la configuración del gestor de arranque GRUB.      |
| `network`        | Habilita las funciones de red.                               |
| `root`           | Permite acceder a una terminal con privilegios de administrador. |
| `system-summary` | Muestra información general sobre el estado del sistema.     |

Las opciones disponibles pueden variar dependiendo de la versión y configuración de Ubuntu.

##### 🔹 Gestión del software y de las actualizaciones

Ubuntu incorpora herramientas para la gestión del software que permiten corregir problemas provocados por instalaciones incompletas, dependencias incumplidas o actualizaciones fallidas.

Entre los principales comandos utilizados para solucionar estos problemas se encuentran:

| Comando                                       | Descripción                                                  |
| --------------------------------------------- | ------------------------------------------------------------ |
| `sudo dpkg --configure -a`                    | Configura los paquetes que han quedado pendientes de configuración. |
| `sudo apt --fix-broken install`               | Intenta solucionar problemas relacionados con las dependencias de los paquetes. |
| `sudo apt install --reinstall nombre_paquete` | Reinstala un paquete que ya se encuentra instalado.          |

Estas herramientas resultan especialmente útiles cuando se ha interrumpido la instalación o actualización de paquetes o cuando determinados componentes del sistema no funcionan correctamente.

##### 🔹 Herramientas de configuración del sistema

Las herramientas de configuración del sistema permiten revisar y modificar parámetros que pueden afectar al funcionamiento del sistema operativo.

Por ejemplo, si el problema afecta a la conectividad del equipo, puede ser necesario corregir la configuración de red. También pueden revisarse la configuración de los dispositivos, los usuarios y sus permisos, así como comprobar y modificar la configuración de los servicios del sistema.

Estas herramientas se utilizan cuando una configuración incorrecta provoca problemas de funcionamiento.

##### 🔹 Herramientas de diagnóstico y registro del sistema

Ubuntu dispone de herramientas que permiten consultar información sobre el estado del sistema operativo y los errores que se han producido durante su funcionamiento.

Entre los principales comandos de diagnóstico se encuentran:

| Comando                | Descripción                                                  |
| ---------------------- | ------------------------------------------------------------ |
| `journalctl -b`        | Muestra los registros del sistema correspondientes al arranque actual. |
| `journalctl -p err -b` | Muestra los mensajes de error y de mayor gravedad registrados durante el arranque actual. |
| `systemctl --failed`   | Muestra las unidades del sistema que se encuentran en estado de fallo. |
| `df -h`                | Muestra el espacio utilizado y disponible en los sistemas de archivos montados. |
| `lsblk`                | Muestra información sobre los dispositivos de almacenamiento y sus particiones. |

Estas herramientas permiten identificar posibles causas de los fallos del sistema y facilitan la elección del procedimiento de recuperación adecuado.

##### 🔹 Comprobación y reparación de sistemas de archivos

Los errores en los sistemas de archivos pueden provocar problemas de acceso a los datos e incluso impedir el arranque del sistema operativo.

Ubuntu dispone de la herramienta `fsck` (*File System Check*), que permite comprobar y, cuando el sistema de archivos lo admite, reparar determinados errores.

La sintaxis básica del comando es:

~~~bash
sudo fsck dispositivo
~~~

Por ejemplo:

~~~bash
sudo fsck /dev/sdb1
~~~

Antes de ejecutar este comando, es necesario identificar correctamente el dispositivo y asegurarse de que el sistema de archivos que se desea comprobar no está montado.

Cuando se necesita comprobar el sistema de archivos en el que está instalado Ubuntu, puede utilizarse el modo de recuperación o un sistema iniciado en modo Live.

##### 🔹 Recuperación del gestor de arranque

Los problemas relacionados con el gestor de arranque GRUB pueden impedir que el sistema operativo se inicie correctamente.

Ubuntu dispone de herramientas que permiten actualizar, reparar o reinstalar el gestor de arranque.

El siguiente comando permite regenerar el archivo de configuración de GRUB:

~~~bash
sudo update-grub
~~~

Este comando actualiza el menú de arranque, pero no reinstala el gestor de arranque.

Cuando GRUB está dañado y no es posible iniciar el sistema operativo, puede ser necesario utilizar un sistema Live para realizar su reparación o reinstalación.

El procedimiento de reparación depende de la configuración de los discos y del modo de arranque del equipo (BIOS o UEFI).
