# Efecto de succión y las turbulencias generadas por el flujo de aire.

> **Ruta de aprendizaje:** [Aerodinámica](../Readme.md) → **Contexto físico** → [Caso CFD: camión sobre ciclista](../case_1/Readme.md) → [Caso CFD: distancia segura](../case_2/Readme.md)

Existen efectos aerodinámicos alrededor de vehículos grandes, como un camión, que pueden afectar el equilibrio y la estabilidad de un ciclista que transita cerca de ellos. Las ruedas, la carrocería y el remolque producen regiones de presión, separación y estela con diferentes orígenes físicos. Estos fenómenos no deben tratarse como un único “efecto Venturi”.

------

## Diferencias físicas fundamentales

| Fenómeno | Qué representa | Efecto principal sobre el ciclista | No confundir con |
|---|---|---|---|
| **Presión** | Fuerza normal por unidad de área ejercida por el aire sobre una superficie. | Puede producir un empuje lateral o un momento de volteo. | Velocidad o succión como conceptos independientes. |
| **Estela** | Región aguas abajo del cuerpo donde la velocidad cambia y aparecen velocidades menores, recirculación y vorticidad. | Intensidad turbulenta variable y fuerzas laterales oscilantes. | Una simple región de baja presión. |
| **Separación del flujo** | Desprendimiento de la capa límite de una superficie cuando ya no puede continuar adherida. | Forma estelas, vórtices y regiones de presión irregular. | La aceleración que ocurre en un conducto estrecho. |
| **Venturi simplificado** | Modelo popular que describe una disminución de presión asociada al aumento de velocidad en un paso estrecho y estable. | Puede explicar cualitativamente parte de la aceleración en una abertura lateral idealizada. | La estela, el desprendimiento, la turbulencia o el fenómeno completo alrededor de un camión. |

La fuerza aerodinámica sobre el ciclista no está determinada por la presión estática sola: depende de la distribución integrada de presión y esfuerzo cortante sobre toda su superficie.

## Presión y fuerza aerodinámica

La presión estática es una magnitud escalar. Cuando actúa sobre una superficie, produce una fuerza normal cuya dirección depende de la orientación de esa superficie:

$$
d\mathbf{F}_p = -p\,\mathbf{n}\,dA
$$

El signo negativo indica que la presión empuja desde el exterior hacia la superficie.

El esfuerzo cortante, asociado a la viscosidad y al gradiente de velocidad cerca del cuerpo, contribuye principalmente al arrastre viscoso. Sobre geometrías generales, la fuerza neta se obtiene integrando ambos efectos:

$$
\mathbf{F}_{aero}
=
\int_A
\left[
-p\mathbf{n}
+
\boldsymbol{\tau}\cdot\mathbf{n}
\right]dA
$$

Por tanto, describir la interacción como “presión baja que succiona” es una simplificación útil solo si se utiliza para indicar el sentido de una diferencia de fuerzas. No demuestra por sí sola cuál es el mecanismo ni cuánto vale la fuerza neta.

## Estela

La estela es la región formada aguas abajo de un cuerpo. Puede contener:

- velocidades menores que la corriente incidente;
- recirculación;
- gradientes fuertes de velocidad;
- vórtices que se desprenden de manera alternada o irregular;
- turbulencia dependiente del tiempo.

En un camión, la geometría de la carrocería, las ruedas, el remolque y las separaciones producen una estela extensa y tridimensional. Durante el adelantamiento, el ciclista puede entrar y salir sucesivamente de esta región, por lo que la fuerza lateral puede cambiar rápidamente aunque la presión promedio disminuya o aumente.

La estela no es sinónimo de baja presión. Puede existir presión baja, recirculación y turbulencia al mismo tiempo, pero se requieren mediciones o cálculos CFD para determinar su distribución real.

## Separación del flujo

La separación ocurre cuando la capa límite pierde capacidad para seguir el contorno de una superficie debido a una región desfavorable de presión o a la geometría del cuerpo.

Ejemplos asociados con un camión y sus ruedas son:

- el flujo alrededor de la parte frontal de una rueda expuesta;
- el borde posterior de la carrocería;
- discontinuidades entre cabina y remolque;
- huecos o zonas de engranaje aerodinámico.

La separación genera regiones de recirculación y contribuye a la estela y a la generación de vórtices. Su intensidad depende de la velocidad, la rugosidad, el número de Reynolds, el modelo de turbulencia y la geometría. Por eso no debería atribuirse toda la separación a las ruedas ni a un único punto del paso.

## Uso correcto e incorrecto del término “efecto Venturi”

### Uso simplificado válido

Puede utilizarse “efecto Venturi” como descripción pedagógica para referirse a la aceleración del aire en un estrechamiento y a la reducción de presión asociada a ese comportamiento. Su uso resulta comprensible si se presenta como una analogía cualitativa y se hacen explícitas las diferencias con el caso real.

En un conducto estacionario sin pérdidas y suficientemente estable, el principio de Bernoulli puede escribirse a lo largo de una línea de corriente como:

$$
p+\frac{1}{2}\rho v^2+\rho gh=\text{constante}
$$

Esta ecuación describe una aproximación energética. No constituye por sí sola una predicción completa de la fuerza lateral sobre un ciclista ni reemplaza las ecuaciones de Navier-Stokes en un flujo separado y turbulento.

### Simplificaciones que deben evitarse

- **No interpretar el Bernoulli como una fuerza:** relaciona presión y velocidad, pero no identifica una fuerza lateral sin conocer cómo se distribuye la presión sobre el cuerpo.
- **No suponer que el paso lateral es un conducto cerrado:** el espacio entre el camión y el ciclista comunica libremente con el entorno y presenta intercambio transversal de flujo.
- **No atribuir todo el fenómeno a la contracción:** la geometría del camión genera estela, separación, recirculación y variación temporal.
- **No llamar “succión” a cualquier fuerza hacia el camión:** la fuerza puede deberse a una diferencia de presión entre superficies, a esfuerzos viscosos o a un gradiente de presión creado por el flujo incidente.
- **No tratar el término como una explicación cuantitativa:** el efecto Venturi no proporciona por sí mismo un coeficiente, una fuerza máxima ni una distancia segura.

------

## Turbulencias y Pérdida de Equilibrio

El paso de un camión a alta velocidad provoca dos tipos principales de inestabilidad en un ciclista:

### 1. El Golpe de Presión (Empuje inicial)

Cuando la parte delantera del camión pasa junto al ciclista, desplaza una gran cantidad de aire hacia afuera y hacia los lados.

- El camión actúa como un obstáculo que desplaza aire y puede generar una zona de **presión elevada** delante de su costado.
- El ciclista experimenta una ráfaga lateral que puede empujarlo **lejos del camión**.
- Este empuje inicial está relacionado principalmente con el campo de presión frente al vehículo y con el flujo que se desplaza alrededor de él.

### 2. Succión aparente o diferencia de presión lateral

Este es el momento más peligroso. Justo después de que la cabina y la parte más ancha del camión han pasado, se forma una zona de **baja presión** a lo largo de su costado.

- El aire que pasa entre el camión y el ciclista puede acelerarse a medida que cambia la geometría del paso lateral.
- La aceleración puede acompañarse de regiones de presión menor, pero la fuerza resultante es la diferencia integrada entre el campo de presión y los esfuerzos alrededor del ciclista.
- Como aproximación didáctica, algunos textos describen esta reducción como un **efecto Venturi**. En una simulación real, la estela, la separación y los vórtices también deben incluirse.
- Una fuerza hacia el camión no implica necesariamente que exista un vacío ni que el ciclista sea “succionado” como si estuviera dentro de una tubería.
- Si el ciclista no puede generar un contramomento suficiente, puede perder el control, según su velocidad, posición, geometría y tiempo de reacción.

### El Rol Específico de las Ruedas y el Camión

La cabina y el remolque son los principales generadores de cambios globales de presión y estela. Las ruedas pueden contribuir a fenómenos localizados:

- **Turbulencia de rotación:** las ruedas que giran pueden modificar el flujo lateral y generar vorticidad.
- **Separación alrededor de las ruedas:** el aire que rodea una rueda expuesta puede separarse y formar torbellinos locales.
- **Interacción con el suelo:** el movimiento relativo del suelo y las ruedas modifica el flujo inferior y puede acoplarse con la estela de toda la carrocería.

Estas contribuciones se añaden a los efectos de la carrocería; no tienen por qué dominar individualmente el campo completo.

------

## Consejos de Seguridad para Ciclistas

Para mitigar estos efectos peligrosos, los ciclistas deben tomar precauciones específicas al ser adelantados o al adelantar a vehículos pesados:

- **Aumentar Distancia:** La forma más efectiva de evitar el peligro es **mantener una distancia lateral mínima de 1.5 metros** con cualquier vehículo grande. Cuanto mayor sea la distancia, menor será la intensidad de la fuerza de succión y empuje.
- **Anticipación y Agarre:** Cuando un camión se acerca, el ciclista debe anticipar la ráfaga y la succión, agarrándose firmemente al manillar para prepararse para contrarrestar los movimientos laterales repentinos.
- **Evitar Puntos Ciegos:** Nunca circular en el tramo medio-lateral del camión, ya que es un punto ciego para el conductor y es la zona donde el efecto de succión es más intenso y prolongado.
- **Bajar la Velocidad:** En túneles o pasos estrechos donde los efectos aerodinámicos se amplifican, es recomendable reducir la velocidad.