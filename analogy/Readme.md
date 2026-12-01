# Analogías entre sistemas dinámicos

Este documento compara conceptos básicos de la mecánica clásica, la mecánica de fluidos y los sistemas eléctricos. Las analogías permiten observar estructuras matemáticas similares, pero no deben interpretarse como identidades físicas universales.

## 1. Mecánica clásica

La mecánica clásica describe el movimiento de cuerpos mediante variables de posición, velocidad y aceleración.

Para una partícula en una dimensión:

- **Posición:** $x(t)$
- **Velocidad:** $v(t)=\dot{x}(t)=\dfrac{dx}{dt}$
- **Aceleración:** $a(t)=\dot{v}(t)=\ddot{x}(t)=\dfrac{d^{2}x}{dt^{2}}$

En tres dimensiones, la posición y la velocidad son vectores:

$$
\mathbf{x}(t)=
\begin{bmatrix}
x_{1}(t)\\
x_{2}(t)\\
x_{3}(t)
\end{bmatrix},
\qquad
\mathbf{v}(t)=\dot{\mathbf{x}}(t),
\qquad
\mathbf{a}(t)=\dot{\mathbf{v}}(t)=\ddot{\mathbf{x}}(t).
$$

### Segunda ley de Newton

Para una masa constante $m$, la segunda ley de Newton es:

$$
\mathbf{F}(\mathbf{x},\dot{\mathbf{x}},t)
=
m\mathbf{a}
=
m\ddot{\mathbf{x}}.
$$

Por tanto, la ecuación de movimiento puede escribirse como:

$$
\ddot{\mathbf{x}}
=
\frac{1}{m}
\mathbf{F}(\mathbf{x},\dot{\mathbf{x}},t).
$$

Para conocer una trayectoria se necesitan las condiciones iniciales:

$$
\mathbf{x}(t_0)=\mathbf{x}_0,
\qquad
\dot{\mathbf{x}}(t_0)=\mathbf{v}_0.
$$

### Sistema masa-resorte-amortiguador

Para un movimiento lineal con posición $x$, rigidez $k$, amortiguamiento viscoso $c$ y fuerza externa $f(t)$:

$$
m\ddot{x}+c\dot{x}+kx=f(t).
$$

Las constantes físicas determinan la respuesta:

$$
\omega_n=\sqrt{\frac{k}{m}},
\qquad
\zeta=\frac{c}{2\sqrt{km}}.
$$

### Variables fundamentales

- **Posición:** $\mathbf{x}$, ubicación de la masa.
- **Velocidad:** $\mathbf{v}=\dot{\mathbf{x}}$, variación de posición.
- **Aceleración:** $\mathbf{a}=\dot{\mathbf{v}}$, variación de velocidad.
- **Masa:** $m$, inercia lineal.
- **Fuerza:** $\mathbf{F}$, agente que modifica el movimiento.

### Energía y momento

La energía mecánica de una partícula conservativa es:

$$
E=T+U
=
\frac{1}{2}m\lVert \mathbf{v}\rVert^2+U(\mathbf{x}),
$$

donde $T$ es la energía cinética y $U$ es la energía potencial. Si no existen fuerzas disipativas ni externas, $dE/dt=0$.

El momento lineal es:

$$
\mathbf{p}=m\mathbf{v}.
$$

En un sistema aislado, el momento total se conserva.

## 2. Mecánica de fluidos

En un flujo se describen campos que se definen en cada punto y en cada instante. Por ejemplo, la velocidad es un campo vectorial:

$$
\mathbf{v}=\mathbf{v}(\mathbf{x},t).
$$

### Variables fundamentales

- **Densidad:** $\rho(\mathbf{x},t)$.
- **Velocidad:** $\mathbf{v}(\mathbf{x},t)$.
- **Presión:** $p(\mathbf{x},t)$.
- **Viscosidad dinámica:** $\mu$.
- **Temperatura:** $T(\mathbf{x},t)$.

### Conservación de masa

Para un fluido con densidad variable, la ecuación de continuidad es:

$$
\frac{\partial\rho}{\partial t}
+
\nabla\cdot(\rho\mathbf{v})
=
0.
$$

Para un flujo incompresible de densidad constante:

$$
\nabla\cdot\mathbf{v}=0.
$$

### Ecuaciones de Navier-Stokes

Para un fluido newtoniano incompresible:

$$
\rho
\left(
\frac{\partial\mathbf{v}}{\partial t}
+
\mathbf{v}\cdot\nabla\mathbf{v}
\right)
=
-\nabla p
+
\mu\nabla^2\mathbf{v}
+
\rho\mathbf{g}.
$$

El término convectivo $\mathbf{v}\cdot\nabla\mathbf{v}$ hace que las ecuaciones sean no lineales.

### Bernoulli

La ecuación de Bernoulli:

$$
p+\frac{1}{2}\rho v^2+\rho gz=C
$$

se aplica bajo supuestos específicos a lo largo de una línea de corriente: flujo estable, incompresible y sin pérdida viscosa. No debe usarse como una ecuación general para una estela, un flujo separado o un proceso turbulento.

Para gases ideales se usa, si corresponde, la ecuación de estado:

$$
p=\rho R T.
$$

## 3. Sistemas eléctricos

### Variables fundamentales

- **Carga:** $q(t)$.
- **Corriente:** $i(t)=dq/dt$.
- **Voltaje:** $v(t)$.
- **Resistencia:** $R$.
- **Capacitancia:** $C$.
- **Inductancia:** $L$.

El nombre $v$ representa aquí el voltaje. En ecuaciones que incluyen velocidad mecánica o velocidad de fluido conviene usar nombres inequívocos, como $u(t)$ para el voltaje o $\mathbf{v}$ para la velocidad.

### Ley de Ohm

Para una resistencia lineal:

$$
u(t)=R\,i(t).
$$

### Leyes de Kirchhoff

En un nodo:

$$
\sum_k i_k=0.
$$

En una malla:

$$
\sum_k u_k=0.
$$

Los signos deben escogerse consistentemente según la orientación de las ramas.

### Capacitor e inductor

Para un capacitor ideal:

$$
i(t)=C\frac{du_C(t)}{dt},
\qquad
u_C(t)=u_C(t_0)+\frac{1}{C}\int_{t_0}^{t}i(\tau)\,d\tau.
$$

Para un inductor ideal:

$$
u_L(t)=L\frac{di(t)}{dt},
\qquad
i(t)=i(t_0)+\frac{1}{L}\int_{t_0}^{t}u_L(\tau)\,d\tau.
$$

### Circuito RLC serie

Aplicando la ley de Kirchhoff a una malla con inductancia $L$, resistencia $R$, capacitancia $C$ y fuente $u_s(t)$:

$$
L\frac{di}{dt}+Ri+\frac{q}{C}=u_s(t).
$$

Como $i=dq/dt$, también puede escribirse:

$$
L\ddot{q}+R\dot{q}+\frac{1}{C}q=u_s(t).
$$

Si se usa el voltaje del capacitor $u_C=q/C$ como variable:

$$
LC\ddot{u}_C+RC\dot{u}_C+u_C=u_s(t).
$$

## 4. Comparación estructural

### Analogía fuerza-voltaje

En una analogía fuerza-voltaje, la fuerza mecánica se relaciona con el voltaje eléctrico y la velocidad mecánica con la corriente eléctrica:

| Mecánica | Eléctrico |
|---|---|
| Fuerza $f(t)$ | Voltaje aplicado $u(t)$ |
| Masa $m$ | Inductancia $L$ |
| Amortiguamiento viscoso $c$ | Resistencia $R$ |
| Rigidez $k$ | Inverso de la capacitancia $1/C$ |
| Velocidad $\dot{x}(t)$ | Corriente $i(t)$ |
| Desplazamiento $x(t)$ | Carga $q(t)$ |

Con esta selección, la ecuación mecánica:

$$
m\ddot{x}+c\dot{x}+kx=f(t)
$$

tiene la forma eléctrica:

$$
L\ddot{q}+R\dot{q}+\frac{1}{C}q=u_s(t).
$$

La correspondencia es:

$$
L\leftrightarrow m,
\qquad
R\leftrightarrow c,
\qquad
\frac{1}{C}\leftrightarrow k,
\qquad
i=\dot{q}\leftrightarrow \dot{x}.
$$

Esta analogía es exacta a nivel de ecuaciones para componentes lineales. No significa que una masa sea literalmente una bobina ni que la rigidez sea una propiedad eléctrica.

### Analogía fuerza-corriente

También existe una analogía fuerza-corriente. En ella se invierten las correspondencias de voltaje y corriente, junto con las relaciones de impedancia. Debe declararse explícitamente cuál de las dos convenciones se utiliza, porque mezclar ambas produce ecuaciones incorrectas.

## 5. Comparación con fluidos

Los fluidos comparten el lenguaje de balance y disipación, pero no forman una analogía eléctrica directa sin construir variables equivalentes.

| Aspecto | Mecánica clásica | Mecánica de fluidos | Sistemas eléctricos |
|---|---|---|---|
| Variable de flujo o movimiento | Velocidad $\dot{\mathbf{x}}$ | Campo de velocidad $\mathbf{v}$ | Corriente $i$ |
| Esfuerzo o excitación | Fuerza $\mathbf{F}$ | Gradiente de presión $-\nabla p$ | Voltaje $u$ |
| Inercia | Masa $m$ | Densidad y volumen $\rho V$ | Inductancia $L$ |
| Disipación | Amortiguamiento $c$ | Viscosidad $\mu$ | Resistencia $R$ |
| Almacenamiento acumulativo | Elasticidad $k$ | Compresibilidad $1/K$ | Capacitancia $C$ |

En un elemento diferencial, el carácter continuo de los fluidos introduce campos, derivadas parciales y condiciones de contorno. Una analogía eléctrica reducida solo representa parte del comportamiento e requiere que se indiquen sus límites.

## 6. Alcance de las analogías

Las correspondencias siguientes son útiles como analogías pedagógicas:

- Fuerza y diferencia de potencial.
- Velocidad y corriente.
- Masa o densidad inercial y inductancia.
- Fricción o viscosidad y resistencia.
- Elasticidad o compresibilidad y capacitancia.

Estas equivalencias son válidas cuando las ecuaciones adoptadas tienen la misma estructura matemática y las mismas variables normalizadas.

No son válidas como afirmaciones físicas generales si omiten alguno de estos aspectos:

- dependencia espacial o temporal;
- no linealidad;
- disipación;
- almacenamiento de energía;
- condiciones iniciales;
- condiciones de contorno;
- acoplamiento entre variables;
- dimensiones y unidades.

## 7. Métodos comunes

- **Análisis dimensional:** comprobación de consistencia mediante unidades.
- **Transformada de Laplace:** resolución de sistemas lineales invariantes.
- **Análisis variacional:** formulación mediante energía y acción.
- **Análisis de estabilidad:** estudio de perturbaciones alrededor de estados de equilibrio.
- **Teoría de control:** realimentación, observadores y reguladores.
- **Simulación numérica:** integración de ecuaciones diferenciales, CFD y simuladores de circuitos.

## 8. Aplicaciones interdisciplinarias

- Biomecánica: combinación de dinámica de cuerpos y mecánica de fluidos.
- Electrohidrodinámica: interacción entre campos eléctricos y movimiento de fluidos.
- Mecatrónica: integración de sistemas mecánicos, eléctricos y de control.
- MEMS: interacción de mecánica, electricidad y fluidos a escalas pequeñas.
