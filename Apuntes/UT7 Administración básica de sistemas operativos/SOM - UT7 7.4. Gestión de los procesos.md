# UT7. Administración básica de sistemas operativos

## 7.4. Gestión de los procesos

En el apartado 6.8 de la UT6 aprendimos a identificar los procesos que se están ejecutando en un equipo y a consultar su PID, su estado y los recursos que consumen. Esa información es el punto de partida para el trabajo que realizaremos en este capítulo: **actuar sobre los procesos** cuando sea necesario.

En la administración de un equipo se presentan con frecuencia situaciones como las siguientes:

- Una aplicación ha dejado de responder y no se puede cerrar.
- Un programa consume demasiados recursos y ralentiza el equipo.
- Una tarea larga ocupa la terminal y queremos seguir trabajando.
- Un proceso es más importante que los demás y debe terminar cuanto antes.

Para resolverlas, podemos finalizar un proceso, detenerlo temporalmente, pasarlo a segundo plano o cambiar su prioridad. Antes de hacerlo, debemos identificar correctamente el proceso, ya que actuar sobre uno equivocado puede provocar la pérdida de datos o afectar al funcionamiento del sistema.

### 7.4.1. Procesos del sistema y de usuario

Como ya sabemos, los **procesos del sistema** son necesarios para el funcionamiento del sistema operativo y de sus servicios, mientras que los **procesos de usuario** corresponden a los programas que inician los usuarios.

Esta diferencia es importante cuando vamos a actuar sobre ellos. Si finalizamos un proceso de usuario, se cerrará una aplicación y, como mucho, perderemos los datos que no se hayan guardado. Si finalizamos un proceso del sistema, puede dejar de funcionar una parte del sistema operativo o incluso detenerse el equipo.

#### Propietario y proceso padre

Además del PID, hay dos datos que nos ayudan a decidir cómo actuar sobre un proceso: su propietario y su proceso padre.

El **propietario** es el usuario en cuyo nombre se ejecuta el proceso. Un usuario normal solo puede actuar sobre sus propios procesos. Para hacerlo sobre los procesos de otros usuarios o del sistema se necesitan privilegios de administrador.

El **proceso padre** es el que ha iniciado a otro, que se denomina **proceso hijo**. Por ejemplo, si abrimos una terminal y ejecutamos en ella un comando, el intérprete de comandos es el proceso padre y el comando, el proceso hijo. El identificador del proceso padre se denomina **PPID** (*Parent Process Identifier*).

En Ubuntu, el primer proceso es `systemd`, cuyo PID es 1. A partir de él se inician, directa o indirectamente, los servicios y los programas de los usuarios, que forman una estructura en árbol.

Conocer esta relación es útil porque una aplicación puede estar formada por varios procesos. Es lo que ocurre, por ejemplo, con los navegadores web. Si finalizamos solo uno de los procesos hijos, la aplicación puede seguir abierta.

#### Procesos en primer y en segundo plano

Cuando ejecutamos un programa desde una terminal, puede hacerlo de dos formas:

- **En primer plano:** el proceso ocupa la terminal e interactúa con el usuario. Hasta que no termine o se detenga, no podremos ejecutar otros comandos en ella. En cada terminal solo puede haber un comando en primer plano.
- **En segundo plano:** el proceso se ejecuta sin bloquear la terminal, que queda libre para introducir otros comandos. Puede haber varios procesos en segundo plano a la vez.

Por ejemplo, el comando `ls -R /` muestra todos los archivos y directorios del sistema. Tarda cierto tiempo y, si se ejecuta en primer plano, no podremos utilizar la terminal hasta que termine.

En el entorno gráfico también se utilizan estos términos. La aplicación con la que estamos trabajando se encuentra en primer plano. En segundo plano se ejecutan los servicios, las actualizaciones, la sincronización de archivos y otros procesos que no necesitan la atención del usuario.

### 7.4.2. Estados de los procesos

Los estados de los procesos y la forma de consultarlos se explican en el apartado 6.8. En este capítulo nos interesa saber cómo cambian cuando actuamos sobre un proceso:

| Acción               | Efecto sobre el proceso                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Detener o suspender  | Interrumpe temporalmente su ejecución. El proceso sigue en memoria, pero no utiliza la CPU.               |
| Reanudar o continuar | El proceso prosigue desde el punto en el que se detuvo.                                                   |
| Finalizar o terminar | Se le solicita que termine. Puede guardar sus datos y cerrar sus archivos antes de hacerlo.               |
| Matar                | El sistema lo elimina de forma inmediata. El proceso no puede guardar nada.                               |

En Ubuntu, un proceso detenido aparece con el estado `T`. También podemos encontrar procesos **zombis**, con el estado `Z`. Un zombi ya ha terminado, pero permanece en la tabla de procesos hasta que su proceso padre recoge su estado de finalización. No tiene sentido intentar matarlo, porque ya no se está ejecutando. Desaparecerá cuando actúe o termine su proceso padre.

> [!IMPORTANT]
> Siempre debemos intentar **finalizar** un proceso antes de **matarlo**. Matar un proceso puede provocar la pérdida de los datos que no se hayan guardado o dejar archivos dañados.

### 7.4.3. Prioridad de los procesos

En un equipo hay normalmente muchos más procesos que núcleos en el procesador, por lo que el sistema operativo debe repartir el tiempo de CPU entre ellos. La **prioridad** es un valor que influye en este reparto: cuando varios procesos necesitan la CPU al mismo tiempo, los de mayor prioridad tienen preferencia.

Cambiar la prioridad solo produce un efecto apreciable cuando los procesos compiten por la CPU. Si el procesador está casi libre, un proceso no terminará antes por tener una prioridad más alta. Tampoco servirá de mucho si lo que limita su velocidad es el disco o la red.

En general, es más seguro **reducir la prioridad** de una tarea que molesta que aumentar la de las demás. Por ejemplo, si convertimos un vídeo mientras trabajamos con otras aplicaciones, podemos reducir la prioridad de la conversión para que el equipo responda con más fluidez.

#### Clases de prioridad en Windows

Windows clasifica los procesos en seis **clases de prioridad**, que se muestran aquí de mayor a menor:

| Clase de prioridad          | Utilización                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| **Tiempo real**             | La más alta. Puede impedir que funcionen correctamente el teclado, el ratón y otros elementos del sistema. |
| **Alta**                    | Para procesos que deben responder con rapidez. Puede dejar a los demás sin tiempo de CPU.         |
| **Por encima de lo normal** | Para dar algo de preferencia a un proceso.                                                        |
| **Normal**                  | La que utilizan la mayoría de los procesos.                                                       |
| **Por debajo de lo normal** | Para procesos que pueden esperar.                                                                 |
| **Baja**                    | Para procesos que solo deben ejecutarse cuando la CPU esté disponible.                            |

> [!WARNING]
> No debemos utilizar la prioridad **Tiempo real**. Si el proceso consume mucha CPU, el equipo puede dejar de responder.

#### El valor *nice* en Ubuntu

En Ubuntu, la prioridad de un proceso se modifica mediante el valor ***nice***, un número comprendido entre -20 y 19. Su funcionamiento puede resultar extraño al principio, ya que **cuanto menor es el valor, mayor es la prioridad**:

| Valor *nice*  | Prioridad                                              |
| ------------- | ------------------------------------------------------ |
| -20           | Máxima prioridad.                                      |
| Del -19 al -1 | Prioridad superior a la normal.                        |
| 0             | Prioridad normal. Es el valor predeterminado.          |
| Del 1 al 18   | Prioridad inferior a la normal.                        |
| 19            | Mínima prioridad.                                      |

El nombre ayuda a recordarlo: *nice* significa «amable» en inglés. Un proceso con un valor alto es más amable con los demás, porque les cede el paso.

Para evitar que un usuario perjudique a los demás, existen las siguientes limitaciones:

- Un usuario normal puede aumentar el valor *nice* de sus procesos, es decir, reducir su prioridad. Después no puede volver a disminuirlo.
- Solo el administrador puede asignar valores negativos o modificar los procesos de otros usuarios.

### 7.4.4. Gestión de procesos en Windows

En Windows gestionaremos los procesos mediante las herramientas gráficas que incorpora el sistema.

#### El Administrador de tareas

En la UT6 utilizamos el **Administrador de tareas** para identificar los procesos. Esta misma herramienta permite actuar sobre ellos. Recordemos que se abre mediante la combinación de teclas **Ctrl + Mayús + Esc**.

##### Finalizar un proceso

Cuando una aplicación no responde, podemos seleccionarla en el apartado **Procesos** y pulsar **Finalizar tarea**. Si la aplicación tiene varios procesos, aparecen agrupados. Al finalizar el grupo se cierran todos ellos.

Antes de utilizar esta opción conviene esperar unos instantes, ya que la aplicación puede estar ocupada y volver a responder. Los datos que no se hayan guardado se perderán.

En el apartado **Detalles** se muestran los procesos de forma individual. Al hacer clic sobre uno con el botón derecho, podemos elegir entre dos opciones:

| Opción                          | Efecto                                                      |
| ------------------------------- | ----------------------------------------------------------- |
| **Finalizar tarea**             | Finaliza únicamente el proceso seleccionado.                |
| **Finalizar árbol de procesos** | Finaliza el proceso seleccionado y los que este ha iniciado. |

Para pasar del apartado **Procesos** al proceso correspondiente de **Detalles**, se puede hacer clic sobre él con el botón derecho y seleccionar **Ir a detalles**.

> [!WARNING]
> No debemos finalizar procesos que no conozcamos. Algunos, como `csrss.exe` o `wininit.exe`, son esenciales, y su finalización provoca un error grave del sistema. Si dudamos, podemos utilizar la opción **Buscar en línea** para saber a qué programa corresponden.

##### Reiniciar el Explorador de Windows

El **Explorador de Windows** es el proceso que muestra la barra de tareas, el escritorio y las ventanas de carpetas. Si la barra de tareas deja de funcionar, no es necesario reiniciar el equipo: basta con seleccionar este proceso en el apartado **Procesos** y pulsar **Reiniciar tarea**.

##### Iniciar un proceso

La opción **Ejecutar nueva tarea** permite iniciar un programa escribiendo su nombre. Incluye una casilla para ejecutarlo con privilegios de administrador. Resulta útil cuando el menú Inicio o el escritorio no responden.

##### Cambiar la prioridad

La prioridad se modifica desde el apartado **Detalles**. Hacemos clic con el botón derecho sobre el proceso, seleccionamos **Establecer prioridad** y elegimos una de las clases que hemos estudiado.

El cambio solo afecta al proceso actual. Si cerramos el programa y lo volvemos a abrir, se iniciará de nuevo con su prioridad habitual.

En Windows 11 existe también el **modo de eficiencia**, que se activa desde el apartado **Procesos**. Reduce la prioridad del proceso y limita su consumo de energía. No está disponible para todos los procesos.

#### El Monitor de recursos

El Administrador de tareas no permite detener temporalmente un proceso. Para ello se puede utilizar el **Monitor de recursos**, que se abre buscándolo en el menú Inicio o ejecutando `resmon`.

En la pestaña **CPU**, al hacer clic con el botón derecho sobre un proceso, aparecen las opciones **Suspender proceso** y **Reanudar proceso**. Mientras está suspendido, el programa no responde, pero conserva su contenido en la memoria. No se deben suspender los procesos del sistema.

### 7.4.5. Gestión de procesos en Ubuntu

En Ubuntu gestionaremos los procesos tanto desde el entorno gráfico como desde la terminal.

#### El Monitor del sistema

En la UT6 utilizamos el **Monitor del sistema** para consultar los procesos. Si hacemos clic con el botón derecho sobre uno de ellos, aparece un menú con las acciones que podemos realizar:

![Menú contextual de un proceso en el Monitor del sistema](img/ut7_proc_monitor_sistema.png)

Las principales opciones son las siguientes:

| Opción                | Efecto                                                                            |
| --------------------- | --------------------------------------------------------------------------------- |
| **Propiedades**       | Muestra información detallada sobre el proceso.                                   |
| **Cambiar prioridad** | Permite elegir una prioridad predefinida o establecer un valor *nice* concreto.   |
| **Detener**           | Detiene temporalmente el proceso.                                                 |
| **Continuar**         | Reanuda un proceso que estaba detenido.                                           |
| **Finalizar**         | Solicita al proceso que termine. Este puede completar las acciones pendientes.    |
| **Matar**             | Termina el proceso de forma inmediata, sin permitirle completar ninguna acción.   |

El aspecto de la herramienta puede variar según la versión de Ubuntu.

Si intentamos actuar sobre un proceso de otro usuario o aumentar una prioridad, el sistema solicitará la contraseña de un administrador.

#### Consulta de procesos mediante comandos

Para actuar sobre un proceso desde la terminal necesitamos conocer su PID. En la UT6 utilizamos los comandos `ps` y `top` para obtenerlo. A continuación veremos otras opciones de `ps` que resultan útiles para la gestión de procesos.

| Comando      | Descripción                                                                             |
| ------------ | --------------------------------------------------------------------------------------- |
| `ps -e`      | Muestra todos los procesos del sistema. La opción `-A` es equivalente.                  |
| `ps -l`      | Muestra los procesos de la terminal en formato largo, con el PPID y la prioridad.       |
| `ps -Al`     | Muestra todos los procesos del sistema en formato largo.                                |
| `ps -ly`     | Igual que `ps -l`, pero sin la columna de indicadores (`F`).                            |
| `ps u`       | Muestra los procesos del usuario asociados a una terminal, con el uso de CPU y memoria. |
| `ps aux`     | Muestra todos los procesos del sistema con el usuario y el uso de CPU y memoria.        |
| `pstree`     | Muestra los procesos en forma de árbol, con la relación entre padres e hijos.           |
| `pstree -p`  | Igual que el anterior, pero incluye el PID de cada proceso.                             |

Las opciones `a`, `u` y `x` se escriben sin guion y se pueden combinar entre ellas. La opción `a` muestra los procesos de todos los usuarios que están asociados a una terminal; `u` proporciona información detallada, y `x` añade los procesos que no están asociados a ninguna terminal.

En la siguiente imagen se muestra el resultado de `ps -l`:

![Resultado del comando ps -l](img/ut7_proc_ps_l.png)

Las columnas que más nos interesan en este capítulo son las siguientes:

| Columna | Significado                                             |
| ------- | ------------------------------------------------------- |
| `S`     | Estado del proceso.                                     |
| `UID`   | Identificador del usuario propietario.                  |
| `PID`   | Identificador del proceso.                              |
| `PPID`  | Identificador del proceso padre.                        |
| `PRI`   | Prioridad del proceso.                                  |
| `NI`    | Valor *nice* del proceso.                               |

En la imagen podemos comprobar que `bash` tiene el PID 4244 y que ese mismo número aparece como PPID de `ps`. Es decir, `bash` es el proceso padre de `ps`, ya que el comando se ha ejecutado desde esa terminal.

Cuando la lista es muy larga, podemos localizar un proceso concreto combinando `ps` con el comando `grep`, que muestra solo las líneas que contienen un texto determinado:

~~~bash
ps aux | grep firefox
~~~

En el resultado suele aparecer también el propio comando `grep`, que debemos ignorar.

Además de `top`, podemos instalar el comando `htop`. Es una herramienta similar, pero más cómoda, ya que muestra la información con colores y permite desplazarse por la lista y actuar sobre los procesos con el teclado:

~~~bash
sudo apt install htop
~~~

#### Ejecución de procesos en primer y en segundo plano

Los siguientes comandos y combinaciones de teclas permiten pasar un proceso de un plano a otro:

| Comando o teclas | Descripción                                                                    |
| ---------------- | ------------------------------------------------------------------------------ |
| `comando &`      | Ejecuta un comando en segundo plano.                                           |
| **Ctrl + Z**     | Detiene el proceso que está en primer plano.                                   |
| **Ctrl + C**     | Interrumpe el proceso que está en primer plano, que normalmente termina.       |
| `jobs`           | Muestra los procesos detenidos o en segundo plano de la terminal actual.       |
| `jobs -l`        | Igual que el anterior, pero incluye el PID de cada proceso.                    |
| `fg %n`          | Pasa a primer plano la tarea número `n`.                                       |
| `bg %n`          | Reanuda en segundo plano la tarea número `n`, que estaba detenida.             |
| `nohup comando`  | Ejecuta un comando que continuará aunque se cierre la terminal.                |

Para practicar con estos comandos utilizaremos `sleep`, que simplemente espera el número de segundos que le indiquemos.

##### Ejecutar un comando en segundo plano

Si añadimos el símbolo `&` al final de un comando, este se ejecuta en segundo plano:

~~~bash
sleep 1000 &
~~~

![Ejecución de un comando en segundo plano y consulta con jobs](img/ut7_proc_jobs_segundo_plano.png)

Al ejecutarlo se muestran dos números. El que aparece entre corchetes es el **número de tarea**, que utiliza la terminal para identificar el proceso. El segundo es su PID. No debemos confundirlos: el número de tarea solo es válido en esa terminal, mientras que el PID identifica al proceso en todo el sistema.

Para hacer referencia a un número de tarea se utiliza el símbolo `%`. Por ejemplo, `%1` es la tarea número 1.

##### Pasar un proceso a primer plano

El comando `fg` pasa a primer plano un proceso que se ejecuta en segundo plano o que está detenido. En la siguiente imagen hay dos procesos en segundo plano y se pasa el primero de ellos a primer plano:

![Paso de una tarea a primer plano con fg](img/ut7_proc_fg.png)

A partir de ese momento, la terminal queda ocupada por el proceso.

##### Detener y reanudar un proceso

Con **Ctrl + Z** detenemos el proceso que está en primer plano. La terminal queda libre y el proceso permanece a la espera. Podemos tener varios procesos detenidos al mismo tiempo:

![Procesos detenidos que muestra el comando jobs](img/ut7_proc_jobs_detenidos.png)

El signo `+` señala la tarea que utilizarán `fg` y `bg` si no indicamos ningún número, y el signo `-`, la siguiente.

Un proceso detenido se puede reanudar en primer plano con `fg` o en segundo plano con `bg`. En el siguiente ejemplo se detiene `sleep` y se reanuda en segundo plano:

![Proceso detenido y reanudado en segundo plano con bg](img/ut7_proc_bg.png)

Este procedimiento es muy útil cuando ejecutamos un comando largo y olvidamos añadir `&`: lo detenemos con **Ctrl + Z** y lo reanudamos en segundo plano con `bg`.

##### Mantener un proceso al cerrar la terminal

Al cerrar una terminal, los procesos que hemos iniciado en ella pueden finalizar. Para evitarlo se utiliza el comando `nohup`, que suele combinarse con `&`:

~~~bash
nohup ./copia.sh &
~~~

Si no indicamos otra cosa, los mensajes que muestre el comando se guardarán en el archivo `nohup.out` del directorio actual.

#### Finalización de procesos y envío de señales

En Linux, los procesos se controlan mediante **señales**. Una señal es una notificación que se envía a un proceso para comunicarle que ha ocurrido un evento o para solicitarle una acción. Las señales tienen un nombre y un número:

| Señal     | Número | Efecto                                                                           |
| --------- | ------ | -------------------------------------------------------------------------------- |
| `SIGTERM` | 15     | Solicita al proceso que termine de forma ordenada. Es la señal predeterminada.   |
| `SIGKILL` | 9      | Mata el proceso de forma inmediata. El proceso no puede ignorarla.               |
| `SIGSTOP` | 19     | Detiene el proceso.                                                              |
| `SIGCONT` | 18     | Reanuda un proceso detenido.                                                     |

Las opciones del Monitor del sistema que hemos visto envían estas mismas señales.

##### El comando `kill`

El comando `kill` envía una señal a un proceso. A pesar de su nombre, no sirve solo para matar procesos. Su sintaxis es la siguiente:

~~~bash
kill [-señal] proceso
~~~

La señal se puede indicar mediante su número o su nombre. El proceso se identifica por su PID o por su número de tarea precedido de `%`:

| Comando         | Descripción                                                              |
| --------------- | ------------------------------------------------------------------------ |
| `kill 6578`     | Solicita al proceso 6578 que termine.                                    |
| `kill -15 6578` | Es equivalente al anterior.                                              |
| `kill -TERM 6578` | Es equivalente a los anteriores, utilizando el nombre de la señal.     |
| `kill -9 6578`  | Mata el proceso 6578.                                                    |
| `kill -9 %1`    | Mata el proceso que tiene el número de tarea 1 en la terminal actual.    |

El procedimiento recomendado para cerrar un programa que no responde es el siguiente:

1. Localizar su PID, por ejemplo, con `ps aux | grep nombre`.
2. Enviarle la señal 15 con `kill PID`.
3. Esperar unos segundos y comprobar si ha terminado.
4. Si continúa en ejecución, enviarle la señal 9 con `kill -9 PID`.

En la siguiente imagen, el proceso 4902 es el intérprete `bash` de la terminal que estamos utilizando. Al ejecutar `kill -9 4902`, la terminal se cerrará:

![Localización del PID de bash y uso de kill -9](img/ut7_proc_kill.png)

Para finalizar un proceso de otro usuario debemos utilizar `sudo`.

##### El comando `killall`

El comando `killall` funciona de forma similar, pero identifica los procesos por su **nombre**. Envía la señal a todos los que se llamen igual:

| Comando                      | Descripción                                                     |
| ---------------------------- | --------------------------------------------------------------- |
| `killall firefox`            | Solicita que terminen todos los procesos llamados `firefox`.    |
| `killall -9 firefox`         | Mata todos los procesos llamados `firefox`.                     |
| `killall -i firefox`         | Pide confirmación antes de actuar sobre cada proceso.           |
| `sudo killall -u ana firefox` | Actúa solo sobre los procesos `firefox` de la usuaria `ana`.   |

> [!WARNING]
> Si se ejecuta `killall` con `sudo`, afecta a los procesos de todos los usuarios que tengan ese nombre. Debemos utilizarlo con precaución.

#### Modificación de la prioridad

Existen dos comandos para establecer el valor *nice*. Con `nice` se inicia un proceso con una prioridad determinada y con `renice` se cambia la de un proceso que ya se está ejecutando.

| Comando                      | Descripción                                                               |
| ---------------------------- | ------------------------------------------------------------------------- |
| `nice comando`               | Ejecuta un comando con un valor *nice* de 10.                             |
| `nice -n valor comando`      | Ejecuta un comando con el valor *nice* indicado.                          |
| `renice -n valor -p PID`     | Cambia el valor *nice* de un proceso en ejecución.                        |
| `renice -n valor -u usuario` | Cambia el valor *nice* de todos los procesos de un usuario.               |

Los valores de la tabla corresponden al caso habitual, en el que la terminal tiene un valor *nice* de 0.

En el siguiente ejemplo ejecutamos un script con una prioridad inferior a la normal, para que no moleste a los demás procesos:

~~~bash
nice -n 15 ./copia.sh
~~~

Para ejecutarlo con una prioridad superior a la normal necesitamos privilegios de administrador, ya que el valor es negativo:

~~~bash
sudo nice -n -10 ./copia.sh
~~~

Si el proceso ya se está ejecutando y su PID es 3144, podemos cambiar su prioridad con el siguiente comando:

~~~bash
sudo renice -n -10 -p 3144
~~~

También podemos cambiar la prioridad de todos los procesos del usuario `manuel`:

~~~bash
sudo renice -n 1 -u manuel
~~~

El resultado se comprueba en la columna `NI` de `ps -Al`, que muestra el valor *nice* de todos los procesos. En la siguiente imagen, algunos procesos del sistema tienen el valor -20, es decir, la máxima prioridad:

![Prioridad y valor nice de varios procesos en la salida de ps -Al](img/ut7_proc_ps_al.png)

Para comprobar cuánto tarda en ejecutarse un comando podemos utilizar `time`. De esta forma es posible comparar el tiempo que necesita con diferentes prioridades:

~~~bash
time ls -l
~~~

### Demostración y actividades prácticas

Las herramientas y los comandos de este capítulo se utilizarán en clase mediante demostraciones y actividades prácticas en Windows y Ubuntu. Como material de consulta se utilizará la documentación oficial:

- [Ayuda y aprendizaje de Windows](https://support.microsoft.com/es-es/windows)
- [Guía del escritorio de Ubuntu 24.04 LTS](https://help.ubuntu.com/24.04/ubuntu-help/index.html.es)

En Ubuntu también se puede consultar la ayuda de cada comando con `man`. Por ejemplo, `man kill` muestra el manual del comando `kill`.
