# UT4 Configuración básica de sistemas operativos

## 4.2. Interfaces de usuario

Para utilizar un ordenador necesitamos comunicarnos con el sistema operativo: abrir archivos, ejecutar programas, modificar opciones o apagar el equipo. Esta comunicación se realiza mediante una **interfaz de usuario**.

Una **interfaz de usuario** es el medio de comunicación entre una persona y un sistema informático que permite interactuar con él, darle instrucciones y recibir información sobre los resultados de las operaciones realizadas. 

Por ejemplo, mediante una interfaz de usuario podemos:

- Mover el ratón y hacer clic en un icono.
- Seleccionar una opción de un menú.
- Escribir comandos mediante el teclado.
- Interactuar con una pantalla táctil.
- Recibir mensajes y notificaciones del sistema.

### 4.2.1. Tipos de interfaces de usuario

Los principales tipos de interfaces de usuario utilizados para interactuar con los sistemas operativos son:

- **Interfaz de línea de comandos (CLI - *Command Line Interface*)**
- **Interfaz gráfica de usuario (GUI -  *Graphical User Interface*)**

#### Interfaz de línea de comandos (CLI)

La **interfaz de comandos (CLI)** permite introducir órdenes escritas, denominadas **comandos**, para realizar operaciones. Normalmente se utiliza a través de una terminal y un intérprete de comandos.

Sus principales características son:

- Permite ejecutar órdenes de forma precisa y combinar operaciones.
- Resulta especialmente útil para administrar el sistema y automatizar tareas repetitivas.
- Puede utilizarse sin disponer de un escritorio gráfico y suele necesitar pocos recursos.
- Requiere aprender los comandos y su sintaxis, por lo que puede resultar menos intuitiva al principio.

En Ubuntu se utiliza habitualmente **Bash**; en Windows encontramos **CMD** y **PowerShell**.

#### Interfaz gráfica de usuario (GUI)

La **interfaz gráfica (GUI)** permite interactuar con el sistema mediante elementos visuales, como ventanas, iconos, menús y botones. Las operaciones se realizan principalmente con el ratón, el teclado o una pantalla táctil.

Sus principales características son:

- Facilita la navegación y el aprendizaje de las operaciones habituales.
- Permite identificar visualmente archivos, aplicaciones y opciones de configuración.
- Suele consumir más recursos que una interfaz exclusivamente textual.
- Es adecuada para el uso cotidiano del ordenador, aunque determinadas operaciones avanzadas pueden resultar más ágiles mediante comandos.

Encontramos ejemplos de GUI en el escritorio de **Windows** y en el entorno **GNOME de Ubuntu**.

#### Comparación entre CLI y GUI

| Característica | CLI (línea de comandos) | GUI (interfaz gráfica) |
| --- | --- | --- |
| Forma de interacción | Órdenes escritas | Ventanas, iconos, menús y otros controles |
| Aprendizaje inicial | Requiere conocer comandos y su sintaxis | Generalmente más intuitiva |
| Recursos necesarios | Habitualmente menores | Habitualmente mayores |
| Automatización | Muy adecuada para tareas repetitivas y scripts | Depende de las herramientas disponibles |
| Usos frecuentes | Administración, diagnóstico y automatización | Uso cotidiano, aplicaciones y configuración visual |

La elección entre ambas depende de la tarea. **Una interfaz no es siempre mejor que la otra**: son dos formas complementarias de utilizar el sistema operativo.

### 4.2.2. Interfaz de línea de comandos (CLI)

Para interactuar con el sistema operativo mediante órdenes escritas, denominadas **comandos**, se necesitan dos elementos: un **intérprete de comandos (shell)** y un **terminal**.

Los sistemas operativos de escritorio, como Windows y Ubuntu, normalmente disponen de una interfaz gráfica que proporciona herramientas para introducir comandos mediante una ventana de terminal.

Sin embargo, también es posible trabajar con un sistema operativo que no disponga de interfaz gráfica o que la tenga deshabilitada. En estos casos, el usuario puede introducir órdenes directamente desde un entorno de texto, sin necesidad de utilizar una interfaz gráfica.

#### Intérprete de comandos (*shell*)

El **intérprete de comandos**, también llamado *shell*, es un programa que recibe las órdenes del usuario, las interpreta y permite su ejecución. Después presenta los resultados o los mensajes correspondientes.

Entre los intérpretes más conocidos encontramos:

- **Linux y Ubuntu:** Bash, Zsh, Sh y Fish.
- **Windows:** CMD y PowerShell.

Por ejemplo, Bash interpreta órdenes como `ls` o `cd`, mientras que CMD permite utilizar órdenes como `dir` y `cd`.

#### Terminal y emulador de terminal

La **terminal** es el medio a través del cual el usuario introduce comandos y observa sus resultados. Cuando trabajamos dentro de un escritorio gráfico, normalmente utilizamos un **emulador de terminal**, es decir, una aplicación que proporciona una ventana para interactuar con el intérprete de comandos.

Algunos ejemplos son:

- **Ubuntu:** GNOME Terminal, Tilix o Konsole.
- **Windows:** Windows Terminal y las ventanas de consola que permiten utilizar CMD o PowerShell.

La distinción principal es que **la terminal facilita la interacción**, mientras que **el intérprete procesa las órdenes**. Ambos elementos colaboran, pero no son lo mismo.

#### Trabajo sin entorno gráfico

También es posible utilizar una interfaz de texto sin abrir un escritorio gráfico. Esto ocurre, por ejemplo, en las **consolas virtuales de Linux**, en algunos **entornos de recuperación** o al administrar **servidores sin escritorio**.

Cuando accedemos a un equipo remoto mediante **SSH**, podemos trabajar con la shell de ese equipo desde una terminal local, aunque el ordenador desde el que nos conectamos tenga un entorno gráfico.

#### El *prompt*

El **prompt** es el indicador que muestra el intérprete cuando está preparado para recibir una orden. Puede incluir información como el usuario, el nombre del equipo o el directorio de trabajo actual.

Ejemplo en Ubuntu con Bash:

```text
usuario@equipo:~$
```

Ejemplo en Windows con CMD:

```text
C:\Users\usuario>
```

#### Estructura de un comando

Un comando puede incluir el nombre de la orden, **opciones** que modifican su comportamiento y **parámetros o argumentos** que indican sobre qué debe actuar:

```text
comando opciones argumentos
```

Por ejemplo, en Ubuntu:

```bash
ls -l /home
```

En este caso, `ls` muestra contenido de directorios, `-l` solicita un formato detallado y `/home` indica el directorio que se desea consultar.

En Windows, un ejemplo sencillo es:

```cmd
dir C:\Windows
```

La orden `dir` muestra el contenido del directorio `C:\Windows`.

#### Ejemplos básicos de comandos

| Acción | Ubuntu (Bash) | Windows (CMD) |
| --- | --- | --- |
| Mostrar el directorio actual | `pwd` | `cd` |
| Mostrar archivos y directorios | `ls` | `dir` |
| Cambiar de directorio | `cd /home` | `cd C:\Windows` |

Estos ejemplos sirven únicamente para conocer el funcionamiento de una CLI. **En esta unidad realizaremos la mayor parte de las tareas mediante interfaces gráficas**.

### 4.2.3. Interfaces gráficas (GUI)

La **interfaz gráfica de usuario** es la forma de interacción más habitual en los ordenadores personales. En lugar de escribir órdenes para cada operación, el usuario puede seleccionar elementos visuales y trabajar con varias aplicaciones a través de ventanas.

Las interfaces gráficas facilitan el manejo del ordenador porque presentan opciones reconocibles y permiten realizar acciones como **hacer clic, arrastrar y soltar**. De este modo, reducen la necesidad de memorizar comandos.

#### Elementos principales de una interfaz gráfica

Aunque Windows y Ubuntu presentan interfaces gráficas diferentes, ambos sistemas operativos comparten numerosos elementos que permiten al usuario interactuar con ellos.

- **Escritorio:** espacio de trabajo principal del entorno gráfico.
- **Ventanas:** áreas en las que se muestran aplicaciones, documentos y herramientas.
- **Iconos y accesos directos:** elementos visuales que representan archivos, aplicaciones o ubicaciones.
- **Menús y botones:** controles que permiten seleccionar y ejecutar acciones.
- **Barra de tareas o *dock*:** elementos para acceder a aplicaciones y cambiar entre ellas.
- **Gestor de archivos:** aplicación para examinar carpetas y realizar operaciones sobre archivos.

#### Interfaces gráficas de Windows y Ubuntu

**Windows** organiza el acceso a las aplicaciones y ventanas mediante elementos como el **menú Inicio**, la **barra de tareas**, el **Explorador de archivos** y la aplicación **Configuración**.

Una característica de los sistemas operativos Linux es que permiten utilizar diferentes entornos de escritorio, que determinan la apariencia y la organización de la interfaz gráfica. Entre los más conocidos se encuentran GNOME, KDE Plasma, Xfce y Cinnamon. Ubuntu utiliza GNOME de forma predeterminada, aunque es posible instalar otros entornos de escritorio y cambiar entre ellos.

**Ubuntu**, en su edición de escritorio habitual, utiliza **GNOME**, que dispone de un panel superior, un *dock*, una vista de **Actividades**, un gestor de archivos y herramientas gráficas de configuración.

Pese a sus diferencias de apariencia y organización, ambos sistemas permiten realizar operaciones semejantes, como abrir aplicaciones, personalizar el escritorio y gestionar documentos. Para aprender los pasos concretos de cada operación utilizaremos la **documentación oficial de Windows y Ubuntu**.



#### Comandos para instalar otros escritorios en Ubuntu. 

<u>A partir de Ubuntu 24.</u>

KDE Plasma

```bash
sudo apt install kde-standard
```

Xfce

```bash
sudo apt install xfce4 xfce4-goodies
```

Cinnamon

```bash
sudo apt install cinnamon-desktop-environment
```

MATE

```bash
sudo apt install ubuntu-mate-desktop
```
