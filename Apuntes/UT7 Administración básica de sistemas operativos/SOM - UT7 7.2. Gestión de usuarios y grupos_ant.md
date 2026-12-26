# UT7. Administración básica de sistemas operativos

## 7.2. Gestión de usuarios y grupos

Un mismo equipo puede ser utilizado por varias personas. En un ordenador del aula, por ejemplo, trabajan alumnos de distintos grupos y también el profesor, pero no todos deben poder hacer lo mismo ni acceder a los mismos archivos. Para que esto sea posible, el sistema operativo necesita saber quién lo está utilizando en cada momento y qué se le permite hacer.

La **gestión de usuarios y grupos** es el conjunto de tareas que permiten crear, modificar y eliminar las cuentas con las que se accede al sistema, organizarlas en grupos y establecer la configuración de cada una. Es una de las tareas principales del administrador, ya que de ella dependen en gran medida la seguridad del equipo y la privacidad de los datos.

En los siguientes apartados estudiaremos qué son las cuentas y los grupos, cuáles crea el propio sistema operativo y cómo se administran en Windows y Ubuntu. Después veremos cómo se protegen mediante contraseñas y cómo se guarda y se prepara el entorno de trabajo de cada usuario.

### 7.2.1. Cuentas de usuario

Una **cuenta de usuario** es el conjunto de datos que el sistema operativo guarda sobre un usuario: su nombre, su contraseña, los grupos a los que pertenece, la ubicación de sus archivos personales y otros datos de configuración.

Cuando iniciamos sesión, el sistema comprueba nuestra identidad, normalmente mediante el nombre de usuario y la contraseña. Este proceso se denomina **autenticación**. A partir de ese momento, el sistema decide qué podemos hacer en función de los permisos y privilegios de nuestra cuenta, lo que se conoce como **autorización**.

#### Concepto e identificación de las cuentas (SID y UID)

Las personas utilizamos el nombre para referirnos a una cuenta, pero el sistema operativo trabaja internamente con un identificador único.

En Windows, este identificador se denomina **SID** (*Security Identifier*, identificador de seguridad). Es una cadena de números que se asigna a la cuenta cuando se crea y que tiene un aspecto similar a este:

~~~text
S-1-5-21-1004336348-1177238915-682003330-1001
~~~

La parte central identifica al equipo y el último número identifica a la cuenta dentro de ese equipo. Las cuentas que creamos nosotros reciben números a partir del 1000.

En Ubuntu, el identificador es un número entero denominado **UID** (*User Identifier*, identificador de usuario). Su valor permite distinguir el tipo de cuenta:

| UID                | Tipo de cuenta                                          |
| ------------------ | ------------------------------------------------------- |
| 0                  | `root`, el administrador del sistema.                   |
| Del 1 al 999       | Cuentas del sistema, utilizadas normalmente por servicios. |
| A partir del 1000  | Cuentas de las personas que utilizan el equipo.         |

Los permisos se asocian al identificador y no al nombre. Por eso podemos cambiar el nombre de una cuenta sin que pierda el acceso a sus archivos. En cambio, si eliminamos una cuenta de Windows y creamos otra con el mismo nombre, la nueva tendrá un SID diferente y no heredará los permisos de la anterior.

#### Tipos de cuentas en Windows

Las cuentas de Windows pueden clasificarse según dos criterios. El primero es **dónde se almacena la cuenta**:

- **Cuenta local:** se guarda en el propio equipo y solo sirve para iniciar sesión en él.
- **Cuenta de Microsoft:** está asociada a una dirección de correo electrónico y se gestiona a través de Internet. Permite utilizar servicios como OneDrive o Microsoft Store y sincronizar algunas preferencias entre varios equipos.
- **Cuenta de dominio:** se guarda en un servidor de la organización y permite iniciar sesión en los equipos que forman parte de su red. Es habitual en empresas y centros educativos.

El segundo criterio son **los privilegios de la cuenta**:

- **Administrador:** puede instalar programas, modificar la configuración del equipo y administrar las cuentas de los demás usuarios.
- **Usuario estándar:** puede utilizar las aplicaciones instaladas y cambiar su propia configuración, pero no realizar cambios que afecten al sistema o a otros usuarios.

#### Tipos de cuentas en Ubuntu

En Ubuntu podemos distinguir los siguientes tipos de cuentas:

- **Superusuario (`root`):** tiene control total sobre el sistema. En Ubuntu, esta cuenta existe, pero no tiene una contraseña establecida, por lo que no se puede iniciar sesión directamente con ella.
- **Usuario administrador:** es una cuenta normal que pertenece al grupo `sudo`, lo que le permite ejecutar órdenes con privilegios de administrador. El usuario que se crea durante la instalación es de este tipo.
- **Usuario estándar:** puede utilizar el sistema y gestionar sus propios archivos, pero no realizar tareas de administración.
- **Usuarios del sistema:** son cuentas que utilizan los servicios. No corresponden a ninguna persona y normalmente no permiten iniciar sesión.

#### Privilegios de administrador: UAC y `sudo`

Trabajar continuamente con todos los privilegios es peligroso: un error, o un programa malicioso, podría afectar a todo el sistema. Por este motivo, tanto Windows como Ubuntu hacen que incluso los administradores trabajen normalmente con privilegios limitados y los eleven solo cuando es necesario.

En Windows, esta función la realiza el **Control de cuentas de usuario** (*User Account Control*, **UAC**). Cuando un programa necesita privilegios de administrador, Windows muestra un aviso. Si hemos iniciado sesión con una cuenta de administrador, basta con confirmar la operación; si utilizamos una cuenta estándar, es necesario introducir las credenciales de un administrador. Para abrir una herramienta con privilegios se utiliza la opción **Ejecutar como administrador**.

En Ubuntu se utiliza el comando `sudo`, que ejecuta una orden con privilegios de administrador. El sistema solicita la contraseña del propio usuario, no la de `root`:

~~~bash
sudo apt update
~~~

También es posible cambiar de usuario dentro de la terminal con el comando `su`, que solicita la contraseña del usuario al que queremos cambiar:

~~~bash
su perico
~~~

Para volver al usuario anterior se escribe `exit`.

| Comando         | Descripción                                                    |
| --------------- | -------------------------------------------------------------- |
| `sudo comando`  | Ejecuta un comando con privilegios de administrador.           |
| `su usuario`    | Cambia al usuario indicado en la terminal actual.              |
| `exit`          | Cierra la sesión de ese usuario y vuelve al anterior.          |

### 7.2.2. Grupos de usuarios

Un **grupo** es un conjunto de usuarios que se administran de forma conjunta. Al igual que las cuentas, los grupos tienen un identificador interno: un SID en Windows y un número denominado **GID** (*Group Identifier*, identificador de grupo) en Ubuntu.

#### Finalidad de los grupos

Los grupos se utilizan para gestionar de una forma más eficiente los permisos de varios usuarios al mismo tiempo. En lugar de asignar los permisos a cada usuario, se asignan al grupo, y todos sus miembros los obtienen.

Por ejemplo, podríamos tener un directorio con apuntes de Sistemas Microinformáticos y Redes para los alumnos matriculados en ese ciclo. El grupo propietario del directorio sería `SMR`, del que formarían parte todos los alumnos del ciclo. Si el grupo propietario tiene permisos de lectura y ejecución, y el resto de los usuarios no tiene ninguno, solo esos alumnos podrán acceder a los apuntes:

![Directorio ApuntesSMR, cuyo grupo propietario es SMR](img/ut7_permisos_grupo.png)

Si un alumno nuevo se incorpora al ciclo, bastará con añadirlo al grupo `SMR`. Si lo abandona, se le quitará del grupo. En ninguno de los dos casos será necesario modificar los permisos del directorio.

Un usuario puede pertenecer a varios grupos y, en ese caso, dispone de los permisos asociados a todos ellos.

#### Grupo principal y grupos secundarios en Ubuntu

En Ubuntu, todos los usuarios deben pertenecer obligatoriamente a un grupo, que es su **grupo principal** o primario. Además, pueden pertenecer a otros grupos, que son sus **grupos secundarios**. Si al crear un usuario no se especifica un grupo principal, el sistema crea un grupo con el mismo nombre que el usuario y se lo asigna.

En un instante dado, cada usuario tiene un **grupo activo**, que determina el grupo propietario de los archivos y directorios que crea. Al iniciar sesión, el grupo activo es el grupo principal, pero el usuario puede cambiarlo por otro de los grupos a los que pertenece.

En la siguiente imagen, `manuel` es el usuario propietario de ambos directorios, pero el grupo propietario es distinto. El primer directorio se creó con el grupo `manuel` activo y el segundo, con el grupo `CAE_C` activo:

![Dos directorios del mismo usuario con diferente grupo propietario](img/ut7_grupo_activo.png)

Cambiar el grupo activo no hace que el usuario pierda los permisos de sus otros grupos. Solo influye en el grupo que se asigna a los nuevos archivos y directorios.

> [!NOTE]
> Utilizaremos el término **grupo activo** por ser más intuitivo, aunque técnicamente el término correcto es **grupo efectivo**.

En Windows no existe esta distinción en el trabajo habitual con cuentas locales: un usuario puede ser miembro de uno o varios grupos y obtiene los permisos de todos ellos.

### 7.2.3. Usuarios y grupos predeterminados y especiales del sistema

Después de instalar un sistema operativo ya existen en él varios usuarios y grupos que nosotros no hemos creado. Algunos sirven para administrar el equipo y otros los utilizan los servicios y el propio sistema.

Conviene conocerlos para no eliminarlos ni modificarlos por error, ya que el sistema podría dejar de funcionar correctamente.

#### Usuarios y grupos predeterminados y especiales en Windows

Durante la instalación, Windows crea varias **cuentas de usuario predeterminadas**:

| Cuenta               | Descripción                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| `Administrador`      | Cuenta de administración integrada en el sistema. Está deshabilitada de forma predeterminada.     |
| `Invitado`           | Cuenta para usuarios ocasionales, con privilegios muy limitados. También está deshabilitada.      |
| `DefaultAccount`     | Cuenta administrada por el sistema. Está deshabilitada.                                           |
| `WDAGUtilityAccount` | Cuenta que utiliza el sistema para determinadas funciones de seguridad.                          |

La cuenta `Administrador` no debe confundirse con la cuenta que creamos durante la instalación. Esta última es una cuenta distinta que pertenece al grupo `Administradores`.

También existen **grupos predeterminados**. Al añadir un usuario a uno de ellos, obtiene los privilegios que ese grupo tiene asignados:

| Grupo                                | Descripción                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------------- |
| `Administradores`                    | Sus miembros tienen control total sobre el equipo.                                |
| `Usuarios`                           | Sus miembros pueden realizar las tareas habituales. Incluye las cuentas estándar. |
| `Invitados`                          | Sus miembros disponen de un acceso muy limitado.                                  |
| `Operadores de copia de seguridad`   | Pueden copiar y restaurar archivos aunque no tengan permisos sobre ellos.         |
| `Usuarios de escritorio remoto`      | Pueden iniciar sesión en el equipo de forma remota.                               |

Por último, Windows utiliza **identidades especiales**, que no se administran como el resto de las cuentas y los grupos. No podemos iniciar sesión con ellas ni modificar sus miembros, pero aparecen con frecuencia al consultar los permisos de un archivo o el propietario de un proceso:

| Identidad                  | Descripción                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------- |
| `SYSTEM`                   | Cuenta que utilizan el sistema operativo y muchos servicios. Tiene privilegios muy elevados. |
| `Servicio local`           | Cuenta con privilegios reducidos para servicios que trabajan en el propio equipo.       |
| `Servicio de red`          | Cuenta con privilegios reducidos para servicios que necesitan acceder a la red.         |
| `Todos`                    | Representa a cualquier usuario.                                                         |
| `Usuarios autentificados`  | Representa a los usuarios que han demostrado su identidad al sistema.                   |

#### Usuarios y grupos predeterminados y especiales en Ubuntu

En Ubuntu, el usuario especial más importante es `root`, cuyo UID es 0. Junto a él existen numerosos **usuarios del sistema**, asociados a servicios y programas:

| Usuario    | Descripción                                                               |
| ---------- | ------------------------------------------------------------------------- |
| `root`     | Superusuario o administrador del sistema.                                 |
| `daemon`   | Usuario empleado por algunos servicios del sistema.                       |
| `www-data` | Usuario que utilizan los servidores web, como Apache.                     |
| `lp`       | Usuario relacionado con el sistema de impresión.                          |
| `nobody`   | Usuario sin privilegios sobre los archivos del sistema.                   |

El uso de estas cuentas mejora la seguridad. Si un atacante consigue controlar un servicio, solo obtendrá los permisos de la cuenta con la que se ejecuta, y no el control de todo el equipo.

La mayoría de los usuarios del sistema tienen asignado `/usr/sbin/nologin` como intérprete de comandos, por lo que no pueden iniciar sesión. También puede aparecer `/bin/false` con la misma finalidad.

Entre los **grupos predeterminados** se encuentran los siguientes:

| Grupo      | Descripción                                                              |
| ---------- | ------------------------------------------------------------------------ |
| `root`     | Grupo principal del superusuario.                                        |
| `sudo`     | Sus miembros pueden utilizar `sudo` para realizar tareas de administración. |
| `adm`      | Sus miembros pueden consultar muchos de los registros del sistema.       |
| `lpadmin`  | Sus miembros pueden administrar las impresoras.                          |
| `users`    | Grupo general al que se añaden los usuarios normales.                    |

### 7.2.4. Administración de usuarios y grupos en Windows

Windows permite administrar los usuarios y los grupos desde el entorno gráfico y desde la línea de comandos. En ambos casos se necesitan privilegios de administrador para modificar las cuentas de otros usuarios.

#### Mediante el entorno gráfico

Windows dispone de dos herramientas gráficas principales, cada una con un nivel de detalle diferente.

##### Configuración de Windows

La aplicación **Configuración** es la opción más sencilla. En Windows 11, las cuentas se administran desde:

**Configuración → Cuentas → Otros usuarios**

Desde esta pantalla podemos agregar una cuenta, cambiar su tipo entre administrador y usuario estándar, o quitarla. Al agregarla, Windows propone utilizar una cuenta de Microsoft. Para crear una cuenta local es necesario seleccionar la opción **Agregar un usuario sin cuenta de Microsoft**.

> [!WARNING]
> Al quitar una cuenta desde **Configuración**, también se eliminan del equipo los datos de ese usuario. Antes de hacerlo, debemos copiar los archivos que se quieran conservar.

##### Usuarios y grupos locales

La consola **Usuarios y grupos locales** ofrece un control más completo. Se abre ejecutando `lusrmgr.msc` y también se encuentra dentro de **Administración de equipos**. No está disponible en las ediciones Home de Windows.

Esta herramienta organiza la información en dos carpetas, **Usuarios** y **Grupos**, y permite realizar las siguientes operaciones:

- Crear, cambiar de nombre y eliminar usuarios y grupos.
- Establecer la contraseña de un usuario.
- Obligar a un usuario a cambiar la contraseña en el siguiente inicio de sesión.
- Impedir que un usuario cambie su contraseña o que esta caduque.
- Deshabilitar una cuenta o desbloquear una cuenta bloqueada.
- Añadir usuarios a un grupo o quitarlos de él.

Cuando un usuario va a dejar de utilizar el equipo durante un tiempo, es preferible **deshabilitar** su cuenta en lugar de eliminarla. De esta forma no puede iniciar sesión, pero se conservan su configuración, sus archivos y sus permisos.

#### Mediante la línea de comandos

Desde el Símbolo del sistema podemos administrar los usuarios con el comando `net user` y los grupos con `net localgroup`. Para realizar cambios, es necesario abrirlo como administrador.

##### Comandos para administrar usuarios

| Comando                              | Descripción                                              |
| ------------------------------------ | -------------------------------------------------------- |
| `whoami`                             | Muestra el usuario con el que hemos iniciado sesión.     |
| `whoami /user`                       | Muestra, además, el SID del usuario.                     |
| `net user`                           | Muestra los usuarios del equipo.                         |
| `net user usuario`                   | Muestra la información de un usuario.                    |
| `net user usuario * /add`            | Crea un usuario y solicita su contraseña.                |
| `net user usuario *`                 | Cambia la contraseña de un usuario.                      |
| `net user usuario /active:no`        | Deshabilita la cuenta de un usuario.                     |
| `net user usuario /active:yes`       | Habilita la cuenta de un usuario.                        |
| `net user usuario /delete`           | Elimina la cuenta de un usuario.                         |

El asterisco hace que el sistema solicite la contraseña sin mostrarla en pantalla. También se puede escribir la contraseña en su lugar, pero entonces quedaría visible para cualquiera que estuviera mirando la pantalla.

##### Comandos para administrar grupos

| Comando                                  | Descripción                               |
| ---------------------------------------- | ----------------------------------------- |
| `net localgroup`                         | Muestra los grupos del equipo.            |
| `net localgroup grupo`                   | Muestra los miembros de un grupo.         |
| `net localgroup grupo /add`              | Crea un grupo.                            |
| `net localgroup grupo usuario /add`      | Añade un usuario a un grupo.              |
| `net localgroup grupo usuario /delete`   | Quita un usuario de un grupo.             |
| `net localgroup grupo /delete`           | Elimina un grupo.                         |

Supongamos que se incorpora al aula una alumna llamada Ana. Con los siguientes comandos creamos su cuenta, creamos el grupo `SMR`, añadimos a Ana a dicho grupo y comprobamos el resultado:

~~~bat
net user ana * /add
net localgroup SMR /add
net localgroup SMR ana /add
net localgroup SMR
~~~

El usuario creado mediante `net user` es un usuario estándar, ya que se incluye automáticamente en el grupo `Usuarios`. Para convertirlo en administrador habría que añadirlo al grupo `Administradores`:

~~~bat
net localgroup Administradores ana /add
~~~

Si después eliminamos la cuenta con `net user ana /delete`, su carpeta personal no se borra del disco.

### 7.2.5. Administración de usuarios y grupos en Ubuntu

En Ubuntu también es posible administrar los usuarios desde el entorno gráfico. Sin embargo, la terminal ofrece muchas más posibilidades, especialmente para trabajar con grupos.

#### Mediante el entorno gráfico

Los usuarios se administran desde la aplicación **Configuración**. En Ubuntu 24.04, la ruta es:

**Configuración → Sistema → Usuarios**

Para realizar cambios es necesario pulsar **Desbloquear** e introducir la contraseña de un administrador. Desde esta ventana podemos crear y eliminar usuarios, cambiar su contraseña y decidir si una cuenta es de administrador o estándar. Al crear una cuenta, podemos establecer la contraseña en ese momento o dejar que el usuario la elija la primera vez que inicie sesión.

Esta herramienta no permite crear grupos ni asignar usuarios a ellos. Para realizar estas operaciones utilizaremos la terminal.

#### Archivos de configuración de usuarios y grupos

Ubuntu almacena la información de los usuarios y los grupos en archivos de texto que se encuentran en el directorio `/etc`:

| Archivo       | Contenido                                                       |
| ------------- | --------------------------------------------------------------- |
| `/etc/passwd` | Información sobre los usuarios.                                 |
| `/etc/shadow` | Contraseñas cifradas de los usuarios y datos sobre su caducidad. |
| `/etc/group`  | Información sobre los grupos y sus miembros.                    |

En los tres archivos, cada línea contiene los datos de un usuario o de un grupo, repartidos en campos separados por el símbolo `:`.

> [!IMPORTANT]
> Estos archivos no deben modificarse directamente, ya que un error podría impedir el acceso al sistema. Para administrar usuarios y grupos se deben utilizar los comandos apropiados.

##### El archivo `/etc/passwd`

Cualquier usuario puede consultar este archivo, pero solo el administrador puede modificarlo. Para ver su contenido podemos utilizar el comando `cat /etc/passwd`. Tomemos como ejemplo la siguiente línea:

![Línea del archivo /etc/passwd correspondiente al usuario perico](img/ut7_etc_passwd.png)

El significado de cada campo es el siguiente:

| Campo | Ejemplo                 | Significado                                                                    |
| ----- | ----------------------- | ------------------------------------------------------------------------------ |
| 1     | `perico`                | Nombre de usuario con el que se inicia sesión (*login*).                       |
| 2     | `x`                     | Indica que la contraseña se almacena en el archivo `/etc/shadow`.              |
| 3     | `1001`                  | Identificador del usuario (UID).                                               |
| 4     | `1002`                  | Identificador de su grupo principal (GID).                                     |
| 5     | `Perico de los Palotes` | Comentario. Normalmente se utiliza para el nombre real del usuario.            |
| 6     | `/home/periquito`       | Directorio personal del usuario.                                               |
| 7     | `/bin/bash`             | Intérprete de comandos (*shell*) que utilizará en la terminal.                 |

Como podemos observar, el nombre del directorio personal no tiene por qué coincidir con el nombre del usuario, aunque es lo habitual.

##### El archivo `/etc/group`

Este archivo también puede ser consultado por cualquier usuario. En la siguiente imagen aparecen varios grupos:

![Contenido del archivo /etc/group](img/ut7_etc_group.png)

Tomando como ejemplo el grupo `CAE_C`, los campos son los siguientes:

| Campo | Ejemplo              | Significado                                                          |
| ----- | -------------------- | -------------------------------------------------------------------- |
| 1     | `CAE_C`              | Nombre del grupo.                                                    |
| 2     | `x`                  | Contraseña del grupo. Nosotros no utilizaremos contraseñas de grupo. |
| 3     | `1003`               | Identificador del grupo (GID).                                       |
| 4     | `perico,manuel,juan` | Usuarios que tienen este grupo como grupo secundario.                |

El cuarto campo no muestra los usuarios que tienen ese grupo como principal. Para conocer el grupo principal de un usuario debemos consultar el cuarto campo de `/etc/passwd`, que contiene su GID, y buscar después ese número en `/etc/group`:

![GID del grupo principal de cada usuario en el archivo /etc/passwd](img/ut7_gid_principal.png)

Por ejemplo, el GID del grupo principal de `perico` es 1002. Si buscamos ese número en `/etc/group`, vemos que corresponde al grupo `Alumno`, aunque `perico` no aparezca en la lista de miembros de ese grupo.

##### El archivo `/etc/shadow`

Las contraseñas se almacenan cifradas en el archivo `/etc/shadow`, que no puede ser consultado por los usuarios normales. En la siguiente imagen se ha ocultado parte de la contraseña cifrada:

![Línea del archivo /etc/shadow correspondiente al usuario perico](img/ut7_etc_shadow.png)

El primer campo contiene el nombre del usuario y el segundo, su contraseña cifrada. El resto de los campos están relacionados con la caducidad de la contraseña, que veremos en el apartado 7.2.6.

A partir de la contraseña cifrada no es posible obtener directamente la original. Cuando un usuario inicia sesión, el sistema cifra la contraseña introducida y la compara con la almacenada. Si coinciden, la contraseña es correcta.

Cuando el segundo campo comienza por `!`, la contraseña está bloqueada y no se puede utilizar para iniciar sesión.

#### Mediante la línea de comandos

Crear, modificar y eliminar usuarios y grupos son tareas reservadas al administrador, por lo que los comandos correspondientes deben ir precedidos de `sudo`. En cambio, cualquier usuario puede consultar información con los comandos `id` y `groups`.

##### Consulta de usuarios y grupos

| Comando          | Descripción                                                              |
| ---------------- | ------------------------------------------------------------------------ |
| `id usuario`     | Muestra el UID del usuario, el GID de su grupo principal y sus grupos.   |
| `groups usuario` | Muestra los nombres de los grupos a los que pertenece el usuario.        |

Si no se indica ningún usuario, ambos comandos muestran la información del usuario actual.

##### Administración de grupos

| Comando                                     | Descripción                                 |
| ------------------------------------------- | ------------------------------------------- |
| `sudo addgroup grupo`                       | Crea un grupo.                              |
| `sudo groupmod -n nuevo_nombre grupo`       | Cambia el nombre de un grupo.               |
| `sudo groupmod -g nuevo_gid grupo`          | Cambia el GID de un grupo.                  |
| `sudo delgroup grupo`                       | Elimina un grupo.                           |

En el siguiente ejemplo creamos el grupo `smr1`, cambiamos su GID por 1009, le cambiamos el nombre por `informaticos` y, finalmente, lo eliminamos:

~~~bash
sudo addgroup smr1
sudo groupmod -g 1009 smr1
sudo groupmod -n informaticos smr1
sudo delgroup informaticos
~~~

No se puede eliminar un grupo mientras sea el grupo principal de algún usuario. Antes habría que asignar otro grupo principal a ese usuario o eliminarlo.

> [!NOTE]
> El comando `addgroup` no admite, de forma predeterminada, nombres con letras mayúsculas. Los grupos `SMR`, `CAE_C` y `Alumno` que aparecen en las imágenes se crearon con el comando `groupadd`, que sí las admite: `sudo groupadd SMR`.

Una vez creado el grupo `SMR`, aparece una nueva línea en el archivo `/etc/group`:

![Línea del grupo SMR en el archivo /etc/group](img/ut7_grupo_smr.png)

##### Creación de usuarios

Para crear un usuario se utiliza el comando `adduser`:

~~~bash
sudo adduser ana
~~~

El comando solicita la contraseña y algunos datos opcionales, como el nombre completo. Además, crea el grupo `ana` y lo asigna como grupo principal, y crea el directorio personal `/home/ana`.

Si queremos modificar este comportamiento, podemos utilizar las siguientes opciones:

| Opción                   | Descripción                                                             |
| ------------------------ | ----------------------------------------------------------------------- |
| `--ingroup grupo`        | Asigna como grupo principal un grupo que ya existe.                     |
| `--gid gid`              | Igual que la anterior, pero indicando el GID del grupo.                 |
| `--home directorio`      | Establece la ruta del directorio personal.                              |
| `--no-create-home`       | No crea el directorio personal.                                         |
| `--shell shell`          | Establece el intérprete de comandos.                                    |
| `--comment "texto"`      | Establece el comentario, normalmente el nombre completo del usuario.    |

En el siguiente ejemplo creamos el usuario `albmonte`, cuyo nombre completo es Alberto Montes. Su grupo principal es `SMR`, su directorio personal es `/home/amontes` y su intérprete de comandos es `/bin/sh`:

~~~bash
sudo adduser --ingroup SMR --home /home/amontes --shell /bin/sh --comment "Alberto Montes" albmonte
~~~

La línea correspondiente de `/etc/passwd` será similar a la siguiente. El grupo `SMR` tiene el GID 1008:

![Usuario albmonte en el archivo /etc/passwd](img/ut7_usermod_1.png)

##### Modificación de usuarios

El comando `usermod` permite modificar los datos de un usuario que ya existe:

| Opción              | Descripción                                                               |
| ------------------- | ------------------------------------------------------------------------- |
| `-l nuevo_nombre`   | Cambia el nombre de usuario (*login*).                                    |
| `-u uid`            | Cambia el UID del usuario.                                                |
| `-g grupo`          | Cambia el grupo principal. El grupo debe existir.                         |
| `-c "comentario"`   | Cambia el comentario.                                                     |
| `-d directorio`     | Asigna otro directorio personal.                                          |
| `-d directorio -m`  | Asigna otro directorio personal y traslada a él el contenido del anterior. |
| `-s shell`          | Cambia el intérprete de comandos.                                         |

Por ejemplo, podemos completar el nombre de Alberto con su segundo apellido:

~~~bash
sudo usermod -c "Alberto Montes Galo" albmonte
~~~

![Usuario albmonte después de cambiar el comentario](img/ut7_usermod_2.png)

También podemos utilizar varias opciones a la vez. Con el siguiente comando cambiamos su grupo principal por `Alumno`, cuyo GID es 1002, y trasladamos su directorio personal a `/home/alberto`:

~~~bash
sudo usermod -g Alumno -d /home/alberto -m albmonte
~~~

![Usuario albmonte después de cambiar el grupo principal y el directorio personal](img/ut7_usermod_3.png)

En el archivo `/etc/group` podemos comprobar que el GID 1002 corresponde al grupo `Alumno`. Como es su grupo principal, `albmonte` no aparece en la lista de miembros:

![Archivo /etc/group con los grupos Alumno y SMR](img/ut7_etc_group_final.png)

Si utilizamos la opción `-d` sin `-m`, el comando no crea el nuevo directorio ni avisa de que no existe. Por tanto, un usuario puede tener asignado un directorio personal que no exista en el disco.

##### Pertenencia a grupos y cambio del grupo activo

Los siguientes comandos permiten añadir y quitar usuarios de los grupos secundarios, así como cambiar el grupo activo:

| Comando                          | Descripción                                                         |
| -------------------------------- | ------------------------------------------------------------------- |
| `sudo usermod -aG grupo usuario` | Añade el usuario a un grupo secundario.                             |
| `sudo usermod -G grupo usuario`  | Sustituye todos los grupos secundarios del usuario por el indicado. |
| `sudo deluser usuario grupo`     | Quita al usuario de un grupo secundario.                            |
| `newgrp grupo`                   | Cambia el grupo activo del usuario actual.                          |

Por ejemplo, para añadir a la usuaria `catalina` al grupo `Alumno` y quitarla después de él, escribiremos:

~~~bash
sudo usermod -aG Alumno catalina
sudo deluser catalina Alumno
~~~

> [!WARNING]
> No debemos olvidar la opción `-a` al añadir un usuario a un grupo. Si utilizamos solo `-G`, el usuario dejará de pertenecer a sus demás grupos secundarios. Si entre ellos está `sudo`, perderá sus privilegios de administrador.

También hay que prestar atención a las mayúsculas: `-g` se refiere al grupo principal y `-G`, a los grupos secundarios.

Cuando añadimos un usuario a un grupo, el cambio se aplica la próxima vez que inicia sesión.

El comando `newgrp` no necesita `sudo`, ya que cada usuario puede cambiar su propio grupo activo. En el siguiente ejemplo, el directorio `Videos2` tendrá como grupo propietario `CAE_C`:

~~~bash
newgrp CAE_C
mkdir Videos2
exit
~~~

El cambio solo afecta a la terminal en la que se ejecuta. Con `exit` se recupera el grupo activo anterior.

##### Bloqueo y desbloqueo de usuarios

Si queremos impedir temporalmente el acceso de un usuario sin eliminar su cuenta, podemos bloquear su contraseña:

| Comando                   | Descripción                            |
| ------------------------- | -------------------------------------- |
| `sudo usermod -L usuario` | Bloquea la contraseña de un usuario.   |
| `sudo usermod -U usuario` | Desbloquea la contraseña de un usuario. |

##### Eliminación de usuarios

Para eliminar un usuario se utiliza el comando `deluser`:

| Comando                                   | Descripción                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| `sudo deluser usuario`                    | Elimina el usuario, pero conserva su directorio personal.                |
| `sudo deluser --remove-home usuario`      | Elimina el usuario y su directorio personal.                             |
| `sudo deluser --remove-all-files usuario` | Elimina el usuario, su directorio personal y sus archivos de otras ubicaciones. |

Las dos últimas opciones deben utilizarse con precaución, ya que los archivos eliminados no se pueden recuperar fácilmente.

La opción `--remove-all-files` no busca en algunos directorios del sistema, como `/etc`, `/tmp`, `/usr` o `/var`, por lo que podrían quedar en ellos archivos del usuario eliminado.

##### Cambio de propietario y de grupo de archivos y directorios

Cada archivo tiene un usuario propietario y un grupo propietario. El administrador puede cambiarlos con los siguientes comandos:

| Comando                              | Descripción                                             |
| ------------------------------------ | ------------------------------------------------------- |
| `sudo chown usuario archivo`         | Cambia el usuario propietario.                          |
| `sudo chown usuario:grupo archivo`   | Cambia el usuario y el grupo propietarios.              |
| `sudo chgrp grupo archivo`           | Cambia el grupo propietario.                            |

Con la opción `-R`, el cambio se aplica también a todo el contenido de un directorio. Por ejemplo, para que el directorio `ApuntesSMR` y todo su contenido pertenezcan al grupo `SMR`:

~~~bash
sudo chgrp -R SMR ApuntesSMR
~~~

### 7.2.6. Contraseñas

La contraseña es el método más habitual para demostrar la identidad de un usuario. Si alguien consigue nuestra contraseña, podrá acceder al sistema con nuestra cuenta y con todos nuestros permisos. Por ello, es importante elegirla bien y que el administrador establezca unas normas adecuadas.

#### Características de una contraseña segura

Una contraseña segura debe ser difícil de adivinar tanto para una persona como para un programa que pruebe millones de combinaciones. Para conseguirlo, debe cumplir las siguientes condiciones:

- **Ser larga.** La longitud es el factor más importante. Conviene utilizar 12 caracteres o más.
- **Combinar distintos tipos de caracteres:** letras mayúsculas y minúsculas, números y símbolos.
- **No contener información personal**, como el nombre, la fecha de nacimiento o el número de teléfono.
- **No utilizar palabras comunes ni secuencias sencillas**, como `123456` o `qwerty`.
- **Ser diferente en cada servicio.** Así, si se descubre una contraseña, las demás cuentas seguirán protegidas.

Una forma sencilla de crear contraseñas largas y fáciles de recordar es utilizar una frase formada por varias palabras sin relación entre sí. Cuando tenemos muchas contraseñas, podemos utilizar un **gestor de contraseñas**, que las guarda cifradas.

Además, las contraseñas no deben compartirse ni anotarse en lugares visibles, y deben cambiarse si se sospecha que otra persona las conoce.

#### Directivas de contraseñas y de bloqueo de cuentas en Windows

Windows permite establecer las normas que deben cumplir las contraseñas de las cuentas locales mediante la herramienta **Directiva de seguridad local**. Se abre ejecutando `secpol.msc` y no está disponible en las ediciones Home. Las normas se encuentran en el apartado **Directivas de cuenta**.

La **directiva de contraseñas** incluye, entre otras, las siguientes opciones:

| Opción                                                          | Descripción                                                              |
| --------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Longitud mínima de la contraseña                                | Número mínimo de caracteres.                                             |
| La contraseña debe cumplir los requisitos de complejidad        | Obliga a combinar distintos tipos de caracteres.                         |
| Vigencia máxima de la contraseña                                | Días que pueden transcurrir hasta que sea obligatorio cambiarla.         |
| Vigencia mínima de la contraseña                                | Días que deben transcurrir antes de poder cambiarla de nuevo.            |
| Exigir historial de contraseñas                                 | Impide volver a utilizar las últimas contraseñas.                        |

La **directiva de bloqueo de cuenta** protege frente a los intentos de adivinar una contraseña. Sus opciones principales son:

| Opción                                         | Descripción                                                                    |
| ---------------------------------------------- | ------------------------------------------------------------------------------ |
| Umbral de bloqueo de cuenta                    | Número de intentos fallidos que provocan el bloqueo. El valor 0 lo desactiva.  |
| Duración del bloqueo de cuenta                 | Minutos que la cuenta permanece bloqueada.                                     |
| Restablecer el bloqueo de cuenta después de    | Minutos que deben transcurrir para que el contador de intentos vuelva a cero.  |

En las instalaciones nuevas de Windows 11, una cuenta se bloquea durante 10 minutos después de 10 intentos fallidos.

Desde el Símbolo del sistema, el comando `net accounts` muestra los valores actuales de estas directivas. También permite modificarlas. Por ejemplo, con el siguiente comando se establece una longitud mínima de 12 caracteres:

~~~bat
net accounts /minpwlen:12
~~~

#### Gestión y caducidad de contraseñas en Ubuntu

En Ubuntu, las contraseñas se gestionan con el comando `passwd`. Cualquier usuario puede cambiar la suya, para lo que debe introducir primero la contraseña actual. El administrador puede cambiar la de otro usuario sin conocer la anterior.

La **caducidad** de las contraseñas se gestiona con el comando `chage`, que permite obligar a los usuarios a cambiarlas cada cierto tiempo:

| Comando                          | Descripción                                                               |
| -------------------------------- | ------------------------------------------------------------------------- |
| `passwd`                         | Cambia la contraseña del usuario actual.                                  |
| `sudo passwd usuario`            | Establece o cambia la contraseña de otro usuario.                         |
| `sudo passwd -e usuario`         | Obliga al usuario a cambiar la contraseña en el siguiente inicio de sesión. |
| `sudo chage -l usuario`          | Muestra los datos de caducidad de la contraseña.                          |
| `sudo chage -M días usuario`     | Establece los días de validez de la contraseña.                           |
| `sudo chage -W días usuario`     | Establece con cuántos días de antelación se avisa al usuario.             |

Por ejemplo, para que la contraseña de `ana` caduque a los 90 días y el sistema la avise 10 días antes, escribiremos:

~~~bash
sudo chage -M 90 -W 10 ana
~~~

De forma predeterminada, las contraseñas de Ubuntu no caducan.

### 7.2.7. Perfiles de usuario

Cuando dos personas utilizan el mismo equipo con cuentas diferentes, cada una encuentra su propio fondo de escritorio, sus documentos y la configuración de sus aplicaciones. Esto es posible gracias a los perfiles de usuario.

#### Concepto y contenido de un perfil

Un **perfil de usuario** es el conjunto de archivos, carpetas y opciones de configuración que forman el entorno de trabajo de un usuario. Normalmente se crea la primera vez que el usuario inicia sesión en el equipo.

No debemos confundir la cuenta con el perfil. La **cuenta** identifica al usuario y determina qué puede hacer; el **perfil** contiene sus archivos y sus preferencias.

Un perfil suele contener:

- Las carpetas personales del usuario, como Escritorio, Documentos, Descargas o Imágenes.
- La configuración del escritorio, como el fondo, el tema o los accesos directos.
- La configuración de las aplicaciones que utiliza.
- Archivos temporales y otros datos que guardan los programas.

#### Tipos de perfiles: locales, móviles, obligatorios y temporales

Los perfiles se clasifican según el lugar en el que se almacenan y según si se conservan los cambios que realiza el usuario. En Windows podemos distinguir cuatro tipos:

| Tipo de perfil  | Dónde se almacena                          | ¿Se conservan los cambios?                                      |
| --------------- | ------------------------------------------ | --------------------------------------------------------------- |
| **Local**       | En el disco del propio equipo.             | Sí, pero solo en ese equipo.                                    |
| **Móvil**       | En un servidor de la red.                  | Sí, y están disponibles en los demás equipos de la red.         |
| **Obligatorio** | Normalmente, en un servidor de la red.     | No. Se descartan al cerrar la sesión.                           |
| **Temporal**    | En el equipo, mientras dura la sesión.     | No. El perfil se elimina al cerrar la sesión.                   |

El **perfil local** es el que se utiliza habitualmente en un equipo independiente. Si el mismo usuario trabaja en dos equipos, tendrá un perfil diferente en cada uno.

El **perfil móvil** permite que el usuario encuentre el mismo entorno en cualquier equipo de la red. Al iniciar sesión, el perfil se copia desde el servidor al equipo, y al cerrarla se guardan en el servidor los cambios realizados. Su principal inconveniente es que, si el perfil ocupa mucho espacio, el inicio y el cierre de sesión pueden ser lentos.

El **perfil obligatorio** lo prepara el administrador y los usuarios no pueden modificarlo de forma permanente. Resulta útil en aulas, bibliotecas o puntos de información, donde interesa que el entorno sea siempre el mismo.

El **perfil temporal** lo crea Windows cuando se produce un error y no puede cargar el perfil del usuario. Si aparece un aviso de este tipo, no debemos guardar archivos en las carpetas personales, ya que se perderán al cerrar la sesión.

Los perfiles móviles y obligatorios se utilizan normalmente en redes con un servidor y un dominio. En este módulo trabajaremos con perfiles locales.

#### Perfiles de usuario en Windows

Windows almacena los perfiles locales en el directorio `C:\Users`, que el Explorador de archivos muestra con el nombre **Usuarios**. En él hay una carpeta por cada usuario que ha iniciado sesión en el equipo. La variable de entorno `USERPROFILE` contiene la ruta del perfil del usuario actual.

Dentro de cada perfil, además de las carpetas personales, se encuentran dos elementos ocultos importantes:

- **`NTUSER.DAT`:** archivo que contiene la configuración personal del usuario en el Registro de Windows. Se carga cada vez que inicia sesión.
- **`AppData`:** carpeta en la que las aplicaciones guardan su configuración y sus datos.

La carpeta `AppData` se divide, a su vez, en tres carpetas:

| Carpeta    | Contenido                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------- |
| `Roaming`  | Datos que acompañan al usuario si utiliza un perfil móvil.                                         |
| `Local`    | Datos propios de ese equipo, como los archivos temporales.                                         |
| `LocalLow` | Datos de aplicaciones que se ejecutan con privilegios muy reducidos.                               |

Para consultar los perfiles existentes, conocer su tamaño o eliminarlos, se utiliza la ventana **Perfiles de usuario**. Podemos acceder a ella ejecutando `sysdm.cpl` y seleccionando **Opciones avanzadas → Perfiles de usuario → Configuración**.

> [!IMPORTANT]
> Para eliminar un perfil no basta con borrar su carpeta desde el Explorador de archivos, ya que el Registro seguiría conteniendo una referencia a ella. Se debe utilizar la ventana **Perfiles de usuario**.

#### El directorio personal en Ubuntu

En Ubuntu, el perfil del usuario se encuentra en su **directorio personal**, situado normalmente en `/home`. Por ejemplo, el directorio personal de `ana` es `/home/ana`. El del usuario `root` es una excepción, ya que se encuentra en `/root`.

En el directorio personal se guardan tanto los documentos del usuario como su configuración. Los archivos de configuración están **ocultos**, para lo que su nombre comienza por un punto. Se pueden mostrar con el comando `ls -a`.

| Archivo o directorio | Contenido                                                                      |
| -------------------- | ------------------------------------------------------------------------------ |
| `.bashrc`            | Configuración de las terminales Bash del usuario.                              |
| `.profile`           | Configuración que se aplica al iniciar sesión.                                 |
| `.config`            | Configuración de las aplicaciones y del escritorio.                            |
| `.local/share`       | Datos de las aplicaciones del usuario.                                         |
| `.cache`             | Archivos temporales de las aplicaciones. Pueden volver a generarse.            |

Si copiamos el directorio personal completo, incluidos los archivos ocultos, estaremos guardando tanto los documentos como la configuración del usuario.

Ubuntu no utiliza los perfiles móviles de Windows, pero puede obtenerse un resultado parecido almacenando los directorios personales en un servidor de la red.

### 7.2.8. Plantillas

Supongamos que tenemos que crear las cuentas de los treinta alumnos de un grupo y queremos que todos encuentren en su perfil los mismos archivos y la misma configuración inicial. Hacerlo manualmente en cada cuenta sería lento y podríamos cometer errores.

Para evitarlo se utilizan las **plantillas**. Una plantilla es un modelo que contiene los archivos y la configuración inicial que recibirán los nuevos usuarios. Al crear un perfil, el sistema copia en él el contenido de la plantilla. A partir de ese momento, cada usuario puede modificar su copia sin afectar a los demás.

Los cambios que realicemos en la plantilla solo afectan a los perfiles que se creen después. Los perfiles que ya existen no se modifican.

#### El perfil predeterminado en Windows

En Windows, la plantilla es el **perfil predeterminado**, que se encuentra en la carpeta oculta `C:\Users\Default`. Cuando un usuario inicia sesión por primera vez, Windows crea su perfil a partir de esta carpeta.

Por ejemplo, si un administrador copia un documento con las normas del aula en `C:\Users\Default\Documents`, todos los usuarios que inicien sesión por primera vez a partir de ese momento encontrarán una copia en su carpeta Documentos.

Este método es adecuado para añadir archivos. Para incluir en la plantilla la configuración completa del escritorio, Microsoft proporciona una herramienta de preparación del sistema denominada **Sysprep**, que se utiliza sobre todo cuando hay que instalar muchos equipos iguales.

En las redes con dominio también es habitual utilizar **cuentas de plantilla**. Son cuentas deshabilitadas que ya tienen configurados los grupos y otras propiedades, y que el administrador copia para crear las nuevas cuentas.

#### El directorio `/etc/skel` en Ubuntu

En Ubuntu, la plantilla es el directorio `/etc/skel`, cuyo nombre procede de *skeleton* (esqueleto). Al crear un usuario con `adduser`, su contenido se copia en el nuevo directorio personal.

Inicialmente contiene archivos ocultos como `.bashrc`, `.profile` y `.bash_logout`. El administrador puede añadir otros archivos y directorios. En el siguiente ejemplo añadimos un directorio y un documento a la plantilla, y creamos después un usuario para comprobar que los ha recibido:

~~~bash
sudo mkdir /etc/skel/Practicas
sudo cp normas.txt /etc/skel/
sudo adduser martin
sudo ls -a /home/martin
~~~

El directorio `Practicas` y el archivo `normas.txt` aparecerán en el directorio personal de `martin`, y este usuario será su propietario.

### 7.2.9. Configuración del entorno personal y de las preferencias de escritorio

En la UT4 vimos cómo personalizar el fondo, el tema, la barra de tareas, el Dock y otros elementos del entorno de trabajo. Ahora que conocemos los perfiles, podemos comprender dónde se guardan esas preferencias y por qué cada usuario tiene las suyas.

#### Configuración por usuario y configuración común a todos los usuarios

Las opciones de configuración de un sistema pueden tener dos ámbitos:

- **Configuración por usuario:** se guarda en su perfil y solo le afecta a él. Cada usuario puede modificar la suya sin necesidad de privilegios de administrador.
- **Configuración común:** se guarda en ubicaciones del sistema y afecta a todos los usuarios. Solo puede modificarla un administrador.

Por ejemplo, el fondo de escritorio pertenece a la configuración del usuario, mientras que la hora del sistema es común a todos.

Cuando una misma opción puede establecerse en los dos ámbitos, la configuración común suele actuar como valor inicial y la del usuario tiene preferencia sobre ella. No obstante, el administrador puede imponer algunas opciones para que los usuarios no puedan cambiarlas.

#### Entorno personal y escritorio en Windows

En Windows, las preferencias del usuario se guardan principalmente en el archivo `NTUSER.DAT` y en la carpeta `AppData` de su perfil. Se modifican desde la aplicación **Configuración**, sobre todo en el apartado **Personalización**.

Algunos elementos del entorno tienen una ubicación para cada usuario y otra común a todos:

| Elemento                             | Para el usuario actual                    | Para todos los usuarios                    |
| ------------------------------------ | ----------------------------------------- | ------------------------------------------ |
| Iconos del escritorio                | `%USERPROFILE%\Desktop`                   | `C:\Users\Public\Desktop`                  |
| Programas que se inician con la sesión | Carpeta que se abre con `shell:startup` | Carpeta que se abre con `shell:common startup` |
| Variables de entorno                 | Variables de usuario                      | Variables del sistema                      |

Por ejemplo, si un administrador coloca un acceso directo en `C:\Users\Public\Desktop`, aparecerá en el escritorio de todos los usuarios. Las carpetas de inicio se pueden abrir escribiendo su nombre en la ventana **Ejecutar** (**Windows + R**).

Si el usuario tiene activada la copia de seguridad de carpetas en OneDrive, su escritorio puede encontrarse dentro de la carpeta de OneDrive de su perfil.

Para imponer opciones a los usuarios, el administrador puede utilizar el **Editor de directivas de grupo local** (`gpedit.msc`), que no está disponible en las ediciones Home. Permite, por ejemplo, establecer un fondo de escritorio o impedir el acceso al Panel de control.

#### Entorno personal y escritorio en Ubuntu

En Ubuntu debemos distinguir entre la configuración de la terminal y la del escritorio.

El entorno de la terminal se configura mediante archivos de texto. Existen archivos para cada usuario y archivos comunes, que se encuentran en `/etc`:

| Elemento                                  | Para el usuario actual  | Para todos los usuarios   |
| ----------------------------------------- | ----------------------- | ------------------------- |
| Configuración al iniciar sesión           | `~/.profile`            | `/etc/profile`            |
| Configuración de las terminales Bash      | `~/.bashrc`             | `/etc/bash.bashrc`        |
| Programas que se inician con el escritorio | `~/.config/autostart`  | `/etc/xdg/autostart`      |

El símbolo `~` representa el directorio personal del usuario actual.

Por ejemplo, si añadimos la siguiente línea al final de `~/.bashrc`, podremos utilizar la orden `cls`, propia de Windows, para limpiar la pantalla. Solo estará disponible para nuestro usuario y en las terminales que abramos después:

~~~bash
alias cls='clear'
~~~

Las preferencias del escritorio GNOME, como el fondo, el tema o la posición del Dock, se modifican desde la aplicación **Configuración** y se guardan en el directorio `~/.config` de cada usuario. Por este motivo, los cambios que realiza un usuario en su escritorio no afectan a los demás.

### Demostración y actividades prácticas

Las herramientas y los comandos de este capítulo se utilizarán en clase mediante demostraciones y actividades prácticas en Windows y Ubuntu. Como material de consulta se utilizará la documentación oficial:

- [Administrar cuentas de usuario en Windows](https://support.microsoft.com/es-es/windows/security/identity-signin/manage-user-accounts-in-windows)
- [Guía del escritorio de Ubuntu 24.04 LTS](https://help.ubuntu.com/24.04/ubuntu-help/index.html.es)
- [Gestión de contraseñas seguras (INCIBE)](https://www.incibe.es/ciudadania/tematicas/contrasenas-seguras)
