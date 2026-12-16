# Docker-virtualNao-PyNaoqi

[![CI - Ejemplo 1: pub/sub contador](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-1-pubsub.yml/badge.svg?branch=main)](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-1-pubsub.yml)
[![CI - Ejemplo 2: latencia y jitter](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-2-latency.yml/badge.svg?branch=main)](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-2-latency.yml)
[![CI - Ejemplo 3: subscribeToEvent](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-3-subscribe-event.yml/badge.svg?branch=main)](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-3-subscribe-event.yml)
[![CI - Ejemplo 4: ALBroker](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-4-albroker.yml/badge.svg?branch=main)](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-4-albroker.yml)
[![CI - Ejemplo 5: multihilo con ALMemory](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-5-multithread.yml/badge.svg?branch=main)](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/actions/workflows/ci-example-5-multithread.yml)

## Propósito y objetivos docentes

Este repositorio permite operar el robot [NAO-V5](http://doc.aldebaran.com/2-1/family/robots/dimensions_robot.html) de Aldebaran mediante el framework **NAOqi**, que solo se ejecuta con **Python 2.7**. Ese framework (obsoleto desde 2020, junto con su versión de Python) no es ejecutable en dispositivos nuevos y, menos aún, en arquitecturas ARM.

Mediante dos contenedores Docker y un entorno de desarrollo basado en [SpecialK](https://gitlab.com/Tetsuo-tek/SpecialK.git)/[SkRobot](https://gitlab.com/Tetsuo-tek/SkRobot.git) se recrea un **NAO virtual** que integra el SDK `naoqi_amd64` y un entorno de desarrollo con Python 2.7 y `pynaoqi`.

Objetivos docentes:
- Comprender el middleware robótico NAOqi (ALMemory, `subscribeToEvent`, ALBroker, concurrencia) y compararlo con ROS 2.
- Practicar reproducibilidad de entornos legados mediante contenedores Docker.
- Introducir integración continua (CI), pruebas automatizadas y observación de latencia/jitter.
- Servir de base para las prácticas de **middleware para el diseño de software en robots** del máster universitario en Robótica e Inteligencia Artificial de la [Universidad de León](https://www.unileon.es/estudiantes/oferta-academica/masteres/mu-robotica-e-inteligencia-artificial/plan-estudios?id=1751007&cursoa=2026&te=M).

> Esta documentación es **docente**. La Wiki amplía cada tema con explicaciones, diagramas y límites. La **actividad 6** (latencia y jitter con distintos tamaños de payload) se documenta como **trabajo pendiente del alumnado** y **no** se resuelve aquí.

## Arquitectura

El repositorio define **dos imágenes** que se ejecutan como **dos contenedores** comunicados por el puerto `9559` (NAOqi).

```mermaid
flowchart LR
    subgraph Host["Máquina anfitriona (amd64)"]
        V["Contenedor virtual_nao<br/>imagen nao<br/>NAOqi SDK 2.1.4.13<br/>escucha en :9559"]
        P["Contenedor naoqi_pySketch<br/>imagen pynaoqi<br/>Python 2.7 + pynaoqi<br/>scripts de work/"]
    end
    P -- "ALProxy / qi (tcp, puerto 9559)" --> V
    LFS["Git LFS<br/>tarballs del SDK"] -.-> V
    LFS -.-> P
```

**Texto alternativo del diagrama:** dos contenedores en la máquina anfitriona; el contenedor `virtual_nao` ejecuta el SDK NAOqi y escucha en el puerto 9559; el contenedor `naoqi_pySketch` ejecuta Python 2.7 con pynaoqi y se conecta al NAO virtual mediante ALProxy/qi; los tarballs del SDK se obtienen con Git LFS.

| Componente | Carpeta | Imagen | Puerto | Rol |
|---|---|---|---|---|
| NAO virtual | `naoqi_virtual/` | `nao` | `9559` | Ejecuta el SDK NAOqi 2.1.4.13 (amd64) |
| Entorno de desarrollo | `naoqi_pySketch/` | `pynaoqi` | — | Python 2.7 + pynaoqi + PySketch/pck; ejecuta los ejemplos |

## Requisitos

- Docker (con soporte para `buildx` y `--platform linux/amd64`).
- Git y **Git LFS** (los tarballs del SDK se almacenan en LFS).
- Arquitectura **amd64** (o emulación amd64): el SDK y la imagen base `python:2.7` son **solo amd64**; construir para `arm64` no funcionará.
- ~310 MB de tarballs del SDK (según `PLAN.md`; descargados con `git lfs pull`). *(tamaño inferido, no verificado localmente)*

## Instalación y ejecución Docker

### 1. Descarga del repositorio y los binarios del SDK (Git LFS)

Los tarballs del SDK (~310 MB en total, según `PLAN.md`) están almacenados con [Git LFS](https://git-lfs.github.com/) y no vienen incluidos en el clon superficial. Antes de construir cualquier imagen, descárgalos:

```bash
# 1. Clona el repositorio
git clone git@github.com:fjrodl/Docker-virtualNao-PyNaoqi.git
cd Docker-virtualNao-PyNaoqi

# 2. Descarga los objetos de Git LFS (tarballs reales del SDK)
git lfs pull

# 3. Verifica que los archivos son binarios reales (no punteros de texto)
file naoqi_virtual/naoqi-amd64-2.1.4.13.tar.bz2 naoqi_pySketch/pynaoqi-python2.7-2.1.4.13-linux64.tar.gz
```

Resultado esperado de `file`:
```
naoqi_virtual/naoqi-amd64-2.1.4.13.tar.bz2: bzip2 compressed data, block size = 900k
naoqi_pySketch/pynaoqi-python2.7-2.1.4.13-linux64.tar.gz: gzip compressed data, ...
```

Si `git lfs` no está instalado, instálalo primero ([instrucciones](https://git-lfs.github.com/)). Sin los binarios reales, la extracción con `tar` fallará durante el `docker build`.

### 2. Creación del contenedor `naoqi_virtual`

```bash
cd naoqi_virtual
docker buildx build --platform linux/amd64 -t nao .
docker run -it --name virtual_nao -p 9559:9559 nao
```

Al ejecutar este comando, el contenedor se inicia y ejecuta automáticamente el NAO virtual.

### 3. Creación del contenedor `naoqi_pySketch`

```bash
cd naoqi_pySketch
docker buildx build --platform linux/amd64 -t pynaoqi .
# Monta la carpeta de trabajo del repositorio en /app del contenedor
docker run -it --name naoqi_pySketch -v "$(pwd)/work:/app" pynaoqi
```

> Los ejemplos de más abajo se ejecutan **desde la raíz del repositorio** y montan `$(pwd)/naoqi_pySketch/work:/app`. Ajusta la ruta del montaje según desde dónde lances el contenedor.

### 4. Comprobar que el NAO virtual funciona

Desde la carpeta `naoqi_virtual`:

```bash
docker run -d --name virtual_nao_check -p 9559:9559 nao
sleep 5
docker logs virtual_nao_check 2>&1 | grep -E "NAOqi version|ALMemory|ServiceDirectory listener"
ss -tlnp | grep 9559
docker stop virtual_nao_check && docker rm virtual_nao_check
```

Resultado esperado en los logs:
```
[I] ... core.naoqi: ..::: starting NAOqi version 2.1.4 :::..
[I] ... qimessaging.servicedirectory: ServiceDirectory listener created on tcp://0.0.0.0:9559
[I] ... qimessaging.servicedirectory: Registered Service "ALMemory" (#4)
```

## Tabla de ejemplos

| # | Nombre / ruta comprobada | Concepto | Workflow CI | Documentación |
|---|---|---|---|---|
| 1 | `naoqi_pySketch/work/pubsub_publisher.py` + `pubsub_subscriber.py` (+ `nao_memory_callback.py`) | Publish/Subscribe básico en ALMemory (contador) | `ci-example-1-pubsub.yml` | [Ejemplo 1](#ejemplo-1-contador-pubsub-básico) |
| 2 | `naoqi_pySketch/work/pubsub_latency.py` | Latencia y jitter por intervalos de llegada | `ci-example-2-latency.yml` | [Ejemplo 2](#ejemplo-2-latencia-y-jitter) |
| 3 | `naoqi_pySketch/work/subscribe_event.py` (+ `nao_subscribe_event_callback.py`) | `subscribeToEvent` (eventos de ALMemory) | `ci-example-3-subscribe-event.yml` | [Ejemplo 3](#ejemplo-3-subscribetoevent) |
| 4 | `naoqi_pySketch/work/nao_broker_demo.py` (+ `nao_broker_module.py`) | Servicio remoto con `qi` (`listenStandalone`/`registerService`) | `ci-example-4-albroker.yml` | [Ejemplo 4](#ejemplo-4-servicio-remoto-albroker) |
| 5 | `naoqi_pySketch/work/nao_multiprocessing_demo.py` | Multihilo/multiproceso con ALMemory (colas + lock) | `ci-example-5-multithread.yml` | [Ejemplo 5](#ejemplo-5-multihilo-con-almemory) |
| 6 | `naoqi_pySketch/work/pubsub_payload.py` | Latencia y jitter con distintos tamaños de payload | **sin CI** (actividad pendiente) | [Ejemplo 6](#ejemplo-6-actividad-pendiente) |

> Los badges de la cabecera reflejan el **estado de los workflows** en GitHub; su resultado no se ha verificado localmente en este entorno (no se construyen imágenes ni se ejecutan los ejemplos aquí).

## CI/CD

**Integración continua (CI) — implementada.** Cinco workflows en `.github/workflows/` (ejemplos 1–5) se disparan en `push` y `pull_request` hacia `main`. Cada uno:
- hace checkout con LFS (`lfs: true`);
- construye las imágenes `nao:test` y `pynaoqi:test` (`--platform linux/amd64`);
- arranca el NAO virtual y espera al puerto `9559`;
- ejecuta el ejemplo y **verifica la salida** con `grep` sobre cadenas concretas;
- limpia contenedores con `if: always()`.

**Entrega y despliegue continuos (Delivery/Deployment) — no implementados.** El repositorio **no** define publicación de imágenes, despliegue ni entornos. Las secciones de la Wiki describen la diferencia entre CI, entrega continua y despliegue continuo, y proponen (como **propuesta**, no implementada) cómo se añadiría entrega continua. Una CI satisfactoria **no** autoriza por sí sola un despliegue sobre hardware físico.

## Pruebas

La verificación de CI es de tipo **smoke/funcional de integración**: comprueba que los contenedores se construyen, que NAOqi arranca y que los scripts producen las cadenas esperadas en los logs. No hay pruebas unitarias formales ni una batería de regresión automatizada. Los límites de validez (SIL frente a HIL y robot físico) se explican en la Wiki.

## Rendimiento

El ejemplo 2 mide **latencia relativa** (intervalo entre llegadas) y **jitter** (desviación estándar de esos intervalos). El ejemplo 6 propone estudiar el compromiso al variar el tamaño del payload. Estas mediciones se obtienen en un entorno **virtualizado (SIL)**, sin garantías de tiempo real; no deben interpretarse como prestaciones del robot físico. Ver «Continuous Performance Testing» en la Wiki.

## Seguridad y limitaciones del software legado

- **Software legado:** NAOqi 2.1.4.13 y Python 2.7 están fuera de soporte; la imagen base `python:2.7` se apoya en Debian buster (EOL, *según los Dockerfiles y `PLAN.md`; pendiente de fuente primaria*), con repositorios movidos a `archive.debian.org`. El SDK es **propietario** y solo binario (amd64).
- **Contenedores:** el contenedor `naoqi_virtual` **sí arranca NAOqi como daemon dentro del contenedor** (`CMD [.../naoqi]`), pero se ejecuta **aislado**: no se conecta a un robot físico ni actúa sobre hardware. Los ejemplos se validan contra el contenedor NAO virtual en localhost, no contra el robot real.
- **CI/CD:** los workflows actuales no declaran `permissions:` explícitas ni fijan las acciones por SHA; son mejoras a considerar (documentadas como recomendaciones en la Wiki, sin modificar los workflows).

## Actividad 6 — pendiente

La **actividad 6** consiste en medir latencia y jitter con **diferentes tamaños de payload** en ALMemory (script `pubsub_payload.py`, sin workflow de CI). Se documenta aquí como **trabajo del alumnado**; este repositorio **no** incluye su solución (ni workflow, ni evaluador, ni umbrales definitivos).

## Ejemplos

Las órdenes siguientes asumen que la imagen `pynaoqi:test` está construida y que el NAO virtual está accesible en `127.0.0.1:9559`. Se ejecutan desde la raíz del repositorio (`Docker-virtualNao-PyNaoqi/`).

### Ejemplo 1: contador (pub/sub básico)

**1. Arranca el NAO virtual (servidor):**

```bash
cd naoqi_virtual
docker run -d --name virtual_nao -p 9559:9559 nao
sleep 5
```

**2. Arranca el suscriptor:**

```bash
docker run -d --name pubsub_subscriber --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/pubsub_subscriber.py
```

Salida esperada (`docker logs pubsub_subscriber`):
```
Conectado a ALMemory en 127.0.0.1:9559
Suscrito a eventos de 'example/test/counter' (callback nao_memory_callback.on_memory_changed)
Esperando publicaciones en 'example/test/counter'. Ctrl+C para salir.
```

**3. Arranca el publicador:**

```bash
docker run --rm --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/pubsub_publisher.py
```

Salida esperada:
```
Conectado a ALMemory en 127.0.0.1:9559
Publicando en 'example/test/counter' cada 2.0 s. Ctrl+C para salir.

[PUBLISHED] example/test/counter = 1
[PUBLISHED] example/test/counter = 2
...
```

El suscriptor recibirá cada valor mediante su callback de NAOqi:
```
[SUSCRIBED] example/test/counter = 1  (mensaje: ...)
[SUSCRIBED] example/test/counter = 2  (mensaje: ...)
```

### Ejemplo 2: latencia y jitter

**1. Arranca el suscriptor de latencia:**

```bash
docker run -d --name pubsub_latency_sub --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/pubsub_latency.py sub
```

**2. Arranca el publicador de contador:**

```bash
docker run --rm --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/pubsub_latency.py pub
```

El publicador escribe un contador incremental en `example/latency/seq` cada 0.5 s. El suscriptor mide el intervalo entre llegadas (latencia relativa) y su desviación estándar (jitter). Salida esperada del suscriptor (los valores numéricos son ilustrativos):

```
Conectado a ALMemory en 127.0.0.1:9559
Suscrito a eventos de 'example/latency/seq'.
...
[SUSCRIBED] example/latency/seq = 1  llegada = 501234 us  (muestra 2)
[SUSCRIBED] example/latency/seq = 2  llegada = 498765 us  (muestra 3)
...
[STATS] ultimas 20 llegadas: intervalo_medio = 500.0 us, jitter = 3.2 us
[RESUMEN] N intervalos medidos.
[RESUMEN] intervalo_medio = 500.0 us
[RESUMEN] intervalo_min = 495 us
[RESUMEN] intervalo_max = 508 us
[RESUMEN] jitter (desv. est.) = 3.2 us
```

> Nota: el script mide el **intervalo entre llegadas** (no un timestamp absoluto), porque ALMemory en NAOqi 2.1 puede truncar enteros a 32 bits.

### Ejemplo 3: subscribeToEvent

```mermaid
sequenceDiagram
    participant C as Contenedor pynaoqi
    participant S as Suscriptor subscribe_event.py
    participant M as Módulo callback nao_subscribe_event_callback.py
    participant A as ALMemory (NAOqi, :9559)
    participant P as Publicador (hilo interno)

    S->>A: ALProxy("ALMemory", ip, 9559)
    S->>A: subscribeToEvent(clave, modulo, metodo)
    A->>M: registra callback
    note over P: bucle insertData(clave, contador)
    P->>A: insertData(clave, valor)
    A->>M: on_event_changed(clave, valor, mensaje)
    M-->>S: imprime [EVENTO] clave=... valor=...
    note over S: bucle time.sleep(0.5) mantiene vivo
    S->>A: unsubscribeToEvent(clave, modulo)  (Ctrl+C)
```

**Texto alternativo:** el suscriptor se conecta a ALMemory, registra un callback con `subscribeToEvent`; un hilo interno publica valores que disparan el callback `on_event_changed`; al salir se cancela con `unsubscribeToEvent`.

```bash
docker run --rm --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/subscribe_event.py
```

Salida esperada (extracto):
```
Conectado a ALMemory en 127.0.0.1:9559
Suscrito a eventos de 'example/subscribe_event/demo' (callback nao_subscribe_event_callback.on_event_changed)
Publicando en 'example/subscribe_event/demo' cada 2.0 s para disparar el evento.
[PUBLISHED] example/subscribe_event/demo = 1
[EVENTO] clave='example/subscribe_event/demo'  valor=1  mensaje='...'
...
```

### Ejemplo 4: servicio remoto (ALBroker)

**Descripción:** este repositorio **incluye una implementación funcional** del ejemplo 4 (`nao_broker_demo.py` + `nao_broker_module.py`) que sirve de **demostración** de cómo NAOqi expone funcionalidad como servicios remotos. En NAOqi 2.1 el registro de módulos Python como servicios remotos se realiza a través del servicio directorio de `qi` (el mecanismo vigente; `ALBroker` y `ALModule` se conservan por compatibilidad). El ejemplo registra `ModuloSaludo` con métodos remotos (`saludar`, `sumar`), escucha en el puerto `55555` (`listenStandalone`), y desde un cliente llama a los métodos y dispara un evento en ALMemory (`raiseEvent`).

**Conceptos clave:**
- El servicio directorio de `qi` es el punto de entrada que registra el módulo Python como servicio remoto.
- Los métodos públicos del objeto quedan expuestos como métodos remotos.
- El broker escucha en un puerto propio (`55555`) y se conecta al NAO en `9559`.
- En NAOqi 2.1 `insertData` no dispara eventos: para disparar un evento hay que usar `raiseEvent`.

**1. Arranca el broker:**

```bash
docker run -d --name nao_broker --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/nao_broker_demo.py broker
```

**2. Ejecuta el cliente:**

```bash
docker run --rm --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/nao_broker_demo.py client
```

Salida esperada del cliente:
```
Conectado al modulo remoto 'ModuloSaludo' en el puerto 55555
[CLIENTE] saludar('alumno') -> 'Hola, alumno!'
[CLIENTE] sumar(21, 21) -> 42
[CLIENTE] Publicado en 'example/broker/saludo' para disparar el evento.

Cliente terminado.
```

Salida esperada del broker (`docker logs nao_broker`):
```
Broker escuchando en 0.0.0.0:55555, conectado a NAO 127.0.0.1:9559
Modulo 'ModuloSaludo' registrado en el broker.
Broker listo. Esperando llamadas de clientes. Ctrl+C para salir.
[MODULO] saludar('alumno') -> 'Hola, alumno!'
[MODULO] sumar(21, 21) -> 42
[EVENTO-BROKER] valor='evento desde ALBroker'
```

### Ejemplo 5: multihilo con ALMemory

`nao_multiprocessing_demo.py` combina publicador, suscriptor y worker con `Queue` y `Lock`:

```bash
docker run --rm --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/nao_multiprocessing_demo.py
```

Salida esperada (extracto):
```
Conectado a ALMemory en 127.0.0.1:9559
Suscrito a eventos de 'example/multithread/contador'.
Multihilo NAOqi activo. Ctrl+C para salir.

[PUBLISHER] example/multithread/contador = 1
[WORKER] clave='example/multithread/contador' valor=1  (procesados=1, compartido=1)
...
```

Comparación con ROS 2 (callback groups y executor multihilo) en la Wiki, capítulo «Arquitectura» y «Pruebas automatizadas».

### Ejemplo 6: actividad pendiente

**Nota:** este ejemplo **no tiene acción de GitHub Actions** asociada; es una **actividad pendiente** para el alumnado.

El objetivo es observar el compromiso al variar el tamaño del paquete publicado en ALMemory (`example/payload/small`, `example/payload/medium`, `example/payload/large`). El script `pubsub_payload.py` permite ejecutarlo manualmente:

```bash
docker run -d --name pubsub_payload_sub --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/pubsub_payload.py sub
```

```bash
docker run --rm --network host \
  -v $(pwd)/naoqi_pySketch/work:/app \
  -e PYTHONPATH=/app:/naoqi/pynaoqi-python2.7-2.1.4.13-linux64 \
  pynaoqi:test python2.7 /app/pubsub_payload.py pub
```

La solución (workflow de CI, umbrales, evaluador y respuestas) **no** se incluye en este repositorio.

> **Aviso:** el docstring del script `pubsub_payload.py` sugiere una tendencia (a mayor tamaño de payload, mayor latencia y jitter), pero **esa relación debe ser medida por el alumnado**, no se presenta aquí como resultado. Los valores de salida del script son **ilustrativos** y no se han verificado en ejecución en este entorno.

### Limpieza

```bash
docker stop virtual_nao pubsub_subscriber pubsub_latency_sub nao_broker 2>/dev/null
docker rm virtual_nao pubsub_subscriber pubsub_latency_sub nao_broker 2>/dev/null
```

## Notas importantes

- **Arquitectura:** el SDK NAOqi (`naoqi-amd64-2.1.4.13-linux64`) y la imagen base `python:2.7` son **solo amd64**; construye siempre con `--platform linux/amd64`. Construir para `arm64` no funcionará.
- **Tarballs del SDK (Git LFS):** `naoqi-amd64-2.1.4.13.tar.bz2` y `pynaoqi-*.tar.gz` están rastreados por Git LFS (véase `.gitattributes`). Asegúrate de tener los binarios reales (`git lfs pull`); los punteros (~133 bytes) no son válidos y la extracción con `tar` fallará.
- **Base image:** `python:2.7` se apoya en Debian buster (EOL, *según los Dockerfiles y `PLAN.md`; pendiente de fuente primaria*); sus repositorios están en `archive.debian.org` (ya corregido en los `Dockerfile`).
- **Sin hardware:** el contenedor NAO virtual arranca NAOqi dentro del contenedor, pero **no** se conecta a un robot físico; los ejemplos se validan contra el contenedor en localhost.

## Licencia y componentes de terceros

El código propio de este repositorio (Dockerfiles, scripts de Python, ejemplos y documentación) se distribuye bajo la [Licencia MIT](LICENSE).

Componentes de terceros con condiciones propias:
- **SDK NAOqi y pynaoqi** (Aldebaran / SoftBank Robotics): software **propietario** distribuido solo en binario, obtenido mediante Git LFS; sujeto a los términos del fabricante.
- **`nao-publisher-template.py`**: template original de SkRobot / SpecialK (Daniele Di Ottavio, Tetsuo-tek), bajo **CC BY-NC-ND 4.0**; se conserva solo como referencia. *(licencia pendiente de verificación contra fuente primaria — CP08)*

## Estructura del repositorio

```
naoqi_virtual/          # Dockerfile y SDK del NAO virtual (puerto 9559)
naoqi_pySketch/         # Dockerfile del entorno de desarrollo (pynaoqi, PySketch, pck)
  work/
    pubsub_publisher.py           # ejemplo 1: publicador de contador
    pubsub_subscriber.py          # ejemplo 1: suscriptor de contador
    nao_memory_callback.py        # módulo de callback del ejemplo 1
    pubsub_latency.py             # ejemplo 2: latencia y jitter
    subscribe_event.py            # ejemplo 3: subscribeToEvent (ALMemory)
    nao_subscribe_event_callback.py  # módulo de callback del ejemplo 3
    nao_broker_demo.py            # ejemplo 4: servicio remoto (broker + cliente)
    nao_broker_module.py          # módulo ModuloSaludo del ejemplo 4
    nao_multiprocessing_demo.py   # ejemplo 5: multihilo con ALMemory
    pubsub_payload.py             # ejemplo 6: latencia y jitter por payload (sin CI, pendiente)
    nao-publisher-template.py     # template original de SkRobot
  boost/                  # librerías boost 1.55 para el runtime de NAOqi
  Dockerfile
README.md               # este archivo (landing, español)
README.es.md            # copia en español (compatibilidad)
PLAN.md                 # plan y evidencia de verificación
LICENSE                 # licencia MIT del código propio
.gitignore
```

## Referencias y Wiki

- Wiki del proyecto: [`Docker-virtualNao-PyNaoqi.wiki`](https://github.com/fjrodl/Docker-virtualNao-PyNaoqi/wiki) — introducción, arquitectura, CI/CD, GitHub Actions, contenedores, pruebas, Continuous Performance Testing, Quality Gates, ciberseguridad, cadena de suministro, DevSecOps en robótica, software legado, actividades docentes, glosario y referencias.
- Documentación oficial de NAOqi/PyNAOqi (Aldebaran/SoftBank): disponible en los portales del fabricante (consulta su vigencia).
- [Git LFS](https://git-lfs.github.com/) · [Docker buildx](https://docs.docker.com/build/building/multi-platform/) · [GitHub Actions](https://docs.github.com/actions).

<p align="center">
  <a href="https://www.unileon.es/universidad/identidad-visual-corporativa">
    <img src="https://www.unileon.es/ficheros/informacion_general/id_visual_corporativa/logotipos_2023/png/logotipo-universidad-de-leon-01.png"
         alt="Logo de la Universidad de León" width="260">
  </a>
</p>
