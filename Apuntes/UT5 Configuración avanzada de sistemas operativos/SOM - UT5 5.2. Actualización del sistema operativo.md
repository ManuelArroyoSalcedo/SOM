# UT5. Configuración avanzada de sistemas operativos

## 5.2. Actualización del sistema operativo

La **actualización del sistema operativo** es una tarea de mantenimiento que permite mejorar la seguridad, la estabilidad y la compatibilidad del sistema con el hardware y el software. Una vez instalado un sistema operativo, los fabricantes y desarrolladores continúan trabajando sobre él para corregir los errores que se detectan durante su utilización, solucionar vulnerabilidades e incorporar mejoras y nuevas funcionalidades.

Estos cambios se distribuyen mediante **actualizaciones**, que permiten modificar, sustituir o incorporar componentes del sistema operativo sin necesidad, por lo general, de realizar una nueva instalación completa. Mantener el sistema actualizado contribuye a reducir los riesgos de seguridad, mejorar su rendimiento y estabilidad y facilitar la utilización de nuevas aplicaciones y dispositivos.

Las actualizaciones pueden realizarse de forma **automática o manual**, según la configuración establecida por el usuario o el administrador. Para ello, los sistemas operativos disponen de herramientas que permiten comprobar si existen actualizaciones, descargarlas, instalarlas y configurar el comportamiento de este proceso.

### 5.2.1. Tipos de actualizaciones

Las **actualizaciones del sistema operativo** pueden clasificarse atendiendo a su finalidad y alcance, es decir, al tipo de cambios que introducen en el sistema.

Esta clasificación permite comprender qué se está actualizando y qué impacto puede tener la actualización en el funcionamiento del equipo.

#### 🔹 Actualizaciones de seguridad

Las **actualizaciones de seguridad** corrigen vulnerabilidades detectadas en el sistema operativo que podrían ser aprovechadas para realizar ataques informáticos. Su finalidad es proteger el equipo frente a amenazas conocidas, por lo que tienen carácter prioritario y su instalación es altamente recomendable.

Estas actualizaciones se publican periódicamente o cuando se detectan vulnerabilidades importantes. En muchos sistemas operativos se instalan automáticamente para reducir el tiempo durante el cual el equipo permanece expuesto a dichas vulnerabilidades.

#### 🔹 Actualizaciones de corrección

Las **actualizaciones de corrección** solucionan errores de funcionamiento del sistema operativo que no están necesariamente relacionados con la seguridad. Por ejemplo, pueden corregir un fallo que provoca que un componente del sistema deje de funcionar correctamente.

Su objetivo es mejorar la estabilidad y la fiabilidad del sistema, sin que ello suponga normalmente la incorporación de nuevas funcionalidades.

#### 🔹 Actualizaciones de mejora

Las **actualizaciones de mejora** introducen optimizaciones en el funcionamiento del sistema operativo. A diferencia de las actualizaciones de corrección, no se limitan a solucionar errores, sino que pueden mejorar el rendimiento, ampliar la compatibilidad con dispositivos y aplicaciones o incorporar pequeñas mejoras funcionales. Estos cambios no implican necesariamente pasar a una nueva versión del sistema operativo.

#### 🔹 Actualizaciones de versión

Las **actualizaciones de versión** permiten pasar de una versión del sistema operativo a otra más reciente. Su alcance suele ser mayor, ya que pueden incorporar nuevas funcionalidades y cambios en la interfaz o en el funcionamiento del sistema.

Debido a la cantidad de componentes que pueden modificarse, generalmente requieren más tiempo de descarga e instalación y suelen necesitar un reinicio del equipo. Antes de realizar una actualización de versión, es recomendable comprobar los requisitos de hardware, la compatibilidad del software instalado y realizar una copia de seguridad de los datos importantes.

#### Relación entre los tipos de actualizaciones

Los distintos tipos de actualizaciones no son excluyentes. Una misma actualización puede incluir correcciones de seguridad, soluciones a errores de funcionamiento y mejoras del sistema operativo.

Los fabricantes y desarrolladores pueden distribuir estos cambios de forma independiente o agruparlos en un mismo paquete de actualización.

### 5.2.2. Configuración de las actualizaciones

No todos los equipos tienen las mismas necesidades de actualización. En algunos interesa instalar las actualizaciones en cuanto están disponibles, mientras que en otros es necesario controlar el momento de la instalación para evitar interrupciones durante el trabajo.

Por este motivo, los sistemas operativos incorporan mecanismos que permiten configurar cómo y cuándo se comprueban, descargan e instalan las actualizaciones. También pueden ofrecer opciones para seleccionar qué tipos de actualizaciones se instalan automáticamente y decidir cómo debe actuar el sistema cuando necesita reiniciarse.

#### 🔹 Modalidades de actualización

Atendiendo al grado de intervención del usuario, podemos distinguir entre actualizaciones automáticas y manuales.

##### Actualizaciones automáticas

En las **actualizaciones automáticas**, el sistema operativo se encarga de comprobar periódicamente si existen actualizaciones disponibles y, según la configuración establecida, puede descargarlas e instalarlas sin intervención del usuario. Algunas de estas operaciones pueden requerir su confirmación.

Esta modalidad facilita el mantenimiento del equipo, reduce el riesgo de olvidar la instalación de actualizaciones importantes y contribuye a mantener el sistema protegido frente a vulnerabilidades conocidas.

##### Actualizaciones manuales

En las **actualizaciones manuales**, es el usuario quien inicia el proceso de comprobación, descarga o instalación. Para ello puede utilizar las herramientas integradas en el sistema operativo o descargar e instalar paquetes de actualización procedentes de fuentes oficiales.

Esta modalidad resulta útil cuando la conexión a Internet es limitada o cuando se necesita controlar el momento de la descarga o instalación. También permite comprobar previamente la compatibilidad y estabilidad de las actualizaciones en entornos donde un fallo podría afectar al trabajo habitual.

#### 🔹 Opciones asociadas a la configuración de las actualizaciones

La elección entre una actualización automática y una manual no es el único aspecto que puede configurarse. Según el sistema operativo, también es posible ajustar las siguientes opciones:

| Opción | Finalidad |
| --- | --- |
| Frecuencia de comprobación | Establecer cada cuánto tiempo se comprueba si existen actualizaciones. |
| Programación de la instalación | Determinar cuándo se instalarán las actualizaciones. |
| Aplazamiento | Posponer temporalmente la descarga o instalación. |
| Reinicio del sistema | Configurar cuándo se reiniciará el equipo si es necesario. |
| Notificaciones | Informar sobre actualizaciones disponibles o acciones pendientes. |
| Selección de actualizaciones | Determinar qué tipos se descargan o instalan automáticamente. |

Las opciones disponibles dependen del sistema operativo, de su versión y de las herramientas utilizadas. A continuación se estudiará cómo se aplican estas posibilidades en Windows y Ubuntu.

### 5.2.3. Actualización del sistema en Windows

En los sistemas operativos Windows, la actualización del sistema se gestiona principalmente mediante una herramienta integrada denominada **Windows Update**, que permite comprobar, descargar e instalar las actualizaciones disponibles de forma centralizada.

#### 🔹 Windows Update

Desde Windows Update, el usuario puede comprobar si existen actualizaciones disponibles, descargarlas e instalarlas, consultar su estado y revisar el historial de las que ya se han instalado. La herramienta también permite configurar diferentes aspectos del proceso de actualización.

Para acceder a Windows Update:

-   **Windows 10:** Configuración → Actualización y seguridad → Windows Update.
-   **Windows 11:** Configuración → Windows Update.

##### <img src="./img/Windows_Update.png" alt="Windows_Update" style="border: 1px solid gray;" />

##### Proceso básico de actualización

El proceso habitual de actualización en Windows consta de las siguientes fases:

1.  Comprobación de la disponibilidad de actualizaciones.
2.  Descarga de las actualizaciones disponibles.
3.  Instalación de las actualizaciones.
4.  Reinicio del sistema, si es necesario, para completar la instalación.

Windows realiza habitualmente estas operaciones de forma automática, aunque el usuario también puede comprobar manualmente la disponibilidad de actualizaciones mediante el botón **Buscar actualizaciones**.

##### Configuración de Windows Update

Aunque Windows se encarga habitualmente de gestionar las actualizaciones, el usuario puede adaptar su comportamiento al uso del equipo. Por ejemplo, puede establecer las horas en las que trabaja habitualmente para evitar reinicios automáticos durante ese periodo o aplazar temporalmente la instalación de actualizaciones.

Entre las principales opciones de configuración se encuentran:

| Opción | Descripción |
| --- | --- |
| Pausar actualizaciones | Permite aplazar temporalmente la instalación de actualizaciones. |
| Horas activas | Permite establecer el periodo durante el cual se utiliza habitualmente el equipo, para evitar reinicios automáticos durante dicho periodo. |
| Programar el reinicio | Permite establecer el momento en el que se reiniciará el equipo cuando exista una actualización pendiente de completar. |
| Actualizaciones de otros productos de Microsoft | Permite recibir actualizaciones de otros productos de Microsoft compatibles con este mecanismo de actualización. |
| Actualizaciones mediante conexiones de uso medido | Permite autorizar la descarga de actualizaciones a través de conexiones en las que se controla el consumo de datos. |
| Notificaciones de reinicio | Permite recibir avisos cuando es necesario reiniciar el equipo para completar una actualización. |

Estas opciones se encuentran en la pantalla principal de Windows Update o en el apartado **Opciones avanzadas**.

Las opciones disponibles pueden variar dependiendo de la versión y edición de Windows instalada.

##### Actualizaciones opcionales

Windows Update también permite consultar e instalar determinadas **actualizaciones opcionales**, como actualizaciones de controladores de dispositivos o versiones preliminares de actualizaciones no relacionadas con la seguridad. Estas actualizaciones no se instalan necesariamente de forma automática, por lo que el usuario puede decidir si desea instalarlas.

##### Historial de actualizaciones

El **historial de actualizaciones** permite consultar información sobre las actualizaciones instaladas en el sistema, como su identificación, tipo y fecha de instalación.

Además, Windows permite desinstalar determinadas actualizaciones cuando estas provocan problemas en el funcionamiento del sistema.

#### 🔹 Instalación manual de actualizaciones en Windows

Además de utilizar Windows Update, es posible descargar e instalar determinadas actualizaciones de forma manual.

Microsoft dispone de un repositorio en línea denominado **Microsoft Update Catalog** (Catálogo de Microsoft Update), desde el que se pueden buscar y descargar paquetes de actualización.

https://www.catalog.update.microsoft.com/

Este procedimiento consiste en:

1.  Buscar la actualización que se desea instalar.
2.  Descargar el paquete correspondiente a la versión y arquitectura del sistema operativo.
3.  Ejecutar el paquete de actualización, cuando este disponga de un instalador.
4.  Reiniciar el equipo, si es necesario.

La instalación manual resulta útil cuando Windows Update no consigue instalar una actualización concreta o cuando se necesita instalar el mismo paquete en varios equipos. También permite actualizar equipos sin conexión a Internet si el paquete se descarga previamente desde otro equipo.

#### 🔹 Consideraciones durante la actualización

Durante el proceso de actualización del sistema operativo es recomendable:

-   Mantener el equipo conectado a la corriente eléctrica, especialmente en equipos portátiles.
-   Comprobar que existe suficiente espacio de almacenamiento disponible.
-   No apagar ni reiniciar forzosamente el equipo durante la instalación de las actualizaciones.
-   Guardar el trabajo antes de reiniciar el sistema.

### 5.2.4. Actualización del sistema en Ubuntu

Ubuntu dispone de diferentes herramientas que permiten comprobar, descargar e instalar las actualizaciones del sistema operativo, así como configurar el proceso de actualización.

Estas operaciones pueden realizarse tanto desde el entorno gráfico como mediante comandos ejecutados en la terminal.

#### 🔹 Gestor de actualizaciones

Ubuntu dispone de una herramienta gráfica denominada **Actualización de software** (*Software Updater*), que permite gestionar las actualizaciones de los paquetes instalados en el sistema.

Desde esta herramienta, accesible mediante el menú de aplicaciones, el usuario puede comprobar si existen actualizaciones disponibles, consultar información sobre las que están pendientes, seleccionar las que desea instalar y realizar su descarga e instalación.

<img src="./img/Actualizacion_Ubutu_01.png" alt="Actualizacion_Ubutu_01" style="border: 1px solid gray;" />

##### Proceso básico de actualización

El proceso habitual de actualización del sistema en Ubuntu consta de las siguientes fases:

1.  Comprobación de la disponibilidad de actualizaciones.
2.  Notificación al usuario de las actualizaciones disponibles.
3.  Descarga e instalación de las actualizaciones.
4.  Reinicio del sistema, si es necesario, para completar la instalación.

Dependiendo de la configuración establecida, algunas actualizaciones pueden descargarse e instalarse automáticamente.

#### 🔹 Configuración de las actualizaciones

Ubuntu dispone de una herramienta gráfica denominada **Software y actualizaciones** (*Software & Updates*), que permite configurar diferentes aspectos relacionados con los repositorios de software y las actualizaciones del sistema.

Mientras que Actualización de software permite realizar la actualización de los paquetes, Software y actualizaciones permite establecer cómo se gestionarán las actualizaciones en adelante. Para ello, se debe acceder a esta herramienta desde el menú de aplicaciones y seleccionar la pestaña **Actualizaciones**.

<img src="./img/Programas_y_Actualizaciones.png" alt="Programas_y_Actualizaciones" style="border: 1px solid gray;" />

Entre las principales opciones de configuración se encuentran:

| Opción | Descripción |
| --- | --- |
| Comprobación automática de actualizaciones | Permite establecer la frecuencia con la que se comprueba la disponibilidad de actualizaciones. |
| Actualizaciones de seguridad | Permite configurar si se notifican, se descargan o se descargan e instalan automáticamente las actualizaciones de seguridad. |
| Otras actualizaciones | Permite configurar el comportamiento del sistema ante la disponibilidad de otras actualizaciones. |
| Notificación de nuevas versiones de Ubuntu | Permite establecer si se desea recibir notificaciones cuando exista una nueva versión de Ubuntu, únicamente una nueva versión LTS o ninguna. |

Las opciones disponibles pueden variar dependiendo de la versión de Ubuntu instalada.

#### 🔹 Actualización del sistema mediante herramientas en modo texto

Además de utilizar herramientas gráficas, Ubuntu permite actualizar los paquetes instalados mediante el gestor de paquetes APT desde la terminal.

La actualización desde la terminal resulta especialmente útil en equipos sin entorno gráfico o cuando se administran equipos de forma remota. También facilita la automatización de tareas de mantenimiento y permite actualizar el sistema cuando existen problemas con las herramientas gráficas.

Los principales comandos utilizados son:

| Comando | Descripción |
| --- | --- |
| `sudo apt update` | Actualiza la información sobre los paquetes disponibles en los repositorios configurados. |
| `apt list --upgradable` | Muestra los paquetes instalados para los que existen actualizaciones disponibles. |
| `sudo apt upgrade` | Descarga e instala las actualizaciones disponibles que pueden aplicarse sin eliminar paquetes instalados. |
| `sudo apt full-upgrade` | Actualiza los paquetes instalados, permitiendo eliminar paquetes cuando sea necesario para resolver dependencias. |

El procedimiento habitual para actualizar el sistema consiste en ejecutar los siguientes comandos:

``` bash
sudo apt update
sudo apt upgrade
```

Es importante comprender la diferencia entre ambos comandos. `apt update` actualiza la información sobre los paquetes disponibles en los repositorios, pero no modifica los paquetes instalados. A partir de esa información, `apt upgrade` descarga e instala las actualizaciones que pueden aplicarse. Por tanto, el primer comando prepara la información necesaria para que el segundo pueda realizar la actualización.

Los comandos anteriores permiten actualizar los paquetes gestionados mediante APT.

Las aplicaciones instaladas mediante Snap disponen de su propio mecanismo de actualización automática, aunque también pueden actualizarse manualmente mediante el comando:

``` bash
sudo snap refresh
```

También es posible comprobar e instalar las actualizaciones de los paquetes Snap desde el entorno gráfico mediante el **Centro de aplicaciones** de Ubuntu, accediendo a su apartado de gestión de aplicaciones instaladas.

<img src="./img/Administrador_aplicaciones.png" alt="Administrador_aplicaciones" style="border: 1px solid gray;" />

#### 🔹 Actualización a una nueva versión de Ubuntu

La actualización de los paquetes instalados no debe confundirse con la actualización a una nueva versión de Ubuntu.

Por ejemplo, actualizar los paquetes de Ubuntu 24.04 LTS no implica instalar una nueva versión de Ubuntu.

Para actualizar el sistema a una nueva versión disponible, se puede utilizar el asistente gráfico de actualización o ejecutar el siguiente comando desde la terminal:

``` bash
sudo do-release-upgrade
```

Antes de realizar una actualización de versión, es recomendable comprobar los requisitos del sistema, la compatibilidad del software instalado y realizar una copia de seguridad de los datos importantes.

#### 🔹 Consideraciones durante la actualización

Durante el proceso de actualización del sistema operativo es recomendable:

-   Mantener el equipo conectado a la corriente eléctrica, especialmente en equipos portátiles.
-   Comprobar que existe suficiente espacio de almacenamiento disponible.
-   No interrumpir el proceso de actualización una vez iniciado.
-   Guardar el trabajo antes de reiniciar el sistema.
