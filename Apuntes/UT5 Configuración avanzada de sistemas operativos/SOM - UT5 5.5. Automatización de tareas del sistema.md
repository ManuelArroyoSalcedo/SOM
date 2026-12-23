# UT5. Configuración avanzada de sistemas operativos

## 5.5. Automatización de tareas del sistema

En la administración de un equipo es habitual realizar operaciones que se repiten con cierta frecuencia, como comprobar las actualizaciones disponibles, limpiar archivos innecesarios o realizar copias de seguridad. En lugar de ejecutar manualmente estas operaciones cada vez que son necesarias, el usuario o el administrador puede configurar el sistema para que las lleve a cabo de forma automática.

La **automatización de tareas del sistema** consiste en establecer mecanismos que permitan ejecutar determinadas operaciones sin necesidad de que el usuario intervenga directamente en cada ejecución. Una tarea puede ejecutarse en una fecha y hora determinadas, repetirse periódicamente o iniciarse cuando se produce un evento, como el arranque del equipo o el inicio de sesión de un usuario.

Además de las tareas de mantenimiento mencionadas anteriormente, pueden automatizarse la actualización del sistema operativo y de las aplicaciones, la ejecución de programas, el inicio de servicios o la configuración del entorno de trabajo de un usuario. La automatización resulta especialmente útil en operaciones repetitivas, ya que permite ahorrar tiempo y reducir la posibilidad de cometer errores, incluso cuando el usuario no está presente.

Para comprender cómo se automatiza una tarea, conviene distinguir tres elementos. Las **variables de entorno** proporcionan información sobre el entorno en el que se ejecutan los programas; los **scripts** permiten agrupar las órdenes necesarias para realizar una operación, y las **herramientas de programación de tareas** permiten establecer cuándo o bajo qué condiciones se ejecutarán esas órdenes o programas.

En los siguientes apartados estudiaremos estos tres elementos y su utilización en Windows y Ubuntu.

### 5.5.1. Variables de entorno

Imaginemos que queremos crear un script que guarde un archivo en el directorio personal del usuario que lo ejecuta. Si escribimos directamente la ruta del directorio de un usuario concreto, el script podría no funcionar en otro equipo o con otro usuario. Para evitar este problema, podemos recurrir a información que ya está disponible en el entorno de ejecución.

Las **variables de entorno** son pares formados por un nombre y un valor que contienen información sobre el entorno en el que se ejecutan los procesos. Un programa o script puede consultarlas para conocer, por ejemplo, el nombre del usuario, la ruta de su directorio personal, el directorio de archivos temporales, el idioma utilizado o los directorios en los que se buscan los programas ejecutables.

Además de las variables que establece el sistema, el usuario puede definir otras para proporcionar información a sus programas. Su utilización facilita la automatización, ya que permite reutilizar un mismo script en diferentes equipos sin tener que modificar determinadas rutas o valores.

#### Principales variables de entorno

Tanto Windows como Ubuntu disponen de variables de entorno predefinidas, aunque sus nombres y la forma de acceder a ellas pueden ser diferentes.

| Información                            | Windows                      | Ubuntu                      |
| -------------------------------------- | ---------------------------- | --------------------------- |
| Nombre del usuario                     | `USERNAME`                   | `USER`                      |
| Directorio personal del usuario        | `USERPROFILE`                | `HOME`                      |
| Directorios de búsqueda de ejecutables | `PATH`                       | `PATH`                      |
| Directorio de archivos temporales      | `TEMP`                       | `TMPDIR` (si está definida) |
| Directorio de trabajo actual | — | `PWD` |

La variable `PATH` tiene especial importancia: contiene una lista de directorios en los que el intérprete busca los ejecutables cuando se introduce un comando sin indicar su ruta. Gracias a ella, podemos ejecutar muchos comandos desde cualquier directorio. En CMD, `%CD%` permite consultar el directorio de trabajo actual, pero es una expansión dinámica del intérprete, no una variable de entorno predefinida propiamente dicha.

En Ubuntu, cuando no está definida la variable `TMPDIR`, muchos programas utilizan el directorio `/tmp` para almacenar archivos temporales.

#### Ámbito y duración de las variables de entorno

Cada proceso dispone de su propio entorno. Cuando un proceso inicia otro, el nuevo proceso normalmente hereda una copia de ese entorno. Por ejemplo, si definimos una variable en una terminal y desde ella ejecutamos un programa, este puede recibir dicha variable.

El ámbito de una variable está relacionado con dónde se establece y para quién está disponible:

- **De proceso:** pertenece al entorno de un proceso y puede ser heredada por sus procesos hijos.
- **De usuario:** se configura para un usuario determinado y puede incorporarse al entorno de los procesos de sus futuras sesiones.
- **De sistema:** se establece de forma general para los usuarios del sistema, según el mecanismo utilizado.

También debemos distinguir entre variables **temporales** y **persistentes**. Si definimos una variable únicamente en una terminal, su valor estará disponible en esa terminal y, cuando corresponda, en los procesos que se inicien desde ella. Al finalizar esos procesos, se perderá. Para que la variable esté disponible en futuras sesiones será necesario almacenarla en la configuración del usuario o del sistema. Esto no implica que los procesos que ya están en ejecución reciban automáticamente el nuevo valor.

#### Gestión de variables de entorno en Windows

En Windows es posible gestionar las variables de entorno desde el entorno gráfico o mediante comandos. La herramienta gráfica resulta especialmente útil para establecer valores persistentes, mientras que la línea de comandos facilita su utilización dentro de los scripts.

##### Mediante el entorno gráfico

Windows dispone de una herramienta denominada **Variables de entorno**, a la que se puede acceder buscando «Editar las variables de entorno del sistema» en el menú Inicio.

Desde esta ventana pueden consultarse, crearse, modificarse y eliminarse variables de usuario y de sistema. Para modificar las variables del sistema suelen necesitarse privilegios de administrador. Los cambios persistentes se aplican normalmente a los nuevos procesos que reciben el entorno actualizado.

##### Mediante la línea de comandos (CMD)

Los principales comandos utilizados para gestionar variables de entorno desde el Símbolo del sistema son:

| Comando               | Descripción                                          |
| --------------------- | ---------------------------------------------------- |
| `set`                 | Muestra las variables de entorno disponibles.        |
| `echo %VARIABLE%`     | Muestra el valor de una variable.                    |
| `set VARIABLE=valor`  | Crea o modifica una variable en la sesión actual.    |
| `set VARIABLE=`       | Elimina una variable de la sesión actual.            |
| `setx VARIABLE valor` | Crea o modifica una variable persistente de usuario. |

Supongamos que deseamos almacenar el nombre del ciclo formativo en una variable denominada `CURSO`. Desde CMD podemos asignarle el valor `SMR` y comprobarlo mediante los siguientes comandos:

~~~bat
set CURSO=SMR
echo %CURSO%
~~~

El primer comando crea la variable en el entorno de CMD y el segundo muestra su valor. Para acceder a dicho valor se escribe el nombre de la variable entre signos de porcentaje.

Las variables establecidas mediante `set` son temporales. Si queremos conservar el valor para futuras sesiones, podemos utilizar `setx`. Este comando modifica la configuración persistente de usuario, pero no actualiza la variable en la sesión actual. Por tanto, para comprobar el nuevo valor será necesario abrir una nueva sesión que reciba el entorno actualizado.

#### Gestión de variables de entorno en Ubuntu

En Ubuntu utilizaremos Bash para consultar y modificar las variables. En este intérprete, una variable del shell no forma necesariamente parte del entorno: para que los programas iniciados desde Bash puedan heredarla, se utiliza `export`.

Los principales comandos utilizados en Bash son:

| Comando                 | Descripción                                   |
| ----------------------- | --------------------------------------------- |
| `env`                   | Muestra las variables de entorno disponibles. |
| `printenv`              | Muestra las variables de entorno disponibles. |
| `printenv VARIABLE`     | Muestra el valor de una variable de entorno.  |
| `echo "$VARIABLE"`      | Muestra el valor de una variable.             |
| `export VARIABLE=valor` | Crea o modifica una variable de entorno.      |
| `unset VARIABLE`        | Elimina una variable.                         |

Podemos realizar en Bash la misma operación que hemos hecho anteriormente en Windows: crear la variable `CURSO` y mostrar su contenido. En este caso, se utiliza el signo `$` delante del nombre de la variable para acceder a su valor.

~~~bash
export CURSO=SMR
echo "$CURSO"
~~~

Al utilizar `export`, la variable queda disponible en la sesión actual y puede ser heredada por los procesos hijos que se inicien desde ella. Sin embargo, la asignación realizada desde la terminal es temporal.

Para conservar una variable en futuras sesiones, Ubuntu permite definirla en distintos archivos de configuración. La elección del archivo depende del ámbito deseado y del tipo de sesión en el que deba estar disponible.

| Archivo            | Finalidad                                                    |
| ------------------ | ------------------------------------------------------------ |
| `~/.bashrc`        | Configuración del usuario para las sesiones interactivas de Bash que no son de inicio de sesión. |
| `~/.profile`       | Configuración del usuario durante el inicio de sesión, cuando el entorno lo utiliza. |
| `/etc/environment` | Definición de variables de entorno de ámbito general para las sesiones que cargan este archivo. |

Por ejemplo, para disponer de una variable de entorno en las nuevas terminales interactivas de Bash, se puede añadir la siguiente línea al archivo `~/.bashrc`:

~~~bash
export CURSO=SMR
~~~

Al abrir una nueva terminal interactiva de Bash que lea este archivo, la variable se definirá automáticamente. Si queremos que el cambio tenga efecto también en la terminal actual, podemos volver a cargar el archivo mediante:

~~~bash
source ~/.bashrc
~~~

### 5.5.2. Scripts

Cuando una tarea requiere ejecutar varios comandos, podemos escribirlos uno a uno en la terminal. Sin embargo, si necesitamos repetir esa misma tarea, resulta más práctico guardar los comandos en un archivo para poder ejecutarlos de nuevo cuando sea necesario.

Un **script** es un archivo de texto que contiene un conjunto de instrucciones que son interpretadas y ejecutadas por un intérprete. De esta forma, es posible agrupar varios comandos en un único archivo y ejecutarlos, normalmente de forma secuencial, sin tener que introducirlos individualmente.

La elaboración de scripts permite reutilizar procedimientos, ahorrar tiempo y automatizar tareas repetitivas. Si los comandos emplean variables de entorno, también podemos evitar que dependan de rutas o valores específicos de un equipo.

Un script puede ejecutarse manualmente cuando el usuario lo necesita o asociarse a una tarea programada para que se ejecute automáticamente. A continuación veremos cómo crear y ejecutar scripts sencillos utilizando los intérpretes CMD de Windows y Bash de Ubuntu.

#### 5.5.2.1. Scripts en Windows

Windows proporciona distintos intérpretes con los que se pueden crear scripts. El intérprete **CMD** permite ejecutar archivos por lotes (también denominados archivos batch), que tienen la extensión `.bat` o `.cmd`. Por su parte, **PowerShell** utiliza scripts con extensión `.ps1` y ofrece funcionalidades más avanzadas para la automatización y administración del sistema.

En este apartado trabajaremos con archivos por lotes de CMD, aprovechando los comandos que ya conocemos.

##### Creación de un script

Para crear un archivo por lotes se puede utilizar cualquier editor de texto plano, como el Bloc de notas.

El archivo debe contener los comandos que se desean ejecutar y guardarse con la extensión `.bat` o `.cmd`.

Los comandos se ejecutan secuencialmente, salvo que se utilicen instrucciones que modifiquen el flujo de ejecución.

##### Instrucciones básicas

Además de los comandos propios de CMD, en los archivos por lotes se pueden utilizar las siguientes instrucciones:

| Instrucción          | Descripción                                                  |
| -------------------- | ------------------------------------------------------------ |
| `@echo off`          | Evita que se muestren los comandos del script durante su ejecución. |
| `echo mensaje`       | Muestra un mensaje en pantalla.                              |
| `rem comentario`     | Permite introducir comentarios en el script.                 |
| `pause`              | Detiene temporalmente la ejecución hasta que el usuario pulsa una tecla. |
| `set VARIABLE=valor` | Crea o modifica una variable.                                |
| `%VARIABLE%`         | Permite acceder al valor de una variable.                    |

##### Ejemplo de script

El siguiente script crea un directorio denominado `Practicas` dentro del directorio personal del usuario y genera en él un archivo de texto.

~~~bat
@echo off

rem Creación del directorio
mkdir "%USERPROFILE%\Practicas"

rem Creación de un archivo de texto
echo Sistemas Operativos Monopuesto > "%USERPROFILE%\Practicas\informacion.txt"

echo Operaciones realizadas.

pause
~~~

El script obtiene la ruta del directorio personal mediante la variable de entorno `USERPROFILE`, crea el directorio con `mkdir` y utiliza la redirección `>` para escribir el texto en el archivo `informacion.txt`. Si el archivo ya existe, su contenido se sustituye. Las comillas permiten utilizar rutas que contienen espacios. Finalmente, `pause` mantiene abierta la ventana a la espera de una pulsación de tecla cuando se ejecuta de forma interactiva.

##### Ejecución de un script

Una vez guardado el archivo por lotes, podemos ejecutarlo haciendo doble clic sobre él desde el Explorador de archivos o introduciendo su nombre o ruta en el Símbolo del sistema. También podemos asociarlo a una tarea del Programador de tareas de Windows para automatizar su ejecución.

Por ejemplo, si el archivo se encuentra en el directorio actual:

~~~bat
practica.bat
~~~

#### 5.5.2.2. Scripts en Ubuntu

En Ubuntu se pueden crear scripts utilizando diferentes intérpretes de comandos o shells. En este apartado se utilizará **Bash**.

Los scripts de Bash suelen guardarse con la extensión `.sh`, aunque esta extensión no es obligatoria.

##### Creación de un script

Para crear un script se puede utilizar cualquier editor de texto plano, como Nano o el editor de texto del entorno gráfico.

Habitualmente, la primera línea de un script de Bash es:

~~~bash
#!/bin/bash
~~~

Esta línea se denomina **shebang** e indica el intérprete que debe utilizarse cuando el script se ejecuta directamente.

A continuación, se escriben los comandos que se desean ejecutar.

##### Instrucciones básicas

Además de los comandos propios de Linux, se pueden utilizar las siguientes instrucciones y elementos de Bash:

| Instrucción             | Descripción                                                  |
| ----------------------- | ------------------------------------------------------------ |
| `# comentario`          | Permite introducir comentarios en el script.                 |
| `echo mensaje`          | Muestra un mensaje en pantalla.                              |
| `VARIABLE=valor`        | Crea o modifica una variable del shell.                      |
| `$VARIABLE`             | Permite acceder al valor de una variable.                    |
| `export VARIABLE=valor` | Define una variable de entorno que podrán heredar los procesos hijos. |
| `read VARIABLE`         | Lee un valor introducido por el usuario y lo almacena en una variable. |

Al asignar un valor a una variable en Bash, no deben introducirse espacios antes ni después del signo `=`.

##### Ejemplo de script

El siguiente script realiza las mismas operaciones que el ejemplo anterior de Windows.

~~~bash
#!/bin/bash

# Creación del directorio
mkdir -p "$HOME/Practicas"

# Creación de un archivo de texto
echo "Sistemas Operativos Monopuesto" > "$HOME/Practicas/informacion.txt"

echo "Operaciones realizadas."
~~~

Aunque la sintaxis de Bash es diferente de la de CMD, la finalidad de este script es la misma. La variable `HOME` proporciona la ruta del directorio personal del usuario, `mkdir -p` crea el directorio sin generar un error si ya existe y la redirección `>` escribe el texto en el archivo, sustituyendo su contenido si ya existía.

##### Ejecución de un script

Una vez creado el archivo, podemos ejecutar sus instrucciones de dos formas: indicando explícitamente el intérprete de comandos o ejecutando directamente el archivo. Esta distinción es importante porque los permisos necesarios no son los mismos.

###### Mediante el intérprete

Se puede ejecutar un script indicando directamente el intérprete que debe utilizarse:

~~~bash
bash practica.sh
~~~

En este caso, no es necesario que el archivo tenga permiso de ejecución.

###### Mediante la ejecución directa

Para ejecutar directamente un script, es necesario que el archivo disponga de permiso de ejecución.

Este permiso puede asignarse mediante el comando:

~~~bash
chmod u+x practica.sh
~~~

Una vez asignado el permiso, se puede ejecutar el script mediante:

~~~bash
./practica.sh
~~~

Los scripts también pueden ejecutarse automáticamente mediante las herramientas de programación de tareas de Ubuntu.

#### 5.5.2.3. Automatización de tareas mediante scripts

En clase se trabajará la creación y ejecución de scripts para realizar diferentes operaciones administrativas, entre las que se encuentran:

- Crear archivos y directorios.
- Copiar y mover archivos.
- Eliminar archivos y directorios.
- Utilizar variables de entorno.
- Generar archivos con información del sistema.
- Redirigir la salida de los comandos a archivos.
- Agrupar diferentes operaciones en un único script.

Los scripts creados podrán utilizarse posteriormente con las herramientas de programación de tareas para automatizar su ejecución.

> **Importante:** Los scripts destinados a ejecutarse automáticamente no deben incluir instrucciones que requieran la intervención del usuario, como `pause` en CMD o `read` en Bash. Estas instrucciones pueden bloquear la ejecución o provocar que no se complete correctamente cuando se ejecuta de forma desatendida.

### 5.5.3. Programación de tareas

La creación de un script permite agrupar las instrucciones que forman parte de una tarea, pero todavía es necesario iniciar su ejecución. Si queremos, por ejemplo, realizar una copia de seguridad todos los días a una hora concreta, podemos utilizar las herramientas de programación de tareas para que el sistema inicie automáticamente el script.

La **programación de tareas** permite establecer cuándo o bajo qué condiciones debe ejecutarse automáticamente un programa, comando o script, sin necesidad de que el usuario intervenga en cada ejecución. Una tarea puede programarse para una fecha y hora determinadas, repetirse periódicamente o iniciarse durante el arranque del sistema, al iniciar sesión un usuario o como respuesta a determinados eventos, según las posibilidades de la herramienta utilizada.

Al programar una tarea es necesario determinar qué acción se realizará, cuándo o en qué condiciones deberá ejecutarse y con qué usuario y permisos se realizará. Esta última cuestión es importante, ya que la tarea solo podrá acceder a los recursos para los que disponga de los permisos necesarios.

#### 5.5.3.1. Programación de tareas en Windows

Windows dispone de una herramienta denominada **Programador de tareas** (*Task Scheduler*), que permite crear, configurar y gestionar tareas automatizadas mediante una interfaz gráfica.

Para acceder a esta herramienta se puede buscar «Programador de tareas» en el menú Inicio o ejecutar el siguiente comando:

~~~bat
taskschd.msc
~~~

##### Elementos de una tarea programada

Supongamos que queremos ejecutar un archivo por lotes todos los días a las 18:00. El momento de ejecución será el desencadenador de la tarea, mientras que la ejecución del archivo será su acción. El Programador de tareas permite establecer estos y otros parámetros, agrupados en diferentes apartados:

| Elemento         | Descripción                                                  |
| ---------------- | ------------------------------------------------------------ |
| General          | Permite establecer el nombre de la tarea, su descripción, el usuario y los privilegios con los que se ejecutará. |
| Desencadenadores | Determinan cuándo o bajo qué circunstancias se ejecutará la tarea. |
| Acciones         | Determinan las operaciones que se realizarán al ejecutarse la tarea, como iniciar un programa o un script. |
| Condiciones      | Establecen requisitos adicionales para la ejecución de la tarea, como la disponibilidad de una conexión de red o la alimentación eléctrica del equipo. |
| Configuración    | Permite establecer opciones adicionales relacionadas con el comportamiento y la ejecución de la tarea. |

##### Creación de tareas programadas

Para crear una tarea sencilla se puede utilizar la opción **Crear tarea básica**, que guía al usuario mediante un asistente en el que se definen el desencadenador y la acción. Cuando es necesario establecer condiciones adicionales, configurar los privilegios de ejecución o utilizar opciones más avanzadas, se puede recurrir a **Crear tarea**.

Por ejemplo, para ejecutar un archivo por lotes de forma desatendida, se puede indicar `cmd.exe` como programa y `/c "C:\Scripts\tarea.bat"` como argumento, adaptando la ruta a la ubicación real del archivo. Si el script utiliza rutas relativas, conviene establecer también el directorio de trabajo en el campo correspondiente de la acción.

##### Gestión de tareas programadas

Desde la biblioteca del Programador de tareas es posible consultar y gestionar las tareas existentes.

En clase se trabajarán las siguientes operaciones:

- Crear una tarea programada.
- Configurar los desencadenadores y las acciones de una tarea.
- Programar la ejecución de programas y scripts.
- Ejecutar manualmente una tarea programada.
- Modificar una tarea existente.
- Habilitar y deshabilitar tareas.
- Consultar el resultado de la última ejecución.
- Eliminar una tarea programada.

El funcionamiento del Programador de tareas se explicará mediante demostraciones y actividades prácticas en clase.

También se puede consultar la documentación oficial de Microsoft:

- [Documentación del Programador de tareas](https://learn.microsoft.com/es-es/windows/win32/taskschd/task-scheduler-start-page)

#### 5.5.3.2. Programación de tareas en Ubuntu

Ubuntu dispone de diferentes mecanismos para programar la ejecución automática de tareas.

Uno de los más utilizados es **cron**, un servicio que permite ejecutar comandos y scripts de forma automática en los momentos establecidos por el usuario o el administrador del sistema.

##### Cron y crontab

Para entender cómo se programan tareas en Ubuntu, debemos distinguir entre **cron** y **crontab**. Cron es el servicio que permanece en funcionamiento y comprueba cuándo deben ejecutarse las tareas programadas. Crontab es la tabla en la que se almacenan dichas tareas junto con sus horarios, y también es el nombre del comando que permite gestionarla.

Cada usuario puede disponer de su propia tabla de tareas. Cuando llega el momento de ejecutar una tarea, cron la inicia con los permisos del usuario al que pertenece la tabla.

##### Gestión de tareas programadas

Para crear o modificar tareas, se utiliza el comando `crontab -e`, que abre un editor de texto desde el que podemos añadir, modificar o eliminar las líneas de la tabla. Al guardar los cambios, la tabla queda actualizada. Los siguientes comandos permiten gestionar las tareas del usuario actual o, si se dispone de los permisos necesarios, las del usuario root.

| Comando           | Descripción                                                  |
| ----------------- | ------------------------------------------------------------ |
| `crontab -e`      | Permite editar la tabla de tareas programadas del usuario actual. |
| `crontab -l`      | Muestra las tareas programadas del usuario actual.           |
| `crontab -r`      | Elimina todas las tareas programadas del usuario actual.     |
| `sudo crontab -e` | Permite editar la tabla de tareas programadas del usuario root. |
| `sudo crontab -l` | Muestra las tareas programadas del usuario root.             |

Para eliminar una única tarea programada, se debe editar la tabla mediante `crontab -e` y eliminar la línea correspondiente. Debe tenerse especial cuidado con `crontab -r`, ya que elimina la tabla completa del usuario.

##### Sintaxis de las tareas programadas

Cada tarea programada mediante el comando `crontab` se define en una línea con la siguiente estructura:

~~~text
minuto hora día_del_mes mes día_de_la_semana comando
~~~

Los cinco primeros campos establecen el horario de ejecución y, a partir del sexto, se escribe el comando que debe ejecutarse. Los valores de cada campo se interpretan conjuntamente, de modo que podemos combinar horas, días y meses para definir el horario deseado.

| Campo            | Valores permitidos                      |
| ---------------- | --------------------------------------- |
| Minuto           | 0-59                                    |
| Hora             | 0-23                                    |
| Día del mes      | 1-31                                    |
| Mes              | 1-12                                    |
| Día de la semana | 0-7 (0 y 7 representan el domingo)      |
| Comando          | Comando o script que se desea ejecutar. |

##### Caracteres especiales

Para facilitar la programación de tareas se pueden utilizar diferentes caracteres especiales.

| Carácter | Descripción                                        | Ejemplo |
| -------- | -------------------------------------------------- | ------- |
| `*`      | Representa todos los valores posibles del campo.   | `*`     |
| `,`      | Permite indicar varios valores.                    | `1,3,5` |
| `-`      | Permite establecer un intervalo de valores.        | `1-5`   |
| `/`      | Permite establecer incrementos dentro de un campo. | `*/10`  |

##### Ejemplos de programación de tareas

En los siguientes ejemplos se utiliza un script denominado `tarea.sh`, almacenado en el directorio personal del usuario `alumno`. Para interpretar la primera expresión, observamos que el minuto es 0 y la hora es 8. Los tres asteriscos indican que no se restringen el día del mes, el mes ni el día de la semana; por tanto, el script se ejecutará todos los días a las 08:00. Las demás expresiones se interpretan siguiendo este mismo procedimiento. Es necesario adaptar la ruta al usuario y archivo reales.

| Tarea programada                     | Momento de ejecución                        |
| ------------------------------------ | ------------------------------------------- |
| `0 8 * * * /home/alumno/tarea.sh`    | Todos los días a las 08:00.                 |
| `30 14 * * * /home/alumno/tarea.sh`  | Todos los días a las 14:30.                 |
| `0 9 * * 1 /home/alumno/tarea.sh`    | Todos los lunes a las 09:00.                |
| `0 8 * * 1-5 /home/alumno/tarea.sh`  | De lunes a viernes a las 08:00.             |
| `0 12 1 * * /home/alumno/tarea.sh`   | El primer día de cada mes a las 12:00.      |
| `*/10 * * * * /home/alumno/tarea.sh` | Cada 10 minutos.                            |
| `0 */2 * * * /home/alumno/tarea.sh`  | Cada dos horas, en el minuto 0.             |
| `0 10 25 12 * /home/alumno/tarea.sh` | El 25 de diciembre de cada año a las 10:00. |

Debe tenerse en cuenta una particularidad: cuando se restringen ambos campos, día del mes y día de la semana (ninguno contiene simplemente un asterisco), cron ejecuta la tarea cuando coincide cualquiera de ellos, siempre que coincidan los demás campos.

##### Expresiones especiales

Cron también permite utilizar determinadas expresiones que simplifican la programación de tareas.

| Expresión  | Descripción                                                  |
| ---------- | ------------------------------------------------------------ |
| `@reboot`  | Ejecuta la tarea al iniciarse el servicio cron, normalmente durante el arranque del sistema. |
| `@hourly`  | Ejecuta la tarea cada hora.                                  |
| `@daily`   | Ejecuta la tarea diariamente, a medianoche.                  |
| `@weekly`  | Ejecuta la tarea semanalmente, el domingo a medianoche.      |
| `@monthly` | Ejecuta la tarea el primer día de cada mes, a medianoche.    |
| `@yearly`  | Ejecuta la tarea el primer día de cada año, a medianoche.    |

Por ejemplo:

~~~text
@reboot /home/alumno/tarea.sh
~~~

##### Ejecución de scripts mediante cron

Cuando se programa la ejecución directa de un script mediante cron, es necesario que el archivo disponga de permiso de ejecución y que indique el intérprete correspondiente mediante el shebang.

También es posible indicar directamente el intérprete que debe utilizarse:

~~~text
*/5 * * * * /bin/bash /home/alumno/tarea.sh
~~~

En este último caso, el script no necesita disponer de permiso de ejecución, aunque debe poder ser leído por el usuario que ejecuta la tarea.

##### Redirección de la salida de una tarea

Las tareas programadas mediante cron se ejecutan sin una terminal interactiva asociada.

Para almacenar los mensajes generados durante la ejecución de una tarea, se puede redirigir su salida a un archivo.

Por ejemplo:

~~~text
*/5 * * * * /home/alumno/tarea.sh >> /home/alumno/registro.txt 2>&1
~~~

En este ejemplo:

- `>>` añade la salida estándar al final del archivo sin eliminar su contenido anterior.
- `2>&1` redirige la salida de error al mismo destino que la salida estándar.

De esta manera, se puede consultar posteriormente el resultado de la ejecución de la tarea.

##### Consideraciones sobre las tareas programadas

Las tareas ejecutadas por cron no disponen necesariamente del mismo entorno que los comandos que escribimos en una terminal. Por ello, es recomendable utilizar rutas absolutas y comprobar que el usuario dispone de los permisos necesarios para acceder a los archivos o ejecutar los programas. También hay que evitar comandos que requieran la intervención directa del usuario, puesto que la tarea se ejecutará sin una terminal interactiva.

Por último, para que las tareas se ejecuten es necesario que el servicio cron esté activo.

El estado del servicio cron puede consultarse mediante el siguiente comando:

~~~bash
systemctl status cron
~~~

Las tareas programadas mediante cron no requieren que el usuario haya iniciado sesión, pero sí que el equipo esté en funcionamiento y el servicio cron esté activo.

Si el equipo está apagado en el momento en que debe ejecutarse una tarea, cron normalmente no recupera esa ejecución pendiente.

##### Documentación y ayuda

Para consultar información adicional sobre cron y la sintaxis de las tareas programadas, se pueden utilizar las páginas del manual de Ubuntu.

~~~bash
man cron
man crontab
man 5 crontab
~~~

También se puede consultar la documentación oficial:

- [Manual de crontab de Ubuntu 24.04 LTS](https://manpages.ubuntu.com/manpages/noble/en/man5/crontab.5.html)
