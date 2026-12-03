# Suite unificada y colección ejecutable

## Propósito

Este documento define lo que debe transformar el repositorio **Multiphysics** en una suite unificada y en una colección completamente ejecutable. El objetivo no es concentrar todas las herramientas en una sola interfaz, sino ofrecer una estructura común, entradas predecibles y resultados verificables desde cualquier ejemplo.

Una suite unificada debe permitir:

- descubrir proyectos por dominio físico y tipo de acoplamiento;
- instalar y ejecutar dependencias con instrucciones probadas;
- automatizar simulaciones desde una línea de comandos;
- comparar resultados con soluciones analíticas, datos de referencia o convergencia numérica;
- reutilizar geometrías, materiales, métodos de postprocesamiento y criterios de validación;
- reproducir los resultados en un entorno limpio;
- distinguir claramente entre documentación conceptual y proyecto ejecutable.

## Principios de diseño

### Un proyecto, un contrato

Cada proyecto debe contener un `README.md`, una descripción de entradas y salida, dependencias y una forma mínima de ejecución. Todos los proyectos ejecutables deben seguir una misma organización lógica:

```text
proyecto/
├── README.md
├── project.toml o manifest.yaml
├── src/ o models/
├── config/
├── data/
├── scripts/
├── reference/
├── tests/
└── results/
```

No es obligatorio usar todos los directorios. Sí es obligatorio que los archivos existentes tengan roles explícitos y que no se mezclen archivos fuente, configuraciones, resultados y datos de prueba sin identificar.

### Ejecución declarativa

El usuario no debería tener que traducir manualmente pasos del README a comandos diferentes. Cada caso debe declarar sus parámetros en archivos de configuración versionados y proporcionar scripts para instalar, ejecutar y validar.

Ejemplo de comandos comunes:

```bash
python tools/multiphysics.py info
python tools/multiphysics.py run simple-rc
python tools/multiphysics.py validate simple-rc
python tools/multiphysics.py run --domain mechanics
```

Los nombres definitivos pueden cambiar, pero la interfaz debe ser consistente para todos los proyectos compatibles con esa arquitectura.

### Reproducibilidad por versión

Cada proyecto debe registrar:

- sistemas operativos probados;
- versiones del sistema, compiladores e intérpretes;
- versión de cada motor de simulación;
- commit o revisión del repositorio;
- parámetros de integración y tolerancias;
- fecha y origen de los datos;
- licencias de geometrías, datos y resultados;
- método utilizado para generar los archivos de salida.

Las propiedades de materiales deben separarse en valores orientativos y valores utilizados. Las unidades deben declararse de forma inequívoca y todas las entradas deben comprobarse antes de iniciar la simulación.

### Validación antes de presentación

Un ejemplo no debe considerarse ejecutable si solo genera un archivo o una gráfica. Debe incluir una prueba que pueda comparar su salida con:

- una solución analítica;
- una solución de referencia versionada;
- un balance físico o energético;
- métricas de convergencia;
- tolerancias numéricas documentadas.

Cuando no exista una referencia independiente, el proyecto debe indicar claramente que se trata de una demostración y no de una validación física.

## Contrato de un proyecto ejecutable

Todo proyecto debe presentar un manifiesto legible que identifica su estado y requisitos mínimos.

```yaml
id: sistema-masa-resorte
title: Sistema masa-resorte-amortiguador
status: ejecutable
domain:
  - mechanics
  - dynamics
type: tutorial
engine: OpenModelica
engine_version: ">=1.24"
entrypoint: scripts/run.py
validation:
  - analytical_solution
  - energy_balance
inputs:
  - config/default.yaml
outputs:
  - results/simulation.csv
  - results/summary.json
expected_runtime: "menos de 1 minuto"
license: "por definir"
```

El archivo exacto puede ser TOML, YAML o JSON, pero debe existir una única fuente de metadatos. Los README deben consumir esa información o enlazarla, no duplicarla sin control.

## Arquitectura de repositorio propuesta

### Orquestador

Una interfaz común debe localizar modelos, cargar manifiestos, verificar dependencias, ejecutar casos y generar informes. Puede implementarse inicialmente como un conjunto de scripts Python, manteniendo la ejecución compatible con Linux y Windows.

El orquestador debe separar cinco operaciones:

1. `discover`: enumera proyectos válidos y su estado.
2. `check`: verifica instalaciones, rutas y versiones.
3. `run`: ejecuta una configuración definida.
4. `validate`: compara resultados con criterios de aceptación.
5. `report`: genera tablas, gráficas y un resumen reproducible.

### Catálogo

Un índice machine-readable debe relacionar cada proyecto con:

- dominio: mecánica, fluidos, electricidad, termomecánica, aerodinámica o biomecánica;
- acoplamiento físico;
- motor numérico;
- estado de madurez;
- nivel de dificultad;
- tiempo estimado de ejecución;
- requisitos de hardware;
- datos necesarios;
- resultados esperados.

Este catálogo puede alimentar el README, una página web y las ejecuciones automatizadas sin mantener múltiples listas manuales.

### Contenedores y entornos

Los proyectos deben agruparse por familias de dependencias cuando sea posible:

- OpenModelica para sistemas y modelos ecuacionales;
- Python para procesamiento, análisis, visualización y orquestación;
- FreeCAD, PrePoMax y CalculiX para un flujo termomecánico;
- OpenFOAM u otros solvers CFD para aerodinámica;
- motores físicos como Bullet, ReactPhysics3D, MOOSE y Project Chrono;
- entornos de análisis biomecánico como OpenSim o OpenCap, con conjuntos de datos cuando sean redistribuibles.

Las versiones críticas deben fijarse mediante contenedores, entornos de paquete o scripts probados. Una configuración mínima y una avanzada deben documentarse por separado.

### Productos de salida

Todo proyecto ejecutado debe producir una salida organizada y versionable:

```text
results/<caso>/<fecha-o-version>/
├── manifest.json
├── stdout.log
├── stderr.log
├── solver.log
├── metrics.json
├── results.csv
├── summary.md
└── figures/
```

Los datos crudos grandes deben mantenerse fuera del control de cambios o distribuirse mediante descarga verificable. Los archivos generados no deben sobrescribir silenciosamente resultados anteriores.

## Estados de madurez

Cada proyecto debe indicar uno de los siguientes estados:

| Estado | Requisitos |
|---|---|
| `conceptual` | Explica teoría o propone una aplicación, sin flujo numérico completo |
| `guiado` | Tiene pasos manuales detallados, pero no existe ejecución automática completa |
| `ejecutable` | Puede iniciarse desde el repositorio y producir archivos de salida predecibles |
| `validado` | Produce métricas comprobables dentro de tolerancias versionadas |
| `estandarizado` | Participa en el orquestador común, CI y catálogo de resultados |

El índice principal debe evitar presentar todos los documentos como proyectos equivalentes.

## Colección mínima inicial

La colección ejecutable debería comenzar con ejemplos pequeños y independientes.

### Nivel 1: sistemas escalares

- Circuito RC con OpenModelica.
- Sistema masa-resorte-amortiguador con OpenModelica.
- Tanque con descarga por orificio.

Cada caso debe incluir:

- parámetros por defecto;
- script de simulación;
- solución analítica o referencia;
- curva de salida;
- prueba de tolerancia;
- exportación CSV y resumen.

### Nivel 2: acoplamientos numéricos

- Termomecánica de freno de disco con geometría, materiales, malla y cargas.
- Aerodinámica paramétrica para fuerzas sobre un ciclista.
- Ejemplo mínimo de interacción con Bullet, ReactPhysics3D o Project Chrono.

Cada caso debe separar geometría, preprocesamiento, cálculo y postprocesamiento. Los artefactos generados deben incluir identificadores de geometría y versión de software.

### Nivel 3: integración multifísica

- Acoplamiento térmico-mecánico con convergencia temporal y de malla.
- Aeroelasticidad o interacción vehículo-entorno.
- Caso biomecánico con movimiento, carga y validación clínica o deportiva.

Este nivel solo debe exponerse como ejecutable cuando existan datos suficientes para comprobar el acoplamiento y documentar sus limitaciones.

## Validación obligatoria

Una colección ejecutable debe tener al menos tres tipos de prueba.

### Pruebas de integración

Comprueban que el modelo se carga, los parámetros son válidos, el solver termina y los archivos esperados se crean.

### Pruebas físicas

Comprueban que el resultado se mantiene dentro de criterios físicos:

- conservación de masa o energía;
- límites de crecimiento o estabilidad;
- invarianza dimensional;
- simetría esperada;
- comparación con soluciones analíticas.

### Pruebas numéricas

Comprueban:

- convergencia al refinar malla o reducir paso de tiempo;
- tolerancia del solver;
- sensibilidad a parámetros relevantes;
- estabilidad ante condiciones límite válidas.

Las pruebas deben quedar registradas junto al proyecto y no solo en comentarios o resultados históricos.

## Integración continua

Cada cambio debe pasar por:

1. comprobación de enlaces internos;
2. validación del manifiesto;
3. comprobación de formatos markdown y archivos de configuración;
4. instalación o detección de dependencias;
5. ejecución de casos rápidos;
6. validación numérica;
7. generación de artefactos temporales;
8. informe de diferencias de resultado.

Los casos lentos o que requieran GPU pueden ejecutarse de forma programada o manual. Deben conservarse al menos un caso rápido por dominio y un conjunto de pruebas mínimas que puedan ejecutarse sin hardware especializado.

## Flujo de contribución

Toda incorporación nueva debe requerir:

- un manifiesto;
- una versión compatible de las dependencias;
- una configuración por defecto;
- un script reproducible;
- archivos de entrada versionados;
- una prueba o criterio de validación;
- un README breve pero completo;
- una declaración de limitaciones;
- licencia y procedencia de datos;
- registro de hardware y software utilizados.

No se debe aceptar un ejemplo que dependa de rutas personales, archivos externos no documentados ni pasos gráficos que no tengan alternativa automática.

## Entrega y documentación

El README principal debe listar la suite con una tabla de estado. Cada proyecto debe incluir:

- objetivo y fenómenos involucrados;
- supuestos;
- ecuaciones o modelo utilizado;
- requisitos;
- instalación;
- ejecución;
- entradas;
- salida;
- validación;
- limitaciones;
- referencias.

La documentación de mejora existente en [README.md](README.md) debe convertirse en criterios de aceptación y riesgos resueltos, no en una lista aislada de tareas.

## Hoja de ruta

### Fase 1: normalización

- Añadir metadatos comunes.
- Crear una plantilla de proyecto.
- Corregir comandos inconsistentes.
- Identificar qué archivos son fuente, configuración o salida.

### Fase 2: ejemplos mínimos

- Automatizar RC y masa-resorte.
- Completar el modelo y script del tanque.
- Añadir una solución o resultado de referencia para cada ejemplo.

### Fase 3: orquestación

- Implementar descubrimiento, comprobación y ejecución comunes.
- Añadir informes JSON y Markdown.
- Crear el catálogo machine-readable.

### Fase 4: casos físicos

- Incorporar geometrías, mallas y entradas del freno de disco.
- Incorporar los escenarios aerodinámicos propuestos.
- Añadir validación numérica y convergencia.

### Fase 5: integración continua

- Ejecutar casos rápidos en cada cambio.
- Publicar resultados y comparaciones.
- Distinguir fallos físicos, numéricos y de entorno.

## Criterios de aceptación

El repositorio puede declararse una suite unificada y una colección completamente ejecutable cuando:

- existe una interfaz común documentada;
- al menos un proyecto ejecutable pertenece a cada dominio principal;
- todos los proyectos ejecutables tienen manifiesto y estado;
- todas las entradas y versiones necesarias están definidas;
- una instalación limpia puede ejecutar un caso mínimo;
- los resultados incluyen métricas y registros;
- las pruebas detectan errores numéricos o físicos;
- los casos lentos también ofrecen una ruta rápida de comprobación;
- no existen rutas locales rígidas ni dependencias implícitas;
- la documentación permite reproducir el resultado sin pasos gráficos obligatorios;
- los límites y el nivel de validación son visibles antes de ejecutar.
