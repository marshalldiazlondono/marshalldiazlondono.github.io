---
title: "Guía paso a paso: Cómo compilar e instalar SWASH"
author: Marshall D.L
date: 2026-12-23
categories:
  - SWASH
  - Tutorial
  - Guía
toc: true
---
Compilación aislada con \*\*Micromamba\*\*, \*\*GNU Fortran\*\* y \*\*MPICH\*\* para arquitectura Intel/AMD (`x86_64`) — sin conflictos con Delft3D ni otros modelos hidrodinámicos.

| Especificación Técnica | Configuración Validada en Esta Guía |

|---|---|

| \*\*Modelo numérico\*\* | SWASH (\*Simulating WAves till SHore\* — TU Delft), probado en versión 12.01 (modos 1D, 2D y 3D) |

| \*\*Sistema operativo y arquitectura\*\* | Windows 10 / 11 con WSL2 (Ubuntu Linux) sobre procesador Intel o AMD de 64 bits (`x86_64`) |

| \*\*Aislamiento de librerías\*\* | Micromamba (entorno exclusivo `~/micromamba/envs/swash` con `RPATH` incrustado y aislamiento automático de `LD_LIBRARY_PATH`) |

| \*\*Compilador y paralelismo\*\* | GNU Fortran (`gfortran`) + MPICH (lanzador HYDRA) + CMake + Ninja |

| \*\*Postproceso y NetCDF\*\* | Python 3.12 integrado en el entorno con SciPy, Xarray y NetCDF4 (conversión directa de `.mat` a `.nc`) |

| \*\*Público objetivo\*\* | Estudiantes que inician en modelación numérica, docentes e investigadores con múltiples modelos instalados |

&gt; \*\*¿Cómo usar esta guía sin equivocarte?\*\*

&gt; 1. Cada comando de terminal está escrito en \*\*una sola línea independiente\*\*. Usa el botón de copiar en la esquina superior derecha de cada bloque y pégalo de una sola vez en Ubuntu (WSL).

&gt; 2. Ejecuta una línea a la vez y compara tu pantalla con la \*\*Salida esperada\*\* antes de pasar a la siguiente.

&gt; 3. Si tu computadora ya tiene instalado otro modelo (como Delft3D, SWAN o XBeach), esta guía \*\*no\*\* instalará compiladores ni librerías MPI en tu sistema global (`/usr/bin`) y protegerá tus variables existentes.

### Mapa de ruta de la guía (tiempo estimado: 20 a 30 minutos)

| Módulo | Objetivo Principal | Tiempo |

|---|---|---|

| \*\*Módulo 0\*\* | Conceptos esenciales y glosario didáctico para principiantes | 5 min |

| \*\*Módulo 1\*\* | Preparación de Windows y WSL2 (solo si partes desde cero) | 5 min |

| \*\*Módulo 2\*\* | Auditoría inicial del equipo y verificación de arquitectura | 2 min |

| \*\*Módulo 3\*\* | Instalación y configuración segura de Micromamba | 3 min |

| \*\*Módulo 4\*\* | Creación del entorno aislado `swash` y protección de `LD_LIBRARY_PATH` | 4 min |

| \*\*Módulo 5\*\* | Descarga, configuración (CMake) y compilación paralela de SWASH | 4 min |

| \*\*Módulo 6\*\* | Caso de prueba 3D en paralelo (MPI) y conversión de salida a NetCDF | 4 min |

| \*\*Módulo 7\*\* | Miniguía práctica para crear y ejecutar escenarios reales (1D, 2D y 3D) | Lectura |

| \*\*Módulos 8 y 9\*\* | Catálogo de errores reales, escalabilidad a otros modelos y ficha rápida | Referencia |

---

## Módulo 0: Fundamentos y glosario para quienes inician

\*\*SWASH\*\* (\*Simulating WAves till SHore\*) es un modelo numérico hidrodinámico de código abierto desarrollado por la Universidad Técnica de Delft (TU Delft). Resuelve las ecuaciones de aguas someras no hidrostáticas (derivadas de Navier-Stokes), lo que le permite simular con gran precisión la propagación del oleaje, la refracción, la difracción, la rotura, el remonte (\*run-up\*), la interacción con estructuras costeras o arrecifes, y las corrientes inducidas por el oleaje en 1D, 2D y 3D (multicapa).

Para un estudiante que apenas comienza, instalar un modelo científico puede parecer intimidante porque no existe un botón clásico de *Siguiente &gt; Siguiente &gt; Finalizar*. En su lugar, descargamos el código fuente (texto en Fortran) y lo compilamos para que se adapte exactamente a nuestro procesador. La siguiente tabla resume cada componente para que sepas siempre qué estás haciendo y por qué:

| Concepto / Herramienta | Explicación clara y rol dentro del proceso |

|---|---|

| \*\*WSL2 (Windows Subsystem for Linux)\*\* | Subsistema oficial de Microsoft que ejecuta un núcleo Linux real (Ubuntu) dentro de Windows. Permite usar herramientas científicas de Linux con rendimiento casi nativo sin particionar el disco. |

| \*\*Arquitectura Intel `x86_64`\*\* | Familia de procesadores de 64 bits estándar en PCs y portátiles (tanto Intel Core como AMD Ryzen). En Linux se identifica con el código `x86_64`. |

| \*\*Compilador Fortran (`gfortran`)\*\* | SWASH está programado en lenguaje Fortran. El compilador traduce cientos de archivos de código fuente (`.f90`) a un ejecutable binario (`swash.exe`) que el procesador entiende. |

| \*\*MPI y MPICH (HYDRA)\*\* | *Message Passing Interface*. Permite dividir una malla de simulación en varios bloques y calcularlos simultáneamente en múltiples núcleos de la CPU. Usamos MPICH porque su lanzador (HYDRA) es sumamente estable en WSL2. |

| \*\*CMake y Ninja\*\* | CMake analiza tu sistema y genera el plan de compilación; Ninja ejecuta ese plan compilando múltiples archivos en paralelo de forma veloz. |

| \*\*Micromamba\*\* | Gestor ligero de entornos aislados. Crea una carpeta independiente (`~/micromamba/envs/swash`) con su propio Fortran, MPI, CMake y Python. Así, instalar SWASH jamás rompe Delft3D u otros programas. |

| \*\*`PATH`\*\* | Lista de carpetas donde Linux busca los programas cuando escribes un comando. Al activar `swash`, su carpeta `bin/` pasa al primer lugar de la lista. |

| \*\*`LD_LIBRARY_PATH` y `RPATH`\*\* | Mecanismos que indican dónde buscar librerías dinámicas (`.so`) al ejecutar un programa. Fijar `RPATH` al compilar y limpiar `LD_LIBRARY_PATH` al activar `swash` evita mezclas silenciosas entre librerías de distintos modelos. |

| \*\*Salidas `.mat` vs NetCDF (`.nc`)\*\* | SWASH exporta matrices nativamente en formato MATLAB (`.mat`), ASCII y VTK, pero no compila soporte nativo para NetCDF. Por eso incluimos Python (SciPy + Xarray + NetCDF4) para convertir `.mat` a `.nc` automáticamente. |

&gt; \*\*Regla de oro de rendimiento en WSL2: ¿Dónde guardar tus proyectos?\*\*

&gt; En WSL2 existen dos mundos de archivos: el sistema nativo de Linux (tu carpeta personal `~`, equivalente a `/home/tu_usuario`) y los discos de Windows montados en `/mnt/c/`.

&gt;

&gt; Compila y ejecuta \*\*siempre\*\* tus simulaciones dentro del sistema de archivos de Linux (por ejemplo `~/src_modelos` y `~/simulaciones_swash`). Compilar o correr SWASH dentro de `/mnt/c/` puede ser entre 5 y 15 veces más lento debido a la traducción de permisos entre Windows y Linux.

&gt;

&gt; Cuando necesites ver o copiar tus resultados hacia Windows (para abrirlos en MATLAB, QGIS o Python en Windows), escribe `explorer.exe .` dentro de la carpeta en Ubuntu y se abrirá directamente en el Explorador de Windows.

---

## Módulo 1: Preparación de Windows y WSL2 (solo si partes desde cero)

Si ya tienes Ubuntu funcionando dentro de WSL2 en tu computadora (por ejemplo, si ya corres Delft3D en WSL), puedes saltar directamente al \*\*Módulo 2\*\*. Si estás instalando en una computadora nueva o empiezas desde cero, ejecuta estos pasos en \*\*Windows PowerShell como Administrador\*\* (clic derecho en el menú Inicio → *Terminal (Administrador)* o *Windows PowerShell (Administrador)*).

### Línea 1.1 — Instalar WSL2 junto con Ubuntu Linux (en PowerShell como Administrador)

\`\`\`powershell

wsl --install -d Ubuntu

\`\`\`

\* \*\*¿Qué hace exactamente esta línea?\*\*

  \* `wsl --install`: Activa automáticamente las características de virtualización de Windows (Plataforma de Máquina Virtual y Subsistema de Windows para Linux) e instala el núcleo WSL2.

  \* `-d Ubuntu`: Descarga e instala la distribución oficial de Ubuntu LTS. Al finalizar, Windows te pedirá reiniciar la computadora.

\*\*Salida esperada:\*\*

\`\`\`text

Installing: Windows Subsystem for Linux

Installing: Ubuntu

The requested operation is successful. Changes will not be effective until the system is rebooted.

\`\`\`

Tras reiniciar, se abrirá una ventana negra de Ubuntu pidiéndote crear un nombre de usuario (en minúsculas y sin espacios, por ejemplo `estudiante`) y una contraseña. \*\*Nota para principiantes:\*\* en Linux, cuando escribes la contraseña no aparecen asteriscos ni puntos en pantalla por seguridad; escríbela normalmente y presiona Enter.

### Línea 1.2 — Verificar que Ubuntu esté corriendo en WSL versión 2 (en PowerShell)

\`\`\`powershell

wsl --list --verbose

\`\`\`

\* \*\*¿Qué hace exactamente esta línea?\*\*

  \* `--list --verbose`: Muestra todas las distribuciones Linux instaladas, su estado actual y la versión de arquitectura WSL (debe decir `2` en la columna `VERSION`).

  \* \*\*Por qué importa:\*\* WSL1 emula llamadas del sistema y falla con varios compiladores y procesos MPI; WSL2 ejecuta un kernel Linux real y estable.

\*\*Salida esperada:\*\*

\`\`\`text

  NAME      STATE           VERSION

\* Ubuntu    Running         2

\`\`\`

\* \*\*Si no coincide:\*\* Si en `VERSION` aparece `1`, conviértelo a versión 2 ejecutando en PowerShell: `wsl --set-version Ubuntu 2`

&gt; \*\*Truco esencial para pegar comandos en la terminal de Ubuntu (WSL):\*\*

&gt; En la terminal de Linux, `Ctrl + C` cancela un programa en ejecución en lugar de copiar. Para pegar comandos copiados desde esta página hacia Ubuntu, haz \*\*clic derecho\*\* dentro de la ventana de Ubuntu o presiona `Ctrl + Shift + V`.

---

## Módulo 2: Auditoría inicial del sistema (sin modificar nada)

A partir de este módulo, \*\*todos los comandos se ejecutan dentro de tu terminal de Ubuntu (WSL)\*\*. Antes de instalar cualquier programa, haremos una inspección de solo lectura para verificar la arquitectura, comprobar herramientas básicas y detectar si existen librerías previas (como Delft3D o NetCDF) que debamos proteger.

### Línea 2.1 — Confirmar arquitectura de 64 bits (Intel/AMD)

\`\`\`bash

uname -m

\`\`\`

\* \*\*¿Qué hace?\*\* `uname` muestra información del sistema y del núcleo Linux; `-m` imprime únicamente la arquitectura de hardware (\*machine\*).

\*\*Salida esperada:\*\*

\`\`\`text

x86\_64

\`\`\`

\* \*\*Si no coincide:\*\* Si devuelve `aarch64` o `arm64`, tu equipo tiene procesador ARM (por ejemplo Snapdragon) y los paquetes de esta guía no son para Intel `x86_64`.

### Línea 2.2 — Verificar utilidades básicas de descarga y compresión

\`\`\`bash

for c in curl tar bzip2; do command -v "$c" || echo "FALTA: $c"; done

\`\`\`

\* \*\*¿Qué hace?\*\* Recorre los tres programas mínimos que necesita el instalador de Micromamba (`curl` descarga archivos; `tar` y `bzip2` descomprimen paquetes). `command -v` busca la ruta del programa; si no existe, el operador `||` imprime `FALTA: ...`.

\*\*Salida esperada:\*\*

\`\`\`text

/usr/bin/curl

/usr/bin/tar

/usr/bin/bzip2

\`\`\`

\* \*\*Si no coincide:\*\* Si alguno aparece como `FALTA`, instálalo ejecutando: `sudo apt update && sudo apt install -y curl tar bzip2`

### Línea 2.3 — Detectar rutas globales en `LD_LIBRARY_PATH` o en `~/.bashrc`

\`\`\`bash

echo "LD\_LIBRARY\_PATH=${LD\_LIBRARY\_PATH:-&lt;vacio&gt;}" &amp;&amp; grep -iE "LD\_LIBRARY\_PATH|MPI|delft|conda|mamba" \~/.bashrc || echo "Sin variables previas"

\`\`\`

\* \*\*¿Qué hace?\*\* Imprime el valor actual de `LD_LIBRARY_PATH` (o `<vacio>` si no está definida) y busca en `~/.bashrc` si algún modelo previo (como Delft3D o NetCDF) exportó rutas globales de librerías.

\*\*Salida esperada:\*\*

\`\`\`text

LD\_LIBRARY\_PATH=&lt;vacio&gt;

Sin variables previas

\`\`\`

*(O bien, si ya tienes Delft3D instalado, algo como* `LD_LIBRARY_PATH=/usr/local/lib:` *y líneas* `export LD_LIBRARY_PATH=...`*).*

\* \*\*Si no coincide:\*\* No borres nada de `~/.bashrc` aunque aparezcan rutas de Delft3D. En el Módulo 4 crearemos un script automático que neutraliza esa variable únicamente mientras usas SWASH y la restaura al salir.

### Línea 2.4 — Consultar cuántos núcleos físicos tiene tu procesador Intel dentro de WSL2

\`\`\`bash

lscpu | grep -E "Model name|Core\\(s\\)|Socket\\(s\\)|CPU\\(s\\):"

\`\`\`

\* \*\*¿Qué hace?\*\* `lscpu` lista las características del procesador y `| grep -E` filtra el modelo, los núcleos físicos por zócalo y el total de hilos lógicos.

\*\*Salida esperada:\*\*

\`\`\`text

CPU(s):                          16

Core(s) per socket:              8

Socket(s):                       1

Model name:                      Intel(R) Core(TM) i7-...

\`\`\`

\* \*\*Nota:\*\* Anota el número de `Core(s) per socket` (núcleos físicos). Ese valor será el máximo recomendable de procesos (`-np`) al correr simulaciones grandes en paralelo.

---

## Módulo 3: Instalación y configuración segura de Micromamba

En lugar de usar `sudo apt install` (que instala librerías globales y puede chocar con Delft3D o traer versiones obsoletas), instalaremos \*\*Micromamba\*\* en tu propia carpeta de usuario. Es un único binario liviano y rapidísimo compatible con los repositorios científicos de `conda-forge`.

### Línea 3.1 — Descargar e instalar Micromamba en tu carpeta personal (sin `sudo`)

\`\`\`bash

"${SHELL}" &lt;(curl -L [micro.mamba.pm/install.sh](http://micro.mamba.pm/install.sh))

\`\`\`

\* \*\*¿Qué hace?\*\* Descarga el script instalador oficial (`curl -L`) y lo ejecuta en tu intérprete actual (`bash`).

\* \*\*Preguntas interactivas durante la instalación:\*\* Te hará 4 preguntas rápidas; responde exactamente así:

  1\. `Micromamba binary folder? [~/.local/bin]` → presiona \*\*Enter\*\*

  2\. `Init shell (bash)? [Y/n]` → escribe \*\*`Y`\*\* y \*\*Enter\*\*

  3\. `Configure conda-forge? [Y/n]` → escribe \*\*`Y`\*\* y \*\*Enter\*\*

  4\. `Prefix location? [~/micromamba]` → presiona \*\*Enter\*\*

\*\*Salida esperada:\*\*

\`\`\`text

Running `shell init`, which:

 - modifies RC file: "/home/&lt;tu\_usuario&gt;/.bashrc"

 - generates config for root prefix: "/home/&lt;tu\_usuario&gt;/micromamba"

 - sets mamba executable to: "/home/&lt;tu\_usuario&gt;/.local/bin/micromamba"

Please restart your shell to activate micromamba or run: source \~/.bashrc

\`\`\`

### Línea 3.2 — Recargar la configuración de la terminal

\`\`\`bash

source \~/.bashrc

\`\`\`

\* \*\*¿Qué hace?\*\* Vuelve a leer `~/.bashrc` para habilitar el comando `micromamba` sin cerrar la ventana de Ubuntu. *(No imprime texto si todo sale bien).*

### Línea 3.3 — Fijar configuración global segura en `~/.mambarc`

\`\`\`bash

printf "channels:\\n  - conda-forge\\nchannel\_priority: strict\\nauto\_activate\_base: false\\n" &gt; \~/.mambarc

\`\`\`

\* \*\*¿Qué hace?\*\* Crea `~/.mambarc` con tres reglas esenciales:

  \* `channels: conda-forge`: Usa siempre el repositorio científico comunitario más actualizado y homogéneo.

  \* `channel_priority: strict`: Impide mezclar paquetes compilados de forma incompatible entre canales.

  \* `auto_activate_base: false`: Garantiza que, al abrir cualquier terminal nueva, Micromamba no tome el control automáticamente, dejando intacto tu sistema base (por ejemplo Delft3D).

### Línea 3.4 — Crear una carpeta ordenada para el código fuente de tus modelos

\`\`\`bash

mkdir -p \~/src\_modelos

\`\`\`

\* \*\*¿Qué hace?\*\* Crea `~/src_modelos` (`-p` evita errores si ya existe). Separar el código fuente de los binarios mantiene tu entorno ordenado si luego compilas SWAN, XBeach u otros modelos.

### Línea 3.5 — Verificación del Módulo 3

\`\`\`bash

micromamba --version &amp;&amp; micromamba config list

\`\`\`

\* \*\*¿Qué hace?\*\* Confirma que el binario funciona y que las tres reglas de `~/.mambarc` se cargaron correctamente.

\*\*Salida esperada:\*\*

\`\`\`text

2.x.x

channels:

  - conda-forge

channel\_priority: strict

auto\_activate\_base: false

\`\`\`

---

## Módulo 4: Creación del entorno aislado `swash` y protección de librerías

Aquí construimos la "caja fuerte" exclusiva de SWASH en `~/micromamba/envs/swash`. Todo lo que SWASH necesita para compilarse, correr en paralelo y exportar a NetCDF vivirá exclusivamente dentro de esta carpeta.

### Línea 4.1 — Crear el entorno `swash` con Fortran, MPICH, CMake, Ninja y Python/NetCDF

\`\`\`bash

micromamba create -n swash python=3.12 fortran-compiler c-compiler gfortran mpich cmake ninja make git perl scipy xarray netcdf4 -y

\`\`\`

\* \*\*¿Qué hace exactamente esta línea?\*\*

  \* `-n swash`: Asigna el nombre `swash` al nuevo entorno (`~/micromamba/envs/swash`).

   `fortran-compiler c-compiler gfortran`*: Instala GNU Fortran moderno y las herramientas de enlace (*linker\*) para `x86_64`.

   `mpich`*: Instala MPICH con el lanzador HYDRA.* \*Decisión crítica:\*\* OpenMPI 5 de `conda-forge` suele fallar en WSL2 con el error `PML add procs failed` al intentar usar redes UCX de clúster; MPICH funciona a la primera en WSL2.

  \* `cmake ninja make git perl`: Herramientas requeridas por el sistema de compilación oficial de SWASH (Perl preprocesa directivas del código fuente; CMake y Ninja compilan el ejecutable).

  \* `python=3.12 scipy xarray netcdf4`: Entorno de Python estable (sin advertencias experimentales de GIL de versiones 3.15+) para convertir salidas `.mat` a NetCDF (`.nc`).

  \* `-y`: Confirma automáticamente la descarga e instalación (tarda de 2 a 4 minutos según tu conexión).

\*\*Salida esperada:\*\*

\`\`\`text

...

Transaction finished

To activate this environment, use:

    micromamba activate swash

\`\`\`

### Línea 4.2 — Crear las carpetas de scripts automáticos de entrada y salida del entorno

\`\`\`bash

mkdir -p "$MAMBA\_ROOT\_PREFIX/envs/swash/etc/conda/activate.d" "$MAMBA\_ROOT\_PREFIX/envs/swash/etc/conda/deactivate.d"

\`\`\`

\* \*\*¿Qué hace?\*\* Crea las subcarpetas `activate.d` y `deactivate.d` dentro del entorno `swash`. Todo archivo `.sh` colocado ahí se ejecuta automáticamente al entrar o salir del entorno.

### Línea 4.3 — Script que limpia temporalmente `LD_LIBRARY_PATH` al activar `swash`

\`\`\`bash

printf 'export *OLD*LD\_LIBRARY\_PATH="$LD\_LIBRARY\_PATH"\\nunset LD\_LIBRARY\_PATH\\n' &gt; "$MAMBA\_ROOT\_PREFIX/envs/swash/etc/conda/activate.d/isolate\_[ld.sh](http://ld.sh)"

\`\`\`

\* \*\*¿Qué hace?\*\* Guarda una copia de seguridad de tu `LD_LIBRARY_PATH` original (por ejemplo rutas de Delft3D/NetCDF) en `_OLD_LD_LIBRARY_PATH` y vacía `LD_LIBRARY_PATH` mientras trabajas dentro de `swash`, impidiendo que el compilador o el ejecutable absorban librerías externas del sistema.

### Línea 4.4 — Script que restaura `LD_LIBRARY_PATH` al salir de `swash`

\`\`\`bash

printf 'if \[ -n "$\_OLD\_LD\_LIBRARY\_PATH" \]; then export LD\_LIBRARY\_PATH="$\_OLD\_LD\_LIBRARY\_PATH"; fi\\nunset *OLD*LD\_LIBRARY\_PATH\\n' &gt; "$MAMBA\_ROOT\_PREFIX/envs/swash/etc/conda/deactivate.d/restore\_[ld.sh](http://ld.sh)"

\`\`\`

\* \*\*¿Qué hace?\*\* Restaura exactamente tu `LD_LIBRARY_PATH` original al desactivar el entorno y limpia la variable temporal. Así puedes alternar entre SWASH y Delft3D en la misma terminal cuantas veces quieras sin reiniciar ni contaminar variables.

### Línea 4.5 — Activar el entorno aislado `swash`

\`\`\`bash

micromamba activate swash

\`\`\`

\*\*Salida esperada:\*\*

\`\`\`text

(swash) usuario@EQUIPO:\~$

\`\`\`

*(Observa el prefijo* `(swash)` *al inicio de la línea).*

### Línea 4.6 — Verificación crítica del Módulo 4 (confirmar aislamiento al 100%)

\`\`\`bash

which gfortran mpif90 mpirun cmake &amp;&amp; mpirun --version | head -n 2 &amp;&amp; echo "LD\_LIBRARY\_PATH=${LD\_LIBRARY\_PATH:-&lt;vacio&gt;}"

\`\`\`

\* \*\*¿Qué hace?\*\* Verifica desde qué carpeta se carga cada herramienta, confirma que el lanzador activo es HYDRA (de MPICH) y valida que `isolate_ld.sh` vació `LD_LIBRARY_PATH`.

\*\*Salida esperada:\*\*

\`\`\`text

/home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/gfortran

/home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/mpif90

/home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/mpirun

/home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/cmake

HYDRA build details:

    Version:                                 5.x.x

LD\_LIBRARY\_PATH=&lt;vacio&gt;

\`\`\`

\* \*\*Si no coincide:\*\* Ninguna de las 4 rutas debe comenzar por `/usr/bin`. Si alguna apunta a `/usr/bin`, comprueba que aparezca `(swash)` en tu terminal y repite la Línea 4.5.

---

## Módulo 5: Descarga, configuración y compilación de SWASH (MPI)

Asegúrate de seguir viendo `(swash)` al inicio de tu línea de comandos antes de ejecutar este módulo.

### Línea 5.1 — Clonar el repositorio oficial de SWASH desde GitLab de TU Delft

\`\`\`bash

cd \~/src\_modelos &amp;&amp; git clone \[[https://gitlab.tudelft.nl/citg/wavemodels/swash.git\](https://gitlab.tudelft.nl/citg/wavemodels/swash.git)](https://gitlab.tudelft.nl/citg/wavemodels/swash.git](https://gitlab.tudelft.nl/citg/wavemodels/swash.git))

\`\`\`

\* \*\*¿Qué hace?\*\* Descarga la versión oficial más reciente del código fuente de SWASH, junto con sus manuales PDF y utilidades, dentro de `~/src_modelos/swash`.

\*\*Salida esperada:\*\*

\`\`\`text

Cloning into 'swash'...

Receiving objects: 100% (...), done.

Resolving deltas: 100% (...), done.

\`\`\`

### Línea 5.2 — Crear una carpeta limpia de compilación separada (\*out-of-source build\*)

\`\`\`bash

cd \~/src\_modelos/swash &amp;&amp; rm -rf build &amp;&amp; mkdir build &amp;&amp; cd build

\`\`\`

\* \*\*¿Qué hace?\*\* Garantiza una carpeta `build` vacía y mantiene intacto el código fuente original. Si algún día quieres recompilar o actualizar, basta con borrar `build`.

### Línea 5.3 — Configurar el proyecto con CMake forzando el uso exclusivo del entorno `swash`

\`\`\`bash

cmake .. -G Ninja -DMPI=ON -DCMAKE\_PREFIX\_PATH="$CONDA\_PREFIX" -DCMAKE\_Fortran\_COMPILER="$CONDA\_PREFIX/bin/mpif90" -DCMAKE\_INSTALL\_PREFIX="$CONDA\_PREFIX" -DCMAKE\_INSTALL\_RPATH="$CONDA\_PREFIX/lib" -DCMAKE\_INSTALL\_RPATH\_USE\_LINK\_PATH=ON

\`\`\`

\* \*\*¿Qué hace exactamente esta línea?\*\*

  \* `cmake .. -G Ninja -DMPI=ON`: Lee `CMakeLists.txt` de la carpeta padre, genera archivos de compilación para Ninja y activa el soporte paralelo MPI (sirve tanto para 1 núcleo como para múltiples núcleos).

  \* `-DCMAKE_PREFIX_PATH="$CONDA_PREFIX"`: Ordena a CMake buscar dependencias únicamente dentro del entorno `swash` activo.

   `-DCMAKE_Fortran_COMPILER="$CONDA_PREFIX/bin/mpif90"`*:* \*Crítico:\*\* usa el envoltorio `mpif90` en lugar de `gfortran` puro para incluir automáticamente la ruta de `mpi.mod`, evitando el clásico error fatal al compilar `swanparll.f`.

  \* `-DCMAKE_INSTALL_PREFIX="$CONDA_PREFIX"`: Instala `swash.exe`, `swashrun`, manuales y herramientas dentro de `~/micromamba/envs/swash/`.

  \* `-DCMAKE_INSTALL_RPATH="$CONDA_PREFIX/lib"` y `-DCMAKE_INSTALL_RPATH_USE_LINK_PATH=ON`: Graba permanentemente dentro del binario `swash.exe` la ruta exacta de sus librerías `.so`, garantizando aislamiento total al ejecutarlo.

\*\*Salida esperada:\*\*

\`\`\`text

-- The Fortran compiler identification is GNU 15.x.x

-- Found Perl: /home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/perl

-- Found MPI\_Fortran: /home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/mpif90

-- Found MPI: TRUE (found version "5.0") found components: Fortran

-- Configuring done

-- Build files have been written to: /home/&lt;tu\_usuario&gt;/src\_modelos/swash/build

\`\`\`

### Línea 5.4 — Compilar todo el código fuente de SWASH (aprox. 1 a 2 minutos)

\`\`\`bash

cmake --build .

\`\`\`

\* \*\*¿Qué hace?\*\* Invoca a Ninja para preprocesar los archivos Fortran con Perl, compilar los \~326 módulos numéricos de SWASH y enlazar el binario final `bin/swash.exe`.

\*\*Salida esperada:\*\*

\`\`\`text

\[1/326\] ...

...

\[326/326\] Linking Fortran executable bin/swash.exe

\`\`\`

### Línea 5.5 — Instalar el ejecutable, scripts y manuales dentro del entorno `swash`

\`\`\`bash

cmake --install .

\`\`\`

\* \*\*¿Qué hace?\*\* Copia `swash.exe` y `swashrun` a `$CONDA_PREFIX/bin/`, la librería estática a `lib/`, los manuales oficiales (`swashuse.pdf` y `swashtech.pdf`) a `doc/` y las rutinas de MATLAB a `tools/`.

\*\*Salida esperada:\*\*

\`\`\`text

-- Installing: /home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/swash.exe

-- Set non-toolchain portion of runtime path of ".../swash.exe" to ".../envs/swash/lib"

-- Installing: .../doc/swashtech.pdf

-- Installing: .../doc/swashuse.pdf

-- Installing: .../bin/swashrun

\`\`\`

### Línea 5.6 — Verificación final del Módulo 5 (ubicación y aislamiento real con `ldd`)

\`\`\`bash

which swash.exe &amp;&amp; ldd "$(which swash.exe)" | grep -E "mpi|gfortran"

\`\`\`

\* \*\*¿Qué hace?\*\* Confirma que el sistema encuentra `swash.exe` desde cualquier carpeta e inspecciona las librerías compartidas (`.so`) que cargará al arrancar. Es la prueba definitiva de que no existe ningún cruce con Delft3D ni con `/usr/lib`.

\*\*Salida esperada:\*\*

\`\`\`text

/home/&lt;tu\_usuario&gt;/micromamba/envs/swash/bin/swash.exe

        [libmpifort.so](http://libmpifort.so).12 =&gt; /home/&lt;tu\_usuario&gt;/micromamba/envs/swash/lib/[libmpifort.so](http://libmpifort.so).12

        [libmpi.so](http://libmpi.so).12 =&gt; /home/&lt;tu\_usuario&gt;/micromamba/envs/swash/lib/[libmpi.so](http://libmpi.so).12

        [libgfortran.so](http://libgfortran.so).5 =&gt; /home/&lt;tu\_usuario&gt;/micromamba/envs/swash/lib/[libgfortran.so](http://libgfortran.so).5

\`\`\`

---

## Módulo 6: Prueba integral 3D en paralelo (MPI) y exportación a NetCDF

Para validar la compilación, construiremos un canal rectangular tridimensional de prueba ($100\\text{ m}$ de largo $\\times$ $20\\text{ m}$ de ancho, $5\\text{ m}$ de profundidad plana, 2 capas verticales) con oleaje regular incidente ($H = 0.1\\text{ m}$, $T = 4\\text{ s}$) durante 10 segundos.

### Línea 6.1 — Crear la carpeta de prueba y entrar en ella

\`\`\`bash

mkdir -p \~/swash\_test &amp;&amp; cd \~/swash\_test

\`\`\`

### Línea 6.2 — Generar el archivo de batimetría plana (`bottom.bot`)

\`\`\`bash

printf "5. 5.\\n5. 5.\\n" &gt; [bottom.bot](http://bottom.bot)

\`\`\`

\* \*\*¿Qué hace?\*\* Escribe una matriz $2 \\times 2$ con valor `5.0` metros en las cuatro esquinas. En SWASH, las profundidades bajo el nivel medio del mar son positivas por defecto.

### Línea 6.3 — Generar el archivo de configuración del escenario 3D (`test3d.sws`)

\`\`\`bash

printf "PROJ 'Test3D' '01'\\nMODE DYNamic TWODimensional\\nCGRID 0. 0. 0. 100. 20. 50 10\\nVERT 2\\nINPGRID BOTTOM 0. 0. 0. 1 1 100. 20.\\nREADINP BOTTOM 1. '[bottom.bot](http://bottom.bot)' 1 0 FREE\\nINIT zero\\nNONHYDROSTATIC\\nBOU SIDE W CCW BTYPE WEAKrefl CON REGular 0.1 4.\\nBOU SIDE E CCW BTYPE RADiation\\nTIMEI 0.1 0.5\\nBLOCK 'COMPGRID' NOHEAD 'watl.mat' LAY 3 WATL OUTPUT 000000.000 1. SEC\\nCOMPUTE 000000.000 0.05 SEC 000010.000\\nSTOP\\n" &gt; test3d.sws

\`\`\`

*(En el Módulo 7 analizamos el significado físico de cada directiva; puedes inspeccionar el archivo creado con* `cat test3d.sws`*).*

### Línea 6.4 — Copiar el escenario al archivo estándar `INPUT`

\`\`\`bash

cp test3d.sws INPUT

\`\`\`

\* \*\*¿Qué hace?\*\* Al ejecutar `swash.exe` directamente con `mpirun`, el modelo siempre busca un archivo llamado exactamente `INPUT` (en mayúsculas y sin extensión) en la carpeta actual.

### Línea 6.5 — Ejecutar la simulación en paralelo usando 2 núcleos MPI

\`\`\`bash

mpirun -np 2 swash.exe

\`\`\`

\* \*\*¿Qué hace?\*\* Lanza 2 procesos paralelos (`-np` = *number of processes*). SWASH divide automáticamente la malla $50 \\times 10$ en dos subdominios e intercambia información en la frontera interna en cada paso de tiempo.

\*\*Salida esperada:\*\*

\`\`\`text

 SWASH is preparing computation

+SWASH is processing output request    1

\[  1%\]   step 1

...

\[100%\]   step 200

+SWASH is processing output request    1

\`\`\`

### Línea 6.6 — Verificar la ejecución paralela y el archivo de diagnóstico `PRINT`

\`\`\`bash

ls -lh watl.mat PRINT\* &amp;&amp; tail -n 10 PRINT-001

\`\`\`

\* \*\*¿Qué hace?\*\* SWASH genera un archivo `PRINT` por cada núcleo MPI (`PRINT-001` y `PRINT-002`) y une los resultados en un único `watl.mat`. `tail -n 10` confirma que terminó limpiamente en `000010.000` con `STOP` y sin errores.

\*\*Salida esperada:\*\*

\`\`\`text

-rw-r--r-- 1 usuario usuario 17K ... PRINT-001

-rw-r--r-- 1 usuario usuario 17K ... PRINT-002

-rw-r--r-- 1 usuario usuario 26K ... watl.mat

 ...

 Time of simulation  -&gt;  000009.950         in sec:          9.95000

 Time of simulation  -&gt;  000010.000         in sec:         10.00000

 STOP

\`\`\`

### Línea 6.7 — Crear un script reutilizable de Python para convertir `.mat` a NetCDF (`.nc`)

\`\`\`bash

printf "import [scipy.io](http://scipy.io) as sio, xarray as xr, numpy as np\\nmat = sio.loadmat('watl.mat')\\nkeys = sorted(k for k in mat if k.startswith('Watlev'))\\ndata = np.stack(\[mat\[k\] for k in keys\], axis=0)\\nds = xr.Dataset({'water\_level': (('time', 'y', 'x'), data)}, coords={'time': np.arange(len(keys))})\\nds\['water\_level'\].attrs = {'long\_name': 'Water surface elevation', 'units': 'm'}\\[nds.to](http://nds.to)\_netcdf('[watl.nc](http://watl.nc)')\\nprint('OK -&gt; [watl.nc](http://watl.nc) | dimensiones (time, y, x):', ds\['water\_level'\].shape)\\n" &gt; mat\_a\_[nc.py](http://nc.py)

\`\`\`

\* \*\*¿Qué hace?\*\* Lee `watl.mat` como diccionario con `scipy.io.loadmat`, ordena cronológicamente los instantes de la variable `WATL` (`Watlev_000000_000`, `Watlev_000001_000`, etc.), los apila en un cubo 3D `(time, y, x)` y guarda el dataset con metadatos físicos en formato estándar NetCDF4.

### Línea 6.8 — Ejecutar la conversión a NetCDF

\`\`\`bash

python3 mat\_a\_[nc.py](http://nc.py)

\`\`\`

\*\*Salida esperada:\*\*

\`\`\`text

OK -&gt; [watl.nc](http://watl.nc) | dimensiones (time, y, x): (11, 11, 51)

\`\`\`

### Línea 6.9 — Desactivar `swash` y confirmar que el entorno base sigue intacto

\`\`\`bash

micromamba deactivate &amp;&amp; which mpirun &amp;&amp; echo "LD\_LIBRARY\_PATH=${LD\_LIBRARY\_PATH:-&lt;vacio&gt;}"

\`\`\`

\* \*\*¿Qué hace?\*\* Sale del entorno `swash` y ejecuta automáticamente `restore_ld.sh`. Desaparece `(swash)` del prompt; si tenías Delft3D, `which mpirun` vuelve a `/usr/bin/mpirun` y `LD_LIBRARY_PATH` recupera sus rutas originales.

\*\*Salida esperada:\*\*

\`\`\`text

/usr/bin/mpirun   (si ya tenías MPI en Ubuntu; si no, no imprime ruta)

LD\_LIBRARY\_PATH=/usr/local/lib:   (o &lt;vacio&gt; si tu sistema era nuevo)

\`\`\`

---

## Módulo 7: Miniguía didáctica para ejecutar escenarios en SWASH

Una de las mayores ventajas de SWASH es que \*\*no\*\* necesitas compilar distintos ejecutables para 1D, 2D o 3D: el mismo `swash.exe` resuelve todos los modos según las instrucciones de tu archivo `.sws`.

### 7.1 Anatomía línea por línea de `test3d.sws`

| Directiva en `test3d.sws` | Significado físico y numérico (qué controla y consejos clave) |

|---|---|

| `PROJ 'Test3D' '01'` | Define el nombre del proyecto y el número de corrida. Aparece en el encabezado de los archivos `PRINT`. |

| `MODE DYNamic TWODimensional` | Simulación dinámica en 2 dimensiones horizontales ($x, y$). Para un canal unidimensional se cambia a `ONEDimensional`. |

| `CGRID 0. 0. 0. 100. 20. 50 10` | Malla computacional regular: origen $(x\_0=0, y\_0=0)$, ángulo $0^\\circ$, longitud $L\_x=100\\text{ m}$, ancho $L\_y=20\\text{ m}$, con $m\_x=50$ celdas en $x$ y $m\_y=10$ en $y$ ($\\Delta x = 2\\text{ m}, \\Delta y = 2\\text{ m}$). Atención: 50 celdas implican 51 nodos. |

| `VERT 2` | Divide la columna de agua en 2 capas verticales sigma. Con 1 a 3 capas, SWASH reproduce con excelente exactitud la dispersión del oleaje hasta aguas intermedias/profundas ($kh$ hasta $\\sim 7$ con 2–3 capas). |

| `INPGRID BOTTOM 0. 0. 0. 1 1 100. 20.` | Malla del archivo de batimetría de entrada: origen $(0,0)$, ángulo $0^\\circ$, 1 celda en $x$, 1 celda en $y$, con paso $\\Delta x=100\\text{ m}$ y $\\Delta y=20\\text{ m}$ ($2 \\times 2$ nodos). |

| `READINP BOTTOM 1. 'bottom.bot' 1 0 FREE` | Lee las profundidades de `bottom.bot` multiplicadas por factor `1.0` (si tus cotas batimétricas son negativas bajo el agua, usa `-1.` para invertir el signo). |

| `INIT zero` | Condición inicial en reposo absoluto: nivel del mar $= 0\\text{ m}$ y velocidades $u, v, w = 0\\text{ m/s}$ en $t = 0$. |

| `NONHYDROSTATIC` | Activa la corrección de presión no hidrostática. Es el corazón de SWASH: sin esta línea se reduce a ecuaciones de aguas someras hidrostáticas (sin dispersión de frecuencia). |

| `BOU SIDE W CCW BTYPE WEAKrefl CON REGular 0.1 4.` | Frontera oeste (W): genera oleaje regular constante con altura $H = 0.1\\text{ m}$ y periodo $T = 4\\text{ s}$. `WEAKrefl` permite que las ondas reflejadas salgan sin rebotar contra el generador. |

| `BOU SIDE E CCW BTYPE RADiation` | Frontera este (E): condición de radiación (frontera abierta). En escenarios reales conviene añadir una capa esponja (ej. `SPONgelayer EAST 20.`) para absorber por completo la energía saliente. |

| `TIMEI 0.1 0.5` | Control adaptativo del paso de tiempo mediante el número de Courant (CFL): si $\\text{CFL} &gt; 0.5$ reduce $\\Delta t$ a la mitad; si $\\text{CFL} &lt; 0.1$ lo duplica. |

| `BLOCK 'COMPGRID' NOHEAD 'watl.mat' LAY 3 WATL OUTPUT 000000.000 1. SEC` | Guarda la elevación de la superficie libre (`WATL`) en toda la malla cada 1 segundo desde $t=0$ en formato `.mat`. |

| `COMPUTE 000000.000 0.05 SEC 000010.000` | Inicia la integración numérica en $t=0\\text{ s}$, con paso inicial $\\Delta t=0.05\\text{ s}$, hasta finalizar en $t=10\\text{ s}$ (formato `HHMMSS.mmm`). |

| `STOP` | Cierra el archivo de instrucciones. Todo lo que escribas después de `STOP` será ignorado. |

### 7.2 Ejemplo adicional: escenario 1D (canal de laboratorio / *flume*)

En investigación y docencia es común validar primero un canal 1D (por ejemplo, propagación de oleaje sobre un perfil de playa o un arrecife sumergido) antes de pasar a 2D/3D. Fíjate en las tres diferencias clave respecto al caso 3D: `ONEDimensional`, el último valor de `CGRID` es `0` (cero celdas en $y$) y se usa una sola línea de batimetría (`fondo1d.bot` conteniendo `0.6 0.6`):

\`\`\`text

PROJ 'Canal1D' '01'

MODE DYNamic ONEDimensional

CGRID 0. 0. 0. 40. 0. 400 0

VERT 2

INPGRID BOTTOM 0. 0. 0. 1 0 40. 0.

READINP BOTTOM 1. '[fondo1d.bot](http://fondo1d.bot)' 1 0 FREE

INIT zero

NONHYDROSTATIC

BOU SIDE W BTYPE WEAKrefl CON REGular 0.08 1.5

BOU SIDE E BTYPE RADiation

SPONgelayer EAST 6.

TIMEI 0.1 0.5

TABLE 'COMPGRID' NOHEAD 'perfil1d.tbl' XP BOTL WATL OUTPUT 000000.000 0.2 SEC

COMPUTE 000000.000 0.01 SEC 000030.000

STOP

\`\`\`

Para correr este escenario 1D dentro de su carpeta (con el entorno `swash` activado), basta con usar 1 solo núcleo:

\`\`\`bash

cp canal1d.sws INPUT &amp;&amp; mpirun -np 1 swash.exe

\`\`\`

### 7.3 Selección óptima de núcleos (`-np`)

Usar más núcleos no siempre es más rápido: en mallas pequeñas, el tiempo que los procesos pierden comunicándose por MPI supera la ganancia de dividir el cálculo.

| Tipo de Simulación | Configuración clave en `.sws` | Comando recomendado | Núcleos (`-np`) sugeridos |

|---|---|---|---|

| \*\*1D (1 capa)\*\* | `MODE DYNamic ONEDimensional` + `CGRID ... nx 0` | `mpirun -np 1 swash.exe` | 1 núcleo (evita sobrecarga MPI en mallas cortas) |

| \*\*1D multicapa (2DV)\*\* | `MODE DYNamic ONEDimensional` + `VERT K` | `mpirun -np 2 swash.exe` | 2 a 4 núcleos en canales muy largos (&gt;1000 celdas) |

| \*\*2D horizontal (2DH)\*\* | `MODE DYNamic TWODimensional` (sin `VERT`) | `mpirun -np 4 swash.exe` | 4 núcleos o más según tamaño de malla |

| \*\*3D multicapa\*\* | `MODE DYNamic TWODimensional` + `VERT K` + `NONHYDROSTATIC` | `mpirun -np 8 swash.exe` | Hasta el máximo de núcleos físicos (`Core(s) per socket` de `lscpu`) |

&gt; \*\*Lista de chequeo obligatoria después de cada simulación\*\*

&gt; 1. Revisa si apareció un archivo `Errfile` (`ls Errfile*`). Si existe, ábrelo con `cat Errfile` para leer advertencias o errores de sintaxis.

&gt; 2. Verifica las últimas líneas de `PRINT-001` (`tail -n 20 PRINT-001`) para confirmar que alcanzó el tiempo final y terminó con `STOP`.

&gt; 3. También puedes lanzar SWASH sin activar manualmente el entorno usando: `micromamba run -n swash mpirun -np 4 swash.exe`

&gt; 4. Consulta los manuales oficiales instalados en tu propio equipo dentro de `~/micromamba/envs/swash/doc/swashuse.pdf` y `swashtech.pdf`.

---

## Módulo 8: Catálogo de errores comunes y soluciones probadas

Esta tabla documenta los errores reales que suelen ocurrir al instalar o ejecutar SWASH en WSL2 (y explica por qué esta guía los evita de raíz, o cómo resolverlos en otro equipo):

| Error / Síntoma | Causa técnica raíz | Solución definitiva |

|---|---|---|

| `PML add procs failed` / `MPI_Init failed` al correr `-np 2` | OpenMPI 5 de `conda-forge` intenta inicializar capas de red de clúster (UCX) incompatibles con el kernel virtualizado de WSL2. | Usar MPICH en lugar de OpenMPI dentro del entorno `swash` (Línea 4.1). |

| `Fatal Error: Cannot open module file 'mpi.mod'` en `swanparll.f` | Al pasar `gfortran` puro a CMake dentro de Conda/Mamba, no se agrega automáticamente la carpeta `include/` donde vive `mpi.mod`. | Configurar CMake con `-DCMAKE_Fortran_COMPILER="$CONDA_PREFIX/bin/mpif90"` (Línea 5.3). |

| Delft3D dejó de correr o SWASH falla al cargar `libmpi.so` | Instalar MPI con `sudo apt` sobrescribió `/usr/bin/mpirun`, o una variable `LD_LIBRARY_PATH` en `~/.bashrc` mezcló librerías. | No usar `apt` para MPI; aislar todo en Micromamba con `RPATH` (Línea 5.3) y los scripts `isolate_ld.sh` / `restore_ld.sh` (Líneas 4.3–4.4). |

| `RuntimeWarning: GIL enabled to load module 'cftime._cftime'` | Versiones experimentales muy nuevas de Python (3.15+) lanzan avisos con extensiones C de `netCDF4`/`cftime`. | Fijar una versión estable como `python=3.12` al crear el entorno (Línea 4.1). |

| Comandos cortados o errores de sintaxis al pegar en WSL | Pegar bloques multilínea con barras `\` o `cat << EOF` en terminales de Windows suele corromper caracteres. | Usar únicamente comandos independientes de una sola línea como los de esta guía. |

| Compilación o simulación extremadamente lenta | El proyecto está guardado dentro de `/mnt/c/Users/...` (disco de Windows) en lugar del sistema Linux. | Mover el proyecto a `~/proyectos_swash` dentro de Ubuntu y copiar solo los resultados finales hacia Windows. |

| La simulación explota (`NaN`) o `dt` cae a `0.0001 s` | Inestabilidad numérica por número de Courant alto, batimetría con saltos bruscos o falta de capa esponja. | Suavizar gradientes batimétricos, verificar al menos 15–20 puntos por longitud de onda ($\\Delta x \\le L/20$), ajustar `TIMEI 0.1 0.5` y añadir `SPONgelayer`. |

---

## Módulo 9: Escalabilidad a otros modelos y ficha rápida de referencia

El esquema que acabas de implementar es una arquitectura lista para crecer. Si en el futuro necesitas instalar otros modelos numéricos (como SWAN, XBeach o WW3) con diferentes versiones de compilador o librerías, basta con crear un entorno nuevo sin tocar SWASH ni Delft3D.

### 9.1 Cómo crear un entorno aislado para cualquier nuevo modelo

\*\*Línea 9.1 — Crear un nuevo entorno independiente\*\* *(reemplaza* `NOMBRE_MODELO`*, por ejemplo por* `swan`*)*:

\`\`\`bash

micromamba create -n NOMBRE\_MODELO python=3.12 fortran-compiler c-compiler gfortran mpich cmake ninja make git -y

\`\`\`

*Micromamba reutiliza internamente paquetes idénticos con enlaces duros, ahorrando espacio en disco.*

\*\*Línea 9.2 — Copiar los scripts de aislamiento de `LD_LIBRARY_PATH` desde `swash` al nuevo entorno:\*\*

\`\`\`bash

mkdir -p "$MAMBA\_ROOT\_PREFIX/envs/NOMBRE\_MODELO/etc/conda/activate.d" "$MAMBA\_ROOT\_PREFIX/envs/NOMBRE\_MODELO/etc/conda/deactivate.d" &amp;&amp; cp "$MAMBA\_ROOT\_PREFIX/envs/swash/etc/conda/activate.d/isolate\_[ld.sh](http://ld.sh)" "$MAMBA\_ROOT\_PREFIX/envs/NOMBRE\_MODELO/etc/conda/activate.d/" &amp;&amp; cp "$MAMBA\_ROOT\_PREFIX/envs/swash/etc/conda/deactivate.d/restore\_[ld.sh](http://ld.sh)" "$MAMBA\_ROOT\_PREFIX/envs/NOMBRE\_MODELO/etc/conda/deactivate.d/"

\`\`\`

### 9.2 Mantenimiento, respaldo y limpieza del entorno

| Tarea | Comando de una sola línea | Para qué sirve |

|---|---|---|

| \*\*Ver entornos instalados\*\* | `micromamba env list` | Lista todos los modelos/entornos aislados disponibles en tu WSL. |

| \*\*Respaldar entorno\*\* | `micromamba env export -n swash > ~/src_modelos/swash_env.yml` | Guarda la receta exacta de versiones para reproducirla en otra PC o compartirla. |

| \*\*Liberar espacio en disco\*\* | `micromamba clean -a -y` | Borra únicamente archivos temporales descargados (no afecta entornos instalados). |

| \*\*Borrar carpeta de prueba\*\* | `rm -rf ~/swash_test` | Elimina el directorio de prueba del Módulo 6 una vez validado todo. |

| \*\*Desinstalar SWASH limpio\*\* | `micromamba env remove -n swash -y && rm -rf ~/src_modelos/swash` | Elimina SWASH y todas sus librerías sin dejar rastro en el sistema. |

### 9.3 Ficha rápida de bolsillo (comandos diarios)

| Acción diaria | Comando exacto |

|---|---|

| \*\*1. Entrar al entorno SWASH\*\* | `micromamba activate swash` |

| \*\*2. Ir a la carpeta del proyecto\*\* | `cd ~/mi_proyecto_swash` |

| \*\*3. Preparar entrada y correr en 4 núcleos\*\* | `cp escenario.sws INPUT && mpirun -np 4 swash.exe` |

| \*\*4. Verificar que terminó sin errores\*\* | `tail -n 15 PRINT-001 && ls Errfile* 2>/dev/null \|\| echo "Sin Errfile"` |

| \*\*5. Abrir la carpeta actual en Windows\*\* | `explorer.exe .` |

| \*\*6. Salir de SWASH (volver a sistema base / Delft3D)\*\* | `micromamba deactivate` |