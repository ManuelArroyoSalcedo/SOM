# UT7. Administración básica de sistemas operativos

## 7.5. Gestión de los servicios del sistema

En el capítulo anterior hemos visto que en un equipo se ejecutan muchos procesos que no hemos iniciado nosotros. Una gran parte de ellos corresponde a los **servicios**: programas que trabajan en segundo plano para que podamos imprimir, conectarnos a la red, recibir actualizaciones o ejecutar tareas programadas.

En ocasiones es necesario actuar sobre ellos. Por ejemplo, si la impresora no responde, puede bastar con reiniciar el servicio de impresión; si hemos cambiado la configuración de un servicio, habrá que hacer que la vuelva a leer, y si hay un servicio que no se utiliza, podemos evitar que se inicie con el equipo.

En este capítulo estudiaremos qué son los servicios y cómo consultar su estado, iniciarlos, detenerlos y configurar su inicio. En Windows utilizaremos las herramientas gráficas y en Ubuntu, el comando `systemctl`.

### 7.5.1. Concepto de servicio

Un **servicio** es un programa que se ejecuta en segundo plano, normalmente sin interactuar con el usuario, y que ofrece una determinada funcionalidad al sistema operativo, a otros programas o a otros equipos de la red.

En Linux, los servicios se denominan también ***daemons*** o **demonios**. El nombre de muchos de ellos termina en la letra `d`, como `sshd` o `systemd`.

Es habitual relacionar los servicios solo con las redes, como ocurre con los servidores web o de archivos. Sin embargo, existen servicios de todo tipo:

| Función                                | Windows                       | Ubuntu            |
| -------------------------------------- | ----------------------------- | ----------------- |
| Gestionar la impresión                 | Cola de impresión             | `cups`            |
| Ejecutar tareas programadas            | Programador de tareas         | `cron`            |
| Gestionar las conexiones de red        | Varios servicios              | `NetworkManager`  |
| Gestionar los dispositivos Bluetooth   | Servicio de compatibilidad con Bluetooth | `bluetooth` |
| Registrar los eventos del sistema      | Registro de eventos de Windows | `systemd-journald` |

#### Diferencias entre un servicio y una aplicación

Los servicios y las aplicaciones son programas y, cuando se ejecutan, ambos dan lugar a procesos. La diferencia está en su finalidad y en la forma de utilizarlos:

| Característica               | Aplicación                                 | Servicio                                                  |
| ---------------------------- | ------------------------------------------ | --------------------------------------------------------- |
| Quién lo inicia              | Normalmente, el usuario.                   | Normalmente, el sistema operativo.                        |
| Interacción con el usuario   | Directa, a través de una ventana o de la terminal. | Normalmente, ninguna.                             |
| Inicio de sesión             | Necesita que un usuario haya iniciado sesión. | Puede funcionar aunque nadie haya iniciado sesión.     |
| Cuenta con la que se ejecuta | La del usuario que lo inicia.              | Normalmente, una cuenta del sistema.                      |
| Finalización                 | Cuando el usuario la cierra.               | Cuando se detiene el servicio o se apaga el equipo.       |

Las cuentas que utilizan los servicios son algunas de las que estudiamos en el apartado 7.2.3, como `Servicio local` en Windows o `www-data` en Ubuntu.

#### Estado actual y tipo de inicio de un servicio

Para gestionar un servicio debemos distinguir dos aspectos que se confunden con frecuencia:

- **El estado actual** indica si el servicio está funcionando en este momento. Puede estar en ejecución o detenido.
- **El tipo de inicio** indica qué ocurrirá la próxima vez que se inicie el equipo. El servicio puede iniciarse automáticamente o no hacerlo.

Son dos aspectos **independientes**. Un servicio puede estar en ejecución y no iniciarse automáticamente, o estar detenido ahora y volver a iniciarse con el equipo:

| Lo que queremos hacer                                | Qué debemos cambiar                    |
| ---------------------------------------------------- | -------------------------------------- |
| Detener un servicio hasta que se reinicie el equipo  | Solo el estado actual                  |
| Evitar que un servicio se inicie con el equipo       | Solo el tipo de inicio                 |
| Dejar de utilizar un servicio desde este momento     | El estado actual y el tipo de inicio   |

Por ejemplo, si detenemos un servicio que tiene un inicio automático, volverá a funcionar después de reiniciar el equipo. Del mismo modo, si cambiamos su tipo de inicio para que no se inicie, seguirá en ejecución hasta que lo detengamos o apaguemos el equipo.

#### Dependencias entre servicios

Algunos servicios necesitan que otros estén funcionando. Esta relación se denomina **dependencia**. Un servicio que comparte archivos en la red, por ejemplo, necesita que los servicios de red estén activos.

Las dependencias influyen en la gestión de los servicios de dos maneras:

- Al **iniciar** un servicio, el sistema inicia también los servicios que este necesita.
- Al **detener** un servicio, pueden detenerse o dejar de funcionar correctamente los que dependen de él.

Por este motivo, antes de detener o deshabilitar un servicio conviene comprobar qué otros servicios dependen de él.

### 7.5.2. Activación y desactivación de servicios en Windows

En Windows gestionaremos los servicios mediante las herramientas gráficas. Para modificarlos se necesitan privilegios de administrador.

#### La consola Servicios

La consola **Servicios** es la herramienta principal. Podemos abrirla buscando «Servicios» en el menú Inicio o ejecutando `services.msc`. También se encuentra dentro de **Administración de equipos**.

Muestra una lista con todos los servicios instalados y la siguiente información sobre cada uno:

| Columna                  | Significado                                                          |
| ------------------------ | -------------------------------------------------------------------- |
| **Nombre**               | Nombre del servicio.                                                 |
| **Descripción**          | Función que realiza y, a veces, consecuencias de detenerlo.          |
| **Estado**               | Indica si está en ejecución. Si está detenido, la columna aparece vacía. |
| **Tipo de inicio**       | Forma en que se inicia.                                              |
| **Iniciar sesión como**  | Cuenta con la que se ejecuta.                                        |

##### Iniciar, detener y reiniciar un servicio

Al hacer clic con el botón derecho sobre un servicio, aparecen las acciones que podemos realizar:

| Acción        | Efecto                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------- |
| **Iniciar**   | Pone en funcionamiento un servicio detenido.                                                 |
| **Detener**   | Detiene un servicio en ejecución.                                                            |
| **Pausar**    | Interrumpe temporalmente su actividad. Solo está disponible en algunos servicios.            |
| **Reanudar**  | Continúa la actividad de un servicio en pausa.                                               |
| **Reiniciar** | Detiene el servicio y lo vuelve a iniciar. Suele resolver los problemas de funcionamiento.   |

Las acciones que no se pueden realizar aparecen desactivadas. Algunos servicios esenciales no permiten que se detengan.

Un ejemplo habitual es el de la impresora que no imprime porque la cola de documentos se ha quedado bloqueada. En muchos casos, el problema se resuelve al reiniciar el servicio **Cola de impresión**.

##### Cambiar el tipo de inicio

Si hacemos doble clic sobre un servicio, se abren sus propiedades. En la pestaña **General** podemos elegir el tipo de inicio:

| Tipo de inicio                        | Comportamiento                                                                            |
| ------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Automático**                        | Se inicia durante el arranque del equipo.                                                 |
| **Automático (inicio retrasado)**     | Se inicia poco después del arranque, para no ralentizarlo.                                |
| **Manual**                            | Se inicia solo cuando lo necesita un usuario, un programa u otro servicio.                |
| **Deshabilitado**                     | No se puede iniciar, ni siquiera de forma manual, hasta que se cambie el tipo de inicio.  |

El cambio no afecta al estado actual del servicio. Para dejar de utilizar un servicio desde este momento, debemos seleccionar el tipo de inicio adecuado y, además, pulsar **Detener**.

Cuando no estamos seguros de si un servicio es necesario, es preferible elegir **Manual** en lugar de **Deshabilitado**. De esta forma, Windows podrá iniciarlo si lo necesita.

##### Otras propiedades de un servicio

La ventana de propiedades contiene otras pestañas:

| Pestaña            | Contenido                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------- |
| **Iniciar sesión** | Cuenta que utiliza el servicio. Normalmente no debe modificarse.                              |
| **Recuperación**   | Acciones que realizará Windows si el servicio falla, como reiniciarlo.                        |
| **Dependencias**   | Servicios que necesita para funcionar y servicios que dependen de él.                         |

La pestaña **Dependencias** debe consultarse antes de detener un servicio. En cualquier caso, si otros servicios en ejecución dependen de él, Windows nos avisará de que también se detendrán.

#### Los servicios en el Administrador de tareas

El **Administrador de tareas** dispone de un apartado **Servicios** que muestra el nombre de cada servicio, su PID y su estado. Haciendo clic con el botón derecho podemos iniciarlo, detenerlo o reiniciarlo, y también acceder al proceso correspondiente.

Es una forma rápida de actuar sobre un servicio, pero no permite cambiar su tipo de inicio. Para ello debemos utilizar la consola **Servicios**.

### 7.5.3. Activación y desactivación de servicios en Ubuntu

En Ubuntu, los servicios se gestionan desde la terminal.

#### systemd y las unidades de servicio

**systemd** es el sistema que se encarga del arranque y de la administración de los servicios en Ubuntu y en la mayoría de las distribuciones de Linux actuales. Es el primer proceso que se inicia, con el PID 1, y pone en marcha los demás servicios.

Los elementos que administra systemd se denominan **unidades**. Existen varios tipos, que se distinguen por su extensión. En este capítulo trabajaremos con las **unidades de servicio**, cuyo nombre termina en `.service`. Por ejemplo, la unidad del servicio de impresión es `cups.service`.

Cuando trabajamos con servicios no es necesario escribir la extensión: `cups` y `cups.service` son equivalentes.

La siguiente tabla relaciona los conceptos que hemos estudiado con los términos que utiliza systemd:

| Concepto                 | Término de systemd            | Significado                                                |
| ------------------------ | ----------------------------- | ---------------------------------------------------------- |
| Estado actual            | *active*                      | El servicio está activo, normalmente en ejecución.         |
|                          | *inactive*                    | El servicio está detenido.                                 |
|                          | *failed*                      | El servicio ha fallado.                                    |
| Tipo de inicio           | *enabled*                     | Está habilitado: se inicia con el equipo.                  |
|                          | *disabled*                    | Está deshabilitado: no se inicia con el equipo.            |
|                          | *static*                      | No se puede habilitar directamente. Lo inician otras unidades. |

A diferencia de lo que ocurre en Windows, un servicio deshabilitado en Ubuntu **sí se puede iniciar manualmente**. Que esté deshabilitado solo significa que no se iniciará automáticamente con el equipo.

#### Mediante la línea de comandos (`systemctl`)

El comando `systemctl` permite consultar y administrar los servicios. Su sintaxis es la siguiente:

~~~bash
systemctl acción servicio
~~~

Para consultar información no se necesitan privilegios. En cambio, para modificar un servicio debemos utilizar `sudo`.

##### Listar los servicios

| Comando                                            | Descripción                                                              |
| -------------------------------------------------- | ------------------------------------------------------------------------ |
| `systemctl list-units --type=service`              | Muestra los servicios que systemd tiene cargados y activos o con fallos. |
| `systemctl list-units --type=service --all`        | Incluye también los servicios inactivos.                                 |
| `systemctl list-units --type=service --state=failed` | Muestra solo los servicios que han fallado.                            |
| `systemctl list-unit-files --type=service`         | Muestra todos los servicios instalados y su tipo de inicio.              |
| `systemctl list-unit-files --type=service --state=enabled` | Muestra solo los servicios habilitados.                          |

La opción `--type` se puede abreviar como `-t`, y `--all`, como `-a`.

La diferencia entre las dos acciones se corresponde con lo que estudiamos en el apartado 7.5.1: `list-units` informa del **estado actual** y `list-unit-files`, del **tipo de inicio**.

Cuando la lista no cabe en la pantalla, se puede recorrer con las teclas de dirección. Para salir se pulsa `q`.

##### Consultar el estado de un servicio

| Comando                         | Descripción                                             |
| ------------------------------- | ------------------------------------------------------- |
| `systemctl status servicio`     | Muestra información detallada sobre el servicio.        |
| `systemctl is-active servicio`  | Indica si el servicio está activo.                      |
| `systemctl is-enabled servicio` | Indica si el servicio está habilitado.                  |
| `systemctl is-failed servicio`  | Indica si el servicio ha fallado.                       |

Por ejemplo, para consultar el servicio de impresión escribiremos:

~~~bash
systemctl status cups
~~~

Las primeras líneas del resultado serán similares a las siguientes:

~~~text
● cups.service - CUPS Scheduler
     Loaded: loaded (/usr/lib/systemd/system/cups.service; enabled; preset: enabled)
     Active: active (running)
   Main PID: 1045 (cupsd)
~~~

En ellas encontramos la información más importante:

- **`Loaded`:** indica si se ha cargado la configuración del servicio y si está habilitado (`enabled`).
- **`Active`:** indica su estado actual. En este caso, está en ejecución.
- **`Main PID`:** muestra el PID de su proceso principal.

Al final del resultado aparecen los últimos mensajes que ha registrado el servicio. Son muy útiles para averiguar por qué ha fallado.

##### Iniciar, detener y reiniciar un servicio

Los siguientes comandos modifican el **estado actual** del servicio:

| Comando                            | Descripción                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| `sudo systemctl start servicio`    | Inicia el servicio.                                                            |
| `sudo systemctl stop servicio`     | Detiene el servicio.                                                           |
| `sudo systemctl restart servicio`  | Detiene el servicio y lo vuelve a iniciar.                                     |
| `sudo systemctl reload servicio`   | Hace que el servicio vuelva a leer su configuración sin detenerse.             |

No todos los servicios admiten la acción `reload`. Si un servicio no la admite, tendremos que utilizar `restart`.

Estos comandos no suelen mostrar ningún mensaje si se ejecutan correctamente. Por ello, conviene comprobar después el resultado:

~~~bash
sudo systemctl restart cups
systemctl is-active cups
~~~

> [!NOTE]
> Al detener algunos servicios, como `cups`, puede aparecer un aviso que indica que otras unidades pueden volver a activarlo. Esto significa que systemd lo iniciará de nuevo cuando algún programa lo necesite.

##### Habilitar y deshabilitar un servicio

Los siguientes comandos modifican el **tipo de inicio** del servicio:

| Comando                                 | Descripción                                                        |
| --------------------------------------- | ------------------------------------------------------------------ |
| `sudo systemctl enable servicio`        | Hace que el servicio se inicie con el equipo.                      |
| `sudo systemctl disable servicio`       | Evita que el servicio se inicie con el equipo.                     |
| `sudo systemctl enable --now servicio`  | Habilita el servicio y, además, lo inicia en este momento.         |
| `sudo systemctl disable --now servicio` | Deshabilita el servicio y, además, lo detiene en este momento.     |

Sin la opción `--now`, estos comandos no modifican el estado actual.

Veamos un ejemplo con el servicio `cron`, que ejecuta las tareas programadas que estudiamos en la UT5. Con los siguientes comandos lo detenemos, evitamos que se inicie con el equipo y comprobamos el resultado:

~~~bash
sudo systemctl disable --now cron
systemctl is-active cron
systemctl is-enabled cron
~~~

Las dos últimas órdenes mostrarán `inactive` y `disabled`. Mientras el servicio esté detenido, no se ejecutará ninguna de las tareas programadas con `crontab`. Para volver a la situación inicial escribiremos:

~~~bash
sudo systemctl enable --now cron
~~~

### 7.5.4. Precauciones al modificar los servicios del sistema

Una modificación incorrecta de los servicios puede dejar el equipo sin red, sin sonido o sin actualizaciones de seguridad, e incluso impedir que arranque con normalidad. Para reducir los riesgos, debemos seguir estas recomendaciones:

- **Averiguar qué hace el servicio** antes de modificarlo. Podemos leer su descripción o consultar la documentación oficial.
- **Comprobar sus dependencias**, para saber a qué otros servicios puede afectar el cambio.
- **Anotar la configuración inicial**, es decir, su estado y su tipo de inicio. Así podremos volver a ella si surge algún problema.
- **Modificar los servicios de uno en uno** y comprobar el funcionamiento del equipo después de cada cambio. Si modificamos varios a la vez, será difícil saber cuál ha causado el problema.
- **Detener el servicio antes de deshabilitarlo.** Si al detenerlo aparece algún problema, bastará con volver a iniciarlo o con reiniciar el equipo.
- **No deshabilitar servicios de seguridad**, como el antivirus, el cortafuegos o las actualizaciones, para mejorar el rendimiento.

También debemos desconfiar de las listas de Internet que recomiendan deshabilitar muchos servicios para acelerar el equipo. La mejora suele ser muy pequeña y un servicio innecesario en un equipo puede ser imprescindible en otro.

Por otra parte, deshabilitar un servicio que realmente no se utiliza tiene ventajas. Se reduce el consumo de recursos y, sobre todo, se mejora la seguridad, ya que hay menos programas que un atacante pueda aprovechar. Esto es especialmente importante en los servicios que aceptan conexiones de otros equipos.

Si después de un cambio Windows no se inicia correctamente, podemos utilizar el **modo seguro**, que arranca solo con los servicios esenciales. En Ubuntu se puede utilizar el **modo de recuperación**. Ambos se explican en el apartado 5.3 de la UT5. Desde ellos podremos deshacer la modificación.

La siguiente tabla resume las operaciones que hemos estudiado en este capítulo:

| Operación                              | Windows (consola Servicios)                     | Ubuntu                             |
| -------------------------------------- | ----------------------------------------------- | ---------------------------------- |
| Ver los servicios                      | Lista principal                                 | `systemctl list-units --type=service` |
| Consultar un servicio                  | Doble clic sobre el servicio                    | `systemctl status servicio`        |
| Iniciar                                | **Iniciar**                                     | `sudo systemctl start servicio`    |
| Detener                                | **Detener**                                     | `sudo systemctl stop servicio`     |
| Reiniciar                              | **Reiniciar**                                   | `sudo systemctl restart servicio`  |
| Hacer que se inicie con el equipo      | Tipo de inicio **Automático**                   | `sudo systemctl enable servicio`   |
| Evitar que se inicie con el equipo     | Tipo de inicio **Manual** o **Deshabilitado**   | `sudo systemctl disable servicio`  |

### Demostración y actividades prácticas

Las herramientas y los comandos de este capítulo se utilizarán en clase mediante demostraciones y actividades prácticas en Windows y Ubuntu, preferiblemente en máquinas virtuales. Como material de consulta se utilizará la documentación oficial:

- [Ayuda y aprendizaje de Windows](https://support.microsoft.com/es-es/windows)
- [Manual de `systemctl` en Ubuntu 24.04 (en inglés)](https://manpages.ubuntu.com/manpages/noble/man1/systemctl.1.html)
