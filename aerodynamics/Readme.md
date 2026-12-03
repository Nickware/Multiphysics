# Aerodinamica

La aerodinámica es la rama de la mecánica de fluidos que estudia cómo se mueve el aire y cómo interactúa con los cuerpos que atraviesan ese aire. En términos simples, explica por qué un avión vuela, por qué un carro puede ser más eficiente o por qué ciertos diseños ofrecen menos resistencia al viento. [definicion](https://definicion.de/aerodinamica/)

## Ruta de aprendizaje

Esta ruta organiza el material disponible desde los conceptos iniciales hasta la aplicación de CFD y el análisis de estabilidad. Se recomienda completarla en el orden indicado:

| Etapa | Objetivo | Contenido |
|---|---|---|
| 1. Fundamentos | Comprender fuerza, presión, resistencia, sustentación y separación del flujo. | Las secciones [Ideas clave](#ideas-clave) y [Por qué importa](#por-qué-importa) de esta página. |
| 2. Contexto físico | Diferenciar empuje, succión, estela y turbulencia sin atribuir todos los fenómenos al principio de Bernoulli. | [Física del efecto de succión y turbulencias](physics/Readme.md). |
| 3. Planteamiento CFD | Conocer la geometría, el dominio, el mallado, el solver y el acoplamiento con un modelo dinámico. | [Caso 1: efectos aerodinámicos de un camión sobre un ciclista](case_1/Readme.md). |
| 4. Evaluación de seguridad | Aplicar un barrido paramétrico de distancias y definir criterios de estabilidad. | [Caso 2: dinámica y distancia segura para un ciclista](case_2/Readme.md). |
| 5. Profundización | Seleccionar referencias según el objetivo: perfiles, aeronaves, mecánica de fluidos o diseño aplicado. | [Textos de referencia](#textos-de-referencia) y [Según tu objetivo](#según-tu-objetivo). |

### Conocimientos previos recomendados

- Cálculo diferencial y ecuaciones de conservación.
- Conceptos básicos de mecánica de fluidos: presión, velocidad, viscosidad y número de Reynolds.
- Álgebra vectorial y cálculo de fuerzas y momentos.
- Conceptos elementales de dinámica de cuerpos rígidos.
- Nociones de discretización, mallas y análisis numérico.

### Casos CFD relacionados

Los dos casos de este directorio forman una secuencia aplicada:

1. **[Efectos aerodinámicos de las llantas de un camión sobre un ciclista](case_1/Readme.md)**

   Presenta el flujo de trabajo completo: geometría, dominio, mallado, configuración OpenFOAM, fuerzas sobre el ciclista y acoplamiento con la dinámica.

2. **[Distancia segura y estabilidad de un ciclista](case_2/Readme.md)**

   Extiende el planteamiento mediante una parametrización de distancias y un criterio para determinar cuándo la fuerza lateral se considera manejable.

La documentación de ambos casos describe la metodología propuesta, pero todavía no incluye geometrías, configuraciones, mallas ni resultados de simulación completos. Por tanto, deben clasificarse actualmente como casos de estudio en desarrollo y no como simulaciones reproducibles.

### Resultado esperado de la ruta

Al terminar esta ruta, el lector debe poder explicar la diferencia entre presión, fuerza aerodinámica y estabilidad; identificar las entradas de una simulación CFD; reconocer dónde aplicar refinamiento de malla; interpretar fuerzas laterales; y proponer una matriz de casos con separación, velocidad y ángulo de adelantamiento.

## Ideas clave
- **Resistencia del aire:** es la fuerza que se opone al movimiento de un cuerpo en el aire. [definicion](https://definicion.de/aerodinamica/)
- **Sustentación:** en aeronaves, es la fuerza que ayuda a mantener el vuelo. [youtube](https://www.youtube.com/watch?v=499_QIA2Unw)
- **Flujo de aire:** el patrón con el que el aire pasa alrededor de un objeto influye mucho en su rendimiento y estabilidad. [youtube](https://www.youtube.com/watch?v=499_QIA2Unw)
## Dónde se aplica
- **Aeronáutica:** diseño de alas, fuselajes y estabilidad de aviones. [definicion](https://definicion.de/aerodinamica/)
- **Automoción:** mejora de velocidad, consumo de combustible y adherencia. [motor](https://www.motor.es/que-es/aerodinamica)
- **Arquitectura e ingeniería:** reducción de cargas por viento en edificios y estructuras. [youtube](https://www.youtube.com/watch?v=499_QIA2Unw)
## Por qué importa
La aerodinámica permite diseñar objetos más eficientes, seguros y estables. Un buen diseño aerodinámico reduce pérdidas de energía, mejora el desempeño y puede disminuir el ruido y el consumo. [grupocarman](https://grupocarman.com/blog/2014/04/09/aerodinamica/)
## Una forma intuitiva de verla
> Piense en una bicicleta, un carro y un avión: los tres se mueven dentro del aire, pero cada uno necesita una relación distinta entre resistencia, estabilidad y eficiencia. La aerodinámica estudia justamente cómo lograr esa relación de la mejor manera. [definicion](https://definicion.de/aerodinamica/)

# Textos de referencia 

Hay varios textos de referencia que suelen aparecer una y otra vez en cursos de ingeniería aeronáutica y mecánica de fluidos. Entre los más útiles están los manuales básicos, los libros teóricos clásicos y algunos textos más aplicados al vuelo. [aeroteca](https://www.aeroteca.com/es/aerodinamica/6098-aerodinamica-basica-2-edicion.html)

## Textos básicos

- **Aerodinámica Básica**. Es un texto orientado a fundamentos: flujo, fuerzas aerodinámicas y estimación de cargas sobre alas y perfiles en condiciones sencillas. [aeroteca](https://www.aeroteca.com/es/aerodinamica/6098-aerodinamica-basica-2-edicion.html)
- **Introducción a la Aerodinámica Potencial**. Es muy buen apoyo para la parte teórica, porque desarrolla los fundamentos usados en muchos cursos de aerodinámica básica y también trata flujo en toberas. [books.google](https://books.google.es/books?id=Zw4R0PgHkV0C)
- **Aviation / aerodinámica básica de formación**. Materiales introductorios como los de la autoridad aeronáutica suelen ser útiles para consolidar conceptos elementales de forma muy clara. [anac.gov](https://www.anac.gov.ar/anac/web/uploads/pers_aeron/examenes/ppa/teor-a-y-analisis-de-respuestas-ppa.pdf)

## Textos de referencia más sólidos

- **Fundamentals of Aerodynamics** de John D. Anderson. Es probablemente uno de los libros más citados para una formación seria en aerodinámica, con una cobertura amplia de los fundamentos del flujo compresible e incomprensible, perfiles, alas y capas límite. [studocu](https://www.studocu.com/es-mx/document/universidad-popular-autonoma-del-estado-de-puebla/aerodinamica-de-vuelo/fundamentals-of-aerodynamics-por-john-d-anderson/153097798)
- **Aerodinámica y actuaciones del avión**. Es especialmente valioso si te interesa la aerodinámica aplicada al vuelo y al desempeño de aeronaves. [play.google](https://play.google.com/store/books/details/Aerodin%C3%A1mica_y_actuaciones_del_avi%C3%B3n_13_%C2%AA_edici%C3%B3n?id=Vrz-CAAAQBAJ&hl=en_US)
- **The Elements of Aerofoil and Airscrew Theory**. Aunque es un texto más clásico, sigue siendo muy importante para la teoría de perfiles alares y hélices. [youtube](https://www.youtube.com/watch?v=4IYRO5xYFVg)
- **Theory of Wing Sections**. Muy citado para análisis de secciones alares y comportamiento aerodinámico de perfiles. [youtube](https://www.youtube.com/watch?v=4IYRO5xYFVg)

## Según tu objetivo

- Si se quiere una base **introductoria**, empieza con **Aerodinámica Básica** y luego **Introducción a la Aerodinámica Potencial**. [books.google](https://books.google.es/books?id=Zw4R0PgHkV0C)
- Si busca una base **universitaria fuerte**, inicie con **Fundamentals of Aerodynamics** de Anderson. [es.scribd](https://es.scribd.com/document/815759269/fundamentals-of-aerodynamics-anderson-espanol)
- Si se interesa por la parte **aplicada al avión**, revise **Aerodinámica y actuaciones del avión**. [play.google](https://play.google.com/store/books/details/Aerodin%C3%A1mica_y_actuaciones_del_avi%C3%B3n_13_%C2%AA_edici%C3%B3n?id=Vrz-CAAAQBAJ&hl=en_US)
- Si le atrae la **teoría clásica** de alas y hélices, los textos de aerofoil y wing sections siguen siendo muy valiosos. [youtube](https://www.youtube.com/watch?v=4IYRO5xYFVg)

## Recomendación práctica

> Una ruta muy razonable sería: primero un texto básico, luego Anderson, y después un libro más especializado según tu interés en aviación, diseño de alas o teoría de perfiles. Esa secuencia te da una base conceptual limpia antes de entrar en formulaciones más exigentes. [studocu](https://www.studocu.com/es-mx/document/universidad-popular-autonoma-del-estado-de-puebla/aerodinamica-de-vuelo/fundamentals-of-aerodynamics-por-john-d-anderson/153097798)
