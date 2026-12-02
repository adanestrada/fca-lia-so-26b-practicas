# Lab 10 · Guía paso a paso en PowerShell: un clúster Spark con Docker

**Materia:** Sistemas Operativos · **Licenciatura en Informática Administrativa (3er semestre)** · **UAEMEX**
**Duración:** 40 minutos · **Individual** · **En casa, con tu propio equipo**

---

## Antes de empezar: reglas de trabajo

1. **Docker Desktop debe estar abierto y listo** (ver «Prerrequisitos»). Sin él, ningún comando `docker` funciona.
2. Abre **Windows PowerShell** o **PowerShell 7** de forma normal (**no** como administrador). Menú Inicio → escribe `PowerShell` → Enter.
3. **Copia y pega un bloque completo a la vez** y presiona Enter. Espera a que termine antes de pegar el siguiente.
4. Las líneas que empiezan con `#` son **comentarios**: explican el comando de abajo y PowerShell las ignora.
5. Todos los bloques son **idempotentes**: si repites uno, no falla ni duplica nada. Si te equivocas, **vuelve a pegar el mismo bloque**.
6. **No cierres la ventana** de PowerShell hasta el Paso 7. Si se cierra por accidente, usa el **Anexo A** (bloque de reanudación).
7. Contesta las **12 preguntas** (marcadas con 📝) **a mano, en una hoja**, conforme avanzas. Encabezado: nombre completo, número de cuenta, grupo, fecha y «Lab 10 – Spark con Docker». Entrega la hoja al profesor en la siguiente clase.

> **Idea guía de toda la práctica:** en el Lab 09 Spark corría en **un solo proceso** de tu computadora. Hoy cada pieza del clúster vive en **su propio contenedor**, como si fueran computadoras distintas, y vamos a **apagar una a la fuerza** para comprobar que Spark se recupera.

```mermaid
flowchart LR
    P1["Paso 1<br/>Carpeta, identidad<br/>y bitácora"] --> P2["Paso 2<br/>Docker e imagen<br/>(Java ya incluido)"]
    P2 --> P3["Paso 3<br/>Red y master"]
    P3 --> P4["Paso 4<br/>2 nodos +<br/>aplicación 1"]
    P4 --> P5["Paso 5<br/>3 nodos +<br/>aplicación 2 + falla"]
    P5 --> P6["Paso 6<br/>Evidencias<br/>y resumen"]
    P6 --> P7["Paso 7<br/>Limpieza, .zip<br/>y entrega"]
```

---

## Prerrequisitos (antes de empezar)

| Requisito | Cómo comprobarlo |
|---|---|
| **Docker Desktop instalado** en Windows 10 u 11, con contenedores Linux (motor WSL 2) | Aparece en el menú Inicio como «Docker Desktop» |
| **Docker Desktop iniciado** | El ícono de la ballena en la barra de tareas está quieto y Docker Desktop dice **Engine running** |
| Al menos **8 GB de RAM** en el equipo y unos **3 GB libres** en disco | Administrador de tareas → Rendimiento |
| **Imagen descargada** (alrededor de 1 GB) | Ver el bloque de abajo |
| Tu usuario de Windows pertenece al grupo **docker-users** | El instalador de Docker Desktop agrega a tu usuario. Si `docker version` dice *access denied*, agrégalo (requiere una cuenta de administrador del equipo) y cierra sesión de Windows |

> ⏳ **El primer arranque de Docker Desktop puede tardar varios minutos** (prepara su máquina virtual de Linux). **No lo cierres ni lo vuelvas a abrir** mientras arranca: reintentar la apertura solo lo hace tardar más. Espera a que diga **Engine running**.

**Descarga la imagen antes de empezar** (alrededor de 1 GB; con una conexión lenta puede tardar más que toda la práctica). En PowerShell:

```powershell
# Descargar la imagen pública oficial de Apache Spark (solo se hace una vez; si ya está, termina rápido)
docker pull apache/spark:4.3.0
```

---

## Paso 1 · Carpeta del proyecto, identidad y bitácora · ⏱ 0–5 min

**Por qué:** todo lo que hagamos debe quedar **en un solo lugar** y **registrado**.
**Para qué (administrador):** la bitácora responde las preguntas de una auditoría: **quién** ejecutó cada comando, **cuándo**, **en qué equipo** y **con qué resultado**.

### 1.1 Encontrar el Escritorio real y crear la carpeta del proyecto

El Escritorio puede llamarse `Desktop` o `Escritorio`, y con OneDrive vive en `...\OneDrive\Escritorio`. `[Environment]::GetFolderPath("Desktop")` le pregunta **a Windows** la ruta correcta, sin importar idioma ni versión.

```powershell
# Preguntar a Windows la ruta real del Escritorio (Win 10/11, español o inglés, con o sin OneDrive)
$ESCRITORIO = [Environment]::GetFolderPath("Desktop")
$ESCRITORIO

# Ruta de la carpeta del proyecto en el Escritorio
$LAB = Join-Path $ESCRITORIO "lab_10_spark_cluster_docker"

# Crear la carpeta; -Force evita el error si ya existe. $null = oculta el mensaje de salida
$null = New-Item -ItemType Directory -Path $LAB -Force
```

### 1.2 Entrar a la carpeta del proyecto

`cd` es el nombre corto de `Set-Location`: cambia la **carpeta de trabajo**.

```powershell
# Entrar a la carpeta del proyecto (cd = Set-Location)
cd $LAB

# Forma equivalente escribiendo la ruta explícita:
# cd "$ESCRITORIO\lab_10_spark_cluster_docker"

# Confirmar en qué carpeta estamos
Get-Location
```

### 1.3 Registrar tu identidad

Las **variables de entorno** (`$env:NOMBRE`) son datos con nombre que el sistema operativo entrega a los programas de esta ventana. Quedarán impresas en la bitácora. **Cambia los valores de ejemplo por los tuyos.**

```powershell
# Tu número de cuenta (CAMBIAR)
$env:ALUMNO_CUENTA = "1234567"

# Tu nombre completo (CAMBIAR)
$env:ALUMNO_NOMBRE = "Nombre Apellido Apellido"

# Tu grupo (CAMBIAR)
$env:LAB_GRUPO = "LIA-3xx"
```

### 1.4 Iniciar la bitácora con `Start-Transcript`

`Start-Transcript` graba en un archivo **todo lo que aparece en esta ventana**: comandos y resultados. Con `-Append`, si repites el bloque, **agrega** al final en lugar de borrar.

```powershell
# Nombre del archivo de bitácora: bitacora_lab10_<cuenta>.txt
$nombreBitacora = "bitacora_lab10_" + $env:ALUMNO_CUENTA + ".txt"

# Ruta completa en el Escritorio (fuera de la carpeta del proyecto)
$BITACORA = Join-Path $ESCRITORIO $nombreBitacora

# Si ya había una bitácora activa (por repetir el bloque), detenerla sin mostrar error
try { Stop-Transcript -ErrorAction Stop } catch { }

# Iniciar (o continuar) la bitácora
Start-Transcript -Path $BITACORA -Append
```

### 1.5 Dejar constancia de identidad y del equipo

```powershell
# Mostrar las variables de identidad
Get-ChildItem Env:ALUMNO*
Get-ChildItem Env:LAB_GRUPO

# Usuario de Windows y nombre del equipo (variables que define el propio sistema operativo)
Write-Host "Usuario de Windows: $env:USERNAME"
Write-Host "Equipo: $env:COMPUTERNAME"

# Datos del sistema y de la memoria
$so = Get-CimInstance Win32_OperatingSystem
$cs = Get-CimInstance Win32_ComputerSystem
$ramGB = [math]::Round($cs.TotalPhysicalMemory / 1GB, 1)

# Guardar todo en 01_equipo.txt (evidencia)
Set-Content -Path (Join-Path $LAB "01_equipo.txt") -Encoding UTF8 -Value "Alumno: $env:ALUMNO_CUENTA - $env:ALUMNO_NOMBRE", "Grupo: $env:LAB_GRUPO", "Equipo: $env:COMPUTERNAME", "Sistema: $($so.Caption) $($so.Version)", "Nucleos logicos: $env:NUMBER_OF_PROCESSORS", "Memoria RAM (GB): $ramGB", "Inicio: $(Get-Date)"

# Mostrarlo (queda en la bitácora)
Get-Content -Path (Join-Path $LAB "01_equipo.txt")
```

> 📝 **P1.** ¿Por qué la ruta del Escritorio se obtiene con `[Environment]::GetFolderPath("Desktop")` y no se escribe a mano? Da dos situaciones en las que la ruta escrita fallaría.
>
> 📝 **P2.** El .zip contiene los resultados; la bitácora contiene los comandos. ¿Qué puede demostrar la bitácora que el .zip por sí solo no demuestra?

---

## Paso 2 · Docker y una imagen lista para usar · ⏱ 5–8 min

**Por qué:** en el Lab 09 tuvimos que instalar Java y Spark a mano. Una **imagen** de contenedor es un paquete que ya trae **todo instalado**: sistema base (Ubuntu), **Java 21**, **Python 3** y **Spark 4.3.0**. Un **contenedor** es una copia en ejecución de esa imagen, aislada de las demás.
**Para qué (administrador):** todos los nodos usan **exactamente la misma** imagen, así que tienen la misma versión de todo. Se acaba el «en mi máquina sí funcionaba».

```mermaid
flowchart LR
    I["Imagen apache/spark:4.3.0<br/>(plantilla de solo lectura)<br/>Ubuntu + Java 21 + Python 3 + Spark"]
    I --> C1["Contenedor spark-master"]
    I --> C2["Contenedor spark-worker-1"]
    I --> C3["Contenedor spark-worker-2"]
    I --> C4["Contenedor spark-worker-3"]
```

### 2.1 Comprobar que Docker está listo

```powershell
# Pedir la versión del motor de Docker (el "servidor"); si Docker Desktop no está listo, sale vacío (2>$null oculta el error)
$servidorDocker = docker version --format "{{.Server.Version}}" 2>$null

# Avisar si Docker no responde
if (-not $servidorDocker) { Write-Host "ALTO: Docker Desktop no esta listo. Abrelo, espera 'Engine running' y repite este bloque." } else { Write-Host "Docker listo. Version del motor: $servidorDocker" }

# Cuántos núcleos y cuánta memoria le da Docker a los contenedores
$cpuDocker = docker info --format "{{.NCPU}}"
$memDocker = docker info --format "{{.MemTotal}}"
$memDockerGB = [math]::Round([double]$memDocker / 1GB, 1)
Write-Host "Docker puede usar $cpuDocker nucleos y $memDockerGB GB de memoria"

# Guardar la versión completa como evidencia
$versionDocker = docker version
Set-Content -Path (Join-Path $LAB "02_docker_version.txt") -Value $versionDocker
```

### 2.2 Tener la imagen disponible

El nombre `apache/spark:4.3.0` tiene dos partes: **`apache/spark`** (el repositorio oficial de la comunidad de Spark en Docker Hub) y **`4.3.0`** (la etiqueta: la versión de Spark; esta etiqueta trae Scala 2.13, Java 21, Python 3 y Ubuntu).

```powershell
# Nombre de la imagen que usarán todos los nodos
$IMAGEN = "apache/spark:4.3.0"

# ¿Ya está descargada? (devuelve un identificador si existe, o nada si no)
$imagenLocal = docker images -q $IMAGEN

# Descargarla SOLO si no está (alrededor de 1 GB; idealmente ya la descargaste en los prerrequisitos)
if (-not $imagenLocal) { docker pull $IMAGEN }

# Ver la imagen y su tamaño
docker images $IMAGEN
```

### 2.3 Comprobar qué trae la imagen (sin instalar nada)

`docker run --rm` crea un contenedor temporal, ejecuta **un solo comando** y lo borra al terminar.

```powershell
# ¿Dónde está Java dentro de la imagen? (variable de entorno JAVA_HOME del contenedor)
$javaHome = docker run --rm $IMAGEN printenv JAVA_HOME

# Versión de Java (java -version escribe en el canal de errores; 2>&1 lo junta con la salida normal)
$javaVersion = docker run --rm $IMAGEN java -version 2>&1

# Versión de Python
$pythonVersion = docker run --rm $IMAGEN python3 --version

# Guardar las tres respuestas como evidencia y mostrarlas
Set-Content -Path (Join-Path $LAB "02_imagen_java_python.txt") -Value "JAVA_HOME: $javaHome", "Java: $javaVersion", "Python: $pythonVersion"
Get-Content -Path (Join-Path $LAB "02_imagen_java_python.txt")
```

> 📝 **P3.** Explica con tus palabras la diferencia entre **imagen** y **contenedor** usando una analogía (por ejemplo, una receta y los platillos, o un instalador y los programas instalados).
>
> 📝 **P4.** La imagen ya trae Java 21 y Python 3. ¿Qué pasos del Lab 09 nos ahorramos y qué riesgo reduce que todos los nodos usen la misma imagen?

---

## Paso 3 · Una red privada y el master · ⏱ 8–12 min

**Por qué:** los nodos necesitan **hablar entre sí**. Docker crea una **red virtual** (`lab10-red`) en la que cada contenedor se encuentra **por su nombre** (`spark-master`), como si fuera un directorio telefónico.
El **master** es el **administrador del clúster**: lleva la lista de nodos y **reparte** núcleos y memoria entre las aplicaciones. **No procesa datos.**

```mermaid
flowchart TB
    subgraph PC["Tu computadora con Windows"]
        NAV["Navegador<br/>localhost:8080 (master)<br/>localhost:4040 (aplicación)"]
        PS["PowerShell<br/>comandos docker"]
        subgraph DD["Docker Desktop (máquina virtual Linux)"]
            subgraph RED["Red virtual lab10-red"]
                M["spark-master<br/>administrador del clúster :7077<br/>+ driver de las aplicaciones"]
                W1["spark-worker-1<br/>1 núcleo · 768 MB"]
                W2["spark-worker-2<br/>1 núcleo · 768 MB"]
                W3["spark-worker-3<br/>1 núcleo · 768 MB<br/>(Paso 5)"]
            end
        end
    end
    PS --> DD
    NAV -- "puertos publicados" --> M
    W1 -- "se registra" --> M
    W2 -- "se registra" --> M
    W3 -- "se registra" --> M
```

### 3.1 Crear la red (si no existe)

```powershell
# Nombre de la red virtual del laboratorio
$RED = "lab10-red"

# ¿Ya existe una red con ese nombre exacto? (devuelve el nombre o nada)
$redExiste = docker network ls --filter "name=^lab10-red$" --format "{{.Name}}"

# Crearla solo si no existe
if (-not $redExiste) { docker network create $RED }

# Mostrar la red
docker network ls --filter "name=^lab10-red$"
```

### 3.2 Preparar los argumentos del master

En lugar de una línea larguísima, guardamos cada parte del comando en una **lista** (`@( ... )`) con su comentario. Después se la entregamos a `docker` con `@argsMaster`.

```powershell
$argsMaster = @(
    # Crear y arrancar un contenedor en segundo plano (-d = detached)
    "run", "-d",
    # Nombre del contenedor y nombre de host dentro de la red
    "--name", "spark-master",
    "--hostname", "spark-master",
    # Conectarlo a la red del laboratorio
    "--network", $RED,
    # Etiqueta para encontrar y borrar después todo lo del laboratorio
    "--label", "lab=lab10",
    # Publicar en Windows la consola web del master (8080) y la de la aplicación (4040)
    "-p", "8080:8080",
    "-p", "4040:4040",
    # Memoria del proceso master (pequeña: solo administra)
    "-e", "SPARK_DAEMON_MEMORY=256m",
    # Imagen a usar
    $IMAGEN,
    # Programa que se ejecuta dentro: el master de Spark
    "/opt/spark/bin/spark-class", "org.apache.spark.deploy.master.Master",
    # Nombre y puertos en los que escucha: 7077 para los nodos, 8080 para la consola web
    "--host", "spark-master", "--port", "7077", "--webui-port", "8080"
)
```

### 3.3 Crear o encender el master (idempotente)

```powershell
# ¿Existe el contenedor (encendido o apagado)?
$existe = docker ps -a --filter "name=^spark-master$" --format "{{.Names}}"

# ¿Está encendido?
$encendido = docker ps --filter "name=^spark-master$" --format "{{.Names}}"

# Si no existe, crearlo con los argumentos de arriba
if (-not $existe) { docker @argsMaster }

# Si existe pero está apagado, solo encenderlo
if ($existe -and (-not $encendido)) { docker start spark-master }
```

### 3.4 Esperar a que el master esté listo

El master publica su estado en `http://localhost:8080/json/`. `Invoke-RestMethod` lo lee como datos. Repetimos la consulta cada 5 segundos, hasta 60 segundos.

```powershell
# Esperar hasta 60 segundos a que la consola del master responda con estado ALIVE
$ESTADO = $null
$espera = 0
while ((-not $ESTADO) -and ($espera -lt 60)) {
    Start-Sleep -Seconds 5
    $espera = $espera + 5
    try { $ESTADO = Invoke-RestMethod -Uri "http://localhost:8080/json/" } catch { Write-Host "Esperando al master... $espera s" }
}

# Mostrar el estado del master (debe decir ALIVE) y cuántos nodos tiene (todavía 0)
Write-Host "Estado del master: $($ESTADO.status) | Nodos vivos: $($ESTADO.aliveworkers)"

# Abrir la consola web del master en el navegador
Start-Process "http://localhost:8080"
```

> 📝 **P5.** ¿Para qué sirve la red `lab10-red`? ¿Qué ventaja tiene que los nodos se busquen por **nombre** (`spark-master`) y no por dirección IP?
>
> 📝 **P6.** ¿Qué hace el master y qué **no** hace? Compáralo con lo que hace el planificador de un sistema operativo.

---

## Paso 4 · Clúster de 2 nodos y primera aplicación · ⏱ 12–20 min

**Por qué:** los **workers** (nodos de trabajo) **ofrecen** núcleos y memoria al master. Cuando llega una aplicación, el master le pide a cada worker que arranque un **ejecutor**: el proceso que realmente hace las tareas. A cada worker le daremos **1 núcleo y 768 MB**: pequeño a propósito, para que funcione en cualquier laptop.

```mermaid
sequenceDiagram
    autonumber
    participant D as Driver (spark-submit en spark-master)
    participant M as Master :7077
    participant W1 as spark-worker-1
    participant W2 as spark-worker-2
    W1->>M: Me registro: 1 núcleo, 768 MB
    W2->>M: Me registro: 1 núcleo, 768 MB
    D->>M: Aplicación 1: pido 2 núcleos en total
    M->>W1: Arranca un ejecutor
    M->>W2: Arranca un ejecutor
    W1-->>D: Ejecutor listo
    W2-->>D: Ejecutor listo
    D->>W1: Tareas 0, 2, 4...
    D->>W2: Tareas 1, 3, 5...
    W1-->>D: Resultados
    W2-->>D: Resultados
```

### 4.1 Elegir el nodo a crear

Este bloque y el siguiente son **reutilizables**: cambias el nombre del nodo y repites el 4.2.

```powershell
# Nombre del nodo que vamos a crear
$NODO = "spark-worker-1"
```

### 4.2 Crear o encender un nodo (bloque reutilizable)

```powershell
$argsWorker = @(
    # Crear y arrancar en segundo plano
    "run", "-d",
    # Nombre del contenedor y del host (así aparece en los resultados)
    "--name", $NODO,
    "--hostname", $NODO,
    # Misma red y misma etiqueta del laboratorio
    "--network", $RED,
    "--label", "lab=lab10",
    # Memoria del proceso worker (solo administra su nodo)
    "-e", "SPARK_DAEMON_MEMORY=256m",
    # La misma imagen que el master
    $IMAGEN,
    # Programa: el worker de Spark
    "/opt/spark/bin/spark-class", "org.apache.spark.deploy.worker.Worker",
    # Recursos que este nodo ofrece al clúster
    "--cores", "1", "--memory", "768m",
    # Dirección del master al que se reporta (por nombre, dentro de la red)
    "spark://spark-master:7077"
)

# ¿Existe el nodo? ¿Está encendido?
$existe = docker ps -a --filter "name=^$NODO$" --format "{{.Names}}"
$encendido = docker ps --filter "name=^$NODO$" --format "{{.Names}}"

# Crear si no existe; encender si estaba apagado
if (-not $existe) { docker @argsWorker }
if ($existe -and (-not $encendido)) { docker start $NODO }

# Esperar unos segundos a que se registre con el master
Start-Sleep -Seconds 10

# Consultar al master cuántos nodos vivos tiene ahora
$ESTADO = Invoke-RestMethod -Uri "http://localhost:8080/json/"
Write-Host "Nodos vivos en el cluster: $($ESTADO.aliveworkers) | Nucleos totales: $($ESTADO.cores)"
```

### 4.3 Segundo nodo

Pega este bloque y **luego vuelve a pegar el bloque 4.2** sin cambiarle nada.

```powershell
# Nombre del segundo nodo
$NODO = "spark-worker-2"
```

Después del 4.2, el master debe decir **2 nodos vivos y 2 núcleos**. Recarga la página `localhost:8080`: en *Workers* aparecen dos filas en estado **ALIVE**.

```powershell
# Evidencia: lista de contenedores del laboratorio y estado del master con 2 nodos
$contenedores = docker ps -a --filter "label=lab=lab10"
Set-Content -Path (Join-Path $LAB "04_cluster_2_nodos.txt") -Value $contenedores
$ESTADO = Invoke-RestMethod -Uri "http://localhost:8080/json/"
Set-Content -Path (Join-Path $LAB "04_master_estado.json") -Value (ConvertTo-Json -InputObject $ESTADO -Depth 4)
Get-Content -Path (Join-Path $LAB "04_cluster_2_nodos.txt")
```

### 4.4 Crear la aplicación de prueba

Es un programa corto en **Python** (PySpark). Divide el trabajo en muchas **tareas**; cada tarea espera unos segundos (simula trabajo pesado), hace un cálculo y anota **en qué nodo** se ejecutó. Al final cuenta cuántas tareas hizo cada nodo y cuánto tardó todo. Recibe tres datos: **nombre**, **número de tareas** y **segundos por tarea**.

El script va entre `@'` y `'@`. **Copia el bloque completo** (la línea `'@` final debe quedar pegada al margen izquierdo).

```powershell
# Ruta del script en la carpeta del proyecto
$SCRIPT = Join-Path $LAB "lab10_tareas.py"

# Contenido del script (texto literal entre @' y '@)
$codigo = @'
# Lab 10 - Aplicacion de prueba: reparte tareas entre los nodos del cluster
import sys
import time
import socket
from pyspark.sql import SparkSession

# Parametros: nombre de la aplicacion, numero de tareas y segundos por tarea
nombre = sys.argv[1]
tareas = int(sys.argv[2])
segundos = int(sys.argv[3])

spark = SparkSession.builder.appName(nombre).getOrCreate()
sc = spark.sparkContext
print("APLICACION:", nombre)
print("MASTER:", sc.master)
print("TAREAS:", tareas, "| SEGUNDOS POR TAREA:", segundos)


def trabajar(numero):
    # Simula trabajo pesado: espera y hace un calculo sencillo
    time.sleep(segundos)
    total = sum(range(300000))
    # Devuelve el numero de tarea y el nodo (contenedor) que la ejecuto
    return (numero, socket.gethostname(), total)


inicio = time.time()
resultados = sc.parallelize(range(tareas), tareas).map(trabajar).collect()
duracion = round(time.time() - inicio, 1)

conteo = {}
for numero, nodo, total in resultados:
    conteo[nodo] = conteo.get(nodo, 0) + 1

print("RESULTADO: tareas completadas =", len(resultados), "de", tareas)
for nodo in sorted(conteo):
    print("   nodo", nodo, "->", conteo[nodo], "tareas")
print("DURACION_SEGUNDOS =", duracion)
spark.stop()
'@

# Guardar el script (ASCII: sin acentos, como lo espera Python sin configuración extra)
Set-Content -Path $SCRIPT -Value $codigo -Encoding ASCII

# Copiar el script al contenedor del master, donde correrá el driver
docker cp $SCRIPT spark-master:/opt/spark/work-dir/lab10_tareas.py
```

### 4.5 Lanzar la aplicación 1 en el clúster de 2 nodos

`spark-submit` es el **lanzador de aplicaciones** de Spark. Lo ejecutamos **dentro del contenedor del master** con `docker exec`; ahí vive el **driver** (el proceso que divide el trabajo y junta resultados). Pedimos **2 núcleos en total** (`--total-executor-cores 2`), uno por nodo. **24 tareas de 5 segundos** con 2 núcleos tardan alrededor de **1 minuto**.

Dentro del contenedor usamos `bash -c "..."` solo para guardar la salida en dos archivos: `>` guarda el **resultado** y `2>` guarda el **registro** (log) de Spark.

Mientras corre, abre **http://localhost:4040** (la consola de la aplicación) y revisa las pestañas *Jobs* y *Executors*.

```powershell
# Comando completo que se ejecutará dentro del contenedor del master
$lanzar1 = "/opt/spark/bin/spark-submit --master spark://spark-master:7077 --driver-memory 512m --executor-memory 512m --total-executor-cores 2 /opt/spark/work-dir/lab10_tareas.py app1_dos_nodos 24 5 > /opt/spark/work-dir/04_app1_salida.txt 2> /opt/spark/work-dir/04_app1_log.txt"

# Ejecutarlo y medir cuánto tarda (espera a que termine: alrededor de 1 minuto)
$medida1 = Measure-Command { docker exec spark-master bash -c $lanzar1 }
Write-Host "Tiempo total de la aplicacion 1: $([math]::Round($medida1.TotalSeconds,1)) s"
```

### 4.6 Traer los resultados a tu carpeta y revisarlos

`docker cp` copia archivos **del contenedor a Windows**.

```powershell
# Copiar el resultado y el registro de la aplicación 1 a la carpeta del proyecto
docker cp spark-master:/opt/spark/work-dir/04_app1_salida.txt (Join-Path $LAB "04_app1_salida.txt")
docker cp spark-master:/opt/spark/work-dir/04_app1_log.txt (Join-Path $LAB "04_app1_log.txt")

# Mostrar el resultado: cuántas tareas hizo cada nodo y cuánto tardó
Get-Content -Path (Join-Path $LAB "04_app1_salida.txt")

# Buscar en el registro los ejecutores que se crearon y el fin del trabajo
Select-String -Path (Join-Path $LAB "04_app1_log.txt") -Pattern "Granted executor", "Job 0 finished"
```

> 📝 **P7.** ¿Cuántas tareas ejecutó cada nodo y cuánto duró la aplicación 1? ¿Por qué 24 tareas de 5 segundos con 2 núcleos tardan alrededor de 60 segundos y no 120?
>
> 📝 **P8.** En esta práctica, ¿en qué contenedor corre el **driver** y en cuáles corren los **ejecutores**? ¿Qué papel tiene cada uno?

---

## Paso 5 · Clúster de 3 nodos y falla simulada · ⏱ 20–31 min

**Por qué:** en un clúster real, las máquinas **fallan**: se apagan, se desconectan, se descomponen. Spark está diseñado para **terminar el trabajo de todos modos**: cuando un nodo desaparece, el driver **reasigna** sus tareas pendientes a los nodos que siguen vivos (es el **linaje** de la sesión 1: Spark sabe cómo recalcular lo perdido).
**Qué haremos:** agregar un tercer nodo, lanzar una aplicación de **48 tareas de 10 segundos** (unos 3 minutos con 3 núcleos), y **a los 2 minutos eliminar a la fuerza** el nodo 3 con `docker kill` (como desconectar el cable de corriente).

```mermaid
sequenceDiagram
    autonumber
    participant D as Driver
    participant M as Master
    participant W1 as worker-1
    participant W2 as worker-2
    participant W3 as worker-3
    D->>W1: Tareas
    D->>W2: Tareas
    D->>W3: Tareas
    Note over W3: Minuto 2: docker kill spark-worker-3
    W3--xD: Se pierde la conexión
    M->>M: Removing worker (nodo muerto)
    D->>D: Lost executor: marca sus tareas en curso como perdidas
    D->>W1: Reintento de la tarea perdida (intento .1)
    D->>W2: Tareas restantes
    W1-->>D: Resultados
    W2-->>D: Resultados
    Note over D: 48 de 48 tareas completadas
```

### 5.1 Agregar el tercer nodo

Pega este bloque y **luego vuelve a pegar el bloque 4.2**. El master debe decir **3 nodos vivos y 3 núcleos**.

```powershell
# Nombre del tercer nodo
$NODO = "spark-worker-3"
```

### 5.2 Lanzar la aplicación 2 en segundo plano

Ahora usamos `docker exec -d` (**detached**): el comando arranca y PowerShell queda libre, porque necesitamos la ventana para **provocar la falla** mientras la aplicación trabaja.

```powershell
# Comando completo: 3 núcleos en total, 48 tareas de 10 segundos (unos 3 minutos sin fallas)
$lanzar2 = "/opt/spark/bin/spark-submit --master spark://spark-master:7077 --driver-memory 512m --executor-memory 512m --total-executor-cores 3 /opt/spark/work-dir/lab10_tareas.py app2_tres_nodos_falla 48 10 > /opt/spark/work-dir/05_app2_salida.txt 2> /opt/spark/work-dir/05_app2_log.txt"

# Lanzarlo en segundo plano (-d) y anotar la hora
docker exec -d spark-master bash -c $lanzar2
$INICIO2 = Get-Date
Write-Host "Aplicacion 2 lanzada a las $INICIO2. Abre http://localhost:4040 y observa la pestana Executors."
```

### 5.3 Esperar 2 minutos mientras trabaja

Este bloque solo espera y te muestra el avance cada 20 segundos, contando en el registro las líneas `Finished task` (tareas terminadas).

```powershell
# Esperar 120 segundos, mostrando el avance cada 20 segundos
$espera = 0
while ($espera -lt 120) {
    Start-Sleep -Seconds 20
    $espera = $espera + 20
    $terminadas = docker exec spark-master grep -c "Finished task" /opt/spark/work-dir/05_app2_log.txt
    Write-Host "Pasaron $espera s | tareas terminadas: $terminadas de 48"
}
```

### 5.4 Provocar la falla: eliminar el nodo 3

`docker kill` termina el contenedor **de golpe**, sin avisarle a Spark: el worker y su ejecutor mueren a mitad de una tarea.

```powershell
# Guardar el estado del master ANTES de la falla (3 nodos vivos)
$ESTADO = Invoke-RestMethod -Uri "http://localhost:8080/json/"
Set-Content -Path (Join-Path $LAB "05_master_antes_falla.json") -Value (ConvertTo-Json -InputObject $ESTADO -Depth 4)

# Eliminar a la fuerza el nodo 3 (como desconectarle la corriente)
docker kill spark-worker-3
$FALLA = Get-Date
Write-Host "Nodo 3 eliminado a las $FALLA"

# Ver el estado de los contenedores: spark-worker-3 aparece como Exited (137) = terminado a la fuerza
docker ps -a --filter "label=lab=lab10"
```

Recarga `localhost:8080`: el nodo 3 pasa a **DEAD** (o desaparece de los vivos) y en `localhost:4040` → *Executors* uno de los ejecutores aparece como **Dead**.

### 5.5 Esperar a que la aplicación termine con los 2 nodos restantes

```powershell
# Esperar hasta 6 minutos a que el resultado incluya la línea DURACION_SEGUNDOS (fin de la aplicación)
$terminada = "0"
$espera = 0
while (($terminada -ne "1") -and ($espera -lt 360)) {
    Start-Sleep -Seconds 15
    $espera = $espera + 15
    $terminada = docker exec spark-master grep -c "DURACION_SEGUNDOS" /opt/spark/work-dir/05_app2_salida.txt
    $hechas = docker exec spark-master grep -c "Finished task" /opt/spark/work-dir/05_app2_log.txt
    Write-Host "Despues de la falla: $espera s | tareas terminadas: $hechas"
}

# Tiempo total desde que se lanzó la aplicación 2
$total2 = [math]::Round(((Get-Date) - $INICIO2).TotalSeconds, 0)
Write-Host "La aplicacion 2 termino. Tiempo total aproximado: $total2 s"
```

### 5.6 Traer las evidencias y comprobar la recuperación

```powershell
# Copiar el resultado y el registro de la aplicación 2
docker cp spark-master:/opt/spark/work-dir/05_app2_salida.txt (Join-Path $LAB "05_app2_salida.txt")
docker cp spark-master:/opt/spark/work-dir/05_app2_log.txt (Join-Path $LAB "05_app2_log.txt")

# Guardar los registros del master y del nodo eliminado (2>&1: los logs de Spark van al canal de errores)
$logMaster = docker logs spark-master 2>&1
Set-Content -Path (Join-Path $LAB "05_master_log.txt") -Value $logMaster
$logWorker3 = docker logs spark-worker-3 2>&1
Set-Content -Path (Join-Path $LAB "05_worker3_log.txt") -Value $logWorker3

# Guardar el estado del master DESPUÉS de la falla y la lista de contenedores
$ESTADO = Invoke-RestMethod -Uri "http://localhost:8080/json/"
Set-Content -Path (Join-Path $LAB "05_master_despues_falla.json") -Value (ConvertTo-Json -InputObject $ESTADO -Depth 4)
$contenedores = docker ps -a --filter "label=lab=lab10"
Set-Content -Path (Join-Path $LAB "05_contenedores_tras_falla.txt") -Value $contenedores

# 1) ¿Terminaron las 48 tareas? ¿Qué nodo hizo cuántas?
Get-Content -Path (Join-Path $LAB "05_app2_salida.txt")

# 2) El driver detectó la pérdida del ejecutor
Select-String -Path (Join-Path $LAB "05_app2_log.txt") -Pattern "Lost executor", "is now LOST"

# 3) El master retiró el nodo muerto
Select-String -Path (Join-Path $LAB "05_master_log.txt") -Pattern "Removing worker", "lost worker"

# 4) Tareas que se reintentaron (el ".1" significa segundo intento) y fin del trabajo
Select-String -Path (Join-Path $LAB "05_app2_log.txt") -Pattern "Starting task \d+\.1 ", "Job 0 finished"
```

> Nota: `spark-worker-3` aparece en el resultado con **algunas tareas**: son las que **terminó y entregó antes** de la falla. Esas no se repiten; solo se repiten las que estaba haciendo **en el momento** de la falla.

> 📝 **P9.** Después de `docker kill`, ¿qué estado muestra `docker ps -a` para `spark-worker-3`? ¿Qué mensajes aparecieron en el registro del driver y en el del master?
>
> 📝 **P10.** ¿Terminó la aplicación 2 con **48 de 48** tareas? ¿Cuántas tareas se reintentaron (líneas con `.1`) y por qué solo esas?
>
> 📝 **P11.** Sin fallas, 48 tareas de 10 s con 3 núcleos tardarían unos 160 s de trabajo. ¿Cuánto tardó tu aplicación 2? Explica la diferencia.

---

## Paso 6 · Resumen de evidencias · ⏱ 31–35 min

**Por qué:** un administrador no dice «funcionó»: **lo demuestra con datos**. Juntamos en una tabla los números clave de las dos aplicaciones.

```powershell
# Leer la duración y el total de tareas de la aplicación 1
$dur1 = (Select-String -Path (Join-Path $LAB "04_app1_salida.txt") -Pattern "DURACION_SEGUNDOS").Line
$res1 = (Select-String -Path (Join-Path $LAB "04_app1_salida.txt") -Pattern "RESULTADO").Line

# Leer los mismos datos de la aplicación 2
$dur2 = (Select-String -Path (Join-Path $LAB "05_app2_salida.txt") -Pattern "DURACION_SEGUNDOS").Line
$res2 = (Select-String -Path (Join-Path $LAB "05_app2_salida.txt") -Pattern "RESULTADO").Line

# Contar los reintentos de tareas en la aplicación 2
$reintentos = (Select-String -Path (Join-Path $LAB "05_app2_log.txt") -Pattern "Starting task \d+\.1 ").Count

# Armar los dos renglones de la tabla
$fila1 = [PSCustomObject]@{ Aplicacion = "app1_dos_nodos"; Nodos = 2; Falla = "No"; Resultado = $res1; Duracion = $dur1; Reintentos = 0 }
$fila2 = [PSCustomObject]@{ Aplicacion = "app2_tres_nodos_falla"; Nodos = "3 (luego 2)"; Falla = "Si, nodo 3 a los 2 min"; Resultado = $res2; Duracion = $dur2; Reintentos = $reintentos }

# Guardar la tabla como CSV (se reescribe completa: idempotente) y mostrarla
$RESUMEN = Join-Path $LAB "06_resumen.csv"
Export-Csv -InputObject $fila1 -Path $RESUMEN -NoTypeInformation -Encoding UTF8
Export-Csv -InputObject $fila2 -Path $RESUMEN -NoTypeInformation -Encoding UTF8 -Append
Import-Csv -Path $RESUMEN
```

> 📝 **P12.** Como administrador: ¿qué ventajas y qué riesgos tiene montar un clúster con contenedores? Y si en lugar de un worker se hubiera caído el **master**, ¿qué crees que pasaría?

---

## Paso 7 · Limpieza, empaquetado y entrega · ⏱ 35–40 min

**Por qué:** un administrador **siempre apaga lo que encendió**: en la nube, un clúster olvidado genera una factura. Además, los contenedores encendidos bloquean memoria de tu equipo.
**Para qué:** el .zip guarda **qué se produjo**; la bitácora, **quién, cuándo y cómo**.

```mermaid
flowchart LR
    A["Borrar contenedores<br/>y red del lab"] --> B["Compress-Archive<br/>.zip en el Escritorio"]
    B --> C["Stop-Transcript<br/>cierra la bitácora"]
    C --> D["Correo con<br/>.zip + bitácora"]
    D --> E["Hoja de respuestas<br/>en la siguiente clase"]
```

### 7.1 Borrar los contenedores y la red del laboratorio

Solo se borran los contenedores con la etiqueta `lab=lab10`. **La imagen se conserva** (para no descargarla otra vez).

```powershell
# Lista de contenedores del laboratorio (encendidos o apagados)
$contenedoresLab = docker ps -a -q --filter "label=lab=lab10"

# Borrar cada uno a la fuerza (-f: aunque esté encendido)
foreach ($c in $contenedoresLab) { docker rm -f $c }

# Borrar la red si todavía existe
$redExiste = docker network ls --filter "name=^lab10-red$" --format "{{.Name}}"
if ($redExiste) { docker network rm $RED }

# Confirmar que ya no queda nada del laboratorio (no debe mostrar contenedores)
docker ps -a --filter "label=lab=lab10"
```

### 7.2 Empaquetar las evidencias en un .zip

```powershell
# Registrar la hora de término en las evidencias
Add-Content -Path (Join-Path $LAB "01_equipo.txt") -Value "Fin: $(Get-Date)"

# Nombre y ruta del .zip en el Escritorio
$ZIP = Join-Path $ESCRITORIO ("lab10_" + $env:ALUMNO_CUENTA + ".zip")

# Comprimir todo el contenido de la carpeta del proyecto; -Force reemplaza el .zip si ya existía
Compress-Archive -Path (Join-Path $LAB "*") -DestinationPath $ZIP -Force

# Confirmar que existe y ver su tamaño
Get-Item -Path $ZIP
```

### 7.3 Cerrar la bitácora y verificarla

```powershell
# Detener la bitácora
Stop-Transcript

# Verificar que la bitácora contiene tu identidad
Select-String -Path $BITACORA -Pattern "ALUMNO_CUENTA", "ALUMNO_NOMBRE", "LAB_GRUPO"

# Abrir el Escritorio para ver los dos archivos que se envían
explorer $ESCRITORIO
```

### 7.4 Enviar por correo

| Campo | Contenido |
|---|---|
| Para | El correo que indique el profesor, antes de la fecha límite que te haya dado |
| Asunto | `[SO] Lab 10 Spark cluster Docker – NUMERO_DE_CUENTA` |
| Adjunto 1 | `lab10_NUMERO_DE_CUENTA.zip` (Escritorio) |
| Adjunto 2 | `bitacora_lab10_NUMERO_DE_CUENTA.txt` (Escritorio) |
| Cuerpo | Nombre completo, número de cuenta y grupo |

> ⚠️ **Los dos adjuntos son obligatorios.** El .zip y la bitácora juntos permiten corroborar la ejecución correcta de **toda** la práctica. La **hoja con las 12 respuestas** se entrega a mano al profesor en la siguiente clase.

---

## Anexo A · Bloque de reanudación (si se cerró PowerShell)

Abre una ventana nueva, **cambia tus datos** y pega este bloque. Vuelve a definir todo y **continúa la misma bitácora**. Los contenedores siguen vivos aunque cierres PowerShell. Después sigue en el paso donde te quedaste (si estabas en el Paso 4 o 5, define de nuevo `$NODO` antes de repetir el 4.2).

```powershell
# Identidad (CAMBIAR por los mismos valores del Paso 1)
$env:ALUMNO_CUENTA = "1234567"
$env:ALUMNO_NOMBRE = "Nombre Apellido Apellido"
$env:LAB_GRUPO = "LIA-3xx"

# Rutas y entrada a la carpeta del proyecto
$ESCRITORIO = [Environment]::GetFolderPath("Desktop")
$LAB = Join-Path $ESCRITORIO "lab_10_spark_cluster_docker"
$null = New-Item -ItemType Directory -Path $LAB -Force
cd $LAB

# Continuar la misma bitácora
$BITACORA = Join-Path $ESCRITORIO ("bitacora_lab10_" + $env:ALUMNO_CUENTA + ".txt")
try { Stop-Transcript -ErrorAction Stop } catch { }
Start-Transcript -Path $BITACORA -Append
Write-Host "REANUDACION de la practica"
Get-ChildItem Env:ALUMNO*

# Datos del clúster
$IMAGEN = "apache/spark:4.3.0"
$RED = "lab10-red"
$SCRIPT = Join-Path $LAB "lab10_tareas.py"

# Ver qué contenedores del laboratorio existen y en qué estado
docker ps -a --filter "label=lab=lab10"
```

> Los argumentos del master (`$argsMaster`, bloque 3.2) solo se necesitan si el master **no existe**. Si `docker ps -a` lo muestra, basta con `docker start spark-master`.

---

## Anexo B · Solución de problemas

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `error during connect` o *The system cannot find the file specified* | Docker Desktop no está abierto o sigue arrancando | Abrir Docker Desktop **una sola vez** y esperar **Engine running** |
| `permission denied` / *access denied* al usar `docker` | El usuario no está en el grupo **docker-users** | Agregar tu usuario al grupo (requiere una cuenta de administrador del equipo) y cerrar sesión de Windows |
| `docker pull` muy lento o falla | Conexión lenta o inestable | Descargar con anticipación o en otro momento; repetir el 2.2 (es idempotente) |
| `port is already allocated` al crear el master | Otro programa usa el puerto 8080 o 4040 | Cerrar ese programa; o cambiar `"8080:8080"` por `"8090:8080"` y usar `localhost:8090` |
| `Conflict. The container name ... is already in use` | Se creó antes con otro bloque | Repetir el bloque 3.3 o 4.2: detectan que existe y solo lo encienden |
| `Invoke-RestMethod` no responde | El master aún arranca | Esperar 10 s y repetir el bloque 3.4 |
| El master dice **0 nodos** después del 4.2 | El worker arrancó antes que el master terminara | Esperar 10 s y consultar de nuevo; revisar `docker logs spark-worker-1` |
| La aplicación se queda en *WAITING* en `localhost:8080` | No hay núcleos o memoria libres | Verificar que haya nodos vivos; que no corran dos aplicaciones a la vez |
| La aplicación 2 terminó **antes** de eliminar el nodo | El equipo fue más rápido de lo previsto | Repetir el 5.2, esperar solo 60 s (sin el 5.3) y hacer el 5.4 |
| Tras el `docker kill`, el avance se detiene 1 o 2 minutos | Spark espera a confirmar que el nodo murió (tiempo de espera de latidos) | Es normal: seguir esperando el 5.5; la aplicación termina sola |
| El equipo se pone muy lento | Poca memoria para Docker | Cerrar navegadores y programas pesados; Docker Desktop → *Settings* → *Resources* |
| En `localhost:8080` los enlaces a los workers no abren | Apuntan a IP internas de Docker | Normal: solo el master (8080) y la aplicación (4040) se publicaron en Windows |

---

## Anexo C · Las 12 preguntas en una sola lista (para la hoja a mano)

| # | Paso | Pregunta |
|---|---|---|
| P1 | 1 | ¿Por qué usar `GetFolderPath("Desktop")` y no una ruta escrita a mano? Dos situaciones donde fallaría. |
| P2 | 1 | ¿Qué demuestra la bitácora que el .zip por sí solo no demuestra? |
| P3 | 2 | Diferencia entre imagen y contenedor, con una analogía. |
| P4 | 2 | ¿Qué pasos del Lab 09 nos ahorra la imagen y qué riesgo reduce usar la misma en todos los nodos? |
| P5 | 3 | ¿Para qué sirve la red `lab10-red`? ¿Por qué buscar nodos por nombre y no por IP? |
| P6 | 3 | ¿Qué hace y qué no hace el master? Compáralo con el planificador del SO. |
| P7 | 4 | Tareas por nodo y duración de la app 1. ¿Por qué ~60 s y no 120? |
| P8 | 4 | ¿Dónde corre el driver y dónde los ejecutores? Papel de cada uno. |
| P9 | 5 | Estado de `spark-worker-3` tras `docker kill` y mensajes en los registros del driver y del master. |
| P10 | 5 | ¿48 de 48? ¿Cuántas tareas se reintentaron y por qué solo esas? |
| P11 | 5 | Duración real de la app 2 contra ~160 s sin fallas. Explica la diferencia. |
| P12 | 6 | Ventajas y riesgos de un clúster con contenedores. ¿Qué pasaría si cae el master? |
