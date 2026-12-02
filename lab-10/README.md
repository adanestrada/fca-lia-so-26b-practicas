# Lab 10 · Un clúster Spark en contenedores: lanzar aplicaciones y sobrevivir a la caída de un nodo

**Materia:** Sistemas Operativos · **Carrera:** Licenciatura en Informática Administrativa (3er semestre)
**Universidad Autónoma del Estado de México (UAEMEX)** · **Duración:** 40 minutos · **Modalidad:** individual, en casa, con el equipo propio del alumno
**Tema:** Sistemas operativos modernos: el cómputo distribuido, caso Spark (continúa el Lab 09)
**Entorno:** Windows 10 u 11 (en español o en inglés) · PowerShell 5.1 o 7 · **Docker Desktop** · imagen pública `apache/spark:4.3.0`

---

## 1. ¿De qué trata esta práctica?

En el **Lab 09** instalamos Java y Spark a mano y lo probamos en **un solo proceso** (`local[*]`) y en un mini clúster dentro de la misma máquina. Hoy damos el siguiente paso: cada pieza del clúster vivirá en **su propio contenedor**, como si fueran **computadoras distintas** conectadas por una red.

Usaremos una **imagen pública lista para usar** (`apache/spark:4.3.0`, la recomendada por la comunidad de Apache Spark) que **ya trae Java 21, Python 3 y Spark instalados**. No hay que instalar nada más.

Lanzaremos dos aplicaciones **desde la línea de comandos** con `spark-submit`, en clústeres **pequeños** (1 núcleo y 768 MB por nodo) para que funcione en cualquier laptop y ninguna aplicación tarde más de 5 minutos:

| Aplicación | Clúster | Trabajo | Duración esperada | Qué demuestra |
|---|---|---|---|---|
| `app1_dos_nodos` | master + **2 nodos** | 24 tareas de 5 s | ~1 minuto | Reparto del trabajo entre nodos |
| `app2_tres_nodos_falla` | master + **3 nodos**; el nodo 3 se **elimina a los 2 minutos** | 48 tareas de 10 s | ~3.5 a 4.5 minutos | **Tolerancia a fallas**: la aplicación termina 48 de 48 tareas con los 2 nodos que quedan |

### Objetivo de aprendizaje

Al terminar podrás:

1. **Levantar** un clúster Spark standalone con contenedores a partir de una imagen pública, sin instalar Java ni Spark.
2. **Lanzar** aplicaciones con `spark-submit` desde la línea de comandos e indicar cuántos núcleos usar.
3. **Comprobar** con evidencias (registros, consola web, estado del master) cómo se reparte el trabajo entre nodos.
4. **Provocar** la caída de un nodo y **demostrar** que la aplicación termina de todos modos, explicando **qué tareas se repiten y por qué**.
5. **Relacionar** lo anterior con conceptos de sistemas operativos: procesos, aislamiento, red, asignación de recursos y tolerancia a fallas.

### ¿Por qué le importa esto a un informático administrativo?

| Lo que hacemos en la práctica | Lo que significa en una empresa |
|---|---|
| Usar una imagen pública oficial | **Estandarizar**: todos los servidores con la misma versión, sin instalaciones manuales |
| Asignar 1 núcleo y 768 MB por nodo | **Dimensionar y limitar** recursos para que un sistema no acapare el equipo |
| Lanzar aplicaciones con `spark-submit` | Operar procesos de datos **programados** (reportes nocturnos, cargas) sin interfaz gráfica |
| Eliminar un nodo a mitad del trabajo | Saber qué pasa cuando **falla un servidor** y si el proceso de negocio se interrumpe |
| Borrar los contenedores al terminar | **Controlar costos**: en la nube, lo que se queda encendido se cobra |
| Bitácora + .zip de evidencias | **Auditoría**: demostrar qué se hizo, quién, cuándo y con qué resultado |

---

## 2. Arquitectura

```mermaid
flowchart TB
    subgraph PC["Computadora del alumno · Windows 10/11"]
        PS["PowerShell<br/>comandos docker + bitácora"]
        NAV["Navegador<br/>localhost:8080 · localhost:4040"]
        DESK["Escritorio<br/>lab_10_spark_cluster_docker<br/>bitácora y .zip"]
        subgraph DD["Docker Desktop · máquina virtual Linux (WSL 2)"]
            IMG[("Imagen apache/spark:4.3.0<br/>Ubuntu + Java 21 + Python 3 + Spark 4.3.0")]
            subgraph RED["Red virtual lab10-red"]
                M["spark-master<br/>administrador del clúster :7077<br/>+ driver (spark-submit)"]
                W1["spark-worker-1<br/>1 núcleo · 768 MB<br/>ejecutor"]
                W2["spark-worker-2<br/>1 núcleo · 768 MB<br/>ejecutor"]
                W3["spark-worker-3<br/>1 núcleo · 768 MB<br/>ejecutor · se elimina"]
            end
        end
    end
    IMG -. "misma imagen" .-> M
    IMG -. "misma imagen" .-> W1
    IMG -. "misma imagen" .-> W2
    IMG -. "misma imagen" .-> W3
    PS -- "docker run / exec / kill / cp" --> DD
    NAV -- "puertos publicados 8080 y 4040" --> M
    W1 & W2 & W3 -- "se registran" --> M
    M -- "docker cp: resultados y logs" --> DESK
```

| Pieza | Qué es | Dónde vive | Recursos |
|---|---|---|---|
| **Master** | Administrador del clúster: lleva la lista de nodos y reparte núcleos y memoria. **No procesa datos** | Contenedor `spark-master` | 256 MB |
| **Driver** | El proceso de cada aplicación: divide el trabajo en tareas y junta resultados | Dentro de `spark-master` (para ahorrar memoria) | 512 MB |
| **Worker** | Nodo de trabajo: ofrece sus recursos y arranca ejecutores | Contenedores `spark-worker-1`, `-2`, `-3` | 1 núcleo, 768 MB (256 MB para el propio worker) |
| **Ejecutor** | Proceso que ejecuta las tareas de una aplicación | Dentro de cada worker | 512 MB |

**Simplificación didáctica:** en un clúster real el driver suele correr en una máquina aparte. Aquí lo ponemos en el contenedor del master para que todo quepa en una laptop.

### La falla: qué pasa por dentro

```mermaid
flowchart LR
    A["App 2 corre<br/>en 3 nodos"] --> B["docker kill<br/>spark-worker-3"]
    B --> C["El driver pierde<br/>al ejecutor 3<br/>(Lost executor)"]
    B --> D["El master retira<br/>el nodo<br/>(Removing worker)"]
    C --> E["Las tareas EN CURSO<br/>del nodo 3 se reintentan<br/>en otro nodo (.1)"]
    C --> F["Las tareas YA ENTREGADAS<br/>por el nodo 3 se conservan"]
    E --> G["48 de 48 tareas<br/>con 2 nodos"]
    F --> G
```

---

## 3. Flujo de la práctica

```mermaid
flowchart LR
    P1["Paso 1<br/>Carpeta, identidad,<br/>bitácora"] --> P2["Paso 2<br/>Docker e imagen"]
    P2 --> P3["Paso 3<br/>Red y master"]
    P3 --> P4["Paso 4<br/>2 nodos + app 1"]
    P4 --> P5["Paso 5<br/>3 nodos + app 2<br/>+ falla"]
    P5 --> P6["Paso 6<br/>Resumen"]
    P6 --> P7["Paso 7<br/>Limpieza, .zip,<br/>entrega"]
```

| Paso | Contenido | Minutos |
|---|---|---|
| Prerrequisitos | Docker Desktop instalado y arrancado; imagen descargada | **antes de empezar** |
| 1 | Carpeta en el Escritorio, `cd`, identidad, `Start-Transcript` | 0–5 |
| 2 | Docker listo; imagen `apache/spark:4.3.0`; comprobar Java y Python dentro | 5–8 |
| 3 | Red `lab10-red` y contenedor master; consola web 8080 | 8–12 |
| 4 | 2 workers; script de prueba; aplicación 1 (24 × 5 s) | 12–20 |
| 5 | Worker 3; aplicación 2 (48 × 10 s); `docker kill` a los 2 minutos; recuperación | 20–31 |
| 6 | Tabla resumen de evidencias | 31–35 |
| 7 | Borrar contenedores y red; .zip; cerrar bitácora; correo | 35–40 |

---

## 4. Prerrequisitos (antes de empezar)

1. **Docker Desktop instalado** en el equipo propio (Windows 10 u 11, contenedores Linux con WSL 2) y el usuario en el grupo **docker-users** (el instalador lo agrega automáticamente).
2. **Docker Desktop iniciado**: el ícono de la ballena quieto y la leyenda **Engine running**.
   > ⏳ **El primer arranque puede tardar varios minutos.** No cierres ni vuelvas a abrir Docker Desktop mientras arranca: reintentar solo lo retrasa.
3. **Imagen descargada** (alrededor de 1 GB): `docker pull apache/spark:4.3.0`. Con una conexión lenta, la descarga puede tardar más que la práctica completa.
4. Al menos **8 GB de RAM** en el equipo y **3 GB libres** en disco. Durante el Paso 5 los contenedores usan, en conjunto, entre 2.5 y 4 GB.
5. Puertos **8080** y **4040** libres en Windows.

**La imagen `apache/spark:4.3.0`** es la imagen oficial de la comunidad de Apache Spark en Docker Hub. Esa etiqueta incluye **Ubuntu 22.04, Java 21 (Eclipse Temurin), Python 3 y Spark 4.3.0 con Scala 2.13**. Corre como un usuario sin privilegios (`spark`) y su carpeta de trabajo es `/opt/spark/work-dir`.

---

## 5. Archivos de esta práctica

| Archivo | Para qué sirve |
|---|---|
| `README.md` | Este documento: visión general, arquitectura, prerrequisitos, entrega y rúbrica |
| `Lab10_Practica_Spark_Cluster_Docker_PowerShell.md` | La guía paso a paso con todos los comandos de PowerShell comentados y las 12 preguntas |

### Evidencias que se generan en `lab_10_spark_cluster_docker`

```mermaid
flowchart LR
    subgraph C["Contenedor spark-master<br/>/opt/spark/work-dir"]
        S1["04_app1_salida.txt<br/>04_app1_log.txt"]
        S2["05_app2_salida.txt<br/>05_app2_log.txt"]
    end
    subgraph E["Escritorio de Windows"]
        L["lab_10_spark_cluster_docker"]
        Z["lab10_CUENTA.zip"]
        B["bitacora_lab10_CUENTA.txt"]
    end
    C -- "docker cp" --> L
    DL["docker logs"] --> L
    J["Invoke-RestMethod<br/>localhost:8080/json"] --> L
    L -- "Compress-Archive" --> Z
```

| Archivo | Paso | Qué demuestra |
|---|---|---|
| `01_equipo.txt` | 1 y 7 | Identidad, equipo, memoria, hora de inicio y fin |
| `02_docker_version.txt` | 2 | Docker instalado y funcionando |
| `02_imagen_java_python.txt` | 2 | La imagen ya trae Java 21 y Python 3 |
| `04_cluster_2_nodos.txt`, `04_master_estado.json` | 4 | Master con 2 nodos vivos |
| `lab10_tareas.py` | 4 | La aplicación de prueba |
| `04_app1_salida.txt`, `04_app1_log.txt` | 4 | Aplicación 1: tareas por nodo, duración, ejecutores |
| `05_master_antes_falla.json`, `05_master_despues_falla.json` | 5 | 3 nodos vivos antes y 2 después |
| `05_app2_salida.txt`, `05_app2_log.txt` | 5 | 48 de 48 tareas; `Lost executor`; reintentos `.1` |
| `05_master_log.txt`, `05_worker3_log.txt`, `05_contenedores_tras_falla.txt` | 5 | `Removing worker`; nodo 3 en `Exited (137)` |
| `06_resumen.csv` | 6 | Tabla comparativa de las dos aplicaciones |

---

## 6. Entrega

Cada alumno envía **un correo**:

- **Para:** el correo que indique el profesor, antes de la fecha límite.
- **Asunto:** `[SO] Lab 10 Spark cluster Docker – NUMERO_DE_CUENTA`
- **Adjuntos obligatorios (los dos):**
  1. `lab10_NUMERO_DE_CUENTA.zip`: todas las evidencias de la carpeta `lab_10_spark_cluster_docker`.
  2. `bitacora_lab10_NUMERO_DE_CUENTA.txt`: la bitácora de PowerShell (en el Escritorio, **fuera** del .zip).
- **Cuerpo:** nombre completo, número de cuenta y grupo.

Además, la **hoja con las 12 respuestas a mano** se entrega al profesor en la siguiente clase.

> **Sin los dos adjuntos no se puede verificar la ejecución.** El .zip demuestra **qué** se produjo; la bitácora demuestra **quién**, **cuándo** y **cómo** se ejecutó cada comando.

---

## 7. Rúbrica (10 puntos)

| Criterio | Puntos | Se cumple cuando… |
|---|---|---|
| Bitácora | 2 | Existe, incluye `ALUMNO_CUENTA`, `ALUMNO_NOMBRE` y `LAB_GRUPO`, y muestra los pasos 1 a 7 |
| Imagen y clúster | 1.5 | `02_imagen_java_python.txt` muestra Java y Python; `04_master_estado.json` muestra 2 nodos vivos |
| Aplicación de 2 nodos | 1.5 | `04_app1_salida.txt` dice 24 de 24 y reparte tareas entre `spark-worker-1` y `spark-worker-2` |
| Tolerancia a fallas | 2.5 | `05_app2_salida.txt` dice 48 de 48; el log del driver tiene `Lost executor` y al menos un reintento `.1`; el master tiene `Removing worker`; el nodo 3 aparece en `Exited (137)` |
| Resumen y limpieza | 0.5 | `06_resumen.csv` existe; la bitácora muestra el borrado de contenedores |
| Hoja de respuestas | 2 | 12 respuestas con palabras propias y con datos de **su** ejecución |

---

## 8. Referencias

- Apache Spark. *Spark Standalone Mode* (master, workers, `--cores`, `--memory`). https://spark.apache.org/docs/latest/spark-standalone.html
- Apache Spark. *Submitting Applications* (`spark-submit`, `--master`, `--total-executor-cores`). https://spark.apache.org/docs/latest/submitting-applications.html
- Apache Spark. *Cluster Mode Overview* (driver, administrador del clúster y ejecutores). https://spark.apache.org/docs/latest/cluster-overview.html
- Apache Spark. *Monitoring and Instrumentation* (consolas web en 8080 y 4040). https://spark.apache.org/docs/latest/monitoring.html
- Docker Hub. *apache/spark* (imagen oficial de la comunidad de Apache Spark). https://hub.docker.com/r/apache/spark
- Apache Software Foundation. *spark-docker* (Dockerfiles de la imagen oficial). https://github.com/apache/spark-docker
- Docker. *Docker Desktop for Windows*. https://docs.docker.com/desktop/setup/install/windows-install/
- Microsoft Learn. *Start-Transcript*. https://learn.microsoft.com/powershell/module/microsoft.powershell.host/start-transcript
- Zaharia, M. y otros (2012). *Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing*. NSDI 2012.
