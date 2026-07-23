![`Portada`](PortadaBash.jpg)

---
title: "El libro secreto de Bash Scripting"
author: "Alejandro G Vera"
lang: es-AR
rights: "Copyright © 2026 Alejandro G Vera. Todos los derechos reservados."
---

## Copyright 

Copyright © 2026 Alejandro G Vera. Todos los derechos reservados.

Ninguna parte de esta publicación puede reproducirse, almacenarse en un sistema de recuperación ni transmitirse, por ningún medio o procedimiento, electrónico, mecánico, fotocopia, grabación u otro, sin autorización previa y por escrito del titular de los derechos, salvo las citas breves permitidas por la legislación aplicable.

Los nombres de productos, servicios, empresas y marcas mencionados pertenecen a sus respectivos titulares. Su inclusión tiene fines exclusivamente informativos y educativos y no implica afiliación, patrocinio ni respaldo.

Primera edición digital, 2026.

Buenos Aires, Argentina.

## Aviso legal y descargo de responsabilidad 

Este libro se publica con fines educativos y de investigación en seguridad informática. Los comandos, scripts, técnicas y procedimientos descritos deben utilizarse únicamente en sistemas propios, laboratorios controlados o entornos para los cuales se cuente con autorización previa, expresa y verificable del propietario.

El acceso, análisis, escaneo, alteración o interferencia de sistemas sin permiso puede vulnerar leyes, contratos y políticas de uso. El lector es responsable de conocer y cumplir la normativa aplicable, definir por escrito el alcance de cada evaluación, proteger las evidencias y detener cualquier actividad que exceda la autorización concedida.

El autor no garantiza que los ejemplos sean adecuados para todos los entornos ni asume responsabilidad por pérdidas, daños, interrupciones, sanciones o consecuencias derivadas de su uso o de una interpretación incorrecta. Antes de ejecutar código, revíselo, adáptelo, pruébelo en un laboratorio aislado y mantenga copias de seguridad.

Las versiones de Bash, Kali Linux, Nmap, Python y otras herramientas pueden cambiar después de la publicación. Consulte siempre la documentación oficial vigente.

## Índice 

- [Capítulo 1. Fundamentos de Bash Scripting para Ethical Hacking](#capitulo-1)
    - [1.1 Bash, shell y terminal](#sec-1-1)
    - [1.2 Creación del primer script](#sec-1-2)
    - [1.3 Permisos y ejecución segura](#sec-1-3)
    - [1.4 Ética, alcance y autorización](#sec-1-4)
- [Capítulo 2. Comandos, variables y argumentos](#capitulo-2)
    - [2.1 Variables y tipos de datos](#sec-2-1)
    - [2.2 Argumentos posicionales](#sec-2-2)
    - [2.3 Sustitución de comandos](#sec-2-3)
    - [2.4 Códigos de salida](#sec-2-4)
- [Capítulo 3. Entrada, validación y seguridad de datos](#capitulo-3)
    - [3.1 Entrada interactiva con read](#sec-3-1)
    - [3.2 Validación de direcciones IP](#sec-3-2)
    - [3.3 Validación de puertos y rangos](#sec-3-3)
    - [3.4 Prevención de inyección de comandos](#sec-3-4)
- [Capítulo 4. Condicionales y toma de decisiones](#capitulo-4)
    - [4.1 Estructuras if, elif y else](#sec-4-1)
    - [4.2 Operadores de comparación](#sec-4-2)
    - [4.3 Selección con case](#sec-4-3)
    - [4.4 Pruebas con test y corchetes](#sec-4-4)
- [Capítulo 5. Bucles y automatización repetitiva](#capitulo-5)
    - [5.1 Bucles for](#sec-5-1)
    - [5.2 Bucles while](#sec-5-2)
    - [5.3 Control con break y continue](#sec-5-3)
    - [5.4 Límites, pausas y velocidad](#sec-5-4)
- [Capítulo 6. Funciones y scripts modulares](#capitulo-6)
    - [6.1 Creación de funciones](#sec-6-1)
    - [6.2 Valores de retorno](#sec-6-2)
    - [6.3 Bibliotecas con source](#sec-6-3)
    - [6.4 Configuración externa](#sec-6-4)
- [Capítulo 7. Archivos, texto y evidencias](#capitulo-7)
    - [7.1 Lectura y escritura de archivos](#sec-7-1)
    - [7.2 Procesamiento con grep y sed](#sec-7-2)
    - [7.3 Análisis con awk y cut](#sec-7-3)
    - [7.4 Integridad mediante hashes](#sec-7-4)
- [Capítulo 8. Procesos, señales y control operativo](#capitulo-8)
    - [8.1 Procesos en primer y segundo plano](#sec-8-1)
    - [8.2 Señales y trap](#sec-8-2)
    - [8.3 Tiempos máximos de ejecución](#sec-8-3)
    - [8.4 Archivos temporales seguros](#sec-8-4)
- [Capítulo 9. Automatización del reconocimiento](#capitulo-9)
    - [9.1 Información del sistema local](#sec-9-1)
    - [9.2 Resolución de dominios](#sec-9-2)
    - [9.3 Descubrimiento de hosts](#sec-9-3)
    - [9.4 Recolección de metadatos](#sec-9-4)
- [Capítulo 10. Escaneo y enumeración de servicios](#capitulo-10)
    - [10.1 Integración segura con Nmap](#sec-10-1)
    - [10.2 Análisis de puertos abiertos](#sec-10-2)
    - [10.3 Enumeración de servicios](#sec-10-3)
    - [10.4 Exportación XML y JSON](#sec-10-4)
- [Capítulo 11. Automatización avanzada y concurrencia](#capitulo-11)
    - [11.1 Ejecución paralela controlada](#sec-11-1)
    - [11.2 Colas y control de recursos](#sec-11-2)
    - [11.3 Integración entre Bash y Python](#sec-11-3)
    - [11.4 Manejo avanzado de errores](#sec-11-4)
- [Capítulo 12. Proyecto final: Framework de auditoría en Bash](#capitulo-12)
    - [12.1 Arquitectura del framework](#sec-12-1)
    - [12.2 Gestión de alcance y objetivos](#sec-12-2)
    - [12.3 Registro y generación de informes](#sec-12-3)
    - [12.4 Pruebas, mantenimiento y distribución](#sec-12-4)

## Capítulo 1. Fundamentos de Bash Scripting para Ethical Hacking {#capitulo-1}

Bash es una de las herramientas de automatización más importantes disponibles en Kali Linux. Permite ejecutar comandos, controlar procesos, procesar archivos, organizar evidencias y coordinar utilidades de seguridad mediante programas de texto llamados scripts.

En una auditoría de seguridad, la automatización reduce tareas repetitivas y mejora la consistencia. Sin embargo, también aumenta el impacto potencial de un error. Un comando escrito incorrectamente puede ejecutarse sobre decenas de sistemas, sobrescribir evidencias o actuar fuera del alcance autorizado. Por esta razón, aprender Bash para ethical hacking exige combinar conocimientos técnicos con controles operativos.

Un script profesional debe ser comprensible, reproducible y verificable. También debe validar sus entradas, registrar lo que hace, administrar correctamente sus privilegios y detenerse cuando detecta una condición insegura.

### 1.1 Bash, shell y terminal {#sec-1-1}

Los términos terminal, consola, shell y Bash suelen utilizarse como si fueran equivalentes, pero representan componentes diferentes.

Una **shell** es un intérprete de comandos. Recibe instrucciones escritas por el usuario o almacenadas en un archivo, realiza las expansiones necesarias y solicita al sistema operativo que ejecute las operaciones correspondientes.

**Bash**, cuyo nombre procede de *Bourne Again Shell*, es una implementación concreta de shell. Incluye las construcciones tradicionales del lenguaje de comandos de Unix y agrega características como arrays, funciones, expansión aritmética, pruebas condicionales avanzadas y otras extensiones útiles para desarrollar scripts.

Una **terminal** o emulador de terminal es el programa que proporciona la interfaz visual donde se escriben los comandos y se observa su salida. En Kali Linux pueden utilizarse aplicaciones como QTerminal, GNOME Terminal, Konsole o Xfce Terminal, dependiendo del entorno de escritorio instalado.

La **consola** fue originalmente el dispositivo físico utilizado para controlar directamente un sistema. En Linux también existen consolas virtuales, conocidas como TTY, a las que se puede acceder mediante combinaciones de teclas como `Ctrl+Alt+F3`.

La relación entre estos elementos puede representarse así:

```text
Usuario
   |
   v
Emulador de terminal
   |
   v
Bash u otra shell
   |
   v
Comandos internos y programas externos
   |
   v
Kernel de Linux
```

#### Identificación de la shell

La variable `SHELL` suele indicar la shell configurada como shell de inicio de sesión:

```bash
printf 'Shell configurada: %s\n' "$SHELL"
```

Este valor no garantiza que el intérprete actual sea Bash. Un usuario puede iniciar Bash desde otra shell o ejecutar un script utilizando un intérprete diferente.

Para consultar información sobre el proceso actual pueden utilizarse:

```bash
printf 'PID de la shell actual: %s\n' "$$"
printf 'Nombre informado por Bash: %s\n' "$0"

ps -p "$$" -o pid=,ppid=,user=,comm=,args=
```

Cuando el código se ejecuta realmente con Bash, la variable `BASH_VERSION` contiene su versión:

```bash
if [[ -n "${BASH_VERSION:-}" ]]; then
    printf 'Versión de Bash: %s\n' "$BASH_VERSION"
else
    printf 'El intérprete actual no parece ser Bash.\n'
fi
```

La expansión `${BASH_VERSION:-}` evita un error cuando la variable no está definida.

También puede localizarse el ejecutable mediante:

```bash
command -v bash
```

Una salida habitual en Kali Linux es:

```text
/usr/bin/bash
```

En muchos sistemas, `/bin/bash` y `/usr/bin/bash` pueden referirse al mismo ejecutable debido a la organización moderna del sistema de archivos. No debe suponerse que esto será idéntico en todos los sistemas Unix.

#### Comandos internos y externos

Bash puede ejecutar distintos tipos de instrucciones:

* Palabras reservadas del lenguaje.
* Alias.
* Funciones definidas por el usuario.
* Comandos internos de Bash.
* Programas externos instalados en el sistema.

El comando `type` permite identificar cómo se interpretará una palabra:

```bash
type if
type cd
type printf
type ls
type nmap
```

Una salida posible sería:

```text
if is a shell keyword
cd is a shell builtin
printf is a shell builtin
ls is /usr/bin/ls
nmap is /usr/bin/nmap
```

Los comandos internos, como `cd`, forman parte de la propia shell. Esto es necesario porque determinadas operaciones deben modificar el proceso actual. Un programa externo no podría cambiar permanentemente el directorio de trabajo de la shell que lo inició.

Los programas externos se localizan mediante la variable `PATH`:

```bash
printf '%s\n' "$PATH"
```

Para mostrar cada directorio en una línea:

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
```

Cuando se escribe:

```bash
nmap
```

Bash busca un ejecutable llamado `nmap` en los directorios definidos en `PATH`, respetando su orden.

Puede verificarse la ruta que se ejecutaría mediante:

```bash
command -v nmap
```

Para scripts sensibles no conviene depender de alias o funciones creadas por el usuario. `command` permite evitar la expansión de funciones cuando se invoca un programa:

```bash
command ls -la
```

Cuando se necesita controlar exactamente qué binario se ejecutará, puede utilizarse una ruta absoluta:

```bash
/usr/bin/id
/usr/bin/date
/usr/bin/stat
```

Las rutas absolutas reducen algunas ambigüedades, pero también disminuyen la portabilidad si el programa se encuentra en otra ubicación.

#### Interpretación de un comando

Cuando Bash recibe una línea, no la ejecuta como una cadena indivisible. Realiza varias operaciones, entre ellas:

1. Reconoce palabras, operadores y redirecciones.
2. Identifica palabras reservadas.
3. Expande variables y parámetros.
4. Ejecuta sustituciones de comandos.
5. Realiza expansión aritmética.
6. Aplica separación de palabras cuando corresponde.
7. Expande patrones de nombres de archivo.
8. Ejecuta el comando resultante.
9. Devuelve un código de salida.

Por ejemplo:

```bash
objetivo="192.168.56.101"
printf 'Objetivo autorizado: %s\n' "$objetivo"
```

Las comillas dobles conservan el contenido de la variable como un único argumento. Esta práctica será esencial cuando los datos contengan espacios, comodines u otros caracteres interpretables por la shell.

#### Procesos y subprocesos

Cada proceso de Linux posee un identificador numérico denominado PID. La variable especial `$$` contiene el PID de la shell actual:

```bash
printf 'PID actual: %s\n' "$$"
```

El siguiente comando muestra información del proceso:

```bash
ps -p "$$" -o pid,ppid,user,group,comm,args
```

Cuando Bash ejecuta determinados programas externos, estos funcionan como procesos separados. La shell puede esperar su finalización, conectarlos mediante pipelines o enviarlos a segundo plano.

Ejemplo de ejecución secuencial:

```bash
date
id
uname -a
```

Ejemplo de pipeline:

```bash
ip -brief address | grep -v '127.0.0.1'
```

La salida estándar de `ip` se conecta con la entrada estándar de `grep`.

Ejemplo de proceso en segundo plano:

```bash
sleep 10 &
printf 'Proceso iniciado con PID %s\n' "$!"
```

La variable `$!` contiene el PID del último proceso iniciado en segundo plano.

#### Primer reconocimiento del entorno local

El siguiente script recopila información básica del sistema donde se ejecuta. No realiza conexiones de red ni modifica configuraciones:

```bash
#!/usr/bin/env bash

set -u

printf '%s\n' '=== Información del entorno de auditoría ==='
printf 'Fecha: %s\n' "$(date -Is)"
printf 'Usuario: %s\n' "$(id -un)"
printf 'UID: %s\n' "$(id -u)"
printf 'Hostname: %s\n' "$(hostname)"
printf 'Kernel: %s\n' "$(uname -sr)"
printf 'Arquitectura: %s\n' "$(uname -m)"
printf 'Directorio actual: %s\n' "$PWD"
printf 'Shell configurada: %s\n' "${SHELL:-No definida}"
printf 'Bash: %s\n' "${BASH_VERSION:-No disponible}"

printf '\n%s\n' '=== Interfaces de red ==='
ip -brief address

printf '\n%s\n' '=== Ruta predeterminada ==='
ip route show default
```

Este tipo de inventario resulta útil para registrar desde qué sistema, usuario e interfaz se ejecutó una actividad autorizada.

### 1.2 Creación del primer script {#sec-1-2}

Un script de Bash es un archivo de texto que contiene comandos y construcciones del lenguaje. Aunque la extensión `.sh` es habitual, Linux no necesita esa extensión para ejecutar el archivo. Su función principal es permitir que las personas identifiquen con facilidad el tipo de contenido.

#### Creación del archivo

Puede crearse un directorio de trabajo dentro del directorio personal:

```bash
mkdir -p "$HOME/laboratorios/bash"
cd "$HOME/laboratorios/bash"
```

A continuación, se crea el archivo:

```bash
nano primer_script.sh
```

Su contenido será:

```bash
#!/usr/bin/env bash

# Primer script del laboratorio autorizado.
# Recopila información local sin modificar el sistema.

printf '%s\n' 'Iniciando script de auditoría'
printf 'Fecha: %s\n' "$(date -Is)"
printf 'Usuario: %s\n' "$(id -un)"
printf 'Hostname: %s\n' "$(hostname)"
printf 'Directorio: %s\n' "$PWD"
printf '%s\n' 'Ejecución terminada'
```

La primera línea es el **shebang**:

```bash
#!/usr/bin/env bash
```

Cuando el archivo se ejecuta directamente, el sistema utiliza esta línea para determinar qué intérprete debe procesarlo.

Existen dos formas habituales:

```bash
#!/usr/bin/env bash
```

y:

```bash
#!/bin/bash
```

La primera busca `bash` utilizando el entorno y ofrece mayor flexibilidad cuando Bash está instalado en ubicaciones diferentes. La segunda selecciona una ruta fija, lo que puede resultar preferible en entornos controlados donde se desea reducir la dependencia de `PATH`.

En scripts de auditoría es importante documentar cuál de las dos estrategias se ha elegido. La portabilidad no siempre debe tener prioridad sobre el control del entorno.

#### Ejecución explícita con Bash

El archivo puede ejecutarse pasando su ruta a Bash:

```bash
bash primer_script.sh
```

En este caso, el archivo necesita permiso de lectura, pero no necesariamente permiso de ejecución. Bash abre el archivo e interpreta su contenido.

También puede comprobarse la sintaxis sin ejecutar los comandos:

```bash
bash -n primer_script.sh
```

Si no se muestra ningún mensaje, Bash no detectó errores sintácticos. Esto no significa que el script sea lógicamente correcto ni que todos sus comandos puedan ejecutarse.

Puede combinarse con una confirmación:

```bash
if bash -n primer_script.sh; then
    printf '%s\n' 'Sintaxis válida'
else
    printf '%s\n' 'Se encontraron errores de sintaxis' >&2
fi
```

#### Ejecución directa

Para ejecutar el archivo como programa se activa el permiso correspondiente:

```bash
chmod u+x primer_script.sh
```

Después se utiliza:

```bash
./primer_script.sh
```

El prefijo `./` indica que el archivo se encuentra en el directorio actual. Normalmente, el directorio actual no se incluye en `PATH`, por lo que escribir solamente:

```bash
primer_script.sh
```

puede producir:

```text
command not found
```

La ruta relativa comienza desde el directorio actual:

```bash
./primer_script.sh
```

La ruta absoluta comienza desde la raíz del sistema:

```bash
/home/kali/laboratorios/bash/primer_script.sh
```

Para obtener la ruta absoluta de un archivo:

```bash
realpath primer_script.sh
```

#### Estructura básica de un script

Un script inicial puede dividirse en cinco componentes:

```bash
#!/usr/bin/env bash

# 1. Configuración del comportamiento de Bash
set -Eeuo pipefail

# 2. Constantes y variables
readonly SCRIPT_NAME="${0##*/}"
readonly START_TIME="$(date -Is)"

# 3. Funciones
show_banner() {
    printf 'Script: %s\n' "$SCRIPT_NAME"
    printf 'Inicio: %s\n' "$START_TIME"
}

# 4. Función principal
main() {
    show_banner
    printf 'Usuario efectivo: %s\n' "$(id -un)"
    printf 'Sistema: %s\n' "$(hostname)"
}

# 5. Punto de entrada
main "$@"
```

La instrucción:

```bash
set -Eeuo pipefail
```

activa varias opciones:

* `-e`: intenta detener el script cuando un comando devuelve un estado de error no controlado.
* `-E`: permite que las trampas de error se hereden dentro de funciones y determinados contextos.
* `-u`: considera error el uso de variables no definidas.
* `pipefail`: hace que un pipeline falle cuando falla uno de sus componentes, no solamente el último.

Estas opciones mejoran la detección de errores, pero no reemplazan las validaciones explícitas. `set -e` posee excepciones y comportamientos que dependen del contexto sintáctico. Un script profesional debe comprobar de manera deliberada las operaciones críticas.

#### Salida estándar y salida de error

Los programas de Unix trabajan principalmente con tres flujos:

* Entrada estándar: descriptor `0`.
* Salida estándar: descriptor `1`.
* Salida de error: descriptor `2`.

Un mensaje normal se imprime así:

```bash
printf '%s\n' 'Operación completada'
```

Un error debe dirigirse al descriptor `2`:

```bash
printf '%s\n' 'Error: falta el archivo de configuración' >&2
```

Esto permite guardar la salida normal y los errores por separado:

```bash
./primer_script.sh >salida.log 2>errores.log
```

Para combinar ambos flujos:

```bash
./primer_script.sh >ejecucion.log 2>&1
```

En Bash también puede utilizarse:

```bash
./primer_script.sh &>ejecucion.log
```

#### Códigos de salida

Todo comando finaliza con un código de salida. Por convención, `0` representa éxito y un valor distinto de cero indica alguna clase de error o condición especial.

Puede consultarse el último código mediante:

```bash
true
printf 'Código de true: %s\n' "$?"

false
printf 'Código de false: %s\n' "$?"
```

Un script puede finalizar explícitamente:

```bash
exit 0
```

o informar un error:

```bash
exit 1
```

Ejemplo:

```bash
#!/usr/bin/env bash

set -u

if ! command -v ip >/dev/null 2>&1; then
    printf '%s\n' 'Error: no se encontró el comando ip' >&2
    exit 1
fi

ip -brief address
exit 0
```

#### Ejecutar no es lo mismo que cargar

Un script puede ejecutarse:

```bash
./configuracion.sh
```

o cargarse en la shell actual:

```bash
source configuracion.sh
```

También puede utilizarse:

```bash
. configuracion.sh
```

Cuando se ejecuta, trabaja normalmente dentro de otro proceso. Cuando se carga con `source`, sus variables, funciones y cambios de directorio afectan a la shell actual.

No debe utilizarse `source` indiscriminadamente. Cargar un archivo equivale a ejecutar su contenido dentro de la sesión activa. Solo deben cargarse bibliotecas y configuraciones conocidas, revisadas y controladas.

### 1.3 Permisos y ejecución segura {#sec-1-3}

Linux administra el acceso a los archivos mediante permisos asignados a tres categorías:

* Propietario.
* Grupo.
* Otros usuarios.

Los permisos principales son:

* `r`: lectura.
* `w`: escritura.
* `x`: ejecución.

Para observar los permisos:

```bash
ls -l primer_script.sh
```

Una salida posible es:

```text
-rwx------ 1 kali kali 842 jul 22 18:30 primer_script.sh
```

El primer carácter identifica el tipo de archivo. Los nueve caracteres siguientes representan los permisos:

```text
rwx --- ---
 |   |   |
 |   |   +-- otros usuarios
 |   +------ grupo
 +---------- propietario
```

También puede utilizarse `stat`:

```bash
stat primer_script.sh
```

Para obtener una salida resumida:

```bash
stat -c 'Permisos: %A (%a) Propietario: %U Grupo: %G Archivo: %n' \
    primer_script.sh
```

#### Notación simbólica

Agregar ejecución solamente al propietario:

```bash
chmod u+x primer_script.sh
```

Eliminar ejecución al grupo y a otros:

```bash
chmod go-x primer_script.sh
```

Eliminar todos los permisos para grupo y otros:

```bash
chmod go-rwx primer_script.sh
```

Asignar permisos completos al propietario:

```bash
chmod u=rwx,go= primer_script.sh
```

#### Notación octal

Cada permiso posee un valor:

```text
lectura   = 4
escritura = 2
ejecución = 1
```

Las combinaciones más utilizadas son:

```text
7 = rwx
6 = rw-
5 = r-x
4 = r--
0 = ---
```

Un script privado del auditor puede configurarse con:

```bash
chmod 700 primer_script.sh
```

Esto produce:

```text
rwx------
```

Un script compartido con un equipo autorizado podría utilizar:

```bash
chmod 750 primer_script.sh
```

Esto produce:

```text
rwxr-x---
```

Debe evitarse la práctica de resolver problemas mediante:

```bash
chmod 777 primer_script.sh
```

Ese permiso permite que cualquier usuario lea, modifique y ejecute el archivo. Si un atacante local pudiera modificar un script que posteriormente será ejecutado con privilegios, podría introducir comandos maliciosos.

#### Permisos predeterminados y umask

La máscara `umask` determina qué permisos se eliminan al crear archivos y directorios.

Puede consultarse mediante:

```bash
umask
```

Para una sesión dedicada a evidencias sensibles puede utilizarse:

```bash
umask 077
```

Con esta máscara, los nuevos archivos y directorios quedan accesibles únicamente para el propietario, salvo que se cambien posteriormente sus permisos.

Ejemplo:

```bash
umask 077

mkdir -p evidencias
touch evidencias/inventario.txt

stat -c '%A %a %n' evidencias evidencias/inventario.txt
```

Un script puede establecer su propia máscara al comienzo:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly OUTPUT_DIR="$HOME/evidencias-auditoria"
mkdir -p -- "$OUTPUT_DIR"

printf 'Evidencias: %s\n' "$OUTPUT_DIR"
```

La opción `--` indica a muchos comandos que los argumentos posteriores deben tratarse como operandos y no como opciones. Esto resulta útil cuando se trabaja con rutas que podrían comenzar con un guion.

#### Usuario real y usuario efectivo

Para conocer el usuario actual:

```bash
id
id -un
id -u
```

En Bash, la variable `EUID` contiene el identificador efectivo del usuario:

```bash
printf 'EUID: %s\n' "$EUID"
```

El usuario root posee normalmente UID `0`:

```bash
if (( EUID == 0 )); then
    printf '%s\n' 'El script está siendo ejecutado como root.'
else
    printf '%s\n' 'El script se ejecuta sin privilegios de root.'
fi
```

Desde Kali Linux 2020.1, la política predeterminada utiliza una cuenta no root y recurre a `sudo` cuando se necesitan privilegios administrativos. Esta separación reduce la exposición provocada por ejecutar todas las tareas con permisos máximos.

#### Principio de mínimo privilegio

Un script no debe ejecutarse íntegramente como root solo porque uno de sus comandos necesita privilegios.

Este enfoque es riesgoso:

```bash
sudo ./auditoria.sh
```

Si el script contiene un error, una ruta mal construida o un comando inyectado, todas sus operaciones se ejecutarán con privilegios elevados.

Es preferible ejecutar normalmente el script y elevar únicamente la operación imprescindible:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

printf '%s\n' 'Información del usuario actual:'
id

printf '%s\n' 'Consulta privilegiada específica:'
sudo /usr/sbin/ss -lntup
```

Incluso este uso debe evaluarse. Algunos comandos no requieren privilegios para determinadas funciones, aunque pueden mostrar información adicional cuando se ejecutan con permisos elevados.

Un script que no necesita root puede rechazar su ejecución privilegiada:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

if (( EUID == 0 )); then
    printf '%s\n' \
        'Error: este script no debe ejecutarse como root.' >&2
    exit 1
fi

printf 'Ejecución segura como: %s\n' "$(id -un)"
```

Otro script puede exigir privilegios porque toda su función depende de ellos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

if (( EUID != 0 )); then
    printf 'Ejecute mediante: sudo %q\n' "$0" >&2
    exit 1
fi

printf '%s\n' 'Privilegios comprobados.'
```

La decisión debe basarse en necesidades técnicas reales, no en comodidad.

#### Validación de dependencias

Antes de utilizar una herramienta, debe comprobarse que está disponible:

```bash
require_command() {
    local command_name="$1"

    if ! command -v "$command_name" >/dev/null 2>&1; then
        printf 'Error: falta el comando requerido: %s\n' \
            "$command_name" >&2
        return 1
    fi
}

require_command ip
require_command awk
require_command date
```

Para comprobar varias dependencias:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly -a REQUIRED_COMMANDS=(
    date
    hostname
    id
    ip
    uname
)

for required_command in "${REQUIRED_COMMANDS[@]}"; do
    if ! command -v "$required_command" >/dev/null 2>&1; then
        printf 'Dependencia ausente: %s\n' \
            "$required_command" >&2
        exit 1
    fi
done

printf '%s\n' 'Todas las dependencias están disponibles.'
```

#### Riesgos relacionados con PATH

Un atacante local podría intentar colocar un programa malicioso con el mismo nombre que una utilidad legítima dentro de un directorio ubicado antes en `PATH`.

Un script privilegiado no debería heredar ciegamente un `PATH` inseguro. Puede establecer uno controlado:

```bash
readonly PATH='/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
export PATH
```

También puede utilizar rutas absolutas para operaciones especialmente sensibles:

```bash
/usr/bin/id
/usr/bin/stat archivo
/usr/bin/sha256sum archivo
```

Antes de ejecutar una herramienta puede inspeccionarse su resolución:

```bash
type -a nmap
command -V nmap
```

#### Archivos de trabajo protegidos

Los resultados de una auditoría pueden contener direcciones internas, nombres de usuario, versiones de servicios, rutas y otros datos sensibles. El directorio de evidencias debe crearse con permisos restrictivos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly PROJECT_NAME='laboratorio-01'
readonly BASE_DIR="$HOME/auditorias/$PROJECT_NAME"
readonly LOG_DIR="$BASE_DIR/logs"
readonly EVIDENCE_DIR="$BASE_DIR/evidencias"

mkdir -p -- "$LOG_DIR" "$EVIDENCE_DIR"

chmod 700 "$BASE_DIR" "$LOG_DIR" "$EVIDENCE_DIR"

printf 'Proyecto preparado en: %s\n' "$BASE_DIR"
```

Los nombres de archivo pueden incorporar una marca temporal:

```bash
timestamp="$(date '+%Y%m%d_%H%M%S')"
log_file="$LOG_DIR/ejecucion_${timestamp}.log"

printf 'Inicio: %s\n' "$(date -Is)" >"$log_file"
```

#### Preparación de Kali Linux

Kali Linux utiliza un modelo de distribución continua. Antes de una auditoría debe comprobarse que las herramientas necesarias funcionan en el entorno previsto. Actualizar paquetes durante una evaluación puede modificar versiones, dependencias o comportamientos y afectar la reproducibilidad.

Es recomendable preparar y probar previamente una máquina virtual o imagen dedicada, registrar sus versiones y evitar cambios innecesarios durante la ventana de trabajo.

Un inventario básico puede generarse mediante:

```bash
{
    printf 'Fecha: %s\n' "$(date -Is)"
    printf 'Kernel: %s\n' "$(uname -a)"
    printf 'Bash: %s\n' "$BASH_VERSION"
    printf 'Nmap: '
    nmap --version 2>/dev/null | head -n 1 || printf 'No instalado\n'
    printf 'Python: '
    python3 --version 2>&1 || printf 'No instalado\n'
} >versiones_laboratorio.txt
```

### 1.4 Ética, alcance y autorización {#sec-1-4}

Una herramienta de ethical hacking no es ética por el lenguaje utilizado ni por la intención declarada por su autor. Su legitimidad depende de la autorización, el objetivo, el alcance acordado y la forma en que se ejecuta.

Un mismo script de reconocimiento puede utilizarse legalmente dentro de un laboratorio propio o de manera indebida contra infraestructura ajena. La responsabilidad recae sobre quien autoriza, diseña y ejecuta la actividad.

Antes de automatizar una prueba deben existir reglas de compromiso claras. Como mínimo, deben definir:

* Organización o propietario que autoriza la evaluación.
* Equipo responsable de realizar las pruebas.
* Direcciones IP, dominios, aplicaciones y cuentas permitidas.
* Activos expresamente excluidos.
* Fecha y horario autorizados.
* Ubicaciones o direcciones de origen permitidas.
* Técnicas autorizadas.
* Técnicas prohibidas.
* Límites de velocidad y concurrencia.
* Tratamiento de datos personales y credenciales.
* Procedimiento de custodia de evidencias.
* Condiciones para detener inmediatamente las pruebas.
* Contactos técnicos y responsables de escalamiento.
* Procedimiento para comunicar incidentes inesperados.
* Reglas aplicables a proveedores y servicios de terceros.

NIST SP 800-115 incluye una plantilla de reglas de compromiso para ayudar a definir y documentar evaluaciones técnicas de seguridad.

#### Alcance positivo y negativo

El alcance positivo identifica lo que puede evaluarse:

```text
192.168.56.101
192.168.56.102
portal-laboratorio.example
API de pruebas
Cuenta auditor_test
```

El alcance negativo especifica lo que debe excluirse:

```text
192.168.56.1
Servidor de producción
Sistema de copias de seguridad
Servicios de terceros
Cuentas administrativas reales
```

Una lista amplia como:

```text
192.168.56.0/24
```

no siempre implica que todos sus sistemas estén autorizados. Puede incluir gateways, hipervisores, impresoras, dispositivos personales o componentes administrados por terceros.

El script debe aplicar la interpretación más restrictiva. Cuando exista una duda, debe detenerse y solicitar validación humana.

#### Autorización escrita

La autorización debería ser verificable y conservarse junto con la documentación del proyecto. No basta con que una persona afirme verbalmente que el propietario está de acuerdo si esa persona no posee autoridad para aprobar la actividad.

El documento debe identificar:

* Quién autoriza.
* Qué organización representa.
* Quién realizará la evaluación.
* Qué activos están incluidos.
* Durante qué período.
* Bajo qué restricciones.
* Qué tratamiento recibirán los resultados.

La legislación aplicable varía según la jurisdicción. El script no puede determinar por sí mismo si una autorización es jurídicamente válida. La aprobación del objetivo debe resolverse antes de la ejecución.

#### Control mediante lista permitida

Una medida fundamental consiste en incorporar una lista exacta de objetivos permitidos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly -a ALLOWED_TARGETS=(
    '192.168.56.101'
    '192.168.56.102'
    'metasploitable.lab'
)

is_allowed_target() {
    local candidate="$1"
    local allowed_target

    for allowed_target in "${ALLOWED_TARGETS[@]}"; do
        if [[ "$candidate" == "$allowed_target" ]]; then
            return 0
        fi
    done

    return 1
}

main() {
    if (( $# != 1 )); then
        printf 'Uso: %s OBJETIVO\n' "${0##*/}" >&2
        exit 2
    fi

    readonly target="$1"

    if ! is_allowed_target "$target"; then
        printf 'Objetivo rechazado: %s\n' "$target" >&2
        exit 3
    fi

    printf 'Objetivo autorizado: %s\n' "$target"
}

main "$@"
```

La variable se utiliza siempre entre comillas:

```bash
"$target"
```

Esto impide que Bash divida su contenido en varios argumentos o expanda comodines accidentalmente.

La lista permitida no debería descargarse automáticamente desde una ubicación no confiable ni aceptar modificaciones sin registro. En proyectos reales puede almacenarse en un archivo firmado, una configuración protegida o un sistema de gestión aprobado.

#### Confirmación interactiva

Para operaciones con impacto puede agregarse una confirmación:

```bash
printf 'Objetivo autorizado: %s\n' "$target"
read -r -p 'Escriba AUTORIZADO para continuar: ' confirmation

if [[ "$confirmation" != 'AUTORIZADO' ]]; then
    printf '%s\n' 'Operación cancelada.'
    exit 4
fi
```

La confirmación manual no reemplaza la lista permitida. Un operador puede escribir una palabra de confirmación por error o sin comprender el objetivo seleccionado.

#### Ventana de ejecución

Un script puede verificar una ventana horaria. El siguiente ejemplo permite continuar únicamente entre las 18:00 y las 22:59:

```bash
current_hour="$(date '+%H')"

if (( 10#$current_hour < 18 || 10#$current_hour > 22 )); then
    printf 'Fuera de la ventana autorizada: %s\n' \
        "$(date -Is)" >&2
    exit 5
fi
```

El prefijo `10#` fuerza la interpretación decimal y evita problemas con valores que comienzan con cero.

Una comprobación local de hora es solamente un control auxiliar. Deben considerarse la zona horaria, la sincronización del reloj y la posibilidad de que el período autorizado incluya fechas concretas.

#### Condiciones de detención

El script debe detenerse cuando ocurra cualquiera de estas situaciones:

* El objetivo no aparece en la lista permitida.
* La autorización ha vencido.
* Se detecta un activo inesperado.
* Falta una dependencia crítica.
* No puede crearse el registro de actividad.
* Se ejecuta con privilegios incorrectos.
* Se supera el límite de errores.
* Se observa degradación del servicio.
* El responsable solicita detener las pruebas.
* Los resultados indican que podría afectarse información sensible.
* El comportamiento real no coincide con el previsto.

Automatizar no significa continuar a cualquier costo. En seguridad, detenerse ante una condición incierta es con frecuencia la decisión correcta.

#### Registro de actividad

Cada ejecución debería registrar al menos:

* Fecha y hora.
* Usuario.
* Host de origen.
* Script y versión.
* Objetivo.
* Acción solicitada.
* Resultado.
* Código de salida.
* Ruta de las evidencias.

Ejemplo:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly LOG_DIR="$HOME/auditorias/logs"
mkdir -p -- "$LOG_DIR"

readonly LOG_FILE="$LOG_DIR/actividad_$(date '+%Y%m%d').log"

log_event() {
    local level="$1"
    local message="$2"

    printf '%s\t%s\tusuario=%s\thost=%s\t%s\n' \
        "$(date -Is)" \
        "$level" \
        "$(id -un)" \
        "$(hostname)" \
        "$message" |
        tee -a "$LOG_FILE"
}

log_event 'INFO' 'Inicio del script'
log_event 'INFO' 'Verificación local completada'
```

No deben escribirse contraseñas, tokens, claves privadas ni secretos completos dentro de los logs. Cuando una evidencia sensible sea imprescindible, debe aplicarse el procedimiento de custodia definido para el proyecto.

#### Script integrado de preejecución

El siguiente programa reúne los conceptos iniciales del capítulo. No realiza escaneos ni explotación. Valida el usuario, comprueba dependencias, limita los objetivos y crea un registro previo a la auditoría:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_NAME="${0##*/}"
readonly SCRIPT_VERSION='1.0.0'

readonly -a REQUIRED_COMMANDS=(
    date
    getent
    hostname
    id
    mkdir
    tee
)

readonly -a ALLOWED_TARGETS=(
    '192.168.56.101'
    '192.168.56.102'
    'metasploitable.lab'
)

readonly PROJECT_DIR="$HOME/auditorias/laboratorio-bash"
readonly LOG_DIR="$PROJECT_DIR/logs"
readonly LOG_FILE="$LOG_DIR/preflight_$(date '+%Y%m%d_%H%M%S').log"

usage() {
    printf 'Uso: %s OBJETIVO\n' "$SCRIPT_NAME"
    printf '%s\n' 'Objetivos permitidos:'

    local item
    for item in "${ALLOWED_TARGETS[@]}"; do
        printf '  - %s\n' "$item"
    done
}

log_event() {
    local level="$1"
    local message="$2"

    printf '%s\t%s\t%s\n' \
        "$(date -Is)" \
        "$level" \
        "$message" |
        tee -a "$LOG_FILE"
}

require_commands() {
    local command_name

    for command_name in "${REQUIRED_COMMANDS[@]}"; do
        if ! command -v "$command_name" >/dev/null 2>&1; then
            printf 'Error: dependencia ausente: %s\n' \
                "$command_name" >&2
            return 1
        fi
    done
}

is_allowed_target() {
    local candidate="$1"
    local allowed_target

    for allowed_target in "${ALLOWED_TARGETS[@]}"; do
        if [[ "$candidate" == "$allowed_target" ]]; then
            return 0
        fi
    done

    return 1
}

reject_root() {
    if (( EUID == 0 )); then
        printf '%s\n' \
            'Error: ejecute el preflight sin privilegios de root.' >&2
        return 1
    fi
}

prepare_directories() {
    mkdir -p -- "$LOG_DIR"
    chmod 700 "$PROJECT_DIR" "$LOG_DIR"
}

resolve_target() {
    local target="$1"

    if getent ahosts "$target" >/dev/null 2>&1; then
        getent ahosts "$target" |
            awk '!seen[$1]++ {print $1}'
        return 0
    fi

    return 1
}

main() {
    if (( $# != 1 )); then
        usage >&2
        exit 2
    fi

    readonly target="$1"

    reject_root
    require_commands
    prepare_directories

    log_event 'INFO' \
        "script=$SCRIPT_NAME version=$SCRIPT_VERSION"
    log_event 'INFO' \
        "usuario=$(id -un) uid=$(id -u) host=$(hostname)"
    log_event 'INFO' \
        "objetivo_solicitado=$target"

    if ! is_allowed_target "$target"; then
        log_event 'ERROR' \
            "objetivo_fuera_de_alcance=$target"
        printf 'Objetivo rechazado o fuera de alcance: %s\n' \
            "$target" >&2
        exit 3
    fi

    log_event 'INFO' \
        "objetivo_autorizado=$target"

    if resolved_addresses="$(resolve_target "$target")"; then
        while IFS= read -r address; do
            log_event 'INFO' \
                "objetivo=$target direccion_resuelta=$address"
        done <<<"$resolved_addresses"
    else
        log_event 'WARN' \
            "objetivo=$target resolucion=no_disponible"
    fi

    printf '\n%s\n' 'Preflight completado.'
    printf 'Objetivo: %s\n' "$target"
    printf 'Registro: %s\n' "$LOG_FILE"
    printf '%s\n' \
        'No se ejecutaron escaneos ni pruebas intrusivas.'
}

main "$@"
```

El archivo puede prepararse y ejecutarse mediante:

```bash
chmod 700 preflight_auditoria.sh
bash -n preflight_auditoria.sh
./preflight_auditoria.sh 192.168.56.101
```

Un objetivo no autorizado será rechazado:

```bash
./preflight_auditoria.sh 8.8.8.8
```

Salida esperada:

```text
Objetivo rechazado o fuera de alcance
```

La automatización responsable comienza antes de ejecutar la primera herramienta de seguridad. La validación del entorno, el usuario, las dependencias, el objetivo y la autorización debe formar parte del propio diseño del script.

### Referencias y fuentes

1. GNU Project. *Bash Reference Manual: Shell Scripts*. Describe la ejecución de scripts, la activación del permiso de ejecución y el procesamiento de archivos por Bash. ([GNU][cap01-ref1])

2. The Open Group. *POSIX.1-2024, Shell Command Language*. Define la shell como intérprete de lenguaje de comandos y documenta sus operaciones, expansiones, parámetros y construcciones fundamentales. ([The Open Group][cap01-ref2])

3. Kali Linux Documentation. *All about sudo*. Documenta el uso de `sudo` y advierte sobre los riesgos de configurar elevación sin autenticación. ([Kali Linux][cap01-ref3])

4. Kali Linux Documentation. *Kali Linux User Policy* y *Kali’s Default Credentials*. Describen la política de usuario no root y los mecanismos utilizados para realizar operaciones privilegiadas. ([Kali Linux][cap01-ref4])

5. Kali Linux Documentation. *Updating Kali*. Recomienda verificar las herramientas antes de una evaluación y evitar actualizaciones durante el trabajo cuando puedan afectar el entorno necesario. ([Kali Linux][cap01-ref5])

6. National Institute of Standards and Technology. *NIST SP 800-115: Technical Guide to Information Security Testing and Assessment*. Proporciona recomendaciones para planificar evaluaciones técnicas e incluye una plantilla de reglas de compromiso. ([csrc.nist.gov][cap01-ref6])

[cap01-ref1]: https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html "Shell Scripts (Bash Reference Manual)"
[cap01-ref2]: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html "2. Shell Command Language"
[cap01-ref3]: https://www.kali.org/docs/general-use/sudo/ "All about sudo | Kali Linux Documentation"
[cap01-ref4]: https://www.kali.org/docs/policy/kali-linux-user-policy/ "Kali Linux User Policy"
[cap01-ref5]: https://www.kali.org/docs/general-use/updating-kali/ "Updating Kali | Kali Linux Documentation"
[cap01-ref6]: https://csrc.nist.gov/pubs/sp/800/115/final "Technical Guide to Information Security Testing and Assessment"

---

## Capítulo 2. Comandos, variables y argumentos {#capitulo-2}

Los scripts reutilizables no deben depender de valores escritos directamente en el código. Un programa de auditoría debe poder recibir objetivos, puertos, rutas, nombres de archivos y opciones sin que sea necesario modificarlo antes de cada ejecución.

Bash proporciona variables, parámetros posicionales, sustitución de comandos y códigos de salida para transportar información entre el operador, el script y las herramientas del sistema. Estos mecanismos parecen sencillos, pero una expansión sin comillas o un argumento no validado puede cambiar por completo el significado de un comando.

En Kali Linux, la shell interactiva puede ser Zsh, pero un archivo que declare Bash en su `shebang` será interpretado por Bash cuando se ejecute directamente. Por esta razón, no debe asumirse que todo lo que funciona en la terminal interactiva se comportará de la misma manera dentro de un script de Bash. ([Kali Linux][cap02-ref1])

### 2.1 Variables y tipos de datos {#sec-2-1}

Una variable de Bash asocia un nombre con un valor. La asignación se realiza sin espacios alrededor del signo igual:

```bash
objetivo="192.168.56.101"
puerto="443"
proyecto="auditoria_laboratorio"
```

Las siguientes asignaciones son incorrectas:

```bash
objetivo = "192.168.56.101"
puerto = 443
```

Bash interpretaría `objetivo` y `puerto` como nombres de comandos, no como variables.

Para recuperar un valor se utiliza el signo `$`:

```bash
printf 'Objetivo: %s\n' "$objetivo"
printf 'Puerto: %s\n' "$puerto"
printf 'Proyecto: %s\n' "$proyecto"
```

Las llaves permiten delimitar claramente el nombre:

```bash
archivo="${proyecto}_resultados.txt"
printf 'Archivo: %s\n' "$archivo"
```

Sin llaves, Bash podría intentar expandir una variable diferente:

```bash
archivo="$proyecto_resultados.txt"
```

En este caso buscaría una variable llamada `proyecto_resultados`, no la variable `proyecto` seguida del texto `_resultados.txt`.

#### Variables de texto

Bash almacena normalmente los valores como cadenas de caracteres:

```bash
dominio="servidor-laboratorio.local"
descripcion="Servidor web autorizado"
ruta="/home/kali/auditorias"
```

Incluso un valor que contiene únicamente dígitos puede tratarse como texto:

```bash
puerto="8080"
```

Esto resulta apropiado cuando el valor será mostrado, comparado como cadena o enviado como argumento a otro programa.

#### Variables numéricas

La expansión aritmética permite realizar operaciones:

```bash
puerto_inicial=8000
desplazamiento=80
puerto_final=$((puerto_inicial + desplazamiento))

printf 'Puerto calculado: %d\n' "$puerto_final"
```

También puede utilizarse `declare -i` para marcar una variable como entera:

```bash
declare -i intentos=3
intentos+=1

printf 'Intentos: %d\n' "$intentos"
```

La declaración entera no debe utilizarse como único mecanismo de validación para datos proporcionados por el operador. Una entrada inesperada puede interpretarse como una expresión aritmética. Antes de realizar cálculos, conviene comprobar que el valor contiene solamente dígitos:

```bash
puerto="443"

if [[ "$puerto" =~ ^[0-9]+$ ]]; then
    printf '%s\n' 'El puerto posee formato numérico.'
else
    printf '%s\n' 'Error: el puerto no es numérico.' >&2
    exit 1
fi
```

Después se verifica el rango:

```bash
if (( puerto >= 1 && puerto <= 65535 )); then
    printf 'Puerto válido: %d\n' "$puerto"
else
    printf 'Puerto fuera de rango: %s\n' "$puerto" >&2
    exit 1
fi
```

#### Variables de solo lectura

Los valores que no deberían modificarse pueden declararse mediante `readonly`:

```bash
readonly SCRIPT_VERSION="1.0.0"
readonly PROJECT_NAME="laboratorio-bash"
readonly MAX_ATTEMPTS=3
```

Otra forma equivalente es:

```bash
declare -r AUTHOR="Alejandro G Vera"
```

Un intento posterior de modificar la variable produce un error:

```bash
SCRIPT_VERSION="2.0.0"
```

Las constantes reducen la posibilidad de que una función o una parte distante del script cambie accidentalmente una configuración crítica.

#### Variables locales

Las variables creadas dentro de una función son globales por defecto. Para limitar su alcance se utiliza `local`:

```bash
show_target() {
    local target="$1"
    local timestamp

    timestamp="$(date -Is)"
    printf '[%s] Objetivo: %s\n' "$timestamp" "$target"
}

show_target "192.168.56.101"
```

La variable `target` existe únicamente dentro de la función. Esta separación evita que una función sobrescriba accidentalmente una variable utilizada por otra parte del programa.

#### Variables de entorno

Una variable normal pertenece a la shell actual:

```bash
PROJECT_NAME="auditoria-web"
```

Para transmitirla a procesos secundarios se utiliza `export`:

```bash
export PROJECT_NAME
```

También puede declararse y exportarse en una sola línea:

```bash
export AUDIT_MODE="laboratorio"
```

Un proceso secundario podrá leerla:

```bash
bash -c 'printf "Modo recibido: %s\n" "$AUDIT_MODE"'
```

No deben almacenarse contraseñas, tokens o claves privadas en variables de entorno salvo que una herramienta y un procedimiento controlado lo requieran expresamente. Otros procesos, volcados de memoria, registros o mecanismos de diagnóstico podrían exponer esos valores.

#### Variables especiales del entorno

Bash y Linux proporcionan variables predefinidas:

```bash
printf 'Usuario: %s\n' "${USER:-desconocido}"
printf 'Directorio personal: %s\n' "$HOME"
printf 'Directorio actual: %s\n' "$PWD"
printf 'Shell configurada: %s\n' "${SHELL:-no definida}"
printf 'Rutas de comandos: %s\n' "$PATH"
```

No debe asumirse que todas estarán definidas. La expansión:

```bash
"${USER:-desconocido}"
```

utiliza `desconocido` cuando `USER` está vacía o no existe.

Otros operadores útiles son:

```bash
valor="${variable:-predeterminado}"
valor="${variable-predeterminado}"
valor="${variable:=predeterminado}"
valor="${variable:?mensaje de error}"
```

Sus diferencias son importantes:

```bash
target="${TARGET:-192.168.56.101}"
```

Utiliza un valor predeterminado si `TARGET` está vacía o no definida.

```bash
target="${TARGET-192.168.56.101}"
```

Solo utiliza el valor predeterminado si `TARGET` no está definida. Una cadena vacía se conserva.

```bash
: "${TARGET:?Debe definir la variable TARGET}"
```

Interrumpe el script cuando `TARGET` está vacía o no definida.

La expansión de parámetros forma parte del procesamiento normal de Bash y puede combinar valores predeterminados, comprobar variables y eliminar partes de cadenas. ([GNU][cap02-ref2])

#### Arrays indexados

Un array permite almacenar varios elementos sin separarlos manualmente mediante espacios:

```bash
readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "metasploitable.lab"
)
```

Para recorrer todos los elementos:

```bash
for target in "${ALLOWED_TARGETS[@]}"; do
    printf 'Objetivo permitido: %s\n' "$target"
done
```

Para obtener la cantidad:

```bash
printf 'Cantidad: %d\n' "${#ALLOWED_TARGETS[@]}"
```

Para acceder a una posición:

```bash
printf 'Primer objetivo: %s\n' "${ALLOWED_TARGETS[0]}"
```

La expansión `"${array[@]}"` conserva cada elemento como un argumento separado. Esta propiedad es esencial cuando los valores contienen espacios.

#### Comillas simples y dobles

Las comillas simples conservan el contenido literalmente:

```bash
mensaje='El valor de $HOME no será expandido'
printf '%s\n' "$mensaje"
```

Salida:

```text
El valor de $HOME no será expandido
```

Las comillas dobles permiten expandir variables y sustituciones de comandos:

```bash
mensaje="El directorio personal es $HOME"
printf '%s\n' "$mensaje"
```

Una variable debe expandirse entre comillas salvo que se busque deliberadamente separación de palabras o expansión de patrones:

```bash
printf '%s\n' "$objetivo"
```

Este uso es peligroso:

```bash
printf '%s\n' $objetivo
```

Si el valor contiene espacios, tabulaciones o comodines, Bash puede convertirlo en varios argumentos o expandirlo como nombres de archivos.

Ejemplo:

```bash
archivo="informe final.txt"

touch "$archivo"
ls -l "$archivo"
```

Sin comillas:

```bash
touch $archivo
```

se crearían dos archivos:

```text
informe
final.txt
```

#### Datos no controlados

Un valor proporcionado por el operador debe tratarse como dato, no como código:

```bash
target="$1"
printf 'Objetivo recibido: %s\n' "$target"
```

No debe utilizarse `eval` para reconstruir comandos:

```bash
eval "nmap $target"
```

Si `target` contiene operadores de shell, `eval` puede interpretarlos como nuevas instrucciones.

La forma segura consiste en construir los argumentos como un array:

```bash
nmap_arguments=(
    "-sV"
    "--"
    "$target"
)

printf 'Comando preparado:'
printf ' %q' nmap "${nmap_arguments[@]}"
printf '\n'
```

La opción `--`, cuando es admitida por la herramienta, indica el final de las opciones. De este modo, un objetivo que comenzara con un guion no sería interpretado como un parámetro adicional.

El comando anterior solamente muestra la instrucción preparada. Para ejecutarla dentro de un alcance autorizado:

```bash
nmap "${nmap_arguments[@]}"
```

Antes de llegar a esa línea, el objetivo debe haber sido validado mediante una lista permitida.

### 2.2 Argumentos posicionales {#sec-2-2}

Los argumentos posicionales son los valores escritos después del nombre del script:

```bash
./auditoria.sh 192.168.56.101 443 resultados.txt
```

Bash los asigna de esta forma:

```text
$0 = ./auditoria.sh
$1 = 192.168.56.101
$2 = 443
$3 = resultados.txt
```

La cantidad de argumentos se encuentra en `$#`. Los parámetros posicionales comienzan en `$1`, mientras que `$0` representa el nombre utilizado para invocar el script. Este comportamiento está definido tanto por Bash como por el lenguaje de shell estandarizado por POSIX. ([GNU][cap02-ref3])

Ejemplo:

```bash
#!/usr/bin/env bash

printf 'Script: %s\n' "$0"
printf 'Primer argumento: %s\n' "${1:-no recibido}"
printf 'Segundo argumento: %s\n' "${2:-no recibido}"
printf 'Cantidad: %d\n' "$#"
```

La expansión `${1:-no recibido}` evita un error cuando el argumento no existe.

#### Validación de cantidad

Un script debe comprobar la cantidad de argumentos antes de utilizarlos:

```bash
#!/usr/bin/env bash

set -u

if (( $# != 2 )); then
    printf 'Uso: %s OBJETIVO PUERTO\n' "${0##*/}" >&2
    exit 2
fi

readonly target="$1"
readonly port="$2"

printf 'Objetivo: %s\n' "$target"
printf 'Puerto: %s\n' "$port"
```

La expresión:

```bash
"${0##*/}"
```

elimina la ruta y conserva únicamente el nombre del script.

Si se ejecuta:

```bash
/home/kali/scripts/auditoria.sh
```

el resultado será:

```text
auditoria.sh
```

#### Diferencia entre `$@` y `$*`

`$@` y `$*` representan todos los argumentos, pero su comportamiento entre comillas es diferente.

Este es el método recomendado:

```bash
for argument in "$@"; do
    printf 'Argumento: <%s>\n' "$argument"
done
```

Cada argumento se conserva como una unidad independiente.

Ejemplo:

```bash
./mostrar.sh "servidor web" 443 "informe final.txt"
```

Resultado:

```text
Argumento: <servidor web>
Argumento: <443>
Argumento: <informe final.txt>
```

Con `"$*"`, todos los argumentos se convierten en una única cadena:

```bash
printf 'Todos juntos: <%s>\n' "$*"
```

Resultado:

```text
Todos juntos: <servidor web 443 informe final.txt>
```

Para reenviar argumentos a otra función o comando debe utilizarse:

```bash
function_name "$@"
```

No debe utilizarse:

```bash
function_name $@
```

porque se perderían los límites originales de los argumentos.

#### Argumentos superiores a nueve

Los parámetros del uno al nueve pueden escribirse directamente:

```bash
"$1"
"$2"
"$9"
```

A partir del décimo deben utilizarse llaves:

```bash
"${10}"
"${11}"
```

Escribir:

```bash
"$10"
```

puede interpretarse como `$1` seguido del carácter `0`.

#### Uso de shift

`shift` elimina el primer argumento y desplaza los restantes:

```bash
#!/usr/bin/env bash

while (( $# > 0 )); do
    printf 'Procesando: %s\n' "$1"
    shift
done
```

Si los argumentos iniciales son:

```text
uno dos tres
```

las iteraciones reciben:

```text
uno
dos
tres
```

También puede desplazarse más de una posición:

```bash
shift 2
```

Antes de hacerlo debe comprobarse que existan suficientes argumentos.

#### Script configurable mediante argumentos

El siguiente programa recibe un objetivo, un puerto y un archivo de salida. No realiza conexiones; valida y registra la configuración solicitada:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_NAME="${0##*/}"

usage() {
    printf 'Uso: %s OBJETIVO PUERTO ARCHIVO\n' "$SCRIPT_NAME"
    printf 'Ejemplo: %s 192.168.56.101 443 resultado.txt\n' \
        "$SCRIPT_NAME"
}

validate_port() {
    local port="$1"

    if [[ ! "$port" =~ ^[0-9]+$ ]]; then
        printf 'Error: puerto no numérico: %s\n' "$port" >&2
        return 1
    fi

    if (( port < 1 || port > 65535 )); then
        printf 'Error: puerto fuera de rango: %s\n' "$port" >&2
        return 1
    fi
}

main() {
    if (( $# != 3 )); then
        usage >&2
        return 2
    fi

    local target="$1"
    local port="$2"
    local output_file="$3"

    validate_port "$port"

    {
        printf 'Fecha: %s\n' "$(date -Is)"
        printf 'Usuario: %s\n' "$(id -un)"
        printf 'Objetivo: %s\n' "$target"
        printf 'Puerto: %s\n' "$port"
    } >"$output_file"

    printf 'Configuración guardada en: %s\n' "$output_file"
}

main "$@"
```

Ejecución:

```bash
chmod 700 configurar_objetivo.sh
./configurar_objetivo.sh \
    192.168.56.101 \
    443 \
    perfil_objetivo.txt
```

El operador puede cambiar los valores sin modificar el código.

#### Opciones simples

Puede crearse un analizador básico mediante `case` y `shift`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

target=""
port=""
output_file="resultado.txt"

usage() {
    printf 'Uso: %s -t OBJETIVO -p PUERTO [-o ARCHIVO]\n' \
        "${0##*/}"
}

while (( $# > 0 )); do
    case "$1" in
        -t|--target)
            (( $# >= 2 )) || {
                printf '%s\n' 'Falta el valor del objetivo.' >&2
                exit 2
            }
            target="$2"
            shift 2
            ;;
        -p|--port)
            (( $# >= 2 )) || {
                printf '%s\n' 'Falta el valor del puerto.' >&2
                exit 2
            }
            port="$2"
            shift 2
            ;;
        -o|--output)
            (( $# >= 2 )) || {
                printf '%s\n' 'Falta el nombre del archivo.' >&2
                exit 2
            }
            output_file="$2"
            shift 2
            ;;
        -h|--help)
            usage
            exit 0
            ;;
        --)
            shift
            break
            ;;
        *)
            printf 'Opción desconocida: %s\n' "$1" >&2
            usage >&2
            exit 2
            ;;
    esac
done

if [[ -z "$target" || -z "$port" ]]; then
    printf '%s\n' 'Debe indicar objetivo y puerto.' >&2
    usage >&2
    exit 2
fi

printf 'Objetivo: %s\n' "$target"
printf 'Puerto: %s\n' "$port"
printf 'Salida: %s\n' "$output_file"
```

Este mecanismo es suficiente para interfaces pequeñas. Los scripts con opciones más complejas pueden utilizar el comando interno `getopts`.

### 2.3 Sustitución de comandos {#sec-2-3}

La sustitución de comandos ejecuta una instrucción y coloca su salida estándar dentro de una palabra o asignación:

```bash
timestamp="$(date -Is)"
current_user="$(id -un)"
hostname_value="$(hostname)"
```

Después puede reutilizarse la información:

```bash
printf 'Fecha: %s\n' "$timestamp"
printf 'Usuario: %s\n' "$current_user"
printf 'Host: %s\n' "$hostname_value"
```

La forma moderna es:

```bash
$(comando)
```

La sintaxis histórica con acentos graves también existe:

```bash
`comando`
```

`$(...)` es más legible y puede anidarse con mayor claridad:

```bash
message="Usuario $(id -un) en $(hostname)"
```

POSIX define que la sustitución ejecuta los comandos y reemplaza la expresión con su salida estándar, eliminando los caracteres de nueva línea situados al final. ([The Open Group][cap02-ref4])

#### Eliminación de saltos finales

El siguiente comando produce una línea terminada en salto:

```bash
printf 'kali\n'
```

Al capturarla:

```bash
value="$(printf 'kali\n\n')"
printf '<%s>\n' "$value"
```

los saltos de línea finales son eliminados.

Los saltos internos se conservan:

```bash
interfaces="$(ip -brief link)"

printf '%s\n' "$interfaces"
```

Sin embargo, si la variable se expande sin comillas:

```bash
printf '%s\n' $interfaces
```

se perderá la estructura original porque Bash aplicará separación de palabras y expansión de nombres de archivo.

La forma correcta es:

```bash
printf '%s\n' "$interfaces"
```

#### Captura de fecha y datos locales

Un inventario básico puede utilizar varias sustituciones:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly timestamp="$(date -Is)"
readonly username="$(id -un)"
readonly uid_value="$(id -u)"
readonly hostname_value="$(hostname)"
readonly kernel="$(uname -sr)"
readonly architecture="$(uname -m)"

printf 'Fecha: %s\n' "$timestamp"
printf 'Usuario: %s\n' "$username"
printf 'UID: %s\n' "$uid_value"
printf 'Host: %s\n' "$hostname_value"
printf 'Kernel: %s\n' "$kernel"
printf 'Arquitectura: %s\n' "$architecture"
```

#### Obtención de la interfaz de salida

En un laboratorio, puede resultar útil identificar la interfaz que el sistema utilizaría para alcanzar un objetivo autorizado:

```bash
target="192.168.56.101"

route_information="$(ip route get "$target" 2>/dev/null)"
printf '%s\n' "$route_information"
```

Para extraer la interfaz:

```bash
interface="$(
    ip route get "$target" 2>/dev/null |
        awk '
            {
                for (i = 1; i <= NF; i++) {
                    if ($i == "dev") {
                        print $(i + 1)
                        exit
                    }
                }
            }
        '
)"
```

Después:

```bash
if [[ -n "$interface" ]]; then
    printf 'Interfaz prevista: %s\n' "$interface"
else
    printf 'No se pudo determinar una ruta hacia %s\n' \
        "$target" >&2
fi
```

`ip route get` consulta la decisión de enrutamiento local. No sustituye una validación de alcance ni demuestra que el objetivo sea accesible.

#### Captura de varias líneas

Cuando cada línea debe conservarse como elemento independiente, es preferible utilizar un array:

```bash
mapfile -t interfaces < <(
    ip -brief link |
        awk '{print $1}'
)

for interface in "${interfaces[@]}"; do
    printf 'Interfaz: %s\n' "$interface"
done
```

La construcción:

```bash
< <(comando)
```

es una sustitución de procesos de Bash. Permite que `mapfile` lea directamente la salida sin perder el contexto de la shell actual.

Otra alternativa portable consiste en utilizar un bucle:

```bash
while IFS= read -r line; do
    printf 'Línea: %s\n' "$line"
done <archivo.txt
```

`IFS=` evita eliminar espacios al comienzo o al final, y `-r` impide que `read` interprete barras invertidas.

#### Captura de salida y error

La sustitución de comandos captura únicamente la salida estándar:

```bash
output="$(command 2>errores.txt)"
```

Para combinar la salida normal y los errores:

```bash
output="$(command 2>&1)"
```

Combinar ambos flujos puede dificultar el procesamiento. En una auditoría suele ser preferible conservarlos por separado:

```bash
stdout_file="$(mktemp)"
stderr_file="$(mktemp)"

if command >"$stdout_file" 2>"$stderr_file"; then
    printf '%s\n' 'Comando completado.'
else
    printf '%s\n' 'El comando produjo un error.' >&2
fi
```

Los archivos temporales deberían eliminarse mediante `trap`:

```bash
cleanup() {
    rm -f -- "$stdout_file" "$stderr_file"
}

trap cleanup EXIT
```

#### Sustitución anidada

Puede utilizarse una sustitución dentro de otra:

```bash
report_name="$(
    printf 'reporte_%s_%s.txt' \
        "$(hostname)" \
        "$(date '+%Y%m%d_%H%M%S')"
)"
```

Una forma más legible consiste en separar las operaciones:

```bash
hostname_value="$(hostname)"
timestamp="$(date '+%Y%m%d_%H%M%S')"
report_name="reporte_${hostname_value}_${timestamp}.txt"
```

La legibilidad es una propiedad de seguridad. Un script difícil de revisar aumenta la posibilidad de que un comportamiento inesperado pase inadvertido.

### 2.4 Códigos de salida {#sec-2-4}

Cada comando devuelve un estado numérico. Un código `0` representa éxito. Un valor distinto de cero indica error, resultado negativo o una condición especial definida por el programa.

El parámetro especial `$?` contiene el estado del comando ejecutado inmediatamente antes:

```bash
true
printf 'Estado de true: %d\n' "$?"

false
printf 'Estado de false: %d\n' "$?"
```

La consulta debe realizarse inmediatamente:

```bash
command
status=$?
```

Este código es incorrecto:

```bash
command
printf '%s\n' 'Comando ejecutado'
status=$?
```

`status` contendrá el resultado de `printf`, no el del comando original.

#### Condicionales directos

Generalmente no es necesario consultar `$?` manualmente. Un comando puede colocarse directamente dentro de `if`:

```bash
if command -v nmap >/dev/null 2>&1; then
    printf '%s\n' 'Nmap está disponible.'
else
    printf '%s\n' 'Nmap no está instalado.' >&2
fi
```

También puede negarse el resultado:

```bash
if ! command -v python3 >/dev/null 2>&1; then
    printf '%s\n' 'Falta Python 3.' >&2
    exit 1
fi
```

#### Estados comunes de la shell

POSIX establece algunos estados importantes:

* `0`: ejecución exitosa.
* `126`: el comando fue encontrado, pero no pudo ejecutarse.
* `127`: no se encontró el comando.
* Un valor superior a `128`: el comando terminó debido a una señal.

Bash representa normalmente la finalización por una señal `N` mediante `128 + N`. ([The Open Group][cap02-ref4])

Ejemplo de comando inexistente:

```bash
comando_que_no_existe
status=$?

printf 'Estado: %d\n' "$status"
```

El resultado habitual será:

```text
Estado: 127
```

#### Estados definidos por el script

Un script puede reservar códigos para diferentes errores:

```bash
readonly EXIT_SUCCESS=0
readonly EXIT_GENERAL_ERROR=1
readonly EXIT_USAGE_ERROR=2
readonly EXIT_SCOPE_ERROR=3
readonly EXIT_DEPENDENCY_ERROR=4
readonly EXIT_OUTPUT_ERROR=5
```

Uso:

```bash
if (( $# != 1 )); then
    printf 'Uso: %s OBJETIVO\n' "${0##*/}" >&2
    exit "$EXIT_USAGE_ERROR"
fi
```

Un objetivo fuera del alcance:

```bash
printf 'Objetivo no autorizado: %s\n' "$target" >&2
exit "$EXIT_SCOPE_ERROR"
```

La documentación debe explicar el significado de cada código.

#### Estados de funciones

Una función utiliza `return`:

```bash
validate_port() {
    local port="$1"

    [[ "$port" =~ ^[0-9]+$ ]] || return 1
    (( port >= 1 && port <= 65535 )) || return 1

    return 0
}
```

Puede evaluarse directamente:

```bash
if validate_port "$port"; then
    printf 'Puerto válido: %s\n' "$port"
else
    printf 'Puerto inválido: %s\n' "$port" >&2
fi
```

Si no se utiliza `return`, el estado de la función será el del último comando ejecutado.

`return` se utiliza para funciones o archivos cargados mediante `source`. `exit` finaliza el script o la shell no interactiva completa.

#### Captura simultánea de salida y estado

La siguiente forma conserva la salida y permite conocer si el comando funcionó:

```bash
if output="$(getent ahosts "$target" 2>/dev/null)"; then
    status=0
else
    status=$?
fi
```

Después:

```bash
if (( status == 0 )); then
    printf 'Resolución obtenida:\n%s\n' "$output"
else
    printf 'No se pudo resolver: %s\n' "$target" >&2
fi
```

No debe escribirse:

```bash
output="$(getent ahosts "$target")"
status=$?
```

dentro de un script que use `set -e` sin comprender sus efectos, porque una sustitución fallida podría provocar una terminación anticipada según el contexto.

La estructura `if output="$(...)"; then` expresa claramente que el fallo es una condición prevista.

#### Pipelines

En un pipeline:

```bash
command_a | command_b
```

el estado obtenido normalmente corresponde al último comando.

Ejemplo:

```bash
false | true
printf 'Estado: %d\n' "$?"
```

Sin configuraciones adicionales, el estado puede ser `0` porque `true` fue el último componente.

Con:

```bash
set -o pipefail
```

el pipeline devuelve un estado distinto de cero cuando falla alguno de sus componentes:

```bash
set -o pipefail

false | true
printf 'Estado: %d\n' "$?"
```

Esto es especialmente importante cuando una herramienta genera datos que después son filtrados:

```bash
set -o pipefail

if ip -brief address | grep -v '127.0.0.1' >interfaces.txt; then
    printf '%s\n' 'Inventario generado.'
else
    printf '%s\n' 'Falló algún componente del pipeline.' >&2
fi
```

#### Script integrado

El siguiente programa reúne variables, argumentos, sustitución de comandos y códigos de salida. Solo acepta objetivos incluidos expresamente en una lista permitida y genera un perfil local de preejecución:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_NAME="${0##*/}"
readonly SCRIPT_VERSION="1.0.0"

readonly EXIT_SUCCESS=0
readonly EXIT_GENERAL_ERROR=1
readonly EXIT_USAGE_ERROR=2
readonly EXIT_SCOPE_ERROR=3
readonly EXIT_VALIDATION_ERROR=4
readonly EXIT_RESOLUTION_ERROR=5

readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "metasploitable.lab"
)

usage() {
    printf 'Uso: %s OBJETIVO PUERTO [ARCHIVO]\n' \
        "$SCRIPT_NAME"
    printf 'Ejemplo: %s 192.168.56.101 443 perfil.txt\n' \
        "$SCRIPT_NAME"
}

is_allowed_target() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_TARGETS[@]}"; do
        if [[ "$candidate" == "$allowed" ]]; then
            return 0
        fi
    done

    return 1
}

validate_port() {
    local port="$1"

    if [[ ! "$port" =~ ^[0-9]+$ ]]; then
        return 1
    fi

    if (( port < 1 || port > 65535 )); then
        return 1
    fi

    return 0
}

resolve_target() {
    local target="$1"

    getent ahosts "$target" |
        awk '!seen[$1]++ {print $1}'
}

detect_route_interface() {
    local target="$1"

    ip route get "$target" 2>/dev/null |
        awk '
            {
                for (i = 1; i <= NF; i++) {
                    if ($i == "dev") {
                        print $(i + 1)
                        exit
                    }
                }
            }
        '
}

main() {
    if (( $# < 2 || $# > 3 )); then
        usage >&2
        return "$EXIT_USAGE_ERROR"
    fi

    local target="$1"
    local port="$2"
    local output_file="${3:-perfil_objetivo.txt}"

    local timestamp
    local username
    local hostname_value
    local resolved_addresses
    local route_interface

    timestamp="$(date -Is)"
    username="$(id -un)"
    hostname_value="$(hostname)"

    if ! is_allowed_target "$target"; then
        printf 'Error: objetivo fuera de alcance: %s\n' \
            "$target" >&2
        return "$EXIT_SCOPE_ERROR"
    fi

    if ! validate_port "$port"; then
        printf 'Error: puerto inválido: %s\n' \
            "$port" >&2
        return "$EXIT_VALIDATION_ERROR"
    fi

    if ! resolved_addresses="$(resolve_target "$target" 2>/dev/null)"; then
        printf 'Error: no se pudo resolver: %s\n' \
            "$target" >&2
        return "$EXIT_RESOLUTION_ERROR"
    fi

    route_interface="$(
        detect_route_interface "$target" || true
    )"

    if ! {
        printf 'Script: %s\n' "$SCRIPT_NAME"
        printf 'Versión: %s\n' "$SCRIPT_VERSION"
        printf 'Fecha: %s\n' "$timestamp"
        printf 'Usuario: %s\n' "$username"
        printf 'Host de auditoría: %s\n' "$hostname_value"
        printf 'Objetivo autorizado: %s\n' "$target"
        printf 'Puerto declarado: %s\n' "$port"
        printf 'Interfaz prevista: %s\n' \
            "${route_interface:-no determinada}"
        printf '%s\n' 'Direcciones resueltas:'
        printf '%s\n' "$resolved_addresses"
    } >"$output_file"; then
        printf 'Error: no se pudo escribir: %s\n' \
            "$output_file" >&2
        return "$EXIT_GENERAL_ERROR"
    fi

    printf 'Perfil guardado en: %s\n' "$output_file"
    return "$EXIT_SUCCESS"
}

main "$@"
```

Preparación:

```bash
chmod 700 perfil_objetivo.sh
bash -n perfil_objetivo.sh
```

Ejecución válida:

```bash
./perfil_objetivo.sh \
    192.168.56.101 \
    443 \
    perfil_192.168.56.101.txt
```

Consulta del código final:

```bash
printf 'Código del script: %d\n' "$?"
```

Ejecución con objetivo no autorizado:

```bash
./perfil_objetivo.sh 8.8.8.8 53 perfil.txt
```

El script debe rechazarlo y devolver el código reservado para errores de alcance.

Las variables transportan información, los argumentos permiten configurar cada ejecución, la sustitución de comandos integra resultados del sistema y los códigos de salida comunican el estado de cada operación. Utilizados correctamente, estos elementos convierten una secuencia rígida de comandos en una herramienta verificable, reusable y adecuada para auditorías autorizadas.

### Referencias y fuentes

1. GNU Project. *Bash Reference Manual*. Documentación oficial sobre parámetros, variables, argumentos posicionales, expansiones, sustitución de comandos y estados de salida. ([GNU][cap02-ref3])

2. The Open Group. *POSIX.1-2024: Shell Command Language*. Especificación del lenguaje de shell, los parámetros posicionales, la sustitución de comandos y los códigos de salida normalizados. ([The Open Group][cap02-ref4])

3. GNU Project. *Bash Reference Manual: Exit Status*. Explicación del estado cero, los errores distintos de cero y la representación de procesos terminados por señales. ([ftp.gnu.org][cap02-ref5])

4. Kali Linux. *Kali Linux 2020.4 Release: ZSH Shell by Default*. Documentación oficial sobre la shell interactiva predeterminada de Kali Linux y la disponibilidad de Bash como intérprete alternativo y para scripts. ([Kali Linux][cap02-ref1])

[cap02-ref1]: https://www.kali.org/blog/kali-linux-2020-4-release/ "Kali Linux 2020.4 Release (ZSH, Bash, CME, MOTD, AWS, Docs, Win-KeX & Vagrant) | Kali Linux Blog"
[cap02-ref2]: https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html "Shell Expansions (Bash Reference Manual)"
[cap02-ref3]: https://www.gnu.org/software/bash/manual/bash.pdf "Bash Reference Manual"
[cap02-ref4]: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html "Shell Command Language"
[cap02-ref5]: https://ftp.gnu.org/old-gnu/Manuals/bash/html_node/bashref_50.html "Bash Reference Manual: Exit Status"

---

## Capítulo 3. Entrada, validación y seguridad de datos {#capitulo-3}

Un script de ethical hacking puede recibir información desde argumentos, variables de entorno, archivos de configuración, resultados de otros programas o preguntas interactivas. Ninguna de estas fuentes debe considerarse segura de manera automática.

Una dirección IP con formato incorrecto puede provocar que una herramienta falle. Una ruta manipulada puede sobrescribir archivos importantes. Un valor que comienza con un guion puede ser interpretado como una opción, mientras que ciertos caracteres especiales pueden transformar un dato en una instrucción adicional.

La validación debe realizarse antes de ejecutar cualquier herramienta de reconocimiento. El proceso debe comprobar tres condiciones diferentes:

1. Que el dato tenga el formato esperado.
2. Que su valor sea técnicamente válido.
3. Que se encuentre dentro del alcance autorizado.

Una dirección IPv4 puede estar bien formada y, aun así, pertenecer a un sistema no autorizado. La validación sintáctica no sustituye la verificación de alcance.

### 3.1 Entrada interactiva con read {#sec-3-1}

`read` es un comando interno de Bash que obtiene datos desde la entrada estándar y los asigna a una o más variables. Puede leer información escrita en la terminal, enviada mediante un pipeline o almacenada en un archivo.

Su forma básica es:

```bash
read variable
```

Ejemplo:

```bash
#!/usr/bin/env bash

printf '%s' 'Ingrese el nombre del proyecto: '
read project_name

printf 'Proyecto seleccionado: %s\n' "$project_name"
```

Bash ofrece opciones para mostrar mensajes, impedir la interpretación de barras invertidas, establecer tiempos máximos, limitar caracteres y ocultar la entrada. [cap03-ref1]

#### Uso de read -r

La opción `-r` impide que la barra invertida sea tratada como carácter de escape:

```bash
read -r project_name
```

Debe utilizarse en la mayoría de los casos:

```bash
#!/usr/bin/env bash

read -r -p 'Nombre del proyecto: ' project_name
printf 'Proyecto: %s\n' "$project_name"
```

Sin `-r`, una entrada como:

```text
auditorias\laboratorio
```

podría perder la barra invertida o interpretarse de una manera no prevista.

#### Mensajes con -p

Bash permite mostrar el mensaje directamente mediante `-p`:

```bash
read -r -p 'Objetivo autorizado: ' target
```

El mensaje no se almacena dentro de la variable:

```bash
printf 'Objetivo recibido: %s\n' "$target"
```

Para mantener claridad, la pregunta debe indicar qué formato se espera:

```bash
read -r -p 'IPv4 autorizada, por ejemplo 192.168.56.101: ' target
```

No debe utilizarse una pregunta ambigua como:

```bash
read -r -p 'Objetivo: ' target
```

cuando el script solamente admite direcciones IPv4 individuales.

#### Comprobación de entrada vacía

El operador puede presionar `Enter` sin escribir nada. El script debe detectar esa situación:

```bash
read -r -p 'Nombre del proyecto: ' project_name

if [[ -z "$project_name" ]]; then
    printf '%s\n' 'Error: el nombre no puede estar vacío.' >&2
    exit 1
fi
```

La prueba `-z` devuelve un estado exitoso cuando la longitud de la cadena es cero.

La operación inversa utiliza `-n`:

```bash
if [[ -n "$project_name" ]]; then
    printf 'Nombre recibido: %s\n' "$project_name"
fi
```

#### Valores predeterminados

Puede ofrecerse un valor que será utilizado cuando el operador no introduzca información:

```bash
default_project="auditoria-local"

read -r -p "Nombre del proyecto [$default_project]: " project_name
project_name="${project_name:-$default_project}"

printf 'Proyecto: %s\n' "$project_name"
```

La expansión:

```bash
"${project_name:-$default_project}"
```

utiliza el valor predeterminado si la variable está vacía o no fue definida.

Para un puerto:

```bash
default_port="443"

read -r -p "Puerto [$default_port]: " port
port="${port:-$default_port}"
```

El valor predeterminado también debe validarse. No debe asumirse que una variable de configuración es correcta solo porque fue definida por el autor del script.

#### Entrada silenciosa

La opción `-s` evita mostrar los caracteres escritos:

```bash
read -r -s -p 'Token temporal: ' access_token
printf '\n'
```

Aunque la entrada no aparezca en pantalla, el valor permanece en una variable del proceso. No debe registrarse ni mostrarse posteriormente:

```bash
printf 'Token recibido: %s\n' "$access_token"
```

El valor puede eliminarse cuando deja de ser necesario:

```bash
unset access_token
```

La entrada silenciosa reduce la exposición visual, pero no convierte una variable de Bash en un almacén seguro de secretos.

#### Tiempos máximos

La opción `-t` limita el tiempo de espera:

```bash
if read -r -t 20 -p 'Objetivo autorizado: ' target; then
    printf '\nObjetivo recibido: %s\n' "$target"
else
    printf '\n%s\n' 'Tiempo de espera agotado.' >&2
    exit 1
fi
```

La condición evalúa directamente el código de salida de `read`.

Puede diferenciarse una entrada válida de un tiempo agotado:

```bash
target=""

if ! read -r -t 20 -p 'Objetivo autorizado: ' target; then
    printf '\n%s\n' 'No se recibió una entrada completa.' >&2
    exit 1
fi

if [[ -z "$target" ]]; then
    printf '\n%s\n' 'El objetivo no puede estar vacío.' >&2
    exit 1
fi
```

#### Lectura de un solo carácter

Para confirmaciones puede utilizarse `-n 1`:

```bash
read -r -n 1 -p '¿Continuar? [s/N]: ' answer
printf '\n'

case "$answer" in
    s|S)
        printf '%s\n' 'Operación confirmada.'
        ;;
    *)
        printf '%s\n' 'Operación cancelada.'
        exit 1
        ;;
esac
```

Una confirmación no constituye autorización. Solo reduce la posibilidad de una ejecución accidental.

Para una operación sensible puede exigirse una palabra completa:

```bash
read -r -p 'Escriba AUTORIZADO para continuar: ' confirmation

if [[ "$confirmation" != "AUTORIZADO" ]]; then
    printf '%s\n' 'Confirmación incorrecta.' >&2
    exit 1
fi
```

#### Lectura desde archivos

`read` también permite procesar archivos línea por línea:

```bash
while IFS= read -r target; do
    [[ -z "$target" ]] && continue
    printf 'Objetivo declarado: %s\n' "$target"
done <objetivos.txt
```

`IFS=` evita eliminar espacios iniciales o finales. `-r` conserva las barras invertidas.

Para ignorar líneas vacías y comentarios:

```bash
while IFS= read -r line; do
    [[ -z "$line" ]] && continue
    [[ "$line" == \#* ]] && continue

    printf 'Entrada procesada: %s\n' "$line"
done <objetivos.txt
```

Cada línea debe validarse antes de utilizarse.

#### Función reutilizable de entrada

```bash
prompt_required() {
    local prompt="$1"
    local value=""

    if ! read -r -t 30 -p "$prompt" value; then
        printf '\n%s\n' 'Error: entrada cancelada o agotada.' >&2
        return 1
    fi

    if [[ -z "$value" ]]; then
        printf '\n%s\n' 'Error: se requiere un valor.' >&2
        return 1
    fi

    printf '%s' "$value"
}
```

Uso:

```bash
if target="$(prompt_required 'IPv4 autorizada: ')"; then
    printf '\nObjetivo recibido: %s\n' "$target"
else
    exit 1
fi
```

La sustitución de comandos captura la salida estándar de la función. Por ello, los mensajes de error se envían a `stderr`.

### 3.2 Validación de direcciones IP {#sec-3-2}

Una dirección IPv4 contiene cuatro octetos separados por puntos. Cada octeto debe representar un valor decimal comprendido entre `0` y `255`.

Ejemplos válidos:

```text
192.168.56.101
10.10.10.5
172.16.0.20
```

Ejemplos inválidos:

```text
192.168.1
192.168.1.300
192.168.-1.5
servidor.local
192.168.1.1;id
```

Una expresión regular puede comprobar la estructura general, pero los límites numéricos deben validarse por separado.

#### Validación básica en Bash

```bash
is_valid_ipv4() {
    local ip="$1"
    local octet
    local -a octets

    if [[ ! "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]]; then
        return 1
    fi

    IFS='.' read -r -a octets <<<"$ip"

    if (( ${#octets[@]} != 4 )); then
        return 1
    fi

    for octet in "${octets[@]}"; do
        if (( 10#$octet < 0 || 10#$octet > 255 )); then
            return 1
        fi
    done

    return 0
}
```

El prefijo `10#` obliga a Bash a interpretar el valor como decimal:

```bash
10#$octet
```

Sin este prefijo, ciertos números que comienzan con cero pueden interpretarse con otra base dentro de una expresión aritmética.

Uso:

```bash
target="192.168.56.101"

if is_valid_ipv4 "$target"; then
    printf 'IPv4 válida: %s\n' "$target"
else
    printf 'IPv4 inválida: %s\n' "$target" >&2
    exit 1
fi
```

#### Rechazo de ceros iniciales

Para mantener una representación inequívoca puede rechazarse una dirección como:

```text
192.168.056.101
```

Función estricta:

```bash
is_valid_ipv4_strict() {
    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"

    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        if [[ "$octet" != "0" && "$octet" == 0* ]]; then
            return 1
        fi

        (( 10#$octet <= 255 )) || return 1
    done

    return 0
}
```

#### Validación con Python

Python incluye el módulo `ipaddress`, que permite analizar direcciones y redes IPv4 e IPv6 sin depender de expresiones regulares personalizadas. [cap03-ref3]

Archivo `validate_ip.py`:

```python
#!/usr/bin/env python3

import ipaddress
import sys


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {sys.argv[0]} DIRECCION_IP", file=sys.stderr)
        return 2

    candidate = sys.argv[1]

    try:
        address = ipaddress.ip_address(candidate)
    except ValueError:
        print(f"Dirección inválida: {candidate}", file=sys.stderr)
        return 1

    if address.version != 4:
        print(f"Se esperaba una dirección IPv4: {candidate}", file=sys.stderr)
        return 1

    print(address.compressed)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Preparación:

```bash
chmod 700 validate_ip.py
```

Uso desde Bash:

```bash
if normalized_ip="$(./validate_ip.py "$target")"; then
    printf 'IPv4 normalizada: %s\n' "$normalized_ip"
else
    printf '%s\n' 'El objetivo fue rechazado.' >&2
    exit 1
fi
```

#### Validación del alcance

Una IPv4 válida no necesariamente está autorizada:

```bash
target="8.8.8.8"
```

Su formato es correcto, pero no pertenece al laboratorio privado del ejemplo.

Una lista exacta puede comprobarse así:

```bash
readonly -a ALLOWED_HOSTS=(
    "192.168.56.101"
    "192.168.56.102"
    "192.168.56.103"
)

is_allowed_host() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_HOSTS[@]}"; do
        if [[ "$candidate" == "$allowed" ]]; then
            return 0
        fi
    done

    return 1
}
```

Uso:

```bash
if ! is_valid_ipv4_strict "$target"; then
    printf 'Formato IPv4 inválido: %s\n' "$target" >&2
    exit 1
fi

if ! is_allowed_host "$target"; then
    printf 'Objetivo fuera del alcance: %s\n' "$target" >&2
    exit 1
fi
```

#### Comprobación de una red autorizada con Python

```python
#!/usr/bin/env python3

import ipaddress
import sys

AUTHORIZED_NETWORKS = (
    ipaddress.ip_network("192.168.56.0/24"),
    ipaddress.ip_network("10.10.10.0/28"),
)

EXCLUDED_HOSTS = {
    ipaddress.ip_address("192.168.56.1"),
    ipaddress.ip_address("192.168.56.254"),
}


def is_authorized(candidate: str) -> bool:
    try:
        address = ipaddress.ip_address(candidate)
    except ValueError:
        return False

    if not isinstance(address, ipaddress.IPv4Address):
        return False

    if address in EXCLUDED_HOSTS:
        return False

    return any(address in network for network in AUTHORIZED_NETWORKS)


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {sys.argv[0]} IPv4", file=sys.stderr)
        return 2

    candidate = sys.argv[1]

    if not is_authorized(candidate):
        print(f"Objetivo rechazado: {candidate}", file=sys.stderr)
        return 1

    print(f"Objetivo autorizado: {candidate}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Una red autorizada puede contener sistemas excluidos. Por esta razón, el código comprueba primero la lista de exclusiones.

### 3.3 Validación de puertos y rangos {#sec-3-3}

Los puertos TCP y UDP se representan mediante valores comprendidos entre `0` y `65535`, aunque para los objetivos de un script de auditoría suele restringirse la entrada a valores entre `1` y `65535`.

El puerto `0` posee usos especiales y no representa normalmente un servicio convencional que deba incluirse en una selección ordinaria.

#### Validación de un puerto

```bash
is_valid_port() {
    local port="$1"

    [[ "$port" =~ ^[0-9]+$ ]] || return 1
    (( 10#$port >= 1 && 10#$port <= 65535 )) || return 1

    return 0
}
```

Uso:

```bash
read -r -p 'Puerto autorizado: ' port

if ! is_valid_port "$port"; then
    printf 'Puerto inválido: %s\n' "$port" >&2
    exit 1
fi

printf 'Puerto aceptado: %s\n' "$port"
```

Se rechazarán entradas como:

```text
-1
65536
ssh
80;id
22 80
```

#### Normalización

Puede eliminarse una representación con ceros iniciales convirtiéndola a decimal:

```bash
normalized_port=$((10#$port))
printf 'Puerto normalizado: %d\n' "$normalized_port"
```

Entrada:

```text
00443
```

Salida:

```text
443
```

#### Validación de un rango

Un rango puede representarse como:

```text
20-25
8000-8100
443-443
```

Función:

```bash
is_valid_port_range() {
    local range="$1"
    local start
    local end

    if [[ ! "$range" =~ ^([0-9]+)-([0-9]+)$ ]]; then
        return 1
    fi

    start="${BASH_REMATCH[1]}"
    end="${BASH_REMATCH[2]}"

    is_valid_port "$start" || return 1
    is_valid_port "$end" || return 1

    if (( 10#$start > 10#$end )); then
        return 1
    fi

    return 0
}
```

Uso:

```bash
port_range="8000-8100"

if is_valid_port_range "$port_range"; then
    printf 'Rango válido: %s\n' "$port_range"
else
    printf 'Rango inválido: %s\n' "$port_range" >&2
    exit 1
fi
```

Nmap permite especificar puertos y rangos mediante su opción `-p`, pero el script debe validar previamente la entrada para evitar selecciones inesperadas. [cap03-ref4]

#### Límite de amplitud

Un rango puede ser técnicamente válido y, aun así, demasiado amplio para la autorización recibida.

```bash
validate_range_size() {
    local range="$1"
    local maximum_size="$2"
    local start
    local end
    local size

    [[ "$range" =~ ^([0-9]+)-([0-9]+)$ ]] || return 1

    start=$((10#${BASH_REMATCH[1]}))
    end=$((10#${BASH_REMATCH[2]}))

    (( start >= 1 && end <= 65535 )) || return 1
    (( start <= end )) || return 1

    size=$((end - start + 1))
    (( size <= maximum_size )) || return 1
}
```

Uso:

```bash
readonly MAX_PORTS_PER_RUN=100

if ! validate_range_size "$port_range" "$MAX_PORTS_PER_RUN"; then
    printf 'Rango inválido o superior al límite de %d puertos.\n' \
        "$MAX_PORTS_PER_RUN" >&2
    exit 1
fi
```

#### Listas de puertos

Una lista puede contener valores separados por comas:

```text
22,80,443,8080
```

Validación:

```bash
validate_port_list() {
    local list="$1"
    local item
    local -a ports

    [[ "$list" =~ ^[0-9]+(,[0-9]+)*$ ]] || return 1

    IFS=',' read -r -a ports <<<"$list"

    for item in "${ports[@]}"; do
        is_valid_port "$item" || return 1
    done

    return 0
}
```

Uso:

```bash
ports="22,80,443"

if validate_port_list "$ports"; then
    printf 'Lista válida: %s\n' "$ports"
else
    printf 'Lista inválida: %s\n' "$ports" >&2
    exit 1
fi
```

#### Perfiles permitidos

En lugar de aceptar cualquier rango, puede ofrecerse una selección de perfiles predefinidos:

```bash
select_port_profile() {
    local profile="$1"

    case "$profile" in
        web)
            printf '%s' '80,443,8080,8443'
            ;;
        remote)
            printf '%s' '22,3389'
            ;;
        mail)
            printf '%s' '25,110,143,465,587,993,995'
            ;;
        *)
            return 1
            ;;
    esac
}
```

Uso:

```bash
read -r -p 'Perfil [web/remote/mail]: ' profile

if ports="$(select_port_profile "$profile")"; then
    printf 'Puertos autorizados: %s\n' "$ports"
else
    printf 'Perfil desconocido: %s\n' "$profile" >&2
    exit 1
fi
```

Los perfiles reducen la libertad de entrada y facilitan la revisión del comportamiento.

### 3.4 Prevención de inyección de comandos {#sec-3-4}

Una inyección de comandos ocurre cuando información que debería tratarse como dato es interpretada por una shell como parte de una instrucción.

Caracteres como los siguientes poseen significado especial en Bash:

```text
;  &  |  >  <  $  `  \  (  )  *  ?  [  ]
```

Una variable no ejecuta automáticamente los operadores de shell que contiene. El riesgo aumenta cuando se utiliza `eval`, `bash -c`, `sh -c`, concatenación de comandos o expansiones sin comillas.

#### Uso peligroso de eval

Código vulnerable:

```bash
read -r -p 'Objetivo: ' target
eval "nmap -sV $target"
```

Una entrada manipulada podría agregar instrucciones adicionales.

`eval` combina sus argumentos, construye una nueva línea y solicita a Bash que la interprete nuevamente. Esta segunda interpretación convierte caracteres contenidos en los datos en sintaxis activa.

La alternativa correcta es invocar la herramienta directamente:

```bash
read -r -p 'Objetivo: ' target

if ! is_valid_ipv4_strict "$target"; then
    printf 'IPv4 inválida: %s\n' "$target" >&2
    exit 1
fi

if ! is_allowed_host "$target"; then
    printf 'Objetivo fuera de alcance: %s\n' "$target" >&2
    exit 1
fi

nmap -sV -- "$target"
```

El uso de comillas mantiene el objetivo como un único argumento.

#### Arrays para construir comandos

Código peligroso:

```bash
options="-sV -p $ports"
nmap $options $target
```

Esta construcción depende de la separación de palabras y dificulta el control de cada argumento.

Debe utilizarse un array:

```bash
nmap_arguments=(
    "-sV"
    "-p"
    "$ports"
    "--"
    "$target"
)

nmap "${nmap_arguments[@]}"
```

Cada elemento del array se convierte en un argumento independiente.

Para revisar la instrucción antes de ejecutarla:

```bash
printf 'Comando preparado:'
printf ' %q' nmap "${nmap_arguments[@]}"
printf '\n'
```

`printf '%q'` muestra una representación escapada que puede ayudar a detectar valores inesperados. No debe copiarse esa salida para enviarla posteriormente a `eval`.

#### Fin de opciones

Muchos programas aceptan `--` para señalar el final de sus opciones:

```bash
command -- "$filename"
```

Esto evita que un nombre como:

```text
--help
```

sea interpretado como opción.

Ejemplo al eliminar un archivo temporal:

```bash
rm -f -- "$temporary_file"
```

Ejemplo al calcular un hash:

```bash
sha256sum -- "$evidence_file"
```

No todas las herramientas admiten `--`. Debe comprobarse su documentación antes de depender de este mecanismo.

#### Validación de nombres de proyecto

Un nombre de proyecto no debería utilizarse directamente como ruta.

Validación mediante lista de caracteres permitidos:

```bash
is_valid_project_name() {
    local name="$1"

    [[ "$name" =~ ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,63}$ ]]
}
```

Valores permitidos:

```text
auditoria-web
lab_2026
cliente.example
```

Valores rechazados:

```text
../../etc
proyecto nuevo
$(id)
auditoria;rm
```

Uso:

```bash
read -r -p 'Nombre del proyecto: ' project_name

if ! is_valid_project_name "$project_name"; then
    printf 'Nombre de proyecto inválido: %s\n' \
        "$project_name" >&2
    exit 1
fi
```

#### Construcción segura de rutas

Debe definirse un directorio base controlado:

```bash
readonly BASE_DIR="$HOME/auditorias"
project_dir="$BASE_DIR/$project_name"
```

Creación:

```bash
mkdir -p -- "$project_dir"
chmod 700 "$project_dir"
```

Puede comprobarse que la ruta final permanezca dentro del directorio base:

```bash
canonical_base="$(realpath -m -- "$BASE_DIR")"
canonical_project="$(realpath -m -- "$project_dir")"

case "$canonical_project" in
    "$canonical_base"/*)
        ;;
    *)
        printf 'Ruta fuera del directorio autorizado: %s\n' \
            "$canonical_project" >&2
        exit 1
        ;;
esac
```

La validación del nombre y la comprobación de la ruta canónica deben utilizarse conjuntamente.

#### Nombres de archivos

```bash
is_valid_filename() {
    local filename="$1"

    [[ "$filename" =~ ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,127}$ ]]
}
```

El script puede agregar la extensión en lugar de aceptarla libremente:

```bash
report_file="$project_dir/${report_name}.txt"
```

También debe impedir sobrescrituras accidentales:

```bash
if [[ -e "$report_file" ]]; then
    printf 'El archivo ya existe: %s\n' "$report_file" >&2
    exit 1
fi
```

Para crear un archivo nuevo sin reemplazar uno existente:

```bash
set -o noclobber

if ! : >"$report_file"; then
    printf 'No se pudo crear el archivo: %s\n' \
        "$report_file" >&2
    exit 1
fi
```

#### Riesgos de bash -c y sh -c

Código peligroso:

```bash
bash -c "nmap -sV $target"
```

La cadena completa será interpretada como código.

Cuando una interfaz exige `bash -c`, los datos deben pasarse como argumentos independientes:

```bash
bash -c '
    target="$1"
    printf "Objetivo recibido: %s\n" "$target"
' bash "$target"
```

Aun así, no debe utilizarse una shell intermedia cuando una ejecución directa sea suficiente.

#### Archivos de configuración

No debe cargarse un archivo no confiable mediante `source`:

```bash
source "$config_file"
```

`source` ejecuta su contenido en la shell actual. Un supuesto archivo de configuración podría contener comandos.

Un formato simple puede procesarse como datos:

```text
TARGET=192.168.56.101
PORT=443
PROJECT=lab_web
```

Lector restringido:

```bash
while IFS='=' read -r key value; do
    [[ -z "$key" ]] && continue
    [[ "$key" == \#* ]] && continue

    case "$key" in
        TARGET)
            target="$value"
            ;;
        PORT)
            port="$value"
            ;;
        PROJECT)
            project_name="$value"
            ;;
        *)
            printf 'Clave desconocida: %s\n' "$key" >&2
            exit 1
            ;;
    esac
done <"$config_file"
```

Después, cada valor debe validarse con su función correspondiente.

#### Script integrado de entrada segura

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_NAME="${0##*/}"
readonly BASE_DIR="$HOME/auditorias"
readonly MAX_PORTS_PER_RANGE=100

readonly -a ALLOWED_HOSTS=(
    "192.168.56.101"
    "192.168.56.102"
    "192.168.56.103"
)

is_valid_ipv4() {
    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"
    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        if [[ "$octet" != "0" && "$octet" == 0* ]]; then
            return 1
        fi

        (( 10#$octet <= 255 )) || return 1
    done
}

is_allowed_host() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_HOSTS[@]}"; do
        [[ "$candidate" == "$allowed" ]] && return 0
    done

    return 1
}

is_valid_port() {
    local port="$1"

    [[ "$port" =~ ^[0-9]+$ ]] || return 1
    (( 10#$port >= 1 && 10#$port <= 65535 ))
}

is_valid_port_range() {
    local range="$1"
    local start
    local end
    local size

    [[ "$range" =~ ^([0-9]+)-([0-9]+)$ ]] || return 1

    start="${BASH_REMATCH[1]}"
    end="${BASH_REMATCH[2]}"

    is_valid_port "$start" || return 1
    is_valid_port "$end" || return 1

    start=$((10#$start))
    end=$((10#$end))

    (( start <= end )) || return 1

    size=$((end - start + 1))
    (( size <= MAX_PORTS_PER_RANGE ))
}

is_valid_project_name() {
    local name="$1"

    [[ "$name" =~ ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,63}$ ]]
}

prompt_value() {
    local message="$1"
    local default_value="${2:-}"
    local value=""

    if [[ -n "$default_value" ]]; then
        message+=" [$default_value]"
    fi

    if ! read -r -t 30 -p "$message: " value; then
        printf '\n%s\n' 'Entrada cancelada o agotada.' >&2
        return 1
    fi

    value="${value:-$default_value}"

    if [[ -z "$value" ]]; then
        printf '\n%s\n' 'Se requiere un valor.' >&2
        return 1
    fi

    printf '%s' "$value"
}

main() {
    local target
    local port_range
    local project_name
    local project_dir
    local canonical_base
    local canonical_project
    local -a prepared_command

    target="$(prompt_value 'IPv4 autorizada')" || return 1

    if ! is_valid_ipv4 "$target"; then
        printf '\nIPv4 inválida: %s\n' "$target" >&2
        return 2
    fi

    if ! is_allowed_host "$target"; then
        printf '\nObjetivo fuera del alcance: %s\n' \
            "$target" >&2
        return 3
    fi

    port_range="$(
        prompt_value 'Rango de puertos' '1-100'
    )" || return 1

    if ! is_valid_port_range "$port_range"; then
        printf '\nRango inválido o demasiado amplio: %s\n' \
            "$port_range" >&2
        return 4
    fi

    project_name="$(
        prompt_value 'Nombre del proyecto' 'laboratorio'
    )" || return 1

    if ! is_valid_project_name "$project_name"; then
        printf '\nNombre de proyecto inválido: %s\n' \
            "$project_name" >&2
        return 5
    fi

    mkdir -p -- "$BASE_DIR"
    chmod 700 "$BASE_DIR"

    project_dir="$BASE_DIR/$project_name"
    canonical_base="$(realpath -m -- "$BASE_DIR")"
    canonical_project="$(realpath -m -- "$project_dir")"

    case "$canonical_project" in
        "$canonical_base"/*)
            ;;
        *)
            printf '\nRuta rechazada: %s\n' \
                "$canonical_project" >&2
            return 6
            ;;
    esac

    mkdir -p -- "$canonical_project"
    chmod 700 "$canonical_project"

    prepared_command=(
        nmap
        -sV
        -p "$port_range"
        -oA "$canonical_project/resultado"
        --
        "$target"
    )

    printf '\n%s\n' 'Configuración validada:'
    printf 'Proyecto: %s\n' "$project_name"
    printf 'Directorio: %s\n' "$canonical_project"
    printf 'Objetivo: %s\n' "$target"
    printf 'Puertos: %s\n' "$port_range"

    printf 'Comando preparado:'
    printf ' %q' "${prepared_command[@]}"
    printf '\n'

    read -r -p \
        'Escriba AUTORIZADO para ejecutar: ' confirmation

    if [[ "$confirmation" != "AUTORIZADO" ]]; then
        printf '%s\n' 'Ejecución cancelada.'
        return 0
    fi

    "${prepared_command[@]}"
}

main "$@"
```

El script aplica varias capas:

1. Solicita cada dato con un tiempo máximo.
2. Rechaza entradas vacías.
3. Valida la estructura de la dirección IPv4.
4. Comprueba que el host esté autorizado.
5. Valida el rango y limita su amplitud.
6. Restringe el nombre del proyecto.
7. Comprueba la ruta canónica.
8. Construye el comando mediante un array.
9. Muestra la ejecución preparada.
10. Exige una confirmación final.

Ninguna validación aislada resuelve todos los riesgos. La seguridad surge de combinar formatos estrictos, límites numéricos, listas permitidas, rutas controladas, argumentos separados y rechazo de cualquier condición inesperada.

### Referencias y fuentes

1. GNU Project. *Bash Reference Manual: Bash Builtin Commands*. Documentación del comando interno `read` y de sus opciones para prompts, entrada silenciosa, límites de tiempo y lectura sin interpretar barras invertidas. ([GNU][cap03-ref1])

2. The Open Group. *POSIX.1-2024: Shell Command Language* y *read Utility*. Especificación del procesamiento de palabras, expansiones, ejecución de comandos y lectura de datos desde la entrada estándar. ([The Open Group][cap03-ref2])

3. Python Software Foundation. *ipaddress — IPv4/IPv6 Manipulation Library*. Documentación oficial del módulo utilizado para validar, normalizar y comprobar la pertenencia de direcciones a redes IP. ([Python documentation][cap03-ref3])

4. Nmap Project. *Port Specification and Scan Order*. Documentación de la sintaxis utilizada por Nmap para seleccionar puertos individuales, listas y rangos. ([Nmap][cap03-ref4])

5. GNU Project. *Bash Reference Manual: Shell Expansions*. Referencia sobre expansión de parámetros, separación de palabras, sustitución de comandos y eliminación de comillas durante la interpretación de instrucciones. ([GNU][cap03-ref5])

[cap03-ref1]: https://www.gnu.org/software/bash/manual/ "GNU Bash manual - GNU Project - Free Software Foundation"
[cap03-ref2]: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html "Shell Command Language"
[cap03-ref3]: https://docs.python.org/3/library/ipaddress.html "ipaddress — IPv4/IPv6 manipulation library — Python 3.14.6 documentation"
[cap03-ref4]: https://nmap.org/book/man-port-specification.html "Port Specification and Scan Order | Nmap Network Scanning"
[cap03-ref5]: https://www.gnu.org/software/bash/manual/bash.html "Bash Reference Manual"

---

## Capítulo 4. Condicionales y toma de decisiones {#capitulo-4}

Las estructuras condicionales permiten que un script seleccione acciones según el estado del sistema, los datos proporcionados por el operador y los resultados de las herramientas ejecutadas. Sin estas estructuras, un programa Bash se limita a ejecutar instrucciones en un orden fijo, incluso cuando falta un archivo, un objetivo está fuera del alcance o una operación anterior ha fallado.

En ethical hacking, una decisión automática debe basarse en condiciones verificables. Un script puede comprobar si una herramienta está instalada, si el usuario posee los permisos necesarios, si un archivo de evidencia existe, si un puerto tiene un formato válido o si una dirección IP pertenece al laboratorio autorizado.

La automatización no debe interpretar una condición desconocida como una autorización implícita. Cuando un resultado sea ambiguo, el comportamiento más seguro consiste en detener la ejecución, registrar el problema y solicitar una revisión manual.

### 4.1 Estructuras if, elif y else {#sec-4-1}

La estructura `if` ejecuta una lista de instrucciones cuando otro comando o expresión devuelve un código de salida igual a cero.

Su sintaxis básica es:

```bash
if condicion; then
    instrucciones
fi
```

Ejemplo:

```bash
if command -v nmap >/dev/null 2>&1; then
    printf '%s\n' 'Nmap está disponible.'
fi
```

`command -v` devuelve un estado exitoso cuando encuentra el comando. Bash utiliza ese código de salida para decidir si debe ejecutar el bloque situado entre `then` y `fi`.

No es necesario comparar manualmente `$?`:

```bash
command -v nmap >/dev/null 2>&1

if [[ $? -eq 0 ]]; then
    printf '%s\n' 'Nmap está disponible.'
fi
```

La forma directa es más clara:

```bash
if command -v nmap >/dev/null 2>&1; then
    printf '%s\n' 'Nmap está disponible.'
fi
```

Bash evalúa los comandos incluidos después de `if`. Si el estado es cero, ejecuta el bloque principal; en caso contrario, continúa con `elif`, `else` o con la instrucción posterior a `fi`. ([GNU][cap04-ref1])

#### Uso de else

`else` define qué hacer cuando la condición no se cumple:

```bash
if command -v nmap >/dev/null 2>&1; then
    printf '%s\n' 'Dependencia encontrada.'
else
    printf '%s\n' 'Error: Nmap no está instalado.' >&2
    exit 1
fi
```

El bloque alternativo debe explicar el motivo del rechazo y devolver un código de salida apropiado.

#### Uso de elif

`elif` permite evaluar condiciones adicionales:

```bash
port=443

if (( port == 22 )); then
    printf '%s\n' 'Servicio asociado habitualmente con SSH.'
elif (( port == 80 )); then
    printf '%s\n' 'Servicio asociado habitualmente con HTTP.'
elif (( port == 443 )); then
    printf '%s\n' 'Servicio asociado habitualmente con HTTPS.'
else
    printf 'Puerto sin clasificación local: %d\n' "$port"
fi
```

Una asociación habitual entre un puerto y un servicio no confirma qué aplicación se encuentra realmente activa. La identificación debe basarse posteriormente en evidencias obtenidas durante la enumeración autorizada.

#### Comprobación de archivos

Un script puede elegir entre crear un archivo o conservar uno existente:

```bash
readonly evidence_file="evidencias/inventario.txt"

if [[ -e "$evidence_file" ]]; then
    printf 'El archivo ya existe: %s\n' "$evidence_file" >&2
    exit 1
else
    mkdir -p -- "$(dirname -- "$evidence_file")"
    : >"$evidence_file"
fi
```

La prueba `-e` comprueba si existe una entrada en esa ruta.

Para exigir un archivo regular:

```bash
if [[ -f "$evidence_file" ]]; then
    printf '%s\n' 'La evidencia es un archivo regular.'
else
    printf '%s\n' 'La ruta no contiene un archivo regular.' >&2
fi
```

Para comprobar un directorio:

```bash
if [[ -d "$HOME/auditorias" ]]; then
    printf '%s\n' 'El directorio de auditorías existe.'
else
    mkdir -p -- "$HOME/auditorias"
fi
```

#### Comprobación de permisos

```bash
script_file="./reconocimiento.sh"

if [[ ! -r "$script_file" ]]; then
    printf 'El archivo no puede leerse: %s\n' "$script_file" >&2
    exit 1
elif [[ ! -x "$script_file" ]]; then
    printf 'El archivo no es ejecutable: %s\n' "$script_file" >&2
    exit 1
else
    printf 'Archivo preparado: %s\n' "$script_file"
fi
```

Las pruebas `-r`, `-w` y `-x` consultan si el proceso actual posee acceso de lectura, escritura o ejecución sobre la ruta.

Estas pruebas no sustituyen la comprobación real de una operación. Un archivo puede parecer escribible y, aun así, una escritura posterior puede fallar por cambios de permisos, falta de espacio o condiciones externas.

La operación crítica debe evaluarse directamente:

```bash
if printf '%s\n' "Inicio: $(date -Is)" >>"$evidence_file"; then
    printf '%s\n' 'Registro actualizado.'
else
    printf '%s\n' 'No se pudo escribir la evidencia.' >&2
    exit 1
fi
```

#### Comprobación del usuario efectivo

Un script puede rechazar privilegios innecesarios:

```bash
if (( EUID == 0 )); then
    printf '%s\n' \
        'Error: este módulo no debe ejecutarse como root.' >&2
    exit 1
fi
```

Cuando una operación requiere privilegios administrativos:

```bash
if (( EUID != 0 )); then
    printf 'Ejecute este módulo mediante sudo: %s\n' \
        "${0##*/}" >&2
    exit 1
fi
```

No debe exigirse root por comodidad. Cada módulo debe utilizar el nivel mínimo de privilegios necesario.

#### Evaluación de conectividad local

Antes de contactar un objetivo autorizado puede comprobarse si existe una ruta local:

```bash
target="192.168.56.101"

if ip route get "$target" >/dev/null 2>&1; then
    printf 'Existe una ruta local hacia: %s\n' "$target"
else
    printf 'No se encontró una ruta hacia: %s\n' \
        "$target" >&2
    exit 1
fi
```

La existencia de una ruta no confirma que el host esté activo ni que esté autorizado. Solo indica que el sistema posee una decisión de enrutamiento para esa dirección.

#### Condiciones negativas

El operador `!` invierte el estado de una condición:

```bash
if ! command -v python3 >/dev/null 2>&1; then
    printf '%s\n' 'Error: Python 3 no está disponible.' >&2
    exit 1
fi
```

También puede utilizarse con funciones:

```bash
if ! is_allowed_target "$target"; then
    printf 'Objetivo fuera del alcance: %s\n' "$target" >&2
    exit 3
fi
```

#### Condiciones compuestas

`&&` ejecuta el segundo comando únicamente cuando el primero tiene éxito:

```bash
[[ -d "$project_dir" ]] &&
    printf 'Directorio encontrado: %s\n' "$project_dir"
```

`||` ejecuta el segundo comando cuando el primero falla:

```bash
command -v nmap >/dev/null 2>&1 ||
    printf '%s\n' 'Nmap no está disponible.' >&2
```

Para decisiones importantes es preferible utilizar `if`, porque muestra con mayor claridad el flujo y permite agregar registros y códigos de salida específicos.

### 4.2 Operadores de comparación {#sec-4-2}

Bash ofrece operadores para comparar números, cadenas, archivos y expresiones lógicas. El operador correcto depende del tipo conceptual del dato.

Un puerto debe compararse numéricamente. Un nombre de servicio debe compararse como cadena. Una ruta debe evaluarse mediante operadores de archivo.

#### Comparaciones numéricas con corchetes

Dentro de `test` o `[ ]` se utilizan:

```text
-eq    Igual
-ne    Distinto
-lt    Menor que
-le    Menor o igual
-gt    Mayor que
-ge    Mayor o igual
```

Ejemplo:

```bash
port=443

if [ "$port" -eq 443 ]; then
    printf '%s\n' 'Se seleccionó el puerto 443.'
fi
```

Validación de un límite:

```bash
result_count=125
maximum_results=100

if [ "$result_count" -gt "$maximum_results" ]; then
    printf 'Se superó el límite: %d resultados.\n' \
        "$result_count" >&2
fi
```

#### Comparaciones aritméticas

Bash permite utilizar `(( ... ))` para expresiones numéricas:

```bash
if (( port >= 1 && port <= 65535 )); then
    printf 'Puerto válido: %d\n' "$port"
else
    printf 'Puerto inválido: %s\n' "$port" >&2
fi
```

Esta sintaxis es más legible para operaciones matemáticas:

```bash
open_ports=7
warning_limit=5

if (( open_ports > warning_limit )); then
    printf 'Revisión prioritaria: %d puertos detectados.\n' \
        "$open_ports"
fi
```

Antes de introducir una entrada externa en una expresión aritmética debe comprobarse que contenga solamente dígitos:

```bash
if [[ ! "$port" =~ ^[0-9]+$ ]]; then
    printf 'Valor no numérico: %s\n' "$port" >&2
    exit 1
fi
```

#### Comparaciones de cadenas

Dentro de `[[ ... ]]` pueden utilizarse:

```text
==    Igual
!=    Distinto
<     Menor según orden lexicográfico
>     Mayor según orden lexicográfico
-z    Cadena vacía
-n    Cadena no vacía
```

Ejemplo:

```bash
service="https"

if [[ "$service" == "https" ]]; then
    printf '%s\n' 'Perfil web cifrado seleccionado.'
fi
```

Comparación negativa:

```bash
if [[ "$service" != "ssh" ]]; then
    printf '%s\n' 'El perfil seleccionado no es SSH.'
fi
```

Cadena vacía:

```bash
if [[ -z "$target" ]]; then
    printf '%s\n' 'Debe indicar un objetivo.' >&2
    exit 1
fi
```

Cadena no vacía:

```bash
if [[ -n "$project_name" ]]; then
    printf 'Proyecto: %s\n' "$project_name"
fi
```

#### Coincidencia con patrones

Dentro de `[[ ... ]]`, el lado derecho de `==` puede funcionar como patrón cuando no está completamente entre comillas:

```bash
filename="nmap_resultado.xml"

if [[ "$filename" == *.xml ]]; then
    printf '%s\n' 'Se detectó un archivo XML.'
fi
```

Para comprobar un prefijo:

```bash
if [[ "$project_name" == lab_* ]]; then
    printf '%s\n' 'Proyecto identificado como laboratorio.'
fi
```

Para realizar una comparación literal:

```bash
expected_pattern="*.xml"

if [[ "$filename" == "$expected_pattern" ]]; then
    printf '%s\n' 'La cadena contiene literalmente *.xml.'
fi
```

Las comillas cambian la interpretación del patrón, por lo que deben utilizarse de manera deliberada.

#### Expresiones regulares

El operador `=~` permite comprobar expresiones regulares extendidas:

```bash
if [[ "$target" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]]; then
    printf '%s\n' 'La entrada posee estructura de IPv4.'
else
    printf '%s\n' 'La estructura no corresponde a una IPv4.'
fi
```

Esta expresión solo comprueba la estructura. Una dirección como `999.999.999.999` también coincide, por lo que posteriormente deben comprobarse los octetos.

Captura de grupos:

```bash
port_range="8000-8100"

if [[ "$port_range" =~ ^([0-9]+)-([0-9]+)$ ]]; then
    start_port="${BASH_REMATCH[1]}"
    end_port="${BASH_REMATCH[2]}"

    printf 'Inicio: %s\n' "$start_port"
    printf 'Fin: %s\n' "$end_port"
else
    printf 'Rango inválido: %s\n' "$port_range" >&2
fi
```

`[[ ... ]]` es una construcción propia de Bash y admite coincidencia mediante patrones y expresiones regulares. También evita algunas expansiones problemáticas que afectan a `[ ... ]`. ([GNU][cap04-ref2])

#### Operadores de archivos

Los operadores más utilizados son:

```text
-e archivo    La ruta existe
-f archivo    Es un archivo regular
-d archivo    Es un directorio
-r archivo    Puede leerse
-w archivo    Puede escribirse
-x archivo    Puede ejecutarse
-s archivo    Existe y su tamaño es mayor que cero
-L archivo    Es un enlace simbólico
-p archivo    Es una tubería con nombre
-S archivo    Es un socket
archivo1 -nt archivo2    archivo1 es más reciente
archivo1 -ot archivo2    archivo1 es más antiguo
archivo1 -ef archivo2    Ambos nombres apuntan al mismo archivo
```

Ejemplo de evidencia vacía:

```bash
if [[ -s "$evidence_file" ]]; then
    printf '%s\n' 'El archivo contiene información.'
else
    printf '%s\n' 'La evidencia está vacía o no existe.' >&2
fi
```

Comparación de fechas:

```bash
if [[ "$report_file" -nt "$raw_results" ]]; then
    printf '%s\n' 'El informe es posterior a los resultados.'
else
    printf '%s\n' 'El informe necesita regenerarse.'
fi
```

Los operadores de `test` y de las expresiones condicionales de Bash permiten consultar tipos de archivo, permisos, tamaños y relaciones temporales. ([GNU][cap04-ref3])

#### Operadores lógicos

Dentro de `[[ ... ]]`:

```bash
if [[ -f "$config_file" && -r "$config_file" ]]; then
    printf '%s\n' 'La configuración existe y puede leerse.'
fi
```

Alternativa:

```bash
if [[ "$profile" == "web" || "$profile" == "remote" ]]; then
    printf 'Perfil admitido: %s\n' "$profile"
fi
```

Negación:

```bash
if [[ ! -d "$output_dir" ]]; then
    mkdir -p -- "$output_dir"
fi
```

Con condiciones independientes también puede utilizarse la sintaxis de la shell:

```bash
if [[ -f "$config_file" ]] && [[ -r "$config_file" ]]; then
    printf '%s\n' 'Configuración disponible.'
fi
```

El uso de `&&` y `||` de la shell suele ser preferible a los operadores históricos `-a` y `-o` dentro de `test`, ya que reduce ambigüedades y conserva la evaluación de cortocircuito. ([GNU][cap04-ref4])

### 4.3 Selección con case {#sec-4-3}

`case` compara una palabra con una serie de patrones. Es apropiado para menús, tipos de archivo, perfiles operativos y opciones proporcionadas por el usuario.

Sintaxis:

```bash
case "$value" in
    pattern_one)
        instructions
        ;;
    pattern_two)
        instructions
        ;;
    *)
        default_instructions
        ;;
esac
```

Cada alternativa termina normalmente con `;;`.

#### Selección de un perfil

```bash
profile="web"

case "$profile" in
    web)
        ports="80,443,8080,8443"
        ;;
    remote)
        ports="22,3389"
        ;;
    database)
        ports="1433,3306,5432"
        ;;
    *)
        printf 'Perfil desconocido: %s\n' "$profile" >&2
        exit 1
        ;;
esac

printf 'Puertos seleccionados: %s\n' "$ports"
```

El patrón `*` actúa como alternativa predeterminada.

#### Varios patrones en una rama

```bash
case "$answer" in
    s|S|si|SI)
        printf '%s\n' 'Operación confirmada.'
        ;;
    n|N|no|NO|"")
        printf '%s\n' 'Operación cancelada.'
        ;;
    *)
        printf 'Respuesta no reconocida: %s\n' "$answer" >&2
        ;;
esac
```

El carácter `|` permite agrupar varias coincidencias.

#### Clasificación de archivos

```bash
case "$filename" in
    *.xml)
        printf '%s\n' 'Resultado XML.'
        ;;
    *.json)
        printf '%s\n' 'Resultado JSON.'
        ;;
    *.txt|*.log)
        printf '%s\n' 'Archivo de texto o registro.'
        ;;
    *)
        printf '%s\n' 'Formato no reconocido.'
        ;;
esac
```

Los patrones de `case` utilizan reglas de coincidencia similares a los comodines de la shell.

#### Menú de auditoría

```bash
show_menu() {
    printf '%s\n' \
        '1) Inventario local' \
        '2) Validar objetivo' \
        '3) Preparar evidencias' \
        '4) Mostrar herramientas' \
        '5) Salir'
}
```

Selección:

```bash
show_menu
read -r -p 'Seleccione una opción: ' option

case "$option" in
    1)
        printf '%s\n' 'Ejecutando inventario local.'
        ;;
    2)
        printf '%s\n' 'Iniciando validación de objetivo.'
        ;;
    3)
        printf '%s\n' 'Preparando directorio de evidencias.'
        ;;
    4)
        printf '%s\n' 'Comprobando dependencias.'
        ;;
    5)
        printf '%s\n' 'Finalizando.'
        exit 0
        ;;
    *)
        printf 'Opción inválida: %s\n' "$option" >&2
        exit 2
        ;;
esac
```

#### Menú modular completo

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly BASE_DIR="$HOME/auditorias"

inventory_local() {
    printf '%s\n' '=== Inventario local ==='
    printf 'Fecha: %s\n' "$(date -Is)"
    printf 'Usuario: %s\n' "$(id -un)"
    printf 'Host: %s\n' "$(hostname)"
    printf 'Kernel: %s\n' "$(uname -sr)"

    printf '\n%s\n' 'Interfaces:'
    ip -brief address
}

validate_target() {
    local target=""

    read -r -p 'IPv4 autorizada: ' target

    if [[ ! "$target" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]]; then
        printf 'Formato inválido: %s\n' "$target" >&2
        return 1
    fi

    case "$target" in
        192.168.56.101|192.168.56.102)
            printf 'Objetivo autorizado: %s\n' "$target"
            ;;
        *)
            printf 'Objetivo fuera del alcance: %s\n' \
                "$target" >&2
            return 1
            ;;
    esac
}

prepare_evidence_directory() {
    local project_name=""
    local project_dir=""
    local canonical_base=""
    local canonical_project=""

    read -r -p 'Nombre del proyecto: ' project_name

    if [[ ! "$project_name" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$ ]] ||
       [[ "$project_name" == "." || "$project_name" == ".." ]]; then
        printf 'Nombre inválido: %s\n' "$project_name" >&2
        return 1
    fi

    canonical_base="$(realpath -m -- "$BASE_DIR")" || return 1
    project_dir="$canonical_base/$project_name"
    canonical_project="$(realpath -m -- "$project_dir")" || return 1

    case "$canonical_project" in
        "$canonical_base"/*) ;;
        *)
            printf 'Ruta rechazada: %s\n' "$canonical_project" >&2
            return 1
            ;;
    esac

    if mkdir -p -- "$canonical_project"; then
        chmod 700 "$canonical_project"
        printf 'Directorio preparado: %s\n' "$canonical_project"
    else
        printf 'No se pudo crear: %s\n' "$canonical_project" >&2
        return 1
    fi
}

show_dependencies() {
    local tool

    for tool in bash ip nmap python3 sha256sum; do
        if command -v "$tool" >/dev/null 2>&1; then
            printf '[OK] %s: %s\n' \
                "$tool" \
                "$(command -v "$tool")"
        else
            printf '[FALTA] %s\n' "$tool"
        fi
    done
}

main() {
    local option=""

    printf '%s\n' \
        '1) Inventario local' \
        '2) Validar objetivo' \
        '3) Preparar evidencias' \
        '4) Mostrar dependencias' \
        '5) Salir'

    read -r -p 'Opción: ' option

    case "$option" in
        1|inventario)
            inventory_local
            ;;
        2|validar)
            validate_target
            ;;
        3|evidencias)
            prepare_evidence_directory
            ;;
        4|dependencias)
            show_dependencies
            ;;
        5|salir)
            printf '%s\n' 'Finalizando.'
            ;;
        *)
            printf 'Opción desconocida: %s\n' "$option" >&2
            return 2
            ;;
    esac
}

main "$@"
```

El menú separa cada operación en una función. Esta estructura facilita revisar qué acciones puede iniciar el operador y agregar controles específicos a cada módulo.

La construcción `case` selecciona la primera rama cuyo patrón coincide con la palabra evaluada y permite definir una alternativa general mediante `*`. ([GNU][cap04-ref1])

### 4.4 Pruebas con test y corchetes {#sec-4-4}

Bash admite tres formas habituales para evaluar condiciones:

```bash
test expression
```

```bash
[ expression ]
```

```bash
[[ expression ]]
```

Las dos primeras están estrechamente relacionadas. `[` es un comando y necesita un argumento final `]`.

Esta instrucción es válida:

```bash
if [ -f "$config_file" ]; then
    printf '%s\n' 'Configuración encontrada.'
fi
```

Esta instrucción es incorrecta:

```bash
if [-f "$config_file"]; then
    printf '%s\n' 'Configuración encontrada.'
fi
```

Los espacios son obligatorios porque `[` y `]` participan como palabras separadas en el comando.

#### test

```bash
if test -d "$output_dir"; then
    printf '%s\n' 'El directorio existe.'
fi
```

`test` es apropiado para scripts que deben mantener compatibilidad con shells POSIX.

Ejemplo:

```bash
if test -n "$target"; then
    printf 'Objetivo recibido: %s\n' "$target"
fi
```

La utilidad `test` admite comprobaciones de archivos, cadenas y números. Muchas shells, incluido Bash, poseen una implementación interna, por lo que su comportamiento puede no provenir del ejecutable externo de GNU Coreutils. ([GNU][cap04-ref3])

#### Corchetes simples

```bash
if [ "$port" -ge 1 ] && [ "$port" -le 65535 ]; then
    printf 'Puerto válido: %s\n' "$port"
fi
```

Las variables deben mantenerse entre comillas:

```bash
[ -n "$target" ]
```

Una expansión sin comillas puede cambiar la cantidad de argumentos recibidos por `[`:

```bash
[ -n $target ]
```

Si `target` está vacío o contiene espacios, la expresión puede comportarse de manera inesperada.

Comparación segura:

```bash
if [ "$profile" = "web" ]; then
    printf '%s\n' 'Perfil web.'
fi
```

Dentro de `[ ... ]`, `=` es el operador tradicional para igualdad de cadenas.

#### Corchetes dobles

`[[ ... ]]` es una palabra reservada de Bash, no una utilidad externa:

```bash
if [[ -f "$config_file" && -r "$config_file" ]]; then
    printf '%s\n' 'Configuración disponible.'
fi
```

Dentro de `[[ ... ]]` no se aplican la separación de palabras ni la expansión de nombres de archivo de la misma forma que en `[ ... ]`. Esto reduce varios errores asociados con variables vacías, espacios y comodines.

Ejemplo:

```bash
filename="informe final.txt"

if [[ -n "$filename" ]]; then
    printf 'Archivo: %s\n' "$filename"
fi
```

Para scripts escritos específicamente para Bash, `[[ ... ]]` suele ser la opción más segura y expresiva.

#### Diferencias fundamentales

| Característica | `test` | `[ ]` | `[[ ]]` |
| --- | ---: | ---: | ---: |
| Compatible con POSIX | Sí | Sí | No |
| Construcción propia de Bash | No | No | Sí |
| Requiere comillas cuidadosas | Sí | Sí | Menos casos |
| Admite `&&` y el operador OR internamente | No recomendado | No recomendado | Sí |
| Admite patrones con `==` | No | Limitado | Sí |
| Admite expresiones regulares con `=~` | No | No | Sí |
| Evita separación de palabras | No | No | Sí |

#### Error por variable vacía

Código frágil:

```bash
if [ $profile = web ]; then
    printf '%s\n' 'Perfil web.'
fi
```

Si `profile` está vacía, Bash puede construir:

```bash
[ = web ]
```

Forma correcta:

```bash
if [ "$profile" = "web" ]; then
    printf '%s\n' 'Perfil web.'
fi
```

Con Bash:

```bash
if [[ "$profile" == "web" ]]; then
    printf '%s\n' 'Perfil web.'
fi
```

#### Error por comodines

```bash
filename="*.txt"
```

Esta prueba puede expandir nombres existentes cuando se utiliza de manera insegura:

```bash
[ $filename = "*.txt" ]
```

Comparación literal:

```bash
[[ "$filename" == "*.txt" ]]
```

Coincidencia de patrón:

```bash
[[ "$filename" == *.txt ]]
```

La posición de las comillas determina si `*.txt` se trata como texto literal o como patrón.

#### Comprobaciones encadenadas

Debe evitarse:

```bash
[ -f "$file" -a -r "$file" ]
```

Es preferible:

```bash
[ -f "$file" ] && [ -r "$file" ]
```

En Bash:

```bash
[[ -f "$file" && -r "$file" ]]
```

Esta estructura reduce ambigüedades y muestra claramente que ambas condiciones deben cumplirse.

#### Función de clasificación

```bash
classify_path() {
    local path="$1"

    if [[ -L "$path" ]]; then
        printf 'Enlace simbólico: %s\n' "$path"
    elif [[ -d "$path" ]]; then
        printf 'Directorio: %s\n' "$path"
    elif [[ -f "$path" ]]; then
        if [[ -s "$path" ]]; then
            printf 'Archivo con contenido: %s\n' "$path"
        else
            printf 'Archivo vacío: %s\n' "$path"
        fi
    elif [[ -e "$path" ]]; then
        printf 'Tipo especial de archivo: %s\n' "$path"
    else
        printf 'La ruta no existe: %s\n' "$path"
        return 1
    fi
}
```

Uso:

```bash
classify_path "/var/log"
classify_path "./resultado.xml"
```

#### Script integrado de decisiones seguras

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_NAME="${0##*/}"
readonly BASE_DIR="$HOME/auditorias"
readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
)

usage() {
    printf 'Uso: %s OBJETIVO PERFIL PROYECTO\n' "$SCRIPT_NAME"
    printf 'Perfiles: local, web, remote\n'
}

is_valid_ipv4() {
    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"
    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        [[ "$octet" != "0" && "$octet" == 0* ]] &&
            return 1

        (( 10#$octet <= 255 )) || return 1
    done
}

is_allowed_target() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_TARGETS[@]}"; do
        if [[ "$candidate" == "$allowed" ]]; then
            return 0
        fi
    done

    return 1
}

is_valid_project_name() {
    local name="$1"
    [[ "$name" =~ ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,63}$ ]]
}

check_dependencies() {
    local tool
    local failure=0

    for tool in bash date hostname id ip; do
        if command -v "$tool" >/dev/null 2>&1; then
            printf '[OK] %s\n' "$tool"
        else
            printf '[FALTA] %s\n' "$tool" >&2
            failure=1
        fi
    done

    return "$failure"
}

select_profile() {
    local profile="$1"

    case "$profile" in
        local)
            printf '%s' "inventario"
            ;;
        web)
            printf '%s' "80,443,8080,8443"
            ;;
        remote)
            printf '%s' "22,3389"
            ;;
        *)
            return 1
            ;;
    esac
}

main() {
    if (( $# != 3 )); then
        usage >&2
        return 2
    fi

    local target="$1"
    local profile="$2"
    local project_name="$3"
    local project_dir
    local profile_value

    if (( EUID == 0 )); then
        printf '%s\n' \
            'Este script no debe ejecutarse como root.' >&2
        return 3
    fi

    if ! check_dependencies; then
        printf '%s\n' 'Faltan dependencias obligatorias.' >&2
        return 4
    fi

    if ! is_valid_ipv4 "$target"; then
        printf 'IPv4 inválida: %s\n' "$target" >&2
        return 5
    elif ! is_allowed_target "$target"; then
        printf 'Objetivo fuera del alcance: %s\n' "$target" >&2
        return 6
    fi

    if ! profile_value="$(select_profile "$profile")"; then
        printf 'Perfil desconocido: %s\n' "$profile" >&2
        return 7
    fi

    if ! is_valid_project_name "$project_name"; then
        printf 'Nombre de proyecto inválido: %s\n' \
            "$project_name" >&2
        return 8
    fi

    project_dir="$BASE_DIR/$project_name"

    if [[ -e "$project_dir" && ! -d "$project_dir" ]]; then
        printf 'La ruta existe y no es un directorio: %s\n' \
            "$project_dir" >&2
        return 9
    fi

    if [[ ! -d "$project_dir" ]]; then
        if ! mkdir -p -- "$project_dir"; then
            printf 'No se pudo crear: %s\n' \
                "$project_dir" >&2
            return 10
        fi
    fi

    chmod 700 "$project_dir"

    if ! ip route get "$target" >/dev/null 2>&1; then
        printf 'No existe una ruta hacia: %s\n' \
            "$target" >&2
        return 11
    fi

    {
        printf 'Fecha: %s\n' "$(date -Is)"
        printf 'Usuario: %s\n' "$(id -un)"
        printf 'Host: %s\n' "$(hostname)"
        printf 'Objetivo: %s\n' "$target"
        printf 'Perfil: %s\n' "$profile"
        printf 'Valor del perfil: %s\n' "$profile_value"
    } >"$project_dir/configuracion.txt"

    case "$profile" in
        local)
            {
                printf '\nInterfaces:\n'
                ip -brief address
                printf '\nRutas:\n'
                ip route
            } >"$project_dir/inventario_local.txt"
            ;;
        web|remote)
            printf 'Puertos preparados: %s\n' \
                "$profile_value" \
                >"$project_dir/puertos_autorizados.txt"
            ;;
    esac

    if [[ -s "$project_dir/configuracion.txt" ]]; then
        printf 'Proyecto preparado: %s\n' "$project_dir"
    else
        printf '%s\n' 'La configuración quedó vacía.' >&2
        return 12
    fi
}

main "$@"
```

Preparación:

```bash
chmod 700 decisiones_auditoria.sh
bash -n decisiones_auditoria.sh
```

Ejecución:

```bash
./decisiones_auditoria.sh \
    192.168.56.101 \
    web \
    laboratorio_web
```

El programa no interpreta una condición negativa como permiso para continuar. Cada error devuelve un código diferente y detiene el flujo antes de preparar una acción fuera del alcance.

Las estructuras `if`, `elif`, `else` y `case` convierten los resultados de los comandos en decisiones. Los operadores numéricos, de cadenas y archivos permiten expresar condiciones concretas, mientras que `[[ ... ]]` proporciona una sintaxis especialmente adecuada para programas escritos específicamente para Bash.

### Referencias y fuentes

1. GNU Project. *Bash Reference Manual: Conditional Constructs*. Documentación oficial de las estructuras `if`, `elif`, `else`, `case`, `select` y de la evaluación de condiciones mediante códigos de salida. ([GNU][cap04-ref1])

2. GNU Project. *Bash Reference Manual: Bash Conditional Expressions*. Referencia oficial sobre operadores de archivos, cadenas, números, patrones y expresiones regulares utilizados por `[[ ]]`, `test` y `[ ]`. ([GNU][cap04-ref2])

3. GNU Project. *Bash Reference Manual: Major Differences From the Bourne Shell*. Descripción de `[[ ]]` como construcción de Bash y de sus capacidades de coincidencia mediante patrones y expresiones regulares. ([GNU][cap04-ref5])

4. GNU Coreutils. *test invocation*. Documentación de las pruebas de archivos y de los operadores de comparación numérica y textual disponibles en la utilidad `test`. ([GNU][cap04-ref3])

5. GNU Coreutils. *Connectives for test*. Recomendaciones sobre el uso de operadores lógicos de la shell en lugar de las conectivas ambiguas incorporadas históricamente en `test`. ([GNU][cap04-ref4])

6. The Open Group. *POSIX Shell Command Language and test Utility*. Especificación de las estructuras condicionales portables, el comando `test`, los corchetes simples y sus reglas de evaluación. ([pubs.opengroup.org][cap04-ref6])

[cap04-ref1]: https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html "Conditional Constructs (Bash Reference Manual)"
[cap04-ref2]: https://www.gnu.org/s/bash/manual/html_node/Bash-Conditional-Expressions.html "Bash Conditional Expressions (Bash Reference Manual)"
[cap04-ref3]: https://www.gnu.org/s/coreutils/manual/html_node/test-invocation.html "test invocation (GNU Coreutils 9.10)"
[cap04-ref4]: https://www.gnu.org/software/coreutils/manual/html_node/Connectives-for-test.html "Connectives for test (GNU Coreutils 9.11)"
[cap04-ref5]: https://www.gnu.org/software/bash/manual/html_node/Major-Differences-From-The-Bourne-Shell.html "Major Differences From The Bourne Shell (Bash Reference Manual)"
[cap04-ref6]: https://pubs.opengroup.org/onlinepubs/9699919799.2016edition/utilities/test.html "test"

---

## Capítulo 5. Bucles y automatización repetitiva {#capitulo-5}

Los bucles permiten ejecutar una misma secuencia de instrucciones sobre múltiples elementos. En una auditoría autorizada pueden utilizarse para validar listas de objetivos, procesar archivos de resultados, calcular hashes, comprobar dependencias o ejecutar tareas informativas sobre varios sistemas del laboratorio.

La repetición automática también multiplica el impacto de cualquier error. Un objetivo incorrecto, una lista sin validar o un bucle sin límites puede generar tráfico excesivo, actuar fuera del alcance o mantener procesos ejecutándose indefinidamente.

Todo recorrido automatizado debe aplicar controles antes, durante y después de cada iteración:

* Validación de formato.
* Comprobación de alcance.
* Límites de cantidad.
* Pausas entre operaciones.
* Tiempos máximos.
* Registro de resultados.
* Condiciones de detención.
* Manejo de errores.

Un bucle seguro no procesa cada dato únicamente porque aparece en un archivo. Primero determina si el elemento cumple las condiciones técnicas y operativas establecidas.

### 5.1 Bucles for {#sec-5-1}

El bucle `for` recorre una lista de elementos y ejecuta un bloque de instrucciones para cada uno.

Su forma básica es:

```bash
for variable in elemento1 elemento2 elemento3; do
    instrucciones
done
```

Ejemplo:

```bash
for port in 22 80 443; do
    printf 'Puerto declarado: %s\n' "$port"
done
```

Salida:

```text
Puerto declarado: 22
Puerto declarado: 80
Puerto declarado: 443
```

La variable `port` recibe un valor diferente en cada iteración.

#### Recorrido de arrays

Los arrays permiten conservar correctamente los límites entre elementos:

```bash
readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "metasploitable.lab"
)

for target in "${ALLOWED_TARGETS[@]}"; do
    printf 'Objetivo autorizado: %s\n' "$target"
done
```

Debe utilizarse:

```bash
"${ALLOWED_TARGETS[@]}"
```

Cada elemento se transmite como una palabra independiente.

Esta forma es incorrecta:

```bash
for target in ${ALLOWED_TARGETS[@]}; do
    printf '%s\n' "$target"
done
```

La expansión sin comillas permite separación de palabras y expansión de comodines.

#### Recorrido de argumentos

Los argumentos recibidos por el script pueden procesarse con:

```bash
for argument in "$@"; do
    printf 'Argumento: %s\n' "$argument"
done
```

`"$@"` conserva cada argumento como una unidad.

Script para validar múltiples objetivos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

is_valid_ipv4() {
    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"
    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        [[ "$octet" != "0" && "$octet" == 0* ]] &&
            return 1

        (( 10#$octet <= 255 )) || return 1
    done
}

main() {
    if (( $# == 0 )); then
        printf 'Uso: %s IPv4 [IPv4...]\n' "${0##*/}" >&2
        return 2
    fi

    local target

    for target in "$@"; do
        if is_valid_ipv4 "$target"; then
            printf '[VÁLIDA] %s\n' "$target"
        else
            printf '[INVÁLIDA] %s\n' "$target" >&2
        fi
    done
}

main "$@"
```

Ejecución:

```bash
./validar_objetivos.sh \
    192.168.56.101 \
    192.168.56.102 \
    999.10.10.10
```

#### Listas permitidas

La validación sintáctica debe combinarse con una lista de alcance:

```bash
readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "192.168.56.103"
)

is_allowed_target() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_TARGETS[@]}"; do
        if [[ "$candidate" == "$allowed" ]]; then
            return 0
        fi
    done

    return 1
}
```

Uso:

```bash
for target in "$@"; do
    if ! is_valid_ipv4 "$target"; then
        printf '[FORMATO INVÁLIDO] %s\n' "$target" >&2
        continue
    fi

    if ! is_allowed_target "$target"; then
        printf '[FUERA DE ALCANCE] %s\n' "$target" >&2
        continue
    fi

    printf '[AUTORIZADO] %s\n' "$target"
done
```

#### Bucle aritmético

Bash admite una sintaxis similar a la del lenguaje C:

```bash
for (( counter = 1; counter <= 5; counter++ )); do
    printf 'Iteración: %d\n' "$counter"
done
```

Esta forma resulta útil para contadores, reintentos y límites:

```bash
readonly MAX_ATTEMPTS=3

for (( attempt = 1; attempt <= MAX_ATTEMPTS; attempt++ )); do
    printf 'Intento %d de %d\n' \
        "$attempt" \
        "$MAX_ATTEMPTS"
done
```

#### Recorrido de puertos

```bash
readonly -a AUTHORIZED_PORTS=(
    22
    80
    443
    8080
)

for port in "${AUTHORIZED_PORTS[@]}"; do
    if (( port < 1 || port > 65535 )); then
        printf 'Puerto inválido: %s\n' "$port" >&2
        continue
    fi

    printf 'Puerto autorizado: %d\n' "$port"
done
```

Una lista de puertos puede convertirse en argumentos para Nmap mediante un array:

```bash
ports_csv="$(
    IFS=','
    printf '%s' "${AUTHORIZED_PORTS[*]}"
)"

nmap_arguments=(
    "-sV"
    "-p"
    "$ports_csv"
    "--"
    "$target"
)
```

Antes de ejecutar:

```bash
printf 'Comando preparado:'
printf ' %q' nmap "${nmap_arguments[@]}"
printf '\n'
```

#### Recorrido de archivos

No debe procesarse la salida de `ls`:

```bash
for file in $(ls resultados); do
    printf '%s\n' "$file"
done
```

Esta construcción falla con espacios, tabulaciones, saltos de línea y caracteres especiales.

Para archivos de un directorio:

```bash
for file in resultados/*; do
    [[ -e "$file" ]] || continue
    printf 'Archivo: %s\n' "$file"
done
```

El control:

```bash
[[ -e "$file" ]] || continue
```

evita procesar literalmente el patrón cuando no existe ninguna coincidencia.

Solo archivos regulares:

```bash
for file in resultados/*; do
    [[ -f "$file" ]] || continue

    printf 'Procesando: %s\n' "$file"
done
```

#### Cálculo de hashes

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly EVIDENCE_DIR="${1:-evidencias}"
readonly MANIFEST="$EVIDENCE_DIR/SHA256SUMS"

if [[ ! -d "$EVIDENCE_DIR" ]]; then
    printf 'Directorio inexistente: %s\n' \
        "$EVIDENCE_DIR" >&2
    exit 1
fi

: >"$MANIFEST"

for evidence_file in "$EVIDENCE_DIR"/*; do
    [[ -f "$evidence_file" ]] || continue
    [[ "$evidence_file" == "$MANIFEST" ]] && continue

    if sha256sum -- "$evidence_file" >>"$MANIFEST"; then
        printf 'Hash generado: %s\n' "$evidence_file"
    else
        printf 'Error al procesar: %s\n' \
            "$evidence_file" >&2
    fi
done
```

El manifiesto permite detectar cambios posteriores en las evidencias.

#### Expansión de secuencias

Bash admite:

```bash
for number in {1..5}; do
    printf '%d\n' "$number"
done
```

La expansión ocurre antes de ejecutar el bucle. No debe utilizarse con valores dinámicos:

```bash
start=1
end=5

for number in {$start..$end}; do
    printf '%s\n' "$number"
done
```

El resultado no será el esperado porque la expansión de llaves sucede antes que la expansión de variables.

Para límites variables debe utilizarse:

```bash
for (( number = start; number <= end; number++ )); do
    printf '%d\n' "$number"
done
```

#### Recorrido controlado de objetivos

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly MAX_TARGETS=10
readonly DELAY_SECONDS=2

readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "192.168.56.103"
)

main() {
    local count=0
    local target

    for target in "${ALLOWED_TARGETS[@]}"; do
        (( ++count ))

        if (( count > MAX_TARGETS )); then
            printf '%s\n' \
                'Se alcanzó el límite de objetivos.' >&2
            break
        fi

        printf '[%d/%d] Objetivo: %s\n' \
            "$count" \
            "${#ALLOWED_TARGETS[@]}" \
            "$target"

        if ip route get "$target" >/dev/null 2>&1; then
            printf 'Ruta disponible: %s\n' "$target"
        else
            printf 'Sin ruta local: %s\n' "$target" >&2
        fi

        sleep "$DELAY_SECONDS"
    done
}

main "$@"
```

Este ejemplo consulta únicamente la tabla de enrutamiento local y no envía paquetes al objetivo.

### 5.2 Bucles while {#sec-5-2}

El bucle `while` ejecuta instrucciones mientras una condición devuelve un código de salida igual a cero.

Sintaxis:

```bash
while condicion; do
    instrucciones
done
```

Ejemplo con contador:

```bash
counter=1

while (( counter <= 5 )); do
    printf 'Iteración: %d\n' "$counter"
    (( ++counter ))
done
```

El contador debe modificarse dentro del bloque. De lo contrario, el bucle puede continuar indefinidamente.

#### Lectura de archivos línea por línea

La forma recomendada es:

```bash
while IFS= read -r line; do
    printf 'Línea: %s\n' "$line"
done <archivo.txt
```

`IFS=` evita que se eliminen espacios iniciales y finales.

`read -r` impide que las barras invertidas se interpreten como caracteres de escape.

Para procesar una última línea que no termine en salto:

```bash
while IFS= read -r line || [[ -n "$line" ]]; do
    printf 'Línea: %s\n' "$line"
done <archivo.txt
```

#### Lectura de objetivos

Archivo `objetivos.txt`:

```text
# Laboratorio autorizado
192.168.56.101
192.168.56.102

192.168.56.103
```

Procesamiento:

```bash
line_number=0

while IFS= read -r target || [[ -n "$target" ]]; do
    (( ++line_number ))

    [[ -z "$target" ]] && continue
    [[ "$target" == \#* ]] && continue

    printf 'Línea %d: %s\n' "$line_number" "$target"
done <objetivos.txt
```

Cada objetivo debe validarse:

```bash
while IFS= read -r target || [[ -n "$target" ]]; do
    [[ -z "$target" ]] && continue
    [[ "$target" == \#* ]] && continue

    if ! is_valid_ipv4 "$target"; then
        printf 'IPv4 inválida: %s\n' "$target" >&2
        continue
    fi

    if ! is_allowed_target "$target"; then
        printf 'Fuera de alcance: %s\n' "$target" >&2
        continue
    fi

    printf 'Objetivo aceptado: %s\n' "$target"
done <objetivos.txt
```

#### Evitar subprocesos innecesarios

Esta construcción ejecuta el bucle en un subproceso en muchas configuraciones de Bash:

```bash
count=0

cat objetivos.txt | while IFS= read -r target; do
    (( ++count ))
done

printf 'Total: %d\n' "$count"
```

El valor de `count` puede continuar siendo cero después del pipeline porque los cambios ocurrieron en otra shell.

Es preferible redirigir el archivo:

```bash
count=0

while IFS= read -r target; do
    (( ++count ))
done <objetivos.txt

printf 'Total: %d\n' "$count"
```

También puede utilizarse sustitución de procesos:

```bash
count=0

while IFS= read -r interface; do
    (( ++count ))
    printf 'Interfaz: %s\n' "$interface"
done < <(
    ip -brief link |
        awk '{print $1}'
)

printf 'Interfaces: %d\n' "$count"
```

#### Bucle infinito controlado

```bash
while true; do
    printf 'Fecha: %s\n' "$(date -Is)"
    sleep 5
done
```

Un bucle infinito debe incorporar mecanismos de detención:

* Límite de tiempo.
* Límite de iteraciones.
* Señales.
* Archivo de control.
* Condición observable.

Ejemplo con máximo de iteraciones:

```bash
readonly MAX_ITERATIONS=12
iteration=0

while true; do
    (( ++iteration ))

    printf '[%d/%d] %s\n' \
        "$iteration" \
        "$MAX_ITERATIONS" \
        "$(date -Is)"

    if (( iteration >= MAX_ITERATIONS )); then
        printf '%s\n' 'Límite alcanzado.'
        break
    fi

    sleep 5
done
```

#### Monitor básico de archivos

El siguiente programa comprueba periódicamente si un archivo de resultados ha cambiado:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly RESULT_FILE="${1:-resultado.txt}"
readonly MAX_CHECKS=20
readonly INTERVAL_SECONDS=3

previous_size=-1
check=0

while (( check < MAX_CHECKS )); do
    (( ++check ))

    if [[ ! -e "$RESULT_FILE" ]]; then
        printf '[%d/%d] Archivo no disponible.\n' \
            "$check" \
            "$MAX_CHECKS"
        sleep "$INTERVAL_SECONDS"
        continue
    fi

    if [[ ! -f "$RESULT_FILE" ]]; then
        printf 'La ruta no es un archivo regular: %s\n' \
            "$RESULT_FILE" >&2
        exit 1
    fi

    current_size="$(stat -c '%s' -- "$RESULT_FILE")"

    if (( current_size != previous_size )); then
        printf '[%s] Tamaño: %d bytes\n' \
            "$(date -Is)" \
            "$current_size"

        previous_size="$current_size"
    fi

    sleep "$INTERVAL_SECONDS"
done
```

El script no espera indefinidamente porque posee un número máximo de comprobaciones.

#### Espera de una condición

```bash
readonly MAX_WAIT_SECONDS=30
elapsed=0

while [[ ! -f "resultado_final.txt" ]]; do
    if (( elapsed >= MAX_WAIT_SECONDS )); then
        printf '%s\n' \
            'Tiempo máximo de espera alcanzado.' >&2
        exit 1
    fi

    sleep 1
    (( ++elapsed ))
done

printf '%s\n' 'El resultado está disponible.'
```

Una alternativa más directa utiliza `timeout` cuando el comando admite una espera continua.

#### Reintentos controlados

```bash
retry_command() {
    local maximum_attempts="$1"
    local delay="$2"
    shift 2

    local attempt
    local status

    for (( attempt = 1; attempt <= maximum_attempts; attempt++ )); do
        if "$@"; then
            return 0
        else
            status=$?
        fi

        printf 'Intento %d de %d falló con código %d.\n' \
            "$attempt" \
            "$maximum_attempts" \
            "$status" >&2

        if (( attempt < maximum_attempts )); then
            sleep "$delay"
        fi
    done

    return "$status"
}
```

Uso:

```bash
if retry_command 3 2 getent ahosts "$target"; then
    printf '%s\n' 'Resolución completada.'
else
    printf '%s\n' 'No fue posible resolver el objetivo.' >&2
fi
```

Los reintentos deben reservarse para fallos transitorios. Repetir una operación inválida no corrige una configuración incorrecta.

### 5.3 Control con break y continue {#sec-5-3}

`break` finaliza un bucle antes de que su condición natural deje de cumplirse.

`continue` omite el resto de la iteración actual y comienza la siguiente.

#### Uso de continue

```bash
for target in "${targets[@]}"; do
    if [[ -z "$target" ]]; then
        continue
    fi

    printf 'Procesando: %s\n' "$target"
done
```

Aplicado a validación:

```bash
for target in "${targets[@]}"; do
    if ! is_valid_ipv4 "$target"; then
        printf 'Formato inválido: %s\n' "$target" >&2
        continue
    fi

    if ! is_allowed_target "$target"; then
        printf 'Fuera de alcance: %s\n' "$target" >&2
        continue
    fi

    printf 'Objetivo autorizado: %s\n' "$target"
done
```

El objetivo rechazado no interrumpe necesariamente todo el archivo, pero tampoco alcanza las instrucciones posteriores.

#### Uso de break

```bash
for target in "${targets[@]}"; do
    if [[ "$target" == "STOP" ]]; then
        printf '%s\n' 'Marcador de detención encontrado.'
        break
    fi

    printf 'Objetivo: %s\n' "$target"
done
```

También puede detenerse el recorrido después de demasiados errores:

```bash
readonly MAX_ERRORS=3
errors=0

for target in "${targets[@]}"; do
    if ! is_valid_ipv4 "$target"; then
        (( ++errors ))

        printf 'Error %d de %d: %s\n' \
            "$errors" \
            "$MAX_ERRORS" \
            "$target" >&2

        if (( errors >= MAX_ERRORS )); then
            printf '%s\n' \
                'Demasiadas entradas inválidas.' >&2
            break
        fi

        continue
    fi

    printf 'Entrada válida: %s\n' "$target"
done
```

#### Diferenciar errores recuperables y críticos

Un error recuperable puede permitir `continue`:

```bash
if [[ -z "$target" ]]; then
    printf '%s\n' 'Línea vacía omitida.'
    continue
fi
```

Un error crítico debería terminar el bucle o el script:

```bash
if [[ ! -w "$output_dir" ]]; then
    printf 'Directorio no escribible: %s\n' \
        "$output_dir" >&2
    break
fi
```

Situaciones críticas:

* Pérdida del archivo de autorización.
* Fallo en el sistema de logging.
* Superación de la ventana autorizada.
* Objetivo inesperado en una fuente que debía estar verificada.
* Degradación observable del servicio.
* Señal de detención del responsable.

#### Bucles anidados

```bash
for target in "${targets[@]}"; do
    for port in "${ports[@]}"; do
        printf '%s:%s\n' "$target" "$port"
    done
done
```

`break` sin argumento termina únicamente el bucle más interno.

Bash permite indicar niveles:

```bash
break 2
```

Ejemplo:

```bash
found=0

for target in "${targets[@]}"; do
    for port in "${ports[@]}"; do
        if [[ "$target" == "192.168.56.102" ]] &&
           (( port == 443 )); then
            printf 'Coincidencia: %s:%d\n' "$target" "$port"
            found=1
            break 2
        fi
    done
done
```

`continue 2` pasa a la siguiente iteración del segundo nivel exterior.

Estas formas deben utilizarse con moderación. Una estructura excesivamente anidada dificulta la revisión.

#### Validación de archivo con break y continue

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly TARGET_FILE="${1:-objetivos.txt}"
readonly MAX_TARGETS=20
readonly MAX_ERRORS=5

processed=0
errors=0

while IFS= read -r target || [[ -n "$target" ]]; do
    [[ -z "$target" ]] && continue
    [[ "$target" == \#* ]] && continue

    if (( processed >= MAX_TARGETS )); then
        printf 'Límite de %d objetivos alcanzado.\n' \
            "$MAX_TARGETS" >&2
        break
    fi

    if ! is_valid_ipv4 "$target"; then
        (( ++errors ))
        printf 'IPv4 inválida: %s\n' "$target" >&2

        if (( errors >= MAX_ERRORS )); then
            printf '%s\n' \
                'Se alcanzó el límite de errores.' >&2
            break
        fi

        continue
    fi

    if ! is_allowed_target "$target"; then
        (( ++errors ))
        printf 'Fuera de alcance: %s\n' "$target" >&2

        if (( errors >= MAX_ERRORS )); then
            printf '%s\n' \
                'Se alcanzó el límite de errores.' >&2
            break
        fi

        continue
    fi

    (( ++processed ))
    printf '[%d] Objetivo aceptado: %s\n' \
        "$processed" \
        "$target"
done <"$TARGET_FILE"
```

### 5.4 Límites, pausas y velocidad {#sec-5-4}

Automatizar múltiples operaciones sin controlar su velocidad puede sobrecargar un servicio, consumir recursos del equipo auditor o generar un volumen de tráfico incompatible con las reglas de compromiso.

Los controles operativos deben formar parte del código y no depender únicamente de que el operador recuerde aplicarlos.

#### Pausas con sleep

```bash
sleep 2
```

También admite fracciones en implementaciones habituales:

```bash
sleep 0.5
```

Ejemplo:

```bash
for target in "${ALLOWED_TARGETS[@]}"; do
    printf 'Procesando: %s\n' "$target"

    ip route get "$target" >/dev/null 2>&1 || true

    sleep 2
done
```

La pausa debe definirse mediante una constante:

```bash
readonly DELAY_SECONDS=2
```

Después:

```bash
sleep "$DELAY_SECONDS"
```

#### Límite de objetivos

```bash
readonly MAX_TARGETS=10

if (( ${#targets[@]} > MAX_TARGETS )); then
    printf 'Se recibieron %d objetivos; el máximo es %d.\n' \
        "${#targets[@]}" \
        "$MAX_TARGETS" >&2
    exit 1
fi
```

La validación previa es preferible a comenzar el procesamiento y detenerlo después.

#### Límite de puertos

```bash
readonly MAX_PORTS=100

if (( ${#ports[@]} > MAX_PORTS )); then
    printf 'Cantidad de puertos no permitida: %d\n' \
        "${#ports[@]}" >&2
    exit 1
fi
```

Para un rango:

```bash
start_port=8000
end_port=8050
port_count=$((end_port - start_port + 1))

if (( port_count > MAX_PORTS )); then
    printf 'El rango contiene %d puertos; máximo: %d.\n' \
        "$port_count" \
        "$MAX_PORTS" >&2
    exit 1
fi
```

#### Tiempo máximo por operación

GNU `timeout` ejecuta un comando y lo termina cuando supera un límite:

```bash
if timeout 10s getent ahosts "$target"; then
    printf '%s\n' 'Resolución completada.'
else
    status=$?

    if (( status == 124 )); then
        printf '%s\n' 'La operación agotó su tiempo.' >&2
    else
        printf 'La operación falló con código %d.\n' \
            "$status" >&2
    fi
fi
```

El estado `124` identifica normalmente que `timeout` alcanzó el límite establecido.

Aplicado a una herramienta:

```bash
readonly COMMAND_TIMEOUT="60s"

if timeout "$COMMAND_TIMEOUT" \
    nmap -sV -p "$ports" -- "$target"; then
    printf '%s\n' 'Operación finalizada.'
else
    status=$?
    printf 'Ejecución interrumpida o fallida: %d\n' \
        "$status" >&2
fi
```

El tiempo máximo no sustituye los parámetros de temporización propios de la herramienta.

#### Límite global de ejecución

```bash
readonly MAX_RUNTIME_SECONDS=300
readonly START_EPOCH="$(date '+%s')"

check_runtime() {
    local current_epoch
    local elapsed

    current_epoch="$(date '+%s')"
    elapsed=$((current_epoch - START_EPOCH))

    if (( elapsed >= MAX_RUNTIME_SECONDS )); then
        printf 'Tiempo global agotado: %d segundos.\n' \
            "$elapsed" >&2
        return 1
    fi
}
```

Uso:

```bash
for target in "${targets[@]}"; do
    if ! check_runtime; then
        break
    fi

    printf 'Procesando: %s\n' "$target"
done
```

#### Ventana horaria

```bash
is_inside_authorized_window() {
    local current_hour
    current_hour="$(date '+%H')"

    (( 10#$current_hour >= 18 &&
       10#$current_hour <= 22 ))
}
```

Uso:

```bash
for target in "${targets[@]}"; do
    if ! is_inside_authorized_window; then
        printf '%s\n' \
            'La ventana autorizada ha finalizado.' >&2
        break
    fi

    printf 'Objetivo: %s\n' "$target"
done
```

Este control debe considerar también fecha y zona horaria cuando las reglas de compromiso definan una ventana concreta.

#### Concurrencia limitada

Los procesos en segundo plano permiten ejecutar varias tareas simultáneamente:

```bash
command_one &
command_two &
wait
```

Sin límites, un bucle puede iniciar cientos de procesos.

Bash moderno permite esperar a que termine uno mediante:

```bash
wait -n
```

Ejemplo:

```bash
readonly MAX_CONCURRENT_JOBS=2
active_jobs=0

for target in "${targets[@]}"; do
    process_target "$target" &
    (( ++active_jobs ))

    if (( active_jobs >= MAX_CONCURRENT_JOBS )); then
        wait -n
        (( active_jobs-- ))
    fi
done

wait
```

La función puede realizar una tarea local o autorizada:

```bash
process_target() {
    local target="$1"

    printf '[%s] Inicio: %s\n' \
        "$(date -Is)" \
        "$target"

    timeout 10s ip route get "$target" \
        >/dev/null 2>&1

    printf '[%s] Fin: %s\n' \
        "$(date -Is)" \
        "$target"
}
```

Debe considerarse que el fallo de un proceso en segundo plano no detiene automáticamente el bucle principal. Sus estados deben recopilarse cuando sean críticos.

#### Cola mediante xargs

`xargs` puede aplicar concurrencia limitada:

```bash
printf '%s\n' "${targets[@]}" |
    xargs -r -n 1 -P 2 bash -c '
        target="$1"
        printf "Objetivo: %s\n" "$target"
    ' bash
```

Parámetros:

* `-r`: no ejecutar si no hay entrada.
* `-n 1`: enviar un elemento por ejecución.
* `-P 2`: utilizar como máximo dos procesos simultáneos.

Los datos se pasan como argumentos y no se insertan dentro del código de `bash -c`.

#### Registro de velocidad

```bash
readonly LOG_FILE="actividad.log"

log_event() {
    local level="$1"
    local message="$2"

    printf '%s\t%s\t%s\n' \
        "$(date -Is)" \
        "$level" \
        "$message" >>"$LOG_FILE"
}
```

Uso:

```bash
log_event "INFO" \
    "inicio objetivo=$target demora=${DELAY_SECONDS}s"
```

El registro permite verificar qué límites se aplicaron durante la ejecución.

#### Script integrado de procesamiento controlado

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_NAME="${0##*/}"
readonly MAX_TARGETS=10
readonly MAX_ERRORS=3
readonly DELAY_SECONDS=2
readonly COMMAND_TIMEOUT="15s"
readonly MAX_RUNTIME_SECONDS=300

readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "192.168.56.103"
)

readonly OUTPUT_DIR="$HOME/auditorias/bucle-controlado"
readonly LOG_FILE="$OUTPUT_DIR/actividad.log"
readonly START_EPOCH="$(date '+%s')"

is_valid_ipv4() {
    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"
    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        [[ "$octet" != "0" && "$octet" == 0* ]] &&
            return 1

        (( 10#$octet <= 255 )) || return 1
    done
}

is_allowed_target() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_TARGETS[@]}"; do
        [[ "$candidate" == "$allowed" ]] &&
            return 0
    done

    return 1
}

check_runtime() {
    local current_epoch
    local elapsed

    current_epoch="$(date '+%s')"
    elapsed=$((current_epoch - START_EPOCH))

    (( elapsed < MAX_RUNTIME_SECONDS ))
}

log_event() {
    local level="$1"
    local message="$2"

    printf '%s\t%s\t%s\n' \
        "$(date -Is)" \
        "$level" \
        "$message" |
        tee -a "$LOG_FILE"
}

process_target() {
    local target="$1"
    local route_file="$OUTPUT_DIR/route_${target}.txt"

    if timeout "$COMMAND_TIMEOUT" \
        ip route get "$target" >"$route_file" 2>&1; then
        log_event "INFO" \
            "objetivo=$target ruta=disponible"
        return 0
    fi

    local status=$?

    if (( status == 124 )); then
        log_event "ERROR" \
            "objetivo=$target estado=timeout"
    else
        log_event "ERROR" \
            "objetivo=$target estado=fallo codigo=$status"
    fi

    return "$status"
}

main() {
    if (( $# != 1 )); then
        printf 'Uso: %s ARCHIVO_OBJETIVOS\n' \
            "$SCRIPT_NAME" >&2
        return 2
    fi

    local target_file="$1"
    local target=""
    local processed=0
    local errors=0
    local omitted=0

    if [[ ! -f "$target_file" ]]; then
        printf 'Archivo inexistente: %s\n' \
            "$target_file" >&2
        return 3
    fi

    mkdir -p -- "$OUTPUT_DIR"
    chmod 700 "$OUTPUT_DIR"

    : >"$LOG_FILE"

    while IFS= read -r target || [[ -n "$target" ]]; do
        [[ -z "$target" ]] && continue
        [[ "$target" == \#* ]] && continue

        if ! check_runtime; then
            log_event "WARN" \
                "detencion=tiempo_global"
            break
        fi

        if (( processed >= MAX_TARGETS )); then
            log_event "WARN" \
                "detencion=limite_objetivos limite=$MAX_TARGETS"
            break
        fi

        if ! is_valid_ipv4 "$target"; then
            (( ++errors ))
            (( ++omitted ))

            log_event "ERROR" \
                "objetivo=$target motivo=formato_invalido"

            if (( errors >= MAX_ERRORS )); then
                log_event "ERROR" \
                    "detencion=limite_errores errores=$errors"
                break
            fi

            continue
        fi

        if ! is_allowed_target "$target"; then
            (( ++errors ))
            (( ++omitted ))

            log_event "ERROR" \
                "objetivo=$target motivo=fuera_de_alcance"

            if (( errors >= MAX_ERRORS )); then
                log_event "ERROR" \
                    "detencion=limite_errores errores=$errors"
                break
            fi

            continue
        fi

        (( ++processed ))

        log_event "INFO" \
            "inicio objetivo=$target numero=$processed"

        if ! process_target "$target"; then
            (( ++errors ))

            if (( errors >= MAX_ERRORS )); then
                log_event "ERROR" \
                    "detencion=limite_errores errores=$errors"
                break
            fi
        fi

        sleep "$DELAY_SECONDS"
    done <"$target_file"

    log_event "INFO" \
        "resumen procesados=$processed omitidos=$omitted errores=$errors"

    printf '\n%s\n' 'Procesamiento finalizado.'
    printf 'Procesados: %d\n' "$processed"
    printf 'Omitidos: %d\n' "$omitted"
    printf 'Errores: %d\n' "$errors"
    printf 'Registro: %s\n' "$LOG_FILE"
}

main "$@"
```

Archivo de entrada:

```text
# Objetivos del laboratorio
192.168.56.101
192.168.56.102
8.8.8.8
192.168.56.103
```

Preparación:

```bash
chmod 700 procesar_objetivos.sh
bash -n procesar_objetivos.sh
```

Ejecución:

```bash
./procesar_objetivos.sh objetivos.txt
```

El objetivo externo será rechazado aunque posea una dirección IPv4 válida. El programa también detendrá el procesamiento cuando alcance el límite de errores, de objetivos o de tiempo total.

Los bucles transforman tareas repetitivas en procesos reproducibles, pero deben diseñarse con controles explícitos. `for` resulta apropiado para listas conocidas, mientras que `while` permite procesar archivos y condiciones dinámicas. `continue` omite datos rechazados, `break` detiene recorridos inseguros y los límites temporales o cuantitativos impiden que la automatización crezca fuera de control.

### Referencias y fuentes

1. GNU Project. *Bash Reference Manual: Looping Constructs*. Documentación oficial de los bucles `for`, `while`, `until`, `break` y `continue`.

2. GNU Project. *Bash Reference Manual: Bourne Shell Builtins*. Referencia de los comandos internos `break`, `continue`, `read`, `shift` y `wait`.

3. GNU Project. *Bash Reference Manual: Arrays*. Descripción de arrays indexados, expansiones `"${array[@]}"` y manejo seguro de colecciones.

4. GNU Coreutils. *timeout invocation*. Documentación de la ejecución de comandos con límites temporales y de los códigos devueltos cuando se agota el tiempo.

5. GNU Coreutils. *sleep invocation*. Referencia de pausas temporizadas utilizadas para controlar la frecuencia de ejecución.

6. GNU Findutils. *xargs options*. Documentación de `-n`, `-P` y otras opciones para limitar argumentos y procesos simultáneos.

7. Nmap Project. *Performance and Timing Options*. Referencia sobre control de temporización, paralelismo y rendimiento en evaluaciones autorizadas con Nmap.

---

## Capítulo 6. Funciones y scripts modulares {#capitulo-6}

A medida que un script crece, una secuencia extensa de instrucciones se vuelve difícil de comprender, probar y mantener. Las funciones permiten agrupar operaciones relacionadas bajo nombres descriptivos, mientras que los módulos separan validaciones, registros, configuraciones y tareas de red en archivos independientes.

Una arquitectura modular reduce la duplicación de código y facilita la revisión de seguridad. Una función encargada de validar objetivos puede utilizarse desde diferentes herramientas sin reescribir sus controles. Del mismo modo, una biblioteca de logging puede mantener un formato uniforme para todas las evidencias generadas durante una auditoría.

En Bash, una función se ejecuta dentro del contexto de la shell actual. Puede recibir parámetros posicionales, declarar variables locales, imprimir información en la salida estándar y comunicar estados mediante códigos de retorno. Cuando se utiliza `source`, el contenido del archivo cargado también se ejecuta en la shell actual, por lo que solamente deben cargarse bibliotecas conocidas y verificadas. ([GNU][cap06-ref1])

Una estructura inicial para un proyecto modular puede ser:

```text
secretbash/
├── bin/
│   └── secretbash
├── config/
│   └── audit.conf
├── lib/
│   ├── common.sh
│   ├── logging.sh
│   ├── validation.sh
│   ├── network.sh
│   └── reporting.sh
├── output/
└── tests/
```

Cada componente posee una responsabilidad:

```text
bin/secretbash       Punto de entrada
config/audit.conf    Datos configurables
lib/common.sh        Funciones generales
lib/logging.sh       Registro de actividad
lib/validation.sh    Validación de datos y alcance
lib/network.sh       Consultas locales y de red autorizadas
lib/reporting.sh     Preparación de informes
output/              Resultados y evidencias
tests/               Pruebas de funciones
```

### 6.1 Creación de funciones {#sec-6-1}

Una función agrupa instrucciones que pueden invocarse varias veces.

Bash admite dos sintaxis:

```bash
function_name() {
    instructions
}
```

y:

```bash
function function_name {
    instructions
}
```

La primera forma resulta más portable y será utilizada en este capítulo:

```bash
show_banner() {
    printf '%s\n' 'SecretBash Framework'
}
```

Invocación:

```bash
show_banner
```

Las funciones deben definirse antes de ejecutarse, salvo que provengan de una biblioteca previamente cargada.

#### Funciones con parámetros

Dentro de una función, los parámetros posicionales funcionan de manera similar a los argumentos de un script:

```bash
show_target() {
    printf 'Objetivo: %s\n' "$1"
}

show_target "192.168.56.101"
```

Para más de un parámetro:

```bash
show_service() {
    local target="$1"
    local port="$2"
    local service="$3"

    printf '%s:%s -> %s\n' \
        "$target" \
        "$port" \
        "$service"
}

show_service "192.168.56.101" "443" "https"
```

Dentro de la función:

```text
$1    Primer argumento
$2    Segundo argumento
$#    Cantidad de argumentos
$@    Todos los argumentos
```

Una función debe validar su cantidad de parámetros:

```bash
show_service() {
    if (( $# != 3 )); then
        printf '%s\n' \
            'Uso interno: show_service OBJETIVO PUERTO SERVICIO' >&2
        return 2
    fi

    local target="$1"
    local port="$2"
    local service="$3"

    printf '%s:%s -> %s\n' \
        "$target" \
        "$port" \
        "$service"
}
```

#### Variables locales

Las variables creadas sin `local` son visibles fuera de la función:

```bash
set_target() {
    target="192.168.56.101"
}
```

Después de llamar a `set_target`, la variable `target` permanece disponible en el resto del script.

Para limitar su alcance:

```bash
set_target() {
    local target="192.168.56.101"
    printf '%s\n' "$target"
}
```

Bash permite declarar variables locales mediante el comando interno `local`. Una variable local existe durante la ejecución de la función y de las funciones llamadas desde ella, debido al alcance dinámico utilizado por Bash. ([GNU][cap06-ref1])

Es recomendable declarar primero y asignar después cuando la asignación contiene una sustitución de comandos:

```bash
get_current_user() {
    local username

    username="$(id -un)" || return 1
    printf '%s\n' "$username"
}
```

Esta forma permite conservar el código de salida de `id`.

La siguiente construcción puede ocultar el fallo:

```bash
get_current_user() {
    local username="$(id -un)"
    printf '%s\n' "$username"
}
```

El estado observado puede corresponder a `local`, no necesariamente a la sustitución ejecutada durante la asignación.

#### Función para comprobar dependencias

```bash
require_command() {
    if (( $# != 1 )); then
        printf '%s\n' \
            'Uso interno: require_command COMANDO' >&2
        return 2
    fi

    local command_name="$1"

    if ! command -v "$command_name" >/dev/null 2>&1; then
        printf 'Dependencia no disponible: %s\n' \
            "$command_name" >&2
        return 1
    fi

    return 0
}
```

Uso:

```bash
if ! require_command nmap; then
    exit 1
fi
```

Comprobación de varias herramientas:

```bash
require_commands() {
    local command_name
    local failure=0

    for command_name in "$@"; do
        if ! require_command "$command_name"; then
            failure=1
        fi
    done

    return "$failure"
}
```

Uso:

```bash
if ! require_commands \
    bash \
    date \
    ip \
    nmap \
    python3 \
    sha256sum; then
    printf '%s\n' \
        'No se cumplen todas las dependencias.' >&2
    exit 1
fi
```

#### Función para validar puertos

```bash
is_valid_port() {
    if (( $# != 1 )); then
        return 2
    fi

    local port="$1"

    [[ "$port" =~ ^[0-9]+$ ]] || return 1
    (( 10#$port >= 1 && 10#$port <= 65535 ))
}
```

Uso:

```bash
port="443"

if is_valid_port "$port"; then
    printf 'Puerto válido: %s\n' "$port"
else
    printf 'Puerto inválido: %s\n' "$port" >&2
fi
```

La función no imprime el resultado de la validación. Comunica éxito o fallo mediante su código de retorno, lo que facilita utilizarla dentro de `if`.

#### Función para validar IPv4

```bash
is_valid_ipv4() {
    if (( $# != 1 )); then
        return 2
    fi

    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"

    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        if [[ "$octet" != "0" && "$octet" == 0* ]]; then
            return 1
        fi

        (( 10#$octet <= 255 )) || return 1
    done

    return 0
}
```

#### Función para verificar el alcance

```bash
readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
    "192.168.56.103"
)

is_allowed_target() {
    if (( $# != 1 )); then
        return 2
    fi

    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_TARGETS[@]}"; do
        if [[ "$candidate" == "$allowed" ]]; then
            return 0
        fi
    done

    return 1
}
```

Función combinada:

```bash
validate_target() {
    local target="$1"

    if ! is_valid_ipv4 "$target"; then
        printf 'Dirección IPv4 inválida: %s\n' \
            "$target" >&2
        return 1
    fi

    if ! is_allowed_target "$target"; then
        printf 'Objetivo fuera del alcance: %s\n' \
            "$target" >&2
        return 1
    fi

    return 0
}
```

#### Creación segura de directorios

```bash
prepare_directory() {
    if (( $# != 1 )); then
        return 2
    fi

    local directory="$1"

    if [[ -e "$directory" && ! -d "$directory" ]]; then
        printf 'La ruta no es un directorio: %s\n' \
            "$directory" >&2
        return 1
    fi

    if ! mkdir -p -- "$directory"; then
        printf 'No se pudo crear el directorio: %s\n' \
            "$directory" >&2
        return 1
    fi

    if ! chmod 700 "$directory"; then
        printf 'No se pudieron ajustar los permisos: %s\n' \
            "$directory" >&2
        return 1
    fi

    return 0
}
```

#### Función principal

Una función `main` concentra el flujo general:

```bash
main() {
    if (( $# != 2 )); then
        printf 'Uso: %s OBJETIVO PUERTO\n' \
            "${0##*/}" >&2
        return 2
    fi

    local target="$1"
    local port="$2"

    validate_target "$target" || return 3
    is_valid_port "$port" || return 4

    printf 'Objetivo validado: %s:%s\n' \
        "$target" \
        "$port"
}

main "$@"
```

Esta estructura separa las definiciones del punto de entrada y permite probar cada función de forma independiente.

### 6.2 Valores de retorno {#sec-6-2}

Una función Bash no devuelve cadenas, arrays u objetos mediante `return`. El comando `return` establece un código numérico que representa el estado de la función.

Por convención:

```text
0       Operación exitosa
1-255   Error o condición especial
```

Cuando no se especifica `return`, la función adopta el código de salida del último comando ejecutado. Si se ejecuta `return N`, la función termina inmediatamente y comunica `N` al llamador. ([GNU][cap06-ref1])

#### Retorno explícito

```bash
is_even() {
    local number="$1"

    (( number % 2 == 0 )) && return 0
    return 1
}
```

Uso:

```bash
if is_even 8; then
    printf '%s\n' 'El número es par.'
else
    printf '%s\n' 'El número es impar.'
fi
```

#### Códigos diferenciados

```bash
validate_output_file() {
    local output_file="$1"
    local output_directory

    if [[ -z "$output_file" ]]; then
        return 2
    fi

    if [[ -e "$output_file" ]]; then
        return 3
    fi

    output_directory="$(dirname -- "$output_file")" ||
        return 4

    if [[ ! -d "$output_directory" ]]; then
        return 5
    fi

    if [[ ! -w "$output_directory" ]]; then
        return 6
    fi

    return 0
}
```

Interpretación:

```bash
if validate_output_file "$report_file"; then
    printf '%s\n' 'Ruta de salida válida.'
else
    status=$?

    case "$status" in
        2)
            printf '%s\n' 'No se indicó un archivo.' >&2
            ;;
        3)
            printf '%s\n' 'El archivo ya existe.' >&2
            ;;
        4)
            printf '%s\n' 'No se pudo analizar la ruta.' >&2
            ;;
        5)
            printf '%s\n' 'El directorio no existe.' >&2
            ;;
        6)
            printf '%s\n' 'El directorio no es escribible.' >&2
            ;;
        *)
            printf 'Error desconocido: %d\n' "$status" >&2
            ;;
    esac
fi
```

#### Salida estándar como resultado

Para producir texto, una función puede escribir en `stdout`:

```bash
get_timestamp() {
    date '+%Y%m%d_%H%M%S'
}
```

Captura:

```bash
timestamp="$(get_timestamp)"
```

Otro ejemplo:

```bash
get_route_interface() {
    local target="$1"

    ip route get "$target" 2>/dev/null |
        awk '
            {
                for (i = 1; i <= NF; i++) {
                    if ($i == "dev") {
                        print $(i + 1)
                        exit
                    }
                }
            }
        '
}
```

Uso:

```bash
if interface="$(get_route_interface "$target")"; then
    if [[ -n "$interface" ]]; then
        printf 'Interfaz: %s\n' "$interface"
    else
        printf '%s\n' \
            'No se identificó una interfaz.' >&2
    fi
else
    printf '%s\n' \
        'Falló la consulta de enrutamiento.' >&2
fi
```

Los mensajes informativos no deben mezclarse con el dato devuelto:

```bash
get_route_interface() {
    local target="$1"

    printf '%s\n' 'Buscando interfaz...'
    ip route get "$target"
}
```

Si la función se captura mediante `$(...)`, el mensaje también formará parte del resultado.

Los diagnósticos deben enviarse a `stderr`:

```bash
get_route_interface() {
    local target="$1"
    local interface

    if ! interface="$(
        ip route get "$target" 2>/dev/null |
            awk '
                {
                    for (i = 1; i <= NF; i++) {
                        if ($i == "dev") {
                            print $(i + 1)
                            exit
                        }
                    }
                }
            '
    )"; then
        printf 'No se pudo consultar la ruta de %s\n' \
            "$target" >&2
        return 1
    fi

    if [[ -z "$interface" ]]; then
        printf 'No se encontró interfaz para %s\n' \
            "$target" >&2
        return 1
    fi

    printf '%s\n' "$interface"
}
```

#### Devolver valores mediante printf -v

La opción `-v` de `printf` asigna el resultado a una variable sin crear una sustitución de comandos:

```bash
build_report_name() {
    if (( $# != 2 )); then
        return 2
    fi

    local destination_variable="$1"
    local project_name="$2"
    local timestamp

    timestamp="$(date '+%Y%m%d_%H%M%S')" ||
        return 1

    printf -v "$destination_variable" \
        '%s_%s.md' \
        "$project_name" \
        "$timestamp"
}
```

Uso:

```bash
report_name=""

if build_report_name report_name "laboratorio"; then
    printf 'Informe: %s\n' "$report_name"
fi
```

El nombre de la variable de destino debe estar controlado por el propio programa, no por datos externos.

#### Diferencia entre return y exit

`return` termina una función:

```bash
validate_target() {
    local target="$1"

    [[ -n "$target" ]] || return 1
    return 0
}
```

`exit` termina el script completo:

```bash
if ! validate_target "$target"; then
    exit 1
fi
```

Las funciones reutilizables deberían utilizar `return`. La función `main` puede devolver un código que luego será transmitido por el script:

```bash
main "$@"
exit $?
```

Una forma más simple es:

```bash
main "$@"
```

El código final del script será el estado devuelto por `main`, siempre que no se ejecute otra instrucción después.

### 6.3 Bibliotecas con source {#sec-6-3}

Una biblioteca de Bash es un archivo que define funciones, constantes y estructuras reutilizables. Se incorpora al script mediante:

```bash
source archivo.sh
```

La forma abreviada compatible con POSIX es:

```bash
. archivo.sh
```

El archivo no se ejecuta como un proceso independiente. Sus instrucciones se interpretan dentro de la shell actual, por lo que puede crear o modificar variables y funciones del programa principal. La utilidad punto de POSIX y el comando `source` de Bash cargan instrucciones en el entorno actual. ([GNU][cap06-ref1])

#### Biblioteca de logging

Archivo `lib/logging.sh`:

```bash
#!/usr/bin/env bash

if [[ -n "${SECRETBASH_LOGGING_LOADED:-}" ]]; then
    return 0
fi

readonly SECRETBASH_LOGGING_LOADED=1

log_message() {
    if (( $# < 2 )); then
        return 2
    fi

    local level="$1"
    shift

    local message="$*"
    local timestamp

    timestamp="$(date -Is)" || return 1

    printf '%s\t%s\t%s\n' \
        "$timestamp" \
        "$level" \
        "$message"
}

log_info() {
    log_message "INFO" "$@"
}

log_warning() {
    log_message "WARN" "$@" >&2
}

log_error() {
    log_message "ERROR" "$@" >&2
}
```

La variable `SECRETBASH_LOGGING_LOADED` funciona como guardia para evitar cargar la misma biblioteca varias veces.

#### Biblioteca de validación

Archivo `lib/validation.sh`:

```bash
#!/usr/bin/env bash

if [[ -n "${SECRETBASH_VALIDATION_LOADED:-}" ]]; then
    return 0
fi

readonly SECRETBASH_VALIDATION_LOADED=1

is_valid_ipv4() {
    local ip="$1"
    local octet
    local -a octets

    [[ "$ip" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] ||
        return 1

    IFS='.' read -r -a octets <<<"$ip"
    (( ${#octets[@]} == 4 )) || return 1

    for octet in "${octets[@]}"; do
        [[ "$octet" != "0" && "$octet" == 0* ]] &&
            return 1

        (( 10#$octet <= 255 )) || return 1
    done

    return 0
}

is_valid_port() {
    local port="$1"

    [[ "$port" =~ ^[0-9]+$ ]] || return 1
    (( 10#$port >= 1 && 10#$port <= 65535 ))
}

is_valid_project_name() {
    local project_name="$1"

    [[ "$project_name" =~ \
        ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,63}$ ]]
}
```

#### Biblioteca de red

Archivo `lib/network.sh`:

```bash
#!/usr/bin/env bash

if [[ -n "${SECRETBASH_NETWORK_LOADED:-}" ]]; then
    return 0
fi

readonly SECRETBASH_NETWORK_LOADED=1

get_route_interface() {
    local target="$1"

    ip route get "$target" 2>/dev/null |
        awk '
            {
                for (i = 1; i <= NF; i++) {
                    if ($i == "dev") {
                        print $(i + 1)
                        exit
                    }
                }
            }
        '
}

get_route_source() {
    local target="$1"

    ip route get "$target" 2>/dev/null |
        awk '
            {
                for (i = 1; i <= NF; i++) {
                    if ($i == "src") {
                        print $(i + 1)
                        exit
                    }
                }
            }
        '
}
```

Estas funciones consultan la decisión local de enrutamiento. No envían una prueba de conectividad ni confirman que el sistema remoto se encuentre activo.

#### Carga desde el programa principal

Archivo `bin/secretbash`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_DIR="$(
    cd -- "$(dirname -- "${BASH_SOURCE[0]}")" &&
        pwd -P
)"

readonly PROJECT_ROOT="$(
    cd -- "$SCRIPT_DIR/.." &&
        pwd -P
)"

readonly LIB_DIR="$PROJECT_ROOT/lib"

source "$LIB_DIR/logging.sh"
source "$LIB_DIR/validation.sh"
source "$LIB_DIR/network.sh"
```

`${BASH_SOURCE[0]}` identifica el archivo donde aparece la expresión. Resulta más apropiado que `$0` para localizar bibliotecas, porque `$0` puede representar el script principal en lugar del archivo cargado.

Cada archivo debe comprobarse antes de cargarlo:

```bash
load_library() {
    local library_file="$1"

    if [[ ! -f "$library_file" ]]; then
        printf 'Biblioteca inexistente: %s\n' \
            "$library_file" >&2
        return 1
    fi

    if [[ ! -r "$library_file" ]]; then
        printf 'Biblioteca no legible: %s\n' \
            "$library_file" >&2
        return 1
    fi

    source "$library_file"
}
```

Uso:

```bash
load_library "$LIB_DIR/logging.sh" ||
    exit 1
```

#### Protección de bibliotecas

Antes de cargar código debe comprobarse que no sea modificable por usuarios no autorizados:

```bash
check_library_permissions() {
    local library_file="$1"
    local permissions

    local mode

    permissions="$(stat -c '%a' -- "$library_file")" ||
        return 1
    mode=$((8#$permissions))

    if (( (mode & 0022) != 0 )); then
        printf 'Permisos inseguros: %s\n' \
            "$library_file" >&2
        return 1
    fi

    return 0
}
```

Una comprobación más clara utiliza el modo simbólico:

```bash
check_library_security() {
    local library_file="$1"
    local mode

    mode="$(stat -c '%A' -- "$library_file")" ||
        return 1

    if [[ "${mode:5:1}" == "w" ||
          "${mode:8:1}" == "w" ]]; then
        printf 'Permisos inseguros: %s %s\n' \
            "$mode" \
            "$library_file" >&2
        return 1
    fi
}
```

Las bibliotecas no deben cargarse desde el directorio actual utilizando una ruta dependiente del operador:

```bash
source validation.sh
```

Un archivo malicioso con ese nombre podría ser cargado desde una ubicación inesperada.

Debe utilizarse una ruta calculada desde el propio proyecto:

```bash
source "$PROJECT_ROOT/lib/validation.sh"
```

### 6.4 Configuración externa {#sec-6-4}

Una configuración externa permite modificar objetivos, puertos, límites y rutas sin editar el código. Sin embargo, no debe confundirse configuración con código ejecutable.

Este enfoque es peligroso:

```bash
source "$CONFIG_FILE"
```

Un archivo aparentemente declarativo podría contener:

```bash
rm -rf -- "$HOME/algo"
```

Al utilizar `source`, Bash ejecutaría la instrucción.

Un formato restringido debe analizarse como datos.

Archivo `config/audit.conf`:

```text
PROJECT_NAME=laboratorio_web
TARGET=192.168.56.101
PORTS=80,443,8080
TIMEOUT_SECONDS=30
DELAY_SECONDS=2
OUTPUT_DIR=output
```

#### Lector de configuración

```bash
load_config() {
    if (( $# != 1 )); then
        return 2
    fi

    local config_file="$1"
    local line=""
    local key=""
    local value=""
    local line_number=0

    if [[ ! -f "$config_file" ]]; then
        printf 'Configuración inexistente: %s\n' \
            "$config_file" >&2
        return 1
    fi

    while IFS= read -r line || [[ -n "$line" ]]; do
        (( ++line_number ))

        [[ -z "$line" ]] && continue
        [[ "$line" == \#* ]] && continue

        if [[ "$line" != *=* ]]; then
            printf 'Línea inválida %d: %s\n' \
                "$line_number" \
                "$line" >&2
            return 1
        fi

        key="${line%%=*}"
        value="${line#*=}"

        case "$key" in
            PROJECT_NAME)
                CONFIG_PROJECT_NAME="$value"
                ;;
            TARGET)
                CONFIG_TARGET="$value"
                ;;
            PORTS)
                CONFIG_PORTS="$value"
                ;;
            TIMEOUT_SECONDS)
                CONFIG_TIMEOUT_SECONDS="$value"
                ;;
            DELAY_SECONDS)
                CONFIG_DELAY_SECONDS="$value"
                ;;
            OUTPUT_DIR)
                CONFIG_OUTPUT_DIR="$value"
                ;;
            *)
                printf 'Clave desconocida en línea %d: %s\n' \
                    "$line_number" \
                    "$key" >&2
                return 1
                ;;
        esac
    done <"$config_file"
}
```

Las variables se inicializan antes:

```bash
CONFIG_PROJECT_NAME=""
CONFIG_TARGET=""
CONFIG_PORTS=""
CONFIG_TIMEOUT_SECONDS=""
CONFIG_DELAY_SECONDS=""
CONFIG_OUTPUT_DIR=""
```

#### Validación de la configuración

```bash
validate_positive_integer() {
    local value="$1"
    local maximum="$2"

    [[ "$value" =~ ^[0-9]+$ ]] || return 1
    (( 10#$value >= 1 && 10#$value <= maximum ))
}
```

Lista de puertos:

```bash
validate_port_list() {
    local value="$1"
    local port
    local -a ports

    [[ "$value" =~ ^[0-9]+(,[0-9]+)*$ ]] ||
        return 1

    IFS=',' read -r -a ports <<<"$value"

    for port in "${ports[@]}"; do
        is_valid_port "$port" || return 1
    done

    return 0
}
```

Validación general:

```bash
validate_config() {
    if ! is_valid_project_name "$CONFIG_PROJECT_NAME"; then
        printf 'Nombre de proyecto inválido: %s\n' \
            "$CONFIG_PROJECT_NAME" >&2
        return 1
    fi

    if ! is_valid_ipv4 "$CONFIG_TARGET"; then
        printf 'Objetivo inválido: %s\n' \
            "$CONFIG_TARGET" >&2
        return 1
    fi

    if ! is_allowed_target "$CONFIG_TARGET"; then
        printf 'Objetivo fuera del alcance: %s\n' \
            "$CONFIG_TARGET" >&2
        return 1
    fi

    if ! validate_port_list "$CONFIG_PORTS"; then
        printf 'Lista de puertos inválida: %s\n' \
            "$CONFIG_PORTS" >&2
        return 1
    fi

    if ! validate_positive_integer \
        "$CONFIG_TIMEOUT_SECONDS" \
        300; then
        printf 'Timeout inválido: %s\n' \
            "$CONFIG_TIMEOUT_SECONDS" >&2
        return 1
    fi

    if ! validate_positive_integer \
        "$CONFIG_DELAY_SECONDS" \
        60; then
        printf 'Pausa inválida: %s\n' \
            "$CONFIG_DELAY_SECONDS" >&2
        return 1
    fi

    if [[ ! "$CONFIG_OUTPUT_DIR" =~ \
        ^[a-zA-Z0-9][a-zA-Z0-9._/-]{0,127}$ ]]; then
        printf 'Ruta de salida inválida: %s\n' \
            "$CONFIG_OUTPUT_DIR" >&2
        return 1
    fi

    local canonical_root
    local canonical_output
    canonical_root="$(realpath -m -- "$PROJECT_ROOT")" || return 1
    canonical_output="$(realpath -m -- "$PROJECT_ROOT/$CONFIG_OUTPUT_DIR")" || return 1

    case "$canonical_output" in
        "$canonical_root"/*) ;;
        *)
            printf 'Ruta de salida fuera del proyecto: %s\n' \
                "$canonical_output" >&2
            return 1
            ;;
    esac

    return 0
}
```

#### Separación entre configuración y autorización

La configuración puede solicitar un objetivo, pero no debe definir por sí misma el alcance autorizado.

Esta práctica es insegura:

```text
ALLOWED_TARGETS=8.8.8.8,192.168.56.101
```

Si el operador puede modificar libremente el archivo, también podría ampliar el alcance.

La lista autorizada debe provenir de una fuente protegida:

```bash
readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
)
```

Otra opción consiste en utilizar un archivo de alcance separado, protegido mediante permisos y verificación de integridad.

Las reglas de compromiso deben definir los activos incluidos, las restricciones y los procedimientos de la evaluación. La configuración operativa de un script no reemplaza esa autorización. ([NIST][cap06-ref2])

#### Script modular integrado

Archivo `bin/secretbash`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly SCRIPT_DIR="$(
    cd -- "$(dirname -- "${BASH_SOURCE[0]}")" &&
        pwd -P
)"

readonly PROJECT_ROOT="$(
    cd -- "$SCRIPT_DIR/.." &&
        pwd -P
)"

readonly LIB_DIR="$PROJECT_ROOT/lib"
readonly CONFIG_FILE="$PROJECT_ROOT/config/audit.conf"

readonly -a ALLOWED_TARGETS=(
    "192.168.56.101"
    "192.168.56.102"
)

load_library() {
    local library_file="$1"

    [[ -f "$library_file" ]] || {
        printf 'Biblioteca inexistente: %s\n' \
            "$library_file" >&2
        return 1
    }

    [[ -r "$library_file" ]] || {
        printf 'Biblioteca no legible: %s\n' \
            "$library_file" >&2
        return 1
    }

    local permissions
    local mode
    permissions="$(stat -c '%a' -- "$library_file")" || return 1
    mode=$((8#$permissions))
    if (( (mode & 0022) != 0 )); then
        printf 'Permisos inseguros: %s\n' "$library_file" >&2
        return 1
    fi

    source "$library_file"
}

load_library "$LIB_DIR/logging.sh"
load_library "$LIB_DIR/validation.sh"
load_library "$LIB_DIR/network.sh"

CONFIG_PROJECT_NAME=""
CONFIG_TARGET=""
CONFIG_PORTS=""
CONFIG_TIMEOUT_SECONDS=""
CONFIG_DELAY_SECONDS=""
CONFIG_OUTPUT_DIR=""

is_allowed_target() {
    local candidate="$1"
    local allowed

    for allowed in "${ALLOWED_TARGETS[@]}"; do
        [[ "$candidate" == "$allowed" ]] &&
            return 0
    done

    return 1
}

load_config() {
    local config_file="$1"
    local line=""
    local key=""
    local value=""
    local line_number=0

    [[ -f "$config_file" ]] || return 1

    while IFS= read -r line || [[ -n "$line" ]]; do
        (( ++line_number ))

        [[ -z "$line" ]] && continue
        [[ "$line" == \#* ]] && continue

        [[ "$line" == *=* ]] || {
            log_error \
                "configuración inválida línea=$line_number"
            return 1
        }

        key="${line%%=*}"
        value="${line#*=}"

        case "$key" in
            PROJECT_NAME)
                CONFIG_PROJECT_NAME="$value"
                ;;
            TARGET)
                CONFIG_TARGET="$value"
                ;;
            PORTS)
                CONFIG_PORTS="$value"
                ;;
            TIMEOUT_SECONDS)
                CONFIG_TIMEOUT_SECONDS="$value"
                ;;
            DELAY_SECONDS)
                CONFIG_DELAY_SECONDS="$value"
                ;;
            OUTPUT_DIR)
                CONFIG_OUTPUT_DIR="$value"
                ;;
            *)
                log_error \
                    "clave desconocida=$key línea=$line_number"
                return 1
                ;;
        esac
    done <"$config_file"
}

validate_config() {
    is_valid_project_name "$CONFIG_PROJECT_NAME" ||
        return 1

    is_valid_ipv4 "$CONFIG_TARGET" ||
        return 1

    is_allowed_target "$CONFIG_TARGET" ||
        return 1

    validate_port_list "$CONFIG_PORTS" ||
        return 1

    validate_positive_integer \
        "$CONFIG_TIMEOUT_SECONDS" \
        300 ||
        return 1

    validate_positive_integer \
        "$CONFIG_DELAY_SECONDS" \
        60 ||
        return 1

    [[ "$CONFIG_OUTPUT_DIR" =~ \
        ^[A-Za-z0-9][A-Za-z0-9._/-]{0,127}$ ]] ||
        return 1

    local canonical_root
    local canonical_output
    canonical_root="$(realpath -m -- "$PROJECT_ROOT")" || return 1
    canonical_output="$(realpath -m -- "$PROJECT_ROOT/$CONFIG_OUTPUT_DIR")" || return 1
    [[ "$canonical_output" == "$canonical_root"/* ]] || return 1
}

prepare_project() {
    local canonical_root
    local output_root
    local project_dir

    canonical_root="$(realpath -m -- "$PROJECT_ROOT")" || return 1
    output_root="$(realpath -m -- "$PROJECT_ROOT/$CONFIG_OUTPUT_DIR")" || return 1
    [[ "$output_root" == "$canonical_root"/* ]] || return 1

    project_dir="$(realpath -m -- "$output_root/$CONFIG_PROJECT_NAME")" || return 1
    [[ "$project_dir" == "$output_root"/* ]] || return 1

    prepare_directory "$project_dir" || return 1
    printf '%s\n' "$project_dir"
}

main() {
    require_commands \
        bash \
        date \
        ip \
        awk \
        stat ||
        return 1

    load_config "$CONFIG_FILE" || {
        log_error "no se pudo cargar la configuración"
        return 2
    }

    validate_config || {
        log_error "configuración rechazada"
        return 3
    }

    local project_dir
    local interface

    project_dir="$(prepare_project)" || {
        log_error "no se pudo preparar el proyecto"
        return 4
    }

    interface="$(get_route_interface "$CONFIG_TARGET")" ||
        interface="no determinada"

    {
        printf 'Proyecto: %s\n' "$CONFIG_PROJECT_NAME"
        printf 'Objetivo: %s\n' "$CONFIG_TARGET"
        printf 'Puertos: %s\n' "$CONFIG_PORTS"
        printf 'Timeout: %s\n' "$CONFIG_TIMEOUT_SECONDS"
        printf 'Pausa: %s\n' "$CONFIG_DELAY_SECONDS"
        printf 'Interfaz: %s\n' "$interface"
        printf 'Fecha: %s\n' "$(date -Is)"
    } >"$project_dir/configuracion_validada.txt"

    log_info \
        "proyecto=$CONFIG_PROJECT_NAME" \
        "objetivo=$CONFIG_TARGET" \
        "estado=preparado"

    printf 'Proyecto preparado: %s\n' "$project_dir"
}

main "$@"
```

El programa principal no contiene todas las implementaciones. Coordina funciones proporcionadas por bibliotecas especializadas y utiliza un archivo externo únicamente como fuente de datos.

Esta separación permite:

* Probar validaciones sin ejecutar módulos de red.
* Reutilizar el sistema de logging.
* Sustituir el formato del informe.
* Revisar la lista autorizada por separado.
* Modificar parámetros operativos sin alterar el código.
* Identificar con precisión qué componente produjo un error.

Las funciones deben poseer una responsabilidad concreta, recibir sus dependencias mediante parámetros y comunicar sus resultados de forma predecible. Los códigos de retorno representan estados; la salida estándar transporta datos; `stderr` contiene diagnósticos. Las bibliotecas cargadas mediante `source` deben considerarse código ejecutable, mientras que la configuración externa debe analizarse como información no confiable.

### Referencias y fuentes

1. GNU Project. *Bash Reference Manual*. Documentación oficial sobre funciones, parámetros posicionales, variables locales, `return`, `source`, `printf` y códigos de salida. ([GNU][cap06-ref1])

2. Michael Kerrisk. *bash(1) — Linux Manual Page*. Referencia técnica sobre funciones, alcance de variables, `BASH_SOURCE`, `FUNCNAME`, `return` y comandos internos de Bash. ([Man7][cap06-ref3])

3. The Open Group. *POSIX Shell Command Language*. Especificación del lenguaje de shell, la utilidad punto, parámetros, estados de salida y ejecución dentro del entorno actual.

4. National Institute of Standards and Technology. *NIST SP 800-115: Technical Guide to Information Security Testing and Assessment*. Guía para planificar evaluaciones de seguridad, definir reglas de compromiso, documentar el alcance y mantener control sobre las actividades técnicas. ([NIST][cap06-ref2])

[cap06-ref1]: https://www.gnu.org/s/bash/manual/bash.pdf "Bash Reference Manual"
[cap06-ref2]: https://www.nist.gov/publications/technical-guide-information-security-testing-and-assessment "Technical Guide to Information Security Testing and Assessment | NIST"
[cap06-ref3]: https://www.man7.org/linux/man-pages/man1/bash.1.html "bash(1) - Linux manual page"

---

## Capítulo 7. Archivos, texto y evidencias {#capitulo-7}

La automatización de tareas de seguridad no termina con la ejecución de una herramienta. Sus resultados deben almacenarse de manera ordenada, transformarse en información útil y conservarse sin modificaciones accidentales. Bash proporciona redirecciones, descriptores de archivo, sustitución de parámetros y control de permisos, mientras que las utilidades GNU permiten filtrar, normalizar, resumir y verificar grandes cantidades de datos.

En Kali Linux, estas capacidades pueden emplearse para organizar resultados obtenidos dentro de un laboratorio o una evaluación autorizada. Cada archivo generado debe asociarse con un objetivo, una fecha, una herramienta y una acción concreta. Una estructura coherente facilita la auditoría posterior y reduce el riesgo de confundir archivos pertenecientes a ejecuciones diferentes.

### 7.1 Lectura y escritura de archivos {#sec-7-1}

Bash trabaja con tres flujos estándar:

* Entrada estándar: descriptor `0`.
* Salida estándar: descriptor `1`.
* Salida de error: descriptor `2`.

Las redirecciones permiten conectar estos flujos con archivos, comandos o dispositivos. El operador `>` crea o reemplaza un archivo, mientras que `>>` agrega información al final. Los operadores `2>` y `2>>` actúan sobre la salida de error. También es posible combinar ambos flujos mediante `2>&1`. Bash procesa estas redirecciones de izquierda a derecha, por lo que su orden puede modificar el resultado. ([GNU][cap07-ref1])

```bash
#!/usr/bin/env bash

printf '%s\n' "Resultado correcto" > salida.txt
printf '%s\n' "Nueva línea" >> salida.txt

comando_autorizado > resultado.log 2> errores.log

comando_autorizado > ejecucion_completa.log 2>&1
```

El siguiente ejemplo crea una estructura de trabajo para almacenar evidencias sin reutilizar directorios anteriores:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly BASE_DIR="${HOME}/evidencias"
readonly CASO="${1:-laboratorio}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly DIRECTORIO="${BASE_DIR}/${CASO}_${FECHA}"

if [[ ! "$CASO" =~ ^[a-zA-Z0-9._-]+$ ]]; then
    printf 'Nombre de caso no válido\n' >&2
    exit 1
fi

mkdir -p -- "$DIRECTORIO"/{originales,procesados,logs,manifiestos}

printf '%s\n' "$DIRECTORIO"
```

La opción `umask 077` hace que los nuevos archivos y directorios sean accesibles únicamente para su propietario, salvo que posteriormente se cambien sus permisos. El uso de comillas dobles alrededor de las variables evita que los espacios o caracteres especiales presentes en las rutas se interpreten como separadores o expansiones del shell. Las reglas de quoting y expansión de parámetros forman parte de los mecanismos básicos de Bash. ([GNU][cap07-ref2])

Para impedir que una redirección sobrescriba un archivo existente puede activarse la opción `noclobber`:

```bash
#!/usr/bin/env bash

set -o noclobber

archivo="evidencia.txt"

if ! printf '%s\n' "Primera captura" > "$archivo"; then
    printf 'El archivo ya existe: %s\n' "$archivo" >&2
    exit 1
fi
```

Con `noclobber`, una redirección realizada con `>` falla cuando el archivo ya existe. El operador `>|` puede forzar el reemplazo, por lo que no debería utilizarse sobre evidencia original salvo que exista una justificación documentada. ([GNU][cap07-ref3])

Otra estrategia consiste en validar explícitamente la existencia del archivo:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

destino="${1:?Debe indicar un archivo de destino}"

if [[ -e "$destino" ]]; then
    printf 'Se rechazó la escritura: el archivo ya existe\n' >&2
    exit 1
fi

printf '%s\n' "Contenido controlado" > "$destino"
chmod 600 -- "$destino"
```

Para leer archivos línea por línea se utiliza habitualmente `read`. Las opciones `IFS=` y `-r` evitan la eliminación de espacios iniciales y la interpretación de barras invertidas:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

archivo="${1:?Debe indicar un archivo}"

if [[ ! -f "$archivo" ]]; then
    printf 'No es un archivo regular: %s\n' "$archivo" >&2
    exit 1
fi

numero=0

while IFS= read -r linea || [[ -n "$linea" ]]; do
    ((numero += 1))
    printf '%05d\t%s\n' "$numero" "$linea"
done < "$archivo"
```

La condición adicional `[[ -n "$linea" ]]` permite procesar una última línea que no termine con un carácter de nueva línea.

Para capturar simultáneamente la salida en pantalla y en un archivo puede utilizarse `tee`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

log="logs/proceso_$(date -u '+%Y%m%dT%H%M%SZ').log"

mkdir -p -- "$(dirname -- "$log")"

{
    printf 'Inicio: %s\n' "$(date -u --iso-8601=seconds)"
    printf 'Usuario: %s\n' "$(id -un)"
    printf 'Equipo: %s\n' "$(hostname)"
    printf 'Kernel: %s\n' "$(uname -r)"
} | tee -- "$log"
```

Cuando se requiere agregar información sin eliminar el contenido anterior se emplea `tee -a`:

```bash
printf 'Fin: %s\n' "$(date -u --iso-8601=seconds)" |
    tee -a -- "$log"
```

La escritura atómica reduce la posibilidad de dejar archivos incompletos. El contenido se genera primero en un archivo temporal y luego se mueve al destino definitivo:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

destino="${1:?Debe indicar el archivo de salida}"
directorio="$(dirname -- "$destino")"

mkdir -p -- "$directorio"

temporal="$(mktemp --tmpdir="$directorio" '.temporal.XXXXXX')"

limpiar() {
    rm -f -- "$temporal"
}

trap limpiar EXIT

{
    printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
    printf 'usuario=%s\n' "$(id -un)"
    printf 'equipo=%s\n' "$(hostname)"
} > "$temporal"

chmod 600 -- "$temporal"
mv -n -- "$temporal" "$destino"

trap - EXIT
```

La opción `mv -n` evita reemplazar un destino existente. El archivo temporal debe crearse dentro del mismo sistema de archivos que el destino para que el movimiento final pueda realizarse como una operación de renombrado.

También es posible abrir descriptores personalizados. Esto resulta útil cuando un script escribe distintos tipos de información en archivos separados:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

mkdir -p logs

exec 3>> logs/actividad.log
exec 4>> logs/errores.log

printf '[%s] Inicio del proceso\n' \
    "$(date -u --iso-8601=seconds)" >&3

if [[ ! -r /etc/os-release ]]; then
    printf '[%s] No se pudo leer /etc/os-release\n' \
        "$(date -u --iso-8601=seconds)" >&4
    exit 1
fi

cat /etc/os-release >&3

exec 3>&-
exec 4>&-
```

Los descriptores adicionales permiten separar la salida operativa de la información presentada al usuario. Bash admite la apertura, duplicación, movimiento y cierre de descriptores mediante sus mecanismos de redirección. ([GNU][cap07-ref1])

### 7.2 Procesamiento con grep y sed {#sec-7-2}

`grep` busca líneas que coincidan con un patrón. Puede trabajar con expresiones regulares básicas, extendidas o compatibles con Perl, según las opciones utilizadas. Las expresiones regulares no deben confundirse con los patrones de expansión de nombres de archivo empleados por el shell. ([GNU][cap07-ref4])

Algunas opciones frecuentes son:

```text
-E    Expresiones regulares extendidas
-P    Expresiones regulares compatibles con Perl
-F    Interpretación literal del patrón
-i    Ignorar mayúsculas y minúsculas
-v    Mostrar líneas que no coinciden
-o    Mostrar únicamente la parte coincidente
-n    Agregar el número de línea
-r    Buscar recursivamente
-c    Contar líneas coincidentes
-q    No producir salida; usar solo el código de retorno
```

Para buscar mensajes relevantes en un archivo de registro:

```bash
grep -Ein 'error|warning|critical|failed|denied' ejecucion.log
```

Para excluir líneas vacías y comentarios:

```bash
grep -Ev '^[[:space:]]*(#|$)' configuracion.conf
```

Las clases como `[[:space:]]`, `[[:digit:]]` y `[[:alpha:]]` representan categorías de caracteres y suelen ser preferibles a expresiones dependientes de una distribución específica del teclado. GNU `grep` documenta estas clases dentro de sus expresiones entre corchetes. ([GNU][cap07-ref5])

El siguiente patrón extrae cadenas con apariencia de dirección IPv4:

```bash
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' resultados.txt |
    sort -u
```

Este patrón localiza candidatos, pero no verifica que cada octeto esté entre `0` y `255`. Cuando sea necesaria una validación estricta puede combinarse Bash con Python:

```python
#!/usr/bin/env python3

import ipaddress
import re
import sys
from pathlib import Path

PATRON = re.compile(r"(?<![\d.])(?:\d{1,3}\.){3}\d{1,3}(?![\d.])")

if len(sys.argv) != 2:
    raise SystemExit(f"Uso: {sys.argv[0]} ARCHIVO")

ruta = Path(sys.argv[1])

if not ruta.is_file():
    raise SystemExit(f"No es un archivo regular: {ruta}")

direcciones = set()

with ruta.open("r", encoding="utf-8", errors="replace") as archivo:
    for linea in archivo:
        for candidato in PATRON.findall(linea):
            try:
                direcciones.add(str(ipaddress.ip_address(candidato)))
            except ValueError:
                pass

for direccion in sorted(
    direcciones,
    key=lambda valor: int(ipaddress.ip_address(valor))
):
    print(direccion)
```

Para extraer números de puerto seguidos por un protocolo:

```bash
grep -Eo '\b[0-9]{1,5}/(tcp|udp)\b' resultados.txt |
    sort -t/ -k2,2 -k1,1n -u
```

La coincidencia únicamente identifica cadenas compatibles con el formato esperado. Si los datos se utilizarán como entrada de otro proceso, deben validarse los límites numéricos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

grep -Eo '\b[0-9]{1,5}/(tcp|udp)\b' resultados.txt |
while IFS=/ read -r puerto protocolo; do
    if (( puerto >= 1 && puerto <= 65535 )); then
        printf '%s\t%s\n' "$protocolo" "$puerto"
    fi
done |
sort -k1,1 -k2,2n -u
```

`grep -F` resulta apropiado cuando el patrón debe interpretarse literalmente:

```bash
patron='[ERROR] conexión rechazada'

grep -Fn -- "$patron" aplicacion.log
```

El separador `--` indica el final de las opciones y evita que un patrón o nombre de archivo iniciado con un guion sea interpretado como una opción.

Los códigos de salida de `grep` permiten utilizarlo dentro de condiciones:

```bash
#!/usr/bin/env bash

if grep -Fq 'Integridad: CORRECTA' verificacion.log; then
    printf 'La verificación fue satisfactoria\n'
else
    printf 'No se encontró una verificación satisfactoria\n' >&2
fi
```

`sed` es un editor de flujo. Lee datos, ejecuta instrucciones sobre las líneas seleccionadas y envía el resultado a la salida estándar. El archivo original no se modifica mientras no se solicite una edición directa. Un uso básico consiste en sustituir una expresión por otra. ([GNU][cap07-ref6])

```bash
sed 's/ERROR/ALERTA/' entrada.txt
```

La bandera `g` reemplaza todas las coincidencias de cada línea:

```bash
sed 's/[[:space:]]\+/ /g' entrada.txt
```

Para eliminar espacios iniciales y finales:

```bash
sed \
    -e 's/^[[:space:]]*//' \
    -e 's/[[:space:]]*$//' \
    entrada.txt
```

Para descartar líneas vacías:

```bash
sed '/^[[:space:]]*$/d' entrada.txt
```

Para eliminar secuencias de retorno de carro procedentes de archivos con terminaciones de línea de Windows:

```bash
sed 's/\r$//' archivo_windows.txt > archivo_linux.txt
```

La edición directa con `sed -i` debe emplearse con precaución sobre resultados originales. Es preferible producir un nuevo archivo:

```bash
sed \
    -e 's/\r$//' \
    -e 's/[[:space:]]\+$//' \
    originales/captura.txt \
    > procesados/captura_normalizada.txt
```

Si resulta imprescindible editar un archivo, puede crearse una copia de respaldo:

```bash
sed -i.respaldo 's/\r$//' archivo.txt
```

El siguiente script combina `grep` y `sed` para extraer eventos relevantes de un registro:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

entrada="${1:?Debe indicar el archivo de entrada}"
salida="${2:?Debe indicar el archivo de salida}"

if [[ ! -f "$entrada" ]]; then
    printf 'Archivo inexistente: %s\n' "$entrada" >&2
    exit 1
fi

if [[ -e "$salida" ]]; then
    printf 'El destino ya existe: %s\n' "$salida" >&2
    exit 1
fi

grep -Ein \
    'error|warning|critical|failed|denied|timeout|refused' \
    "$entrada" |
sed \
    -e 's/\r$//' \
    -e 's/[[:space:]]\+/ /g' \
    -e 's/[[:space:]]*$//' \
    > "$salida"

chmod 600 -- "$salida"
```

La salida procesada no reemplaza al archivo original. Debe conservarse junto con información que indique qué transformación se realizó, con qué comando y en qué momento.

### 7.3 Análisis con awk y cut {#sec-7-3}

`awk` procesa la entrada como una secuencia de registros. Por defecto, cada línea es un registro y cada registro se divide en campos. El registro completo se representa mediante `$0`, los campos individuales mediante `$1`, `$2` y sucesivos, y `NF` contiene la cantidad de campos del registro actual. ([GNU][cap07-ref7])

Supóngase el siguiente archivo separado por tabulaciones:

```text
host	protocolo	puerto	estado	servicio
192.168.56.10	tcp	22	abierto	ssh
192.168.56.10	tcp	80	abierto	http
192.168.56.20	tcp	443	abierto	https
192.168.56.20	udp	53	abierto	domain
192.168.56.30	tcp	3306	cerrado	mysql
```

Para mostrar el host, el puerto y el servicio:

```bash
awk -F '\t' 'NR > 1 {print $1, $3, $5}' resultados.tsv
```

`NR` representa el número total del registro procesado. La condición `NR > 1` omite el encabezado.

Para establecer un separador de salida:

```bash
awk -F '\t' '
BEGIN {
    OFS = "\t"
}
NR > 1 {
    print $1, $3 "/" $2, $4, $5
}
' resultados.tsv
```

Para mostrar únicamente puertos abiertos:

```bash
awk -F '\t' '$4 == "abierto" {print $1, $2, $3, $5}' resultados.tsv
```

Para contar servicios:

```bash
awk -F '\t' '
NR > 1 && $4 == "abierto" {
    cantidad[$5]++
}
END {
    for (servicio in cantidad) {
        print servicio, cantidad[servicio]
    }
}
' resultados.tsv |
sort -k2,2nr -k1,1
```

Para contar puertos abiertos por host:

```bash
awk -F '\t' '
NR > 1 && $4 == "abierto" {
    abiertos[$1]++
}
END {
    for (host in abiertos) {
        print host, abiertos[host]
    }
}
' resultados.tsv |
sort -k2,2nr
```

Para generar un resumen estructurado:

```bash
awk -F '\t' '
BEGIN {
    OFS = "\t"
    print "host", "puertos_abiertos"
}
NR > 1 && $4 == "abierto" {
    if (lista[$1] == "") {
        lista[$1] = $3 "/" $2
    } else {
        lista[$1] = lista[$1] "," $3 "/" $2
    }
}
END {
    for (host in lista) {
        print host, lista[host]
    }
}
' resultados.tsv |
sort -t $'\t' -k1,1
```

`awk` también puede realizar estadísticas numéricas:

```bash
awk -F '\t' '
NR > 1 {
    total++
    estados[$4]++
}
END {
    print "Registros:", total

    for (estado in estados) {
        porcentaje = total ? estados[estado] * 100 / total : 0
        printf "%-12s %5d %6.2f%%\n",
               estado,
               estados[estado],
               porcentaje
    }
}
' resultados.tsv
```

Para validar el número de campos antes de procesar una línea:

```bash
awk -F '\t' '
NR == 1 {
    next
}
NF != 5 {
    print "Línea inválida:", NR > "/dev/stderr"
    errores++
    next
}
{
    print
}
END {
    if (errores > 0) {
        exit 1
    }
}
' resultados.tsv
```

La redirección hacia `/dev/stderr` permite separar los mensajes de error de los datos válidos.

`cut` es apropiado para extraer columnas sencillas cuando el formato es estable. Para obtener la primera y la tercera columna de un archivo TSV:

```bash
cut -f1,3 resultados.tsv
```

Para utilizar otro delimitador:

```bash
cut -d ':' -f1 /etc/passwd
```

Para extraer el nombre del servicio desde la quinta columna y eliminar duplicados:

```bash
tail -n +2 resultados.tsv |
cut -f5 |
sort -u
```

`cut` no interpreta estructuras complejas ni expresiones regulares. Si un delimitador puede aparecer dentro de los valores, debe utilizarse un formato más robusto o una herramienta capaz de comprenderlo. Los archivos CSV con valores entrecomillados, comas internas o saltos de línea no deben procesarse como si cada coma fuera siempre un separador simple.

El siguiente script produce un informe a partir de un archivo tabulado:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

entrada="${1:?Debe indicar un archivo TSV}"
salida="${2:?Debe indicar el informe de salida}"

if [[ ! -f "$entrada" ]]; then
    printf 'No existe el archivo: %s\n' "$entrada" >&2
    exit 1
fi

if [[ -e "$salida" ]]; then
    printf 'El informe ya existe: %s\n' "$salida" >&2
    exit 1
fi

awk -F '\t' '
BEGIN {
    OFS = "\t"
}
NR == 1 {
    next
}
NF != 5 {
    invalidas++
    next
}
{
    total++
    por_estado[$4]++

    if ($4 == "abierto") {
        abiertos++
        por_host[$1]++
        por_servicio[$5]++
    }
}
END {
    print "RESUMEN GENERAL"
    print "registros", total
    print "abiertos", abiertos
    print "lineas_invalidas", invalidas
    print ""

    print "ESTADOS"
    for (estado in por_estado) {
        print estado, por_estado[estado]
    }
    print ""

    print "PUERTOS ABIERTOS POR HOST"
    for (host in por_host) {
        print host, por_host[host]
    }
    print ""

    print "SERVICIOS ABIERTOS"
    for (servicio in por_servicio) {
        print servicio, por_servicio[servicio]
    }
}
' "$entrada" > "$salida"

chmod 600 -- "$salida"
```

Los resultados de `awk`, `cut`, `grep` y `sed` pueden conectarse mediante tuberías, pero una cadena demasiado extensa puede dificultar la auditoría. En procesos destinados a conservar evidencias conviene dividir las etapas, registrar cada comando y generar archivos intermedios cuando sea necesario.

### 7.4 Integridad mediante hashes {#sec-7-4}

Un hash criptográfico transforma un contenido de tamaño variable en un resumen de longitud fija. SHA-256 pertenece a la familia SHA-2 y produce un resultado de 256 bits. GNU Coreutils proporciona `sha256sum` para calcular y comprobar estos resúmenes. ([GNU][cap07-ref8])

El estándar FIPS 180-4 del NIST especifica la familia Secure Hash Standard, que incluye SHA-224, SHA-256, SHA-384 y SHA-512. ([NIST Seguridad Informática][cap07-ref9])

Para calcular el hash de un archivo:

```bash
sha256sum evidencia.bin
```

La salida presenta el resumen seguido del nombre del archivo:

```text
7f83b1657ff1fc53b92dc18148a1d65dfa13514e5f8d4c47f326c7e5d8f9d4a1  evidencia.bin
```

Para crear un archivo de comprobación:

```bash
sha256sum evidencia.bin > evidencia.bin.sha256
```

Para verificarlo posteriormente:

```bash
sha256sum --check evidencia.bin.sha256
```

Un hash permite detectar cambios respecto del valor registrado, pero no demuestra por sí solo quién creó el archivo, cuándo fue obtenido ni si el contenido era auténtico antes de calcular el resumen. La trazabilidad requiere combinar hashes con registros de adquisición, fechas, responsables, rutas, herramientas y controles de acceso.

El siguiente script genera hashes para todos los archivos regulares de un directorio:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

directorio="${1:?Debe indicar un directorio}"
manifiesto="${2:?Debe indicar el manifiesto de salida}"

if [[ ! -d "$directorio" ]]; then
    printf 'No es un directorio: %s\n' "$directorio" >&2
    exit 1
fi

if [[ -e "$manifiesto" ]]; then
    printf 'El manifiesto ya existe: %s\n' "$manifiesto" >&2
    exit 1
fi

directorio="$(realpath -- "$directorio")"
manifiesto_absoluto="$(realpath -m -- "$manifiesto")"

temporal="$(mktemp)"
trap 'rm -f -- "$temporal"' EXIT

while IFS= read -r -d '' archivo; do
    archivo_absoluto="$(realpath -- "$archivo")"

    if [[ "$archivo_absoluto" == "$manifiesto_absoluto" ]]; then
        continue
    fi

    sha256sum -- "$archivo"
done < <(
    find "$directorio" \
        -type f \
        -print0 |
    sort -z
) > "$temporal"

chmod 600 -- "$temporal"
mv -n -- "$temporal" "$manifiesto"

trap - EXIT
```

La utilización de `find -print0`, `read -d ''` y `sort -z` permite procesar nombres que contengan espacios, tabulaciones u otros caracteres especiales sin dividirlos incorrectamente.

El manifiesto puede verificarse desde el directorio utilizado al generarlo:

```bash
sha256sum --check manifiesto.sha256
```

Cuando el manifiesto contiene rutas absolutas, la verificación puede realizarse desde cualquier directorio. Cuando contiene rutas relativas, debe conservarse la misma estructura de rutas.

Un manifiesto más completo puede registrar la fecha, el tamaño, los permisos y el hash. El formato JSON Lines permite almacenar un objeto JSON independiente por archivo:

```python
#!/usr/bin/env python3

import hashlib
import json
import os
import stat
import sys
from datetime import datetime, timezone
from pathlib import Path

BLOQUE = 1024 * 1024


def sha256_archivo(ruta: Path) -> str:
    resumen = hashlib.sha256()

    with ruta.open("rb") as archivo:
        while bloque := archivo.read(BLOQUE):
            resumen.update(bloque)

    return resumen.hexdigest()


def fecha_iso(timestamp: float) -> str:
    return datetime.fromtimestamp(
        timestamp,
        tz=timezone.utc
    ).isoformat()


def main() -> int:
    if len(sys.argv) != 3:
        print(
            f"Uso: {sys.argv[0]} DIRECTORIO MANIFIESTO",
            file=sys.stderr
        )
        return 2

    raiz = Path(sys.argv[1]).resolve()
    manifiesto = Path(sys.argv[2]).resolve()

    if not raiz.is_dir():
        print(f"No es un directorio: {raiz}", file=sys.stderr)
        return 1

    if manifiesto.exists():
        print(
            f"El manifiesto ya existe: {manifiesto}",
            file=sys.stderr
        )
        return 1

    rutas = sorted(
        ruta
        for ruta in raiz.rglob("*")
        if ruta.is_file() and ruta.resolve() != manifiesto
    )

    descriptor = os.open(
        manifiesto,
        os.O_WRONLY | os.O_CREAT | os.O_EXCL,
        0o600
    )

    with os.fdopen(descriptor, "w", encoding="utf-8") as salida:
        for ruta in rutas:
            datos = ruta.stat()

            registro = {
                "ruta": str(ruta),
                "ruta_relativa": str(ruta.relative_to(raiz)),
                "tamano": datos.st_size,
                "permisos": stat.filemode(datos.st_mode),
                "modificado_utc": fecha_iso(datos.st_mtime),
                "sha256": sha256_archivo(ruta),
            }

            salida.write(
                json.dumps(
                    registro,
                    ensure_ascii=False,
                    sort_keys=True
                )
                + "\n"
            )

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

El manifiesto puede verificarse con otro script:

```python
#!/usr/bin/env python3

import hashlib
import json
import sys
from pathlib import Path

BLOQUE = 1024 * 1024


def sha256_archivo(ruta: Path) -> str:
    resumen = hashlib.sha256()

    with ruta.open("rb") as archivo:
        while bloque := archivo.read(BLOQUE):
            resumen.update(bloque)

    return resumen.hexdigest()


def main() -> int:
    if len(sys.argv) != 2:
        print(
            f"Uso: {sys.argv[0]} MANIFIESTO",
            file=sys.stderr
        )
        return 2

    manifiesto = Path(sys.argv[1])

    if not manifiesto.is_file():
        print(
            f"No existe el manifiesto: {manifiesto}",
            file=sys.stderr
        )
        return 1

    errores = 0

    with manifiesto.open(
        "r",
        encoding="utf-8",
        errors="strict"
    ) as archivo:
        for numero, linea in enumerate(archivo, start=1):
            try:
                registro = json.loads(linea)
                ruta = Path(registro["ruta"])
                esperado = registro["sha256"]
            except (
                json.JSONDecodeError,
                KeyError,
                TypeError
            ) as error:
                print(
                    f"Línea {numero}: registro inválido: {error}",
                    file=sys.stderr
                )
                errores += 1
                continue

            if not ruta.is_file():
                print(f"FALTA\t{ruta}")
                errores += 1
                continue

            obtenido = sha256_archivo(ruta)

            if obtenido == esperado:
                print(f"CORRECTO\t{ruta}")
            else:
                print(f"MODIFICADO\t{ruta}")
                errores += 1

    return 1 if errores else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Para proteger un conjunto de evidencias pueden aplicarse permisos de solo lectura después de generar y comprobar sus hashes:

```bash
find originales -type f -exec chmod 400 -- {} +
find originales -type d -exec chmod 500 -- {} +
```

Estos permisos reducen el riesgo de modificaciones accidentales, pero no reemplazan controles externos como almacenamiento de solo lectura, copias independientes, firmas digitales, sellado temporal o procedimientos formales de cadena de custodia.

Un flujo básico de preservación puede implementarse de la siguiente manera:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

caso="${1:-laboratorio}"
origen="${2:?Debe indicar el directorio de origen}"
fecha="$(date -u '+%Y%m%dT%H%M%SZ')"
destino="${HOME}/evidencias/${caso}_${fecha}"

if [[ ! "$caso" =~ ^[a-zA-Z0-9._-]+$ ]]; then
    printf 'Nombre de caso no válido\n' >&2
    exit 1
fi

if [[ ! -d "$origen" ]]; then
    printf 'No existe el directorio de origen\n' >&2
    exit 1
fi

mkdir -p -- "$destino"/{originales,manifiestos,logs}

registro="$destino/logs/adquisicion.log"

{
    printf 'caso=%s\n' "$caso"
    printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
    printf 'usuario=%s\n' "$(id -un)"
    printf 'equipo=%s\n' "$(hostname)"
    printf 'origen=%s\n' "$(realpath -- "$origen")"
    printf 'destino=%s\n' "$destino"
} > "$registro"

cp -a -- "$origen"/. "$destino/originales/"

(
    cd "$destino"
    find originales \
        -type f \
        -print0 |
    sort -z |
    xargs -0 sha256sum \
        > manifiestos/originales.sha256
)

(
    cd "$destino"
    sha256sum --check manifiestos/originales.sha256
) | tee "$destino/logs/verificacion.log"

find "$destino/originales" \
    -type f \
    -exec chmod 400 -- {} +

find "$destino/originales" \
    -type d \
    -exec chmod 500 -- {} +

printf 'Evidencias almacenadas en: %s\n' "$destino"
```

Este procedimiento conserva una copia, genera un manifiesto, verifica los hashes y restringe los permisos. Antes de utilizarlo en un entorno profesional deben definirse reglas específicas sobre adquisición, propiedad, autorización, almacenamiento, cifrado, retención, acceso y eliminación.

### Referencias

1. GNU Project. *Bash Reference Manual*, secciones sobre expansiones, quoting, ejecución de comandos y redirecciones. ([GNU][cap07-ref1])

2. GNU Project. *GNU Grep Manual*, documentación sobre uso, expresiones regulares, clases de caracteres y coincidencia de patrones. ([GNU][cap07-ref10])

3. GNU Project. *GNU sed, a Stream Editor*, documentación sobre sustitución, selección de líneas y procesamiento de flujos de texto. ([GNU][cap07-ref6])

4. GNU Project. *Gawk: Effective AWK Programming*, secciones sobre registros, campos, separadores, entrada y generación de resultados. ([GNU][cap07-ref7])

5. GNU Project. *GNU Coreutils Manual*, documentación de utilidades para archivos, texto y cálculo de resúmenes SHA-2. ([GNU][cap07-ref11])

6. National Institute of Standards and Technology. *FIPS PUB 180-4: Secure Hash Standard*. ([NIST Seguridad Informática][cap07-ref9])

[cap07-ref1]: https://www.gnu.org/software/bash/manual/bash.html "Bash Reference Manual"
[cap07-ref2]: https://www.gnu.org/s/bash/manual/html_node/Shell-Parameter-Expansion.html "Shell Parameter Expansion (Bash Reference Manual)"
[cap07-ref3]: https://www.gnu.org/s/bash/manual/html_node/Redirections.html "Redirections (Bash Reference Manual)"
[cap07-ref4]: https://www.gnu.org/software/grep/manual/html_node/Usage "Usage (GNU Grep 3.12)"
[cap07-ref5]: https://www.gnu.org/software/grep/manual/html_node/Character-Classes-and-Bracket-Expressions.html "Character Classes and Bracket Expressions (GNU Grep 3.12)"
[cap07-ref6]: https://www.gnu.org/software/sed/manual/html_node/Overview.html "Overview (sed, a stream editor)"
[cap07-ref7]: https://www.gnu.org/software/gawk/manual/html_node/Fields.html "Fields (The GNU Awk User’s Guide)"
[cap07-ref8]: https://www.gnu.org/software/coreutils/sha256sum "sha2 utilities (GNU Coreutils 9.10)"
[cap07-ref9]: https://csrc.nist.gov/publications/fips "NIST FIPS publications - Search | CSRC"
[cap07-ref10]: https://www.gnu.org/software/grep/manual/html_node/ "Top (GNU Grep 3.12)"
[cap07-ref11]: https://www.gnu.org/software/coreutils/manual/coreutils.html "GNU Coreutils 9.11"

---

## Capítulo 8. Procesos, señales y control operativo {#capitulo-8}

Un script de auditoría puede iniciar múltiples programas, abrir tuberías, generar archivos temporales y ejecutar tareas que consumen CPU, memoria, red o almacenamiento. Cuando estas operaciones no se controlan correctamente, pueden quedar procesos abandonados, resultados incompletos o recursos bloqueados.

Bash permite administrar el ciclo de vida de los procesos mediante ejecución en segundo plano, identificadores PID, códigos de salida, señales, temporizadores y rutinas de limpieza. El objetivo no consiste solamente en iniciar herramientas, sino en saber cuándo terminan, por qué finalizan y qué recursos deben eliminarse después.

Los ejemplos de este capítulo deben utilizarse exclusivamente sobre sistemas propios o expresamente autorizados.

### 8.1 Procesos en primer y segundo plano {#sec-8-1}

De manera predeterminada, Bash ejecuta un comando en primer plano y espera su finalización antes de continuar con la siguiente instrucción.

```bash
#!/usr/bin/env bash

printf 'Inicio del análisis\n'

sleep 3

printf 'El proceso terminó\n'
```

Mientras `sleep` permanece activo, el script no ejecuta la última instrucción. Este comportamiento secuencial resulta adecuado cuando una etapa depende directamente del resultado de la anterior.

Un comando puede ejecutarse en segundo plano agregando `&` al final:

```bash
#!/usr/bin/env bash

sleep 10 &

printf 'El script continúa\n'
```

Bash devuelve inmediatamente el control al script. El identificador del último proceso iniciado en segundo plano se encuentra en la variable especial `$!`.

```bash
#!/usr/bin/env bash

sleep 10 &
pid_proceso=$!

printf 'Proceso iniciado con PID %s\n' "$pid_proceso"
```

El PID permite supervisar, esperar o enviar señales al proceso.

```bash
#!/usr/bin/env bash

set -u

sleep 5 &
pid=$!

printf 'Esperando al proceso %s\n' "$pid"

wait "$pid"
estado=$?

printf 'Código de salida: %s\n' "$estado"
```

`wait` suspende la ejecución del script hasta que el proceso indicado finaliza. Su propio código de salida corresponde al estado devuelto por el proceso esperado.

Cuando se emplea `set -e`, un `wait` que recibe un estado distinto de cero puede terminar el script antes de que el código sea registrado. Para evitarlo, puede utilizarse dentro de una condición:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

sleep 2 &
pid=$!

if wait "$pid"; then
    printf 'El proceso terminó correctamente\n'
else
    estado=$?
    printf 'El proceso terminó con código %s\n' "$estado" >&2
fi
```

En una terminal interactiva, `jobs` muestra los trabajos administrados por el shell actual:

```bash
sleep 30 &
sleep 40 &

jobs
```

Los trabajos pueden identificarse mediante expresiones como `%1` o `%2`, aunque en scripts resulta más fiable conservar directamente los PID en variables.

#### Ejecución paralela controlada

Varias tareas independientes pueden iniciarse simultáneamente:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

mkdir -p resultados

tarea_1() {
    sleep 3
    printf 'Resultado de la tarea 1\n' > resultados/tarea_1.txt
}

tarea_2() {
    sleep 2
    printf 'Resultado de la tarea 2\n' > resultados/tarea_2.txt
}

tarea_3() {
    sleep 4
    printf 'Resultado de la tarea 3\n' > resultados/tarea_3.txt
}

tarea_1 &
pid_1=$!

tarea_2 &
pid_2=$!

tarea_3 &
pid_3=$!

wait "$pid_1"
wait "$pid_2"
wait "$pid_3"

printf 'Todas las tareas finalizaron\n'
```

El orden de finalización puede ser diferente del orden de inicio. Sin embargo, cada proceso debe ser esperado para evitar que el script finalice mientras todavía existen tareas activas.

Los PID también pueden almacenarse en un array:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

declare -a procesos=()

for duracion in 2 4 6; do
    sleep "$duracion" &
    procesos+=("$!")
done

for pid in "${procesos[@]}"; do
    if wait "$pid"; then
        printf 'PID %s finalizado correctamente\n' "$pid"
    else
        estado=$?
        printf 'PID %s falló con código %s\n' "$pid" "$estado" >&2
    fi
done
```

#### Asociación entre PID y tarea

Cuando se ejecutan varias operaciones, conviene registrar qué función cumple cada proceso:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

declare -A descripcion
declare -a procesos

iniciar_tarea() {
    local nombre="$1"
    local duracion="$2"

    (
        sleep "$duracion"
        printf '%s completada\n' "$nombre"
    ) &

    local pid=$!
    procesos+=("$pid")
    descripcion["$pid"]="$nombre"
}

iniciar_tarea "inventario" 2
iniciar_tarea "clasificacion" 3
iniciar_tarea "informe" 1

for pid in "${procesos[@]}"; do
    nombre="${descripcion[$pid]}"

    if wait "$pid"; then
        printf '[CORRECTO] %s, PID %s\n' "$nombre" "$pid"
    else
        estado=$?
        printf '[ERROR] %s, PID %s, código %s\n' \
            "$nombre" "$pid" "$estado" >&2
    fi
done
```

#### Limitación de procesos simultáneos

Iniciar cientos de tareas en paralelo puede agotar los recursos del sistema. Una estrategia sencilla consiste en imponer un límite de concurrencia:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly MAX_PROCESOS=3

ejecutar_tarea() {
    local numero="$1"

    sleep "$((RANDOM % 4 + 1))"
    printf 'Tarea %s finalizada\n' "$numero"
}

for numero in {1..10}; do
    ejecutar_tarea "$numero" &

    while (( $(jobs -pr | wc -l) >= MAX_PROCESOS )); do
        wait -n
    done
done

wait

printf 'Procesamiento completo\n'
```

`jobs -pr` devuelve los PID de los trabajos activos. `wait -n` espera a que finalice cualquiera de los procesos secundarios pendientes.

En versiones modernas de Bash, `wait -n -p variable` permite conocer qué trabajo terminó:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

declare -A tareas

for numero in 1 2 3; do
    (
        sleep "$numero"
        exit 0
    ) &

    tareas["$!"]="tarea_$numero"
done

while ((${#tareas[@]} > 0)); do
    pid_finalizado=""

    if wait -n -p pid_finalizado; then
        printf '%s terminó correctamente\n' \
            "${tareas[$pid_finalizado]}"
    else
        estado=$?
        printf '%s falló con código %s\n' \
            "${tareas[$pid_finalizado]}" "$estado" >&2
    fi

    unset 'tareas[$pid_finalizado]'
done
```

La disponibilidad de algunas opciones depende de la versión instalada de Bash. Puede comprobarse mediante:

```bash
bash --version
```

#### Grupos de procesos

Un proceso puede iniciar otros procesos. En estos casos, terminar únicamente el PID principal no siempre elimina a sus descendientes. Los grupos de procesos permiten administrar varias tareas relacionadas como una unidad.

El siguiente ejemplo inicia un comando dentro de una sesión independiente mediante `setsid`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

setsid bash -c '
    sleep 60 &
    sleep 60 &
    wait
' &

pid_grupo=$!

printf 'Líder del grupo: %s\n' "$pid_grupo"

sleep 2

kill -TERM -- "-$pid_grupo"
```

El PID negativo utilizado con `kill` representa un grupo de procesos. Esta técnica debe aplicarse con cuidado, verificando que el identificador corresponda realmente al grupo creado por el script.

### 8.2 Señales y trap {#sec-8-2}

Las señales son notificaciones enviadas a un proceso para comunicar eventos. Algunas de las más utilizadas son:

```text
SIGHUP     Recarga, cierre de terminal o desconexión
SIGINT     Interrupción solicitada, normalmente Ctrl+C
SIGQUIT    Terminación con posible volcado de memoria
SIGTERM    Solicitud de terminación ordenada
SIGKILL    Terminación inmediata no interceptable
SIGALRM    Evento asociado con temporización
SIGCHLD    Cambio de estado de un proceso hijo
```

Los nombres y números disponibles pueden consultarse con:

```bash
kill -l
```

`trap` permite ejecutar una instrucción o función cuando el shell recibe determinadas señales o eventos internos.

```bash
#!/usr/bin/env bash

trap 'printf "Interrupción recibida\n"; exit 130' INT

while true; do
    sleep 1
done
```

El código `130` se utiliza habitualmente para representar una finalización causada por `SIGINT`, debido a que corresponde a `128 + 2`.

#### Limpieza al finalizar

El evento `EXIT` se ejecuta cuando el script termina, tanto por finalización normal como por muchas condiciones de error:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

temporal="$(mktemp)"

limpiar() {
    rm -f -- "$temporal"
}

trap limpiar EXIT

printf 'Datos temporales\n' > "$temporal"
cat "$temporal"
```

La función debe ser segura incluso cuando se ejecute después de un error parcial. Por este motivo, las variables utilizadas por la rutina pueden inicializarse con valores vacíos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

directorio_temporal=""
pid_secundario=""

limpiar() {
    local estado=$?

    trap - EXIT INT TERM HUP

    if [[ -n "$pid_secundario" ]] &&
       kill -0 "$pid_secundario" 2>/dev/null; then
        kill -TERM "$pid_secundario" 2>/dev/null || true
        wait "$pid_secundario" 2>/dev/null || true
    fi

    if [[ -n "$directorio_temporal" &&
          -d "$directorio_temporal" ]]; then
        rm -rf -- "$directorio_temporal"
    fi

    exit "$estado"
}

trap limpiar EXIT INT TERM HUP

directorio_temporal="$(mktemp -d)"

sleep 60 &
pid_secundario=$!

wait "$pid_secundario"
```

`kill -0 PID` no envía una señal real. Comprueba si el proceso existe y si el usuario tiene permiso para interactuar con él.

La limpieza desactiva primero los `trap` para evitar recursión. También conserva el código de salida original en una variable local antes de ejecutar otras instrucciones.

#### Diferenciación entre señales

Puede utilizarse una función con argumentos para registrar la causa de terminación:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

directorio_trabajo=""
declare -a procesos=()

registrar() {
    local nivel="$1"
    shift

    printf '[%s] [%s] %s\n' \
        "$(date -u --iso-8601=seconds)" \
        "$nivel" \
        "$*"
}

detener_procesos() {
    local pid

    for pid in "${procesos[@]}"; do
        if kill -0 "$pid" 2>/dev/null; then
            registrar INFO "Enviando SIGTERM al PID $pid"
            kill -TERM "$pid" 2>/dev/null || true
        fi
    done

    for pid in "${procesos[@]}"; do
        wait "$pid" 2>/dev/null || true
    done
}

limpiar_recursos() {
    if [[ -n "$directorio_trabajo" &&
          -d "$directorio_trabajo" ]]; then
        rm -rf -- "$directorio_trabajo"
    fi
}

salir_por_senal() {
    local senal="$1"
    local codigo="$2"

    registrar WARN "Se recibió la señal $senal"

    trap - INT TERM HUP EXIT
    detener_procesos
    limpiar_recursos

    exit "$codigo"
}

finalizar() {
    local estado=$?

    trap - INT TERM HUP EXIT
    detener_procesos
    limpiar_recursos

    exit "$estado"
}

trap 'salir_por_senal SIGINT 130' INT
trap 'salir_por_senal SIGTERM 143' TERM
trap 'salir_por_senal SIGHUP 129' HUP
trap finalizar EXIT

directorio_trabajo="$(mktemp -d)"

sleep 60 &
procesos+=("$!")

sleep 60 &
procesos+=("$!")

for pid in "${procesos[@]}"; do
    wait "$pid"
done
```

#### Captura de errores con ERR

El evento `ERR` se ejecuta cuando una orden falla en determinados contextos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

registrar_error() {
    local estado=$?
    local linea="$1"
    local comando="$2"

    printf 'Error en línea %s: %s, código %s\n' \
        "$linea" "$comando" "$estado" >&2
}

trap 'registrar_error "$LINENO" "$BASH_COMMAND"' ERR

false
```

`set -E` permite que el `trap ERR` sea heredado por funciones, sustituciones de comandos y subshells en más situaciones.

El evento `ERR` no se activa en todos los contextos. Por ejemplo, puede no ejecutarse cuando el comando forma parte de una condición de `if`, una lista controlada por `&&` o `||`, o determinados elementos de una tubería. Por ello, no debe utilizarse como sustituto de una validación explícita.

#### Conservación de resultados parciales

Durante una interrupción puede ser preferible conservar los archivos ya generados y eliminar solamente los recursos temporales:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly BASE_RESULTADOS="${PWD}/resultados"
mkdir -p -- "$BASE_RESULTADOS"

resultado_parcial="$BASE_RESULTADOS/resultado_parcial.txt"
directorio_temporal="$(mktemp -d)"

limpiar() {
    local estado=$?

    trap - EXIT INT TERM

    rm -rf -- "$directorio_temporal"

    if [[ -s "$resultado_parcial" ]]; then
        printf 'Se conservó el resultado parcial: %s\n' \
            "$resultado_parcial" >&2
    fi

    exit "$estado"
}

trap limpiar EXIT INT TERM

for numero in {1..20}; do
    printf 'Registro %s\n' "$numero" >> "$resultado_parcial"
    sleep 1
done
```

Los archivos definitivos y los archivos temporales deben encontrarse en ubicaciones diferentes. De esta manera, una rutina de limpieza puede eliminar recursos descartables sin destruir evidencia válida.

#### Terminación gradual

Una terminación operativa adecuada suele seguir esta secuencia:

1. Enviar `SIGTERM`.
2. Esperar un intervalo razonable.
3. Comprobar si el proceso terminó.
4. Utilizar `SIGKILL` solamente si continúa activo.
5. Ejecutar `wait` para recolectar su estado.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

terminar_proceso() {
    local pid="$1"
    local espera="${2:-5}"
    local segundo

    if ! kill -0 "$pid" 2>/dev/null; then
        return 0
    fi

    kill -TERM "$pid" 2>/dev/null || true

    for ((segundo = 0; segundo < espera; segundo++)); do
        if ! kill -0 "$pid" 2>/dev/null; then
            wait "$pid" 2>/dev/null || true
            return 0
        fi

        sleep 1
    done

    kill -KILL "$pid" 2>/dev/null || true
    wait "$pid" 2>/dev/null || true
}

sleep 300 &
pid=$!

sleep 2

terminar_proceso "$pid" 3
```

`SIGKILL` no puede atraparse ni ignorarse. Su uso impide que el proceso ejecute sus propias rutinas de limpieza, por lo que debe reservarse para situaciones en las que una terminación normal no funciona.

### 8.3 Tiempos máximos de ejecución {#sec-8-3}

Una herramienta puede quedar bloqueada por errores de red, recursos inaccesibles, dispositivos lentos o esperas no previstas. GNU `timeout` ejecuta un comando y lo termina cuando supera un límite definido.

```bash
timeout 10s sleep 30
```

El comando anterior envía una señal al proceso después de diez segundos.

Las unidades admitidas incluyen:

```text
s    segundos
m    minutos
h    horas
d    días
```

El estado de salida habitual de `timeout` cuando se alcanza el límite es `124`.

```bash
#!/usr/bin/env bash

set -u

if timeout 5s sleep 30; then
    printf 'La tarea terminó dentro del tiempo permitido\n'
else
    estado=$?

    if (( estado == 124 )); then
        printf 'La tarea superó el tiempo máximo\n' >&2
    else
        printf 'La tarea falló con código %s\n' "$estado" >&2
    fi
fi
```

El código de salida debe capturarse inmediatamente después del comando. Cualquier instrucción intermedia reemplazará el valor de `$?`.

#### Selección de la señal

Por defecto, `timeout` utiliza `SIGTERM`. Puede especificarse otra señal:

```bash
timeout --signal=INT 30s comando
```

También puede configurarse un período adicional antes de utilizar `SIGKILL`:

```bash
timeout \
    --signal=TERM \
    --kill-after=5s \
    30s \
    comando
```

En este caso, `timeout` envía `SIGTERM` al cumplirse treinta segundos. Si el proceso continúa activo cinco segundos después, envía `SIGKILL`.

#### Registro del motivo de finalización

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly LOG="${PWD}/ejecucion.log"
readonly LIMITE="20s"

registrar() {
    printf '[%s] %s\n' \
        "$(date -u --iso-8601=seconds)" \
        "$*" |
        tee -a -- "$LOG"
}

ejecutar_con_limite() {
    local limite="$1"
    shift

    registrar "Inicio: $*"

    set +e
    timeout \
        --signal=TERM \
        --kill-after=5s \
        "$limite" \
        "$@"
    estado=$?
    set -e

    case "$estado" in
        0)
            registrar "Finalización correcta"
            return 0
            ;;
        124)
            registrar "Tiempo máximo superado: $limite"
            return 124
            ;;
        125)
            registrar "Error interno al ejecutar timeout"
            return 125
            ;;
        126)
            registrar "El comando no puede ejecutarse"
            return 126
            ;;
        127)
            registrar "Comando no encontrado"
            return 127
            ;;
        137)
            registrar "Proceso terminado mediante SIGKILL"
            return 137
            ;;
        *)
            registrar "Finalización con código $estado"
            return "$estado"
            ;;
    esac
}

if ! ejecutar_con_limite 10s sleep 30; then
    estado=$?

    if (( estado == 124 )); then
        registrar "La siguiente etapa fue cancelada"
        exit "$estado"
    fi
fi
```

El uso de `set +e` se limita a la ejecución cuyo código se desea inspeccionar. Después se reactiva `set -e`.

#### Continuación segura

No todos los errores permiten continuar. La decisión depende de si la siguiente etapa requiere el resultado de la operación anterior.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

resultado="resultado.txt"

if timeout 10s bash -c '
    sleep 2
    printf "datos completos\n"
' > "$resultado"; then
    printf 'La recopilación finalizó\n'
else
    estado=$?

    rm -f -- "$resultado"

    case "$estado" in
        124)
            printf 'La recopilación excedió el límite\n' >&2
            ;;
        *)
            printf 'La recopilación falló: %s\n' "$estado" >&2
            ;;
    esac

    exit "$estado"
fi

if [[ ! -s "$resultado" ]]; then
    printf 'El resultado está vacío\n' >&2
    exit 1
fi

printf 'Comenzando análisis posterior\n'
```

El archivo se elimina si la operación falla, porque podría contener datos incompletos. Otra alternativa consiste en escribir primero en un archivo temporal y moverlo al destino definitivo solamente cuando el proceso termina correctamente.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

destino="${PWD}/resultado_final.txt"
temporal="$(mktemp "${PWD}/.resultado.XXXXXX")"

limpiar() {
    rm -f -- "$temporal"
}

trap limpiar EXIT

if timeout 15s bash -c '
    for numero in {1..5}; do
        printf "registro %s\n" "$numero"
        sleep 1
    done
' > "$temporal"; then
    chmod 600 -- "$temporal"
    mv -n -- "$temporal" "$destino"
    trap - EXIT
else
    estado=$?
    printf 'No se generó el archivo definitivo\n' >&2
    exit "$estado"
fi
```

#### Tiempo máximo para una tubería

Cuando se utiliza una tubería, debe decidirse si el límite se aplica solamente al primer comando o al conjunto completo.

```bash
timeout 20s bash -c '
    comando_1 |
    comando_2 |
    comando_3
'
```

El shell adicional ejecuta toda la tubería dentro del ámbito de `timeout`.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

if timeout 10s bash -o pipefail -c '
    printf "uno\ndos\ntres\n" |
    grep -E "uno|tres" |
    sort
'; then
    printf 'Tubería finalizada\n'
else
    estado=$?
    printf 'La tubería falló con código %s\n' "$estado" >&2
fi
```

`bash -o pipefail -c` permite detectar el fallo de cualquier componente de la tubería, en lugar de considerar únicamente el código del último comando.

#### Implementación en Python

Python también permite ejecutar comandos con un límite temporal:

```python
#!/usr/bin/env python3

import subprocess
import sys
from pathlib import Path

LOG = Path("ejecucion_python.log")


def registrar(mensaje: str) -> None:
    with LOG.open("a", encoding="utf-8") as archivo:
        archivo.write(mensaje + "\n")


def ejecutar(comando: list[str], limite: int) -> int:
    registrar(f"Inicio: {comando!r}")

    try:
        resultado = subprocess.run(
            comando,
            check=False,
            capture_output=True,
            text=True,
            timeout=limite,
        )
    except subprocess.TimeoutExpired as error:
        registrar(
            f"Tiempo máximo superado después de {limite} segundos"
        )

        if error.stdout:
            registrar(f"Salida parcial: {error.stdout}")

        if error.stderr:
            registrar(f"Error parcial: {error.stderr}")

        return 124

    registrar(f"Código de salida: {resultado.returncode}")
    registrar(f"Salida estándar: {resultado.stdout}")
    registrar(f"Salida de error: {resultado.stderr}")

    return resultado.returncode


def main() -> int:
    return ejecutar(["sleep", "30"], limite=5)


if __name__ == "__main__":
    raise SystemExit(main())
```

`subprocess.run` espera al proceso, captura sus resultados y lanza `TimeoutExpired` si supera el tiempo establecido. En procesos complejos que generen descendientes puede ser necesario crear una nueva sesión y terminar el grupo completo.

```python
#!/usr/bin/env python3

import os
import signal
import subprocess
import sys
import time


def ejecutar_grupo(comando: list[str], limite: int) -> int:
    proceso = subprocess.Popen(
        comando,
        start_new_session=True,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True,
    )

    try:
        stdout, stderr = proceso.communicate(timeout=limite)
    except subprocess.TimeoutExpired:
        os.killpg(proceso.pid, signal.SIGTERM)

        try:
            stdout, stderr = proceso.communicate(timeout=5)
        except subprocess.TimeoutExpired:
            os.killpg(proceso.pid, signal.SIGKILL)
            stdout, stderr = proceso.communicate()

        print("Tiempo máximo superado", file=sys.stderr)
        print(stdout, end="")
        print(stderr, end="", file=sys.stderr)

        return 124

    print(stdout, end="")
    print(stderr, end="", file=sys.stderr)

    return proceso.returncode


if __name__ == "__main__":
    raise SystemExit(
        ejecutar_grupo(
            [
                "bash",
                "-c",
                "sleep 30 & sleep 30 & wait",
            ],
            limite=5,
        )
    )
```

### 8.4 Archivos temporales seguros {#sec-8-4}

Los archivos temporales se utilizan para almacenar resultados intermedios, intercambiar datos entre procesos o preparar escrituras atómicas. Crear nombres manualmente mediante PID, fecha o valores aleatorios simples puede producir colisiones o permitir ataques mediante enlaces simbólicos.

Una construcción insegura sería:

```bash
archivo="/tmp/resultado_$$.txt"
printf 'datos\n' > "$archivo"
```

Aunque `$$` contiene el PID del shell, el nombre puede predecirse. Otro proceso podría crear previamente ese archivo o reemplazarlo por un enlace hacia una ruta diferente.

`mktemp` crea archivos o directorios con nombres impredecibles y permisos restrictivos.

```bash
archivo_temporal="$(mktemp)"
printf 'Ruta temporal: %s\n' "$archivo_temporal"
```

Para crear un directorio:

```bash
directorio_temporal="$(mktemp -d)"
printf 'Directorio temporal: %s\n' "$directorio_temporal"
```

El recurso debe eliminarse cuando deje de ser necesario:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

temporal="$(mktemp)"

limpiar() {
    rm -f -- "$temporal"
}

trap limpiar EXIT

printf 'contenido temporal\n' > "$temporal"
cat "$temporal"
```

#### Plantillas personalizadas

Puede indicarse una plantilla terminada en varios caracteres `X`:

```bash
mktemp '/tmp/auditoria.XXXXXXXX'
```

Para crear el recurso dentro del directorio actual:

```bash
mktemp './.resultado.XXXXXXXX'
```

Para crear un directorio con una plantilla:

```bash
mktemp -d '/tmp/caso.XXXXXXXX'
```

No debe asumirse que `/tmp` es siempre la única ubicación adecuada. El entorno puede proporcionar la variable `TMPDIR`.

```bash
directorio_temporal="$(
    mktemp -d "${TMPDIR:-/tmp}/auditoria.XXXXXXXX"
)"
```

La expansión `${TMPDIR:-/tmp}` utiliza `/tmp` cuando la variable no existe o está vacía.

#### Validación del directorio temporal

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly BASE_TEMPORAL="${TMPDIR:-/tmp}"

if [[ ! -d "$BASE_TEMPORAL" ]]; then
    printf 'El directorio temporal no existe\n' >&2
    exit 1
fi

if [[ ! -w "$BASE_TEMPORAL" ]]; then
    printf 'El directorio temporal no es escribible\n' >&2
    exit 1
fi

directorio_temporal="$(
    mktemp -d "$BASE_TEMPORAL/auditoria.XXXXXXXX"
)"

printf 'Directorio creado: %s\n' "$directorio_temporal"
```

`umask 077` impide que otros usuarios obtengan permisos sobre los archivos creados posteriormente por el script.

#### Limpieza de directorios

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

directorio_temporal=""

limpiar() {
    local estado=$?

    trap - EXIT INT TERM HUP

    if [[ -n "$directorio_temporal" &&
          -d "$directorio_temporal" ]]; then
        rm -rf -- "$directorio_temporal"
    fi

    exit "$estado"
}

trap limpiar EXIT INT TERM HUP

directorio_temporal="$(
    mktemp -d "${TMPDIR:-/tmp}/proceso.XXXXXXXX"
)"

printf 'dato 1\n' > "$directorio_temporal/entrada.txt"
printf 'dato 2\n' > "$directorio_temporal/salida.txt"

cat "$directorio_temporal"/*.txt
```

Antes de utilizar `rm -rf`, la rutina valida que la variable no esté vacía y que apunte a un directorio existente. También debe evitarse concatenar variables no validadas dentro de comandos destructivos.

#### Separación entre temporales y evidencias

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly RESULTADOS="${PWD}/resultados"
mkdir -p -- "$RESULTADOS"

temporal="$(mktemp -d "${TMPDIR:-/tmp}/analisis.XXXXXXXX")"

limpiar() {
    rm -rf -- "$temporal"
}

trap limpiar EXIT

archivo_intermedio="$temporal/intermedio.txt"
archivo_final="$RESULTADOS/resumen.txt"

printf 'dato bruto\n' > "$archivo_intermedio"

sed 's/bruto/procesado/' \
    "$archivo_intermedio" \
    > "$temporal/resumen.txt"

if [[ -s "$temporal/resumen.txt" ]]; then
    mv -n -- "$temporal/resumen.txt" "$archivo_final"
else
    printf 'No se produjo un resultado válido\n' >&2
    exit 1
fi
```

Los archivos temporales se eliminan, mientras que el resultado validado se mueve a una ruta persistente.

#### Evitar condiciones de carrera

No debe comprobarse primero si un archivo temporal existe para crearlo después:

```bash
nombre="/tmp/archivo_temporal"

if [[ ! -e "$nombre" ]]; then
    printf 'datos\n' > "$nombre"
fi
```

Entre la comprobación y la escritura, otro proceso puede crear o modificar la ruta. `mktemp` realiza la creación del archivo como parte de la misma operación y evita esta ventana.

Para archivos persistentes, Bash puede utilizar `noclobber`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
set -o noclobber

destino="resultado.txt"

if ! printf 'resultado\n' > "$destino"; then
    printf 'El archivo ya existe: %s\n' "$destino" >&2
    exit 1
fi
```

Python proporciona mecanismos equivalentes mediante `tempfile`:

```python
#!/usr/bin/env python3

import tempfile
from pathlib import Path


def main() -> int:
    with tempfile.TemporaryDirectory(
        prefix="auditoria_"
    ) as directorio:
        ruta = Path(directorio)
        temporal = ruta / "datos.txt"

        temporal.write_text(
            "contenido temporal\n",
            encoding="utf-8",
        )

        print(temporal.read_text(encoding="utf-8"), end="")

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

El directorio y su contenido se eliminan automáticamente al salir del bloque `with`.

Para crear un archivo temporal:

```python
#!/usr/bin/env python3

import tempfile


with tempfile.NamedTemporaryFile(
    mode="w+",
    encoding="utf-8",
    prefix="resultado_",
    suffix=".txt",
) as archivo:
    archivo.write("contenido temporal\n")
    archivo.seek(0)

    print(archivo.read(), end="")
```

#### Gestor operativo completo

El siguiente script reúne procesos secundarios, señales, tiempos máximos, directorios temporales y conservación de resultados:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly LIMITE="20s"
readonly BASE_RESULTADOS="${PWD}/resultados"
readonly LOG="$BASE_RESULTADOS/operacion.log"

directorio_temporal=""
declare -a procesos=()

registrar() {
    local nivel="$1"
    shift

    mkdir -p -- "$BASE_RESULTADOS"

    printf '[%s] [%s] %s\n' \
        "$(date -u --iso-8601=seconds)" \
        "$nivel" \
        "$*" |
        tee -a -- "$LOG"
}

detener_procesos() {
    local pid

    for pid in "${procesos[@]}"; do
        if kill -0 "$pid" 2>/dev/null; then
            registrar WARN "Terminando proceso $pid"
            kill -TERM "$pid" 2>/dev/null || true
        fi
    done

    sleep 1

    for pid in "${procesos[@]}"; do
        if kill -0 "$pid" 2>/dev/null; then
            registrar WARN "Forzando proceso $pid"
            kill -KILL "$pid" 2>/dev/null || true
        fi

        wait "$pid" 2>/dev/null || true
    done
}

limpiar() {
    local estado=$?

    trap - EXIT INT TERM HUP

    detener_procesos

    if [[ -n "$directorio_temporal" &&
          -d "$directorio_temporal" ]]; then
        rm -rf -- "$directorio_temporal"
    fi

    registrar INFO "Finalización con código $estado"
    exit "$estado"
}

interrumpir() {
    local senal="$1"
    local codigo="$2"

    registrar WARN "Se recibió $senal"
    exit "$codigo"
}

trap limpiar EXIT
trap 'interrumpir SIGINT 130' INT
trap 'interrumpir SIGTERM 143' TERM
trap 'interrumpir SIGHUP 129' HUP

mkdir -p -- "$BASE_RESULTADOS"

directorio_temporal="$(
    mktemp -d "${TMPDIR:-/tmp}/operacion.XXXXXXXX"
)"

registrar INFO "Directorio temporal creado"

for numero in 1 2 3; do
    (
        timeout \
            --signal=TERM \
            --kill-after=3s \
            "$LIMITE" \
            bash -c '
                numero="$1"
                sleep "$numero"
                printf "tarea_%s completada\n" "$numero"
            ' _ "$numero" \
            > "$directorio_temporal/tarea_$numero.txt"
    ) &

    procesos+=("$!")
    registrar INFO "Tarea $numero iniciada con PID $!"
done

errores=0

for pid in "${procesos[@]}"; do
    if wait "$pid"; then
        registrar INFO "Proceso $pid finalizado"
    else
        estado=$?
        registrar ERROR "Proceso $pid terminó con código $estado"
        errores=$((errores + 1))
    fi
done

procesos=()

if (( errores > 0 )); then
    registrar ERROR "No se publicarán resultados incompletos"
    exit 1
fi

destino="$BASE_RESULTADOS/resultado_$(
    date -u '+%Y%m%dT%H%M%SZ'
)"

mkdir -- "$destino"

for archivo in "$directorio_temporal"/*.txt; do
    mv -n -- "$archivo" "$destino/"
done

sha256sum "$destino"/*.txt \
    > "$destino/manifiesto.sha256"

registrar INFO "Resultados almacenados en $destino"
```

Este esquema permite que el script:

* Limite la duración de cada tarea.
* Registre los PID iniciados.
* Espere la finalización de los procesos.
* Intercepte señales comunes.
* Termine procesos secundarios.
* Elimine recursos temporales.
* Conserve únicamente resultados completos.
* Genere un manifiesto SHA-256 para los archivos publicados.

### Referencias

1. Free Software Foundation. *GNU Bash Reference Manual*. Secciones sobre control de trabajos, parámetros especiales, señales, `trap`, `wait`, listas asíncronas y códigos de salida.

2. Free Software Foundation. *GNU Coreutils Manual*. Secciones dedicadas a `timeout`, `mktemp`, `sleep`, `kill`, `sha256sum`, `mv` y administración de archivos.

3. IEEE y The Open Group. *POSIX.1 Shell Command Language*. Especificaciones sobre ejecución asíncrona, señales, entorno del shell, procesos secundarios y estados de finalización.

4. Kerrisk, Michael. *The Linux Programming Interface*. No Starch Press, 2010. Capítulos sobre procesos, grupos de procesos, sesiones, señales, temporizadores y terminación de procesos.

5. Python Software Foundation. *Python Standard Library*. Documentación de los módulos `subprocess`, `tempfile`, `signal`, `os` y `pathlib`.

6. Shotts, William. *The Linux Command Line*. No Starch Press. Secciones sobre procesos, control de trabajos, señales, redirecciones y scripting con Bash.

---

## Capítulo 9. Automatización del reconocimiento {#capitulo-9}

El reconocimiento inicial permite documentar el entorno desde el cual se realizará una auditoría y recopilar información básica sobre activos expresamente autorizados. En esta fase deben priorizarse consultas pasivas o de bajo impacto, límites de alcance verificables, tiempos máximos y registros reproducibles.

Un script de reconocimiento no debe aceptar objetivos arbitrarios sin validación. Antes de resolver nombres, comprobar conectividad o solicitar metadatos, debe confirmar que cada dirección pertenece al alcance autorizado. También debe registrar la fecha, el método utilizado, el código de salida y los archivos generados.

### 9.1 Información del sistema local {#sec-9-1}

El inventario local permite conocer desde qué equipo, usuario, interfaces y rutas se ejecutó la evaluación. Esta información ayuda a reproducir resultados y detectar errores como utilizar una interfaz incorrecta, una VPN desconectada o un servidor DNS diferente del esperado.

Los comandos más habituales son:

```bash
id
hostname
uname -a
ip -brief link
ip -brief address
ip route
ip -6 route
cat /etc/os-release
cat /etc/resolv.conf
```

La utilidad `ip` permite consultar interfaces, direcciones, rutas y otros objetos de red del sistema Linux. `resolvectl`, cuando está disponible y el sistema utiliza `systemd-resolved`, permite inspeccionar servidores DNS y parámetros de resolución asociados con cada interfaz. ([Man7][cap09-ref1])

El siguiente script genera un inventario local, comprueba dependencias y calcula un hash SHA-256 del informe:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly DIRECTORIO="${PWD}/reconocimiento_local_${FECHA}"
readonly INFORME="${DIRECTORIO}/inventario.txt"
readonly DEPENDENCIAS="${DIRECTORIO}/dependencias.tsv"

declare -a obligatorias=(
    bash
    date
    hostname
    id
    ip
    sha256sum
    uname
)

declare -a opcionales=(
    curl
    dig
    host
    hostnamectl
    nmap
    nslookup
    openssl
    ping
    resolvectl
    timeout
)

registrar_dependencia() {
    local tipo="$1"
    local comando="$2"

    if ruta="$(command -v -- "$comando" 2>/dev/null)"; then
        printf '%s\t%s\tdisponible\t%s\n' \
            "$tipo" "$comando" "$ruta" >> "$DEPENDENCIAS"
        return 0
    fi

    printf '%s\t%s\tno_disponible\t-\n' \
        "$tipo" "$comando" >> "$DEPENDENCIAS"

    [[ "$tipo" != "obligatoria" ]]
}

mkdir -p -- "$DIRECTORIO"
printf 'tipo\tcomando\testado\truta\n' > "$DEPENDENCIAS"

errores=0

for comando in "${obligatorias[@]}"; do
    if ! registrar_dependencia obligatoria "$comando"; then
        errores=$((errores + 1))
    fi
done

for comando in "${opcionales[@]}"; do
    registrar_dependencia opcional "$comando" || true
done

if (( errores > 0 )); then
    printf 'Faltan %d dependencias obligatorias\n' "$errores" >&2
    exit 1
fi

{
    printf 'INVENTARIO DEL ENTORNO\n'
    printf '======================\n\n'

    printf 'Fecha UTC: %s\n' "$(date -u --iso-8601=seconds)"
    printf 'Usuario: %s\n' "$(id -un)"
    printf 'UID y grupos: %s\n' "$(id)"
    printf 'Hostname: %s\n' "$(hostname)"
    printf 'Directorio actual: %s\n' "$PWD"
    printf 'Bash: %s\n' "$BASH_VERSION"
    printf 'Kernel: %s\n' "$(uname -srmo)"
    printf '\n'

    printf 'SISTEMA OPERATIVO\n'
    printf '-----------------\n'

    if [[ -r /etc/os-release ]]; then
        cat /etc/os-release
    else
        printf 'No se encontró /etc/os-release\n'
    fi

    printf '\nHOSTNAMECTL\n'
    printf '-----------\n'

    if command -v hostnamectl >/dev/null 2>&1; then
        hostnamectl 2>&1 || true
    else
        printf 'hostnamectl no está disponible\n'
    fi

    printf '\nINTERFACES\n'
    printf '----------\n'
    ip -brief link
    printf '\n'
    ip -brief address

    printf '\nRUTAS IPv4\n'
    printf '----------\n'
    ip -4 route show table main

    printf '\nRUTAS IPv6\n'
    printf '----------\n'
    ip -6 route show table main

    printf '\nREGLAS DE ENRUTAMIENTO\n'
    printf '----------------------\n'
    ip rule show

    printf '\nCONFIGURACIÓN DNS\n'
    printf '-----------------\n'

    if command -v resolvectl >/dev/null 2>&1; then
        resolvectl status 2>&1 || true
    elif [[ -r /etc/resolv.conf ]]; then
        cat /etc/resolv.conf
    else
        printf 'No fue posible consultar la configuración DNS\n'
    fi

    printf '\nDEPENDENCIAS\n'
    printf '------------\n'
    column -t -s $'\t' "$DEPENDENCIAS" 2>/dev/null ||
        cat "$DEPENDENCIAS"
} > "$INFORME"

sha256sum -- "$INFORME" "$DEPENDENCIAS" \
    > "${DIRECTORIO}/SHA256SUMS"

chmod 600 -- "$DIRECTORIO"/*

printf 'Inventario creado en: %s\n' "$DIRECTORIO"
```

`command -v` permite comprobar si un programa puede ser localizado por el shell antes de utilizarlo. Las dependencias se separan entre obligatorias y opcionales para que el script pueda detenerse únicamente cuando falta una herramienta indispensable.

La información del sistema operativo se obtiene desde `/etc/os-release`, mientras que las interfaces y rutas se consultan mediante `ip`. No deben registrarse variables de entorno completas sin revisión, porque podrían contener tokens, claves, credenciales o rutas sensibles.

Para obtener solamente las rutas utilizadas hacia objetivos concretos puede utilizarse:

```bash
ip route get 192.0.2.10
ip -6 route get 2001:db8::10
```

El resultado permite identificar la interfaz, la puerta de enlace y la dirección de origen que el kernel utilizaría para alcanzar el destino. ([Man7][cap09-ref1])

### 9.2 Resolución de dominios {#sec-9-2}

DNS relaciona nombres con direcciones y otros datos publicados mediante registros. Entre los tipos consultados con mayor frecuencia se encuentran:

```text
A       Dirección IPv4
AAAA    Dirección IPv6
CNAME   Nombre canónico
MX      Servidor de correo
NS      Servidor autoritativo
SOA     Información principal de la zona
TXT     Texto publicado por el dominio
PTR     Resolución inversa
```

`dig`, `host` y `nslookup` forman parte de las herramientas de consulta distribuidas con BIND. `dig` ofrece un formato más flexible para automatización, admite consultas por tipo y puede usar los servidores definidos en `/etc/resolv.conf`. La opción `-r` evita cargar configuraciones personales desde `~/.digrc`, lo que mejora la previsibilidad de los scripts. La documentación de BIND recomienda utilizar `dig` en lugar de `nslookup` para tareas de diagnóstico y automatización. ([BIND 9 Documentation][cap09-ref2])

Consultas básicas:

```bash
dig -r example.org A
dig -r example.org AAAA
dig -r example.org MX
dig -r example.org NS
dig -r example.org TXT

host -t A example.org
host -t MX example.org

nslookup -type=A example.org
```

Para obtener únicamente las respuestas:

```bash
dig -r example.org A \
    +time=3 \
    +tries=1 \
    +noall \
    +answer
```

Una respuesta vacía no siempre significa que el dominio sea inexistente. El estado `NOERROR` sin registros del tipo solicitado representa una respuesta válida sin datos de ese tipo. `NXDOMAIN` indica que el nombre consultado no existe, mientras que `SERVFAIL` señala que el servidor no pudo completar la resolución.

El siguiente script distingue errores operativos, estados DNS y respuestas vacías:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly DOMINIO="${1:?Uso: $0 DOMINIO}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly DIRECTORIO="${PWD}/dns_${DOMINIO}_${FECHA}"
readonly RESUMEN="${DIRECTORIO}/resumen.tsv"

declare -a TIPOS=(
    A
    AAAA
    CNAME
    MX
    NS
    SOA
    TXT
)

validar_dominio() {
    local dominio="$1"

    [[ ${#dominio} -le 253 ]] || return 1
    [[ "$dominio" =~ ^[A-Za-z0-9.-]+$ ]] || return 1
    [[ "$dominio" != .* ]] || return 1
    [[ "$dominio" != *. ]] || return 1
    [[ "$dominio" != *..* ]] || return 1

    local etiqueta

    IFS='.' read -r -a etiquetas <<< "$dominio"

    for etiqueta in "${etiquetas[@]}"; do
        [[ -n "$etiqueta" ]] || return 1
        [[ ${#etiqueta} -le 63 ]] || return 1
        [[ "$etiqueta" != -* ]] || return 1
        [[ "$etiqueta" != *- ]] || return 1
    done
}

consultar_registro() {
    local tipo="$1"
    local archivo="${DIRECTORIO}/${tipo}.txt"
    local estado_dns
    local respuestas
    local codigo

    if timeout 10s \
        dig -r "$DOMINIO" "$tipo" \
            +time=3 \
            +tries=1 \
            +noall \
            +comments \
            +answer \
            > "$archivo" 2>&1; then
        codigo=0
    else
        codigo=$?
    fi

    if (( codigo == 124 )); then
        printf '%s\ttimeout\t0\t%s\n' \
            "$tipo" "$archivo" >> "$RESUMEN"
        return 0
    fi

    if (( codigo != 0 )); then
        printf '%s\terror_herramienta_%d\t0\t%s\n' \
            "$tipo" "$codigo" "$archivo" >> "$RESUMEN"
        return 0
    fi

    estado_dns="$(
        awk -F 'status: ' '
            /HEADER/ {
                split($2, campos, ",")
                print campos[1]
                exit
            }
        ' "$archivo"
    )"

    respuestas="$(
        awk '
            !/^;/ && NF {
                cantidad++
            }
            END {
                print cantidad + 0
            }
        ' "$archivo"
    )"

    if [[ -z "$estado_dns" ]]; then
        estado_dns="estado_desconocido"
    elif [[ "$estado_dns" == "NOERROR" && "$respuestas" -eq 0 ]]; then
        estado_dns="NOERROR_SIN_DATOS"
    fi

    printf '%s\t%s\t%s\t%s\n' \
        "$tipo" "$estado_dns" "$respuestas" "$archivo" \
        >> "$RESUMEN"
}

if ! command -v dig >/dev/null 2>&1; then
    printf 'La herramienta dig no está disponible\n' >&2
    exit 1
fi

if ! command -v timeout >/dev/null 2>&1; then
    printf 'La herramienta timeout no está disponible\n' >&2
    exit 1
fi

if ! validar_dominio "$DOMINIO"; then
    printf 'Dominio no válido: %s\n' "$DOMINIO" >&2
    exit 1
fi

mkdir -p -- "$DIRECTORIO"

printf 'tipo\testado\trespuestas\tarchivo\n' > "$RESUMEN"

for tipo in "${TIPOS[@]}"; do
    consultar_registro "$tipo"
done

{
    printf 'dominio=%s\n' "$DOMINIO"
    printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
    printf 'resolutores=\n'

    awk '
        $1 == "nameserver" {
            print $2
        }
    ' /etc/resolv.conf 2>/dev/null || true
} > "${DIRECTORIO}/metadatos.txt"

sha256sum -- "$DIRECTORIO"/*.txt "$RESUMEN" \
    > "${DIRECTORIO}/SHA256SUMS"

printf 'Consultas almacenadas en: %s\n' "$DIRECTORIO"
```

El script no realiza transferencias de zona, fuerza bruta de subdominios ni consultas ilimitadas. Solamente solicita registros concretos del dominio autorizado.

Para resolución inversa puede emplearse:

```bash
dig -r -x 192.0.2.10 \
    +time=3 \
    +tries=1 \
    +noall \
    +answer
```

Un registro PTR es información administrativa. Su presencia, ausencia o contenido no demuestra por sí solo la función real del sistema.

### 9.3 Descubrimiento de hosts {#sec-9-3}

El descubrimiento de hosts busca determinar qué direcciones responden dentro de un rango autorizado. Un resultado positivo indica que se recibió una respuesta mediante el método utilizado. Un resultado negativo no demuestra que el sistema esté apagado, porque ICMP, ARP o las sondas de descubrimiento pueden estar filtradas.

`ping` envía solicitudes ICMP Echo Request y espera respuestas Echo Reply. Las opciones `-c`, `-W` y `-w` permiten limitar la cantidad de paquetes, la espera de cada respuesta y el tiempo total de ejecución. ([Man7][cap09-ref3])

Antes de contactar direcciones debe generarse una lista limitada. El siguiente programa acepta una red IPv4, rechaza rangos superiores a 256 direcciones y aplica exclusiones:

```python
#!/usr/bin/env python3

import argparse
import ipaddress
import os
import sys
from pathlib import Path


def cargar_exclusiones(
    ruta: Path | None,
    red: ipaddress.IPv4Network,
) -> set[ipaddress.IPv4Address]:
    exclusiones: set[ipaddress.IPv4Address] = set()

    if ruta is None:
        return exclusiones

    if not ruta.is_file():
        raise ValueError(
            f"No existe el archivo de exclusiones: {ruta}"
        )

    with ruta.open("r", encoding="utf-8") as archivo:
        for numero, linea in enumerate(archivo, start=1):
            valor = linea.partition("#")[0].strip()

            if not valor:
                continue

            try:
                direccion = ipaddress.ip_address(valor)
            except ValueError as error:
                raise ValueError(
                    f"Exclusión inválida en línea {numero}: {valor}"
                ) from error

            if not isinstance(direccion, ipaddress.IPv4Address):
                raise ValueError(
                    f"La exclusión no es IPv4: {direccion}"
                )

            if direccion not in red:
                raise ValueError(
                    f"La exclusión está fuera del alcance: {direccion}"
                )

            exclusiones.add(direccion)

    return exclusiones


def crear_archivo_exclusivo(
    ruta: Path,
    objetivos: list[ipaddress.IPv4Address],
) -> None:
    descriptor = os.open(
        ruta,
        os.O_WRONLY | os.O_CREAT | os.O_EXCL,
        0o600,
    )

    with os.fdopen(descriptor, "w", encoding="utf-8") as archivo:
        for direccion in objetivos:
            archivo.write(f"{direccion}\n")


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Genera objetivos IPv4 autorizados"
    )
    parser.add_argument(
        "red",
        help="Red autorizada en notación CIDR",
    )
    parser.add_argument(
        "salida",
        type=Path,
        help="Archivo nuevo para los objetivos",
    )
    parser.add_argument(
        "--excluir",
        type=Path,
        help="Archivo con una dirección excluida por línea",
    )

    argumentos = parser.parse_args()

    try:
        red = ipaddress.ip_network(
            argumentos.red,
            strict=True,
        )
    except ValueError as error:
        print(f"Red no válida: {error}", file=sys.stderr)
        return 1

    if not isinstance(red, ipaddress.IPv4Network):
        print("Este script acepta únicamente IPv4", file=sys.stderr)
        return 1

    if red.num_addresses > 256:
        print(
            "El alcance supera el máximo de 256 direcciones",
            file=sys.stderr,
        )
        return 1

    try:
        exclusiones = cargar_exclusiones(
            argumentos.excluir,
            red,
        )
    except ValueError as error:
        print(error, file=sys.stderr)
        return 1

    objetivos = [
        direccion
        for direccion in red.hosts()
        if direccion not in exclusiones
    ]

    if not objetivos:
        print(
            "No quedaron objetivos después de aplicar exclusiones",
            file=sys.stderr,
        )
        return 1

    try:
        crear_archivo_exclusivo(
            argumentos.salida,
            objetivos,
        )
    except FileExistsError:
        print(
            f"El archivo ya existe: {argumentos.salida}",
            file=sys.stderr,
        )
        return 1

    print(f"Red autorizada: {red}")
    print(f"Direcciones generadas: {len(objetivos)}")
    print(f"Exclusiones aplicadas: {len(exclusiones)}")
    print(f"Archivo: {argumentos.salida}")

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

El módulo `ipaddress` de Python permite validar direcciones y redes, comprobar pertenencia a una subred e iterar sobre sus hosts. Cuando `strict=True`, una definición con bits de host activos es rechazada en lugar de normalizarse silenciosamente. ([Python documentation][cap09-ref4])

Ejemplo de uso:

```bash
cat > exclusiones.txt <<'EOF'
192.168.56.1
192.168.56.254
EOF

python3 generar_objetivos.py \
    192.168.56.0/24 \
    objetivos.txt \
    --excluir exclusiones.txt
```

El archivo validado puede utilizarse en un descubrimiento ICMP secuencial:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly OBJETIVOS="${1:?Uso: $0 ARCHIVO_OBJETIVOS}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly DIRECTORIO="${PWD}/descubrimiento_${FECHA}"
readonly RESULTADOS="${DIRECTORIO}/resultados.tsv"

if [[ ! -f "$OBJETIVOS" ]]; then
    printf 'No existe el archivo: %s\n' "$OBJETIVOS" >&2
    exit 1
fi

for comando in ping timeout sha256sum; do
    if ! command -v "$comando" >/dev/null 2>&1; then
        printf 'Falta la dependencia: %s\n' "$comando" >&2
        exit 1
    fi
done

mkdir -p -- "$DIRECTORIO"

printf 'fecha_utc\tobjetivo\tmetodo\testado\tcodigo\n' \
    > "$RESULTADOS"

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue

    fecha="$(date -u --iso-8601=seconds)"

    if timeout 3s \
        ping -n -c 1 -W 1 "$objetivo" \
        > "${DIRECTORIO}/${objetivo}.ping.txt" 2>&1; then
        codigo=0
        estado="responde"
    else
        codigo=$?

        if (( codigo == 124 )); then
            estado="timeout"
        else
            estado="sin_respuesta"
        fi
    fi

    printf '%s\t%s\ticmp_echo\t%s\t%s\n' \
        "$fecha" "$objetivo" "$estado" "$codigo" \
        >> "$RESULTADOS"

    sleep 0.1
done < "$OBJETIVOS"

sha256sum -- "$DIRECTORIO"/*.txt "$RESULTADOS" \
    > "${DIRECTORIO}/SHA256SUMS"

printf 'Resultados almacenados en: %s\n' "$DIRECTORIO"
```

La pausa entre objetivos reduce la velocidad de las solicitudes. Para redes pequeñas del laboratorio, la ejecución secuencial facilita el registro y evita iniciar una cantidad innecesaria de procesos.

Nmap puede realizar solamente descubrimiento de hosts mediante `-sn`, sin iniciar el escaneo convencional de puertos:

```bash
mkdir -p resultados_nmap

nmap \
    -sn \
    -n \
    -iL objetivos.txt \
    --max-retries 1 \
    --host-timeout 5s \
    -oA resultados_nmap/descubrimiento
```

`-iL` carga los objetivos desde un archivo previamente validado, `-n` evita resolución DNS adicional y `-sn` limita la operación a descubrimiento. Nmap puede utilizar distintas sondas según los privilegios, el tipo de red y sus opciones, por lo que la ausencia de respuesta no debe interpretarse automáticamente como host inactivo. ([Nmap][cap09-ref5])

El script nunca debe construir una red tomando solamente una dirección resuelta y agregando automáticamente un prefijo amplio. Por ejemplo, transformar una dirección individual en un `/16` podría incluir decenas de miles de sistemas no autorizados. La documentación de Nmap advierte que una especificación CIDR amplia modifica considerablemente la cantidad de objetivos. ([Nmap][cap09-ref6])

### 9.4 Recolección de metadatos {#sec-9-4}

Los servicios pueden publicar información durante conexiones normales. En HTTP pueden observarse el código de estado, la fecha, el tipo de contenido, la política de caché, las redirecciones y determinadas cabeceras del servidor. En TLS pueden consultarse el sujeto, el emisor, el número de serie, las fechas de validez y la huella digital del certificado.

`curl --head` solicita únicamente las cabeceras HTTP cuando el servidor admite el método `HEAD`. `--connect-timeout` limita la fase de conexión y `--max-time` limita el tiempo total de la transferencia. ([Curl][cap09-ref7])

El siguiente script resuelve un hostname, comprueba que todas sus direcciones IPv4 pertenezcan a una red autorizada y utiliza `curl --resolve` para conectar exactamente con una de las direcciones verificadas:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly HOST="${1:?Uso: $0 HOST CIDR ESQUEMA PUERTO}"
readonly CIDR="${2:?Falta la red autorizada}"
readonly ESQUEMA="${3:?Falta el esquema http o https}"
readonly PUERTO="${4:?Falta el puerto}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly DIRECTORIO="${PWD}/metadatos_${HOST}_${FECHA}"

validar_host() {
    [[ ${#HOST} -le 253 ]] || return 1
    [[ "$HOST" =~ ^[A-Za-z0-9.-]+$ ]] || return 1
    [[ "$HOST" != .* ]] || return 1
    [[ "$HOST" != *. ]] || return 1
    [[ "$HOST" != *..* ]] || return 1
}

validar_puerto() {
    [[ "$PUERTO" =~ ^[0-9]+$ ]] || return 1
    (( PUERTO >= 1 && PUERTO <= 65535 ))
}

validar_direccion() {
    local direccion="$1"

    python3 - "$CIDR" "$direccion" <<'PY'
import ipaddress
import sys

try:
    red = ipaddress.ip_network(sys.argv[1], strict=True)
    direccion = ipaddress.ip_address(sys.argv[2])
except ValueError as error:
    print(error, file=sys.stderr)
    raise SystemExit(1)

if direccion.version != red.version:
    print("Versiones IP incompatibles", file=sys.stderr)
    raise SystemExit(1)

if direccion not in red:
    print(
        f"Dirección fuera del alcance: {direccion}",
        file=sys.stderr,
    )
    raise SystemExit(1)
PY
}

case "$ESQUEMA" in
    http | https)
        ;;
    *)
        printf 'Esquema no permitido: %s\n' "$ESQUEMA" >&2
        exit 1
        ;;
esac

if ! validar_host; then
    printf 'Hostname no válido: %s\n' "$HOST" >&2
    exit 1
fi

if ! validar_puerto; then
    printf 'Puerto no válido: %s\n' "$PUERTO" >&2
    exit 1
fi

for comando in curl dig python3 sha256sum timeout; do
    if ! command -v "$comando" >/dev/null 2>&1; then
        printf 'Falta la dependencia: %s\n' "$comando" >&2
        exit 1
    fi
done

mapfile -t direcciones < <(
    dig -r "$HOST" A \
        +time=3 \
        +tries=1 \
        +short |
    awk '
        /^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$/ {
            print
        }
    ' |
    sort -u
)

if ((${#direcciones[@]} == 0)); then
    printf 'No se obtuvieron direcciones IPv4\n' >&2
    exit 1
fi

for direccion in "${direcciones[@]}"; do
    if ! validar_direccion "$direccion"; then
        printf 'Se rechazó el objetivo completo\n' >&2
        exit 1
    fi
done

readonly IP="${direcciones[0]}"
readonly URL="${ESQUEMA}://${HOST}:${PUERTO}/"

mkdir -p -- "$DIRECTORIO"

{
    printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
    printf 'host=%s\n' "$HOST"
    printf 'direccion=%s\n' "$IP"
    printf 'cidr_autorizado=%s\n' "$CIDR"
    printf 'esquema=%s\n' "$ESQUEMA"
    printf 'puerto=%s\n' "$PUERTO"
    printf 'url=%s\n' "$URL"
    printf 'metodo=HTTP_HEAD\n'
} > "${DIRECTORIO}/metadatos.txt"

if curl \
    --silent \
    --show-error \
    --head \
    --http1.1 \
    --connect-timeout 3 \
    --max-time 10 \
    --max-redirs 0 \
    --proto '=http,https' \
    --resolve "${HOST}:${PUERTO}:${IP}" \
    "$URL" \
    > "${DIRECTORIO}/cabeceras.txt" \
    2> "${DIRECTORIO}/curl_error.txt"; then
    printf 'estado_curl=correcto\n' \
        >> "${DIRECTORIO}/metadatos.txt"
else
    codigo=$?
    printf 'estado_curl=error_%s\n' "$codigo" \
        >> "${DIRECTORIO}/metadatos.txt"
fi

if [[ "$ESQUEMA" == "https" ]] &&
   command -v openssl >/dev/null 2>&1; then
    if timeout 10s \
        openssl s_client \
            -connect "${IP}:${PUERTO}" \
            -servername "$HOST" \
            -showcerts \
            < /dev/null \
            2> "${DIRECTORIO}/tls_conexion.txt" |
        openssl x509 \
            -noout \
            -subject \
            -issuer \
            -serial \
            -dates \
            -fingerprint \
            -sha256 \
            > "${DIRECTORIO}/certificado.txt"; then
        printf 'estado_tls=correcto\n' \
            >> "${DIRECTORIO}/metadatos.txt"
    else
        codigo=$?
        printf 'estado_tls=error_%s\n' "$codigo" \
            >> "${DIRECTORIO}/metadatos.txt"
    fi
fi

sha256sum -- "$DIRECTORIO"/*.txt \
    > "${DIRECTORIO}/SHA256SUMS"

printf 'Metadatos almacenados en: %s\n' "$DIRECTORIO"
```

La opción `--resolve` establece una asociación temporal entre hostname, puerto y dirección. Esto evita que `curl` realice una segunda resolución que pudiera dirigir la conexión hacia una dirección distinta de la validada.

El script no sigue redirecciones HTTP. Si el servidor devuelve una cabecera `Location`, esta se conserva como evidencia, pero no se contacta automáticamente el nuevo destino. Una redirección puede apuntar hacia otro dominio o dirección que no forme parte del alcance.

Una cabecera puede extraerse sin modificar el archivo original:

```bash
awk '
BEGIN {
    IGNORECASE = 1
}
$1 == "server:" {
    sub(/\r$/, "")
    print
}
$1 == "location:" {
    sub(/\r$/, "")
    print
}
$1 == "content-type:" {
    sub(/\r$/, "")
    print
}
' cabeceras.txt
```

También puede generarse un resumen tabulado:

```bash
awk '
BEGIN {
    IGNORECASE = 1
    OFS = "\t"
}
$1 ~ /^HTTP\// {
    sub(/\r$/, "")
    print "estado_http", $0
}
$1 == "server:" {
    sub(/^[^:]+:[[:space:]]*/, "")
    sub(/\r$/, "")
    print "server", $0
}
$1 == "location:" {
    sub(/^[^:]+:[[:space:]]*/, "")
    sub(/\r$/, "")
    print "location", $0
}
$1 == "content-type:" {
    sub(/^[^:]+:[[:space:]]*/, "")
    sub(/\r$/, "")
    print "content_type", $0
}
' cabeceras.txt > resumen_http.tsv
```

La presencia de un nombre o versión en una cabecera no demuestra que el software identificado sea realmente el utilizado. Los banners pueden estar ocultos, modificados por proxies, generados por balanceadores o configurados manualmente. Tampoco deben clasificarse automáticamente como vulnerabilidad: deben validarse mediante evidencia adicional y relacionarse con versiones, configuración, exposición e impacto.

Cada registro de reconocimiento debería incluir como mínimo:

```text
Fecha y hora UTC
Objetivo solicitado
Dirección contactada
Red autorizada
Método utilizado
Puerto y protocolo
Tiempo máximo
Código de salida
Archivo de salida
Hash del resultado
Observaciones
```

La automatización debe separar tres conceptos:

```text
Dato observado    Información recibida directamente del servicio
Interpretación    Hipótesis técnica basada en el dato
Hallazgo          Condición validada con evidencia e impacto
```

Mantener esta separación evita convertir datos preliminares en conclusiones incorrectas.

### Referencias

1. Free Software Foundation. *GNU Bash Reference Manual*. Expansión de comandos, códigos de salida, redirecciones, variables, funciones y ejecución de scripts. ([GNU][cap09-ref8])

2. Linux manual pages. *ip(8), ip-address(8) e ip-route(8)*. Consulta y administración de interfaces, direcciones y rutas. ([Man7][cap09-ref9])

3. systemd. *resolvectl*. Resolución de nombres e inspección de servidores DNS configurados por interfaz. ([freedesktop][cap09-ref10])

4. Internet Systems Consortium. *BIND 9 Administrator Reference Manual*. Uso de `dig`, `host` y `nslookup` para realizar consultas DNS. ([BIND 9 Documentation][cap09-ref2])

5. Python Software Foundation. *ipaddress — IPv4/IPv6 manipulation library*. Validación, pertenencia e iteración de redes y direcciones IP. ([Python documentation][cap09-ref4])

6. iputils. *ping(8) Linux Manual Page*. Solicitudes ICMP Echo, límites de paquetes y tiempos de espera. ([Man7][cap09-ref3])

7. Nmap Project. *Nmap Network Scanning: Host Discovery*. Especificación de objetivos, controles de descubrimiento y resolución DNS. ([Nmap][cap09-ref5])

8. curl Project. *curl Command Line Tool Manual*. Solicitudes `HEAD`, límites de conexión, tiempo máximo y control de protocolos. ([Curl][cap09-ref11])

[cap09-ref1]: https://man7.org/linux/man-pages/man8/ip-route.8.html "ip-route(8) - Linux manual page"
[cap09-ref2]: https://bind9.readthedocs.io/en/v9.16.26/configuration.html "3. Name Server Configuration — BIND 9 9.16.26 documentation"
[cap09-ref3]: https://man7.org/linux/man-pages/man8/ping.8.html "ping(8) - Linux manual page"
[cap09-ref4]: https://docs.python.org/3/library/ipaddress.html "ipaddress — IPv4/IPv6 manipulation library — Python 3.14.6 documentation"
[cap09-ref5]: https://nmap.org/book/organization.html "Intended Audience and Organization | Nmap Network Scanning"
[cap09-ref6]: https://nmap.org/book/host-discovery-specify-targets.html "Specifying Target Hosts and Networks | Nmap Network Scanning"
[cap09-ref7]: https://curl.se/libcurl/c/CURLOPT_CONNECTTIMEOUT.html "CURLOPT_CONNECTTIMEOUT"
[cap09-ref8]: https://www.gnu.org/s/bash/manual/html_node/Command-Substitution.html "Command Substitution (Bash Reference Manual)"
[cap09-ref9]: https://man7.org/linux/man-pages/man8/ip.8.html "ip(8) - Linux manual page"
[cap09-ref10]: https://www.freedesktop.org/software/systemd/man/devel/resolvectl.html "resolvectl"
[cap09-ref11]: https://curl.se/docs/manpage.html?data1=abmlb1 "curl - How To Use"

---

## Capítulo 10. Escaneo y enumeración de servicios {#capitulo-10}

El escaneo de puertos permite identificar servicios accesibles dentro de un alcance autorizado. Su automatización debe preservar los resultados originales, limitar la cantidad de objetivos, controlar la intensidad de las pruebas y separar claramente la enumeración de cualquier actividad de explotación.

Nmap clasifica los puertos según las respuestas observadas desde el sistema que ejecuta el análisis. Los estados no representan propiedades permanentes del objetivo, ya que pueden variar según la ubicación del auditor, las reglas de filtrado, la ruta de red y el tipo de sondeo utilizado. Nmap reconoce los estados `open`, `closed`, `filtered`, `unfiltered`, `open|filtered` y `closed|filtered`. ([Nmap][cap10-ref1])

### 10.1 Integración segura con Nmap {#sec-10-1}

Los objetivos no deben incorporarse a una orden mediante concatenación de cadenas ni ejecutarse con `eval`. Bash permite construir el comando mediante arrays, conservando cada opción como un argumento independiente.

Una construcción insegura sería:

```bash
objetivo="$1"
opciones="$2"

eval "nmap $opciones $objetivo"
```

El contenido de las variables podría interpretarse como sintaxis del shell. En su lugar, debe utilizarse un array:

```bash
declare -a comando=(
    nmap
    -sT
    -n
    --top-ports
    100
    "$objetivo"
)

"${comando[@]}"
```

#### Validación del alcance

Una estrategia segura consiste en mantener dos archivos:

```text
alcance.txt
objetivos.txt
```

`alcance.txt` contiene las redes expresamente autorizadas:

```text
192.168.56.0/24
10.10.20.0/28
2001:db8:100::/120
```

`objetivos.txt` contiene direcciones individuales que se desean analizar:

```text
192.168.56.10
192.168.56.20
10.10.20.4
```

El siguiente programa verifica que cada objetivo sea una dirección IP válida y que pertenezca a una de las redes autorizadas:

```python
#!/usr/bin/env python3

import argparse
import ipaddress
import os
import sys
from pathlib import Path


def leer_lineas(ruta: Path) -> list[tuple[int, str]]:
    if not ruta.is_file():
        raise ValueError(f"No existe el archivo: {ruta}")

    resultados: list[tuple[int, str]] = []

    with ruta.open("r", encoding="utf-8") as archivo:
        for numero, linea in enumerate(archivo, start=1):
            valor = linea.partition("#")[0].strip()

            if valor:
                resultados.append((numero, valor))

    return resultados


def cargar_redes(ruta: Path) -> list[
    ipaddress.IPv4Network | ipaddress.IPv6Network
]:
    redes = []

    for numero, valor in leer_lineas(ruta):
        try:
            red = ipaddress.ip_network(valor, strict=True)
        except ValueError as error:
            raise ValueError(
                f"Red inválida en {ruta}, línea {numero}: {valor}"
            ) from error

        redes.append(red)

    if not redes:
        raise ValueError("El archivo de alcance está vacío")

    return redes


def cargar_objetivos(
    ruta: Path,
) -> list[ipaddress.IPv4Address | ipaddress.IPv6Address]:
    objetivos = []

    for numero, valor in leer_lineas(ruta):
        try:
            direccion = ipaddress.ip_address(valor)
        except ValueError as error:
            raise ValueError(
                f"Objetivo inválido en {ruta}, línea {numero}: {valor}"
            ) from error

        objetivos.append(direccion)

    if not objetivos:
        raise ValueError("El archivo de objetivos está vacío")

    return objetivos


def esta_autorizado(
    direccion: ipaddress.IPv4Address | ipaddress.IPv6Address,
    redes: list[ipaddress.IPv4Network | ipaddress.IPv6Network],
) -> bool:
    return any(
        direccion.version == red.version and direccion in red
        for red in redes
    )


def escribir_exclusivo(
    ruta: Path,
    objetivos: list[ipaddress.IPv4Address | ipaddress.IPv6Address],
) -> None:
    descriptor = os.open(
        ruta,
        os.O_WRONLY | os.O_CREAT | os.O_EXCL,
        0o600,
    )

    with os.fdopen(descriptor, "w", encoding="utf-8") as archivo:
        for direccion in sorted(
            set(objetivos),
            key=lambda elemento: (
                elemento.version,
                int(elemento),
            ),
        ):
            archivo.write(f"{direccion}\n")


def main() -> int:
    analizador = argparse.ArgumentParser(
        description="Valida objetivos contra redes autorizadas"
    )
    analizador.add_argument("alcance", type=Path)
    analizador.add_argument("objetivos", type=Path)
    analizador.add_argument("salida", type=Path)

    argumentos = analizador.parse_args()

    try:
        redes = cargar_redes(argumentos.alcance)
        objetivos = cargar_objetivos(argumentos.objetivos)
    except ValueError as error:
        print(error, file=sys.stderr)
        return 1

    no_autorizados = [
        direccion
        for direccion in objetivos
        if not esta_autorizado(direccion, redes)
    ]

    if no_autorizados:
        for direccion in no_autorizados:
            print(
                f"Objetivo fuera del alcance: {direccion}",
                file=sys.stderr,
            )

        return 1

    try:
        escribir_exclusivo(argumentos.salida, objetivos)
    except FileExistsError:
        print(
            f"El archivo de salida ya existe: {argumentos.salida}",
            file=sys.stderr,
        )
        return 1

    print(f"Objetivos autorizados: {len(set(objetivos))}")
    print(f"Archivo normalizado: {argumentos.salida}")

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

La validación puede ejecutarse antes de iniciar Nmap:

```bash
python3 validar_objetivos.py \
    alcance.txt \
    objetivos.txt \
    objetivos_autorizados.txt
```

Nmap admite la lectura de objetivos mediante `-iL`. También proporciona `--exclude` y `--excludefile` para omitir sistemas o redes que no deben ser contactados. ([Nmap][cap10-ref2])

#### Perfiles predefinidos

Los perfiles reducen el riesgo de que el usuario proporcione opciones arbitrarias. El siguiente script ofrece tres configuraciones controladas:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly PERFIL="${1:?Uso: $0 PERFIL ALCANCE OBJETIVOS}"
readonly ALCANCE="${2:?Falta el archivo de alcance}"
readonly OBJETIVOS="${3:?Falta el archivo de objetivos}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly RESULTADOS="${PWD}/escaneo_${PERFIL}_${FECHA}"
readonly OBJETIVOS_VALIDOS="${RESULTADOS}/objetivos.txt"
readonly BASE="${RESULTADOS}/nmap"

for comando in nmap python3 sha256sum timeout; do
    if ! command -v "$comando" >/dev/null 2>&1; then
        printf 'Falta la dependencia: %s\n' "$comando" >&2
        exit 1
    fi
done

mkdir -p -- "$RESULTADOS"

python3 validar_objetivos.py \
    "$ALCANCE" \
    "$OBJETIVOS" \
    "$OBJETIVOS_VALIDOS"

declare -a opciones_comunes=(
    -sT
    -n
    --reason
    --max-retries
    2
    --host-timeout
    3m
    --stats-every
    30s
    -T3
)

declare -a opciones_perfil

case "$PERFIL" in
    rapido)
        opciones_perfil=(
            --top-ports
            100
        )
        ;;

    tcp_basico)
        opciones_perfil=(
            -p
            1-1024
        )
        ;;

    servicios)
        opciones_perfil=(
            --top-ports
            100
            -sV
            --version-light
        )
        ;;

    *)
        printf 'Perfil no permitido: %s\n' "$PERFIL" >&2
        exit 1
        ;;
esac

declare -a comando=(
    nmap
    "${opciones_comunes[@]}"
    "${opciones_perfil[@]}"
    -iL
    "$OBJETIVOS_VALIDOS"
    -oA
    "$BASE"
)

{
    printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
    printf 'perfil=%s\n' "$PERFIL"
    printf 'usuario=%s\n' "$(id -un)"
    printf 'hostname=%s\n' "$(hostname)"
    printf 'version_nmap=\n'
    nmap --version
    printf 'comando='
    printf '%q ' "${comando[@]}"
    printf '\n'
} > "${RESULTADOS}/ejecucion.txt"

set +e

timeout \
    --signal=TERM \
    --kill-after=10s \
    15m \
    "${comando[@]}" \
    > "${RESULTADOS}/stdout.txt" \
    2> "${RESULTADOS}/stderr.txt"

estado=$?

set -e

printf 'codigo_salida=%s\n' "$estado" \
    >> "${RESULTADOS}/ejecucion.txt"

case "$estado" in
    0)
        printf 'Nmap finalizó correctamente\n'
        ;;

    124)
        printf 'El escaneo superó el tiempo máximo\n' >&2
        ;;

    *)
        printf 'Nmap terminó con código %s\n' "$estado" >&2
        ;;
esac

find "$RESULTADOS" \
    -maxdepth 1 \
    -type f \
    ! -name SHA256SUMS \
    -print0 |
sort -z |
xargs -0 sha256sum \
    > "${RESULTADOS}/SHA256SUMS"

chmod 600 -- "$RESULTADOS"/*

printf 'Resultados almacenados en: %s\n' "$RESULTADOS"

exit "$estado"
```

El uso de `-oA` conserva simultáneamente la salida normal, la salida XML y la salida procesable mediante el formato grepable. Para automatización, XML es el formato preferible porque mantiene una estructura explícita para hosts, puertos, estados, servicios y resultados de scripts. ([Nmap][cap10-ref3])

El perfil `servicios` habilita `-sV --version-light`. La detección de versiones consulta los puertos encontrados para intentar reconocer el protocolo, el producto, la versión y otros datos publicados por el servicio. Estos resultados siguen siendo identificaciones estimadas y deben validarse manualmente antes de utilizarlos en un informe. ([Nmap][cap10-ref4])

### 10.2 Análisis de puertos abiertos {#sec-10-2}

La salida presentada en pantalla no debe utilizarse como única fuente para automatización. La salida XML permite distinguir estados, protocolos, servicios y motivos sin depender del espaciado o idioma de la terminal.

El siguiente programa convierte un archivo XML de Nmap en una tabla TSV:

```python
#!/usr/bin/env python3

import argparse
import csv
import sys
import xml.etree.ElementTree as ET
from pathlib import Path


CAMPOS = [
    "objetivo",
    "hostname",
    "estado_host",
    "protocolo",
    "puerto",
    "estado_puerto",
    "motivo",
    "servicio",
    "producto",
    "version",
    "informacion_extra",
    "metodo",
    "confianza",
    "evidencia",
]


def atributo(
    elemento: ET.Element | None,
    nombre: str,
) -> str:
    if elemento is None:
        return ""

    return elemento.get(nombre, "")


def direccion_principal(host: ET.Element) -> str:
    direcciones = host.findall("address")

    for tipo in ("ipv4", "ipv6"):
        for direccion in direcciones:
            if direccion.get("addrtype") == tipo:
                return direccion.get("addr", "")

    if direcciones:
        return direcciones[0].get("addr", "")

    return ""


def hostname_principal(host: ET.Element) -> str:
    hostname = host.find("./hostnames/hostname")

    if hostname is None:
        return ""

    return hostname.get("name", "")


def main() -> int:
    analizador = argparse.ArgumentParser(
        description="Convierte XML de Nmap en TSV"
    )
    analizador.add_argument("xml", type=Path)
    analizador.add_argument("salida", type=Path)

    argumentos = analizador.parse_args()

    if not argumentos.xml.is_file():
        print(
            f"No existe el XML: {argumentos.xml}",
            file=sys.stderr,
        )
        return 1

    if argumentos.salida.exists():
        print(
            f"La salida ya existe: {argumentos.salida}",
            file=sys.stderr,
        )
        return 1

    try:
        raiz = ET.parse(argumentos.xml).getroot()
    except ET.ParseError as error:
        print(f"XML inválido: {error}", file=sys.stderr)
        return 1

    with argumentos.salida.open(
        "x",
        encoding="utf-8",
        newline="",
    ) as archivo:
        escritor = csv.DictWriter(
            archivo,
            fieldnames=CAMPOS,
            delimiter="\t",
            lineterminator="\n",
        )
        escritor.writeheader()

        for host in raiz.findall("host"):
            objetivo = direccion_principal(host)
            hostname = hostname_principal(host)
            estado_host = atributo(host.find("status"), "state")

            for puerto in host.findall("./ports/port"):
                estado = puerto.find("state")
                servicio = puerto.find("service")

                escritor.writerow(
                    {
                        "objetivo": objetivo,
                        "hostname": hostname,
                        "estado_host": estado_host,
                        "protocolo": atributo(
                            puerto,
                            "protocol",
                        ),
                        "puerto": atributo(
                            puerto,
                            "portid",
                        ),
                        "estado_puerto": atributo(
                            estado,
                            "state",
                        ),
                        "motivo": atributo(
                            estado,
                            "reason",
                        ),
                        "servicio": atributo(
                            servicio,
                            "name",
                        ),
                        "producto": atributo(
                            servicio,
                            "product",
                        ),
                        "version": atributo(
                            servicio,
                            "version",
                        ),
                        "informacion_extra": atributo(
                            servicio,
                            "extrainfo",
                        ),
                        "metodo": atributo(
                            servicio,
                            "method",
                        ),
                        "confianza": atributo(
                            servicio,
                            "conf",
                        ),
                        "evidencia": str(
                            argumentos.xml.resolve()
                        ),
                    }
                )

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Ejecución:

```bash
python3 nmap_xml_a_tsv.py \
    escaneo_servicios/nmap.xml \
    escaneo_servicios/puertos.tsv
```

Los puertos abiertos pueden extraerse mediante `awk`:

```bash
awk -F '\t' '
NR == 1 {
    print
    next
}
$6 == "open" {
    print
}
' puertos.tsv > puertos_abiertos.tsv
```

Resumen por estado:

```bash
awk -F '\t' '
NR > 1 {
    cantidad[$6]++
}
END {
    for (estado in cantidad) {
        print estado, cantidad[estado]
    }
}
' puertos.tsv |
sort -k2,2nr
```

Puertos abiertos por objetivo:

```bash
awk -F '\t' '
NR > 1 && $6 == "open" {
    clave = $1 "\t" $4
    puertos[clave] = puertos[clave] \
        (puertos[clave] ? "," : "") $5
}
END {
    print "objetivo\tprotocolo\tpuertos"

    for (clave in puertos) {
        print clave "\t" puertos[clave]
    }
}
' puertos.tsv |
sort -t $'\t' -k1,1 -k2,2
```

Listado de estados relevantes:

```bash
awk -F '\t' '
NR == 1 ||
$6 == "open" ||
$6 == "filtered" ||
$6 == "open|filtered" {
    print
}
' puertos.tsv > puertos_priorizados.tsv
```

Un puerto `open` indica que una aplicación aceptó la comunicación utilizada por el escaneo. Un puerto `closed` respondió, pero no existe una aplicación escuchando. Un puerto `filtered` no pudo clasificarse como abierto o cerrado debido al filtrado de los paquetes. Los estados combinados reflejan ambigüedad en la respuesta, no una confirmación de servicio. ([Nmap][cap10-ref1])

Los resúmenes deben conservar la ruta del XML original. De este modo, cada fila derivada puede relacionarse con la evidencia que produjo la clasificación.

### 10.3 Enumeración de servicios {#sec-10-3}

La enumeración debe ejecutarse solamente sobre puertos abiertos ya identificados. El script no debe convertir automáticamente un nombre de servicio en una conclusión sobre vulnerabilidades ni habilitar categorías completas de NSE sin revisar sus efectos.

Los scripts NSE pueden pertenecer a diferentes categorías. Para una automatización limitada conviene utilizar nombres explícitos y módulos documentados como informativos o seguros, en lugar de activar conjuntos amplios mediante expresiones genéricas. ([Nmap][cap10-ref5])

Entre los módulos informativos disponibles se encuentran:

```text
http-headers    Solicita encabezados HTTP
ssl-cert        Recupera información del certificado TLS
ssh-hostkey     Obtiene huellas de claves del servidor SSH
```

`http-headers`, `ssl-cert` y `ssh-hostkey` están documentados por Nmap como scripts de las categorías `safe` o `discovery`. ([Nmap][cap10-ref6])

El siguiente programa genera un plan de enumeración a partir del TSV:

```python
#!/usr/bin/env python3

import argparse
import csv
import sys
from pathlib import Path


def seleccionar_scripts(
    servicio: str,
    producto: str,
) -> list[str]:
    texto = f"{servicio} {producto}".lower()
    scripts: list[str] = []

    if "http" in texto:
        scripts.append("http-headers")

    if (
        "https" in texto
        or "ssl" in texto
        or "tls" in texto
    ):
        scripts.append("ssl-cert")

    if "ssh" in texto:
        scripts.append("ssh-hostkey")

    return scripts


def main() -> int:
    analizador = argparse.ArgumentParser(
        description="Genera un plan de enumeración informativa"
    )
    analizador.add_argument("puertos", type=Path)
    analizador.add_argument("salida", type=Path)

    argumentos = analizador.parse_args()

    if not argumentos.puertos.is_file():
        print(
            f"No existe el archivo: {argumentos.puertos}",
            file=sys.stderr,
        )
        return 1

    if argumentos.salida.exists():
        print(
            f"La salida ya existe: {argumentos.salida}",
            file=sys.stderr,
        )
        return 1

    with argumentos.puertos.open(
        "r",
        encoding="utf-8",
        newline="",
    ) as entrada, argumentos.salida.open(
        "x",
        encoding="utf-8",
        newline="",
    ) as salida:
        lector = csv.DictReader(
            entrada,
            delimiter="\t",
        )

        campos = [
            "objetivo",
            "protocolo",
            "puerto",
            "servicio",
            "scripts",
        ]

        escritor = csv.DictWriter(
            salida,
            fieldnames=campos,
            delimiter="\t",
            lineterminator="\n",
        )
        escritor.writeheader()

        for fila in lector:
            if fila["estado_puerto"] != "open":
                continue

            if fila["protocolo"] != "tcp":
                continue

            scripts = seleccionar_scripts(
                fila["servicio"],
                fila["producto"],
            )

            if not scripts:
                continue

            escritor.writerow(
                {
                    "objetivo": fila["objetivo"],
                    "protocolo": fila["protocolo"],
                    "puerto": fila["puerto"],
                    "servicio": fila["servicio"],
                    "scripts": ",".join(scripts),
                }
            )

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Generación del plan:

```bash
python3 crear_plan_enumeracion.py \
    puertos.tsv \
    plan_enumeracion.tsv
```

El plan puede revisarse antes de su ejecución:

```bash
column -t -s $'\t' plan_enumeracion.tsv
```

El siguiente script ejecuta exclusivamente los módulos permitidos:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly PLAN="${1:?Uso: $0 PLAN_TSV}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly RESULTADOS="${PWD}/enumeracion_${FECHA}"

if [[ ! -f "$PLAN" ]]; then
    printf 'No existe el plan: %s\n' "$PLAN" >&2
    exit 1
fi

for comando in nmap sha256sum timeout; do
    if ! command -v "$comando" >/dev/null 2>&1; then
        printf 'Falta la dependencia: %s\n' "$comando" >&2
        exit 1
    fi
done

mkdir -p -- "$RESULTADOS"

permitir_scripts() {
    local scripts="$1"

    case "$scripts" in
        http-headers|ssl-cert|ssh-hostkey|http-headers,ssl-cert)
            return 0
            ;;

        *)
            return 1
            ;;
    esac
}

tail -n +2 "$PLAN" |
while IFS=$'\t' read -r \
    objetivo protocolo puerto servicio scripts; do

    [[ "$protocolo" == "tcp" ]] || {
        printf 'Protocolo rechazado: %s\n' "$protocolo" >&2
        exit 1
    }

    [[ "$puerto" =~ ^[0-9]+$ ]] || {
        printf 'Puerto inválido: %s\n' "$puerto" >&2
        exit 1
    }

    (( puerto >= 1 && puerto <= 65535 )) || {
        printf 'Puerto fuera de rango: %s\n' "$puerto" >&2
        exit 1
    }

    permitir_scripts "$scripts" || {
        printf 'Lista de scripts rechazada: %s\n' "$scripts" >&2
        exit 1
    }

    nombre="$(
        printf '%s_%s_%s' \
            "$objetivo" "$protocolo" "$puerto" |
        tr ':/' '__'
    )"

    base="${RESULTADOS}/${nombre}"

    declare -a comando=(
        nmap
        -sT
        -Pn
        -n
        -p
        "$puerto"
        --script
        "$scripts"
        --script-timeout
        20s
        --host-timeout
        1m
        --max-retries
        1
        -oA
        "$base"
        "$objetivo"
    )

    {
        printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
        printf 'objetivo=%s\n' "$objetivo"
        printf 'protocolo=%s\n' "$protocolo"
        printf 'puerto=%s\n' "$puerto"
        printf 'servicio_detectado=%s\n' "$servicio"
        printf 'scripts=%s\n' "$scripts"
        printf 'comando='
        printf '%q ' "${comando[@]}"
        printf '\n'
    } > "${base}.ejecucion"

    set +e

    timeout \
        --signal=TERM \
        --kill-after=5s \
        2m \
        "${comando[@]}" \
        > "${base}.stdout" \
        2> "${base}.stderr"

    estado=$?

    set -e

    printf 'codigo_salida=%s\n' "$estado" \
        >> "${base}.ejecucion"

    sleep 1
done

find "$RESULTADOS" \
    -type f \
    ! -name SHA256SUMS \
    -print0 |
sort -z |
xargs -0 sha256sum \
    > "${RESULTADOS}/SHA256SUMS"

printf 'Enumeración almacenada en: %s\n' "$RESULTADOS"
```

`-Pn` se utiliza en esta segunda etapa porque los objetivos proceden de un escaneo anterior y ya fueron autorizados. No debe aplicarse a listas no validadas, ya que obliga a Nmap a intentar el análisis aunque el descubrimiento inicial no obtenga respuesta.

La salida de estos módulos representa metadatos observados:

```text
Cabecera HTTP
Certificado TLS
Huella de clave SSH
Nombre y versión estimada del servicio
```

Una versión informada por un banner puede estar modificada, incompleta o corresponder a un proxy intermedio. La enumeración debe producir evidencia para una revisión posterior, no una decisión automática de explotación.

### 10.4 Exportación XML y JSON {#sec-10-4}

La salida XML de Nmap contiene metadatos de la ejecución, estados de hosts, direcciones, nombres, puertos, servicios y resultados de NSE. Nmap recomienda XML para aplicaciones que necesitan interpretar resultados o importarlos en otros sistemas. ([Nmap][cap10-ref7])

Python incluye `xml.etree.ElementTree` para representar y recorrer documentos XML como árboles de elementos. ([Python documentation][cap10-ref8])

El siguiente programa convierte un XML de Nmap en JSON:

```python
#!/usr/bin/env python3

import argparse
import json
import os
import sys
import xml.etree.ElementTree as ET
from pathlib import Path
from typing import Any


def scripts_de(elemento: ET.Element) -> list[dict[str, str]]:
    resultados = []

    for script in elemento.findall("script"):
        resultados.append(
            {
                "id": script.get("id", ""),
                "salida": script.get("output", ""),
            }
        )

    return resultados


def servicio_de(
    elemento: ET.Element | None,
) -> dict[str, Any]:
    if elemento is None:
        return {}

    return {
        "nombre": elemento.get("name", ""),
        "producto": elemento.get("product", ""),
        "version": elemento.get("version", ""),
        "informacion_extra": elemento.get("extrainfo", ""),
        "tunnel": elemento.get("tunnel", ""),
        "metodo": elemento.get("method", ""),
        "confianza": elemento.get("conf", ""),
        "cpe": [
            cpe.text or ""
            for cpe in elemento.findall("cpe")
        ],
    }


def convertir_host(host: ET.Element) -> dict[str, Any]:
    estado = host.find("status")

    resultado: dict[str, Any] = {
        "estado": {
            "valor": estado.get("state", "")
            if estado is not None else "",
            "motivo": estado.get("reason", "")
            if estado is not None else "",
        },
        "direcciones": [],
        "hostnames": [],
        "puertos": [],
        "scripts": scripts_de(host.find("hostscript"))
        if host.find("hostscript") is not None else [],
    }

    for direccion in host.findall("address"):
        resultado["direcciones"].append(
            {
                "direccion": direccion.get("addr", ""),
                "tipo": direccion.get("addrtype", ""),
                "fabricante": direccion.get("vendor", ""),
            }
        )

    for hostname in host.findall("./hostnames/hostname"):
        resultado["hostnames"].append(
            {
                "nombre": hostname.get("name", ""),
                "tipo": hostname.get("type", ""),
            }
        )

    for puerto in host.findall("./ports/port"):
        estado_puerto = puerto.find("state")

        resultado["puertos"].append(
            {
                "protocolo": puerto.get("protocol", ""),
                "puerto": int(puerto.get("portid", "0")),
                "estado": {
                    "valor": estado_puerto.get("state", "")
                    if estado_puerto is not None else "",
                    "motivo": estado_puerto.get("reason", "")
                    if estado_puerto is not None else "",
                    "ttl": estado_puerto.get("reason_ttl", "")
                    if estado_puerto is not None else "",
                },
                "servicio": servicio_de(
                    puerto.find("service")
                ),
                "scripts": scripts_de(puerto),
            }
        )

    return resultado


def convertir(raiz: ET.Element, origen: Path) -> dict[str, Any]:
    terminado = raiz.find("./runstats/finished")
    hosts = raiz.find("./runstats/hosts")

    return {
        "formato": "nmap-json",
        "version_formato": 1,
        "origen": str(origen.resolve()),
        "ejecucion": {
            "scanner": raiz.get("scanner", ""),
            "version": raiz.get("version", ""),
            "argumentos": raiz.get("args", ""),
            "inicio_epoch": raiz.get("start", ""),
            "inicio": raiz.get("startstr", ""),
            "final_epoch": terminado.get("time", "")
            if terminado is not None else "",
            "final": terminado.get("timestr", "")
            if terminado is not None else "",
            "duracion": terminado.get("elapsed", "")
            if terminado is not None else "",
            "estado": terminado.get("exit", "")
            if terminado is not None else "",
            "resumen": terminado.get("summary", "")
            if terminado is not None else "",
        },
        "estadisticas": {
            "activos": int(hosts.get("up", "0"))
            if hosts is not None else 0,
            "inactivos": int(hosts.get("down", "0"))
            if hosts is not None else 0,
            "total": int(hosts.get("total", "0"))
            if hosts is not None else 0,
        },
        "hosts": [
            convertir_host(host)
            for host in raiz.findall("host")
        ],
        "scripts_posteriores": scripts_de(
            raiz.find("postscript")
        )
        if raiz.find("postscript") is not None else [],
    }


def escribir_atomico(
    salida: Path,
    datos: dict[str, Any],
) -> None:
    if salida.exists():
        raise FileExistsError(salida)

    temporal = salida.with_name(
        f".{salida.name}.{os.getpid()}.tmp"
    )

    descriptor = os.open(
        temporal,
        os.O_WRONLY | os.O_CREAT | os.O_EXCL,
        0o600,
    )

    try:
        with os.fdopen(
            descriptor,
            "w",
            encoding="utf-8",
        ) as archivo:
            json.dump(
                datos,
                archivo,
                ensure_ascii=False,
                indent=2,
                sort_keys=True,
            )
            archivo.write("\n")

        os.replace(temporal, salida)
    except Exception:
        temporal.unlink(missing_ok=True)
        raise


def main() -> int:
    analizador = argparse.ArgumentParser(
        description="Convierte resultados XML de Nmap a JSON"
    )
    analizador.add_argument("xml", type=Path)
    analizador.add_argument("json", type=Path)

    argumentos = analizador.parse_args()

    if not argumentos.xml.is_file():
        print(
            f"No existe el XML: {argumentos.xml}",
            file=sys.stderr,
        )
        return 1

    try:
        raiz = ET.parse(argumentos.xml).getroot()
    except ET.ParseError as error:
        print(f"XML inválido: {error}", file=sys.stderr)
        return 1

    if raiz.tag != "nmaprun":
        print(
            "El documento no parece una salida XML de Nmap",
            file=sys.stderr,
        )
        return 1

    datos = convertir(raiz, argumentos.xml)

    try:
        escribir_atomico(argumentos.json, datos)
    except FileExistsError:
        print(
            f"El JSON ya existe: {argumentos.json}",
            file=sys.stderr,
        )
        return 1

    print(f"JSON creado: {argumentos.json}")

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Conversión:

```bash
python3 nmap_xml_a_json.py \
    resultados/nmap.xml \
    resultados/nmap.json
```

Validación sintáctica:

```bash
python3 -m json.tool \
    resultados/nmap.json \
    > /dev/null
```

Consulta de puertos abiertos mediante Python:

```python
#!/usr/bin/env python3

import json
import sys
from pathlib import Path


if len(sys.argv) != 2:
    raise SystemExit(f"Uso: {sys.argv[0]} ARCHIVO_JSON")

ruta = Path(sys.argv[1])

with ruta.open("r", encoding="utf-8") as archivo:
    datos = json.load(archivo)

for host in datos["hosts"]:
    direcciones = host.get("direcciones", [])

    if not direcciones:
        continue

    objetivo = direcciones[0]["direccion"]

    for puerto in host.get("puertos", []):
        if puerto["estado"]["valor"] != "open":
            continue

        servicio = puerto.get("servicio", {})

        print(
            objetivo,
            puerto["protocolo"],
            puerto["puerto"],
            servicio.get("nombre", ""),
            servicio.get("producto", ""),
            servicio.get("version", ""),
            sep="\t",
        )
```

El archivo XML original debe conservarse incluso después de producir JSON, TSV o informes. Los archivos derivados facilitan el análisis, pero no sustituyen la evidencia primaria generada por la herramienta.

Un directorio final puede organizarse de la siguiente manera:

```text
escaneo_20260722T200000Z/
├── alcance.txt
├── objetivos.txt
├── ejecucion.txt
├── nmap.nmap
├── nmap.gnmap
├── nmap.xml
├── nmap.json
├── puertos.tsv
├── puertos_abiertos.tsv
├── plan_enumeracion.tsv
├── stdout.txt
├── stderr.txt
└── SHA256SUMS
```

El manifiesto de integridad puede regenerarse después de incorporar todos los archivos:

```bash
directorio="escaneo_20260722T200000Z"

find "$directorio" \
    -type f \
    ! -name SHA256SUMS \
    -print0 |
sort -z |
xargs -0 sha256sum \
    > "$directorio/SHA256SUMS"
```

Verificación:

```bash
(
    cd "$directorio"
    sha256sum --check SHA256SUMS
)
```

### Referencias

1. Nmap Project. *Nmap Reference Guide*. Descripción general, especificación de objetivos, técnicas de escaneo, detección de servicios, NSE y formatos de salida. ([Nmap][cap10-ref9])

2. Nmap Project. *Target Specification*. Uso de objetivos individuales, redes CIDR, `-iL`, `--exclude`, `--excludefile` y desactivación de resolución inversa. ([Nmap][cap10-ref2])

3. Nmap Project. *Port Scanning Basics*. Estados `open`, `closed`, `filtered`, `unfiltered`, `open|filtered` y `closed|filtered`. ([Nmap][cap10-ref1])

4. Nmap Project. *Service and Version Detection*. Funcionamiento de `-sV`, reconocimiento de protocolos, productos, versiones y niveles de intensidad. ([Nmap][cap10-ref4])

5. Nmap Project. *Nmap Output Formats* y *XML Output*. Salida normal, grepable, XML y generación conjunta mediante `-oA`. ([Nmap][cap10-ref3])

6. Nmap Project. *Nmap Scripting Engine*. Uso de scripts explícitos, categorías y almacenamiento de resultados NSE dentro de la salida XML. ([Nmap][cap10-ref5])

7. Nmap Project. *NSEDoc: http-headers, ssl-cert y ssh-hostkey*. Módulos informativos para cabeceras HTTP, certificados TLS y claves públicas SSH. ([Nmap][cap10-ref6])

8. Python Software Foundation. *xml.etree.ElementTree — The ElementTree XML API*. Lectura, representación y recorrido de documentos XML. ([Python documentation][cap10-ref8])

[cap10-ref1]: https://nmap.org/book/man-port-scanning-basics.html "Port Scanning Basics | Nmap Network Scanning"
[cap10-ref2]: https://nmap.org/book/man-target-specification.html "Target Specification | Nmap Network Scanning"
[cap10-ref3]: https://nmap.org/book/man-output.html "Output | Nmap Network Scanning"
[cap10-ref4]: https://nmap.org/book/man-version-detection.html "Service and Version Detection | Nmap Network Scanning"
[cap10-ref5]: https://nmap.org/book/man-nse.html "Nmap Scripting Engine (NSE) | Nmap Network Scanning"
[cap10-ref6]: https://nmap.org/nsedoc/scripts/ssh-hostkey.html "ssh-hostkey NSE script — Nmap Scripting Engine documentation"
[cap10-ref7]: https://nmap.org/book/output-formats-xml-output.html "XML Output (-oX) | Nmap Network Scanning"
[cap10-ref8]: https://docs.python.org/es/3/library/xml.etree.elementtree.html "xml.etree.ElementTree — The ElementTree XML API — documentación de Python - 3.14.6"
[cap10-ref9]: https://nmap.org/book/man.html "Chapter 15. Nmap Reference Guide"

---

## Capítulo 11. Automatización avanzada y concurrencia {#capitulo-11}

La concurrencia permite procesar múltiples tareas sin esperar a que cada una termine antes de iniciar la siguiente. En Kali Linux puede utilizarse para analizar archivos, consultar objetivos autorizados, procesar resultados de Nmap o generar informes en paralelo.

Ejecutar más tareas simultáneas no siempre reduce el tiempo total. Cada proceso consume CPU, memoria, descriptores de archivo y capacidad de entrada y salida. En operaciones de red, una concurrencia excesiva también puede saturar enlaces, generar pérdidas de paquetes o alterar los resultados.

Un diseño responsable debe establecer:

* Cantidad máxima de procesos simultáneos.
* Tiempo máximo por tarea.
* Lista validada de objetivos.
* Registro independiente de estados y errores.
* Reintentos limitados.
* Separación entre procesamiento y presentación.
* Códigos de salida documentados.
* Limpieza de procesos y archivos temporales.

### 11.1 Ejecución paralela controlada {#sec-11-1}

Bash inicia una tarea en segundo plano mediante `&`. La variable `$!` contiene el PID del último proceso iniciado de esta manera.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

procesar_objetivo() {
    local objetivo="$1"

    sleep 2
    printf 'Procesado: %s\n' "$objetivo"
}

procesar_objetivo "192.168.56.10" &
pid=$!

printf 'Proceso iniciado con PID %s\n' "$pid"

wait "$pid"

printf 'Proceso finalizado\n'
```

Para ejecutar varias tareas pueden conservarse sus PID en un array:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

declare -a procesos=()

procesar() {
    local objetivo="$1"

    sleep "$((RANDOM % 3 + 1))"
    printf '%s completado\n' "$objetivo"
}

for objetivo in \
    192.168.56.10 \
    192.168.56.20 \
    192.168.56.30; do

    procesar "$objetivo" &
    procesos+=("$!")
done

errores=0

for pid in "${procesos[@]}"; do
    if wait "$pid"; then
        printf 'PID %s terminó correctamente\n' "$pid"
    else
        estado=$?
        printf 'PID %s falló con código %s\n' \
            "$pid" "$estado" >&2
        errores=$((errores + 1))
    fi
done

if (( errores > 0 )); then
    printf 'Tareas fallidas: %s\n' "$errores" >&2
    exit 1
fi
```

Este modelo inicia todos los procesos al mismo tiempo. Para una lista grande debe imponerse un límite de concurrencia.

#### Límite mediante jobs y wait

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly MAX_PROCESOS=4

procesar() {
    local objetivo="$1"

    sleep 1
    printf '%s\n' "$objetivo"
}

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue

    procesar "$objetivo" &

    while (( $(jobs -pr | wc -l) >= MAX_PROCESOS )); do
        wait -n
    done
done < objetivos.txt

wait
```

`jobs -pr` devuelve los PID de los trabajos activos administrados por el shell. `wait -n` espera la finalización de cualquiera de los procesos pendientes.

Con `set -e`, un proceso que termine con error puede provocar que `wait -n` finalice el script. Para conservar el control debe evaluarse explícitamente:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly MAX_PROCESOS=3
errores=0

procesar() {
    local objetivo="$1"

    if [[ "$objetivo" == "192.168.56.20" ]]; then
        return 5
    fi

    sleep 1
    printf '%s procesado\n' "$objetivo"
}

esperar_uno() {
    if wait -n; then
        return 0
    else
        estado=$?
        printf 'Una tarea terminó con código %s\n' "$estado" >&2
        errores=$((errores + 1))
        return 0
    fi
}

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue

    procesar "$objetivo" &

    while (( $(jobs -pr | wc -l) >= MAX_PROCESOS )); do
        esperar_uno
    done
done < objetivos.txt

while (( $(jobs -pr | wc -l) > 0 )); do
    esperar_uno
done

if (( errores > 0 )); then
    exit 1
fi
```

#### Asociación entre procesos y objetivos

Las versiones modernas de Bash admiten `wait -n -p`, que almacena en una variable el identificador del trabajo terminado.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

declare -A objetivo_por_pid=()
readonly MAX_PROCESOS=3

procesar() {
    local objetivo="$1"

    sleep "$((RANDOM % 4 + 1))"
    printf '%s\n' "$objetivo"
}

esperar_tarea() {
    local pid_finalizado=""
    local estado

    if wait -n -p pid_finalizado; then
        estado=0
    else
        estado=$?
    fi

    printf 'Objetivo=%s PID=%s Estado=%s\n' \
        "${objetivo_por_pid[$pid_finalizado]}" \
        "$pid_finalizado" \
        "$estado"

    unset 'objetivo_por_pid[$pid_finalizado]'
}

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue

    procesar "$objetivo" &
    pid=$!

    objetivo_por_pid["$pid"]="$objetivo"

    if ((${#objetivo_por_pid[@]} >= MAX_PROCESOS)); then
        esperar_tarea
    fi
done < objetivos.txt

while ((${#objetivo_por_pid[@]} > 0)); do
    esperar_tarea
done
```

#### Paralelismo con xargs

`xargs` puede construir ejecuciones paralelas mediante `-P`. La opción `-n 1` limita cada ejecución a un argumento.

```bash
printf '%s\n' \
    192.168.56.10 \
    192.168.56.20 \
    192.168.56.30 |
xargs -r -n 1 -P 3 bash -c '
    objetivo="$1"
    printf "Procesando %s\n" "$objetivo"
    sleep 2
' _
```

Para procesar nombres con espacios, tabulaciones o saltos de línea debe utilizarse separación nula:

```bash
find resultados \
    -type f \
    -print0 |
xargs -0 -r -n 1 -P 4 sha256sum
```

Las funciones de Bash no están disponibles automáticamente dentro de un nuevo `bash -c`. Pueden exportarse:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

procesar() {
    local objetivo="$1"

    printf '%s\n' "$objetivo"
}

export -f procesar

xargs -r -n 1 -P 4 \
    bash -c 'procesar "$1"' _ \
    < objetivos.txt
```

Una alternativa más mantenible consiste en colocar la tarea en un script independiente:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly OBJETIVO="${1:?Falta el objetivo}"

printf 'Procesando %s\n' "$OBJETIVO"
```

Ejecución:

```bash
xargs -r -n 1 -P 4 \
    ./procesar_objetivo.sh \
    < objetivos.txt
```

#### Reconocimiento limitado en paralelo

El siguiente script realiza una comprobación ICMP sobre objetivos previamente validados:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly OBJETIVOS="${1:?Uso: $0 OBJETIVOS MAX_PROCESOS}"
readonly MAX_PROCESOS="${2:-4}"
readonly FECHA="$(date -u '+%Y%m%dT%H%M%SZ')"
readonly DIRECTORIO="${PWD}/paralelo_${FECHA}"

if [[ ! -f "$OBJETIVOS" ]]; then
    printf 'No existe el archivo: %s\n' "$OBJETIVOS" >&2
    exit 1
fi

if [[ ! "$MAX_PROCESOS" =~ ^[0-9]+$ ]] ||
   (( MAX_PROCESOS < 1 || MAX_PROCESOS > 16 )); then
    printf 'Límite de procesos no válido\n' >&2
    exit 1
fi

mkdir -p -- "$DIRECTORIO"

procesar_objetivo() {
    local objetivo="$1"
    local nombre="${objetivo//:/_}"
    local archivo="${DIRECTORIO}/${nombre}.tsv"
    local estado
    local codigo

    if timeout 3s ping -n -c 1 -W 1 "$objetivo" \
        > /dev/null 2>&1; then
        estado="responde"
        codigo=0
    else
        codigo=$?

        if (( codigo == 124 )); then
            estado="timeout"
        else
            estado="sin_respuesta"
        fi
    fi

    printf '%s\t%s\t%s\t%s\n' \
        "$(date -u --iso-8601=seconds)" \
        "$objetivo" \
        "$estado" \
        "$codigo" \
        > "$archivo"
}

export DIRECTORIO
export -f procesar_objetivo

xargs -r -n 1 -P "$MAX_PROCESOS" \
    bash -c 'procesar_objetivo "$1"' _ \
    < "$OBJETIVOS"

{
    printf 'fecha_utc\tobjetivo\testado\tcodigo\n'
    cat "$DIRECTORIO"/*.tsv
} > "$DIRECTORIO/resultados.tsv"

find "$DIRECTORIO" \
    -type f \
    ! -name SHA256SUMS \
    -print0 |
sort -z |
xargs -0 sha256sum \
    > "$DIRECTORIO/SHA256SUMS"
```

Cada proceso escribe en un archivo independiente. Esto evita que varias tareas modifiquen simultáneamente el mismo archivo.

### 11.2 Colas y control de recursos {#sec-11-2}

Una cola separa la lista de trabajos de los procesos que los ejecutan. Los trabajadores solicitan tareas, las procesan y registran el resultado sin conocer la lista completa.

Una implementación simple puede utilizar una FIFO creada mediante `mkfifo`.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly TRABAJADORES=3

directorio_temporal="$(mktemp -d)"
cola="${directorio_temporal}/cola"

limpiar() {
    rm -rf -- "$directorio_temporal"
}

trap limpiar EXIT

mkfifo -- "$cola"

trabajador() {
    local id="$1"
    local objetivo

    while IFS= read -r objetivo; do
        [[ -n "$objetivo" ]] || continue

        printf 'Trabajador %s procesa %s\n' \
            "$id" "$objetivo"

        sleep 1
    done < "$cola"
}

declare -a procesos=()

for ((id = 1; id <= TRABAJADORES; id++)); do
    trabajador "$id" &
    procesos+=("$!")
done

exec 3> "$cola"

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue
    printf '%s\n' "$objetivo" >&3
done < objetivos.txt

exec 3>&-

for pid in "${procesos[@]}"; do
    wait "$pid"
done
```

La FIFO distribuye cada línea a uno de los trabajadores. Cuando se cierra el descriptor de escritura, los lectores reciben fin de archivo y terminan.

#### Registro de resultados por trabajador

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly TRABAJADORES=4
readonly OBJETIVOS="${1:?Uso: $0 OBJETIVOS}"
readonly SALIDA="${PWD}/cola_$(date -u '+%Y%m%dT%H%M%SZ')"

temporal="$(mktemp -d)"
cola="${temporal}/cola"

limpiar() {
    local estado=$?

    trap - EXIT INT TERM

    rm -rf -- "$temporal"

    exit "$estado"
}

trap limpiar EXIT INT TERM

mkdir -p -- "$SALIDA"
mkfifo -- "$cola"

procesar() {
    local objetivo="$1"

    timeout 5s bash -c '
        objetivo="$1"
        sleep "$((RANDOM % 3 + 1))"
        printf "resultado para %s\n" "$objetivo"
    ' _ "$objetivo"
}

trabajador() {
    local id="$1"
    local objetivo
    local inicio
    local fin
    local estado
    local codigo
    local nombre

    while IFS= read -r objetivo; do
        [[ -n "$objetivo" ]] || continue

        nombre="${objetivo//:/_}"
        inicio="$(date +%s)"

        if procesar "$objetivo" \
            > "$SALIDA/${nombre}.stdout" \
            2> "$SALIDA/${nombre}.stderr"; then
            codigo=0
            estado="correcto"
        else
            codigo=$?

            if (( codigo == 124 )); then
                estado="timeout"
            else
                estado="error"
            fi
        fi

        fin="$(date +%s)"

        printf '%s\t%s\t%s\t%s\t%s\t%s\n' \
            "$id" \
            "$objetivo" \
            "$inicio" \
            "$fin" \
            "$estado" \
            "$codigo" \
            > "$SALIDA/${nombre}.estado"
    done < "$cola"
}

declare -a procesos=()

for ((id = 1; id <= TRABAJADORES; id++)); do
    trabajador "$id" &
    procesos+=("$!")
done

exec 3> "$cola"

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue
    printf '%s\n' "$objetivo" >&3
done < "$OBJETIVOS"

exec 3>&-

errores_trabajadores=0

for pid in "${procesos[@]}"; do
    if ! wait "$pid"; then
        errores_trabajadores=$((errores_trabajadores + 1))
    fi
done

{
    printf 'trabajador\tobjetivo\tinicio_epoch\tfin_epoch\testado\tcodigo\n'
    cat "$SALIDA"/*.estado
} > "$SALIDA/resumen.tsv"

if (( errores_trabajadores > 0 )); then
    printf 'Fallaron %s trabajadores\n' \
        "$errores_trabajadores" >&2
    exit 1
fi
```

Un fallo de una tarea se registra, pero no interrumpe al trabajador. El proceso continúa con el siguiente elemento de la cola.

#### Reintentos limitados

Los reintentos deben reservarse para errores transitorios y nunca ejecutarse de forma ilimitada.

```bash
reintentar() {
    local intentos="$1"
    local pausa="$2"
    shift 2

    local intento
    local estado

    for ((intento = 1; intento <= intentos; intento++)); do
        if "$@"; then
            return 0
        fi

        estado=$?

        printf 'Intento %s de %s falló con código %s\n' \
            "$intento" "$intentos" "$estado" >&2

        if (( intento < intentos )); then
            sleep "$pausa"
        fi
    done

    return "$estado"
}
```

Uso:

```bash
if reintentar 3 2 timeout 5s comando_informativo; then
    printf 'Operación completada\n'
else
    estado=$?
    printf 'Operación fallida: %s\n' "$estado" >&2
fi
```

No todos los códigos deben provocar un reintento. Un objetivo inválido, una falta de autorización o una dependencia ausente no se resolverán repitiendo la operación.

```bash
reintentar_selectivo() {
    local maximo="$1"
    shift

    local intento
    local estado

    for ((intento = 1; intento <= maximo; intento++)); do
        if "$@"; then
            return 0
        fi

        estado=$?

        case "$estado" in
            124 | 1)
                ;;
            2 | 126 | 127)
                return "$estado"
                ;;
            *)
                return "$estado"
                ;;
        esac

        sleep "$intento"
    done

    return "$estado"
}
```

#### Límites de CPU y memoria

`ulimit` permite establecer límites para el shell y sus procesos secundarios.

```bash
ulimit -n 1024
ulimit -u 128
ulimit -c 0
```

Los límites anteriores establecen:

```text
-n    Máximo de descriptores de archivo abiertos
-u    Máximo de procesos del usuario
-c    Tamaño máximo de archivos core
```

Los límites disponibles dependen del sistema y de los permisos del usuario:

```bash
ulimit -a
```

También puede utilizarse `nice` para reducir la prioridad de CPU:

```bash
nice -n 10 python3 analizar_resultados.py datos.json
```

`ionice` permite modificar la prioridad de entrada y salida cuando la herramienta y el sistema de archivos lo admiten:

```bash
ionice -c 2 -n 7 \
    sha256sum archivo_grande.img
```

Estas herramientas no reemplazan el límite explícito de concurrencia. Solamente complementan el control operativo.

#### Supervisión de carga

Un script puede reducir temporalmente la creación de nuevos procesos cuando la carga supera un umbral:

```bash
esperar_carga() {
    local maximo="$1"
    local carga

    while true; do
        carga="$(
            awk '{print $1}' /proc/loadavg
        )"

        if awk -v actual="$carga" -v limite="$maximo" \
            'BEGIN {exit !(actual <= limite)}'; then
            return 0
        fi

        printf 'Carga elevada: %s\n' "$carga" >&2
        sleep 2
    done
}
```

Uso:

```bash
esperar_carga 4.0
procesar_objetivo "$objetivo" &
```

La carga no representa únicamente uso de CPU. También puede aumentar por procesos bloqueados en entrada y salida. Debe interpretarse en relación con la cantidad de núcleos y el tipo de trabajo ejecutado.

### 11.3 Integración entre Bash y Python {#sec-11-3}

Bash resulta adecuado para orquestar comandos, manejar procesos y conectar herramientas mediante tuberías. Python ofrece estructuras de datos, validación, análisis de JSON, expresiones regulares y generación de reportes.

Una integración mantenible necesita una interfaz clara:

```text
Argumentos             Configuración de la operación
Entrada estándar       Flujo de datos
Salida estándar        Datos procesables
Salida de error        Diagnósticos
Código de retorno      Estado operativo
Archivos               Evidencia persistente
```

#### Bash como orquestador

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly ENTRADA="${1:?Uso: $0 ENTRADA SALIDA}"
readonly SALIDA="${2:?Falta la salida}"

if [[ ! -f "$ENTRADA" ]]; then
    printf 'No existe la entrada: %s\n' "$ENTRADA" >&2
    exit 1
fi

if [[ -e "$SALIDA" ]]; then
    printf 'La salida ya existe: %s\n' "$SALIDA" >&2
    exit 1
fi

python3 analizar.py \
    --entrada "$ENTRADA" \
    --salida "$SALIDA"
```

#### Python con argumentos y códigos de salida

```python
#!/usr/bin/env python3

import argparse
import json
import sys
from pathlib import Path


def cargar_json(ruta: Path) -> dict:
    try:
        with ruta.open("r", encoding="utf-8") as archivo:
            return json.load(archivo)
    except FileNotFoundError:
        raise ValueError(f"No existe el archivo: {ruta}")
    except json.JSONDecodeError as error:
        raise ValueError(f"JSON inválido: {error}") from error


def main() -> int:
    analizador = argparse.ArgumentParser()
    analizador.add_argument("--entrada", type=Path, required=True)
    analizador.add_argument("--salida", type=Path, required=True)

    argumentos = analizador.parse_args()

    if argumentos.salida.exists():
        print(
            f"La salida ya existe: {argumentos.salida}",
            file=sys.stderr,
        )
        return 3

    try:
        datos = cargar_json(argumentos.entrada)
    except ValueError as error:
        print(error, file=sys.stderr)
        return 2

    hosts = datos.get("hosts")

    if not isinstance(hosts, list):
        print(
            "El campo hosts no contiene una lista",
            file=sys.stderr,
        )
        return 4

    with argumentos.salida.open(
        "x",
        encoding="utf-8",
    ) as salida:
        for host in hosts:
            salida.write(
                json.dumps(
                    host,
                    ensure_ascii=False,
                    sort_keys=True,
                )
                + "\n"
            )

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Los códigos pueden documentarse:

```text
0    Operación correcta
2    Entrada inválida
3    El archivo de salida ya existe
4    Estructura de datos no válida
```

Bash puede interpretarlos:

```bash
set +e

python3 analizar.py \
    --entrada entrada.json \
    --salida salida.jsonl

estado=$?

set -e

case "$estado" in
    0)
        printf 'Análisis completado\n'
        ;;
    2)
        printf 'La entrada no es válida\n' >&2
        ;;
    3)
        printf 'La salida ya existe\n' >&2
        ;;
    4)
        printf 'La estructura JSON es incompatible\n' >&2
        ;;
    *)
        printf 'Error no documentado: %s\n' "$estado" >&2
        ;;
esac
```

#### Comunicación mediante entrada estándar

Python puede recibir datos desde una tubería:

```python
#!/usr/bin/env python3

import ipaddress
import sys


direcciones = set()

for numero, linea in enumerate(sys.stdin, start=1):
    valor = linea.strip()

    if not valor:
        continue

    try:
        direccion = ipaddress.ip_address(valor)
    except ValueError:
        print(
            f"Línea {numero}: dirección inválida: {valor}",
            file=sys.stderr,
        )
        continue

    direcciones.add(direccion)

for direccion in sorted(
    direcciones,
    key=lambda elemento: (
        elemento.version,
        int(elemento),
    ),
):
    print(direccion)
```

Uso:

```bash
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' \
    resultados.txt |
python3 normalizar_ip.py \
    > direcciones.txt
```

La salida estándar debe reservarse para datos que puedan consumir otros programas. Los mensajes informativos deben escribirse en la salida de error.

```python
print("Procesando archivo", file=sys.stderr)
print(json.dumps(resultado))
```

#### JSON Lines como interfaz

JSON Lines almacena un objeto JSON por línea. Facilita el procesamiento incremental sin cargar todo el documento en memoria.

Bash genera registros:

```bash
printf '%s\t%s\t%s\n' \
    "192.168.56.10" \
    "tcp" \
    "22"
```

Python los transforma:

```python
#!/usr/bin/env python3

import json
import sys


for numero, linea in enumerate(sys.stdin, start=1):
    campos = linea.rstrip("\n").split("\t")

    if len(campos) != 3:
        print(
            f"Línea {numero}: se esperaban tres campos",
            file=sys.stderr,
        )
        continue

    objetivo, protocolo, puerto = campos

    try:
        puerto_entero = int(puerto)
    except ValueError:
        print(
            f"Línea {numero}: puerto inválido",
            file=sys.stderr,
        )
        continue

    registro = {
        "objetivo": objetivo,
        "protocolo": protocolo,
        "puerto": puerto_entero,
    }

    print(
        json.dumps(
            registro,
            ensure_ascii=False,
            sort_keys=True,
        )
    )
```

Ejecución:

```bash
awk -F '\t' '
NR > 1 && $6 == "open" {
    print $1, $4, $5
}
' OFS=$'\t' puertos.tsv |
python3 tsv_a_jsonl.py \
    > puertos.jsonl
```

#### Python como trabajador concurrente

Python puede administrar un conjunto limitado de procesos mediante `concurrent.futures`.

```python
#!/usr/bin/env python3

import argparse
import concurrent.futures
import json
import subprocess
import sys
import time
from pathlib import Path
from typing import Any


def procesar(objetivo: str) -> dict[str, Any]:
    inicio = time.time()

    try:
        resultado = subprocess.run(
            [
                "ping",
                "-n",
                "-c",
                "1",
                "-W",
                "1",
                objetivo,
            ],
            capture_output=True,
            text=True,
            timeout=3,
            check=False,
        )

        estado = (
            "responde"
            if resultado.returncode == 0
            else "sin_respuesta"
        )

        codigo = resultado.returncode
        error = resultado.stderr.strip()

    except subprocess.TimeoutExpired:
        estado = "timeout"
        codigo = 124
        error = "Tiempo máximo superado"

    fin = time.time()

    return {
        "objetivo": objetivo,
        "estado": estado,
        "codigo": codigo,
        "duracion_segundos": round(fin - inicio, 3),
        "error": error,
    }


def cargar_objetivos(ruta: Path) -> list[str]:
    with ruta.open("r", encoding="utf-8") as archivo:
        return [
            linea.strip()
            for linea in archivo
            if linea.strip()
        ]


def main() -> int:
    analizador = argparse.ArgumentParser()
    analizador.add_argument("objetivos", type=Path)
    analizador.add_argument(
        "--trabajadores",
        type=int,
        default=4,
    )

    argumentos = analizador.parse_args()

    if not 1 <= argumentos.trabajadores <= 16:
        print(
            "El número de trabajadores debe estar entre 1 y 16",
            file=sys.stderr,
        )
        return 2

    try:
        objetivos = cargar_objetivos(argumentos.objetivos)
    except OSError as error:
        print(error, file=sys.stderr)
        return 1

    with concurrent.futures.ThreadPoolExecutor(
        max_workers=argumentos.trabajadores
    ) as ejecutor:
        futuros = {
            ejecutor.submit(procesar, objetivo): objetivo
            for objetivo in objetivos
        }

        for futuro in concurrent.futures.as_completed(futuros):
            objetivo = futuros[futuro]

            try:
                resultado = futuro.result()
            except Exception as error:
                resultado = {
                    "objetivo": objetivo,
                    "estado": "error_interno",
                    "codigo": 1,
                    "error": str(error),
                }

            print(
                json.dumps(
                    resultado,
                    ensure_ascii=False,
                    sort_keys=True,
                )
            )

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Bash puede orquestarlo:

```bash
python3 trabajador_concurrente.py \
    objetivos.txt \
    --trabajadores 4 \
    > resultados.jsonl \
    2> errores.log
```

### 11.4 Manejo avanzado de errores {#sec-11-4}

La combinación habitual:

```bash
set -Eeuo pipefail
```

activa varias opciones:

```text
-e           Termina ante determinados errores
-E           Hereda ERR en funciones y subshells
-u           Rechaza variables no definidas
-o pipefail  Detecta errores dentro de pipelines
```

Estas opciones mejoran la detección de fallos, pero no reemplazan las validaciones explícitas.

#### Efectos de set -e

```bash
#!/usr/bin/env bash

set -e

false

printf 'Esta línea no se ejecuta\n'
```

Sin embargo, `set -e` presenta excepciones en contextos condicionales:

```bash
#!/usr/bin/env bash

set -e

if false; then
    printf 'Correcto\n'
else
    printf 'El comando falló, pero el script continúa\n'
fi
```

También puede utilizarse con `||` para tratar el error:

```bash
comando || {
    estado=$?
    printf 'El comando falló: %s\n' "$estado" >&2
}
```

Una función cuyo fallo debe analizarse debe llamarse dentro de una condición:

```bash
if ejecutar_tarea; then
    printf 'Tarea correcta\n'
else
    estado=$?
    printf 'Tarea fallida: %s\n' "$estado" >&2
fi
```

#### Variables no definidas

Con `set -u`, acceder a una variable inexistente termina el script:

```bash
#!/usr/bin/env bash

set -u

printf '%s\n' "$VARIABLE_INEXISTENTE"
```

Pueden utilizarse expansiones seguras:

```bash
valor="${VARIABLE_OPCIONAL:-predeterminado}"
```

Para exigir una variable:

```bash
archivo="${1:?Debe indicar un archivo}"
```

Para distinguir entre variable ausente y vacía:

```bash
if [[ -v CONFIGURACION ]]; then
    printf 'La variable existe\n'
fi
```

Los arrays vacíos y las versiones antiguas de Bash pueden presentar diferencias con `set -u`. Conviene inicializarlos:

```bash
declare -a procesos=()
declare -A estados=()
```

#### Errores en pipelines

Sin `pipefail`, el código de una tubería corresponde normalmente al último comando:

```bash
set +o pipefail

false | true

printf 'Código: %s\n' "$?"
```

Con `pipefail`, se informa un fallo de cualquiera de sus componentes:

```bash
set -o pipefail

false | true

printf 'Código: %s\n' "$?"
```

El array `PIPESTATUS` conserva el código de cada componente:

```bash
set +e

comando_1 |
comando_2 |
comando_3

estados=("${PIPESTATUS[@]}")

set -e

printf 'Comando 1: %s\n' "${estados[0]}"
printf 'Comando 2: %s\n' "${estados[1]}"
printf 'Comando 3: %s\n' "${estados[2]}"
```

`PIPESTATUS` debe copiarse inmediatamente, porque cualquier comando posterior modifica su contenido.

#### Captura de errores

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

registrar_error() {
    local estado="$1"
    local linea="$2"
    local comando="$3"
    local funcion="$4"

    printf '[ERROR] código=%s línea=%s función=%s comando=%q\n' \
        "$estado" \
        "$linea" \
        "$funcion" \
        "$comando" \
        >&2
}

trap '
    registrar_error \
        "$?" \
        "$LINENO" \
        "$BASH_COMMAND" \
        "${FUNCNAME[0]:-principal}"
' ERR

false
```

El `trap ERR` sirve para diagnóstico, pero no debe asumir que conoce completamente el estado de la aplicación. La recuperación debe implementarse cerca de la operación que puede fallar.

#### Funciones de recuperación

```bash
ejecutar_operacion() {
    local entrada="$1"
    local salida="$2"
    local temporal

    temporal="$(mktemp)"

    limpiar_operacion() {
        rm -f -- "$temporal"
    }

    if ! comando "$entrada" > "$temporal"; then
        estado=$?
        limpiar_operacion
        return "$estado"
    fi

    if [[ ! -s "$temporal" ]]; then
        limpiar_operacion
        return 10
    fi

    if ! mv -n -- "$temporal" "$salida"; then
        estado=$?
        limpiar_operacion
        return "$estado"
    fi

    return 0
}
```

El uso anterior contiene un detalle importante: cuando se utiliza `! comando`, el valor de `$?` dentro del bloque corresponde al resultado negado. Para conservar el código original es preferible desactivar temporalmente `errexit`:

```bash
ejecutar_operacion() {
    local entrada="$1"
    local salida="$2"
    local temporal
    local estado

    temporal="$(mktemp)"

    set +e
    comando "$entrada" > "$temporal"
    estado=$?
    set -e

    if (( estado != 0 )); then
        rm -f -- "$temporal"
        return "$estado"
    fi

    if [[ ! -s "$temporal" ]]; then
        rm -f -- "$temporal"
        return 10
    fi

    mv -n -- "$temporal" "$salida"
}
```

Otra forma es ejecutar el comando directamente dentro de `if`:

```bash
if comando "$entrada" > "$temporal"; then
    estado=0
else
    estado=$?
fi
```

#### Sustituciones de comandos

Los errores dentro de una sustitución pueden perderse si no se verifican:

```bash
resultado="$(comando)"
```

Debe comprobarse el estado:

```bash
if resultado="$(comando)"; then
    printf '%s\n' "$resultado"
else
    estado=$?
    printf 'El comando falló: %s\n' "$estado" >&2
fi
```

Una sustitución también elimina los saltos de línea finales. No debe utilizarse para almacenar grandes volúmenes de datos. Para ello es preferible un archivo temporal o una tubería.

#### Lectura segura

Con `set -e`, algunos bucles pueden finalizar con estados inesperados si la última línea no termina en salto de línea. Una forma robusta es:

```bash
while IFS= read -r linea || [[ -n "$linea" ]]; do
    printf '%s\n' "$linea"
done < archivo.txt
```

Para datos delimitados por caracteres nulos:

```bash
while IFS= read -r -d '' archivo; do
    printf '%s\n' "$archivo"
done < <(
    find resultados -type f -print0
)
```

#### Script integrado

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

readonly OBJETIVOS="${1:?Uso: $0 OBJETIVOS}"
readonly MAX_PROCESOS="${MAX_PROCESOS:-4}"
readonly SALIDA="${PWD}/ejecucion_$(date -u '+%Y%m%dT%H%M%SZ')"

declare -A objetivo_por_pid=()
directorio_temporal=""

registrar() {
    local nivel="$1"
    shift

    printf '[%s] [%s] %s\n' \
        "$(date -u --iso-8601=seconds)" \
        "$nivel" \
        "$*" |
        tee -a -- "$SALIDA/operacion.log" >&2
}

terminar_procesos() {
    local pid

    for pid in "${!objetivo_por_pid[@]}"; do
        if kill -0 "$pid" 2>/dev/null; then
            kill -TERM "$pid" 2>/dev/null || true
        fi
    done

    for pid in "${!objetivo_por_pid[@]}"; do
        wait "$pid" 2>/dev/null || true
    done
}

limpiar() {
    local estado=$?

    trap - EXIT INT TERM HUP ERR

    terminar_procesos

    if [[ -n "$directorio_temporal" &&
          -d "$directorio_temporal" ]]; then
        rm -rf -- "$directorio_temporal"
    fi

    exit "$estado"
}

error_global() {
    local estado=$?
    local linea="$1"
    local comando="$2"

    registrar ERROR \
        "Código=$estado Línea=$linea Comando=$comando"

    return "$estado"
}

trap limpiar EXIT INT TERM HUP
trap 'error_global "$LINENO" "$BASH_COMMAND"' ERR

if [[ ! -f "$OBJETIVOS" ]]; then
    printf 'No existe el archivo: %s\n' "$OBJETIVOS" >&2
    exit 1
fi

if [[ ! "$MAX_PROCESOS" =~ ^[0-9]+$ ]] ||
   (( MAX_PROCESOS < 1 || MAX_PROCESOS > 16 )); then
    printf 'MAX_PROCESOS debe estar entre 1 y 16\n' >&2
    exit 1
fi

mkdir -p -- "$SALIDA"
directorio_temporal="$(mktemp -d)"

procesar() {
    local objetivo="$1"
    local nombre="${objetivo//:/_}"
    local temporal="${directorio_temporal}/${nombre}.json"
    local destino="${SALIDA}/${nombre}.json"
    local estado

    if timeout 5s python3 analizar_objetivo.py \
        "$objetivo" \
        > "$temporal" \
        2> "${SALIDA}/${nombre}.stderr"; then
        estado=0
    else
        estado=$?
    fi

    if (( estado == 0 )) && [[ -s "$temporal" ]]; then
        mv -n -- "$temporal" "$destino"
    else
        rm -f -- "$temporal"
    fi

    printf '%s\t%s\t%s\n' \
        "$objetivo" \
        "$estado" \
        "$(date -u --iso-8601=seconds)" \
        > "${SALIDA}/${nombre}.estado"

    return "$estado"
}

esperar_tarea() {
    local pid=""
    local estado
    local objetivo

    if wait -n -p pid; then
        estado=0
    else
        estado=$?
    fi

    objetivo="${objetivo_por_pid[$pid]}"
    unset 'objetivo_por_pid[$pid]'

    registrar INFO \
        "Objetivo=$objetivo PID=$pid Código=$estado"

    return 0
}

while IFS= read -r objetivo || [[ -n "$objetivo" ]]; do
    [[ -n "$objetivo" ]] || continue

    procesar "$objetivo" &
    pid=$!

    objetivo_por_pid["$pid"]="$objetivo"

    if ((${#objetivo_por_pid[@]} >= MAX_PROCESOS)); then
        esperar_tarea
    fi
done < "$OBJETIVOS"

while ((${#objetivo_por_pid[@]} > 0)); do
    esperar_tarea
done

{
    printf 'objetivo\tcodigo\tfecha_utc\n'
    cat "$SALIDA"/*.estado
} > "$SALIDA/resumen.tsv"

find "$SALIDA" \
    -type f \
    ! -name SHA256SUMS \
    -print0 |
sort -z |
xargs -0 sha256sum \
    > "$SALIDA/SHA256SUMS"

registrar INFO "Procesamiento finalizado"
```

Este diseño aplica:

* Concurrencia máxima configurable.
* Asociación entre PID y objetivo.
* Tiempo máximo por tarea.
* Archivos independientes por proceso.
* Publicación de resultados únicamente cuando son válidos.
* Registro de códigos de salida.
* Terminación de procesos secundarios.
* Eliminación de temporales.
* Manifiesto SHA-256.

### Referencias

1. Free Software Foundation. *GNU Bash Reference Manual*. Secciones sobre ejecución asíncrona, control de trabajos, `wait`, arrays, opciones del shell, `trap`, tuberías, códigos de salida y parámetros especiales.

2. Free Software Foundation. *GNU Findutils Manual*. Documentación de `xargs`, ejecución paralela mediante `-P` y procesamiento de entradas delimitadas por caracteres nulos.

3. IEEE y The Open Group. *POSIX Shell Command Language*. Especificaciones sobre comandos asíncronos, redirecciones, tuberías, señales y estados de finalización.

4. Python Software Foundation. *Python Standard Library*. Documentación de `argparse`, `subprocess`, `concurrent.futures`, `json`, `ipaddress`, `tempfile` y `pathlib`.

5. Kerrisk, Michael. *The Linux Programming Interface*. No Starch Press, 2010. Procesos, grupos de procesos, señales, FIFOs, límites de recursos y comunicación entre procesos.

6. Free Software Foundation. *GNU Coreutils Manual*. Documentación de `timeout`, `mktemp`, `nice`, `sha256sum`, `sort` y utilidades relacionadas con control operativo.

7. Linux manual pages project. *getrlimit(2), setrlimit(2), nice(1), ionice(1), proc(5) y mkfifo(1)*. Límites de recursos, prioridades, carga del sistema y colas FIFO.

---

## Capítulo 12. Proyecto final: Framework de auditoría en Bash {#capitulo-12}

El proyecto final integra los mecanismos desarrollados a lo largo del libro en una herramienta modular para evaluaciones autorizadas desde Kali Linux. El framework administrará el alcance, validará objetivos, ejecutará reconocimiento y escaneos informativos, conservará evidencias, registrará cada acción y producirá informes estructurados.

La herramienta no incorporará explotación automática. Su función será recopilar y organizar información técnica para que el auditor pueda revisarla manualmente dentro de los límites definidos por la autorización.

### 12.1 Arquitectura del framework {#sec-12-1}

El framework se denominará `SecretBash Framework` y utilizará la siguiente estructura:

```text
secretbash-framework/
├── bin/
│   └── secretbash
├── config/
│   ├── framework.conf
│   ├── scope.json
│   ├── targets.txt
│   └── exclusions.txt
├── lib/
│   ├── core.sh
│   ├── config.sh
│   ├── logging.sh
│   ├── dependencies.sh
│   └── evidence.sh
├── modules/
│   ├── local_inventory.sh
│   ├── dns_recon.sh
│   ├── host_discovery.sh
│   └── nmap_scan.sh
├── python/
│   ├── scope_guard.py
│   └── report_generator.py
├── tests/
│   ├── test_scope_guard.py
│   └── test_framework.sh
├── cases/
├── docs/
├── VERSION
├── install.sh
└── Makefile
```

Cada directorio tendrá una responsabilidad específica:

```text
bin/        Punto de entrada del framework
config/     Configuración, alcance, objetivos y exclusiones
lib/        Funciones reutilizables de Bash
modules/    Acciones operativas independientes
python/     Validación y procesamiento estructurado
tests/      Pruebas automatizadas
cases/      Evidencias generadas por cada evaluación
docs/       Documentación de instalación y uso
```

La separación evita que la validación, el escaneo, el registro y la generación de informes queden mezclados dentro de un único script. Bash permite definir funciones, arrays, parámetros posicionales y rutinas de control, pero opciones como `set -e` poseen excepciones contextuales y `pipefail` está desactivado de forma predeterminada. Por ello, cada módulo combinará modo estricto con verificaciones explícitas. ([GNU][cap12-ref1])

El archivo `config/framework.conf` contendrá parámetros operativos simples:

```text
MAX_WORKERS=4
COMMAND_TIMEOUT=300
NMAP_PROFILE=services
TOP_PORTS=100
CASE_BASE=cases
```

Los valores no se cargarán mediante `source`, porque un archivo de configuración modificado podría ejecutar instrucciones del shell. La biblioteca `lib/config.sh` analizará solamente claves conocidas:

```bash
#!/usr/bin/env bash

load_config() {
    local archivo="$1"
    local clave
    local valor

    [[ -f "$archivo" ]] || {
        printf 'No existe la configuración: %s\n' "$archivo" >&2
        return 1
    }

    while IFS='=' read -r clave valor || [[ -n "$clave" ]]; do
        clave="${clave%%[[:space:]]*}"
        valor="${valor#"${valor%%[![:space:]]*}"}"
        valor="${valor%"${valor##*[![:space:]]}"}"

        [[ -n "$clave" ]] || continue
        [[ "$clave" == \#* ]] && continue

        case "$clave" in
            MAX_WORKERS)
                MAX_WORKERS="$valor"
                ;;
            COMMAND_TIMEOUT)
                COMMAND_TIMEOUT="$valor"
                ;;
            NMAP_PROFILE)
                NMAP_PROFILE="$valor"
                ;;
            TOP_PORTS)
                TOP_PORTS="$valor"
                ;;
            CASE_BASE)
                CASE_BASE="$valor"
                ;;
            *)
                printf 'Clave desconocida: %s\n' "$clave" >&2
                return 1
                ;;
        esac
    done < "$archivo"

    [[ "${MAX_WORKERS:-}" =~ ^[0-9]+$ ]] || return 1
    (( MAX_WORKERS >= 1 && MAX_WORKERS <= 16 )) || return 1

    [[ "${COMMAND_TIMEOUT:-}" =~ ^[0-9]+$ ]] || return 1
    (( COMMAND_TIMEOUT >= 10 && COMMAND_TIMEOUT <= 3600 )) || return 1

    [[ "${TOP_PORTS:-}" =~ ^[0-9]+$ ]] || return 1
    (( TOP_PORTS >= 1 && TOP_PORTS <= 1000 )) || return 1

    case "${NMAP_PROFILE:-}" in
        basic | services)
            ;;
        *)
            return 1
            ;;
    esac

    [[ "${CASE_BASE:-}" =~ ^[A-Za-z0-9][A-Za-z0-9._/-]{0,127}$ ]] ||
        return 1

    local canonical_root
    local canonical_case_base
    canonical_root="$(realpath -m -- "$FRAMEWORK_ROOT")" || return 1
    canonical_case_base="$(realpath -m -- "$FRAMEWORK_ROOT/$CASE_BASE")" || return 1
    [[ "$canonical_case_base" == "$canonical_root"/* ]] || return 1
    CASE_BASE="${canonical_case_base#"$canonical_root"/}"
}
```

La biblioteca `lib/core.sh` administrará rutas, errores, directorios temporales y procesos secundarios:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
umask 077

FRAMEWORK_ROOT="$(
    cd -- "$(dirname -- "${BASH_SOURCE[0]}")/.." &&
    pwd -P
)"

CASE_DIR=""
TEMP_DIR=""
declare -a CHILD_PIDS=()

die() {
    local mensaje="$1"
    local codigo="${2:-1}"

    printf 'ERROR: %s\n' "$mensaje" >&2
    exit "$codigo"
}

require_file() {
    local archivo="$1"

    [[ -f "$archivo" ]] ||
        die "No existe el archivo: $archivo"
}

require_directory() {
    local directorio="$1"

    [[ -d "$directorio" ]] ||
        die "No existe el directorio: $directorio"
}

create_case() {
    local nombre="$1"
    local fecha

    [[ "$nombre" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$ ]] ||
        die "Nombre de caso no válido"
    [[ "$nombre" != "." && "$nombre" != ".." ]] ||
        die "Nombre de caso no válido"

    local canonical_root
    local canonical_case_base
    canonical_root="$(realpath -m -- "$FRAMEWORK_ROOT")" ||
        die "No se pudo resolver la raíz"
    canonical_case_base="$(realpath -m -- "$FRAMEWORK_ROOT/$CASE_BASE")" ||
        die "No se pudo resolver CASE_BASE"
    [[ "$canonical_case_base" == "$canonical_root"/* ]] ||
        die "CASE_BASE fuera del framework"

    fecha="$(date -u '+%Y%m%dT%H%M%SZ')"
    CASE_DIR="${canonical_case_base}/${nombre}_${fecha}"

    mkdir -p -- \
        "$CASE_DIR/evidence/raw" \
        "$CASE_DIR/evidence/processed" \
        "$CASE_DIR/logs" \
        "$CASE_DIR/reports" \
        "$CASE_DIR/runtime"

    TEMP_DIR="$(
        mktemp -d "${TMPDIR:-/tmp}/secretbash.XXXXXXXX"
    )"
}

register_pid() {
    local pid="$1"
    CHILD_PIDS+=("$pid")
}

stop_children() {
    local pid

    for pid in "${CHILD_PIDS[@]}"; do
        if kill -0 "$pid" 2>/dev/null; then
            kill -TERM "$pid" 2>/dev/null || true
        fi
    done

    for pid in "${CHILD_PIDS[@]}"; do
        wait "$pid" 2>/dev/null || true
    done
}

cleanup() {
    local estado=$?

    trap - EXIT INT TERM HUP
    stop_children

    if [[ -n "$TEMP_DIR" && -d "$TEMP_DIR" ]]; then
        rm -rf -- "$TEMP_DIR"
    fi

    exit "$estado"
}

trap cleanup EXIT INT TERM HUP
```

La biblioteca `lib/dependencies.sh` verificará las herramientas requeridas:

```bash
#!/usr/bin/env bash

require_command() {
    local comando="$1"

    command -v -- "$comando" >/dev/null 2>&1 ||
        die "Dependencia no disponible: $comando"
}

check_dependencies() {
    local comando

    for comando in \
        bash \
        date \
        dig \
        find \
        ip \
        nmap \
        python3 \
        sha256sum \
        sort \
        timeout; do

        require_command "$comando"
    done
}
```

El punto de entrada `bin/secretbash` ofrecerá subcomandos separados:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly ROOT="$(
    cd -- "$(dirname -- "${BASH_SOURCE[0]}")/.." &&
    pwd -P
)"

source "$ROOT/lib/core.sh"
source "$ROOT/lib/config.sh"
source "$ROOT/lib/logging.sh"
source "$ROOT/lib/dependencies.sh"
source "$ROOT/lib/evidence.sh"
source "$ROOT/modules/local_inventory.sh"
source "$ROOT/modules/dns_recon.sh"
source "$ROOT/modules/host_discovery.sh"
source "$ROOT/modules/nmap_scan.sh"

usage() {
    cat <<'EOF'
Uso:
  secretbash validate
  secretbash run NOMBRE_CASO
  secretbash report DIRECTORIO_CASO
  secretbash verify DIRECTORIO_CASO
EOF
}

main() {
    local accion="${1:-}"

    load_config "$ROOT/config/framework.conf"
    check_dependencies

    case "$accion" in
        validate)
            python3 "$ROOT/python/scope_guard.py" \
                validate \
                --scope "$ROOT/config/scope.json" \
                --targets "$ROOT/config/targets.txt"
            ;;

        run)
            local nombre="${2:?Debe indicar el nombre del caso}"

            create_case "$nombre"
            initialize_log
            validate_case_targets
            run_local_inventory
            run_dns_recon
            run_host_discovery
            run_nmap_scan
            generate_reports
            log_event INFO framework "-" completed \
                "Ejecución finalizada"
            create_manifest
            ;;

        report)
            local caso="${2:?Debe indicar el directorio del caso}"
            CASE_DIR="$(realpath -- "$caso")"
            generate_reports
            create_manifest
            ;;

        verify)
            local caso="${2:?Debe indicar el directorio del caso}"
            verify_manifest "$caso"
            ;;

        *)
            usage
            return 2
            ;;
    esac
}

main "$@"
```

Los módulos se cargan antes de invocar `main`, tal como muestra el punto de entrada. De ese modo, todas las funciones operativas existen antes de que el selector de subcomandos pueda utilizarlas.

Cada módulo recibirá sus entradas mediante argumentos o variables previamente validadas. Ningún módulo modificará directamente la configuración ni decidirá por sí mismo qué objetivos forman parte del alcance.

### 12.2 Gestión de alcance y objetivos {#sec-12-2}

El archivo `config/scope.json` describirá las redes, hosts, dominios y exclusiones autorizadas:

```json
{
  "networks": [
    "192.168.56.0/24",
    "10.10.20.0/28",
    "2001:db8:56::/120"
  ],
  "hosts": [
    "192.168.56.10",
    "192.168.56.20"
  ],
  "domains": [
    "laboratorio.example",
    "servicios.laboratorio.example"
  ],
  "exclude": [
    "192.168.56.1",
    "192.168.56.254"
  ]
}
```

Los objetivos solicitados se almacenarán en `config/targets.txt`:

```text
192.168.56.10
192.168.56.20
servidor.laboratorio.example
```

El validador `python/scope_guard.py` comprobará direcciones, dominios, pertenencia a redes y exclusiones:

```python
#!/usr/bin/env python3

import argparse
import ipaddress
import json
import socket
import sys
from pathlib import Path
from typing import Any


IPAddress = ipaddress.IPv4Address | ipaddress.IPv6Address
IPNetwork = ipaddress.IPv4Network | ipaddress.IPv6Network


def load_json(path: Path) -> dict[str, Any]:
    try:
        with path.open("r", encoding="utf-8") as file:
            data = json.load(file)
    except OSError as error:
        raise ValueError(f"No se pudo leer {path}: {error}") from error
    except json.JSONDecodeError as error:
        raise ValueError(f"JSON inválido en {path}: {error}") from error

    if not isinstance(data, dict):
        raise ValueError("El alcance debe ser un objeto JSON")

    return data


def load_lines(path: Path) -> list[str]:
    try:
        with path.open("r", encoding="utf-8") as file:
            return [
                value
                for line in file
                if (value := line.partition("#")[0].strip())
            ]
    except OSError as error:
        raise ValueError(f"No se pudo leer {path}: {error}") from error


def build_scope(data: dict[str, Any]) -> tuple[
    list[IPNetwork],
    set[IPAddress],
    set[str],
    set[IPAddress],
]:
    try:
        networks = [
            ipaddress.ip_network(value, strict=True)
            for value in data.get("networks", [])
        ]
        hosts = {
            ipaddress.ip_address(value)
            for value in data.get("hosts", [])
        }
        excluded = {
            ipaddress.ip_address(value)
            for value in data.get("exclude", [])
        }
    except ValueError as error:
        raise ValueError(f"Alcance IP inválido: {error}") from error

    domains = {
        value.lower().rstrip(".")
        for value in data.get("domains", [])
    }

    if not networks and not hosts and not domains:
        raise ValueError("El alcance está vacío")

    return networks, hosts, domains, excluded


def ip_allowed(
    address: IPAddress,
    networks: list[IPNetwork],
    hosts: set[IPAddress],
    excluded: set[IPAddress],
) -> bool:
    if address in excluded:
        return False

    if address in hosts:
        return True

    return any(
        address.version == network.version and address in network
        for network in networks
    )


def domain_allowed(domain: str, domains: set[str]) -> bool:
    normalized = domain.lower().rstrip(".")

    return any(
        normalized == allowed
        or normalized.endswith("." + allowed)
        for allowed in domains
    )


def resolve_domain(domain: str) -> set[IPAddress]:
    addresses: set[IPAddress] = set()

    try:
        results = socket.getaddrinfo(
            domain,
            None,
            type=socket.SOCK_STREAM,
        )
    except socket.gaierror as error:
        raise ValueError(
            f"No fue posible resolver {domain}: {error}"
        ) from error

    for result in results:
        addresses.add(ipaddress.ip_address(result[4][0]))

    if not addresses:
        raise ValueError(f"Resolución vacía para {domain}")

    return addresses


def validate_targets(
    scope_path: Path,
    targets_path: Path,
    output_path: Path | None,
    mapping_path: Path | None,
) -> int:
    scope = load_json(scope_path)
    networks, hosts, domains, excluded = build_scope(scope)
    targets = load_lines(targets_path)

    valid_addresses: set[IPAddress] = set()
    mappings: list[dict[str, str]] = []
    errors: list[str] = []

    for target in targets:
        try:
            address = ipaddress.ip_address(target)
        except ValueError:
            normalized = target.lower().rstrip(".")

            if not domain_allowed(normalized, domains):
                errors.append(f"Dominio fuera de alcance: {target}")
                continue

            try:
                resolved = resolve_domain(normalized)
            except ValueError as error:
                errors.append(str(error))
                continue

            rejected = [
                address
                for address in resolved
                if not ip_allowed(
                    address,
                    networks,
                    hosts,
                    excluded,
                )
            ]

            if rejected:
                errors.append(
                    f"{target} resolvió fuera del alcance: "
                    + ", ".join(map(str, rejected))
                )
                continue

            for address in resolved:
                valid_addresses.add(address)
                mappings.append(
                    {
                        "target": target,
                        "address": str(address),
                        "type": "domain",
                    }
                )
        else:
            if not ip_allowed(address, networks, hosts, excluded):
                errors.append(f"Dirección fuera de alcance: {address}")
                continue

            valid_addresses.add(address)
            mappings.append(
                {
                    "target": target,
                    "address": str(address),
                    "type": "ip",
                }
            )

    if errors:
        for error in errors:
            print(error, file=sys.stderr)
        return 1

    for address in sorted(
        valid_addresses,
        key=lambda item: (item.version, int(item)),
    ):
        print(address)

    if output_path is not None:
        if output_path.exists():
            raise ValueError(f"La salida ya existe: {output_path}")

        output_path.write_text(
            "".join(
                f"{address}\n"
                for address in sorted(
                    valid_addresses,
                    key=lambda item: (
                        item.version,
                        int(item),
                    ),
                )
            ),
            encoding="utf-8",
        )

    if mapping_path is not None:
        if mapping_path.exists():
            raise ValueError(f"La salida ya existe: {mapping_path}")

        with mapping_path.open("x", encoding="utf-8") as file:
            for mapping in mappings:
                file.write(
                    json.dumps(
                        mapping,
                        ensure_ascii=False,
                        sort_keys=True,
                    )
                    + "\n"
                )

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Valida objetivos contra un alcance autorizado"
    )
    subparsers = parser.add_subparsers(
        dest="command",
        required=True,
    )

    validate_parser = subparsers.add_parser("validate")
    validate_parser.add_argument("--scope", type=Path, required=True)
    validate_parser.add_argument("--targets", type=Path, required=True)
    validate_parser.add_argument("--output", type=Path)
    validate_parser.add_argument("--mapping", type=Path)

    arguments = parser.parse_args()

    try:
        return validate_targets(
            arguments.scope,
            arguments.targets,
            arguments.output,
            arguments.mapping,
        )
    except ValueError as error:
        print(error, file=sys.stderr)
        return 2


if __name__ == "__main__":
    raise SystemExit(main())
```

La validación se ejecutará antes de cualquier módulo operativo:

```bash
validate_case_targets() {
    local output="$CASE_DIR/runtime/authorized_targets.txt"
    local mapping="$CASE_DIR/runtime/target_mapping.jsonl"

    log_event INFO scope "-" started \
        "Validación de objetivos"

    if python3 "$FRAMEWORK_ROOT/python/scope_guard.py" \
        validate \
        --scope "$FRAMEWORK_ROOT/config/scope.json" \
        --targets "$FRAMEWORK_ROOT/config/targets.txt" \
        --output "$output" \
        --mapping "$mapping"; then

        log_event INFO scope "-" success \
            "Objetivos autorizados"
    else
        local status=$?

        log_event ERROR scope "-" rejected \
            "Validación fallida con código $status"

        return "$status"
    fi
}
```

Los módulos `modules/dns_recon.sh` y `modules/host_discovery.sh` trabajan exclusivamente con la lista autorizada generada por el validador:

```bash
#!/usr/bin/env bash

run_dns_recon() {
    local targets="$CASE_DIR/runtime/authorized_targets.txt"
    local output="$CASE_DIR/evidence/raw/reverse_dns.tsv"
    local target
    local name

    require_file "$targets"
    printf 'address\tname\n' > "$output"

    while IFS= read -r target || [[ -n "$target" ]]; do
        [[ -n "$target" ]] || continue
        name="$(dig +short -x "$target" | head -n 1)" || name=""
        printf '%s\t%s\n' "$target" "$name" >> "$output"
    done < "$targets"

    log_event INFO dns "-" success \
        "Resolución inversa guardada en $output"
}
```

```bash
#!/usr/bin/env bash

run_host_discovery() {
    local targets="$CASE_DIR/runtime/authorized_targets.txt"
    local exclusions="$FRAMEWORK_ROOT/config/exclusions.txt"
    local base="$CASE_DIR/evidence/raw/host_discovery"

    require_file "$targets"
    require_file "$exclusions"

    declare -a command=(
        nmap
        -sn
        -n
        --max-retries 1
        --host-timeout 30s
        -iL "$targets"
        --excludefile "$exclusions"
        -oA "$base"
    )

    if timeout --signal=TERM --kill-after=5s \
        "$COMMAND_TIMEOUT" "${command[@]}"; then
        log_event INFO discovery "-" success \
            "Descubrimiento de hosts finalizado"
    else
        local status=$?
        log_event ERROR discovery "-" failed \
            "Código de salida $status"
        return "$status"
    fi
}
```

Nmap interpreta como objetivo cualquier argumento que no sea una opción o el valor de una opción. Una red CIDR demasiado amplia puede incorporar miles de direcciones, por lo que el framework utilizará solamente un archivo de direcciones individuales generado por el validador. También mantendrá exclusiones independientes mediante `--excludefile`. ([Nmap][cap12-ref2])

El módulo de escaneo construirá la orden mediante un array:

```bash
run_nmap_scan() {
    local targets="$CASE_DIR/runtime/authorized_targets.txt"
    local exclusions="$FRAMEWORK_ROOT/config/exclusions.txt"
    local base="$CASE_DIR/evidence/raw/nmap"

    require_file "$targets"
    require_file "$exclusions"

    declare -a profile_options

    case "$NMAP_PROFILE" in
        basic)
            profile_options=(
                -sT
                --top-ports "$TOP_PORTS"
            )
            ;;

        services)
            profile_options=(
                -sT
                --top-ports "$TOP_PORTS"
                -sV
                --version-light
            )
            ;;
    esac

    declare -a command=(
        nmap
        -n
        --reason
        --max-retries 2
        --host-timeout 3m
        -T3
        "${profile_options[@]}"
        -iL "$targets"
        --excludefile "$exclusions"
        -oA "$base"
    )

    log_event INFO nmap "-" started \
        "Inicio del perfil $NMAP_PROFILE"

    printf '%q ' "${command[@]}" \
        > "$CASE_DIR/evidence/raw/nmap.command"
    printf '\n' >> "$CASE_DIR/evidence/raw/nmap.command"

    if timeout \
        --signal=TERM \
        --kill-after=10s \
        "$COMMAND_TIMEOUT" \
        "${command[@]}" \
        > "$CASE_DIR/logs/nmap.stdout" \
        2> "$CASE_DIR/logs/nmap.stderr"; then

        log_event INFO nmap "-" success \
            "Escaneo finalizado"
    else
        local status=$?

        case "$status" in
            124)
                log_event ERROR nmap "-" timeout \
                    "Tiempo máximo superado"
                ;;
            *)
                log_event ERROR nmap "-" failed \
                    "Código de salida $status"
                ;;
        esac

        return "$status"
    fi
}
```

La opción `-oA` conserva los resultados normal, XML y grepable bajo un mismo nombre base. Para procesamiento automatizado se utilizará el XML, mientras que la salida normal quedará disponible para revisión humana. ([Nmap][cap12-ref3])

### 12.3 Registro y generación de informes {#sec-12-3}

El archivo `lib/logging.sh` generará registros tabulados con campos estables:

```bash
#!/usr/bin/env bash

LOG_FILE=""

initialize_log() {
    LOG_FILE="$CASE_DIR/logs/framework.tsv"

    printf '%s\n' \
        $'timestamp_utc\tlevel\tmodule\ttarget\tresult\tdetail' \
        > "$LOG_FILE"
}

sanitize_log_field() {
    local value="$1"

    value="${value//$'\t'/ }"
    value="${value//$'\n'/ }"
    value="${value//$'\r'/ }"

    printf '%s' "$value"
}

log_event() {
    local level="$1"
    local module="$2"
    local target="$3"
    local result="$4"
    local detail="$5"

    printf '%s\t%s\t%s\t%s\t%s\t%s\n' \
        "$(date -u --iso-8601=seconds)" \
        "$(sanitize_log_field "$level")" \
        "$(sanitize_log_field "$module")" \
        "$(sanitize_log_field "$target")" \
        "$(sanitize_log_field "$result")" \
        "$(sanitize_log_field "$detail")" \
        >> "$LOG_FILE"
}
```

El módulo de inventario local conservará la información del sistema auditor:

```bash
run_local_inventory() {
    local output="$CASE_DIR/evidence/raw/local_inventory.txt"

    log_event INFO inventory localhost started \
        "Recopilación del entorno local"

    {
        printf 'fecha_utc=%s\n' "$(date -u --iso-8601=seconds)"
        printf 'usuario=%s\n' "$(id -un)"
        printf 'hostname=%s\n' "$(hostname)"
        printf 'kernel=%s\n' "$(uname -srmo)"
        printf '\nINTERFACES\n'
        ip -brief address
        printf '\nRUTAS\n'
        ip route
        printf '\nDNS\n'
        cat /etc/resolv.conf
        printf '\nVERSION_NMAP\n'
        nmap --version
        printf '\nVERSION_PYTHON\n'
        python3 --version
    } > "$output"

    log_event INFO inventory localhost success \
        "Inventario guardado en $output"
}
```

La biblioteca `lib/evidence.sh` creará y verificará el manifiesto de integridad:

```bash
#!/usr/bin/env bash

create_manifest() {
    local manifest="$CASE_DIR/SHA256SUMS"

    find "$CASE_DIR" \
        -type f \
        ! -name SHA256SUMS \
        -print0 |
    sort -z |
    while IFS= read -r -d '' file; do
        relative="${file#"$CASE_DIR"/}"

        (
            cd "$CASE_DIR"
            sha256sum -- "$relative"
        )
    done > "$manifest"
}

verify_manifest() {
    local case_directory="$1"

    require_directory "$case_directory"
    require_file "$case_directory/SHA256SUMS"

    (
        cd "$case_directory"
        sha256sum \
            --check \
            --strict \
            SHA256SUMS
    )
}
```

`sha256sum` puede generar resúmenes SHA-256 y comprobar manifiestos previamente creados mediante `--check`; `--strict` devuelve un estado de error cuando el manifiesto presenta líneas con formato incorrecto. ([Man7][cap12-ref4])

El generador `python/report_generator.py` leerá los logs y el XML de Nmap para producir Markdown, CSV y JSON:

```python
#!/usr/bin/env python3

import argparse
import csv
import json
import sys
import xml.etree.ElementTree as ET
from datetime import datetime, timezone
from pathlib import Path
from typing import Any


def parse_logs(path: Path) -> list[dict[str, str]]:
    with path.open("r", encoding="utf-8", newline="") as file:
        return list(csv.DictReader(file, delimiter="\t"))


def primary_address(host: ET.Element) -> str:
    addresses = host.findall("address")

    for address_type in ("ipv4", "ipv6"):
        for address in addresses:
            if address.get("addrtype") == address_type:
                return address.get("addr", "")

    return addresses[0].get("addr", "") if addresses else ""


def parse_nmap(path: Path) -> list[dict[str, Any]]:
    try:
        root = ET.parse(path).getroot()
    except ET.ParseError as error:
        raise ValueError(f"XML de Nmap inválido: {error}") from error

    findings: list[dict[str, Any]] = []

    for host in root.findall("host"):
        target = primary_address(host)

        for port in host.findall("./ports/port"):
            state_element = port.find("state")
            service_element = port.find("service")

            state = (
                state_element.get("state", "")
                if state_element is not None
                else ""
            )

            if state not in {
                "open",
                "filtered",
                "open|filtered",
            }:
                continue

            findings.append(
                {
                    "target": target,
                    "protocol": port.get("protocol", ""),
                    "port": int(port.get("portid", "0")),
                    "state": state,
                    "reason": (
                        state_element.get("reason", "")
                        if state_element is not None
                        else ""
                    ),
                    "service": (
                        service_element.get("name", "")
                        if service_element is not None
                        else ""
                    ),
                    "product": (
                        service_element.get("product", "")
                        if service_element is not None
                        else ""
                    ),
                    "version": (
                        service_element.get("version", "")
                        if service_element is not None
                        else ""
                    ),
                    "evidence": str(path),
                }
            )

    return findings


def write_json(
    path: Path,
    case_name: str,
    logs: list[dict[str, str]],
    findings: list[dict[str, Any]],
) -> None:
    document = {
        "schema_version": 1,
        "case": case_name,
        "generated_utc": datetime.now(
            timezone.utc
        ).isoformat(),
        "summary": {
            "log_events": len(logs),
            "services": len(findings),
        },
        "events": logs,
        "services": findings,
    }

    with path.open("x", encoding="utf-8") as file:
        json.dump(
            document,
            file,
            ensure_ascii=False,
            indent=2,
            sort_keys=True,
        )
        file.write("\n")


def write_csv(
    path: Path,
    findings: list[dict[str, Any]],
) -> None:
    fields = [
        "target",
        "protocol",
        "port",
        "state",
        "reason",
        "service",
        "product",
        "version",
        "evidence",
    ]

    with path.open("x", encoding="utf-8", newline="") as file:
        writer = csv.DictWriter(file, fieldnames=fields)
        writer.writeheader()
        writer.writerows(findings)


def write_markdown(
    path: Path,
    case_name: str,
    logs: list[dict[str, str]],
    findings: list[dict[str, Any]],
) -> None:
    with path.open("x", encoding="utf-8") as file:
        file.write(f"# Informe técnico: {case_name}\n\n")
        file.write(
            "## Resumen\n\n"
            f"- Eventos registrados: {len(logs)}\n"
            f"- Puertos priorizados: {len(findings)}\n\n"
        )

        file.write("## Servicios observados\n\n")
        file.write(
            "| Objetivo | Protocolo | Puerto | Estado | "
            "Servicio | Producto | Versión |\n"
        )
        file.write(
            "|---|---:|---:|---|---|---|---|\n"
        )

        for finding in findings:
            values = [
                str(finding[field]).replace("|", "\\|")
                for field in (
                    "target",
                    "protocol",
                    "port",
                    "state",
                    "service",
                    "product",
                    "version",
                )
            ]

            file.write("| " + " | ".join(values) + " |\n")

        file.write(
            "\n## Interpretación\n\n"
            "Los datos reflejan respuestas observadas durante "
            "la ejecución. La identificación de un producto o "
            "una versión no constituye por sí sola una "
            "vulnerabilidad confirmada.\n"
        )


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("case_directory", type=Path)
    arguments = parser.parse_args()

    case_directory = arguments.case_directory.resolve()
    logs_path = case_directory / "logs/framework.tsv"
    nmap_path = case_directory / "evidence/raw/nmap.xml"
    reports = case_directory / "reports"

    if not logs_path.is_file() or not nmap_path.is_file():
        print(
            "Faltan los archivos necesarios para el informe",
            file=sys.stderr,
        )
        return 1

    reports.mkdir(parents=True, exist_ok=True)

    try:
        logs = parse_logs(logs_path)
        findings = parse_nmap(nmap_path)
        write_json(
            reports / "report.json",
            case_directory.name,
            logs,
            findings,
        )
        write_csv(
            reports / "services.csv",
            findings,
        )
        write_markdown(
            reports / "report.md",
            case_directory.name,
            logs,
            findings,
        )
    except (OSError, ValueError) as error:
        print(error, file=sys.stderr)
        return 2

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

El módulo `csv` admite lectura y escritura tabular mediante `DictReader` y `DictWriter`, mientras que `json` permite serializar las estructuras del informe y validar documentos desde la línea de comandos. ([Python documentation][cap12-ref5])

La función Bash encargada del informe será:

```bash
generate_reports() {
    log_event INFO report "-" started \
        "Generación de informes"

    if python3 \
        "$FRAMEWORK_ROOT/python/report_generator.py" \
        "$CASE_DIR"; then

        log_event INFO report "-" success \
            "Informes generados"
    else
        local status=$?

        log_event ERROR report "-" failed \
            "Código de salida $status"

        return "$status"
    fi
}
```

### 12.4 Pruebas, mantenimiento y distribución {#sec-12-4}

El framework debe probarse exclusivamente dentro de redes controladas. Un laboratorio mínimo puede incluir:

```text
Kali Linux         Sistema auditor
Metasploitable     Objetivo deliberadamente vulnerable
Servidor Ubuntu    Servicio SSH y HTTP controlado
Máquina Windows    Servicios configurados para prácticas
Red host-only      Segmento aislado de Internet
```

Las pruebas del validador pueden implementarse mediante `unittest`, que proporciona casos, suites, preparación y limpieza de recursos de prueba. ([Python documentation][cap12-ref6])

El archivo `tests/test_scope_guard.py` comprobará las funciones principales:

```python
#!/usr/bin/env python3

import ipaddress
import unittest

from scope_guard import domain_allowed, ip_allowed


class ScopeGuardTests(unittest.TestCase):
    def setUp(self) -> None:
        self.networks = [
            ipaddress.ip_network(
                "192.168.56.0/24",
                strict=True,
            )
        ]
        self.hosts = {
            ipaddress.ip_address("10.10.10.5")
        }
        self.excluded = {
            ipaddress.ip_address("192.168.56.1")
        }
        self.domains = {
            "laboratorio.example"
        }

    def test_address_inside_network(self) -> None:
        self.assertTrue(
            ip_allowed(
                ipaddress.ip_address("192.168.56.20"),
                self.networks,
                self.hosts,
                self.excluded,
            )
        )

    def test_excluded_address(self) -> None:
        self.assertFalse(
            ip_allowed(
                ipaddress.ip_address("192.168.56.1"),
                self.networks,
                self.hosts,
                self.excluded,
            )
        )

    def test_explicit_host(self) -> None:
        self.assertTrue(
            ip_allowed(
                ipaddress.ip_address("10.10.10.5"),
                self.networks,
                self.hosts,
                self.excluded,
            )
        )

    def test_address_outside_scope(self) -> None:
        self.assertFalse(
            ip_allowed(
                ipaddress.ip_address("203.0.113.10"),
                self.networks,
                self.hosts,
                self.excluded,
            )
        )

    def test_authorized_subdomain(self) -> None:
        self.assertTrue(
            domain_allowed(
                "web.laboratorio.example",
                self.domains,
            )
        )

    def test_similar_unauthorized_domain(self) -> None:
        self.assertFalse(
            domain_allowed(
                "laboratorio.example.invalid",
                self.domains,
            )
        )


if __name__ == "__main__":
    unittest.main()
```

Ejecución:

```bash
PYTHONPATH=python \
python3 -m unittest discover \
    -s tests \
    -p 'test_*.py' \
    -v
```

El archivo `tests/test_framework.sh` realizará verificaciones básicas:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

readonly ROOT="$(
    cd -- "$(dirname -- "${BASH_SOURCE[0]}")/.." &&
    pwd -P
)"

errors=0

while IFS= read -r -d '' script; do
    if bash -n "$script"; then
        printf 'SINTAXIS CORRECTA: %s\n' "$script"
    else
        printf 'SINTAXIS INCORRECTA: %s\n' "$script" >&2
        errors=$((errors + 1))
    fi
done < <(
    find "$ROOT" \
        -type f \
        \( -name '*.sh' -o -path '*/bin/secretbash' \) \
        -print0
)

if (( errors > 0 )); then
    exit 1
fi
```

ShellCheck realizará análisis estático sobre los scripts. Su objetivo es señalar errores sintácticos, problemas semánticos y comportamientos sutiles que pueden producir fallos en scripts Bash y POSIX shell. ([GitHub][cap12-ref7])

```bash
find . \
    -type f \
    \( -name '*.sh' -o -path './bin/secretbash' \) \
    -print0 |
xargs -0 shellcheck \
    --shell=bash \
    --severity=style
```

El `Makefile` centralizará las validaciones:

```makefile
SHELL := /usr/bin/env bash

.PHONY: test syntax shellcheck validate package

syntax:
	find . -type f \( -name '*.sh' -o -path './bin/secretbash' \) \
		-print0 | xargs -0 -n1 bash -n

shellcheck:
	find . -type f \( -name '*.sh' -o -path './bin/secretbash' \) \
		-print0 | xargs -0 shellcheck --shell=bash

test:
	PYTHONPATH=python python3 -m unittest discover \
		-s tests -p 'test_*.py' -v
	bash tests/test_framework.sh

validate: syntax shellcheck test
	python3 -m json.tool config/scope.json >/dev/null

package: validate
	tar --exclude='cases/*' \
		-czf secretbash-framework.tar.gz .
	sha256sum secretbash-framework.tar.gz \
		> secretbash-framework.tar.gz.sha256
```

La instalación en Kali Linux podrá comprobar dependencias sin modificar silenciosamente el sistema:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

declare -a dependencies=(
    bash
    bind9-dnsutils
    coreutils
    iproute2
    nmap
    python3
    shellcheck
)

printf 'Dependencias requeridas:\n'

for package in "${dependencies[@]}"; do
    printf '  %s\n' "$package"
done

printf '\nInstalación manual:\n'
printf 'sudo apt update\n'
printf 'sudo apt install'

for package in "${dependencies[@]}"; do
    printf ' %q' "$package"
done

printf '\n'
```

El archivo `VERSION` contendrá una versión semántica:

```text
1.0.0
```

Cada publicación deberá incluir:

```text
Código fuente
Número de versión
Fecha de publicación
Dependencias mínimas
Cambios realizados
Pruebas ejecutadas
Limitaciones conocidas
Archivo comprimido
Hash SHA-256
```

Un procedimiento de actualización seguro seguirá estas etapas:

1. Crear una copia de la configuración y de los casos existentes.
2. Descargar o copiar la nueva versión en un directorio separado.
3. Verificar el hash publicado.
4. Ejecutar `make validate`.
5. Comparar los archivos de configuración.
6. Probar la versión en el laboratorio.
7. Sustituir la instalación anterior.
8. Conservar la versión previa hasta verificar el funcionamiento.

El framework deberá documentar que:

* Solo puede utilizarse con autorización expresa.
* Los objetivos deben declararse antes de la ejecución.
* Las exclusiones tienen prioridad sobre cualquier otra regla.
* Los dominios deben resolver únicamente hacia redes permitidas.
* La concurrencia y los tiempos máximos son obligatorios.
* Los resultados automatizados requieren revisión manual.
* Los banners y versiones no constituyen vulnerabilidades por sí solos.
* La evidencia original no debe sobrescribirse.
* Los hashes verifican integridad, pero no sustituyen una cadena de custodia.
* Los módulos de explotación quedan fuera del proyecto.

### Referencias

1. GNU Project. *Bash Reference Manual*, versión 5.3. Funciones, arrays, opciones del shell, redirecciones, señales, `trap`, códigos de salida y comportamiento de `errexit` y `pipefail`. ([GNU][cap12-ref1])

2. Nmap Project. *Target Specification*. Lectura de objetivos, redes CIDR, exclusiones, archivos de objetivos y desactivación de resolución inversa. ([Nmap][cap12-ref2])

3. Nmap Project. *Output Formats*. Salida normal, XML, grepable y generación simultánea mediante `-oA`. ([Nmap][cap12-ref3])

4. Python Software Foundation. *argparse — Parser for command-line options, arguments and subcommands*. Construcción de interfaces de línea de comandos y validación de argumentos. ([Python documentation][cap12-ref8])

5. Python Software Foundation. *json — JSON encoder and decoder*. Serialización, lectura y validación de documentos JSON. ([Python documentation][cap12-ref5])

6. Python Software Foundation. *csv — CSV File Reading and Writing*. Lectura y escritura tabular mediante lectores, escritores y diccionarios. ([Python documentation][cap12-ref9])

7. Python Software Foundation. *unittest — Unit testing framework*. Casos de prueba, suites, preparación, limpieza y automatización de pruebas. ([Python documentation][cap12-ref6])

8. ShellCheck Project. *ShellCheck — A static analysis tool for shell scripts*. Análisis de errores sintácticos, problemas semánticos y comportamientos problemáticos en Bash y otros shells. ([GitHub][cap12-ref7])

9. GNU Coreutils. *sha256sum*. Generación y comprobación de resúmenes SHA-256 y validación de manifiestos de integridad. ([Man7][cap12-ref4])

[cap12-ref1]: https://www.gnu.org/software/bash/manual/bash.html "Bash Reference Manual"
[cap12-ref2]: https://nmap.org/book/man-target-specification.html "Target Specification | Nmap Network Scanning"
[cap12-ref3]: https://nmap.org/book/man-output.html "Output | Nmap Network Scanning"
[cap12-ref4]: https://man7.org/linux/man-pages/man1/sha256sum.1.html "sha256sum(1) - Linux manual page"
[cap12-ref5]: https://docs.python.org/3/library/json.html "JSON encoder and decoder — Python 3.14.6 documentation"
[cap12-ref6]: https://docs.python.org/3/library/unittest.html "unittest — Unit testing framework"
[cap12-ref7]: https://github.com/koalaman/shellcheck "GitHub - koalaman/shellcheck: ShellCheck, a static analysis tool for shell scripts · GitHub"
[cap12-ref8]: https://docs.python.org/3/library/cmdlinelibs.html "Command-line interface libraries — Python 3.14.6 documentation"
[cap12-ref9]: https://docs.python.org/3/library/csv.html "CSV File Reading and Writing"

---

*Buenos Aires, Argentina*  
*22 de julio de 2026*
