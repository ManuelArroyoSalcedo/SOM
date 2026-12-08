# UT4 Configuración básica de sistemas operativos

## 4.3. Arranque, parada y acceso al sistema

Los sistemas operativos proporcionan diferentes opciones que permiten realizar operaciones básicas relacionadas con el funcionamiento del equipo y el acceso de los usuarios al sistema.

Entre estas operaciones se encuentran el arranque, apagado, reinicio y suspensión del equipo, así como el inicio y cierre de sesión, el bloqueo del sistema y el cambio de usuario.

Además, los sistemas operativos permiten distinguir entre diferentes tipos de usuarios, que disponen de distintos permisos para utilizar y modificar la configuración del sistema.

En este apartado estudiaremos estas operaciones básicas en Windows y Ubuntu, utilizando principalmente las herramientas gráficas que proporcionan ambos sistemas operativos, así como los comandos correspondientes cuando resulte necesario.

### 4.3.1. Arranque y parada del sistema

#### Arranque del sistema

El **arranque del sistema** es el proceso mediante el cual el sistema operativo se carga y se inicializa hasta quedar preparado para su utilización.

Como hemos estudiado en la UT3, durante el proceso de arranque se carga el núcleo del sistema operativo, se inicializan los dispositivos y se ponen en funcionamiento los procesos y servicios necesarios.

Una vez iniciado el sistema operativo, normalmente se muestra una **pantalla de inicio de sesión**, desde la que el usuario puede acceder al sistema utilizando sus credenciales.

Es importante distinguir entre el **arranque del sistema operativo** y el **inicio de sesión del usuario**, ya que el sistema operativo puede estar funcionando sin que ningún usuario haya iniciado sesión.

#### Opciones de apagado, reinicio, suspensión e hibernación

Los sistemas operativos ofrecen distintas opciones para finalizar o interrumpir su funcionamiento, permitiendo al usuario apagar el equipo o dejarlo en un estado de bajo consumo según sus necesidades.

##### Apagar

La opción **apagar** permite cerrar las aplicaciones, finalizar las sesiones de usuario y detener el funcionamiento del sistema operativo de forma controlada.

Esta opción se utiliza habitualmente cuando no se va a utilizar el equipo durante un periodo prolongado.

##### Reiniciar

La opción **reiniciar** detiene el sistema operativo y lo vuelve a iniciar automáticamente, sin que el usuario tenga que encender nuevamente el equipo.

El reinicio se utiliza habitualmente después de realizar determinados cambios en el sistema, como la instalación de actualizaciones o controladores.

##### Suspender

La opción **suspender** coloca el equipo en un estado de bajo consumo, manteniendo el contenido de la memoria RAM.

Esto permite reanudar rápidamente el trabajo, conservando las aplicaciones y los documentos que estaban abiertos.

Esta opción resulta útil cuando no se va a utilizar el equipo durante un periodo corto de tiempo.

##### Hibernar

La opción **hibernar** guarda el estado del sistema en un dispositivo de almacenamiento y apaga el equipo.

Al volver a encenderlo, el sistema recupera el estado anterior, restaurando las aplicaciones y los documentos que estaban abiertos.

A diferencia de la suspensión, la hibernación no necesita mantener alimentada la memoria RAM.

No todos los sistemas operativos o equipos disponen de esta opción activada de forma predeterminada.

##### Comparación entre las distintas opciones

| Opción    | Estado del equipo    | Conserva la sesión de trabajo           |
| --------- | -------------------- | --------------------------------------- |
| Apagar    | Apagado              | No                                      |
| Reiniciar | Se inicia nuevamente | No                                      |
| Suspender | Bajo consumo         | Sí, en la memoria RAM                   |
| Hibernar  | Apagado              | Sí, en el dispositivo de almacenamiento |

#### Apagado, reinicio, suspensión e hibernación mediante comandos

Además de utilizar las opciones disponibles en las interfaces gráficas, podemos realizar determinadas operaciones relacionadas con la parada y el reinicio del sistema mediante comandos.

##### Comandos en Windows

| Comando             | Función                                                      |
| ------------------- | ------------------------------------------------------------ |
| `shutdown /s /t 0`  | Apaga el equipo inmediatamente.                              |
| `shutdown /r /t 0`  | Reinicia el equipo inmediatamente.                           |
| `shutdown /s /t 60` | Programa el apagado del equipo dentro de 60 segundos.        |
| `shutdown /a`       | Cancela un apagado o reinicio programado que todavía no se ha ejecutado. |
| `shutdown /h`       | Hiberna el equipo, si esta opción está habilitada.           |

La opción `/t` permite indicar el tiempo de espera, expresado en segundos, antes de realizar el apagado o reinicio.

Para suspender el equipo en Windows utilizaremos preferentemente las opciones de la interfaz gráfica.

##### Comandos en Ubuntu

| Comando                | Función                                             |
| ---------------------- | --------------------------------------------------- |
| `sudo poweroff`        | Apaga el equipo.                                    |
| `sudo reboot`          | Reinicia el equipo.                                 |
| `sudo shutdown -h now` | Apaga el equipo inmediatamente.                     |
| `sudo shutdown -h +5`  | Programa el apagado del equipo dentro de 5 minutos. |
| `sudo shutdown -r now` | Reinicia el equipo inmediatamente.                  |
| `sudo shutdown -c`     | Cancela un apagado o reinicio programado.           |
| `systemctl suspend`    | Suspende el equipo.                                 |
| `systemctl hibernate`  | Hiberna el equipo, si esta opción está disponible.  |

Algunas de estas operaciones pueden requerir permisos de administrador, dependiendo de la configuración del sistema.

Antes de ejecutar estos comandos, debemos guardar los documentos y los cambios realizados en las aplicaciones para evitar la pérdida de información.

### 4.3.2. Sesiones de usuario

Una **sesión de usuario** es el período de tiempo comprendido entre el momento en que un usuario inicia sesión en el sistema operativo y el momento en que la finaliza.

Durante la sesión, el usuario puede utilizar las aplicaciones, acceder a sus archivos y trabajar con su propio entorno y preferencias, de acuerdo con los permisos que tenga asignados.

#### Inicio de sesión

El **inicio de sesión** es el proceso mediante el cual un usuario accede al sistema operativo utilizando su cuenta de usuario.

Normalmente, el usuario debe identificarse y autenticarse mediante sus credenciales, como el nombre de usuario y la contraseña. También pueden utilizarse otros mecanismos de autenticación, como un PIN o la huella dactilar.

Una vez autenticado el usuario, el sistema operativo carga su entorno de trabajo y las preferencias asociadas a su cuenta.

El inicio de sesión puede configurarse como **automático**, de forma que el usuario accede directamente a su entorno de trabajo sin necesidad de introducir manualmente sus credenciales.

#### Cierre de sesión

El **cierre de sesión** permite finalizar la sesión de un usuario sin apagar el equipo.

Al cerrar sesión, se cierran las aplicaciones asociadas a la sesión, se liberan los recursos correspondientes y normalmente se vuelve a la pantalla de inicio de sesión.

Antes de cerrar sesión, es recomendable guardar los documentos y los cambios realizados en las aplicaciones.

#### Bloqueo de sesión

El **bloqueo de sesión** permite impedir temporalmente el acceso al entorno de trabajo del usuario sin finalizar su sesión.

Las aplicaciones y los documentos permanecen abiertos, pero el usuario debe autenticarse nuevamente para continuar trabajando.

Esta opción resulta especialmente útil cuando el usuario necesita ausentarse temporalmente del equipo y desea evitar que otras personas accedan a su sesión.

#### Cambio de usuario

El **cambio de usuario** permite alternar entre diferentes usuarios sin necesidad de cerrar la sesión del usuario actual.

Esta opción resulta útil cuando varias personas comparten un mismo equipo, ya que permite mantener abiertas las aplicaciones y los documentos de cada usuario mientras otro utiliza el sistema.

Por tanto, un sistema operativo puede mantener abiertas varias sesiones de usuario simultáneamente.

#### Comparación entre las distintas operaciones

| Operación          | Finaliza la sesión | Mantiene abiertas las aplicaciones |
| ------------------ | ------------------ | ---------------------------------- |
| Cerrar sesión      | Sí                 | No                                 |
| Bloquear sesión    | No                 | Sí                                 |
| Cambiar de usuario | No                 | Sí                                 |

Las operaciones de inicio, cierre, bloqueo y cambio de sesión se mostrarán mediante demostraciones en Windows y Ubuntu.

### 4.3.3. Tipos de usuarios y cuenta de administrador

En un sistema operativo pueden existir **distintos tipos de usuarios**, cada uno con un nivel de permisos diferente. Estos permisos determinan las acciones que cada usuario puede realizar dentro del sistema operativo.

La diferenciación de tipos de usuarios permite mejorar la seguridad, evitar cambios accidentales en el sistema y facilitar el uso compartido del equipo.

#### Usuario estándar o usuario común

El **usuario estándar** es un usuario que dispone de los permisos necesarios para realizar las tareas habituales de utilización del equipo.

Este tipo de usuario puede:

- Utilizar las aplicaciones instaladas.
- Modificar su entorno personal y sus preferencias.
- Crear, modificar y eliminar sus propios archivos.
- Instalar determinadas aplicaciones que no requieran permisos de administrador.

Sin embargo, no puede realizar, por sí mismo, operaciones que requieran permisos de administración, como modificar determinadas configuraciones generales del sistema operativo o gestionar las cuentas de otros usuarios.

#### Usuario administrador

El **usuario administrador** es un usuario que dispone de privilegios de administración que le permiten realizar operaciones que afectan al funcionamiento general del sistema operativo.

Entre estas operaciones se encuentran:

- Instalar y desinstalar software del sistema.
- Modificar la configuración general del sistema operativo.
- Gestionar usuarios y grupos.
- Configurar dispositivos y servicios del sistema.
- Acceder a determinadas herramientas de administración.

Debido a los permisos que posee, la cuenta de administrador debe utilizarse con precaución, ya que una modificación incorrecta puede afectar al funcionamiento del sistema o a otros usuarios.

#### Usuario invitado

El **usuario invitado** es un usuario con permisos limitados, destinado a proporcionar acceso temporal al equipo.

Dependiendo del sistema operativo y de su configuración, este usuario puede tener restricciones para instalar aplicaciones, modificar configuraciones o conservar sus datos y preferencias.

En muchos sistemas operativos actuales, las cuentas de invitado están deshabilitadas de forma predeterminada o no se encuentran disponibles.

#### Uso de la cuenta de administrador y elevación de privilegios

Por motivos de seguridad, se recomienda realizar las tareas habituales mediante una cuenta de usuario estándar y utilizar los privilegios de administración únicamente cuando sea necesario.

Los sistemas operativos proporcionan mecanismos de **elevación de privilegios** que permiten realizar determinadas operaciones con permisos de administración sin necesidad de iniciar una nueva sesión.

- **Windows:** dispone del Control de cuentas de usuario (UAC, User Account Control), que puede solicitar la confirmación del usuario administrador o las credenciales de una cuenta de administrador.
- **Ubuntu:** permite ejecutar operaciones con privilegios elevados mediante mecanismos de autenticación en la interfaz gráfica o mediante el comando `sudo` desde la línea de comandos, siempre que el usuario esté autorizado para ello.

En Linux existe una cuenta especial denominada **root**, que corresponde al superusuario del sistema y dispone de los máximos privilegios de administración. En Ubuntu, habitualmente se utiliza `sudo` para realizar tareas administrativas en lugar de iniciar sesión directamente como root.

#### Comparación entre los distintos tipos de usuarios

| Tipo de usuario       | Nivel de permisos                      | Uso habitual                              |
| --------------------- | -------------------------------------- | ----------------------------------------- |
| Usuario estándar      | Limitado a las operaciones autorizadas | Trabajo diario                            |
| Usuario administrador | Privilegios de administración          | Configuración y mantenimiento del sistema |
| Usuario invitado      | Muy limitado                           | Utilización temporal del equipo           |

La creación, modificación y eliminación de cuentas de usuario, así como la gestión de grupos y permisos, se estudiarán con mayor profundidad en la UT7. Administración básica de sistemas operativos.