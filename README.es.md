# ECU 24 Secciones — Firmware de Control de Siembra Agrícola

[**English**](README.md) | **Español**

> Firmware **bare‑metal** para una **ECU de siembra de precisión de 24 secciones** sobre
> NXP **LPC1769** (ARM Cortex‑M3). Código real de producción para maquinaria agrícola:
> control de secciones, dosificación de semilla/fertilizante, actuadores hidráulicos, red
> **CAN/J1939**, un motor de **121 alarmas** y un pipeline CI/CD en contenedores que compila
> y versiona cada release.

![Lenguaje](https://img.shields.io/badge/lenguaje-C-00599C?logo=c&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-NXP%20LPC1769%20%7C%20Cortex--M3-0B6EFD)
![Bus](https://img.shields.io/badge/Bus-CAN%202.0B%20%7C%20J1939%20%2F%20ISOBUS-2E7D32)
![IDE](https://img.shields.io/badge/IDE-MCUXpresso%20%2F%20Eclipse%20CDT-6A1B9A)
![CI/CD](https://img.shields.io/badge/CI%2FCD-AWS%20CodeBuild%20%2B%20Docker-FF9900?logo=amazonaws&logoColor=white)
![Versión](https://img.shields.io/badge/versi%C3%B3n-v4.0.0-blue)
![Licencia](https://img.shields.io/badge/licencia-Proprietary-lightgrey)

---

## Descripción general

Este es el firmware embebido que comanda una **ECU de 24 secciones** para sembradoras
agrícolas. Lee sensores de velocidad, RPM, presión y nivel, decide qué secciones deben
sembrar, acciona salidas de potencia e hidráulicas, y reporta todo al bus del implemento por
**CAN** con un protocolo de estilo **J1939 / ISOBUS**.

El firmware está escrito en **C** sin RTOS: un planificador cooperativo determinista de
procesos con fases `preprocess → process → postprocess` ejecuta la lógica de control a un
ritmo fijo de 20 ms, mientras una capa de abstracción de hardware (HAL) aísla la aplicación
de los periféricos del LPC1769. La configuración se persiste en una **flash SPI externa** con
protección CRC32 y programación en aplicación (IAP).

Es un producto maduro y desplegado en campo: **más de 100 releases**, versionado semántico
derivado de tags de Git y automatización de releases corriendo en Docker sobre AWS.

---

## Características principales

| Área | Qué hace |
|------|----------|
| **Control de secciones** | 24 salidas de potencia independientes, corte de sección, manejo de superposición, hasta **106 surcos** agrupados por producto |
| **Dosificación** | Regulación de semilla y fertilizante con 4 tipos de producto y unidades (sem/m, sem/ha, kg/ha, vueltas/m) |
| **Actuadores** | Salidas configurables: digital, PWM, puente completo (H‑bridge), electroválvula, turbina, acople de embrague, motor hidráulico y cajas |
| **Lazos de control** | **PID** entero y flotante para motores/cajas hidráulicas, lazo de RPM de turbina, máquina de estados de electroválvulas con 4 modos de trabajo |
| **Sensórica** | Entradas analógicas, de frecuencia, digitales, 4–20 mA y ADC multiplexado; sensores de velocidad/RPM/presión/nivel/tolva |
| **Acondicionamiento de señal** | Filtros de **Kalman**, **mediana**, promedio móvil y lógica de debounce |
| **Alarmas** | 121 alarmas, 27 tipos, comparadores configurables (constante / señal / variable global), grupos de alarmas críticas y manejo de ACK |
| **Comunicaciones** | CAN 2.0B con *address claiming*, *keep‑alive*, diccionario PGN/SPN, transporte *fast‑packet* y *multi‑packet* |
| **Persistencia** | Flash SPI externa + CRC32 + verificación de compatibilidad de estructura de memoria + valores seguros por defecto |
| **Diagnóstico** | Tabla de diagnóstico en runtime, proceso de autotest de hardware, watchdog y reporte de causa de reset |
| **Calibración** | Calibración de sensores, corriente de salidas, RPM y velocidad |

---

## Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Lenguaje | C (C99), C++ mínimo |
| MCU | NXP LPC1769 — ARM Cortex‑M3 @ 120 MHz |
| SDK | LPCOpen / CMSIS (NXP), submódulo `libslpc1769` |
| Toolchain | MCUXpresso IDE, build administrado por Eclipse CDT, toolchain GNU ARM |
| Runtime | Bare‑metal, planificador cooperativo de procesos, watchdog |
| Buses | CAN 2.0B, SPI, expansores de I/O, UART de debug |
| CI/CD | AWS CodeBuild + Docker (`mcuxpresso_nxp_builder`), Bash |
| Debug | SEGGER J‑Link (configuración `.launch` incluida) |
| Versionado | `git describe` → `version.h` y `appInfo.json` generados |

---

## Arquitectura

```mermaid
flowchart TD
    MAIN["main.c — lazo de control de 20 ms"] --> NET["ecuNetworkManager<br/>CAN / J1939 / ISOBUS"]
    MAIN --> IO["ioManager / HAL"]
    MAIN --> PM["processManager<br/>planificador cooperativo"]
    PM --> APP["Procesos de App<br/>secciones · dosificación · turbinas · EV · embrague"]
    APP --> ALM["alarmManager<br/>121 alarmas"]
    APP --> DICT["dictionary<br/>SPN / variables globales"]
    IO --> DRV["Drivers<br/>ADC · CAN · SPI · PWM · Timers · Capture"]
    DICT --> FLASH["Flash SPI externa<br/>configuración persistente"]
```

**Diseño en capas:** `App` → `Commons` (procesos, alarmas, comunicación, HAL, diccionario,
filtros) → `Drivers` (periféricos de bajo nivel, config de I/O) → `libslpc1769` (capa de chip y
placa de NXP).

La carpeta `App/Admin` contiene **tablas autogeneradas** (mensajes CAN, señales, I/O, alarmas,
variables) producidas por una herramienta interna *CAN Admin*, que mantiene el contrato de bus
consistente con el resto de la familia de productos.

---

## Estructura del repositorio

```
SW_Ecu_24Secciones/
├── App/
│   ├── main.c                 # punto de entrada y lazo principal de control
│   ├── appConfigParameters.*  # modelo de parámetros configurables
│   ├── appProcess*.c/.h       # orquestación de procesos de la aplicación
│   ├── AppFunctions/          # dosificación, turbina, embrague, I/O configurable
│   ├── AppProcess/            # lectura de sensores, calibración, salidas de sección, alarmas
│   └── Admin/                 # tablas generadas CAN / I/O / alarmas / variables
├── Commons/
│   ├── Communication/         # CAN, J1939, PDU, fast/multi-packet
│   ├── AlarmManager/          # motor de alarmas
│   ├── Dictionary/            # diccionario SPN y variables
│   ├── LowIOTypes/            # gestor de I/O
│   ├── SpecificFunctions/     # PID, filtros, motor DC
│   ├── Processes/             # proceso genérico + planificador
│   ├── Hal/ · Timers/ · Utils/
├── Drivers/
│   ├── LowDrivers/            # ADC, CAN, SPI, timers, capture, IAP, RTC, WDT
│   └── IOConfig/              # PWM, entrada de pulso/frecuencia, config de sistema
├── libslpc1769/               # LPCOpen chip y placa (submódulo git)
├── codebuild/                 # especificación CI y generador de appInfo
├── build.sh                   # entrada local para el build de CI
└── *.launch / *.jlink         # configuración de debug J-Link
```

---

## Puesta en marcha

### Requisitos

- [MCUXpresso IDE](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE) (o Eclipse CDT + toolchain GNU ARM + LPCOpen)
- SEGGER J‑Link para flashear/debuggear
- Git

```bash
git clone https://github.com/maurop25984/FW_ECU_24DOut.git
cd FW_ECU_24DOut
git submodule update --init --recursive
```

### Compilación

**Opción A — MCUXpresso IDE**
1. Importar el proyecto (`File ▸ Import ▸ Existing Projects into Workspace`).
2. Seleccionar el proyecto `ECU_24Secciones` y compilar la configuración `Debug`.
3. Salida: `Debug/ECU_24Secciones.hex`.

**Opción B — Build de CI en contenedor**
```bash
./build.sh
```
Invoca `codebuild/codebuild.sh` y genera `Debug/ECU_24Secciones.hex` más un `appInfo.json`
con versión, hash de Git y metadatos de hardware.
> Requiere acceso a la imagen builder interna de AWS ECR. Para desarrollo local, preferir la Opción A.

### Flasheo y debug

Abrir `ECU_24Secciones JLink Debug.launch` en MCUXpresso, o usar el `script.jlink` incluido con
J‑Link Commander para descargar el `.hex` generado.

---

## Pipeline CI/CD

```
build.sh
  └─ codebuild/codebuild.sh
       └─ codebuild/specFile/buildspec.yml
            ├─ genera version.h desde git describe (semver + número de build)
            ├─ ejecuta el build headless de MCUXpresso en la imagen Docker de NXP
            ├─ renombra el artefacto  ECU_24S_1769_v<major>.<minor>.<patch>.<build>.<desc>.hex
            └─ emite appInfo.json (versión, hash, revisión de PCB, metadatos del MCU)
```

Cada release es completamente reproducible y trazable desde un tag de Git hasta un artefacto
`.hex` versionado y su manifiesto de metadatos.

---

## Puntos destacados de ingeniería

- **C bare‑metal sobre Cortex‑M3** — latencia determinista, sin allocator en el camino de control.
- **Planificador cooperativo** — ciclo de vida de procesos con hooks pre/post, fácil de extender por máquina.
- **Stack estilo J1939 / ISOBUS** — address claiming, 39 mensajes, 125 señales, protocolos de
  transporte (fast y multi‑packet), supervisión de nodos de red.
- **Control de dominio** — lazos PID, lógica de corte de sección, dosificación multiproducto,
  control de turbina y acople de embrague.
- **Robustez** — watchdog, reporte de causa de reset, memoria persistente protegida por CRC32,
  verificación de migración de layout, alarmas con debounce.
- **Procesamiento de señal** — filtros Kalman, mediana y promedio móvil para sensores agrícolas ruidosos.
- **DevOps para embebidos** — builds headless de Eclipse en Docker sobre AWS CodeBuild,
  versionado semántico automático y metadatos de artefacto.

---

## Estado del proyecto

Firmware de producción, en release activo. Último tag: **`release-v4.0.0`**.
El desarrollo sigue un modelo tipo Git‑Flow (`master`, `develop`, `release-vX.Y.Z`,
`feature/HER-*`) con seguimiento de issues en Jira.

---

## Sobre el autor

**Mauro Pivetta** — Ingeniero de firmware embebido y sistemas de control.
Diseño y desarrollo de este firmware: control en tiempo real, redes CAN/J1939, procesamiento
de señal y CI/CD para embebidos.

- GitHub: [@maurop25984](https://github.com/maurop25984)
- Email: maurofpivetta@gmail.com

> Disponible para trabajos freelance / por contrato en firmware embebido, controladores
> industriales y agrícolas, integración CAN/ISOBUS y DevOps para equipos embebidos.

---

## Licencia

Propietaria — © Leaf Agrotronic SRL. Todos los derechos reservados.
Este repositorio se publica como **vitrina de portafolio**; el código no está licenciado para
reutilización ni redistribución. Los componentes de terceros (NXP LPCOpen, libcrc) conservan
sus respectivas licencias.
