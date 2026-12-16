# Resumen Final — Teoría de las Comunicaciones

> Construido en conjunto durante las sesiones de estudio. Cada sección se completa a medida que la vamos viendo.

## Índice
1. [Introducción](#1-introducción)
2. [Teoría de la Información](#2-teoría-de-la-información)
3. [Nivel Físico](#3-nivel-físico)
4. [Nivel de Enlace: Protocolos Punto a Punto](#4-nivel-de-enlace-protocolos-punto-a-punto)
5. [Nivel de Enlace: Protocolos de Acceso Múltiple](#5-nivel-de-enlace-protocolos-de-acceso-múltiple)
6. [Nivel de Red: Ruteo](#6-nivel-de-red-ruteo)
7. [Nivel de Red: IP](#7-nivel-de-red-ip)
8. [Nivel de Transporte](#8-nivel-de-transporte)
9. [Nivel de Aplicación](#9-nivel-de-aplicación)
10. [Seguridad en Redes](#10-seguridad-en-redes)

---

## 1. Introducción

### Evolución histórica
- **Conmutación de circuitos** (telégrafo → teléfono): centrales conectaban físicamente dos circuitos para toda la duración de la llamada. Si la central caía, toda la zona quedaba incomunicada.
- **Conmutación de paquetes** (fines de los 50 a fines de los 60, semilla de Internet): objetivo era una red **tolerante a fallas** y **flexible/escalable**. Estrategia: red descentralizada con múltiples caminos, mensajes fragmentados en paquetes que pueden viajar por caminos distintos (cuidado con el orden de llegada).

### Arquitectura de redes — Modelo OSI-ISO (1983)
- Cada host tiene un "sandwich" de capas con responsabilidades bien delimitadas. Las capas se comunican de dos formas:
  - **Layer-to-layer** (misma máquina, capas contiguas: se piden servicios entre sí).
  - **Peer-layer** (misma capa, distinta máquina: hablan un "lenguaje" lógico común).
- 7 capas: Aplicación, Presentación, Sesión, Transporte, Red, Enlace, Física.
- Cada capa agrega **información de control (headers)** al mensaje que baja desde la capa superior → **encapsulamiento/framing**.
- Distinción clave:
  - Capas bajas (Red, Enlace, Física) hacen comunicación **node-to-node** (hablan con el próximo salto, no con el destino final).
  - Transporte es la primera capa **end-to-end** (extremo a extremo).
- Cada capa provee un servicio a la de arriba, caracterizado por: **confiabilidad**, **control de errores**, **control de flujo**.

### Modelo TCP/IP (el que se usa en la práctica)
- Simplificación de OSI: colapsa Presentación y Sesión dentro de Aplicación, y junta Enlace+Física en una capa de acceso a la red.
- 4 capas: Aplicación, Transporte, Internet (Red), Acceso a la Red (Enlace+Física).

| Capa OSI | Unidad de dato | Función |
|---|---|---|
| Aplicación | Datos | Servicio de red para aplicación |
| Presentación | Datos | Representación, cifrado, estandarización |
| Sesión | Datos | Comunicación entre hosts, manejo de sesiones |
| Transporte | Segmento | Ruteo confiable de paquetes entre nodos (end-to-end) |
| Red | Paquete/Datagrama | Direccionamiento, ruteo no confiable (node-to-node) |
| Enlace | Bit/Frame | Conexión confiable en enlace punto a punto |
| Física | Bit | Conexión no confiable en enlace punto a punto |

### Aclaración: ¿quién habla con quién?
- Los routers/switches intermedios **no implementan las 7 capas**: un switch entiende hasta Enlace (2), un router hasta Red (3). No tienen idea de qué es TCP, sesión, HTTP, etc.
- **Capas 1-3 (Física, Enlace, Red) = node-to-node**: se procesan **en cada salto**. La MAC (capa 2) cambia en cada router; el header IP (capa 3) es leído/modificado (TTL) por cada router del camino.
- **Capas 4-7 (Transporte, Sesión, Presentación, Aplicación) = end-to-end**: solo las generan/interpretan los dos hosts extremos. Para los routers del medio, todo esto es carga útil opaca (no la tocan). Por eso Transporte es la primera capa "end-to-end".
- "Peer-layer communication" es **lógica**, no física: los bits siempre bajan hasta la capa física y cruzan el medio; decimos que "la capa N de A habla con la capa N de B" porque el header que agrega la capa N solo lo interpreta esa misma capa del otro extremo, nadie más en el medio.
- **Importante**: las capas no son "del mensaje", son la arquitectura implementada **en cada dispositivo**. Lo que sí "tiene" el mensaje son los headers que se le agregan (encapsulamiento) a medida que baja por la stack del emisor.
  - Un **router** solo tiene implementado hasta capa 3: desencapsula el paquete hasta ahí, lee/modifica el header IP (TTL, destino), pero **no abre** lo que hay adentro (transporte/aplicación) — viaja como bloque opaco. Luego reencapsula con un nuevo header de capa 2 para el siguiente salto.
  - Un **switch** solo tiene hasta capa 2 (ni mira la IP).
  - Solo los **hosts extremos** (origen y destino) implementan las 7 capas completas y hacen el desencapsulamiento total hasta el mensaje de aplicación.
  - Los nodos intermedios no "eligen" no mirar las capas superiores — directamente no las tienen implementadas.

---

## 2. Teoría de la Información

### Contexto (Shannon, 1948)
- Propone un modelo válido para **cualquier tipo de comunicación** (radio, TV, teléfono, datos).
- Cualquier mensaje corre riesgo de llegar mal por culpa del **ruido**, sin importar el canal.
- La **semántica** (el significado) del mensaje es irrelevante para transmitirlo: un mensaje se piensa como una **secuencia con propiedades estadísticas**.
- Idea central: cuanta más **información** (más "sorpresa"/menos redundancia) tiene un mensaje, más esfuerzo hace falta para transmitirlo sin errores.
- Dos teoremas fundacionales:
  1. **Codificación para una fuente sin ruido** → comunicación *eficiente*.
  2. **Codificación para un canal ruidoso** → comunicación *confiable* (da un límite teórico, no dice cómo implementarlo).

### Información y Entropía
- Para un suceso $E$ con probabilidad $P(E)$: $I(E) = \log_2 \dfrac{1}{P(E)}$ bits.
  - A menor probabilidad, mayor información aportada (lo raro "sorprende" más).
  - Si $P(E) = 0.5 \Rightarrow I(E) = 1$ bit → definición de **bit**: la información de elegir entre 2 alternativas equiprobables.
  - **Intuición ("¿por qué la probabilidad se relaciona con la información?")**: información = sorpresa. Si algo era casi seguro que pasara y pasa, no aprendés nada nuevo; si algo era muy improbable y pasa, aprendés mucho. Ejemplo tipo "perro muerde a hombre" (no es noticia, $P$ alta, $I$ baja) vs "hombre muerde a perro" (sí es noticia, $P$ baja, $I$ alta).
    - Ejemplo numérico: moneda cargada 90% cara / 10% ceca → $I(\text{cara})=\log_2(1/0.9)=0.15$ bits, $I(\text{ceca})=\log_2(1/0.1)=3.32$ bits. Lo inesperado (ceca) informa ~22x más.
    - Con moneda justa (50/50) ambos resultados dan exactamente 1 bit — ninguno es más esperado que el otro.
    - Conexión con codificación: por eso conviene código **corto para símbolos frecuentes** y **largo para símbolos raros** (idea base de Huffman; el código Morse ya la usaba: "E" = un punto, "Q" = mucho más largo).
  - **Por qué el logaritmo**: para que la información sea **aditiva** en eventos independientes. Como $P(A\cap B)=P(A)P(B)$, el log convierte esa multiplicación en suma: $I(A\cap B) = I(A)+I(B)$.
- **Fuente de memoria nula**: los símbolos son estadísticamente independientes (el próximo símbolo no depende de los anteriores). Se describe solo con el alfabeto y las probabilidades de cada símbolo.
- **Entropía** $H(S)$ de una fuente: valor esperado de la información por símbolo.
$$H(S) = \sum_{s_i \in S} P(s_i) \log_2 \frac{1}{P(s_i)} = -\sum_{s_i \in S} P(s_i)\log_2 P(s_i) \quad \text{bits}$$
- Interpretaciones: (a) info media ponderada del conjunto de mensajes, (b) incertidumbre promedio sobre el próximo símbolo, (c) información que se gana al observar cada nuevo símbolo.
- Propiedades:
  - $H(S) \geq 0$, y es $0$ solo si un símbolo tiene probabilidad 1 (no hay sorpresa posible).
  - Es **máxima cuando todos los símbolos son equiprobables**: con $n$ símbolos equiprobables, $H(S) = \log_2 n$.
  - Se **minimiza** (→0) cuando un símbolo tiene probabilidad 1 y el resto 0.
  - **Ojo con esta confusión común**: entropía máxima NO es "todos los símbolos poco probables", es **todos igual de probables** (equiprobables). Ejemplo: moneda justa (2 símbolos, $P=0.5$ c/u) → entropía máxima para ese alfabeto, y 0.5 no es "poco probable". Si el alfabeto tiene muchos símbolos equiprobables, ahí sí cada uno queda con probabilidad individual baja ($1/n$) — pero eso es *consecuencia* de repartir la masa de probabilidad entre muchos símbolos por igual, no la causa de la entropía alta. Contraejemplo: distribución $[0.99, 0.01]$ tiene un símbolo con probabilidad bien baja pero **entropía baja** (≈0.08 bits), porque no es equiprobable, está concentrada.
- **Extensión de una fuente de orden $n$**: agrupar símbolos de a $n$. Entropía de la extensión: $H(S^n) = n \cdot H(S)$.

### Codificación
- **Código**: correspondencia entre secuencias de símbolos de la fuente ($\Sigma$) y secuencias de un alfabeto de código ($X$). Objetivo: representación eficiente, eliminando redundancia.
- **Código bloque**: asigna a cada símbolo fuente una secuencia fija de símbolos de código.
- **No singular**: todas las palabras de código son distintas (función inyectiva).
- **Unívocamente decodificable**: ninguna tira de símbolos de código admite más de una decodificación posible.
- **Instantáneo**: se puede decodificar sin necesidad de ver los símbolos siguientes.
  - Condición necesaria y suficiente: **condición de los prefijos** (ninguna palabra es prefijo de otra).
  - Teorema: si un código es instantáneo ⇒ es unívocamente decodificable (la recíproca no vale).
  - Condición de existencia (Kraft): $\sum_i r^{-l_i} \leq 1$, con $r$ = tamaño del alfabeto de código y $l_i$ = longitud de la palabra $i$.
- **Longitud media** de un código: $L(C) = \sum_{s} P(s)\,|C(s)|$.
- **Codificador óptimo**: el que minimiza $L(C)$ para una fuente dada.
  - Idea: asignar palabras **más cortas a los símbolos más probables**.
  - **Huffman**: algoritmo que construye un código óptimo armando un árbol de prioridades según la frecuencia de cada símbolo.
  - **Eficiencia** de un código: $\eta = H(S)/L(C)$.
  - **Teorema (codificación sin pérdida)**: $H(S) \leq L(C)$ — nunca se puede codificar, en promedio, por debajo de la entropía sin perder información.

### Ruido y transmisión real
- Camino real: mensaje → codificador de fuente (comprime a $L$ bits) → codificador de canal (agrega redundancia, palabra de $N$ bits, para poder combatir el ruido) → canal (ruidoso) → decodificador de canal → decodificador de fuente → mensaje.
- Perturbaciones: **atenuación** (la señal pierde intensidad con la distancia; afecta más a frecuencias altas), **distorsión de retardo** (solo en medios guiados; distintas frecuencias viajan a distinta velocidad), **ruido** (térmico, por intermodulación, por diafonía, impulsivo).
- Métricas: **BER** (bit error rate), **SNR** (relación señal/ruido, en dB: $SNR_{dB}=10\log_{10}(SNR)$). A menor SNR, más significativo el ruido.

### Teorema de Capacidad del Canal (Shannon)
$$C_{max} = B \log_2(1 + SNR)$$
- $C_{max}$ en **bits/segundo**, $B$ = ancho de banda (Hz), $SNR$ = relación señal/ruido **en unidades lineales** (si te la dan en dB: $SNR_{lineal}=10^{SNR_{dB}/10}$).
- **Intuición**: más $B$ da más capacidad, pero también deja entrar más ruido térmico (que está distribuido en toda la frecuencia) → empeora el SNR. Más potencia de señal $S$ también da más capacidad, pero genera más no linealidades y ruido de intermodulación. La relación con $SNR$ es **logarítmica** (rendimientos decrecientes); con $B$ es lineal — pero subir $B$ típicamente empeora el $SNR$, así que tampoco es gratis.
- **Es un límite teórico, no una receta**: da el techo máximo de bits/seg transmisibles sin error, pero no dice qué codificación usar para llegar ahí. Aplica independientemente del esquema de modulación (ASK, FSK, PSK...).
- **Ejemplo numérico clásico** (línea telefónica, $B=3000$Hz, $SNR_{dB}=30$dB):
  - $SNR_{lineal} = 10^{30/10} = 1000$
  - $C_{max} = 3000 \cdot \log_2(1001) \approx 3000 \cdot 9.97 \approx 29{,}910$ bps ≈ 30 kbps
  - Por esto los módems analógicos se estancaban en ~33.6 kbps: el canal físico no daba para más, sin importar la modulación.
- **No confundir con Nyquist** (teorema de muestreo, capítulo Nivel Físico): Shannon pregunta "¿cuántos bits de información por segundo puedo mandar de forma confiable dado $B$ y $SNR$?"; Nyquist pregunta "¿a qué frecuencia muestreo una señal analógica para reconstruirla fielmente?" ($f_s > 2f_{max}$). Son teoremas distintos, suelen preguntarse por separado.

### Ideas clave para el final
- Todo se conecta: **entropía baja** = mensaje muy redundante = fácil de comprimir pero "aburrido"; **entropía alta** = mensaje impredecible = poco comprimible, más cercano al límite de Shannon.
- Comprimir bien (fuente) y protegerse del ruido (canal) son objetivos **opuestos**: uno saca redundancia, el otro la agrega a propósito.
- Relacionado con las preguntas de práctica: qué es la información/entropía, cómo se maximiza/minimiza, qué pasa con la entropía al extender una fuente, condición de prefijos, relación $L(C)$ vs $H(S)$, y cómo aplicarías compresión estadística a un texto ASCII (pensar en frecuencias de letras → Huffman).

---

## 3. Nivel Físico

### Qué hace esta capa
- Se encarga de **mover bits de un nodo al siguiente como señales físicas**: voltaje en un cable de cobre, luz en una fibra, ondas electromagnéticas en el aire. No sabe nada de frames, direcciones ni paquetes: solo "pone bits en el medio" y "lee bits del medio".
- Es comunicación **node-to-node** (next hop): el cable o el enlace de radio une dos nodos contiguos, no los extremos. El nodo de al lado puede ser un equipo que el usuario ni conoce, como un router del ISP.
- Retoma el **esquema de Shannon**: *fuente* → *transmisor* (genera la señal) → *canal* (medio físico, **siempre con ruido**, no existe el canal ideal) → *receptor* → *destino*. El objetivo es usar el canal de la forma más eficiente posible.

### Señales: analógicas vs digitales
- **Analógica**: continua en el tiempo y con **infinitos valores** posibles de amplitud. Ejemplo: la voz humana.
- **Digital**: **cantidad finita de valores** (eje vertical discretizado). Los cambios ocurren en momentos discretos marcados por un **reloj**.
- **Idea central**: la información que queremos mandar casi siempre es digital (bits), pero **lo que viaja por el medio siempre es una magnitud física continua** (voltaje, luz, onda EM) y por eso está sometida al ruido. Una buena parte de esta capa trata de cómo pasar de un mundo al otro.
- Conviene separar **dato** de **señal**: el dato (lo que quiero mandar) puede ser analógico o digital, y la señal (cómo lo mando) también. Las 4 combinaciones dan los 4 tipos de modulación (ver más abajo).

### Ondas: los parámetros que se pueden manipular
Una senoide pura es $s(t) = A \sin(2\pi f t + \varphi)$:
- **Amplitud** $A$: la "altura" de la onda (intensidad).
- **Frecuencia** $f$ (Hz): cuántos ciclos completa por segundo. **Período** $T = 1/f$.
- **Fase** $\varphi$: en qué punto del ciclo arranca (corrimiento horizontal).
- **Longitud de onda** $\lambda = v/f$: distancia que ocupa un ciclo en el medio, donde $v$ es la velocidad de propagación.
- Las señales viajan como ondas EM, a una fracción de la velocidad de la luz que depende del medio ($\approx c$ en el vacío, $\approx \frac{2}{3}c \approx 2\times10^8$ m/s en cobre y fibra). Es muy rápido, pero en distancias grandes (un servidor del otro lado del mundo, un satélite) el **delay de propagación** pesa.
- **Modular = codificar bits cambiando A, f o φ**. Por ejemplo: "amplitud alta = 1, amplitud baja = 0". Son las tres perillas que tenemos.
- **Problemas** de la onda en el medio: choca con imperfecciones y pierde energía (**atenuación**), y la perturba el **ruido** (ver cap. 2).

#### En criollo: cada parámetro con ejemplos
**Imagen base**: una soga atada a una pared que sacudís con la mano. En un cable pasa lo mismo, solo que lo que sube y baja es el voltaje.
- **Amplitud = qué tan fuerte**: qué tan alto subís la mano. En sonido es el **volumen**. Una ola de 30 cm y una de 3 m pueden llegar al mismo ritmo y ser muy distintas. *Para acordarte: **A**mplitud = **A**ltura.*
- **Frecuencia = qué tan rápido**: cuántas sacudidas por segundo. El corazón a 60 latidos/min va a **1 Hz**. En sonido es **grave o agudo** (bombo vs silbato). **FM 100.3** = la onda oscila 100,3 millones de veces por segundo; el Wi-Fi de 2.4 GHz, 2400 millones.
- **Período = cada cuánto**: la frecuencia dada vuelta. Con 4 sacudidas por segundo, cada una dura ¼ s. La corriente de casa en Argentina es de 50 Hz, así que cada ciclo dura **20 ms**. *Frecuencia = "¿cuántas veces?"; período = "¿cada cuánto?".*
- **Fase = en qué momento del ciclo está**: **dos hamacas** al mismo ritmo y a la misma altura, pero cuando una está adelante la otra está atrás. Son iguales salvo en *cuándo* están en cada punto. Se mide en grados: 360° = un ciclo; **180° = opuestas** (una sube cuando la otra baja). Otra imagen: aplaudir en el tiempo o en el contratiempo. *La fase no es cuánto ni qué tan rápido, es **cuándo**.*
- **Longitud de onda = cuánto espacio ocupa un ciclo**: el período es **tiempo** y la longitud de onda es **distancia**. En el mar: si **cronometrás una boya** que sube y baja, medís el período; si **sacás una foto con drone** y medís entre crestas, medís la longitud de onda. **Más frecuencia implica ondas más cortas**, como con los pasos: a velocidad fija, si das más pasos por segundo, cada paso es más corto.
  - AM (~1 MHz) ≈ **300 m**; FM (~100 MHz) ≈ **3 m**; Wi-Fi (2.4 GHz) ≈ **12 cm**.
  - **Las antenas tienen un tamaño parecido a la longitud de onda**: por eso las torres de AM son gigantes y la antena del celular va escondida adentro.
- **Velocidad de propagación = qué tan rápido viaja la ola**: en fibra o cobre, ~200.000 km/s.
  - **Buenos Aires–Madrid** (~10.000 km) tarda ~**50 ms** solo de ida.
  - Un **satélite geoestacionario** (36.000 km de altura, subir + bajar) tarda ~**¼ s** de ida: es el delay del móvil de TV en vivo, donde el periodista tarda en contestar.
  - **Ojo**: propagación ≠ Mbps del plan. Pensalo como una **autopista**: los Mbps son **cuántos carriles** (cuántos autos entran por segundo); la propagación es **a qué velocidad va cada auto**. Agregar carriles no hace que cada auto llegue antes a Madrid, y por eso 1 Gbps no te baja el ping a Europa.

**Modular = las tres perillas, como si mandaras bits silbando**:

| Perilla | Silbando | Nombre |
|---|---|---|
| Amplitud | Fuerte = 1, suave = 0 | ASK |
| Frecuencia | Agudo = 1, grave = 0 | FSK |
| Fase | Mismo silbido, pero en el tiempo = 0, en el contratiempo = 1 | PSK |

- **AM y FM** son literalmente **Amplitud Modulada** y **Frecuencia Modulada**. En una tormenta, la **AM se llena de chasquidos** y la FM se escucha limpia, porque el ruido (un rayo) le **suma altura** a la onda, o sea que altera justo la amplitud. Por eso **ASK es la modulación más sensible al ruido**.

**Atenuación ≠ ruido**:
- **Atenuación = tu señal se achica**: los círculos de una piedra en el agua, el grito que llega bajito a la otra punta de la cancha, el Wi-Fi débil en la otra punta de la casa. **Las frecuencias altas se atenúan más**: de la música del vecino atraviesan la pared los **graves**, no los agudos, y el **Wi-Fi de 5 GHz llega menos lejos que el de 2.4 GHz**.
- **Ruido = se te suma algo que no es tu señal**: hablar en un boliche, la estática de la radio.
- **Importa la relación entre las dos (SNR)**: un **susurro en una biblioteca** se entiende, y un **grito en un recital** puede no entenderse.

| Concepto | Pregunta que responde | Imagen |
|---|---|---|
| Amplitud | ¿Qué tan **fuerte**? | Volumen; altura de la ola |
| Frecuencia | ¿Qué tan **rápido** se repite? | Grave/agudo; FM 100.3 |
| Período | ¿**Cada cuánto**? | Corazón: un latido por segundo |
| Fase | ¿**En qué momento** del ciclo? | Dos hamacas opuestas |
| Longitud de onda | ¿Cuánto **espacio** ocupa un ciclo? | Foto del mar con drone; antenas AM gigantes |
| Velocidad de propagación | ¿Qué tan rápido **viaja**? | Delay satelital; autos en la autopista |
| Atenuación | ¿Por qué **se achica**? | Círculos en el agua; graves del vecino |
| Ruido | ¿Qué **se le suma**? | Hablar en un boliche |

### Fourier: por qué no existen las ondas cuadradas "de verdad"
- **Serie de Fourier**: cualquier señal periódica de frecuencia fundamental $f_0$ se puede escribir como una **suma de senoides** en $f_0, 2f_0, 3f_0, \dots$ (los **armónicos**), cada una con su amplitud y su fase.
- **Onda cuadrada** de amplitud $A$: tiene solo **armónicos impares**, y su amplitud decae como $1/k$:
$$s(t) = \frac{4A}{\pi}\left[\sin(2\pi f_0 t) + \tfrac{1}{3}\sin(2\pi\, 3f_0\, t) + \tfrac{1}{5}\sin(2\pi\, 5f_0\, t) + \dots\right]$$
- Una cuadrada perfecta (con bordes verticales) necesita **infinitos armónicos**, o sea **ancho de banda infinito**. Ningún medio real lo tiene.
- El medio funciona como un **filtro** (deja pasar algunas frecuencias y otras no): corta los armónicos altos y la cuadrada **llega "redondeada"**. Con pocos armónicos se parece a una senoide; con más armónicos se acerca a la cuadrada.
- **¿Entonces cómo funciona?** El receptor no necesita una cuadrada perfecta. Solo tiene que decidir, en el instante en que muestrea, si el nivel está **por encima o por debajo de un umbral** (1 o 0). Alcanza con que pasen los armónicos suficientes para que esa decisión no se equivoque.
- **Respuesta a "¿qué ondas se pueden pasar por un canal?"**: en la práctica, por el canal solo pasan **senoides dentro de su ancho de banda**. Cualquier otra forma de onda llega como la suma de los armónicos que sobrevivieron al filtrado.

### Ancho de banda
- **Del canal**: rango de frecuencias $[f_{min}, f_{max}]$ que el medio deja pasar **sin atenuar demasiado**. $B = f_{max} - f_{min}$, en Hz.
- Los bordes se definen con la **frecuencia de corte de −3 dB**, que es donde la potencia cae a la mitad ($10\log_{10}(0.5) \approx -3$ dB).
- **De la señal**: rango de frecuencias que la componen (su espectro). Para que una señal pase bien, su espectro "importante" tiene que entrar en el ancho de banda del canal.
- **Ojo con el doble uso de la palabra**: en la jerga de redes se dice "ancho de banda" para hablar de **bps** ("un enlace de 100 Mbps de ancho de banda"). En esta unidad es **Hz** (rango de frecuencias). Están relacionados (más Hz permite más bps), pero no son lo mismo.

**Relación entre información y ancho de banda** (ejemplo clásico de Tanenbaum):
- Si mando $b$ bps y repito un patrón de 8 bits, la señal se repite cada $8/b$ segundos, así que la **fundamental** es $f_0 = b/8$ Hz.
- Una línea telefónica corta en unos 3000 Hz, así que el armónico más alto que pasa es $\approx 3000 / (b/8) = 24000/b$.

| bps | $f_0$ (Hz) | armónicos que pasan |
|---|---|---|
| 300 | 37.5 | 80 → la señal llega casi perfecta |
| 2400 | 300 | 10 |
| 9600 | 1200 | 2 → muy deformada |
| 19200 | 2400 | 1 → casi una senoide |
| 38400 | 4800 | 0 → no pasa nada |

- **Conclusión**: **mandar más bits por segundo implica transiciones más rápidas, que implican armónicos más altos, que necesitan más ancho de banda**. Con un ancho de banda fijo, mandar señales binarias más rápido termina destruyendo la señal. La salida es mandar **más bits por cada cambio de señal** (modulación multinivel), y ahí el límite pasa a ser el ruido (Shannon).

**Ejemplo (pregunta de final)**: una onda cuadrada de 10 kHz entra a un canal con ancho de banda de 15 kHz (pasabajos, 0–15 kHz). ¿Qué llega?
- Los armónicos de la cuadrada están en 10, 30, 50, … kHz (solo impares).
- Solo pasa la **fundamental de 10 kHz**. Al receptor llega una **senoide pura de 10 kHz** (de amplitud $4A/\pi$): se pierde la forma cuadrada.
- Si el receptor muestrea en el medio de cada semiperíodo y compara con un umbral, **igual puede recuperar la secuencia 1010…**. Para que llegue algo más parecido a una cuadrada habría que dejar pasar al menos 30 kHz (fundamental + tercer armónico).
- *(La respuesta del PDF de preguntas habla de "modularla con un MODEM". No es lo que se pregunta: la idea es razonar con Fourier qué armónicos sobreviven).*

### Capacidad del canal: Nyquist (sin ruido) y Shannon (con ruido)
- **Baudio** (velocidad de modulación) = **cambios de señal (símbolos) por segundo**.
- **bps** (velocidad de transmisión) = baudios × bits por símbolo:
$$R_{bps} = R_{baud} \cdot \log_2 M \qquad (M = \text{cantidad de símbolos/niveles distintos})$$
  - Ejemplo: 2400 baudios con 16 símbolos distintos (QAM-16, 4 bits/símbolo) → 9600 bps.
  - **Ojo**: baudios = bps **solo** si cada símbolo lleva 1 bit ($M=2$).
- **Nyquist (1924), canal SIN ruido** con ancho de banda $B$: como mucho se pueden distinguir **$2B$ símbolos por segundo**. Más rápido que eso, los símbolos se "pisan" (interferencia entre símbolos). Entonces:
$$C_{Nyquist} = 2B \log_2 M \quad \text{bps}$$
  - Ejemplo: $B = 3000$ Hz con señal binaria → 6000 bps. Con $M=4$ → 12000 bps.
- **¿Por qué no subir $M$ al infinito?** Por el **ruido**. Con más niveles, los niveles quedan más pegados entre sí y el ruido hace que el receptor los confunda. Esto lo acota **Shannon** (cap. 2): $C = B\log_2(1+SNR)$.
- **Cómo se combinan los dos**: Nyquist dice cuántos símbolos por segundo entran en $B$; Shannon dice cuántos bits como mucho puede llevar cada símbolo con ese ruido.
  - Ejemplo: línea telefónica con $B=3000$ Hz y $SNR = 30$ dB da $C_{Shannon} \approx 30$ kbps. Con Nyquist: $2\cdot3000\cdot\log_2 M = 30000 \Rightarrow M \approx 32$ niveles. Usar más de ~32 niveles no suma nada: el ruido no deja distinguirlos.
- **Ojo con el nombre**: "Teorema de Nyquist" se usa para dos resultados que comparten el "$2B$":
  1. **Capacidad sin ruido**: $2B$ símbolos/seg.
  2. **Teorema de muestreo**: $f_s > 2f_{max}$ (ver más abajo).
  
  En el final, "enunciar el Teorema de Nyquist" en general apunta al de **muestreo**.

### Medios de transmisión
**Guiados** (cableados; la onda va confinada en el cable):

| Medio | Cómo es | Características | Uso típico |
|---|---|---|---|
| **Par trenzado** (UTP/STP) | Dos cables de cobre trenzados | El trenzado cancela interferencias y diafonía. Barato. Atenúa rápido (~100 m en Ethernet). | Local loop telefónico, Ethernet (Cat5e, Cat6) |
| **Coaxial** | Conductor central + malla metálica | Mejor blindaje y más ancho de banda que el par trenzado | TV por cable, Internet por cable (HFC) |
| **Fibra óptica** | Pulsos de luz, reflexión total interna | Ancho de banda enorme, muy poca atenuación, **inmune a interferencia EM**. Hay que convertir eléctrico↔óptico. **Multimodo** (núcleo grueso, varios rayos, distancias cortas) vs **monomodo** (núcleo fino, láser, decenas o cientos de km). | Troncales, backbones, FTTH |
| **Red eléctrica** (PLC) | Usa el cableado de 220V | Ruidosa | Redes hogareñas |

**No guiados** (inalámbricos): radio, microondas (necesitan línea de vista), infrarrojo, láser, satélite, Wi-Fi, **Li-Fi** (información codificada con pulsos de luz LED).

**Atenuación: amplificador vs repetidor**. La señal pierde potencia con la distancia, así que cada tanto hay que reforzarla:
- **Amplificador** (analógico): amplifica **todo**, señal y ruido. El ruido se va acumulando tramo a tramo.
- **Repetidor regenerativo** (digital): decide si llegó un 0 o un 1 y **vuelve a generar una señal limpia**. El ruido acumulado se descarta, siempre que no haya sido tan grande como para invertir un bit.
- Esta es una de las grandes **ventajas de la transmisión digital**.

### La red telefónica
Es una red de medios guiados que moldeó gran parte de las redes actuales.
- **Objetivo original**: transmitir **voz humana de forma reconocible**, no datos.
- **Estructura**: jerarquía multinivel **con redundancia** (más de un camino entre nodos):
  - **Local loop** ("la última milla"): par trenzado de cobre desde la casa a la central, con **señal analógica**.
  - **Troncales**: fibra o microondas entre centrales, con **señal digital**.
  - **Oficinas de conmutación** (end office, toll office, …).
- En el local loop, la voz se filtra a unos **300–3400 Hz** (canal de ~**4 kHz** contando bandas de guarda). Ese número explica dos cosas: los **8000 muestras/seg** de la digitalización y el techo de los módems analógicos.
- **ADSL**: el cobre real deja pasar ~1 MHz. ADSL saca el filtro de voz y usa el mismo par con **FDM**: la voz en 0–4 kHz y el upstream y downstream en bandas más altas.

### Conversión analógico → digital (muestreo, cuantización, PCM)
**Teorema de muestreo (Nyquist)**: para poder **reconstruir** una señal cuya componente de mayor frecuencia es $f_{max}$, hay que muestrearla a
$$f_s > 2 f_{max}$$
- **Intuición**: muestrear es "sacarle fotos" a la onda. La componente más rápida es la que más cambia entre foto y foto, así que es la que manda. Con menos de 2 fotos por ciclo no se puede saber cómo oscilaba.
- Si se muestrea por debajo de eso hay **aliasing**: las frecuencias altas "se disfrazan" de frecuencias bajas que no existían (como las ruedas de un auto que en video parecen girar al revés). Por eso **antes de muestrear se pasa la señal por un filtro pasabajos** (antialiasing), que asegura que no haya componentes por encima de $f_s/2$.

**Pasos de la conversión** (los hace un **CODEC**):
1. **Muestreo** a $f_s > 2f_{max}$. Da un tren de pulsos de amplitud variable (**PAM**). Todavía es analógico en amplitud.
2. **Cuantización**: cada muestra se redondea al nivel más cercano entre $2^n$ niveles ($n$ bits por muestra). Agrega **error (ruido) de cuantización**, que **no se puede deshacer**.
3. **Codificación**: cada nivel se escribe como un número de $n$ bits.

**PCM telefónico (canal DS0)**:
- Voz de ~4 kHz → $f_s = 8000$ muestras/seg (**una muestra cada 125 µs**).
- 8 bits por muestra → $8000 \times 8 = $ **64 kbps** por llamada.
- Usa cuantización **no uniforme** (ley μ en EEUU, ley A en Europa y Argentina): más niveles para amplitudes bajas, que es donde está la mayor parte de la voz. Con 8 bits rinde casi como 12–13 bits uniformes.

**Modulación Delta (DM)**: en lugar de mandar el valor de cada muestra, manda **1 bit**: "subió" o "bajó" respecto de la anterior. Más barata, pero si la señal cambia muy rápido no la puede seguir (**sobrecarga de pendiente**), y cuando la señal está quieta oscila alrededor del valor (**ruido granular**).

**Pregunta de final: ¿por qué la voz telefónica usa 8 bits y el CD 16?**
- Los **bits por muestra** fijan los **niveles de cuantización**: $2^8 = 256$ contra $2^{16} = 65536$. Cada bit extra suma ~**6 dB** de relación señal/ruido de cuantización ($SQNR \approx 6.02n + 1.76$ dB): ~50 dB con 8 bits contra ~98 dB con 16 bits.
- La telefonía solo necesita que la voz sea **inteligible**. La música en alta fidelidad necesita mucho **rango dinámico** (sonidos muy suaves y muy fuertes sin ruido audible).
- **Aparte**, la **frecuencia de muestreo** también cambia, y eso sí sale de Nyquist: voz con ~4 kHz → 8 kHz; audio audible hasta ~20 kHz → CD a **44.1 kHz**. Total del CD: $44100 \times 16 \times 2$ canales ≈ 1.41 Mbps, contra 64 kbps del teléfono.
- *(La respuesta del PDF de preguntas lo atribuye todo a Nyquist. Ojo: Nyquist explica la **frecuencia de muestreo**; los **bits por muestra** dependen del ruido de cuantización tolerable).*

### MODEM vs CODEC
Hacen conversiones **inversas**:

| | **MODEM** (MOdulador-DEModulador) | **CODEC** (COdificador-DECodificador) |
|---|---|---|
| Entrada | **Datos digitales** (bits de una PC) | **Señal analógica "real"** (voz, micrófono) |
| Salida | **Señal analógica** | **Bits** |
| Para qué | Cruzar un **canal analógico** (ej: local loop) | Cruzar o almacenar en un **medio digital** (ej: troncales) |
| Técnica | ASK/FSK/PSK/QAM | Muestreo + cuantización (PCM, Delta) |

- **Ejemplo**: dos PCs por la red telefónica. PC → **módem** (digital→analógico) → local loop analógico → **codec** en la central (analógico→digital) → troncal digital → **codec** en la otra central (digital→analógico) → local loop → **módem** (analógico→digital) → PC.
- **Diferencia con un "conversor A/D"**: el demodulador del módem toma una señal **que ya fue modulada a propósito** para transportar bits, y recupera esos bits. El conversor A/D (codec) toma una señal analógica **natural** y la digitaliza (con error de cuantización).

### Modulación
- **Definición**: variar alguna característica (A, f o φ) de una señal sin mensaje, la **portadora**, según la señal mensaje, la **moduladora**.
- **¿Para qué modular?**
  1. Muchos canales solo dejan pasar una **banda alejada de 0 Hz** (la línea telefónica no pasa continua; la radio trabaja en MHz o GHz). Hay que "subir" la señal a esa banda.
  2. Para **compartir el medio con FDM**: a cada usuario se le da su propia portadora.
- **Banda base** = mandar la señal directo, sin portadora (ej: Ethernet con codificación de línea). **Banda pasante** = mandarla montada sobre una portadora (ej: radio, módem, Wi-Fi).

| Moduladora → / Portadora ↓ | **Analógica** | **Digital** |
|---|---|---|
| **Analógica** | **AM, FM** (radio) | **ASK, FSK, PSK, QAM** (módems, Wi-Fi) |
| **Digital** | **PCM, Delta** (codecs) | **NRZ, NRZI, Manchester, 4B/5B** (Ethernet) |

**1) Analógica sobre analógica**:
- **AM** (amplitud modulada): la amplitud de la portadora sigue a la moduladora.
- **FM** (frecuencia modulada): la frecuencia de la portadora sigue a la moduladora.

**2) Digital sobre portadora analógica** (datos por la red telefónica o por radio):
- **ASK** (Amplitude Shift Keying): 2 amplitudes distintas = 0 / 1. Es simple, pero la **más sensible al ruido**, porque el ruido justamente afecta la amplitud.
- **FSK** (Frequency Shift Keying): 2 frecuencias distintas. Más robusta, pero **gasta más ancho de banda**.
- **PSK** (Phase Shift Keying): 2 fases distintas (BPSK). **QPSK** usa 4 fases, o sea 2 bits por símbolo. Buena relación robustez/eficiencia.
- **Mixtas / multinivel, QAM** (Quadrature Amplitude Modulation): combina **amplitud y fase**. Cada punto del **diagrama de constelación** es un símbolo. QAM-16 = 16 puntos = 4 bits/símbolo; QAM-64 = 6 bits/símbolo.
  ```
        Q (fase)
    •   •  |  •   •
    •   •  |  •   •      QAM-16: 16 combinaciones de
   --------+--------- I  amplitud+fase → 4 bits por símbolo
    •   •  |  •   •
    •   •  |  •   •
  ```
  - Así se aprovecha mejor el ancho de banda: **más bits por baudio** (ver Nyquist).

**3) Analógica sobre portadora digital**: es la **digitalización** que hace el CODEC: **PCM** (manda el valor de cada muestra) y **Delta** (manda solo la diferencia). Ver la sección de conversión A/D.

**4) Digital sobre digital: codificación de línea**. Cada bit se traduce a niveles o transiciones de voltaje. Hay que resolver dos problemas que aparecen con **rachas largas de bits iguales**:
- **Baseline wander**: el receptor decide 0/1 comparando contra el **promedio** de la señal recibida. Con muchos 1 (o muchos 0) seguidos, ese promedio se corre y empieza a leer mal.
- **Recuperación del reloj**: el receptor saca su reloj de las **transiciones** de la señal. Sin transiciones, los relojes se desfasan y no sabe cuántos bits iguales pasaron (¿fueron 7 ceros u 8?).

| Código | Regla | Rachas de 1 | Rachas de 0 | Eficiencia |
|---|---|---|---|---|
| **NRZ** | Nivel alto = 1, nivel bajo = 0 | ❌ | ❌ | 100% (1 bit/baudio) |
| **NRZI** | **Transición = 1**, sin transición = 0 | ✅ | ❌ | 100% |
| **Manchester** | Siempre hay transición **a mitad del bit**: bajo→alto = 1, alto→bajo = 0 (convención de Ethernet 10 Mbps) | ✅ | ✅ | **50%** (2 baudios por bit) |
| **Manchester diferencial** | Siempre hay transición a mitad del bit. **0 = transición al inicio**, 1 = sin transición al inicio | ✅ | ✅ | 50% |
| **4B/5B** | Cada 4 bits se mapean a 5, elegidos para que nunca haya más de **3 ceros seguidos**. Después se manda con **NRZI** | ✅ | ✅ | **80%** |

Ejemplo con la secuencia `01001110`:
```
              0     1     0     0     1     1     1     0
NRZ               ┌─────┐           ┌─────────────────┐
            ──────┘     └───────────┘                 └─────

NRZI              ┌─────────────────┐     ┌─────┐
            ──────┘                 └─────┘     └───────────

Manchester  ┌──┐     ┌─────┐  ┌──┐     ┌──┐  ┌──┐  ┌─────┐
            ┘  └─────┘     └──┘  └─────┘  └──┘  └──┘     └──

Manch. dif. ┌──┐     ┌──┐  ┌──┐  ┌─────┐     ┌─────┐  ┌──┐
            ┘  └─────┘  └──┘  └──┘     └─────┘     └──┘  └──
```
- **Manchester** es básicamente **NRZ XOR reloj**: el reloj viaja metido en la señal, y por eso resuelve los dos problemas. El precio es que necesita el **doble de baudios** para la misma tasa de bits (consume el doble de ancho de banda).
- **4B/5B** es el término medio: solo 20% de overhead. Ejemplo: Fast Ethernet manda 100 Mbps de datos a 125 Mbaud.

**Modulación, capacidad y BER: el trade-off**
- **Ningún** esquema de modulación, por sofisticado que sea, supera el **límite de Shannon**.
- Más bits por símbolo (QAM-64, QAM-256…) da más velocidad, pero los puntos de la constelación quedan **más pegados**. Con el mismo SNR, el ruido los confunde más y **sube el BER**.
- La clave es el equilibrio entre velocidad y tasa de errores. Por eso Wi-Fi y 4G usan **modulación adaptativa**: con buena señal (cerca del AP) usan QAM-256; con mala señal bajan a QPSK o BPSK.

### Multiplexación
**Idea**: varias comunicaciones comparten **un mismo medio físico**, normalmente un troncal caro. La razón es económica.

- **FDM** (Frequency Division Multiplexing): el espectro se divide en **bandas de frecuencia fijas**, separadas por **bandas de guarda**. Cada usuario usa **su banda, todo el tiempo y en exclusiva**. Analogía: **avenida con varios carriles**. Requiere circuitería **analógica** no trivial. Ejemplos: radio AM/FM, TV, ADSL.
- **WDM** (Wavelength Division Multiplexing): es **FDM en fibra óptica**: cada canal es un **color** (longitud de onda) distinto. Se sigue usando muchísimo en backbones.
- **TDM** (Time Division Multiplexing): los usuarios se **turnan** y cada uno usa **todo el ancho de banda durante su slot** de tiempo, en ronda (round-robin). Analogía: **fila de un peaje**. Se hace con electrónica **digital**, por eso desplazó a FDM.
  - **Ejemplo concreto**: como cada canal de voz manda una muestra cada **125 µs**, un frame TDM dura 125 µs y lleva una muestra (8 bits) de cada canal.
  - **T1** (EEUU): 24 canales × 8 bits + 1 bit de framing = 193 bits cada 125 µs → **1.544 Mbps**.
  - **E1** (Europa, Argentina): 32 slots × 64 kbps → **2.048 Mbps** (30 de voz + 2 de control).
- FDM y TDM son **determinísticas** y **fuertemente administradas**: el recurso queda **reservado aunque no se use**. Funciona bien para voz (flujo constante) y mal para datos, que vienen en **ráfagas** (se desperdician los slots vacíos). FDM y TDM pertenecen al mundo de la **conmutación de circuitos**.

**Multiplexación estadística** (la de la **conmutación de paquetes**, o sea Internet):
- **División del tiempo bajo demanda**: el canal está abierto para todos y lo usa el que llega primero. No hay slots fijos.
- Lo "estadístico" (no determinístico) es **cuándo** llega un paquete, **cuánto mide** y **de quién viene**.
- Los paquetes se **encolan** y compiten por el enlace. Si llegan más de los que se pueden despachar, los buffers se llenan: hay **congestión** y se pierden paquetes (overflow).
- **Ventaja**: aprovecha mucho mejor el enlace con tráfico en ráfagas. **Desventaja**: no da garantías (de delay ni de ancho de banda), porque las reglas de juego son muy laxas.

| | FDM | TDM | Estadística |
|---|---|---|---|
| Se reparte | Frecuencia | Tiempo (slots fijos) | Tiempo (bajo demanda) |
| Asignación | Fija | Fija | Dinámica |
| Recurso ocioso | Se desperdicia | Se desperdicia | Lo usa otro |
| Garantías | Sí | Sí | No (colas, congestión) |
| Mundo | Circuitos (analógico) | Circuitos (digital) | Paquetes |

**Taxonomía de redes**:
```
Redes de telecomunicaciones
├── Conmutación de circuitos ── FDM, TDM (telefonía clásica)
└── Conmutación de paquetes (multiplexación estadística)
    ├── Circuitos virtuales (orientadas a conexión): X.25, ATM, Frame Relay
    └── Datagramas (sin conexión): Internet / IP
         └── arriba, en transporte, puede haber conexión (TCP) o no (UDP)
```

### Throughput
- Tiene dos lecturas:
  1. Lo que **el canal permite** mandar por unidad de tiempo (capacidad, en bps).
  2. Lo que **efectivamente llega** al receptor por unidad de tiempo (end-to-end, datos útiles).
- **Siempre**: throughput ≤ capacidad. El techo lo pone, en última instancia, el **ancho de banda** del canal (y el SNR, vía Shannon). Encima se restan los overheads: la codificación de línea (Manchester pierde 50%, 4B/5B pierde 20%), los headers de cada capa, las retransmisiones, el tiempo esperando ACKs (ver delay y capacidad de volumen en el cap. 4) y la congestión.
- Y si el camino tiene varios enlaces, el end-to-end lo limita **el enlace más lento** (cuello de botella).

### Control de errores en capa 1
La capa física **no detecta ni retransmite**: eso es de capa 2 (CRC) para arriba. Lo que hace es **evitar o mitigar** que los bits se corrompan:
- **Diseño del medio**: trenzado, blindaje, fibra (inmune a interferencia EM).
- **Repetidores regenerativos** en lugar de amplificadores: limpian el ruido acumulado.
- **Ecualizadores**: compensan que el medio atenúe y retarde distinto a cada frecuencia (contra la distorsión de retardo).
- **Codificación de línea** (Manchester, 4B/5B): mantiene el **sincronismo** del reloj y evita el baseline wander, que son causas de bits mal leídos.
- **Elegir la modulación según el SNR**: menos bits por símbolo cuando hay mucho ruido (modulación adaptativa).
- **Spread spectrum**: resiste interferencia de banda angosta.
- Algunas capas físicas modernas (Wi-Fi, 4G/5G, fibra de larga distancia) además agregan **FEC** (códigos correctores de errores) dentro de la propia capa física.

### Redes inalámbricas
- La señal se atenúa con la distancia en cualquier medio, pero **mucho más en el aire** (en espacio libre, la potencia cae ∝ $1/d^2$, y con obstáculos peor todavía). También hay **multipath**: la misma señal llega por varios caminos (rebotes) desfasada y se interfiere consigo misma.
- El ruido y la interferencia son **más impredecibles** que en medios guiados, así que hay **más errores**.
- El medio es **compartido** (multiacceso): todos transmiten en el mismo espectro, por el aire. Esto se ve en detalle en el cap. 5.
- En dispositivos móviles el **consumo de energía** es un desafío nuevo.
- **Regulación**: la potencia y el uso del espectro los regula un organismo de cada país (en Argentina, **ENACOM**).
  - **Bandas licenciadas** (AM, FM, TV, telefonía celular): hay que pagar licencia, pero son exclusivas.
  - **Bandas no licenciadas** (ISM: 2.4 GHz y 5 GHz, las de Wi-Fi, Bluetooth y el microondas): libres, pero con **potencia limitada**, así que **menos alcance y más interferencia** entre dispositivos.

### Spread Spectrum (espectro expandido)
- **Idea**: en lugar de concentrar la señal en una banda angosta, **desparramarla en una banda mucho más ancha** que la necesaria.
- **¿Para qué?** Al tener poca potencia en cada frecuencia, **una interferencia de banda angosta arruina solo una parte**, se puede **convivir con otros** en bandas compartidas (no licenciadas), y la señal es **difícil de interceptar o interferir** a propósito (el origen es militar: patente de Hedy Lamarr y George Antheil, 1942).
- **FHSS** (Frequency Hopping): emisor y receptor **saltan de frecuencia en frecuencia** siguiendo una secuencia **pseudoaleatoria** que los dos conocen (comparten la semilla). Para un receptor que no conoce la secuencia, la señal parece ruido. Si una frecuencia tiene interferencia, solo se pierde ese pedacito. Ejemplo: **Bluetooth** (79 canales, 1600 saltos/seg).
- **DSSS** (Direct Sequence): cada bit de datos se manda como **$n$ "chips"**: el bit XOR un **código de chipping** pseudoaleatorio de $n$ bits que conocen los dos extremos. La señal ocupa una banda **$n$ veces más ancha**. El receptor hace XOR con el mismo código. Si algunos chips llegan dañados, la **redundancia** permite recuperar el bit (por mayoría o correlación). Ejemplo: **802.11b** usaba un código de 11 chips (Barker).
- **Pensalo así**: FHSS esquiva la interferencia **moviéndose**; DSSS la **diluye** con redundancia.

### Ideas clave para el final
- Todo el capítulo gira alrededor de **un límite**: el canal tiene un **ancho de banda finito** (Fourier: no pasan todos los armónicos) y **ruido** (Shannon: no se pueden distinguir infinitos niveles). Nyquist dice **cuántos símbolos/seg** entran en $B$; Shannon dice **cuántos bits/seg** se pueden mandar como máximo con ese ruido.
- **Baudio ≠ bps**. Para ir más rápido con el mismo $B$ hay que meter **más bits por símbolo** (multinivel, QAM), y eso **sube el BER**.
- **MODEM** (digital → analógico, para cruzar un canal analógico) vs **CODEC** (analógico → digital, para cruzar un canal digital).
- **Muestreo**: $f_s > 2f_{max}$ (8000 muestras/s para voz de 4 kHz). **Bits por muestra**: definen el ruido de cuantización (8 bits de teléfono vs 16 del CD).
- **Multiplexación**: FDM/WDM y TDM (circuitos, determinísticas, con garantías, desperdician) vs **estadística** (paquetes, eficiente, sin garantías, colas y congestión).

**Guía rápida de las preguntas de práctica de Capa 1** (`Preguntas_de_Final_de_Redes.pdf`, preguntas 10–23):

| # | Pregunta | Dónde está |
|---|---|---|
| 10 | Ancho de banda y capacidad | Ancho de banda + Shannon/Nyquist |
| 11 | Teorema de Shannon | Cap. 2 + Capacidad del canal |
| 12 | Teorema de Nyquist | Conversión A/D (muestreo) + mencionar la versión sin ruido |
| 13 | 8 bits vs 16 bits | Conversión A/D (cuantización, **no** Nyquist) |
| 14 | Control de errores en capa 1 | Control de errores en capa 1 |
| 15 | Conversión A/D | Muestreo → cuantización → codificación (PCM) |
| 16 | MODEM vs conversor A/D | MODEM vs CODEC |
| 17 | Multiplexación en troncales | FDM / TDM (T1/E1) / WDM |
| 18 | Throughput | Throughput |
| 19–20 | Ondas cuadradas, 3000 Hz | Fourier + tabla de armónicos |
| 21 | Información vs ancho de banda | Tabla de armónicos + Nyquist/Shannon (depende de **B y SNR**; la latencia no tiene nada que ver, aunque lo diga el PDF) |
| 22 | Cuadrada de 10 kHz en canal de 15 kHz | Ejemplo resuelto en Ancho de banda (llega una senoide de 10 kHz) |
| 23 | Spread spectrum (DSSS/FHSS) | Spread Spectrum |

## 4. Nivel de Enlace: Protocolos Punto a Punto

### Qué hace esta capa (y qué suponemos)
- Ahora damos por **resuelto** todo lo de la capa física. Lo que tenemos es un **"caño serial" de bits** entre dos nodos vecinos:
  - Los bits llegan **en orden** (es un cable: no se desordenan).
  - El caño tiene **ruido y fallas**: puede cambiar bits, o perder frames enteros.
- La capa de enlace convierte ese caño "sucio" en algo útil para la capa de red. Sus tareas:
  1. **Framing**: cortar el chorro de bits en unidades llamadas **frames**. Hay que poder saber dónde empieza y dónde termina cada uno.
  2. **Detección (y a veces corrección) de errores**: darse cuenta de que un frame llegó con bits cambiados.
  3. **Transmisión confiable** (opcional): que cada frame llegue una sola vez y en orden, usando ACKs y retransmisiones.
  4. **Control de flujo**: que un emisor rápido no ahogue a un receptor lento.
  5. En medios compartidos, además, **acceso al medio** y **direcciones MAC** (cap. 5).
- Sigue siendo comunicación **node-to-node**: el enlace une dos vecinos (tu PC y el router, un router y otro), no los dos extremos de la comunicación.
- **"Punto a punto"** quiere decir que el enlace tiene **exactamente dos** extremos (un cable entre dos equipos, un enlace serial o satelital). No hay que pelear el medio con nadie. Protocolos de ejemplo: **HDLC** y **PPP**.

### Framing (encapsulamiento): dónde empieza y dónde termina cada frame
El receptor ve una tira interminable de bits, `0110100101111...`. El problema es saber dónde arranca cada frame.

| Método | Cómo funciona | Problema / comentario |
|---|---|---|
| **Largo fijo** | Todos los frames miden lo mismo, así que alcanza con contar | Simple, pero desperdicia espacio cuando hay poco para mandar. Ejemplo: celdas ATM (53 bytes) |
| **Largo en el encabezado** (conteo) | Un campo del header dice "este frame mide N" | Si ese campo se corrompe, el receptor **se desincroniza**: ya no sabe dónde empieza el frame siguiente |
| **Delimitadores + byte stuffing** | Un byte especial (**flag**) marca el inicio y el fin. Si el flag aparece dentro de los datos, se le antepone un byte de **escape** (ESC) | Obliga a trabajar con bytes enteros. Ejemplo: **PPP** (flag `0x7E`, escape `0x7D`) |
| **Delimitadores + bit stuffing** | El flag es `01111110`. Cada vez que en los datos aparecen **cinco 1 seguidos, el emisor mete un 0**. El receptor, cuando ve cinco 1 seguidos de un 0, saca ese 0 | Funciona con cualquier cantidad de bits. Ejemplo: **HDLC** |

**Ejemplo de bit stuffing**:
```
Datos:          0 1 1 1 1 1 1 1 1 1 1 0 0
Se transmite:   0 1 1 1 1 1 0 1 1 1 1 1 0 0 0
                            ↑           ↑
                     0 de relleno   0 de relleno
```
- **Por qué funciona**: después del relleno, en los datos **nunca aparecen seis 1 seguidos**. Entonces el flag `01111110` (seis 1 seguidos) **solo puede ser un delimitador**. Si los datos traen justo la secuencia `01111110`, se mandan como `011111010`.
- *(El PDF de preguntas, en la pregunta 28, dice que el flag es `0111110` y que el 0 se inserta "antes del último 1". Está mal: el flag es `01111110`, con seis 1, y el 0 va **después** de cinco 1 seguidos).*

**Cómo es un frame típico** (HDLC; PPP es casi igual): `Flag | Dirección | Control | Datos | CRC | Flag`
- **Flag**: el delimitador `01111110`, al principio y al final.
- **Control**: números de secuencia, ACKs y el tipo de frame (lo usa la transmisión confiable).
- **CRC**: los bits de redundancia para detectar errores (ver más abajo).

**Eficiencia de un frame**: qué fracción del frame son datos útiles; el resto es información de control.
$$\eta_{frame} = \frac{|datos|}{|frame|}$$
- **Ejemplo con Ethernet**: 1500 bytes de datos + 18 de header y CRC → $1500/1518 \approx 98.8\%$. Con el frame mínimo (46 bytes de datos en un frame de 64) → $\approx 72\%$.
- **Trade-off**: los frames grandes son más eficientes, pero ocupan el canal más tiempo, y si llegan con error hay que retransmitir más.

### Tipos de servicio
| Servicio | Qué garantiza | Cuándo conviene | Ejemplo |
|---|---|---|---|
| Sin conexión, **sin** reconocimiento | Nada: manda y se olvida. Si un frame llega con error se descarta, y lo arreglan las capas de arriba | Medios **muy confiables**, donde los errores son rarísimos, o tráfico en tiempo real, donde un reenvío tardío no sirve | **Ethernet** |
| Sin conexión, **con** reconocimiento (ACK) | Cada frame se confirma; si no llega el ACK, se reenvía | Medios **poco confiables**, donde conviene arreglar el error en ese salto y no de punta a punta | **Wi-Fi (802.11)** |
| **Orientado a conexión** | Además de lo anterior, se establece una conexión (con estado), los frames se numeran y llegan una sola vez y en orden | Cuando se necesita un enlace confiable completo | **HDLC** en modo confiable |

### Detección y corrección de errores
**Idea base: redundancia.** A los $m$ bits de datos se les agregan $r$ bits calculados a partir de ellos, y queda una **codeword** de $n = m + r$ bits. El receptor recalcula esos bits: si no coinciden, hubo un error.
- No todas las combinaciones de $n$ bits son válidas: de las $2^n$ posibles, solo $2^m$ son codewords "legales". Si llega una que no es legal, hubo un error.

**Distancia de Hamming**
- **Entre dos palabras**: es la **cantidad de bits en que difieren**. Ejemplo: `10110` vs `10011` difieren en 2 posiciones, así que su distancia es 2. (Es la cantidad de 1 que da el XOR entre las dos).
- **De un código** ($d$): es la distancia **mínima** entre dos codewords válidas cualesquiera. Dice cuántos bits hay que dar vuelta, como mínimo, para convertir una codeword válida en otra válida.

Con $e$ = cantidad de bits que llegaron mal:
- Para **detectar** $e$ errores hace falta $d \geq e + 1$.
- Para **corregir** $e$ errores hace falta $d \geq 2e + 1$.

**Intuición**: imaginá las codewords como **ciudades** en un mapa, y cada bit errado como **un paso** que te aleja de tu ciudad.
- **Detectar**: si con $e$ pasos nunca llegás a otra ciudad ($d > e$), cualquier error te deja "en el medio del campo". El receptor ve una palabra inválida y sabe que algo pasó.
- **Corregir**: además hay que poder decir **de qué ciudad saliste**, eligiendo la más cercana. Eso funciona solo si, después de $e$ pasos, tu ciudad sigue siendo la más cercana de todas, y para eso hace falta $d \geq 2e+1$.

**Ejemplo**: el código de repetición {`000`, `111`} tiene $d = 3$.
- **Detecta hasta 2 errores**: si `000` llega como `011`, no es una codeword válida, así que se detecta.
- **Corrige 1 error**: si llega `010`, la codeword más cercana es `000` (a distancia 1, contra 2 de `111`), así que se corrige a `000`.
- Pero si hubo 2 errores (`000` → `011`), la más cercana es `111` y se "corrige" mal. Por eso con $d=3$ se corrige 1 error, no 2.

**Técnicas de detección**
- **Bit de paridad**: se agrega 1 bit para que la cantidad total de 1 sea par (o impar). Ejemplo con paridad par: `1011001` tiene cuatro 1, así que se agrega un `0`.
  - Tiene $d = 2$: detecta **cualquier cantidad impar** de errores, pero 2 errores pasan desapercibidos. No corrige.
- **Paridad bidimensional**: los datos se ordenan en una matriz y se calcula la paridad de cada fila y de cada columna. Un bit errado rompe una fila y una columna, así que se ubica en el cruce: **corrige 1 error** y detecta varios.
- **Checksum de Internet**: se suman los datos en palabras de 16 bits (en complemento a 1) y se manda el resultado. Es **barato de calcular en software**, pero débil. Lo usan IP, TCP y UDP (caps. 7 y 8).
- **CRC (Cyclic Redundancy Check)**: es el más usado en capa 2; Ethernet usa CRC-32.
  - Trata los bits como un **polinomio** y hace una **división módulo 2** (restar es hacer XOR, sin acarreos) por un **polinomio generador** $G$ que los dos extremos acordaron.
  - Se implementa con hardware simple (registros de desplazamiento y compuertas XOR), así que es muy rápido.

**CRC paso a paso**: datos $M$ = `110101`, generador $G$ = `1011` (es $x^3 + x + 1$, de grado $r = 3$).
1. Agregar $r = 3$ ceros al final de $M$: `110101000`.
2. Dividir por $G$ usando XOR: cada vez que el primer bit que queda es un 1, se hace XOR con $G$ alineado en esa posición.
```
1 1 0 1 0 1 0 0 0   ← M + 3 ceros
1 0 1 1   ← XOR con G
-----------------
0 1 1 0 0 1 0 0 0
  1 0 1 1   ← XOR con G
-----------------
0 0 1 1 1 1 0 0 0
    1 0 1 1   ← XOR con G
-----------------
0 0 0 1 0 0 0 0 0
      1 0 1 1   ← XOR con G
-----------------
0 0 0 0 0 1 1 0 0
          1 0 1 1   ← XOR con G
-----------------
0 0 0 0 0 0 1 1 1   → resto R = 111
```
3. Se transmite $M$ seguido del resto: `110101` `111`.
4. El receptor divide **todo lo que recibió** por $G$. Si el resto da `000`, acepta el frame. Si el tercer bit se dio vuelta en el camino (llega `111101111`), el resto da `101`, que no es cero: **error detectado**.

- **Qué detecta un buen CRC** de grado $r$:
  - todos los errores de 1 bit;
  - todos los de 2 bits, si $G$ está bien elegido;
  - cualquier cantidad impar de errores, si $G$ tiene el factor $(x+1)$;
  - **todas las ráfagas de hasta $r$ bits** (errores consecutivos, que son los típicos del ruido impulsivo).
- **Solo detecta, no corrige.**

**Corregir es caro**
- Para poder corregir 1 error en $m$ bits de datos hacen falta $r$ bits de redundancia tales que $m + r + 1 \leq 2^r$ (cota de Hamming).
  - Con 4 bits de datos hacen falta 3 de redundancia (código Hamming(7,4)): un 75% extra.
  - Con 1000 bits de datos hacen falta 10.
  - Para solo **detectar** 1 error alcanza con 1 bit de paridad.
- Frente a los errores hay dos estrategias:
  - **FEC** (Forward Error Correction): mandar redundancia suficiente para **corregir en el destino**, sin pedir nada al emisor. Conviene cuando **retransmitir es caro o imposible**: canales muy ruidosos, delays enormes (satélites, sondas espaciales), broadcast (la TV no tiene canal de vuelta) o tiempo real.
  - **ARQ** (Automatic Repeat reQuest): solo **detectar** (con CRC, que es barato) y **retransmitir** lo que llegó mal. Conviene cuando los errores son **raros** (fibra, cable).
  - En la práctica se combinan. Wi-Fi, por ejemplo, tiene FEC en la capa física y ACKs con retransmisión en la de enlace.

**Retransmisiones** (lo que necesita ARQ para ser confiable):
- **Implícitas**: el emisor tiene un **timer**. Si vence (time-out) sin que llegue el ACK, asume que el frame se perdió y lo reenvía.
- **Explícitas**: el receptor avisa con un mensaje de control específico: "este llegó mal, mandámelo de nuevo" (**NACK**).

### Delay, RTT y capacidad de volumen
Estos conceptos hacen falta para calcular la eficiencia de los protocolos.
$$Delay = T_{tx} + T_{prop} + T_{queue} + T_{proc}$$

| Componente | Qué es | Depende de | Pesa cuando… |
|---|---|---|---|
| **Transmisión** $T_{tx} = L / V_{tx}$ ($L$ = bits del frame) | Tiempo de **"empujar" todos los bits** del frame al cable | Tamaño del frame y velocidad del enlace (bps) | El enlace es lento o los frames son grandes |
| **Propagación** $T_{prop} = dist / V_{prop}$ | Tiempo que tarda **un bit** en viajar de punta a punta | Distancia y medio (~200.000 km/s) | El enlace es largo (satélite, intercontinental) |
| **Encolamiento** $T_{queue}$ | Tiempo esperando en un buffer hasta que se libere el enlace | Congestión | La red está cargada: puede ir de 0 a enorme |
| **Procesamiento** $T_{proc}$ | Tiempo para leer el header, chequear errores y decidir a dónde va | El equipo | Casi nunca: son microsegundos y se toma como 0 |

**Analogía del tren**: un tren de 10 vagones sale de una estación hacia otra ciudad.
- $T_{tx}$ es lo que tarda **el tren entero en salir** de la estación, desde que pasa la locomotora hasta que pasa el último vagón. Depende de **cuán largo es el tren** (los bits del frame) y de **cuántos vagones por segundo pasan por la salida** (los bps).
- $T_{prop}$ es lo que tarda **un vagón** en viajar de una ciudad a la otra. Depende de la **distancia**, no del largo del tren.
- $T_{queue}$ es lo que el tren espera en la estación porque **la vía está ocupada** por otros trenes.
- **Error clásico**: creer que $T_{tx}$ y $T_{prop}$ van juntos. Son **independientes**: un enlace "más rápido" (más bps) baja $T_{tx}$, pero **no cambia** $T_{prop}$. Es el ejemplo de la autopista del cap. 3.

**Ejemplos donde domina cada componente** (pregunta típica):
- **Propagación**: un enlace satelital geoestacionario tiene $T_{prop} \approx 250$ ms, aunque el frame sea chiquito.
- **Transmisión**: mandar un archivo de 10 MB por un enlace de 1 Mbps lleva $T_{tx} = 80$ s, mientras que la propagación dentro de una ciudad es de microsegundos.
- **Encolamiento**: un router congestionado en hora pico.

**RTT (Round-Trip Time)**: el tiempo desde que **empiezo** a mandar un frame hasta que **recibo su ACK**.
$$RTT(F) = T_{tx}(F) + 2\,T_{prop} \quad (+\ T_{tx}(ACK) + T_{proc} + T_{queue}\text{, en general despreciables})$$
- El PDF lo aproxima como $RTT \approx 2 \times Delay$. **En los ejercicios, fijate qué incluye el enunciado.** Lo más común es despreciar el ACK y usar la fórmula de arriba.
- La ida y la vuelta **no tienen por qué durar lo mismo** (delays asimétricos): la vuelta puede encontrarse con un router congestionado o tomar otro camino.

**Capacidad de volumen** (producto ancho de banda × delay): **cuántos bits "entran" en el caño** al mismo tiempo, viajando.
$$C_{vol} = Delay \times V_{tx}$$
- **Analogía**: pensá el enlace como un caño de agua. La velocidad de transmisión es el **grosor** del caño y el delay es su **largo**. La capacidad de volumen es cuánta agua hay adentro cuando está lleno.
- En un protocolo con ACKs lo que importa es cuánto puedo mandar **hasta que vuelve el primer ACK**: $C_{vol} = RTT \times V_{tx}$. Si mando menos que eso, el caño queda medio vacío y se desperdicia. De acá sale el **tamaño ideal de la ventana** (ver Sliding Window).

### Transmisión confiable I: Stop & Wait
**Cómo funciona**: mando **un** frame y **me quedo esperando** su ACK. Cuando llega, mando el siguiente. Si vence el time-out sin ACK, reenvío el mismo frame.

**Los 4 escenarios posibles** (figura 11 del PDF):
```
a) Caso feliz                        b) Se pierde el frame
 Emisor               Receptor        Emisor               Receptor
   │── Frame 0 ────────►│               │── Frame 0 ───X     │
   │◄──────── ACK 0 ────│               │  (timer corriendo) │
   │── Frame 1 ────────►│            time-out                │
   │◄──────── ACK 1 ────│               │── Frame 0 ────────►│
                                        │◄──────── ACK 0 ────│

c) Se pierde el ACK                  d) Time-out prematuro (ACK lento)
 Emisor               Receptor        Emisor               Receptor
   │── Frame 0 ────────►│ entrega       │── Frame 0 ────────►│ entrega
   │     X─── ACK 0 ────│               │      ◄─── ACK 0 ───│ (viene lento)
time-out                │            time-out                │
   │── Frame 0 ────────►│ ¿nuevo o      │── Frame 0 ────────►│ ¿nuevo o
   │◄──────── ACK 0 ────│  copia?       │◄── ACK 0 (el viejo)│  copia?
```

**El problema de las reencarnaciones**: en (c) y en (d) al receptor le llega **dos veces el mismo frame**. Si no tiene forma de saber si es un frame nuevo o una copia, lo entregaría dos veces a la capa de red.
- **Solución: numerar los frames** con un número de secuencia.
  - En Stop & Wait alcanza con **1 bit** (0, 1, 0, 1…), porque solo hay un frame "en duda" a la vez.
  - Si el receptor espera el 1 y le llega un 0, sabe que es un duplicado: lo descarta, **pero vuelve a mandar el ACK**, porque el emisor no se enteró de que había llegado.
- **Los ACKs también se numeran** ("ACK 0", "ACK 1"). Si no, en (d) el ACK atrasado del duplicado se podría tomar como confirmación del frame siguiente, aunque ese frame se haya perdido.
- Por esto, a Stop & Wait con 1 bit de secuencia también se lo llama **protocolo de bit alternante**.
- El costo de Stop & Wait es el **tiempo bloqueado** esperando cada ACK: el canal queda subutilizado y la eficiencia es baja.

**Eficiencia de un protocolo**: qué fracción del tiempo estoy **transmitiendo**, en comparación con el tiempo que paso esperando ACKs.
$$\eta_{proto} = \frac{T_{tx}(F)}{RTT(F)}$$
- **Stop & Wait en una LAN**: 100 Mbps, frames de 1500 bytes (12.000 bits), 200 m de cable. Da $T_{tx} = 120$ µs y $T_{prop} = 1$ µs, así que $RTT \approx 122$ µs y $\eta \approx 98\%$. **Anda bárbaro.**
- **Stop & Wait por satélite**: 10 Mbps, los mismos frames, $T_{prop} = 250$ ms. Da $T_{tx} = 1.2$ ms y $RTT \approx 501$ ms, así que $\eta \approx 0.24\%$. El throughput real es de unos **24 kbps sobre un enlace de 10 Mbps**: el emisor se pasa el 99.8% del tiempo esperando.
- **Conclusión**: Stop & Wait anda mal cuando la capacidad de volumen es **grande comparada con un frame** (enlaces rápidos, largos, o las dos cosas). La salida es mandar **muchos** frames mientras espero el primer ACK, y para eso están las ventanas.
- **Eficiencia total**: si piden la del frame y la del protocolo juntas, se multiplican: $\eta_{total} = \eta_{frame} \times \eta_{proto}$.

### Transmisión confiable II: Sliding Window (ventana deslizante)
**Motivación**: **mantener el caño lleno** mientras viene el ACK. Puedo tener hasta **SWS** (Send Window Size) frames enviados y todavía sin confirmar.

**Tamaño ideal de la ventana**: la cantidad de frames que entran en la capacidad de volumen.
$$SWS = \frac{V_{tx} \times RTT}{|Frame|} \quad \text{frames}$$
- En el ejemplo satelital: $C_{vol} = 10\text{ Mbps} \times 0.501\text{ s} \approx 5$ Mbit, así que $SWS \approx 5.000.000/12.000 \approx 418$ frames. Con esa ventana, $\eta \approx 100\%$.

**Eficiencia y throughput con ventana**:
$$\eta_{proto} = \frac{T_{tx}(V)}{RTT(F)} \ \ (\text{con tope en } 1) \qquad\qquad Throughput = \min\left(\frac{SWS \times |Frame|}{RTT},\ V_{tx}\right)$$
- $T_{tx}(V)$ es el tiempo de transmitir **la ventana entera**: $SWS \times T_{tx}(F)$.
- Ejemplo satelital con $SWS = 100$: throughput $= 100 \times 12000 / 0.501 \approx 2.4$ Mbps, o sea $\eta \approx 24\%$. Es mucho mejor que 0.24%, pero lejos del 100% que se logra con $SWS = 418$.
- **Intuición**: "en cada RTT puedo mandar una ventana entera". Si la ventana es más chica que el caño, el throughput es **ventana/RTT**. Si es más grande, el límite pasa a ser la velocidad del enlace.

**Cómo funciona** (cada lado lleva unos contadores):
- **Emisor**: lleva LAR (*Last ACK Received*) y LFS (*Last Frame Sent*), y siempre se cumple $LFS - LAR \leq SWS$. En palabras del PDF: "ÚltimoFrameEnviado ≤ ÚltimoFrameReconocido + SWS".
- **Receptor**: lleva LFR (*Last Frame Received*, el último recibido en orden) y LAF (*Largest Acceptable Frame*). Acepta los frames numerados entre LFR+1 y LAF, con $LAF - LFR \leq RWS$ (Receive Window Size). Lo que cae fuera de ese rango, lo descarta.
- Cuando llega el ACK del frame más viejo pendiente, **la ventana se corre** y queda habilitado mandar uno nuevo.
```
       LAR = 2        LAR + SWS = 6
          ↓                 ↓
 [0] [1] [2] │ [3] [4] [5] [6] │ [7] [8] [9] ...
  con ACK     ventana (SWS = 4)  no se pueden
              enviados sin ACK   mandar todavía
              o listos para ir

 Llega el ACK 3 → la ventana se corre una posición: [4] [5] [6] [7]
```

**¿Qué pasa cuando se pierde un frame?** Hay dos estrategias, según el tipo de ACK:
- **ACKs acumulativos + Go-Back-N** ($RWS = 1$):
  - "ACK n" significa **"recibí todo hasta el n inclusive"**.
  - El receptor **no guarda** frames fuera de orden. Si falta el 2, descarta el 3, el 4 y el 5, y sigue repitiendo "ACK 1".
  - Cuando vence el time-out del 2, el emisor **reenvía todo desde el 2 en adelante**.
  - Es simple y el receptor no necesita buffer, pero desperdicia: reenvía frames que habían llegado bien. Si el que se pierde es el primero de la ventana, queda igual que Stop & Wait.
- **ACKs selectivos (SACK) / Selective Repeat** ($RWS = SWS$):
  - El receptor **guarda en un buffer** los frames que llegan fuera de orden y avisa cuál le falta, con un ACK selectivo o con un **NACK**.
  - El emisor **reenvía solo el que falló**.
  - Es más eficiente, pero el receptor necesita memoria para RWS frames.
```
Se pierde el frame 2 (SWS = 4)

GO-BACK-N (ACKs acumulativos, RWS = 1)
 Emisor manda:    0   1   2   3   4   5    … time-out del 2 → reenvía 2 3 4 5
 Receptor recibe: 0   1   ✗   3   4   5
 Receptor ACKea:  A0  A1      A1  A1  A1   ← descarta 3, 4 y 5

SELECTIVE REPEAT (ACKs selectivos, RWS = SWS)
 Emisor manda:    0   1   2   3   4   5    … reenvía solo el 2
 Receptor recibe: 0   1   ✗   3   4   5    ← guarda 3, 4 y 5 en el buffer
 Receptor ACKea:  A0  A1      N2  A4  A5   ← al llegar el 2: entrega 2 3 4 5
```
*(N2 = NACK: al recibir el 3, el receptor avisa "me falta el 2").*

**Numeración y reencarnaciones con ventanas**: los números de secuencia son finitos (con $k$ bits hay $2^k$) y se reciclan. Para no confundir un frame viejo reenviado con uno nuevo que tiene el mismo número, hace falta:
$$\text{cantidad de números de secuencia} \geq SWS + RWS$$
- **Stop & Wait**: $SWS = RWS = 1$, así que hacen falta 2 números (1 bit) ✓.
- **Go-Back-N**: $RWS = 1$, así que hacen falta $SWS + 1$.
- **Selective Repeat** con $SWS = RWS$: hacen falta $2 \cdot SWS$. O sea, **la ventana puede ocupar como mucho la mitad** de los números disponibles.

**Ejemplo de qué sale mal**: 3 bits dan los números del 0 al 7 (8 números). Usamos Selective Repeat con $SWS = RWS = 5$, y como $5+5 = 10 > 8$, no alcanza.
1. El emisor manda 0, 1, 2, 3 y 4. Llegan todos: el receptor los entrega y corre su ventana a {5, 6, 7, 0, 1}.
2. **Se pierden todos los ACKs.** El emisor, por time-out, reenvía el **0 viejo**.
3. El receptor ve un 0 **dentro de su ventana** y lo acepta como si fuera el 0 **nuevo**: entrega datos duplicados ✗.
- Con $SWS = RWS = 4$, la ventana del receptor después del paso 1 sería {4, 5, 6, 7}. El 0 viejo cae afuera, así que se descarta (y se vuelve a ACKear) ✓.
- **Para el ejemplo satelital**: $SWS = 418$ con Go-Back-N necesita al menos 419 números, o sea **9 bits** de secuencia (512 números).

**Piggybacking**: si hay datos viajando en las dos direcciones, el ACK no va en un frame propio sino **"a caballito"** dentro del header de un frame de datos que va para el otro lado. Así se ahorran frames. Si no hay datos para mandar, después de un rato se manda el ACK solo, para que no se dispare el time-out del otro lado.

**Control de flujo**: la ventana también sirve para que un emisor rápido no desborde a un receptor lento. El emisor nunca puede tener más de SWS frames sin confirmar, y el receptor puede **demorar los ACKs** (o achicar la ventana que anuncia) para frenarlo.
- **Ojo**: control de **flujo** es no ahogar al **receptor**; control de **congestión** es no ahogar a la **red** (cap. 8).

**Stop & Wait vs Sliding Window** (pregunta 44):

| | Stop & Wait | Sliding Window |
|---|---|---|
| Frames sin confirmar a la vez | 1 | Hasta SWS |
| Números de secuencia | 2 (1 bit) | $\geq SWS + RWS$ |
| Eficiencia | $T_{tx}(F)/RTT$: mala si $C_{vol} \gg$ frame | $SWS \cdot T_{tx}(F)/RTT$: ~100% si $SWS \geq C_{vol}/\text{frame}$ |
| Buffer del receptor | 1 frame | 1 frame (Go-Back-N) o RWS frames (Selective Repeat) |
| Complejidad | Mínima | Mayor (ventanas, timers por frame, buffers) |

### Control de errores en nivel 2 vs nivel 4 (pregunta 29)
| | Nivel 2 (enlace) | Nivel 4 (transporte) |
|---|---|---|
| Alcance | **Cada salto** (node-to-node) | **De extremo a extremo** |
| Detección | **CRC**: robusto (detecta ráfagas), hecho en **hardware** | **Checksum**: más débil, hecho en **software**, barato |
| Recuperación | Opcional: Ethernet no retransmite, Wi-Fi sí (un ACK por frame) | TCP sí (ACKs, time-outs, retransmisión); UDP no |
| Qué errores ve | Bits cambiados por ruido en **ese** cable | Lo que se rompió **en cualquier punto** del camino, incluso adentro de un router |

**Si cada enlace ya chequea, ¿para qué chequear de nuevo en transporte?** Es el *argumento end-to-end*:
- La capa 2 protege **el cable**, pero no lo que pasa **adentro de los nodos**. Un router puede corromper un paquete en su memoria, o perderlo porque se le llenó el buffer o porque se reinició. Ningún CRC de enlace ve eso.
- Por eso la confiabilidad **completa** solo se puede garantizar **en los extremos** (en transporte).
- La confiabilidad de enlace es una **optimización de performance**. Tiene sentido donde los errores son frecuentes (Wi-Fi): se arreglan en un salto, sin esperar un RTT entero de punta a punta. En medios confiables (Ethernet, fibra) no vale la pena.

### El problema de los dos ejércitos (pregunta 40)
**Planteo**: dos ejércitos aliados, A1 y A2, están en dos colinas, y el ejército enemigo está en el valle del medio. Si atacan **juntos**, ganan; si ataca uno solo, pierde. Se comunican con mensajeros que **cruzan el valle y pueden ser capturados**.
1. A1 manda "Atacamos a las 6". ¿Puede atacar tranquilo? No, porque no sabe si el mensaje llegó.
2. A2 lo recibe y contesta "OK". ¿Puede atacar A2 tranquilo? No, porque no sabe si **su OK** llegó, y si no llegó, A1 no va a atacar.
3. A1 recibe el OK y manda un "OK del OK"… y ahora es A1 el que no sabe si llegó.
- **Siempre hay un último mensaje** cuyo emisor no sabe si llegó. Y si ese último mensaje no fuera necesario, se lo podría sacar del protocolo, y el mismo argumento se repite con el anterior. Conclusión: **no existe un protocolo que garantice un acuerdo seguro sobre un canal que puede perder mensajes.**
- **Para el final**: **no se puede asegurar siempre que un paquete llegó a destino**, en el sentido de que las dos partes lo sepan con certeza. En la práctica se acepta una certeza **probabilística**: time-outs, reintentos, y en algún momento se da por hecho.
- Vuelve en el cap. 8: es la razón por la que el cierre de una conexión TCP no puede ser perfecto (estado TIME_WAIT).

### Ideas clave para el final
- La capa de enlace convierte un **caño de bits ruidoso** entre dos vecinos en un servicio de **frames**: framing, detección de errores y, si hace falta, confiabilidad y control de flujo.
- **Detectar es barato y corregir es caro.** Por eso en capa 2 lo típico es **CRC + retransmisión (ARQ)**, y FEC queda para canales muy ruidosos o con delays enormes. Las reglas: detectar $e$ errores pide $d \geq e+1$; corregirlos, $d \geq 2e+1$.
- **Stop & Wait** es simple pero desperdicia el canal cuando la **capacidad de volumen** ($V_{tx} \times RTT$) es grande comparada con un frame. **Sliding Window** llena el caño: la ventana ideal es $C_{vol}/|Frame|$.
- **Go-Back-N** usa un receptor sin buffer y retransmite de más; **Selective Repeat** usa un receptor con buffer y retransmite solo lo perdido.
- Los **números de secuencia** evitan las **reencarnaciones**, y tiene que haber al menos $SWS + RWS$.
- $T_{tx}$ depende de los **bps**; $T_{prop}$ depende de la **distancia**. Más bps no acercan a nadie.
- La confiabilidad real es **end-to-end**, porque los errores también ocurren adentro de los nodos. La de enlace es una optimización.

**Guía rápida de las preguntas de práctica relacionadas**:

| Pregunta | Dónde está |
|---|---|
| 28: ¿Cómo se transmiten frames? (framing) | Framing (ojo: el PDF tiene mal el bit stuffing) |
| 29: Control de errores en este nivel vs nivel 4 | Detección de errores + Control de errores nivel 2 vs 4 |
| 40: ¿Se puede asegurar que un paquete llegó? Dos ejércitos | El problema de los dos ejércitos |
| 44: Stop & Wait vs Sliding Window | Las dos secciones de transmisión confiable + tabla comparativa |
| 46: Throughput de una ventana deslizante | $\min(SWS \cdot \lvert F\rvert / RTT,\ V_{tx})$ |
| `Preguntas_Redes_Final.pdf`, 2: Delay vs RTT, componentes, delays asimétricos | Delay, RTT y capacidad de volumen |
| `Preguntas_Redes_Final.pdf`, 16: Controles de errores en niveles 2, 3 y 4 | Control de errores nivel 2 vs 4 (el nivel 3 se ve en el cap. 7: checksum del header IP, TTL, ICMP) |

*Las preguntas 25 a 27, 31 a 34, 39 y 41 a 43 (Ethernet, Wi-Fi, Token Ring, switches, STP, MTU) son de acceso múltiple y van en la unidad 5.*

## 5. Nivel de Enlace: Protocolos de Acceso Múltiple

### El problema: muchos nodos, un solo medio
- En el cap. 4 el enlace era **punto a punto**: un emisor, un receptor y un cable. Acá el medio es **compartido**: un coaxial al que se cuelgan todos (Ethernet viejo), un hub o el aire (Wi-Fi). Si dos transmiten a la vez, las señales se suman y **no se entiende ninguna: es una colisión**.
- Hace falta un **protocolo MAC** (*Medium Access Control*) que decida **quién habla y cuándo**. Objetivos:
  - maximizar, en promedio, las transmisiones exitosas;
  - dar **igualdad de oportunidades** (fairness) a todos los nodos;
  - funcionar **sin administrador**: control descentralizado, con nodos que entran y salen sin que nadie configure nada.
- Como todos escuchan todo, cada uno tiene que poder saber si un frame es para él. Por eso hace falta un **esquema de direccionamiento** de capa 2: las **direcciones MAC**.

**Tres familias de soluciones**:

| Familia | Idea | Ejemplos | Sirve para |
|---|---|---|---|
| **Particionar el canal** | Repartir de antemano tiempo, frecuencia o código | TDMA, FDMA, WDM, CDMA (las multiplexaciones del cap. 3) | Carga alta y pareja, con una cantidad de nodos conocida (troncales) |
| **Acceso aleatorio (contención)** | Transmito cuando quiero; si choco, reintento | ALOHA, CSMA/CD (Ethernet), CSMA/CA (Wi-Fi) | Carga baja o variable, con nodos que cambian (LAN, Wi-Fi) |
| **Turnos** | Pasarse el derecho a hablar | Token Ring, polling | Casos donde hace falta un tiempo de acceso **acotado** |

- **¿Por qué no usar TDM/FDM en una LAN?** Porque hay que decidir **de antemano** cuántos usuarios hay y qué porción le toca a cada uno, y eso necesita un administrador y una red **estática**. Además, el slot de un nodo que no tiene nada para mandar se desperdicia. En una LAN los nodos aparecen y desaparecen todo el tiempo y el tráfico llega **en ráfagas**. Donde sí se usan es en las **troncales** (backbones), en las que la cantidad de nodos casi no cambia.
- La alternativa es la **contención estadística**: los nodos compiten por el canal y las colisiones **se aceptan y se manejan** en vez de evitarse del todo.
- **Pensalo así**:
  - **Particionar** es una **reunión con agenda**: cada uno tiene 5 minutos, aunque no tenga nada que decir.
  - **Contención** es una **charla entre amigos**: habla el que quiere, y si dos arrancan a la vez, se frenan y después vuelve a arrancar uno.
  - **Turnos** es la **ronda del micrófono**: solo habla el que lo tiene.

### ALOHA: el abuelo de todos
- **ALOHA** (Abramson, Universidad de Hawái, 1970) comunicaba las islas por radio. La regla es **si tenés algo para mandar, mandalo**. Si no llega el ACK, asumís que hubo colisión y reintentás después de un tiempo aleatorio.
- Como no escucha antes de hablar, choca mucho. Un frame choca con cualquier otro que empiece **hasta un tiempo de frame antes o después**, así que la ventana de vulnerabilidad es de **2 tiempos de frame**.
- **ALOHA ranurado** (*slotted*): el tiempo se divide en slots y solo se puede empezar a transmitir al inicio de un slot. La ventana de vulnerabilidad se reduce a la mitad.

**Cómo se mide la performance**: $G$ es la **carga ofrecida** (intentos de transmisión por tiempo de frame, contando los reintentos) y $S$ es el **throughput** (transmisiones exitosas por tiempo de frame):
$$S = G \cdot P(\text{éxito})$$
Si las llegadas son Poisson, $P(\text{éxito})$ es la probabilidad de que nadie más empiece a transmitir dentro de la ventana de vulnerabilidad.

| Protocolo | $S$ | Máximo |
|---|---|---|
| ALOHA puro | $G e^{-2G}$ | $\frac{1}{2e} \approx$ **18%**, con $G = 0.5$ |
| ALOHA ranurado | $G e^{-G}$ | $\frac{1}{e} \approx$ **37%**, con $G = 1$ |

- **Forma de todas las curvas**: el throughput **sube con la carga hasta un pico y después cae**. Con demasiada carga casi todo choca y el canal se llena de basura.
- *(Ojo: el PDF fuente invierte los nombres, porque llama $G$ al goodput y $S$ a la carga, y escribe $S = G \times P(\text{colisión})$. La notación estándar, la de Tanenbaum, es la de arriba).*

### CSMA: escuchar antes de hablar
- **CSMA** (*Carrier Sense Multiple Access*): antes de transmitir, el nodo **sensa el medio** para ver si alguien está hablando.
  - Si está libre, transmite.
  - Si está ocupado, depende de la variante:
    - **1-persistente**: se queda escuchando y **transmite apenas se libera**. Es lo que hace **Ethernet**. El problema es que, si había varios esperando, arrancan todos juntos y chocan seguro.
    - **p-persistente**: cuando se libera, transmite con **probabilidad $p$**; con probabilidad $1-p$ espera un slot y repite. El azar reparte a los que estaban esperando.
    - **No persistente**: no se queda escuchando. Espera un tiempo aleatorio y vuelve a sensar.
- **Trade-off**: con un $p$ más chico hay menos colisiones y el pico de throughput es más alto (0.01-persistente se acerca al 100%), pero **cada nodo tarda más en transmitir**. Se gana eficiencia del canal a cambio de delay.
- 1-persistente llega a un pico de **~50%**. Le gana a ALOHA porque escuchar antes evita chocar con las transmisiones que ya están en curso.
- **¿Por qué sigue habiendo colisiones si escucho antes de hablar?** Por el **delay de propagación**. A empieza a transmitir, pero su señal tarda en llegar a B. Si B sensa en ese ratito, ve el medio libre y transmite también.

### CSMA/CD (Ethernet clásico)
- **CD = Collision Detection**: el emisor escucha **antes** y también **mientras transmite**. Si lo que oye no coincide con lo que manda, hubo colisión: en el cable, las señales se suman y el nivel sube por encima de lo normal.
- Cuando detecta la colisión:
  1. **Corta la transmisión en el acto**. No tiene sentido seguir mandando un frame que ya está roto, y esto es lo que lo hace mejor que CSMA a secas.
  2. Manda una **jam sequence** (una secuencia corta de bits) para asegurarse de que **todos** se enteren de la colisión.
  3. Espera según el **exponential backoff** y vuelve a empezar.
- **Exponential backoff binario**: después de la $k$-ésima colisión del mismo frame, elige al azar un $n \in \{0, 1, \dots, 2^k - 1\}$ y espera $n$ **slots**. Un slot dura 512 tiempos de bit (51.2 µs a 10 Mbps), que es el peor RTT de la red.
  - 1ª colisión: elige en $\{0, 1\}$; 2ª: en $\{0, \dots, 3\}$; 3ª: en $\{0, \dots, 7\}$. El tope se congela en $2^{10}-1 = 1023$, y después de **16 intentos** se rinde y le avisa el error a la capa de arriba.
  - **Idea**: si compiten pocos, se resuelve rápido porque la ventana es chica. Si chocan mucho, eso indica que hay muchos compitiendo, y la ventana se agranda sola. **Se adapta a la carga sin saber cuántos nodos hay.**
  - *(Ojo: el `Preguntas_Redes_Final.pdf` escribe "entre 0 y 2∗(k−1)". Es $2^k - 1$).*
- Es **half-duplex**: por el medio compartido, un nodo no puede mandar y recibir a la vez.

#### Tamaño mínimo de frame: por qué 64 bytes
- **Peor caso**: A y B están en las dos puntas del cable, con un delay de propagación $\tau$ entre ellos.
  - A empieza a transmitir en $t=0$.
  - Justo antes de que la señal de A llegue a B (en $t = \tau - \epsilon$), B sensa libre y transmite.
  - La colisión ocurre al lado de B, y la "basura" tarda **otro $\tau$** en volver hasta A. A se entera recién en $t \approx 2\tau$.
- A solo puede detectar la colisión **mientras está transmitiendo**. Si terminó de mandar el frame antes de $2\tau$, cree que salió bien y nunca se entera. Entonces:
$$T_{trans} = \frac{L}{R} \geq 2\tau \quad\Longrightarrow\quad L_{min} = 2\tau \cdot R$$
- En Ethernet de 10 Mbps, el cable mide como máximo 2500 m (con 4 repetidores) y $2\tau \approx 51.2$ µs. Entonces $L_{min} = 51.2\,\mu s \times 10\,\text{Mbps} = 512$ bits = **64 bytes**. Si los datos son menos, se **rellenan** (padding).
- **Consecuencia**: si se multiplica la velocidad por 10, hay que achicar 10 veces el largo máximo del cable o agrandar 10 veces el frame mínimo. Fast Ethernet (100 Mbps) mantuvo los 64 bytes y achicó el diámetro de la red a unos 200 m.
- **Pensalo así**: gritás en un pasillo muy largo. Si tu grito dura menos que lo que tarda en volver el eco del choque, cuando el choque vuelve vos ya te callaste y no te enterás.

#### El frame Ethernet
| Preámbulo | Destino | Origen | Tipo | Datos | CRC |
|---|---|---|---|---|---|
| 8 B | 6 B | 6 B | 2 B | 46–1500 B | 4 B |

- **Preámbulo**: 7 bytes `10101010` y 1 byte `10101011` que marca el inicio. Sirve para sincronizar el reloj del receptor (cap. 3).
- **Direcciones MAC**: 48 bits, únicas por placa. Los primeros 3 bytes identifican al fabricante.
- **Tipo**: qué protocolo va adentro (`0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6). En el formato 802.3, si el valor es ≤ 1500 se interpreta como largo.
- **CRC-32** para detectar errores (cap. 4). Ethernet **no manda ACKs**: si el CRC falla, el frame se descarta en silencio, y recuperarlo es problema de las capas de arriba.
- **Frame mínimo** = 6 + 6 + 2 + 46 + 4 = **64 B**. **MTU** (payload máximo) = **1500 B**, fijado por el estándar para que un nodo no acapare el medio y para acotar los buffers.
- Un host acepta los frames dirigidos a:
  - **su propia MAC** (unicast);
  - **broadcast** (`FF:FF:FF:FF:FF:FF`);
  - un grupo **multicast** al que esté suscripto;
  - **cualquier dirección**, si la placa está en **modo promiscuo** (así funciona Wireshark).

#### Ventajas y desventajas de CSMA/CD
- **Ventajas**:
  - Es simple, **no necesita administrador** y es descentralizado.
  - Con **poca carga** es muy eficiente: casi no hay colisiones y se transmite sin esperar.
  - En un cable, detectar una colisión es fácil y rápido.
- **Desventajas**:
  - **No es determinístico**: no se puede garantizar un **tiempo máximo** de acceso al medio (por mala suerte, un frame puede chocar 16 veces seguidas). Eso es malo para tiempo real o control industrial.
  - **Escala mal con la carga**: más máquinas, más colisiones, peor throughput.
  - **No sirve en inalámbrico**: no se puede escuchar mientras se transmite y hay estaciones que no se oyen entre sí (ver Wi-Fi).

### Token Ring (802.5): la alternativa determinística
- Los nodos forman un **anillo** por el que circula un frame especial, el **token**. **Solo transmite quien tiene el token**:
  1. Lo saca del anillo.
  2. Transmite durante a lo sumo un **THT** (*Token Holding Time*).
  3. Su frame da la vuelta entera al anillo, y el destino lo copia cuando le pasa.
  4. Cuando el frame vuelve, el emisor lo saca y **reinyecta el token**.
- Es **determinístico**: el tiempo de espera tiene una **cota máxima**, que depende de la cantidad de nodos, del THT y de lo que tarda el token en dar la vuelta. Por eso se usaba en entornos industriales.
- **Ethernet es no determinístico** porque cualquiera puede transmitir cuando el medio está libre y el backoff es aleatorio. **Token Ring es determinístico** porque se sabe quién transmite y por cuánto tiempo.
- **Con más máquinas**, Ethernet se degrada por las colisiones. Token Ring no tiene colisiones: cada nodo espera más su turno, pero el canal se sigue aprovechando bien. **Con poca carga** pierde Token Ring, porque hay que esperar el token aunque nadie más quiera hablar.
- **Contras**: si se pierde el token o se cae un nodo, hace falta algún mecanismo de recuperación (un nodo **monitor**). Hoy está en desuso: ganó Ethernet conmutado.

### MAC y LLC: las dos subcapas de enlace
- **MAC** (*Medium Access Control*) es la parte **pegada al medio**: cómo se accede a él (CSMA/CD, CSMA/CA, token). Cambia con cada tecnología.
- **LLC** (*Logical Link Control*, 802.2) es la parte **lógica**, **independiente del medio**, que es la que ve la capa de red. Permite tratar de la misma forma redes de tecnologías distintas, como Ethernet y Wi-Fi.
- Tipos de servicio de enlace (cap. 4): **sin conexión y sin ACK** (Ethernet), **sin conexión y con ACK** (Wi-Fi) y **orientado a conexión**.

### Hubs, bridges y switches: dominios de colisión y de broadcast
| Dispositivo | Capa | Qué hace |
|---|---|---|
| **Repetidor / Hub** | 1 (física) | Regenera la señal y la repite por **todos** los puertos. No sabe qué es un frame. |
| **Bridge / Switch** | 2 (enlace) | Lee la MAC destino y reenvía el frame **solo por el puerto que corresponde**. Un switch es un bridge con muchos puertos, hecho en hardware. |
| **Router** | 3 (red) | Reenvía según la IP destino y separa redes distintas. |

- **Dominio de colisión**: el conjunto de nodos cuyas transmisiones pueden **chocar entre sí** porque comparten el medio.
- **Dominio de broadcast**: el conjunto de nodos a los que les llega un frame enviado a `FF:FF:FF:FF:FF:FF`.

| | Dominio de colisión | Dominio de broadcast |
|---|---|---|
| Hub | No lo corta: todos sus puertos son un solo dominio | No lo corta |
| Bridge / Switch | **Lo corta**: cada puerto es un dominio distinto | No lo corta: reenvía los broadcasts |
| Router | Lo corta | **Lo corta** |
| VLAN | — | **Lo corta**: cada VLAN es un dominio de broadcast distinto |

- **Evolución de la LAN**:
  1. Todos colgados de un **hub**: hay **un solo dominio de colisión** y los 8 hosts compiten con todos.
  2. Dos hubs unidos por un **bridge**: quedan **dos dominios de colisión** de 4 hosts cada uno, con menos colisiones. Pero sigue siendo **un solo dominio de broadcast**.
  3. **Red conmutada**: cada host tiene su propio cable **full-duplex** a un puerto del switch. **Desaparecen las colisiones** y CSMA/CD deja de hacer falta. El problema pasa a ser de **buffers y colas** en el switch: si dos hosts mandan al mismo puerto de salida a la vez, uno espera en el buffer.
- **Ventajas del switch** (pregunta de final):
  - conexión full-duplex por puerto;
  - **no hay colisiones**;
  - cada puerto tiene su ancho de banda completo, sin compartirlo;
  - permite redes más grandes y con tecnologías mezcladas;
  - los broadcasts se pueden acotar con **VLANs**.
- **Bridge entre tecnologías distintas** (LAN extendida, 802.2): un access point que une Wi-Fi con Ethernet recibe el frame 802.11, le saca el encabezado de Wi-Fi y le pone el de Ethernet, y lo mismo al revés.
  - Funciona porque **todas las tecnologías usan el mismo esquema de direcciones MAC de 48 bits**. Así la red sigue siendo **una sola LAN**, sin administrador.
  - Esto también responde cómo interconectar un nodo que usa CSMA/CD con uno que usa CSMA/CA: con un bridge de capa 2, que es el access point.

### Learning bridges: cómo aprende un switch
- **Versión tonta**: reenviar cada frame por todos los demás puertos (**flooding**). Llega seguro, pero el bridge se comporta como un hub con pasos de más y no reduce nada.
- **Learning bridge**: arma solo una **tabla de reenvío** `MAC → puerto` **mirando la MAC de origen** de cada frame que le entra:
  1. Le llega un frame por el puerto $p$ con origen $X$. Anota que "$X$ está del lado del puerto $p$", con un timer: si no lo vuelve a ver, la entrada expira.
  2. Mira la MAC **destino** $Y$:
     - Si $Y$ está en la tabla por el **mismo** puerto $p$, **descarta** el frame (*filtrado*): el destino ya está en ese segmento y no hace falta reenviar.
     - Si $Y$ está en la tabla por otro puerto, lo manda **solo por ese puerto**.
     - Si $Y$ **no está** en la tabla, o es broadcast o multicast, hace **flooding** por todos los puertos menos $p$.
- **No hay que configurar nada** (es plug & play). Un detalle: si un host **nunca transmite**, el bridge nunca aprende dónde está, y todo lo que va hacia ese host se manda por flooding.
- **Pensalo así**: un portero nuevo que no conoce a nadie. Cada vez que alguien sale por una puerta, anota "Juan vive del lado de la puerta 3". Si le llega una carta para alguien que no conoce, deja una copia en todas las puertas.

#### El problema de los ciclos
- Los learning bridges **solo funcionan bien si la topología no tiene ciclos**. Pero los ciclos van a aparecer igual, porque la red crece sin que nadie la controle. Y además **se quieren**, porque los caminos redundantes dan tolerancia a fallas.
- **Qué pasa con un ciclo** (dos bridges, B1 y B2, que unen la LAN 1 con la LAN 2):
  1. Un host de la LAN 1 manda un frame a un destino que ninguno de los dos conoce.
  2. B1 y B2 lo reciben y lo inundan hacia la LAN 2. Ahora hay **dos copias** en la LAN 2.
  3. B2 recibe la copia de B1, B1 recibe la de B2, y las mandan **de vuelta** a la LAN 1. Y así sin fin.
- Consecuencias:
  - Los frames **circulan para siempre**, porque el frame Ethernet **no tiene TTL** (a diferencia de IP).
  - Los broadcasts se **multiplican** en cada vuelta y se arma una **tormenta de broadcast** que satura la red.
  - Las tablas **oscilan**: el bridge ve al mismo origen llegar por puertos distintos y aprende cualquier cosa.
- **Solución**: dejar los ciclos **físicos** (por la redundancia), pero eliminarlos a nivel **lógico**. Eso hace el **Spanning Tree Protocol**.

### Spanning Tree Protocol (STP, 802.1D)
- **Idea**: entre todos los bridges, de forma distribuida y sin administrador, se calcula un **árbol de expansión** (spanning tree) de la topología, y se **bloquean los puertos** que no forman parte del árbol. Si se cae un enlace del árbol, se recalcula y se habilita algún puerto que estaba bloqueado.
- El concepto viene de grafos: un árbol de expansión conecta a **todos** los nodos **sin ciclos**.

**Algoritmo** (Radia Perlman, 1985):
1. **Se elige la raíz**: el bridge de **menor ID**. El ID es una prioridad configurable más la MAC del bridge.
2. Cada bridge calcula su **distancia mínima a la raíz** y elige su **root port**: el puerto por el que llega más rápido a la raíz. Si hay empate, gana el vecino de menor ID.
3. En **cada segmento (LAN)** se elige un **bridge designado**: el que está más cerca de la raíz (con empate, el de menor ID). Su puerto hacia esa LAN es el **designated port**, el único que reenvía frames entre esa LAN y la raíz.
4. **Todo puerto que no es root ni designated se bloquea**: no reenvía frames de datos, pero sigue escuchando BPDUs.

**Mensajes: BPDUs** (*Bridge Protocol Data Units*). Cada BPDU dice (ID de la raíz que creo que es, mi distancia a esa raíz, mi ID):
- Al arrancar, **cada bridge cree que la raíz es él** y anuncia `(yo, 0, yo)`.
- Cuando recibe una BPDU, la compara con la suya. La recibida es **mejor** si tiene:
  1. un ID de raíz **menor**, o
  2. la misma raíz pero **menor distancia**, o
  3. la misma raíz y la misma distancia, pero **menor ID de emisor**.
- Si recibe algo mejor, se actualiza: adopta esa raíz y suma 1 a la distancia. Si en ese segmento hay alguien más cerca de la raíz que él, **deja de ser designado** ahí y deja de mandar BPDUs por ese puerto.
- Al final, solo la raíz genera BPDUs (periódicamente, cada ~2 s), y los demás las reenvían por sus puertos designados. **Converge** cuando todos los bridges tienen la misma visión.
- Las BPDUs van a una dirección **multicast** reservada que escuchan todos los bridges. El PDF dice broadcast; la idea es la misma: las recibe todo bridge del segmento.

**Ejemplo**: tres bridges en triángulo. B1 y B2 comparten la LAN A, B1 y B3 la LAN B, y B2 y B3 la LAN C.
- **Raíz**: B1, porque tiene el menor ID. Sus puertos hacia las LANs A y B son designados.
- **Root ports**: el de B2 es el que da a la LAN A, y el de B3 el que da a la LAN B. Los dos están a distancia 1.
- **LAN C**: B2 y B3 están los dos a distancia 1 de la raíz. Hay empate, y gana B2 por menor ID, así que el puerto de B2 es el designado de la LAN C.
- El puerto de **B3 hacia la LAN C queda bloqueado**. Se rompe el ciclo, y los hosts de la LAN C siguen llegando a todos lados a través de B2.

**¿Cuándo se ejecuta?** Al **iniciar la red**, al **agregar un switch** y cuando **se cae un enlace** o un bridge del árbol: dejan de llegar las BPDUs de la raíz, vence un timeout y se recalcula. En la práctica corre todo el tiempo, de fondo.

**Estados de los puertos**:
- **Root port**: el mejor camino del bridge hacia la raíz. Hay uno por bridge, y la raíz no tiene.
- **Designated port**: el que atiende a cada LAN. Hay uno por LAN.
- **Blocked port**: todos los demás.

- **Costo**: los enlaces bloqueados **no se usan**, así que esa capacidad queda ociosa mientras no haya fallas. Además, el camino entre dos hosts no siempre es el más corto, porque tiene que ir por el árbol. Y el STP original tarda en converger (30 a 50 s); RSTP (802.1w) lo acelera.
- **Pensalo así**: una ciudad con calles en círculo donde los autos se pierden dando vueltas. STP pone **vallas** en algunas calles para que entre dos puntos cualesquiera quede un solo camino. Si se corta una calle, saca alguna valla.

### VLANs: partir el dominio de broadcast
- Aun con switches y STP, los **broadcasts y los floodings siguen llegando a toda la LAN** (ARP, DHCP, BPDUs, destinos desconocidos). Cuanto más grande es la red, más tráfico de broadcast hay: **el broadcast no escala**. Y además todos ven el tráfico de todos, lo cual es un problema de seguridad.
- **VLAN** (*Virtual LAN*): partir **una LAN física en varias LANs lógicas**. Es lo mismo que hizo el bridge con el dominio de colisión, pero aplicado al **dominio de broadcast**. Cada VLAN es un dominio de broadcast separado, aunque compartan switches y cables.
- **Ejemplo**: en una empresa, Ventas va en la VLAN 10 y Sistemas en la VLAN 20, conectados a los mismos switches. Un broadcast de Ventas no le llega a Sistemas.
- **Cómo se asigna cada host a una VLAN**:
  - **Por puerto**, que es la forma más común: el administrador configura que los puertos 1 a 12 son de la VLAN 10 y los 13 a 24 de la VLAN 20. Si un usuario se cambia de escritorio, hay que reconfigurar.
  - También se puede por MAC, por protocolo o por subred IP, que son menos comunes.
- Entre switches, un enlace **troncal** (*trunk*) lleva el tráfico de varias VLANs. Cada frame va marcado con un **tag 802.1Q**: 4 bytes extra en el header Ethernet, con un VLAN ID de 12 bits, lo que da hasta 4094 VLANs.
- **Para comunicar dos VLANs hace falta un router** (capa 3), igual que si fueran dos LANs físicas separadas. Lo típico es que cada VLAN sea una subred IP distinta.
- **Contra**: no es automático como el resto. **Un administrador tiene que crear las VLANs** y asignar los puertos. Se configura una sola vez, por software, sin tocar cables.

### Etherchannel (agregación de enlaces)
- Une **varios enlaces Ethernet físicos** entre dos switches en **un solo enlace lógico**. El estándar es 802.3ad (LACP); "Etherchannel" es el nombre que le da Cisco.
- Da **N veces el ancho de banda** y **redundancia**: si se corta un cable, el tráfico sigue por los demás.
- Para STP, el grupo cuenta como un solo enlace, así que no bloquea ninguno de los cables del grupo.

### Redes inalámbricas: por qué CSMA/CD no sirve
- **No se puede detectar una colisión mientras se transmite.** La señal que emite tu propia antena es **muchísimo más potente** que la que te llega de otra estación, porque la atenuación en el aire es enorme. Mientras hablás, te ensordecés. Hacer radios full-duplex es muy caro, así que 802.11 es **half-duplex**.
- **No todas las estaciones se escuchan entre sí**, por el alcance limitado o por las paredes. Y la colisión que importa es la que ocurre **en el receptor**, no en el emisor.

#### Problema de la estación oculta
```
A ──────► B ◄────── C
A y C están fuera de alcance entre sí; B está en el medio y oye a los dos
```
- A le está transmitiendo a B. C quiere transmitirle a B, sensa el medio y **no escucha a A**, porque A está fuera de su alcance. Cree que el medio está libre, transmite, y las dos señales **chocan en B**.
- **Sensar el medio dice que está libre cuando no lo está.**

#### Problema de la estación expuesta
```
A ◄────── B     C ──────► D
B y C se oyen entre sí; A no oye a C y D no oye a B
```
- B le está transmitiendo a A. C quiere transmitirle a D, sensa y **escucha a B**, entonces cree que no puede transmitir. Pero la transmisión de C a D no le molestaría a A, que está fuera del alcance de C, y D no oye a B. Se **pierde una oportunidad** de transmitir.
- **Sensar el medio dice que está ocupado cuando, para lo que quiero hacer, no importa.**
- **Pensalo así**:
  - **Oculta**: dos personas en las puntas de una sala le hablan a la vez al que está en el medio, sin escucharse entre ellas.
  - **Expuesta**: no te animás a hablarle a tu amigo porque escuchás que el de al lado está hablando con otro, aunque no se molestarían.

### CSMA/CA (802.11): evitar en vez de detectar
- **CA = Collision Avoidance**: como las colisiones no se pueden detectar, se intenta **evitarlas** con esperas aleatorias, y cada frame se confirma con un **ACK**. Si el ACK no vuelve, se asume que hubo colisión.
- **DCF** (*Distributed Coordination Function*) es el modo base de Wi-Fi:
  1. La estación sensa el medio. Si está libre durante un **DIFS** (un espacio entre frames), transmite el frame entero.
  2. Si está ocupado, o se ocupa durante la espera, espera a que termine la transmisión actual y elige un **backoff aleatorio** dentro de la **ventana de contención (CW)**, medido en slots.
  3. El **contador de backoff baja solo mientras el medio está libre**. Si alguien empieza a transmitir, el contador se **congela** y se retoma después. Cuando llega a 0, transmite. Así, el que ya esperó mucho tiene prioridad la vez siguiente, y eso da **fairness**.
  4. Si el frame llegó bien (CRC correcto), el receptor espera un **SIFS** y manda el **ACK**. El SIFS es más corto que el DIFS, así que nadie se puede meter en el medio antes del ACK.
  5. Si el ACK no llega, el emisor asume que hubo colisión, **duplica la CW** (exponential backoff) y reintenta.
- **PCF** (*Point Coordination Function*): un modo opcional en el que el AP hace **polling**, o sea, le va preguntando a cada estación si tiene algo para mandar. Casi no se usa.
- **Diferencias clave con Ethernet**:
  - Wi-Fi **usa ACK en capa 2**, porque en el aire se pierden muchos más frames que en un cable.
  - Hace backoff **antes** de transmitir, no solo después de chocar.
  - Como no detecta colisiones, cuando choca **pierde el frame entero**: no lo corta a la mitad.

#### RTS/CTS: detección de portadora "virtual" (MACA)
- **MACA** (*Multiple Access with Collision Avoidance*) ataca el problema de la estación oculta. La idea es que el emisor haga hablar primero al **receptor**, para que se enteren los que están cerca **del receptor**:
  1. A le manda a B un **RTS** (*Request To Send*): un frame cortito, de ~30 bytes, con la **duración** de la transmisión que viene.
  2. B contesta con un **CTS** (*Clear To Send*), que repite esa duración.
  3. A transmite los datos, y B devuelve el ACK.
- Quien escucha el **RTS** está cerca de A, así que se calla el tiempo suficiente para que el CTS vuelva sin problemas. Quien escucha el **CTS** está cerca de B, así que se calla **durante toda la transmisión de datos**.
- En el ejemplo de la estación oculta, **C no oye a A, pero sí oye el CTS de B**, y entonces no transmite.
- Cada estación que escucha un RTS o un CTS anota en su **NAV** (*Network Allocation Vector*) hasta cuándo va a estar ocupado el medio, **sin necesidad de sensarlo físicamente**. Por eso se dice que en 802.11 el sensado de portadora es **virtual** (además del físico).
- **Estación expuesta**: si C escucha el RTS de B pero **no** el CTS de A, sabe que está lejos del receptor y podría transmitir. Esto vale en MACA; con ACKs (MACAW, 802.11) ya no es tan simple, porque B tiene que poder recibir el ACK de A.
- Los RTS pueden seguir chocando entre sí, por ejemplo si dos estaciones mandan un RTS a la vez. Pero un RTS es corto, así que **chocar cuesta poco**. Por eso, en 802.11, RTS/CTS es **opcional** y se usa solo para frames grandes.
- **MACAW** mejora MACA:
  - agrega un **ACK** por frame;
  - agrega **sensado de portadora** (CSMA/CA);
  - hace el **backoff por flujo** de datos, no por estación;
  - agrega un mecanismo para que las estaciones compartan información de congestión.

### Wi-Fi (802.11): arquitectura
- **Capa física**: infrarrojo y FHSS (en desuso), **DSSS** (802.11b) y **OFDM** (802.11a/g/n/ac/ax). Ver Spread Spectrum en el cap. 3.
- **Modos**:
  - **BSS** (*Basic Service Set*): un **access point (AP)** con sus estaciones. Las estaciones **no hablan directamente entre sí**: todo pasa por el AP, que funciona como **bridge**, en general hacia la red Ethernet cableada.
  - **ESS** (*Extended Service Set*): varios BSS cuyos APs están conectados entre sí (por un troncal cableado, el *distribution system*) y se reenvían el tráfico. Permite moverse de un AP a otro (roaming) sin salir de la red.
  - **Ad hoc**: no hay AP. Cada estación habla directamente con las que tiene a su alcance.

#### La anomalía de Wi-Fi
- Las estaciones que están lejos del AP, con señal débil, bajan su velocidad para no tener tantos errores. Se llama **auto-rate**: usan una modulación más robusta, con menos bits por símbolo (cap. 3).
- CSMA/CA es **justo por frame**: le da a cada estación la misma **cantidad de oportunidades** de transmitir, no el mismo **tiempo de aire**. Pero un frame a 1 Mbps ocupa el aire **11 veces más** que el mismo frame a 11 Mbps.
- Resultado: **el nodo lento arrastra a todos**, y las estaciones rápidas terminan con un throughput parecido al de la lenta.
- **Ejemplo**: en casa, la notebook está al lado del router y el celular está en el baño. El celular transmite lento y monopoliza el aire, y la notebook ve caer su velocidad aunque tenga señal perfecta.

#### Ejercicio típico: LAN con varios APs y un troncal (pregunta 43)
- **Velocidad final**: manda el **cuello de botella** del camino. Ojo con que Wi-Fi es **half-duplex y compartido**: todas las estaciones de un mismo AP y canal se reparten su capacidad. Y si el tráfico entra y sale por el aire dentro de la misma celda, cruza el aire dos veces.
- **MACs involucradas**: los switches, los bridges y los APs **no cambian** las MAC de origen y de destino, porque son transparentes. Un frame que va de una notebook a un servidor de la misma LAN lleva la MAC de la notebook como origen y la del servidor como destino durante todo el camino.
  - Solo un **router** reescribe las MAC: pone la suya como origen y la del próximo salto como destino.
  - Por eso, para salir a Internet, la MAC destino es la del **gateway**, no la del servidor remoto.
  - El frame 802.11 lleva además la MAC del AP, en un tercer campo de dirección.

### Ideas clave para el final
- Toda la unidad gira alrededor de un problema: **un medio compartido, sin nadie que coordine**. Hay tres tipos de soluciones:
  - **repartir de antemano** (TDM/FDM): da garantías, pero es rígido;
  - **competir y manejar los choques** (ALOHA → CSMA → CSMA/CD → CSMA/CA);
  - **turnarse** (Token Ring): es determinístico.
- **CSMA/CD** (Ethernet cableado): escuchar antes y durante la transmisión, cortar al chocar, mandar el jam y hacer backoff exponencial. **El frame mínimo es de 64 B** porque hay que seguir transmitiendo durante al menos $2\tau$ para poder detectar la colisión.
- **CSMA/CA** (Wi-Fi): como no se puede escuchar mientras se transmite y hay estaciones ocultas, las colisiones se **evitan** con backoff antes de transmitir, **ACK** por frame y **RTS/CTS** (sensado virtual con el NAV).
- **Switch** = bridge que aprende. Corta el **dominio de colisión**, y en una red conmutada full-duplex las colisiones directamente no existen. El **router** y las **VLANs** cortan el **dominio de broadcast**.
- Learning bridges con ciclos son un desastre, porque los frames no tienen TTL y quedan dando vueltas. Lo resuelve **STP**: la raíz es el bridge de menor ID, cada bridge tiene un root port, cada LAN tiene un designated port, y el resto se bloquea.

**Guía rápida de las preguntas de práctica de acceso múltiple** (`Preguntas_de_Final_de_Redes.pdf`; las de framing, CRC y ventanas van en el cap. 4):

| # | Pregunta | Dónde está |
|---|---|---|
| 25 | Tipos de redes: 802.3, 802.11, 802.5 | CSMA/CD + Token Ring + CSMA/CA y Wi-Fi |
| 26 | ¿Se puede garantizar el acceso en tiempo acotado? | Token Ring (sí, con cota) vs Ethernet (no) |
| 27 | Nodo oculto y terminal expuesta | Redes inalámbricas |
| 31 | Ethernet no determinístico vs Token Ring determinístico | Token Ring |
| 32 | Ventajas de los switches | Hubs, bridges y switches |
| 33 | Problema al conectar switches | El problema de los ciclos → STP |
| 34 | STP y cuándo se ejecuta | Spanning Tree Protocol |
| 38 | Etherchannel | Etherchannel |
| 39 | Más máquinas en Ethernet vs Token Ring | Ventajas y desventajas de CSMA/CD + Token Ring |
| 41 | MTU de Ethernet | El frame Ethernet (1500 B; el mínimo de 64 B sale de $2\tau R$) |
| 42 | Sensado de portadora virtual en 802.11 | RTS/CTS y NAV |
| 43 | LAN con varios APs y troncal | Ejercicio típico (cuello de botella, MACs) |

Del `Preguntas_Redes_Final.pdf`: la **4** (CSMA/CD vs CSMA/CA, en qué capa están y cómo interconectarlos: con un bridge o AP) y la **7** (dominio de colisión vs dominio de broadcast, y VLANs).

## 6. Nivel de Red: Ruteo

### El problema
- En el cap. 5 teníamos **una LAN**, con switches que aprenden y STP. Eso **no escala** a todo el planeta: habría que hacer flooding a millones de hosts, guardar en las tablas todas las MACs del mundo y armar un único árbol. La capa de red arma **redes de redes**: cada "nodo" es una red como las del cap. 5, y las redes se unen con **routers**.
- **Ruteo** = cómo llegar de una red a otra. Implica encontrar el camino y lograr que todos los routers tengan una **visión consistente** de la red.
- Es un **problema de grafos**: los routers son los nodos y los enlaces son aristas con un **costo** (saltos, delay, ancho de banda, plata). Hay que encontrar el **camino de menor costo**, pero de forma **distribuida**, en **tiempo razonable**, con **recursos finitos**, y adaptándose cuando se caen enlaces.

### Forwarding vs routing
- **Forwarding (reenvío)**: cuando llega un paquete, el router **busca la IP destino en la tabla y lo manda por la interfaz que corresponde**. Es una decisión local, por paquete, y tiene que ser **rapidísima** (en hardware, en nanosegundos).
- **Routing (ruteo)**: es el proceso que **arma y mantiene las tablas**. Es global y corre de fondo, con protocolos que intercambian información entre routers (en segundos o minutos).
- **Pensalo así**: forwarding es llegar a cada cruce, mirar el cartel y doblar. Routing es hacer el mapa y poner los carteles.
- **Tabla de ruteo**: prefijo destino → **IP del próximo salto** (capa 3). **Tabla de forwarding**: prefijo destino → **interfaz de salida + MAC del próximo salto** (capa 2; la MAC se resuelve con ARP, cap. 7). Las dos coexisten, y la de forwarding se deriva de la de ruteo.

### Ruteo estático vs dinámico
- **Estático**: un administrador carga las rutas a mano. Es simple, predecible y no genera overhead, pero **no reacciona** si se cae un enlace. Sirve en redes chicas, o para la ruta por defecto de una casa.
- **Dinámico**: los routers se pasan información con un **protocolo de ruteo** y recalculan las rutas solos. **Se adapta** a las fallas y a los cambios.

### Sistemas autónomos: ruteo interno y externo
- **Sistema autónomo (AS)**: un conjunto de routers y redes bajo **una misma administración** (un ISP, una universidad, una empresa grande), con una política de ruteo común. Se identifica con un **número de AS** (ASN). **Internet es una interconexión de ASes.**
- Adentro de su AS, cada administración hace lo que quiere, y **lo interno es invisible desde afuera**. Por eso hay dos niveles de ruteo:
  - **IGP** (*Interior Gateway Protocol*), ruteo **intradominio**: dentro de un AS. Busca **el camino óptimo**. Ejemplos: **RIP** y **OSPF**.
  - **EGP** (*Exterior Gateway Protocol*), ruteo **interdominio**: entre ASes. Busca **alcanzabilidad respetando políticas**. Ejemplo: **BGP**.
- **¿Por qué separarlos?**
  - Por **escala**: ningún router puede conocer el grafo de toda Internet.
  - Por **autonomía administrativa**: cada organización elige su protocolo interno y no quiere mostrar su red interna. Y entre ASes mandan los contratos y la plata, no el camino más corto.

### Distance-vector (vector de distancias)
**Idea**: cada nodo le cuenta **a sus vecinos** lo que sabe **de toda la red**: "a $X$ llego con costo 3, a $Y$ con costo 5…".

- Cada nodo mantiene una tabla con una entrada por destino: **(destino, costo, próximo salto)**.
- Al arrancar solo conoce el costo hasta sus vecinos directos. Todo lo demás está en $\infty$.
- Le manda su vector a cada vecino, como una lista de pares **⟨destino, costo⟩**. Lo hace periódicamente y también cuando cambia algo (**actualización gatillada**).
- Cuando recibe el vector de un vecino $v$, aplica **Bellman-Ford**:
$$D_x(y) = \min_{v \in \text{vecinos}(x)} \{\, c(x,v) + D_v(y) \,\}$$
  O sea: mi costo hasta $y$ es el mínimo, entre todos mis vecinos, de lo que me cuesta llegar a ese vecino más lo que el vecino dice que le cuesta llegar a $y$.
  - Si encuentra algo mejor, actualiza el costo y el next hop.
  - También acepta un cambio que viene **de su next hop actual** para ese destino, aunque sea peor: si mi camino pasa por ese vecino, lo que él dice manda.
- Cada actualización refresca las rutas. Si una ruta no se refresca durante un tiempo (**timeout**), se borra.
- Es **Bellman-Ford distribuido**: **ningún nodo tiene el grafo completo**. Cada uno hace un pedacito del cálculo, y entre todos convergen a los caminos mínimos. Por eso se dice que el **cálculo es distribuido**.
- **Pensalo así**: es guiarse **por lo que dicen los vecinos**. No tenés mapa; solo sabés lo que te dijo el de al lado ("a la plaza llego en 3 cuadras"), y le creés.

**Ejemplo**: una red en línea, A — B — C, con costo 1 en cada enlace.
- Al inicio, A sabe {A: 0, B: 1}, B sabe {A: 1, B: 0, C: 1} y C sabe {B: 1, C: 0}.
- A recibe el vector de B y calcula $D_A(C) = c(A,B) + D_B(C) = 1 + 1 = 2$, por B. C hace lo mismo para llegar a A. Con eso, la red convergió.

#### Caída de un enlace y conteo a infinito
- **Las buenas noticias viajan rápido**: si aparece un camino mejor, se propaga en tantas rondas como saltos haya.
- **Las malas noticias viajan lento**: si se cae un enlace, puede pasar el **conteo a infinito** (*count to infinity*).
- **Ejemplo** (A — B — C, costo 1): se cae el enlace A–B.
  1. B detecta la caída y pone $D_B(A) = \infty$.
  2. Pero **antes** de que B avise, le llega el vector viejo de C: "a A llego con 2". B no sabe que ese camino de C **pasa por él mismo**, así que piensa "por C llego con $1 + 2 = 3$".
  3. B le manda a C "a A llego con 3". Como B es el next hop de C hacia A, C actualiza: $1 + 3 = 4$.
  4. C le manda 4 a B, B pasa a 5, C a 6, y así siguen **contando hasta infinito**. Mientras tanto, los paquetes para A rebotan entre B y C.
- **La raíz del problema**: los nodos publican rutas que **aprendieron de otros**, sin decir por dónde pasan. Ninguno puede detectar que el camino que le ofrecen lo incluye a él.
- **Pensalo así**: el teléfono descompuesto. B le pregunta a C cómo llegar a A, y C le contesta "por vos", pero sin decírselo.

**Heurísticas para cortarlo**:
- **Definir un "infinito" chico**: en RIP, **16 = ∞**. El conteo igual pasa, pero termina rápido. A cambio, la red queda limitada a caminos de 15 saltos como máximo.
- **Split horizon**: **no le anuncio una ruta al vecino del que la aprendí**. C aprendió el camino a A por B, así que en lo que le manda a B no incluye a A, y B no puede creerse el camino viejo.
- **Split horizon con poison reverse**: en vez de omitirla, le anuncio esa ruta al vecino **con costo ∞** ("por mí no vayas a A"). Es más explícito, y la ruta mala se mata de entrada, sin esperar un timeout.
  - *(Ojo: el `Preguntas_de_Final_de_Redes.pdf`, en la 55, dice que se informa una "distancia negativa". Lo que se informa es **infinito**).*
- **Limitación**: estas dos técnicas solo arreglan **ciclos entre dos nodos**. Con ciclos de 3 nodos o más, el conteo a infinito puede seguir pasando, y ahí solo queda el tope de 16.
- Otras técnicas: **triggered updates** (avisar al toque, sin esperar al período) y **hold-down** (después de una caída, ignorar por un rato las rutas nuevas hacia ese destino).

#### RIP (Routing Information Protocol)
- Fue el primer IGP de uso masivo. Implementa **distance-vector** usando como métrica la **cantidad de saltos**: todos los enlaces cuestan 1.
- **16 = infinito**, así que solo sirve para **redes chicas** (de hasta 15 saltos de diámetro).
- Cada router manda su vector completo a sus vecinos **cada 30 s**. Si no escucha a un vecino durante **180 s**, da por caídas las rutas que pasaban por él. Usa split horizon con poison reverse y actualizaciones gatilladas.
- Viaja sobre **UDP** (puerto 520). **RIPv2** agrega la máscara de subred (CIDR) y autenticación.

### Link-state (estado de enlace)
**Idea**: es al revés que distance-vector. Cada nodo le cuenta **a toda la red** lo que sabe **de sus vecinos**: "estoy conectado a B con costo 2 y a C con costo 5". Con eso, **todos arman el mapa completo**, y cada uno calcula sus propios caminos.

1. Cada nodo **descubre a sus vecinos** (con mensajes Hello) y **mide el costo** de cada enlace.
2. Arma un **LSP** (*Link State Packet*) con esa información.
3. **Inunda** el LSP a **toda la red** (inundación confiable).
4. Con los LSPs de todos, cada nodo tiene **el grafo completo** y corre **Dijkstra** para calcular el camino mínimo a cada destino.

- Todos tienen **la misma información** y cada uno hace el cálculo completo **localmente**, con el grafo entero, como si fuera "el centro". Por eso se dice que el **cálculo es centralizado**, aunque la información esté distribuida.
- **Pensalo así**: en vez de guiarse por lo que dicen los vecinos, **cada uno tiene el mapa completo de la ciudad** (como un GPS), armado con lo que cada esquina informó sobre sus cuadras.

**Contenido del LSP**:
- el **ID del router** que lo creó;
- el **costo** del enlace a cada vecino directo;
- un **número de secuencia** (SEQNO);
- un **TTL**.

#### Inundación confiable (*reliable flooding*)
Cada router:
- Guarda **el LSP más reciente de cada nodo**.
- Cuando recibe un LSP de $X$:
  - si **no tenía** ninguno de $X$, o el nuevo tiene un **SEQNO mayor**, lo guarda y lo **reenvía por todas sus interfaces, menos por la que llegó**;
  - si el SEQNO es **menor o igual** al del que ya tiene, lo **descarta**, porque es información vieja o repetida.
- Confirma cada salto con un **ACK**, y retransmite si el ACK no llega. Por eso la inundación es **confiable**.
- **Decrementa el TTL** de los LSPs que tiene guardados y los descarta cuando llega a 0. Así desaparece la información de un router que murió.
- Genera un LSP nuevo **cuando cambia la topología**, y también periódicamente (cada mucho tiempo, del orden de horas), incrementando el SEQNO. Si se reinicia, arranca el SEQNO en 0.
- **¿Por qué se dice que es "confiable"?** (pregunta de final):
  - hay ACKs y retransmisiones en cada salto;
  - el **número de secuencia** evita procesar información vieja, y además **hace terminar la inundación**, porque un LSP que ya se vio no se reenvía;
  - el **TTL** evita que un LSP viva para siempre;
  - nadie le devuelve el LSP al que se lo mandó.

#### Dijkstra (ejemplo)
Grafo: A–B (costo 1), A–C (4), B–C (2), B–D (5), C–D (1). Calcular los caminos desde A.

| Paso | Ya confirmados | B | C | D |
|---|---|---|---|---|
| 0 | {A} | **1** (vía A) | 4 (vía A) | ∞ |
| 1 | {A, B} | — | **3** (vía B) | 6 (vía B) |
| 2 | {A, B, C} | — | — | **4** (vía C) |
| 3 | {A, B, C, D} | — | — | — |

- En cada paso se **confirma el nodo no confirmado de menor costo** (en negrita en la tabla) y se actualizan los costos de sus vecinos.
- Resultado: A→B cuesta 1, A→B→C cuesta 3 y A→B→C→D cuesta 4. Para la **tabla de forwarding** solo importa el **primer salto**: A manda por **B** todo lo que va a B, a C o a D.

**Ventajas de link-state**:
- **Converge rápido** y es **más estable**: responde enseguida a los cambios de topología.
- **No tiene conteo a infinito**, porque cada nodo publica solo **lo que sabe de primera mano** (sus propios enlaces), y no rutas que aprendió de otros.
- Como cada nodo tiene el grafo entero, puede calcular **varios caminos de igual costo** y hacer **balanceo de carga**.
- En régimen no genera tanto tráfico, porque los LSPs se mandan solo cuando hay cambios.

**Desventajas de link-state**:
- **Memoria**: cada router guarda un LSP por cada nodo de la red.
- **CPU**: cada router corre Dijkstra entero, que es $O(n^2)$ u $O(m \log n)$.
- Cada cambio de topología genera una inundación a toda la red.
- Por todo esto, escala mal en redes muy grandes, salvo que se dividan en **áreas** (ver OSPF).
- Mientras la red converge pueden aparecer **loops transitorios**, porque por un rato hay routers con mapas distintos. Se van solos cuando terminan de llegar los LSPs.

#### OSPF (Open Shortest Path First)
- Es el IGP más usado hoy. Usa **link-state** con **Dijkstra**. "Open" quiere decir que es un estándar abierto.
- **Mensajes**:
  - **Hello**: descubre a los vecinos y verifica que sigan vivos.
  - **Database Description**: resume qué información de estado de enlace tiene el emisor.
  - **Link State Request**: pide la información que le falta.
  - **Link State Update**: lleva los costos del emisor a sus vecinos.
  - **Link State ACK**: confirma que llegó la actualización.
- Va **directo sobre IP** (protocolo 89): no usa ni TCP ni UDP.
- **Extras** respecto del link-state básico:
  - **Todos los mensajes están autenticados**, así que un router no puede inyectar rutas falsas sin la clave.
  - Hace **balanceo de carga** entre caminos de igual costo.
  - Cada enlace tiene un costo configurable. En versiones viejas, además, se podían asignar costos distintos según el tipo de servicio (**QoS**).
- **OSPF jerárquico (áreas)**: el AS se divide en **áreas**, todas conectadas a un **área troncal** (*backbone*, el área 0). La inundación queda **dentro de cada área**, y hacia afuera solo se publica un **resumen** ("a estas redes se llega por mí").
  - Hay cuatro tipos de routers:
    - **internos**: dentro de un área;
    - **de borde de área**: conectan su área con el backbone y hacen el resumen;
    - **troncales**: están en el backbone;
    - **de borde de AS**: conectan con otros ASes y hablan BGP.
  - Así **escala**: cada router guarda el grafo detallado de su área nada más, y corre Dijkstra sobre un grafo chico.
  - El **costo** es que los routers no ven todo, así que el camino elegido entre áreas **puede no ser el óptimo**. Es el clásico **trade-off entre escalabilidad y optimalidad**.
- **¿Por qué OSPF tiene más complejidad computacional que RIP?** (pregunta de final): porque cada router de OSPF guarda **el grafo entero** y corre **Dijkstra** completo. En RIP, cada router guarda solo un vector, con una entrada por destino, y hace un mínimo sobre lo que le pasan sus vecinos.

### Distance-vector vs link-state
| | Distance-vector (RIP) | Link-state (OSPF) |
|---|---|---|
| **Qué cuenta cada nodo** | Lo que sabe de **toda la red** (la distancia a todos) | Lo que sabe de **sus enlaces** (el costo a sus vecinos) |
| **A quién se lo cuenta** | Solo a sus **vecinos** | A **toda la red** (inundación) |
| **Qué guarda cada nodo** | Un vector: destino, costo, next hop | El **grafo completo** (un LSP por nodo) |
| **Algoritmo** | Bellman-Ford **distribuido** | **Dijkstra** local (cálculo "centralizado" en cada nodo) |
| **Nodos** | Livianos y baratos ("bobos") | Necesitan más memoria y CPU |
| **Convergencia** | Lenta, con **conteo a infinito** | Rápida y más estable |
| **Tráfico** | El vector completo, periódicamente (mucho overhead) | LSPs solo cuando hay cambios (aunque cada uno inunda toda la red) |
| **Escala** | Peor (y RIP tiene un máximo de 15 saltos) | Mejor, sobre todo con áreas |

- **¿Cuál aguanta mejor a un router que miente o anda mal?** En link-state, un router que publica un costo falso solo afecta **su propio enlace**, porque cada nodo calcula sus caminos por su cuenta. En distance-vector, un router que anuncia "llego a todos con costo 0" **se propaga** a toda la red y atrae todo el tráfico, porque cada nodo usa lo que calcularon los otros.

### Ruteo externo: BGP
- RIP y OSPF corren **dentro** de un AS. Entre ASes, que pueden usar IGPs distintos, hace falta un protocolo común. El EGP que se usa hoy es **BGP** (*Border Gateway Protocol*, versión 4).
- **Tiene otro objetivo**: no busca el camino **más corto**, sino que el destino sea **alcanzable** respetando las **políticas** de cada AS (comerciales, contractuales, de seguridad o de gobierno). Por ejemplo: "no dejo pasar tráfico de mi competidor por mi red", o "prefiero mandar por el proveedor más barato aunque haya más saltos".
- **Qué se anuncia**: **prefijos** IP (rangos de direcciones) que se pueden alcanzar a través de cada AS, junto con el **camino de ASes** por el que se llega (el **AS-PATH**). No se anuncia nada de la red **interna** de cada AS; solo cosas como "a 200.10.0.0/16 se llega por los ASes 7 → 3 → 12".
- Es **path-vector**: como distance-vector, pero en lugar de anunciar solo la distancia, anuncia **el camino completo de ASes**. Así evitar loops es trivial: si un AS ve **su propio número** en el AS-PATH de un anuncio, lo descarta. Es la solución al conteo a infinito, porque ahora sí se sabe si el camino pasa por uno.
- Cada AS **elige** cuál de las rutas que le ofrecen va a usar, y **decide si se la re-anuncia** a otros y a quiénes. Ahí es donde se aplican las políticas.
- Los routers de borde (*BGP speakers*) hablan entre sí sobre **TCP** (puerto 179). Hay sesiones **eBGP** (entre ASes distintos) e **iBGP** (para distribuir lo aprendido dentro del propio AS).
- **Tipos de AS**:
  - **Stub**: tiene una sola salida, como una empresa chica. Ni siquiera necesita BGP: le alcanza con una ruta por defecto.
  - **Multihomed**: tiene varias salidas, pero no deja pasar tráfico ajeno.
  - **De tránsito**: lleva tráfico entre otros ASes, como los grandes carriers, que cobran por eso.
- **Pensalo así**: los IGPs son el GPS dentro de una ciudad, que busca el camino más corto. BGP es la **diplomacia entre países**: cada uno decide por qué fronteras deja pasar y con quién tiene acuerdos, aunque ese no sea el camino más corto.

#### NAPs / IXPs
- Un **NAP** (*Network Access Point*), también llamado **IXP** (*Internet eXchange Point*), es un lugar físico donde muchos ASes se conectan entre sí para **intercambiar tráfico directamente** (*peering*), en general sin cobrarse, en vez de pagarle a un proveedor de tránsito.
- Bajan los **costos** de interconexión y **mejoran la calidad**: hay menos saltos y menos latencia. Por ejemplo, el tráfico entre dos ISPs argentinos no tiene que ir y volver de Miami. En Argentina están los NAPs de **CABASE**.
- Entre los routers que se conectan en el IXP corre BGP.

### Ideas clave para el final
- **Forwarding** (por paquete, local, rápido) ≠ **routing** (arma las tablas, es global y corre de fondo).
- Se usa una jerarquía para escalar: **dentro** de un AS se optimiza (IGP: RIP, OSPF), y **entre** ASes se busca alcanzabilidad con políticas (EGP: BGP). Dentro de OSPF se repite la misma idea con las **áreas**.
- **Distance-vector**: cada nodo les cuenta a sus vecinos todo lo que sabe. Es Bellman-Ford distribuido y es liviano, pero converge lento y tiene **conteo a infinito**. Los parches (16 = ∞, split horizon, poison reverse) solo arreglan ciclos de 2 nodos.
- **Link-state**: cada nodo le cuenta a todos lo que sabe de sus vecinos. Usa inundación confiable (ACK, SEQNO, TTL) y Dijkstra local. Es más pesado y más estable, y no tiene conteo a infinito.
- **BGP** es **path-vector**: anuncia el camino de ASes entero, y así evita loops fijándose si su propio AS ya está en el camino.

**Guía rápida de las preguntas de práctica de ruteo** (`Preguntas_de_Final_de_Redes.pdf`):

| # | Pregunta | Dónde está |
|---|---|---|
| 50 | Link-state: ventajas y desventajas | Link-state |
| 51 | Distance-vector: ventajas y desventajas | Distance-vector + tabla comparativa |
| 52–53 | Escalabilidad de link-state y de OSPF | OSPF jerárquico (áreas) |
| 54 | Convergencia de DV y conteo a infinito | Caída de un enlace y conteo a infinito |
| 55 | Soluciones al conteo a infinito en LS y en DV | LS no lo tiene (cada nodo publica solo sus enlaces); en DV: 16 = ∞, split horizon y poison reverse |
| 56 | Inundación confiable | Inundación confiable |
| 68 | Por qué OSPF es más costoso que RIP | OSPF |
| 70 | Ejercicio de ruteo | Ejemplos de Bellman-Ford y de Dijkstra |
| 75 | Ruteo externo | BGP |

Del `Preguntas_Redes_Final.pdf`: la **8** (RIP vs OSPF, inundación confiable, y el cálculo "centralizado" de LS vs el "distribuido" de DV).

## 7. Nivel de Red: IP

### Qué problema resuelve
- La capa 2 conecta nodos **de una misma red** (un enlace, una LAN). La capa 3 conecta **redes entre sí** (*internetworking*) para llegar de un host a cualquier otro host del mundo.
- Al interconectar redes aparecen dos problemas:
  - **Heterogeneidad**: cada red usa su tecnología (Ethernet, Wi-Fi, PPP, fibra…), con su formato de frame, su direccionamiento y su MTU. El paquete tiene que poder cruzarlas todas.
  - **Escalabilidad**: con millones de nodos hay que (a) encontrar caminos eficientes (**ruteo**, cap. 6) y (b) darle a cada nodo un identificador que sirva para encontrarlo (**direccionamiento**).
- La respuesta de Internet es **IP**: un único formato de paquete y de dirección que corre **sobre cualquier capa 2**, y sobre el que corre **cualquier transporte y cualquier aplicación**. Es la "cintura" del **reloj de arena**:
```
   HTTP   SMTP   DNS   SSH  ...     ← muchas aplicaciones
          TCP       UDP
                IP                  ← un solo protocolo de red
   Ethernet   Wi-Fi   PPP   fibra   ← muchas tecnologías
```
- El ruteo (cap. 6) arma las tablas. Este capítulo trata del **forwarding** (qué hace el router con cada paquete) y del formato de los paquetes y de las direcciones.
- El PDF fuente usa "switch" en sentido genérico: cualquier equipo que conmuta paquetes de un puerto de entrada a uno de salida. En IP ese equipo es el **router**.

### Dos formas de conmutar paquetes: datagramas vs circuitos virtuales (pregunta 47)
**Datagramas (sin conexión)**: es el modelo de IP. Analogía: **el correo postal**. Cada carta lleva la dirección completa y cada oficina decide por dónde mandarla.
- No hay una fase previa. El host manda cuando quiere, **sin esperar ningún RTT** y sin saber si el destino está prendido o si la red puede entregar.
- **Cada paquete es independiente** y lleva la dirección completa del destino (header "pesado").
- Los paquetes de un mismo mensaje pueden ir **por caminos distintos**, así que pueden llegar **desordenados**.
- Si se cae un enlace o un router, el ruteo encuentra otro camino y los paquetes siguientes lo esquivan: es **tolerante a fallas**.
- Los routers **no guardan estado** de cada comunicación, por eso **no se pueden reservar recursos** (no hay garantías).

**Circuitos virtuales (orientado a conexión)**: X.25, Frame Relay, ATM (y la idea vuelve con MPLS). Analogía: **una llamada telefónica**. Primero se marca y se establece la llamada, y después se habla.
- Hay una **fase de establecimiento** (y otra de cierre) en la que no viajan datos del usuario. Hay que esperar **1 RTT** antes de mandar el primer byte.
- El pedido de conexión lleva la dirección completa del destino, y cada switch del camino anota una entrada en su **tabla de VC**:

  | Puerto de entrada | VCI de entrada | Puerto de salida | VCI de salida |
  |---|---|---|---|
  | 1 | 5 | 3 | 11 |

- A partir de ahí, cada paquete lleva **solo el VCI**, un número chico (header liviano). El VCI **solo tiene sentido en cada enlace**: cada switch lo reemplaza por el de salida (*label swapping*). Por eso no hace falta que sea único en toda la red.
- **Todos los paquetes siguen el mismo camino**, así que llegan **en orden**.
- Como la red sabe qué conexiones pasan por cada switch, **puede reservar recursos** (buffers, ancho de banda) y rechazar conexiones nuevas si no hay lugar (**control de admisión**). Eso permite dar **QoS**.
- Si se cae un switch o un enlace del camino, **se cae la conexión** y hay que restablecerla.
- Hay dos tipos. **PVC** (permanente): lo configura el administrador y queda armado. **SVC** (por solicitud): se arma con señalización cuando A quiere hablar con B, y se desarma al terminar.

| | Datagramas | Circuitos virtuales |
|---|---|---|
| Inicio | Inmediato | Esperar 1 RTT (establecimiento) |
| Header de cada paquete | Pesado (dirección completa) | Liviano (VCI) |
| Camino | Cada paquete el suyo | Todos el mismo |
| Orden de llegada | Puede llegar desordenado | En orden |
| Estado en la red | Ninguno | Una entrada por conexión en cada switch |
| Si se cae un nodo | Se re-rutea | Se cae la conexión |
| Reserva de recursos / QoS | No | Sí |
| Ejemplos | IP | X.25, Frame Relay, ATM, MPLS |

**Pregunta de final (61)**: *"En conmutación de paquetes cada paquete lleva bits de control y de dirección (overhead); en conmutación de circuitos solo lleva un ID de circuito, así que no hay overhead". ¿Dónde está el error?*
- El overhead **no desaparece, cambia de lugar**:
  1. Hay que **establecer y liberar** el circuito: son mensajes de señalización entre emisor, receptor y cada switch, más 1 RTT de espera antes de mandar datos.
  2. Cada switch guarda **estado** (tablas) por cada conexión.
  3. El VCI **también es un header**: más chico, pero no nulo.
  4. En la conmutación de circuitos "real" (TDM), los recursos reservados **se desperdician** cuando no se manda nada (los silencios).
- Conviene cuando la conexión dura mucho y manda mucho. Con tráfico corto y en ráfagas, el setup cuesta más de lo que ahorra.

**Pregunta de final (71 a 73)**: *¿qué aportó cada modelo y cuál se usa hoy?*
- Los circuitos virtuales aportaron QoS, orden y headers chicos. Los datagramas aportaron robustez, simpleza, arranque sin setup y mejor aprovechamiento del enlace con tráfico en ráfagas (multiplexación estadística, cap. 3).
- Ganó **IP (datagramas)**. La conexión se movió **a los extremos**: TCP es orientado a conexión, pero **no es un circuito virtual**, porque los routers no se enteran de que existe (cap. 8). Dentro de los ISP, MPLS recupera ideas de los circuitos virtuales.
- **Tráfico telefónico vs HTTP**: la voz es un flujo **constante** (64 kbps), largo, predecible y sensible al delay y al jitter: encaja con circuitos y reserva de recursos. HTTP va **en ráfagas** (pedido y respuesta cortos), necesita todos los bytes pero tolera el delay: encaja con datagramas y multiplexación estadística.
- *(La respuesta del PDF de preguntas dice que la red telefónica funciona "por circuito virtual". Ojo: la telefonía clásica usa conmutación de circuitos **real** (TDM), no virtual).*

### Modelo de servicio de IP: best-effort (pregunta 48)
- IP es **sin conexión** (datagramas) y **best-effort** ("mejor esfuerzo"): la red intenta entregar, pero **no garantiza nada**. Los paquetes pueden **perderse, llegar desordenados, duplicados o corruptos**, y no hay cota para el delay.
- Lo que falte (confiabilidad, orden, control de flujo) lo resuelve **transporte** (TCP) en los extremos. Es el **argumento end-to-end**: la red del medio se mantiene simple y rápida, y la inteligencia queda en los hosts.
- **QoS vs best-effort**: QoS es que la red **garantice** algo (un ancho de banda mínimo, un delay o un jitter acotado, poca pérdida). Best-effort es "hago lo que puedo", sin promesas.

**¿Cómo se hace QoS sobre IP?** (pregunta 58)
- El header IP trae un byte que antes se llamaba **ToS** (*Type of Service*) y hoy se llama **DiffServ/ECN**: 6 bits de **DSCP** (clase de servicio) y 2 bits de **ECN** (aviso de congestión, cap. 8).
- **DiffServ** (servicios diferenciados): en el borde de la red se **marca** cada paquete con una clase (por ejemplo, *Expedited Forwarding* para VoIP, y *best-effort* por defecto). Cada router trata distinto a cada clase: colas con prioridad, distinta probabilidad de descarte. **Escala**, porque los routers manejan **clases** y no conexiones. No es una garantía dura: es prioridad.
- **IntServ + RSVP** (servicios integrados): cada flujo **reserva** recursos en todos los routers del camino, como un circuito virtual. Da garantías reales, pero **no escala** (cada router del núcleo guarda estado por flujo). Casi no se usa en Internet.
- *(La respuesta del PDF dice que el campo ToS "garantiza una transmisión en tiempo acotado". Ojo: marcar un paquete no garantiza nada por sí solo. Depende de que los routers del camino respeten la marca, y entre distintos ISP en general no lo hacen).*

### El header IPv4
- Mide normalmente **20 bytes**, y hasta **60** con opciones. Lo leen **todos los routers del camino**.
```
 0       4       8               16    19                      31
+-------+-------+---------------+-------------------------------+
|Versión|  HLen |  DiffServ/ECN |         Longitud total        |
+-------+-------+---------------+-----+-------------------------+
|         Identificación        |Flags|   Offset del fragmento  |
+---------------+---------------+-----+-------------------------+
|      TTL      |   Protocolo   |      Checksum del header      |
+---------------+---------------+-------------------------------+
|                     Dirección IP de origen                    |
+---------------------------------------------------------------+
|                    Dirección IP de destino                    |
+---------------------------------------------------------------+
|               Opciones (si hay, hasta 40 bytes)               |
+---------------------------------------------------------------+
|                             Datos                             |
+---------------------------------------------------------------+
```

| Campo | Bits | Para qué |
|---|---|---|
| Versión | 4 | 4 (o 6) |
| HLen | 4 | Largo del header en **palabras de 32 bits**: de 5 (20 bytes) a 15 (60 bytes) |
| DiffServ/ECN | 8 | Clase de servicio (QoS) y marca de congestión. Antes, *ToS* |
| Longitud total | 16 | Header + datos, **en bytes**. Máximo 65.535 |
| Identificación, Flags, Offset | 16 + 3 + 13 | Fragmentación (ver más abajo) |
| TTL | 8 | Cada router le **resta 1**. Si llega a 0, descarta el paquete y avisa con ICMP |
| Protocolo | 8 | A quién entregarle los datos arriba: **1 = ICMP, 6 = TCP, 17 = UDP**, 89 = OSPF |
| Checksum | 16 | **Solo del header** |
| Origen / Destino | 32 c/u | Direcciones IP |
| Opciones | 0–320 | Casi no se usan |

- **TTL**. *Pregunta de final (67): ¿qué pasa con los paquetes que no llegan nunca?* Si hay un **loop de ruteo** (por ejemplo, durante un conteo a infinito, cap. 6), un paquete podría dar vueltas para siempre. El TTL es su **fecha de vencimiento**: cada salto le resta 1, y en 0 se descarta (y el router le manda al origen un ICMP *Time Exceeded*). Los valores iniciales típicos son 64 o 128. Se llama *time to live* porque al principio se medía en segundos, pero en la práctica cuenta **saltos**.
- El campo **Protocolo** es el demultiplexor hacia arriba, igual que el EtherType de Ethernet lo es hacia IP.

**Control de errores en capa 3** (preguntas 49 y 60):
- Se usa el **checksum de Internet**: se suman las palabras de 16 bits del header en **complemento a 1** y se manda el complemento del resultado. El receptor suma todo (checksum incluido) y tiene que darle todo unos.
- Cubre **solo el header**. Los datos ya los protege transporte, de punta a punta, y así el router trabaja menos. Lo que importa en esta capa es no entregar un paquete en la dirección equivocada por un bit dado vuelta.
- **Se recalcula en cada salto**, porque el router cambia el TTL (y otros campos, si fragmenta).
- Si el checksum no da, el paquete se **descarta en silencio**. IP **no retransmite ni corrige**: es best-effort. Lo único que hace, para algunos problemas (TTL vencido, destino inalcanzable), es **avisar** con ICMP.

### Fragmentación y MTU (pregunta 57)
- Cada tecnología de capa 2 tiene un **MTU** (*Maximum Transmission Unit*): el payload máximo de un frame. **En Ethernet es de 1500 bytes**. Un datagrama IP puede medir hasta 65.535 bytes, y en el camino puede cruzar redes con MTU distintos.
- **Fragmentación**: si un router tiene que reenviar un datagrama más grande que el MTU del enlace de salida, lo **corta en pedazos**. Cada fragmento es un **datagrama IP completo**, con su propio header (una copia del original con algunos campos cambiados).
- **Reensamblado**: lo hace **solo el host de destino**, nunca los routers intermedios. Los fragmentos pueden ir por caminos distintos (nada garantiza que pasen todos por el mismo router), y reensamblar en el medio obligaría a los routers a guardar estado y buffers.
- Analogía: una **mudanza**. Si a mitad de camino te toca un camión más chico, repartís la carga en varios, numerás las cajas y las desarmás recién en la casa nueva.

**Campos del header que intervienen**:
- **Identificación** (16 bits): es la misma en todos los fragmentos de un datagrama, para saber cuáles van juntos.
- **Flags** (3 bits): uno reservado, **DF** (*Don't Fragment*, "no me fragmentes") y **MF** (*More Fragments*: vale 1 en todos los fragmentos menos en el último).
- **Offset** (13 bits): en qué posición del datagrama original van los datos del fragmento, **en unidades de 8 bytes**. Por eso los datos de cada fragmento (salvo el último) tienen que medir un **múltiplo de 8**.

**Qué cambia y qué no al fragmentar**:

| Cambia en cada fragmento | Se copia igual del original |
|---|---|
| **Longitud total** (la del fragmento) | **Identificación** |
| **MF** (1 salvo en el último) | Origen y destino |
| **Offset** | Protocolo, versión, DF |
| **Checksum** (porque cambió el header) | TTL (que se sigue decrementando como siempre) |

**Ejemplo**: un datagrama de **4000 bytes** (20 de header + 3980 de datos) tiene que salir por Ethernet (MTU 1500).
- Cada fragmento lleva como mucho $1500 - 20 = 1480$ bytes de datos, que es múltiplo de 8 ($1480 = 185 \times 8$).

| Fragmento | Datos | Longitud total | Offset | MF |
|---|---|---|---|---|
| 1 | bytes 0–1479 (1480) | 1500 | 0 | 1 |
| 2 | bytes 1480–2959 (1480) | 1500 | 1480 / 8 = **185** | 1 |
| 3 | bytes 2960–3979 (1020) | 1040 | 2960 / 8 = **370** | 0 |

- Ojo: el header se repite en cada fragmento. Se mandan 3 × 20 bytes de header en lugar de 20.

**Problemas, y cómo se evitan**:
- Si se pierde **un solo fragmento**, se pierde **el datagrama entero**. El destino espera un rato, descarta lo que tenía (y manda un ICMP *reassembly time exceeded*), y transporte tiene que **retransmitir todo**. IP no recupera fragmentos.
- Por eso hoy se trata de **no fragmentar**. TCP elige un **MSS** que entre en el MTU (cap. 8) y se usa **Path MTU Discovery**: el origen manda con **DF = 1**; si algún router no puede pasar el paquete sin fragmentarlo, lo descarta y responde con un ICMP *Fragmentation Needed* que trae su MTU, y el origen achica los paquetes.
- En **IPv6 los routers nunca fragmentan**.
- *(El PDF fuente dice que los campos son "MF, Más Fragmentos, y DF, Desplazamiento del Fragmento". Ojo: **DF es Don't Fragment**; el desplazamiento es el campo **Offset**. Y la respuesta del PDF de preguntas dice que "el resto de los campos se mantienen iguales", pero también cambian la longitud total y el checksum).*

### Direcciones IPv4
- Son de **32 bits** y se escriben en **notación decimal con puntos**: 4 números de 0 a 255 (por ejemplo, `192.168.1.10`).
- Hay **una por interfaz**, no por equipo: un router con 3 interfaces tiene 3 IPs.
- Son **globalmente únicas** (las públicas) y **jerárquicas**: una parte identifica la **red** y otra el **host** dentro de esa red.
- **¿Por qué jerárquicas?** Porque los routers solo miran la **parte de red** para decidir. Con una entrada por red (y no por host), Internet puede escalar. Analogía: el correo de otro país mira solo "Argentina", el correo argentino mira "Buenos Aires", y recién el cartero del barrio mira la calle y el número.
- **IP vs MAC**: la **MAC** es como el **DNI**. Identifica al equipo, pero no dice dónde está (es plana). La **IP** es como la **dirección postal**: dice dónde estás, y si te mudás de red, cambia.

#### Direccionamiento con clases (*classful*, 1981)
El largo de la parte de red lo definían **los primeros bits** de la dirección:

| Clase | Primeros bits | 1er octeto | Bits de red / host | Cantidad de redes | Hosts por red |
|---|---|---|---|---|---|
| **A** | `0` | 1–126 | 8 / 24 | 126 | $2^{24}-2 \approx$ 16,7 millones |
| **B** | `10` | 128–191 | 16 / 16 | $2^{14}$ = 16.384 | $2^{16}-2$ = 65.534 |
| **C** | `110` | 192–223 | 24 / 8 | $2^{21} \approx$ 2 millones | $2^{8}-2$ = 254 |
| D | `1110` | 224–239 | — | multicast | — |
| E | `1111` | 240–255 | — | reservada | — |

(El 0 y el 127 como primer octeto están reservados).
- **Problemas**:
  - **Rigidez y desperdicio**: una empresa con 2000 hosts no entra en una clase C (254) y tiene que pedir una B (65.534). Se desperdician unas 63.000 direcciones.
  - **Agotamiento** del espacio de direcciones (sobre todo de las B).
  - **Crecimiento de las tablas** de ruteo: cada red es una entrada más en cada router.
- Las soluciones llegaron en este orden: **subredes** (1985), **CIDR** (1993), **direcciones privadas + NAT**, e **IPv6**.

#### Máscara de red (pregunta 65)
- Dice **cuántos bits son de red**: son 32 bits con **unos en la parte de red** y ceros en la de host.
- Tiene dos notaciones: decimal con puntos (`255.255.255.0`) o **prefijo** (`/24`, la cantidad de unos).
- **Red = IP AND máscara**.
- Ejemplo con `192.168.10.77/26`:
  - La máscara /26 es `255.255.255.192` (último octeto `11000000`).
  - El último octeto de la IP es 77 = `01001101`. Haciendo AND con `11000000` queda `01000000` = 64.
  - **Red**: `192.168.10.64`. **Broadcast**: `192.168.10.127`. **Hosts**: de `.65` a `.126`, o sea $2^6 - 2 = 62$ hosts.
- Atajo: con /26 los bloques van de a $2^{32-26} = 64$ (.0, .64, .128, .192). El .77 cae en el bloque que arranca en .64.
- *(El PDF fuente dice que `255.255.255.0` "dedica 28 bits a direccionar redes y 4 a los hosts". Ojo, es un error: `255.255.255.0` es **/24**, con 24 bits de red y **8 de host**. El otro ejemplo, `255.224.0.0` = /11, está bien).*

#### Direcciones especiales
- En cada red, la **primera** dirección (host todo en 0) **identifica a la red**, y la **última** (host todo en 1) es el **broadcast** de esa red. Ninguna de las dos se le puede asignar a un host, por eso **hosts = $2^{h} - 2$** ($h$ = bits de host).
  - Ejemplo: en `40.40.25.0/24`, la red es `40.40.25.0`, el broadcast es `40.40.25.255`, y se pueden asignar de `.1` a `.254`.
- `127.0.0.0/8` (normalmente `127.0.0.1`): **loopback**, la propia máquina. El paquete nunca sale a la red.
- `0.0.0.0`: "esta máquina, todavía sin dirección" (la usa un host al pedir IP por DHCP). Como **ruta**, `0.0.0.0/0` es la **ruta por defecto**.
- `255.255.255.255`: **broadcast limitado** a la red local (ningún router lo reenvía).
- `169.254.0.0/16`: **link-local**, la dirección que se autoasigna un host cuando no le responde ningún servidor DHCP.

**Pregunta de final (62)**: *¿tiene sentido el nivel 3 a nivel local?* Sí:
- Las aplicaciones usan **sockets IP** siempre. El mismo programa funciona igual contra un servidor de la LAN, uno de Internet o la propia máquina (**loopback**; por ejemplo, una base de datos en `127.0.0.1`).
- Sirve para **dividir una LAN grande en subredes**: menos broadcast, más seguridad y filtrado en el router.
- Ojo: dentro de una misma LAN, la entrega física la hace la capa 2 (ARP + MAC). IP aporta el direccionamiento uniforme.

#### Asignación: manual o por DHCP
- **Manual** (estática): se configuran a mano la IP, la máscara, el **default gateway** (router por defecto) y el servidor DNS. Es lo típico en servidores y routers.
- **DHCP** (*Dynamic Host Configuration Protocol*): un servidor asigna la dirección automáticamente. Corre sobre **UDP** (puertos 67 y 68). Tiene 4 pasos (**DORA**):
  1. **Discover**: el host, que todavía no tiene IP, manda un **broadcast** desde `0.0.0.0` a `255.255.255.255`: "¿hay algún servidor DHCP?".
  2. **Offer**: un servidor le ofrece una IP.
  3. **Request**: el host la pide formalmente. Lo hace en broadcast, para que los otros servidores sepan que no eligió las suyas.
  4. **Ack**: el servidor confirma.
- Además de la IP, entrega la **máscara, el gateway, el DNS** y el tiempo de **alquiler** (*lease*): la IP se presta por un tiempo y hay que renovarla. Así se reciclan las direcciones de los equipos que se van.
- Como el Discover es un broadcast, no cruza routers. Si el servidor está en otra subred, se usa un **relay agent** en el router.

#### Direcciones privadas (RFC 1918)
| Rango | Prefijo |
|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

- Cualquier organización las puede usar internamente como quiera, con la condición de que **nunca aparezcan en Internet** (los routers de Internet no las rutean). Muchas redes usan las mismas.
- Sirven para equipos que no necesitan Internet (impresoras, sensores, redes internas) y para **paliar la escasez de IPv4**: con **NAT** (ver más abajo), muchos equipos privados salen a Internet con una sola IP pública.

### Forwarding: cómo decide un host y cómo decide un router
**Un host**, al mandar un paquete:
1. Calcula `IP destino AND mi máscara` y lo compara con `mi IP AND mi máscara`.
2. Si da lo mismo, el destino está **en mi misma red** y la entrega es directa: busca con ARP la MAC **del destino** y le manda el frame.
3. Si no, se lo manda a su **default gateway** (el router por defecto): busca con ARP la MAC **del router**.
- En los dos casos, **la IP destino del paquete es la del destino final**. Lo que cambia es la **MAC destino del frame** (ver "¿quién habla con quién?" en el cap. 1).

**Un router** tiene una **tabla de forwarding** con entradas `<red destino, máscara, next hop, interfaz>`.
- Si la red destino está **directamente conectada**, le entrega el paquete al host. Si no, lo reenvía al **next hop** (otro router).
- Puede haber **varias entradas que coincidan** (la ruta por defecto, `0.0.0.0/0`, coincide con cualquier destino). Se usa **longest prefix match**: gana la entrada con la **máscara más larga**, o sea la más específica.
- Analogía: si un cartel dice "Córdoba: ruta 9" y otro dice "Córdoba centro: salida 3", seguís el más específico.

**Ejemplo**:

| Red destino | Next hop | Interfaz |
|---|---|---|
| `200.40.0.0/16` | `10.0.0.2` | eth1 |
| `200.40.1.0/24` | `10.0.0.3` | eth1 |
| `192.168.1.0/24` | directa | eth0 |
| `0.0.0.0/0` | `10.0.0.1` | eth1 |

- Destino `200.40.1.1`: coinciden /16, /24 y /0. Gana la **/24** → `10.0.0.3`.
- Destino `200.40.7.9`: coinciden /16 y /0 → `10.0.0.2`.
- Destino `192.168.1.50`: es una red directamente conectada → entrega directa por eth0.
- Destino `8.8.8.8`: solo coincide la **ruta por defecto** → `10.0.0.1`.

### Subredes, VLSM y CIDR
#### Subredes (*subnetting*, pregunta 65)
- Se toman **bits de la parte de host** para numerar **subredes** dentro de la red de una organización. Desde afuera se sigue viendo **una sola red** (una sola entrada en las tablas de Internet); adentro, los routers usan una máscara más larga.
- Con $s$ bits prestados hay $2^s$ subredes, de $2^{h-s} - 2$ hosts cada una.
- **Ejemplo**: dividir `200.10.20.0/24` en 4 subredes. Hacen falta 2 bits prestados, así que queda **/26**:

| Subred | Hosts | Broadcast |
|---|---|---|
| `200.10.20.0/26` | .1 – .62 | .63 |
| `200.10.20.64/26` | .65 – .126 | .127 |
| `200.10.20.128/26` | .129 – .190 | .191 |
| `200.10.20.192/26` | .193 – .254 | .255 |

- **Para qué sirven**:
  - **Reducir el tráfico broadcast**: cada subred es un dominio de broadcast aparte, porque el router no lo propaga.
  - Conectar sedes remotas con routers y enlaces punto a punto.
  - **Seguridad**: separar redes y filtrar en el router (por ejemplo, una DMZ).
  - En un ISP, separar las redes de servicios, de clientes y del backbone.

#### VLSM (máscaras de largo variable)
- Son subredes de **distinto tamaño** dentro de la misma red, cada una con la máscara que necesita. **No se pueden solapar**, porque habría direcciones duplicadas.
- **Ejemplo**: con `200.10.20.0/24` hacen falta una LAN de 100 hosts, una de 50, una de 20 y 2 enlaces punto a punto. Se asignan **de la más grande a la más chica**, así cada bloque queda alineado y no se pisan:

| Necesidad | Prefijo | Hosts útiles | Bloque |
|---|---|---|---|
| 100 hosts | /25 | 126 | `200.10.20.0/25` (.0 – .127) |
| 50 hosts | /26 | 62 | `200.10.20.128/26` (.128 – .191) |
| 20 hosts | /27 | 30 | `200.10.20.192/27` (.192 – .223) |
| Enlace p2p | /30 | 2 | `200.10.20.224/30` |
| Enlace p2p | /30 | 2 | `200.10.20.228/30` |

- Sobra de `.232` a `.255` para crecer. Con subredes de tamaño fijo (/25) solo habrían entrado 2.

#### CIDR (*Classless Inter-Domain Routing*, 1993)
- **Se eliminan las clases**: un bloque puede tener **cualquier prefijo** (`/21`, `/19`…).
- Se asigna lo que hace falta: la empresa de 2000 hosts recibe un **/21** ($2^{11} - 2 = 2046$ hosts) en lugar de una clase B entera.
- **Agregación de rutas** (*supernetting*): los bloques contiguos se anuncian como uno solo. Por ejemplo, un ISP con 4 clientes en `200.10.0.0/24`, `200.10.1.0/24`, `200.10.2.0/24` y `200.10.3.0/24` le anuncia al resto de Internet **una sola ruta**: `200.10.0.0/22`.
- El objetivo es frenar el **crecimiento de las tablas** de ruteo y el **agotamiento** de IPv4. Por esto existe el **longest prefix match**: si uno de esos clientes se va a otro ISP, el ISP nuevo anuncia la ruta más específica (/24), y esa gana sobre la agregada (/22).

### NAT (Network Address Translation)
- **Problema**: las direcciones privadas no pueden salir a Internet, y no hay IPv4 públicas para todos los equipos.
- **NAT**: el router de borde **reescribe la IP de origen** privada por una IP **pública** cuando el paquete sale, y hace la traducción inversa en las respuestas.
- En la práctica se usa **NAPT** o **PAT** (NAT con puertos, el que tiene cualquier router hogareño): también **reescribe el puerto** de origen. Así, **muchos equipos comparten una sola IP pública** y se distinguen por el puerto. El router guarda una **tabla de traducción**:

| Interna (IP:puerto) | Externa (IP:puerto) |
|---|---|
| `192.168.0.10:51000` | `181.1.2.3:40001` |
| `192.168.0.11:51000` | `181.1.2.3:40002` |

  Cuando llega una respuesta a `181.1.2.3:40002`, el router la busca en la tabla y se la manda a `192.168.0.11:51000`.
- Analogía: el **conmutador de una empresa**. Desde afuera hay un solo número de teléfono, y adentro cada uno tiene su interno.
- **Consecuencias**:
  - Ahorra muchísimas IPv4: es lo que estiró la vida de IPv4.
  - Desde afuera **no se puede iniciar una conexión** hacia un equipo interno (no hay entrada en la tabla), salvo que se configure *port forwarding*. Da algo de protección, pero **rompe el modelo end-to-end**.
  - El router **mete mano en capa 4** (los puertos) siendo un equipo de capa 3, y eso viola el modelo de capas. Encima tiene que **recalcular el checksum de TCP/UDP**, porque ese checksum incluye las direcciones IP (pseudoheader, cap. 8).

**Pregunta de final (69)**: *¿cómo accede a Internet una PC por Wi-Fi? ¿El router usa NAT?*
- En una casa típica, la "caja" del ISP es **varias cosas en una**: un **AP** (capa 2: hace de puente entre Wi-Fi y Ethernet), un **switch**, un **servidor DHCP** y un **router con NAT**.
  1. La PC se asocia al AP (802.11, cap. 5) y pide IP por **DHCP**. Recibe una IP **privada** (por ejemplo `192.168.0.10`), la máscara, el gateway (`192.168.0.1`, el router) y el DNS.
  2. Para salir a Internet, le manda el paquete al gateway (antes, ARP por la MAC del router).
  3. El router hace **NAPT**: reemplaza `192.168.0.10:puerto` por **su IP pública** y otro puerto, y lo manda al ISP.
- Si el router **no tiene IP pública** (el ISP le da una privada, algo típico en redes móviles: **CGNAT**, rango `100.64.0.0/10`), el ISP hace **otro NAT** más adelante. Hay **doble NAT**.
- Si la PC tuviera IP pública, no haría falta NAT: el router solo rutea.
- **El AP solo no hace NAT**, porque es un equipo de capa 2. El NAT lo hace la parte de **router**, que en una casa viene en la misma caja.

### ARP (Address Resolution Protocol)
- **Problema**: IP dice **a qué host** hay que llegar, pero para mandar el frame por la LAN hace falta la **MAC** del próximo salto. ARP traduce **IP → MAC dentro de la red local**.
- **Funcionamiento**:
  1. Cada host tiene una **caché ARP** con pares `<IP, MAC>` que vencen a los pocos minutos.
  2. Si la IP buscada no está, manda un **ARP Request en broadcast** (MAC destino `ff:ff:ff:ff:ff:ff`): "¿quién tiene `192.168.0.20`? Avisale a `192.168.0.10`, MAC `aa:aa:…`".
  3. Lo reciben todos, pero **solo responde el dueño** de esa IP, con un **ARP Reply unicast** que trae su MAC.
  4. El que preguntó la guarda en su caché. El que respondió también aprende la MAC del que preguntó, que venía en el pedido.
- Analogía: **gritar en la oficina** "¿quién es Juan?" y que solo Juan levante la mano.
- **Solo funciona dentro de la LAN** (el broadcast no cruza routers). Si el destino está en otra red, se hace ARP por la MAC del **gateway**, no del destino.
- **ARP gratuito**: un host anuncia su propio par IP/MAC sin que nadie le pregunte. Se hace al prender, para detectar IPs duplicadas o actualizar cachés.
- **No tiene autenticación**: cualquiera puede responder "esa IP soy yo". Eso permite el **ARP spoofing**: un atacante se hace pasar por el gateway y queda en el medio de la comunicación.

**Pregunta de final (59)**: *describir ARP. ¿Por qué se considera de nivel 3 y no de 2?*
- Se lo suele llamar **"capa 2.5"**, porque está en el medio.
- Es "de capa 3" porque **existe para servir a IP**: trabaja con **direcciones IP**, y su único propósito es que IP pueda usar la capa 2. Sin IP no tendría sentido.
- Pero **no viaja dentro de IP**: va directo en un frame Ethernet (con EtherType `0x0806`, distinto del de IP, `0x0800`), y su alcance es la LAN, como en capa 2.
- *(La respuesta del PDF dice que es de capa 3 "porque administra paquetes IP". Ojo: ARP no transporta paquetes IP, maneja **direcciones** IP. También dice que todos los que escuchan el broadcast actualizan su tabla. Según el estándar, el destino agrega al emisor, y el resto solo **actualiza** la entrada si ya la tenía).*

### ICMP (Internet Control Message Protocol)
- Es un protocolo **auxiliar de IP** para **mensajes de error y de control**. Lo usan routers y hosts para avisar que algo salió mal con un datagrama.
- Viaja **dentro de IP** (Protocolo = 1), pero se lo considera **parte de la capa de red**.
- Los mensajes más importantes:

| Mensaje | Tipo | Cuándo |
|---|---|---|
| **Echo Request / Echo Reply** | 8 / 0 | `ping`: "¿estás vivo?" |
| **Destination Unreachable** | 3 | No hay ruta a la red o al host, el puerto está cerrado (*port unreachable*), o hay que fragmentar y el paquete tiene DF = 1 (*fragmentation needed*) |
| **Time Exceeded** | 11 | El TTL llegó a 0 en un router, o venció el tiempo de reensamblado de fragmentos |
| **Redirect** | 5 | El router le avisa al host que hay un gateway mejor para ese destino |
| Source Quench | 4 | "Bajá la velocidad" (congestión). **Obsoleto** |

- **Nunca se manda un error ICMP sobre otro error ICMP**: si no, un error podría desatar una avalancha de mensajes.
- **ping**: manda un *Echo Request*, espera el *Echo Reply* y mide el **RTT**.
- **traceroute** aprovecha el TTL:
  1. Manda un paquete con **TTL = 1**. El primer router lo descarta y responde *Time Exceeded*: así se conoce su IP y el RTT hasta él.
  2. Después manda con **TTL = 2**, 3, … y va descubriendo cada router del camino.
  3. Termina cuando responde el destino. En Linux manda UDP a un puerto alto y el destino responde *Port Unreachable*; en Windows usa *Echo Request*.

### Multicast (breve, pregunta 66)
- **Unicast** es a uno; **broadcast**, a todos los de la red; **multicast**, a un **grupo** de interesados. Ejemplo: TV en vivo para muchos suscriptores, sin que el origen mande una copia para cada uno.
- Se usan direcciones de **clase D** (`224.0.0.0/4`): cada una identifica a un **grupo**.
- Con **IGMP**, los hosts le avisan a su router local a qué grupos quieren suscribirse.
- Los routers arman **árboles de distribución**, para que cada paquete se copie solo donde el camino se bifurca. Protocolos: **DVMRP** (sobre distance-vector, con *reverse path broadcast/multicast*), **MOSPF** (sobre link-state) y **PIM**, que no depende del ruteo unicast (en modo *sparse* usa un router central de encuentro, el *rendezvous point*). El detalle es tema de ruteo (cap. 6).

### MPLS (breve, pregunta 74)
- **Multiprotocol Label Switching** lleva la idea de los **circuitos virtuales** a las redes IP de los ISP.
- Cuando un paquete IP entra a la red MPLS, el router de borde le pega una **etiqueta** corta (20 bits) entre el header de capa 2 y el de IP. Por eso también se lo llama "capa 2.5". Los routers del medio reenvían **mirando solo la etiqueta** (una búsqueda exacta en una tabla, como con el VCI), la cambian en cada salto y no miran la IP.
- Usos:
  - **Ingeniería de tráfico**: mandar el tráfico por caminos elegidos, que no tienen por qué ser los más cortos.
  - **VPNs** entre las sedes de un cliente.
  - Llevar tráfico IP sobre equipos que no hablan IP (por ejemplo, switches ATM).
- La ventaja histórica de velocidad hoy pesa poco, porque los routers ya hacen el longest prefix match por hardware.

### IPv6 (breve)
*(No está en el PDF fuente. Lo básico, por las dudas)*:
- Direcciones de **128 bits**, escritas en hexadecimal (`2001:db8::1`). Resuelve el agotamiento de IPv4 sin necesidad de NAT.
- **Header fijo de 40 bytes**, más simple: **sin checksum** (ya lo hacen la capa 2 y transporte), **sin fragmentación en los routers** (solo fragmenta el origen, usando Path MTU Discovery) y con las opciones en *headers de extensión*. El TTL pasa a llamarse *Hop Limit*.
- **No hay broadcast** (se usa multicast). **ARP se reemplaza por NDP** (*Neighbor Discovery*, sobre ICMPv6). Los hosts se pueden **autoconfigurar** sin DHCP (SLAAC).

### Ideas clave para el final
- **IP = datagramas + best-effort**: simple, robusto y escalable, pero sin garantías. Lo que falta lo ponen los extremos (TCP). Los circuitos virtuales dan orden, QoS y headers livianos, a cambio de un setup, estado en la red y fragilidad ante caídas.
- **Header**: TTL (contra los loops), Protocolo (demultiplexa hacia transporte), checksum **solo del header** (se recalcula en cada salto) y los campos de fragmentación (Identificación, DF/MF, Offset en unidades de 8 bytes).
- **Fragmentación**: la hace el router cuando el datagrama supera el MTU de salida, y **reensambla solo el destino**. Perder un fragmento es perder el datagrama entero. Hoy se evita con el MSS y con Path MTU Discovery.
- **Direcciones**: red + host, **máscara** (red = IP AND máscara), hosts = $2^h - 2$. Evolución: clases → subredes → VLSM → **CIDR** (agregación + longest prefix match). Direcciones privadas + **NAT**.
- **Forwarding**: el host decide con la máscara si entrega directo o al gateway; el router usa **longest prefix match**. La IP destino no cambia en el camino; la MAC cambia en cada salto (ARP).
- **ARP** traduce IP → MAC en la LAN ("capa 2.5"). **ICMP** reporta errores y sirve para diagnóstico (ping, traceroute).

**Guía rápida de las preguntas de práctica de IP** (`Preguntas_de_Final_de_Redes.pdf`; las de ruteo, 50–56, 68, 70 y 75, son del cap. 6):

| # | Pregunta | Dónde está |
|---|---|---|
| 47 | Estrategias de transmisión en nivel 3 | Datagramas vs circuitos virtuales |
| 48 | QoS vs best-effort | Modelo de servicio de IP |
| 49, 60 | Control de errores y checksum en nivel 3 | Header IPv4 → Control de errores en capa 3 |
| 57 | Fragmentación y MTU | Fragmentación (ojo: DF = *Don't Fragment*; también cambian la longitud y el checksum) |
| 58 | QoS en IP | Modelo de servicio → DiffServ / IntServ |
| 59 | ARP, ¿por qué nivel 3? | ARP ("capa 2.5") |
| 61 | Error en el razonamiento sobre el overhead | Datagramas vs circuitos virtuales (el overhead cambia de lugar) |
| 62 | Nivel 3 a nivel local | Direcciones especiales (loopback, subredes) |
| 63 | Control de congestión en nivel 3 | Cap. 8 → Congestión → Del lado de los routers |
| 64 | Red de paquetes orientada a conexión | Circuitos virtuales: X.25, Frame Relay, ATM, MPLS |
| 65 | Máscara y subnetting | Máscara de red + Subredes |
| 66 | Multicast | Multicast (breve), y el detalle en el cap. 6 |
| 67 | Paquetes que no llegan nunca | TTL |
| 69 | PC por Wi-Fi, ¿NAT? | NAT |
| 71–73 | Conexión vs datagramas, beneficios, telefonía vs HTTP | Datagramas vs circuitos virtuales |
| 74 | MPLS | MPLS (breve) |

Del `Preguntas_Redes_Final.pdf`: la **7** en su parte de IP (los routers separan dominios de broadcast → Subredes; NAT para conectar LANs con IPs privadas) y la **16** en su parte de nivel 3 (Header IPv4 → Control de errores en capa 3, TTL e ICMP).

## 8. Nivel de Transporte

> No está en el PDF fuente (trae solo el índice de este capítulo, sin las páginas). Sigue ese índice y las preguntas de práctica, y está reconstruido de la bibliografía (Peterson & Davie, Kurose & Ross) y de las RFC de TCP, con correcciones a las respuestas de los PDFs donde hacía falta.

### Qué hace esta capa
- IP lleva paquetes **de host a host** y sin garantías. Pero los que se comunican son **procesos** (el navegador, el servidor web), y muchas veces necesitan más que best-effort.
- Transporte es la **primera capa end-to-end** (cap. 1): la implementan **solo los hosts**. Para los routers, el segmento es carga útil opaca.
- Lo que una aplicación querría, contra lo que da IP:

| La aplicación quiere | IP da |
|---|---|
| Hablar con un **proceso**, no con un host | Entrega a un host |
| Que lleguen **todos** los datos | Puede perder paquetes |
| Que lleguen **en orden** y **sin duplicados** | Puede desordenar y duplicar |
| Mandar mensajes de **cualquier tamaño** | Un tamaño limitado (MTU) |
| No ahogar al receptor (**control de flujo**) | Nada |
| No ahogar a la red (**control de congestión**) | Nada |

- Los dos protocolos de Internet cubren distinto:
  - **UDP** agrega lo mínimo: **puertos** (para llegar al proceso) y un **checksum**. Nada más.
  - **TCP** agrega todo: conexión, confiabilidad, orden, control de flujo y control de congestión.
- Analogía: IP lleva la carta hasta **el edificio** (el host), y el **puerto** es el **número de departamento** (el proceso). UDP es una **carta simple**; TCP es una **carta certificada, numerada y con acuse de recibo**.

### Puertos y multiplexación (preguntas 77 y 91)
- Un **puerto** es un número de **16 bits** (de 0 a 65535) que identifica un **punto de comunicación de un proceso** dentro de un host. Es una abstracción del sistema operativo: el proceso abre un **socket** asociado a un puerto.
- Rangos:
  - **0–1023, bien conocidos** (servicios estándar): HTTP 80, HTTPS 443, DNS 53, SMTP 25, SSH 22.
  - **1024–49151, registrados**.
  - **49152–65535, efímeros**: el sistema operativo los elige para el lado **cliente** de una conexión.
- **Multiplexación** (en el emisor): muchos procesos mandan datos por la misma IP, y transporte le agrega a cada segmento el puerto de origen y el de destino. **Demultiplexación** (en el receptor): con el puerto, le entrega cada segmento al proceso que corresponde.
- Cada protocolo demultiplexa distinto:
  - **UDP**: solo por **`<IP destino, puerto destino>`**. Un único socket recibe los datagramas de todos los clientes.
  - **TCP**: por la **4-tupla `<IP origen, puerto origen, IP destino, puerto destino>`**. Cada conexión es un socket distinto. Así, un servidor web atiende a miles de clientes **en el mismo puerto 443**: cada conexión se distingue por la IP y el puerto del cliente.
- Ejemplo: abrís dos pestañas de la misma página. Las dos conexiones van a `servidor:443`, pero salen de puertos distintos (`51000` y `51001`). Son dos 4-tuplas distintas, o sea dos conexiones distintas.
- *(La respuesta del PDF de preguntas dice que se asigna "un puerto por proceso". Ojo: un proceso puede abrir muchos sockets, y en TCP muchas conexiones comparten el mismo puerto local).*

### UDP: User Datagram Protocol (preguntas 76 y 79)
- Es **sin conexión y no confiable**: a IP le agrega solo la **demultiplexación por puertos** y un **checksum**. Si un datagrama se pierde, se duplica o llega desordenado, UDP no hace nada.
- Está **orientado a mensajes**: cada envío de la aplicación es un datagrama, y del otro lado se lee entero. Respeta los límites de los mensajes, a diferencia de TCP.
- **Header de 8 bytes**:
```
 0                               16                            31
+-------------------------------+-------------------------------+
|        Puerto de origen       |       Puerto de destino       |
+-------------------------------+-------------------------------+
|            Longitud           |            Checksum           |
+-------------------------------+-------------------------------+
|                             Datos                             |
+---------------------------------------------------------------+
```
  - **Longitud**: header + datos, en bytes.
  - **Checksum**: cubre el header, los datos y un **pseudoheader** con datos de IP (ver más abajo). En IPv4 es **opcional** (si vale 0, no se calculó); en IPv6 es obligatorio.
- **¿Para qué se usa, si no garantiza nada?**
  - **No hay handshake**: no hay que esperar 1 RTT para empezar. Es ideal para **pedido y respuesta cortos**: **DNS**, **DHCP**, SNMP.
  - **Tiempo real** (VoIP, videollamadas, juegos online): un paquete que llega tarde no sirve, así que es mejor perderlo que esperar a que se retransmita. TCP frenaría todo hasta recuperar el que falta.
  - El **header es chico** y el servidor **no guarda estado** por cliente, así que escala a muchísimos clientes.
  - **Multicast y broadcast** solo se pueden hacer con UDP (TCP es punto a punto).
  - La aplicación puede implementar **su propia confiabilidad**, a medida. Ejemplo: **QUIC**, la base de HTTP/3, corre sobre UDP y hace confiabilidad y control de congestión por su cuenta.
- **En contra**: no tiene control de congestión, así que no se "porta bien" con la red (ver Equidad).

### El checksum de Internet y el pseudoheader (preguntas 80 y 95)
- Es el **mismo algoritmo que en IP**: suma de palabras de 16 bits en complemento a 1, complementada. Es **barato de calcular por software** (lo hace el sistema operativo), pero **débil**: por ejemplo, no detecta si dos palabras se intercambian de lugar.
- **Contra el CRC** de capa 2 (cap. 4): el CRC se hace por hardware y detecta muchos más errores (todas las ráfagas de hasta 32 bits). Lo que aporta el checksum de transporte es que es **de extremo a extremo**: atrapa errores que ocurren **adentro de un router** (en su memoria), donde ningún CRC de enlace mira.
- **Particularidad de TCP y UDP: el pseudoheader**. El checksum se calcula sobre el segmento **y además** sobre un pseudoheader que no se transmite: **IP de origen, IP de destino, protocolo y longitud** del segmento.
```
 0               8               16                            31
+---------------------------------------------------------------+
|                          IP de origen                         |
+---------------------------------------------------------------+
|                         IP de destino                         |
+---------------+---------------+-------------------------------+
|     ceros     |   Protocolo   |     Longitud del segmento     |
+---------------+---------------+-------------------------------+
```
- **¿Para qué?** Para verificar que el segmento llegó **al host correcto y al protocolo correcto**. Si un error en el header IP lo desvió a otro host, el checksum de transporte no da.
- **Costo**: transporte depende de campos de IP, lo que viola el modelo de capas. Por eso NAT, que cambia la IP, tiene que **recalcular también el checksum de TCP y UDP** (cap. 7).

### TCP: conceptos generales (pregunta 76)
- **Orientado a conexión**: antes de mandar datos se establece la conexión (*3-way handshake*), y al final se libera. Pero la conexión **existe solo en los dos hosts**: los routers no se enteran. No es un circuito virtual.
- **Confiable**: entrega **todos los bytes, en orden, sin duplicados y sin errores**. Para eso usa números de secuencia, ACKs, checksum, timeouts y retransmisiones.
- **Full-duplex**: los dos lados mandan y reciben a la vez. Cada sentido tiene sus propios números de secuencia.
- **Flujo de bytes** (*byte stream*): la aplicación escribe bytes y del otro lado se leen bytes. TCP **no respeta los límites de los mensajes**: tres escrituras de 100 bytes pueden llegar como un solo bloque de 300, o al revés. Si la aplicación necesita mensajes, los delimita ella (por ejemplo, HTTP usa `Content-Length`).
- TCP decide cuándo mandar un **segmento**: cuando juntó **MSS** bytes, cuando la aplicación pide **push**, o cuando vence un timer.
- Tiene **control de flujo** (no ahogar al receptor) y **control de congestión** (no ahogar a la red).
- **Punto a punto**: una conexión es entre exactamente dos extremos. TCP no hace multicast.

### MSS: Maximum Segment Size (pregunta 88)
- Es el máximo de **datos** (sin contar headers) que lleva un segmento TCP. Se elige para que el segmento **entre en un frame sin fragmentarse**:
$$MSS = MTU - \text{header IP} - \text{header TCP} = 1500 - 20 - 20 = 1460 \text{ bytes (Ethernet)}$$
- Cada lado **anuncia su MSS** en una opción del **SYN** (cuánto está dispuesto a recibir), y se usa el menor.
- Pero el MTU que importa es el **más chico de todo el camino**, y el host no lo conoce. Para eso está **Path MTU Discovery**: se manda con **DF = 1**; si un router no puede pasar el paquete, responde con un ICMP *Fragmentation Needed* que trae su MTU, y TCP achica el MSS (cap. 7).
- *(La respuesta del PDF incluye la "Receiver Window" entre las cosas que definen el MSS. Ojo: la ventana del receptor limita **cuántos** bytes puede haber en vuelo, no el **tamaño de cada segmento**).*

### El segmento TCP
- El header mide **20 bytes** más las opciones (hasta 60 en total):
```
 0       4       8               16                            31
+-------------------------------+-------------------------------+
|        Puerto de origen       |       Puerto de destino       |
+-------------------------------+-------------------------------+
|                      Número de secuencia                      |
+---------------------------------------------------------------+
|                         Número de ACK                         |
+-------+-------+---------------+-------------------------------+
|  HLen |  res. |     Flags     |            Ventana            |
+-------+-------+---------------+-------------------------------+
|            Checksum           |        Puntero urgente        |
+-------------------------------+-------------------------------+
|               Opciones (si hay, hasta 40 bytes)               |
+---------------------------------------------------------------+
|                             Datos                             |
+---------------------------------------------------------------+
```

| Campo | Para qué |
|---|---|
| Puertos | Multiplexación (qué proceso en cada extremo) |
| **Número de secuencia** | El número del **primer byte de datos** de este segmento |
| **Número de ACK** | El **próximo byte que espero** recibir (ACK acumulativo: "me llegó todo hasta acá") |
| HLen | Largo del header en palabras de 32 bits (varía por las opciones) |
| **Flags** | `SYN` (abrir conexión), `ACK` (el número de ACK es válido), `FIN` (no mando más), `RST` (abortar o rechazar una conexión), `PSH` (entregar ya a la aplicación), `URG` (hay datos urgentes). Además, `ECE` y `CWR` para ECN |
| **Ventana** | Cuántos bytes más puede aceptar el receptor (**control de flujo**) |
| Checksum | Header + datos + pseudoheader |
| Puntero urgente | Dónde terminan los datos urgentes (si `URG` = 1) |
| Opciones | MSS, *window scale*, SACK, *timestamps* (se negocian en el SYN) |

- **Puntero urgente** (pregunta 83): con `URG` = 1, es un **desplazamiento a partir del número de secuencia** que marca hasta dónde llegan los datos **urgentes**. La idea era poder mandar algo "fuera de banda" (por ejemplo, un Ctrl+C en una sesión remota) sin esperar a que se lean los datos anteriores. Casi no se usa.
- **`RST`** aborta una conexión sin el cierre ordenado. Es lo que responde un host cuando le llega un SYN a un puerto donde no escucha nadie.

### Números de secuencia (pregunta 82)
- **Cuentan bytes, no segmentos**. El número de secuencia de un segmento es el de su **primer byte**, y el ACK es el número del **próximo byte esperado**.
- **Ejemplo** (el ISN de A es 1000):
  - A manda `SYN, seq=1000`. El SYN **ocupa un número**, para que se lo pueda confirmar.
  - Primer segmento de datos: `seq=1001`, con 500 bytes. B responde `ACK=1501`.
  - Segundo: `seq=1501`, 500 bytes. B responde `ACK=2001`.
  - Si se pierde el de `seq=1501` y llega el siguiente (`seq=2001`), B vuelve a mandar **`ACK=1501`**. Es un **ACK duplicado**: "sigo esperando el 1501".

```mermaid
sequenceDiagram
    participant A as Host A (ISN = 1000)
    participant B as Host B (ISN = 5000)

    Note over A,B: 3-way handshake
    A->>B: 1. SYN, seq=1000 (SYN consume 1 número)
    B-->>A: 2. SYN+ACK, seq=5000, ack=1001
    A->>B: 3. ACK, seq=1001, ack=5001 (ACK puro consume 0)

    Note over A,B: Transferencia de datos (A sigue en seq=1001)
    A->>B: seq=1001 · 500 B (bytes 1001–1500)
    B-->>A: ACK=1501 (próximo byte esperado)

    alt Caso normal
        A->>B: seq=1501 · 500 B (bytes 1501–2000)
        B-->>A: ACK=2001
    else Se pierde seq=1501
        A-xB: seq=1501 · 500 B (se pierde)
        A->>B: seq=2001 · 500 B (bytes 2001–2500)
        Note right of B: Hueco en 1501–2000
        B-->>A: ACK=1501 (ACK duplicado — sigo esperando el 1501)
    end
```
- **ISN** (*Initial Sequence Number*): **cada lado elige el suyo** y lo manda en su SYN, y el otro lo confirma con `ACK = ISN + 1`. Hay dos numeraciones independientes, una por sentido.
- **¿Por qué no arrancar en 0?**
  1. Para no confundir segmentos viejos de una **conexión anterior con la misma 4-tupla**, que todavía anden dando vueltas por la red, con los de la conexión nueva.
  2. Por **seguridad**: si el ISN fuera predecible, un atacante podría meter segmentos falsos en una conexión ajena. Por eso hoy es aleatorio.
- El número es de **32 bits** y **da la vuelta** cada 4 GB. A 10 Gbps eso pasa en unos 3,4 segundos, menos de lo que un segmento viejo puede sobrevivir en la red. Para distinguirlos se usa la opción **timestamps** (PAWS).
- *(La respuesta del PDF dice que "con el último ACK se acuerda el SeqNum". Ojo: cada lado **elige** su ISN y lo manda en su SYN; el ACK solo confirma que el otro lo recibió).*

### Establecimiento de la conexión: 3-way handshake (pregunta 78)
```
     Cliente                                     Servidor
     CLOSED                                       LISTEN
        │ ── SYN, seq=x ───────────────────────────► │
    SYN_SENT                                     SYN_RCVD
        │ ◄────────────── SYN+ACK, seq=y, ack=x+1 ── │
   ESTABLISHED
        │ ── ACK, seq=x+1, ack=y+1 ────────────────► │
                                                ESTABLISHED
```
- **¿Por qué 3 mensajes y no 2?** Cada lado tiene que **anunciar su ISN** y **saber que el otro lo recibió**. Con 2 mensajes, el servidor no sabría si el cliente recibió su ISN. Además, el tercer paso protege contra **SYN viejos duplicados**: si al cliente le llega un SYN+ACK que no corresponde a nada que haya pedido, responde `RST`, y el servidor no se queda con una conexión fantasma.
- En el SYN se negocian las **opciones** (MSS, window scale, SACK).
- También está previsto el **open simultáneo**: los dos lados mandan SYN a la vez.

**Ataque SYN flood** (pregunta 96; pregunta 15 del PDF 2), la vulnerabilidad del handshake:
- El atacante manda **miles de SYN** con IPs de origen falsas y nunca completa el handshake. Por cada uno, el servidor reserva memoria para una conexión **semiabierta** (en `SYN_RCVD`), hasta que se le llena la cola y **rechaza a los clientes legítimos** (es un DoS).
- Defensa: **SYN cookies** (el servidor no guarda estado hasta recibir un ACK válido). El detalle está en el cap. 10, Ataques típicos.
- *(La respuesta del PDF menciona otro ataque, "inflando el CW". Lo que existe es un **receptor tramposo** que manda ACKs de más, por ejemplo partiendo un ACK en muchos o confirmando datos que todavía no recibió. Así el emisor agranda su ventana de congestión más rápido de lo que debería y satura la red).*

### Cierre de la conexión (pregunta 78; pregunta 10 del PDF 2)
- **Cada sentido se cierra por separado** (*half-close*). `FIN` quiere decir "**yo** no mando más datos", pero el que lo mandó **sigue recibiendo**.
```
        A                                            B
   ESTABLISHED                                  ESTABLISHED
        │ ── FIN, seq=u ───────────────────────────► │
   FIN_WAIT_1                                   CLOSE_WAIT
        │ ◄───────────────────────── ACK, ack=u+1 ── │
   FIN_WAIT_2       (B todavía puede mandar datos)   │
        │ ◄─────────────────────────── FIN, seq=v ── │
    TIME_WAIT                                    LAST_ACK
        │ ── ACK, ack=v+1 ─────────────────────────► │
 (espera 2·MSL)                                   CLOSED
     CLOSED
```
- Son **4 segmentos**. Si B no tiene más nada que mandar, el ACK y el FIN de B pueden ir juntos, y quedan 3.
- **TIME_WAIT**: el que cierra primero **espera 2·MSL** (*Maximum Segment Lifetime*, típicamente entre 1 y 2 minutos) antes de liberar la conexión. Por dos motivos:
  1. Si su último ACK se perdió, B va a reenviar el FIN, y A tiene que seguir ahí para volver a confirmarlo.
  2. Así los segmentos viejos de esta conexión mueren antes de que se pueda reusar la misma 4-tupla.

**El problema de los dos ejércitos** (planteado en el cap. 4): no hay protocolo que garantice un acuerdo sobre un canal que pierde mensajes, porque el último mensaje siempre se puede perder. Aplicado al cierre:
- **TCP no lo resuelve, lo acota**: reintenta el FIN una cantidad limitada de veces, y cuando vencen los timers (como TIME_WAIT), cada lado cierra igual. Equivocarse cuesta poco: como mucho queda estado colgado hasta que vence un timer, o hasta que un `RST` lo limpia.

### Máquina de estados (resumida)
- **Cliente** (abre activamente): `CLOSED` → manda SYN → `SYN_SENT` → recibe SYN+ACK y manda ACK → `ESTABLISHED`.
- **Servidor** (abre pasivamente): `CLOSED` → `LISTEN` → recibe SYN y manda SYN+ACK → `SYN_RCVD` → recibe ACK → `ESTABLISHED`.
- **El que cierra primero**: `ESTABLISHED` → manda FIN → `FIN_WAIT_1` → recibe ACK → `FIN_WAIT_2` → recibe FIN y manda ACK → `TIME_WAIT` → (pasan 2·MSL) → `CLOSED`.
- **El que cierra después**: `ESTABLISHED` → recibe FIN y manda ACK → `CLOSE_WAIT` → (la aplicación cierra) manda FIN → `LAST_ACK` → recibe ACK → `CLOSED`.
- Si los dos mandan FIN a la vez: `FIN_WAIT_1` → `CLOSING` → `TIME_WAIT`.

### Ventana deslizante en TCP
- Es la misma idea del **sliding window** de capa 2 (cap. 4): tener varios segmentos "en vuelo" sin esperar el ACK de cada uno, para aprovechar el canal. Las diferencias:
  - Cuenta **bytes**, no frames.
  - El tamaño de la ventana **no es fijo**: lo **anuncia el receptor** en cada ACK (control de flujo) y lo **limita la congestión** (`cwnd`).
  - El ACK es **acumulativo**: "recibí todo hasta el byte N−1".
  - El timeout es **adaptativo** (se estima el RTT).
- **En el emisor**, los bytes del buffer se dividen así:
```
   confirmados  │ enviados, sin ACK │ se pueden mandar │ todavía no
  ██████████████│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒│░░░░░░░░░░░░░░░░░░│ . . . . .
                ↑                   ↑                  ↑
         LastByteAcked        LastByteSent      LastByteAcked + ventana
                └───────────── ventana ────────────────┘
```
- **En el receptor**, los segmentos que llegan fuera de orden **se guardan** (si entran en la ventana), pero el ACK sigue marcando el primer hueco. Cuando llega lo que faltaba, el ACK salta hasta el final de lo recibido.
- **Retransmisión**: por **timeout**, o por **fast retransmit** al recibir 3 ACKs duplicados (ver Congestión). Con la opción **SACK**, el receptor además avisa qué bloques recibió después del hueco, y el emisor retransmite solo lo que falta.

### Control de flujo (preguntas 90 y 97)
- **Objetivo**: que el emisor **no llene el buffer del receptor**, que puede ser lento para leer. Ojo: **no es lo mismo que el control de congestión**, que se ocupa de no llenar **la red**.
- En cada segmento, el receptor anuncia cuánto lugar libre le queda:
$$\text{AdvertisedWindow} = \text{MaxRcvBuffer} - \big((\text{NextByteExpected} - 1) - \text{LastByteRead}\big)$$
- Y el emisor no puede tener en vuelo más que eso:
$$\text{EffectiveWindow} = \text{AdvertisedWindow} - (\text{LastByteSent} - \text{LastByteAcked})$$
- Si la aplicación receptora no lee, la ventana llega a **0** y el emisor **se frena**.
  - Problema: cuando el receptor libera lugar, el ACK que lo avisa se puede perder, y los ACKs sin datos no se retransmiten. Los dos lados se quedarían esperando para siempre. Solución: con la ventana en 0, el emisor manda cada tanto un **segmento de 1 byte** para preguntar (*zero window probe*).
- **Síndrome de la ventana tonta** (*silly window syndrome*): si el receptor anuncia ventanas chiquitas (libera de a pocos bytes), el emisor manda segmentos chiquitos, con 40 bytes de header para 1 de datos.
  - Solución del lado del receptor: no anunciar una ventana nueva hasta poder abrir al menos un MSS (o la mitad del buffer).
  - Solución del lado del emisor, el **algoritmo de Nagle**: si hay datos sin confirmar, juntar lo que escribe la aplicación hasta completar un MSS o hasta que llegue el ACK. Es malo para aplicaciones interactivas (SSH, juegos), que lo desactivan (`TCP_NODELAY`).
- **Extender la ventana**: el campo Ventana es de **16 bits**, así que llega como mucho a **64 KB**. Con mucho ancho de banda y mucho RTT no alcanza (ver Performance). La opción **Window Scale**, que se negocia en el SYN, multiplica la ventana por $2^k$ con $k \le 14$: hasta **1 GB**.

**Pregunta de final (90)**: *si ya hay control de flujo en capa 2, ¿para qué hace falta otro en capa 4? ¿Por qué es más difícil?*
- El de capa 2 es **por enlace**: protege el buffer del **nodo de al lado**, no el de la **aplicación** del otro extremo. Nadie en el medio sabe a qué velocidad lee el proceso receptor.
- **Es más difícil en capa 4** porque:
  - El **RTT es variable y desconocido** (en un enlace es fijo).
  - Los segmentos se pueden **reordenar y demorar mucho** en la red.
  - El receptor reparte su memoria entre **muchas conexiones**, y la ventana cambia según cuánto lee la aplicación: tiene que ser **dinámica** y anunciarse todo el tiempo.
  - Aparece un segundo cuello de botella que no es el receptor, **la red**. Por eso hace falta además **control de congestión**.

### Retransmisión y timeout (pregunta 89)
- En un enlace, el RTT es casi fijo y el timeout también. En Internet, el RTT **varía muchísimo** (por la distancia, por las colas), así que hay que **estimarlo**. Si el timeout es muy corto, se retransmite de más (y eso agrava la congestión). Si es muy largo, se tarda mucho en reaccionar a una pérdida.
- **Algoritmo original**: un promedio exponencial de las mediciones de RTT (*SampleRTT*):
$$\text{EstimatedRTT} = \alpha \cdot \text{EstimatedRTT} + (1-\alpha)\cdot\text{SampleRTT} \qquad (\alpha \approx 0.8\text{–}0.9)$$
$$\text{TimeOut} = 2 \cdot \text{EstimatedRTT}$$
- **Karn/Partridge**: si un segmento se retransmitió y llega un ACK, no se puede saber si es del original o de la retransmisión. Entonces **no se mide el RTT de los segmentos retransmitidos**. Además, con cada retransmisión **se duplica el timeout** (*backoff* exponencial), porque probablemente haya congestión.
- **Jacobson/Karels** (el que se usa hoy, RFC 6298): tiene en cuenta también **cuánto varía** el RTT. Con $R$ = la nueva medición:
$$\text{RTTVAR} = \tfrac{3}{4}\,\text{RTTVAR} + \tfrac{1}{4}\,|\text{SRTT} - R|$$
$$\text{SRTT} = \tfrac{7}{8}\,\text{SRTT} + \tfrac{1}{8}\,R$$
$$\text{RTO} = \text{SRTT} + 4 \cdot \text{RTTVAR}$$
  Si el RTT es estable, el timeout queda cerca del RTT; si varía mucho, se deja más margen.
- **Ejemplo**: SRTT = 100 ms y RTTVAR = 10 ms (RTO = 140 ms). Llega una medición de 120 ms:
  - RTTVAR = 0,75 · 10 + 0,25 · |100 − 120| = 7,5 + 5 = 12,5 ms
  - SRTT = 0,875 · 100 + 0,125 · 120 = 102,5 ms
  - RTO = 102,5 + 4 · 12,5 = **152,5 ms**
- El promedio exponencial funciona como un **filtro pasabajos**: suaviza el ruido de las mediciones (ver Teoría de control).
- *(La respuesta del PDF dice que Karn propone "no procesar ACKs repetidos". Lo que no se hace es medir el RTT de los segmentos **retransmitidos**).*

### Congestión
#### Qué es y por qué pasa
- Hay **congestión** cuando lo que se le pide a un recurso de la red (un enlace, el buffer de un router) **supera su capacidad**. Las colas crecen, el delay sube y, cuando el buffer se llena, **se descartan paquetes**.
- Es la contracara de la **multiplexación estadística** (cap. 3): nadie reserva nada, así que si muchos mandan a la vez por el mismo enlace, no hay lugar para todos. Causas típicas: un **cuello de botella** (varios enlaces rápidos que desembocan en uno lento), **ráfagas** de tráfico, routers lentos.
- **Más buffer no lo arregla**. Con buffers enormes los paquetes no se pierden, pero esperan tanto que los timers vencen y se retransmiten igual, y las copias ocupan más lugar todavía. El exceso de buffer en los routers tiene nombre: *bufferbloat*.
- **Colapso por congestión** (1986): las retransmisiones llenaron la red y el throughput útil cayó casi a cero (un enlace pasó de 32 kbps a 40 bps). De ahí salió el control de congestión de TCP (Jacobson, 1988).
- **Control de flujo ≠ control de congestión**. El de flujo evita ahogar **al receptor**: es un problema entre las dos puntas. El de congestión evita ahogar **a la red**: es un problema de todos los que comparten los enlaces.

#### Throughput y delay en función de la carga (pregunta 18 del PDF 2)
```
 Throughput                              Delay
     │       codo                            │              │
     │      .----.                           │              │
     │     /      \  precipicio              │             /
     │    /        \                         │            /
     │   /          \                        │          _/
     │  /            '----  colapso          │       __/
     │ /                                     │ _____/
     └──────────────────────── carga         └──────────────────── carga
             ↑                                              ↑
         capacidad                                      capacidad
```
- **Con poca carga**, todo lo que entra sale: el throughput crece con la carga y el delay es bajo.
- **Cerca de la capacidad (el codo, *knee*)**, el throughput se aplana porque el enlace ya está casi lleno, y las colas empiezan a crecer: el **delay sube rápido** (en teoría de colas crece como $1/(1-\rho)$, con $\rho$ = carga/capacidad).
- **Pasada la capacidad (el precipicio, *cliff*)**, los buffers se llenan, se pierden paquetes y hay retransmisiones. Además, los paquetes que se descartan después de usar varios enlaces desperdician esos recursos. **El throughput cae**.
- La **potencia** (throughput / delay) es **máxima en el codo**, que es el punto de operación ideal. **Evitar la congestión** (*avoidance*) es operar cerca del codo; **controlar la congestión** es salir del precipicio cuando ya se cayó.

#### Cómo se ataca: clasificación (pregunta 86)
- **Dónde**: en los **routers** (cómo manejan sus colas, cuándo descartan, si avisan) y/o en los **hosts** (cuánto mandan). En Internet, el control principal está en los hosts (TCP), con ayuda de los routers.
- **Lazo abierto** (preventivo): se evita que ocurra con un buen diseño, **sin mirar el estado actual** de la red. Ejemplos: **control de admisión** (no aceptar un circuito virtual nuevo si no hay recursos, como en ATM), **reserva de recursos**, **conformado de tráfico** (*leaky bucket*, *token bucket*), políticas de descarte fijadas de antemano.
- **Lazo cerrado** (reactivo, con **realimentación**): se **mide** el estado, se **informa** y se **ajusta**.
  - **Explícito**: la red **avisa** que hay congestión. Por ejemplo **DECbit**, **ECN**, las celdas RM del servicio ABR de ATM, o el viejo ICMP *Source Quench*.
  - **Implícito**: nadie avisa, y el emisor **lo deduce** de las **pérdidas** (timeouts, ACKs duplicados: TCP Reno) o del **aumento del RTT** (TCP Vegas).

| Mecanismo | Dónde corre | Lazo | Señal |
|---|---|---|---|
| Control de admisión, reserva (ATM, RSVP) | Red | Abierto | — |
| Leaky / token bucket | Borde de la red o emisor | Abierto | — |
| Fair Queuing | Router | (Disciplina de colas: reparte el enlace) | — |
| DECbit, ECN | El router marca, el host reacciona | Cerrado | Explícita |
| RED | El router descarta, el host reacciona | Cerrado | Implícita (descarte temprano) |
| TCP Reno | Host | Cerrado | Implícita (pérdidas) |
| TCP Vegas | Host | Cerrado | Implícita (aumento del RTT) |

- *(La respuesta del PDF define el lazo abierto como que el emisor "lo infiere de datos propios, como timeouts". Ojo: deducir la congestión de los timeouts es **lazo cerrado implícito**; lazo abierto es no usar realimentación en absoluto. También clasifica a TCP Vegas como explícito, y es **implícito**: el emisor lo deduce midiendo el RTT, nadie le avisa).*

#### Del lado de los routers: disciplinas de cola (pregunta 63)
*(Es lo que responde "control de congestión en nivel 3")*
- **FIFO con tail drop** (lo más común): una sola cola, se atiende por orden de llegada, y si está llena se descarta lo que llega.
  - Un flujo agresivo (o uno UDP, que no frena) se queda con la mayor parte del enlace.
  - **Sincronización global**: cuando la cola se llena, pierden paquetes **todos los flujos a la vez**, todos achican su ventana a la vez y el enlace queda subutilizado. Después todos vuelven a subir juntos, y se repite.
- **Colas con prioridad**: varias colas, y se atiende primero la de mayor prioridad. Riesgo: la de menor prioridad puede no salir nunca (*starvation*).
- **Fair Queuing (FQ)**: **una cola por flujo**, atendidas por turnos (round-robin). Para ser justo con paquetes de distinto tamaño, simula que se manda **bit a bit** de cada flujo. Con $n$ flujos activos, cada uno recibe **1/n del enlace**, y un flujo que manda de más solo llena **su propia cola** (pierde él, no los demás). **WFQ** (*Weighted*) le da un peso distinto a cada cola. El costo es guardar estado por flujo.
- **Leaky bucket / token bucket** (conformado de tráfico, lazo abierto): parten de que el problema son las **ráfagas**.
  - **Leaky bucket** (balde con agujero): los paquetes entran como sea, pero **salen a tasa constante**; si el balde se llena, se descarta. Alisa completamente las ráfagas.
  - **Token bucket**: se generan *tokens* a una tasa $r$ y se acumulan hasta $B$; para mandar un byte hay que gastar un token. Permite **ráfagas de hasta $B$**, pero **a la larga no supera $r$**. Es más flexible, y es el que se usa para describir y controlar el tráfico.

#### Evitar la congestión antes de que pase: *avoidance* (preguntas 84 y 87; pregunta 9 del PDF 2)
**DECbit** (explícito):
- El router mide el **largo promedio de su cola**. Si es ≥ 1, **marca un bit** en el header de los paquetes que pasan.
- El destino copia ese bit en el ACK.
- El emisor mira los paquetes de su última ventana: si vinieron marcados **menos del 50%**, agranda la ventana en 1 paquete; si no, la multiplica por **0,875**.
- Su sucesor en Internet es **ECN** (2 bits en el header IP, más los flags `ECE` y `CWR` en TCP). El router **marca** el paquete en lugar de descartarlo, el receptor le avisa al emisor, y el emisor reacciona como si se hubiera perdido un paquete, pero sin perder nada.

**RED, Random Early Detection** (implícito; Floyd y Jacobson, 1993):
- Está pensado para trabajar **junto con TCP**. En lugar de esperar a que la cola se llene, el router **descarta algunos paquetes al azar antes**, cuando la cola empieza a crecer. TCP interpreta la pérdida como congestión y achica su ventana **antes** de que la cola explote (de ahí el *early*).
- El router calcula el **largo promedio** de la cola con un promedio exponencial (un filtro pasabajos), para no castigar las ráfagas cortas:
$$\text{AvgLen} = (1 - w)\cdot \text{AvgLen} + w \cdot \text{SampleLen}$$
- Y lo compara con dos umbrales:
  - Si AvgLen < **MinThreshold**, encola y no descarta.
  - Entre los dos umbrales, descarta con una probabilidad que **crece linealmente** de 0 a **MaxP**: $P = \text{MaxP}\cdot\dfrac{\text{AvgLen} - \text{MinTh}}{\text{MaxTh} - \text{MinTh}}$.
  - Si AvgLen ≥ **MaxThreshold**, descarta todo.
```
 P(descarte)
      1 ┤                    ┌──────────
        │                    │
        │                    │
   MaxP ┤                 .──┘
        │             .──'
        │         .──'
      0 ┼─────────'──────────┬────────── AvgLen
                MinTh      MaxTh
```
- **Ventajas**:
  - Como descarta **al azar**, les toca a **distintos flujos en distintos momentos**: evita la **sincronización global**.
  - Mantiene las colas cortas (delay bajo), pero deja lugar para absorber ráfagas.
  - Los descartes son **proporcionales** a lo que manda cada flujo: el que más manda, más pierde.
- **Dónde corre**: **solo en los routers**, en sus colas de salida. Los **hosts** corren TCP (Reno) normal: no saben que existe RED, solo ven pérdidas (ACKs duplicados o timeouts) y achican la ventana.
```
 [Host A]──────►[Router]──────►[Router]──────►[Host B]
 TCP Reno        RED en la       RED en la      TCP: manda ACKs
 (baja cwnd      cola de         cola de        (duplicados si
 al perder)      salida          salida         falta algo)
```

**FRED, Flow RED**:
- RED trata igual a todos los paquetes, así que un flujo que **no reacciona a las pérdidas** (por ejemplo, UDP) sigue mandando igual y se queda con el enlace, mientras los flujos TCP se achican.
- FRED lleva la cuenta de **cuántos paquetes tiene en la cola cada flujo activo** y descarta con más probabilidad a los que ocupan más de lo que les toca.

**TCP Vegas** (implícito, desde el emisor):
- En lugar de esperar una pérdida, mira el **RTT**: si sube, es que se están llenando colas en algún lado.
- Compara la tasa esperada (`cwnd / BaseRTT`, donde BaseRTT es el RTT mínimo medido) con la real (`cwnd / RTT actual`). La diferencia estima **cuántos datos propios hay encolados en la red**. Si es menor que un umbral α, sube la ventana linealmente; si es mayor que otro umbral β, la baja linealmente; si está en el medio, la deja como está.

#### Control de congestión en TCP (preguntas 85 y 94)
- **La idea** (Jacobson, 1988): nadie le dice a TCP cuánto aguanta la red, así que cada emisor **lo va tanteando**. Sube de a poco lo que manda hasta que algo se pierde, y entonces baja.
- Aparece una ventana nueva, la **ventana de congestión** (`cwnd`): cuánto **la red** aguanta según el emisor. Lo que se puede tener en vuelo es el mínimo de las dos ventanas:
$$\text{MaxWindow} = \min(\text{cwnd}, \text{AdvertisedWindow})$$
  y la tasa de envío es más o menos $\text{cwnd}/RTT$.
- **¿Cómo se entera de que hay congestión?** Por las **pérdidas** (lazo cerrado implícito). **TCP asume que toda pérdida es por congestión**, porque en las redes cableadas es rarísimo que un paquete llegue corrupto: casi siempre se perdió porque un router tenía la cola llena.
  - Ojo: en **redes inalámbricas** esa suposición falla (se pierden paquetes por ruido), y TCP baja la velocidad sin necesidad.
- **Self-clocking**: los ACKs vuelven **al ritmo del enlace más lento** del camino, y cada ACK habilita a mandar otro segmento. Así el emisor se acomoda solo al ritmo del cuello de botella.

**AIMD** (*Additive Increase, Multiplicative Decrease*):
- **Aumento aditivo**: si no hay pérdidas, `cwnd` crece **1 MSS por RTT**. Se implementa sumando un poquito con cada ACK: `cwnd += MSS · MSS / cwnd`.
- **Disminución multiplicativa**: ante una pérdida, `cwnd` se **divide por 2**.
- **¿Por qué subir despacio y bajar fuerte?** Porque pasarse es mucho peor que quedarse corto: con la ventana demasiado grande, la congestión empeora y se pierde más. Además, AIMD hace que varios flujos **terminen repartiéndose el enlace en partes iguales** (ver Equidad).
- Analogía: **manejar con niebla**. Acelerás de a poco mientras no ves nada raro, y cuando ves luces de freno, frenás fuerte.

**Slow start**:
- Arrancar con AIMD desde 1 MSS tardaría muchísimo en llegar a la capacidad de un enlace rápido. En slow start, `cwnd` **se duplica en cada RTT** (suma 1 MSS por **cada ACK**): el crecimiento es **exponencial**.
- Se llama "lento" por comparación con lo que se hacía antes: mandar de golpe toda la ventana que anunciaba el receptor.
- Dura hasta que `cwnd` llega al umbral **`ssthresh`** (o hasta una pérdida). Se usa **al principio** de la conexión y **después de un timeout**.

**Fast retransmit y fast recovery**:
- **Fast retransmit**: el receptor manda un ACK por cada segmento que le llega, aunque esté fuera de orden (repitiendo el último ACK). Si el emisor recibe **3 ACKs duplicados**, asume que **ese segmento se perdió** y lo retransmite **sin esperar el timeout**.
- **Fast recovery** (Reno): si llegan ACKs duplicados, es que **los segmentos siguientes sí están llegando**, o sea que la red sigue andando. Entonces no hace falta volver a empezar de 1: `cwnd` baja a la mitad y se sigue en *congestion avoidance*.

**Resumen de las fases** (TCP Reno, RFC 5681):

| Situación | Qué hace | Por qué |
|---|---|---|
| **Slow start** (`cwnd` < `ssthresh`) | `cwnd += 1 MSS` con cada ACK (se **duplica** por RTT) | Llegar rápido a la capacidad |
| **Congestion avoidance** (`cwnd` ≥ `ssthresh`) | `cwnd += MSS²/cwnd` con cada ACK (**+1 MSS por RTT**) | Tantear con cuidado cerca del límite |
| **3 ACKs duplicados** | Retransmite enseguida. `ssthresh = cwnd/2` y `cwnd = ssthresh + 3 MSS`; suma 1 MSS por cada ACK duplicado extra; cuando llega un ACK nuevo, `cwnd = ssthresh` y sigue en congestion avoidance | Señal **leve**: se perdió uno, pero los siguientes llegan |
| **Timeout** | `ssthresh = cwnd/2`, **`cwnd = 1 MSS`** y vuelve a **slow start** | Señal **grave**: no llega nada, el "caño" se vació |

- Más precisamente, `ssthresh = max(FlightSize/2, 2 MSS)`, donde FlightSize son los bytes en vuelo. Los "+3 MSS" de fast recovery se suman porque cada ACK duplicado indica que **un segmento salió de la red** y ya está en el buffer del receptor.
- *(La respuesta del PDF dice que los aumentos de slow start y de congestion avoidance son "por cada RTT". Ojo: los incrementos de la tabla son **por cada ACK**. Por RTT, el efecto es que `cwnd` se duplica (slow start) o crece 1 MSS (congestion avoidance)).*
- **Versiones**: **Tahoe** (1988) tiene slow start, AIMD y fast retransmit, pero ante cualquier pérdida vuelve a `cwnd = 1`. **Reno** (1990) agrega **fast recovery**. **NewReno** maneja mejor varias pérdidas en la misma ventana. Hoy se usan **CUBIC** (el default de Linux: crece según una función cúbica del tiempo desde la última pérdida, pensado para enlaces con mucho ancho de banda y mucho RTT) y **BBR** (de Google: estima el ancho de banda del cuello de botella y el RTT mínimo, en lugar de esperar pérdidas).

**Ejemplo de evolución de `cwnd`** (en MSS, con `ssthresh` inicial = 16):
```
cwnd (MSS)          ··· = ssthresh
 20 │                         ●
    │                      ●
    │                   ●
    │                ●
 16 │············ ● ············
    │
    │
    │                                     ●
 12 │                                  ●
    │                               ●
    │                            ● ·········
    │
  8 │          ●                                            ●
    │                                                    ●
    │                                       ········· ● ······
    │
  4 │       ●                                      ●
    │
    │    ●                                      ●
  1 │ ●                                      ●
    └────────────────────────────────────────────────────────── RTT
      0     2     4     6     8    10    12    14    16    18
```
- RTT 0 a 4, **slow start**: 1, 2, 4, 8, 16.
- Llega a `ssthresh` y pasa a **congestion avoidance**: 17, 18, 19, 20.
- Con `cwnd` = 20 llegan **3 ACKs duplicados**: `ssthresh` = 10, `cwnd` = 10, y sigue lineal: 11, 12, 13.
- Con `cwnd` = 13 hay un **timeout**: `ssthresh` = 6 (13/2, redondeado), `cwnd` = 1, y vuelve a slow start: 2, 4, **6** (topea en `ssthresh`). Después sigue lineal: 7, 8…

**Dientes de sierra y estado estacionario** (preguntas 100 y 101):
- Después del slow start del principio, una conexión TCP Reno larga **queda en congestion avoidance**. `cwnd` sube **linealmente** (+1 MSS por RTT) hasta que se pierde un paquete (que se detecta por ACKs duplicados), baja **a la mitad** y vuelve a subir. El gráfico de `cwnd` en el tiempo es un **diente de sierra** que oscila entre $W/2$ y $W$:
```
 cwnd
    W ┤    /│    /│    /│    /│
      │   / │   / │   / │   / │
      │  /  │  /  │  /  │  /  │
  W/2 ┤ /   │_/   │_/   │_/   │_/
      │
      └─────────────────────────────── tiempo
```
- Ese régimen es el **estado estacionario**. La ventana promedio es $\frac{3}{4}W$.
- **¿Por qué se asume que siempre pasa?** Porque TCP **no tiene otra forma de conocer la capacidad** de la red que pasarse: sigue subiendo hasta provocar una pérdida. **La pérdida no es un accidente: es la forma en que TCP mide** el límite. (Si nunca perdiera, subiría hasta el límite de la ventana del receptor).
- *(La respuesta del PDF dice que al estado estacionario "se llega por aumentar constantemente la CWND en la fase Slow Start". Ojo: slow start es solo el **arranque**; el estado estacionario es el **diente de sierra de AIMD** en congestion avoidance).*

#### Equidad (pregunta 99; pregunta 5 del PDF 2)
- Un reparto es **equitativo** (*fair*) si, cuando $n$ flujos comparten un cuello de botella de capacidad $C$, cada uno recibe **$C/n$**. Se mide con el **índice de Jain**, $J = \dfrac{(\sum x_i)^2}{n \sum x_i^2}$, que vale **1** si todos reciben lo mismo y $1/n$ si uno se queda con todo.
- **¿Por qué AIMD converge a un reparto justo?** (Chiu y Jain). Dos flujos con tasas $x_1 > x_2$:
  - En el **aumento aditivo**, los dos suben **lo mismo** (+1 MSS por RTT), así que la **diferencia** $x_1 - x_2$ no cambia.
  - En la **disminución multiplicativa**, los dos se dividen por 2, así que la diferencia **también se divide por 2**.
  - En cada ciclo la diferencia se achica, y terminan **iguales**. (Con aumento multiplicativo, o con disminución aditiva, eso no pasa).
- Ejemplo de pregunta de final: en una casa, varios dispositivos usan TCP a la vez por el mismo router y el mismo acceso de banda ancha. El cuello de botella es el acceso: cuando se llena, todos los flujos ven pérdidas y bajan su ventana a la mitad. Como todos suben igual y bajan en proporción, terminan **repartiéndose el acceso** en partes más o menos iguales.
- **Matices**:
  - Es justo **por flujo**, no por usuario: una aplicación que abre 10 conexiones se lleva 10 partes.
  - Los flujos con **RTT más corto** suben más rápido y se llevan más (ver Mathis: el throughput es proporcional a 1/RTT).
- **UDP no tiene control de congestión**: manda a la tasa que quiere la aplicación, **sin bajar** cuando hay pérdidas. En un enlace compartido, los flujos TCP se achican y el UDP se queda con el lugar. Por eso se les pide a las aplicaciones sobre UDP que sean ***TCP-friendly*** (que implementen su propio control de congestión, como hace QUIC), y por eso sirven FQ o FRED en los routers.

#### Teoría de control (pregunta 98)
- El control de congestión de TCP es un **lazo de control con realimentación**:

| Elemento del lazo | En TCP |
|---|---|
| Variable controlada | La tasa de envío (≈ `cwnd`/RTT) |
| Planta | La red (las colas de los routers) |
| Sensor | ACKs, ACKs duplicados, timeouts (y el RTT, en Vegas) |
| Controlador | AIMD, slow start |
| Actuador | El tamaño de `cwnd` |
| Retardo del lazo | **1 RTT**: la noticia de la congestión llega tarde |

- Como la realimentación llega **con retardo** (un RTT), el sistema **oscila** alrededor del punto de equilibrio: eso es el diente de sierra. Con teoría de control se puede estudiar si el lazo es **estable** (AIMD lo es, y converge a un punto justo y eficiente).
- Los **promedios exponenciales** (la estimación del RTT, el largo promedio de la cola en RED) son **filtros pasabajos**: hacen que el sistema reaccione a las tendencias y no al ruido de un momento.
- **Principio de conservación de paquetes** (Jacobson): en equilibrio, **un paquete nuevo entra a la red solo cuando sale otro** (cuando llega su ACK). Es el *self-clocking*.

### Performance de TCP (preguntas 92 y 102; pregunta 19 del PDF 2)
**Límite por ventana**: con una ventana de $W$ bytes se mandan como mucho $W$ bytes por RTT. Es la misma cuenta de la capacidad de volumen y del throughput de sliding window del cap. 4:
$$\text{Throughput} \le \frac{W}{RTT}, \qquad W = \min(\text{cwnd}, \text{AdvertisedWindow})$$
- **La regla $T < W/C$** (pregunta 19 del PDF 2), con **$T$ = RTT** (segundos), **$W$ = ventana** (bits) y **$C$ = capacidad** del enlace (bits por segundo). $W/C$ es lo que se tarda en **transmitir la ventana entera**. Si el primer ACK vuelve **antes** de terminar de transmitirla ($T < W/C$, o sea $W > C \cdot T$), el emisor **nunca se queda esperando** y usa el enlace al 100%. Si no, manda $W$ y se queda parado esperando, y el throughput es $W/T$. En resumen, **la ventana tiene que cubrir el producto ancho de banda × delay**:
$$\text{Throughput} = \min\left(C, \frac{W}{RTT}\right)$$

**Pregunta de final (92)**: *con TCP en un canal sin errores y con mucho ancho de banda, ¿cuál es el máximo throughput?*
- Sin pérdidas, `cwnd` crece hasta que la limita la **ventana del receptor**. Sin *window scaling*, esa ventana llega como mucho a 64 KB.
- Con RTT = 100 ms: $65535 \cdot 8 / 0{,}1 \approx$ **5,2 Mbps**, aunque el enlace sea de 1 Gbps.
- Para llenar 1 Gbps con 100 ms de RTT hace falta una ventana de $10^9 \cdot 0{,}1 = 10^8$ bits = **12,5 MB**, y para eso hace falta la opción **window scale**.

**Fórmula de Mathis et al. (1997)**: el throughput de TCP Reno en estado estacionario, con probabilidad de pérdida $p$, es
$$BW = \frac{MSS}{RTT}\cdot\frac{C}{\sqrt{p}}, \qquad C = \sqrt{3/2} \approx 1{,}22$$
(Ojo: acá $C$ es una constante, no la capacidad del enlace de la regla anterior).

**¿De dónde sale?** Del diente de sierra (con $W$ en segmentos):
1. `cwnd` oscila entre $W/2$ y $W$ y sube 1 por RTT, así que cada ciclo dura **$W/2$ RTTs**.
2. La ventana promedio es $\frac{3}{4}W$, así que en cada ciclo se mandan $\frac{3}{4}W \cdot \frac{W}{2} = \frac{3}{8}W^2$ segmentos.
3. Hay **una pérdida por ciclo**: $p = \dfrac{1}{\frac{3}{8}W^2}$, de donde $W = \sqrt{\dfrac{8}{3p}}$.
4. Throughput = ventana promedio / RTT = $\dfrac{3}{4}W \cdot \dfrac{MSS}{RTT} = \dfrac{MSS}{RTT}\sqrt{\dfrac{3}{2p}}$.

**Qué dice**:
- El throughput cae con **$1/RTT$** (las conexiones más lejanas reciben menos) y con **$1/\sqrt{p}$** (para duplicarlo hay que **dividir por 4** la tasa de pérdidas).
- Ejemplo: MSS = 1460 bytes, RTT = 100 ms, $p$ = 1%: $\frac{1460 \cdot 8}{0{,}1} \cdot \frac{1{,}22}{0{,}1} \approx$ **1,4 Mbps**. Con $p$ = 0,01%, unos 14 Mbps.

**Relación con la ventana deslizante de capa 2**:
- En capa 2, en un enlace punto a punto sin errores, la ventana es **fija** y $BW = \dfrac{SWS \cdot \text{tamaño de frame}}{RTT}$ (con la capacidad del enlace como techo).
- Mathis tiene **la misma forma**: datos por ventana, dividido el RTT. La diferencia es que en TCP la ventana **no es un parámetro fijo**: $C/\sqrt{p}$ es el **tamaño promedio de la ventana** (en segmentos), y lo determina **la tasa de pérdidas de la red**.
- Ojo: si $p \to 0$, la fórmula da infinito, lo que no tiene sentido. Mathis solo vale cuando **hay pérdidas** (y no hay timeouts). Sin pérdidas, mandan la ventana del receptor y la capacidad del enlace:
$$BW \approx \min\left(\frac{\text{rwnd}}{RTT},\ \frac{MSS}{RTT}\cdot\frac{C}{\sqrt{p}},\ C_{\text{enlace}}\right)$$

**Pregunta de final (94)**: *¿cuándo se pierde un paquete? ¿Qué asume TCP?*
- Casi siempre, porque un router tenía la **cola llena** (o porque RED lo descartó a propósito).
- También por un **error de bits** (el checksum no da y se descarta), por la **caída** de un enlace o de un router, o por un **TTL vencido** (loops).
- TCP **asume congestión** en todos los casos, y achica su ventana.

### TCP vs UDP
| | TCP | UDP |
|---|---|---|
| Conexión | Sí (3-way handshake) | No |
| Confiabilidad | Sí: ACKs y retransmisiones | No |
| Orden | Sí | No |
| Unidad | Flujo de bytes | Mensajes (datagramas) |
| Control de flujo | Sí (ventana anunciada) | No |
| Control de congestión | Sí (`cwnd`, AIMD) | No |
| Header | 20 a 60 bytes | 8 bytes |
| Demultiplexación | 4-tupla | IP y puerto de destino |
| Multicast / broadcast | No | Sí |
| Usos | Web, mail, SSH, transferencias | DNS, DHCP, VoIP, video en vivo, juegos, QUIC |

### Transporte vs enlace (preguntas 81, 90 y 93)
- Los dos niveles pueden dar entrega confiable con ventanas y ACKs, pero el escenario es muy distinto:

| | Enlace (cap. 4) | Transporte (TCP) |
|---|---|---|
| Alcance | Un enlace: **nodo a nodo** | **Extremo a extremo**, cruzando muchas redes |
| Quién conoce la conexión | Los dos extremos del enlace (y en circuitos virtuales, los switches) | **Solo los dos hosts**. Los routers no saben que existe |
| Establecimiento | Casi trivial (hay un cable) | Handshake explícito (3-way) |
| RTT | Fijo y conocido | **Variable**: timeout adaptativo |
| Reordenamiento | No pasa (un cable no reordena) | **Sí**, y hay segmentos que llegan muy tarde: números de secuencia grandes, ISN aleatorio, TIME_WAIT |
| Recursos del otro lado | Fijos | Desconocidos y cambiantes: ventana anunciada dinámica |
| Congestión | No aplica | La red del medio se puede congestionar: `cwnd` |
| A quién se dirige | A la MAC del vecino | A una IP + **puerto** (un proceso) |
| Detección de errores | CRC (hardware, fuerte) | Checksum (software, más débil) + pseudoheader |
| MTU | El del medio, fijo | Variable a lo largo del camino: MSS, Path MTU Discovery |

- **Pregunta de final (81)**: *¿en qué se diferencia un servicio orientado a conexión de capa 4 de uno de capa 2?* En capa 4 la conexión es **lógica, entre los dos hosts**. En capa 2 (o en un circuito virtual), los equipos del medio **saben** que existe y guardan estado de ella.

**Control de errores en cada nivel** (pregunta 80; pregunta 16 del PDF 2):

| Nivel | Bits corruptos | Paquetes perdidos o desordenados |
|---|---|---|
| 2 (enlace) | **CRC** de todo el frame | Stop & wait o sliding window con ACKs y retransmisión (solo en los enlaces que lo implementan, como Wi-Fi; Ethernet no retransmite) |
| 3 (red) | **Checksum solo del header**: si no da, descarta | No recupera nada. **ICMP** avisa algunos problemas (TTL vencido, destino inalcanzable) |
| 4 (transporte) | **Checksum** de header + datos + pseudoheader | **TCP**: números de secuencia, ACK acumulativo, timeout, fast retransmit y reordenamiento en el receptor. **UDP**: nada |

- **¿Por qué controlar en las puntas si ya se controla en cada enlace?** Por el **argumento end-to-end** (cap. 4): un paquete se puede perder o corromper **adentro de un router**, donde ningún enlace lo ve. El control en capa 2 es una optimización, no un reemplazo.

### Ideas clave para el final
- **Transporte = de proceso a proceso, extremo a extremo.** UDP agrega solo **puertos y checksum**; TCP agrega **conexión, confiabilidad, orden, control de flujo y control de congestión**.
- **Demultiplexación**: UDP por `<IP, puerto destino>`; TCP por la **4-tupla**.
- El **checksum** incluye un **pseudoheader** (IPs y protocolo) para verificar que el segmento llegó al host y al protocolo correctos.
- **TCP cuenta bytes**: el seq es el primer byte del segmento y el ACK es el próximo byte esperado (acumulativo). El ISN es aleatorio, uno por sentido.
- Se abre con el **3-way handshake** (cada lado anuncia su ISN y recibe confirmación) y se cierra con **4 segmentos** (cada sentido cierra por separado), con **TIME_WAIT** de 2·MSL. Los dos ejércitos no tienen solución: TCP lo acota con timers.
- **Control de flujo** (el receptor, `AdvertisedWindow`) ≠ **control de congestión** (la red, `cwnd`). Se manda $\min(\text{cwnd}, \text{AdvertisedWindow})$.
- **RTO** = SRTT + 4·RTTVAR (Jacobson/Karels), sin medir los segmentos retransmitidos (Karn).
- **Congestión en TCP**: slow start (exponencial hasta `ssthresh`), congestion avoidance (+1 MSS por RTT), 3 ACKs duplicados (a la mitad: fast retransmit y fast recovery), timeout (`cwnd` = 1). **AIMD da el diente de sierra y la equidad**.
- **En los routers**: FIFO con tail drop (sincronización global), FQ (reparte), RED (descarta temprano y al azar), DECbit y ECN (marcan).
- **Performance**: throughput ≤ $W/RTT$, y la ventana tiene que cubrir el producto ancho de banda × delay. **Mathis**: $\frac{MSS}{RTT}\cdot\frac{1{,}22}{\sqrt{p}}$.

**Guía rápida de las preguntas de práctica de Capa 4** (`Preguntas_de_Final_de_Redes.pdf`; uso los números del índice, porque en la parte de respuestas el orden cambia):

| # | Pregunta | Dónde está |
|---|---|---|
| 76 | TCP y UDP | UDP + TCP: conceptos generales + TCP vs UDP |
| 77, 91 | Multiplexación, puertos | Puertos y multiplexación |
| 78 | Establecer y liberar una conexión | 3-way handshake + Cierre de la conexión |
| 79 | UDP: uso y header | UDP |
| 80, 95 | Control de errores, checksum de TCP | Checksum y pseudoheader + Control de errores en cada nivel |
| 81, 93 | Conexión en capa 4 vs capa 2, diferencias entre 2 y 4 | Transporte vs enlace |
| 82 | Número de secuencia | Números de secuencia |
| 83 | Puntero urgente | El segmento TCP |
| 84, 87 | Evitar la congestión, RED | Evitar la congestión (DECbit, RED, Vegas) |
| 85 | Control de congestión de TCP | Control de congestión en TCP |
| 86 | Lazo abierto y cerrado | Cómo se ataca: clasificación (ojo con la respuesta del PDF) |
| 88 | MSS | MSS |
| 89 | Timeout de retransmisión | Retransmisión y timeout |
| 90 | Control de flujo en 2 y en 4 | Control de flujo |
| 92 | Throughput máximo sin errores | Performance (límite por ventana) |
| 94 | Pérdida de paquetes | Performance → ¿cuándo se pierde un paquete? |
| 96 | DoS con TCP | SYN flood |
| 97 | Extender la ventana | Control de flujo → Window Scale |
| 98 | Teoría de control | Teoría de control |
| 99 | Equidad, UDP | Equidad |
| 100, 101 | Estado estacionario, dientes de sierra | Dientes de sierra y estado estacionario |
| 102 | Mathis | Performance de TCP |

**Del PDF 2** (`Preguntas_Redes_Final.pdf`):

| # | Pregunta | Dónde está |
|---|---|---|
| 5 | Equidad de TCP en un acceso compartido | Equidad |
| 9 | RED y dónde corre | Evitar la congestión → RED |
| 10 | Abrir y cerrar una conexión, dos ejércitos | 3-way handshake + Cierre de la conexión |
| 15 | Vulnerabilidad del handshake | SYN flood |
| 16 | Control de errores en 2, 3 y 4 | Control de errores en cada nivel |
| 18 | Throughput y delay en función de la carga | Congestión → Throughput y delay |
| 19 | Mathis, $T < W/C$, diente de sierra | Performance de TCP + Dientes de sierra |

## 9. Nivel de Aplicación

> No está en el PDF fuente: reconstruido de la bibliografía de la materia (Kurose & Ross, Tanenbaum, Peterson & Davie) y de las respuestas de los PDFs de preguntas, con correcciones donde hacía falta.

### Qué hace esta capa
- Es donde viven los programas que usa la gente (navegador, cliente de mail) y los **protocolos que esos programas hablan entre sí**: HTTP, SMTP, DNS, etc. Acá los bits por fin **tienen significado**.
- Corre **solo en los hosts extremos** (end-to-end): los routers del medio no la implementan, para ellos es carga útil opaca (ver cap. 1).
- En TCP/IP absorbe a **Presentación y Sesión** de OSI: cada protocolo resuelve por su cuenta cómo representar los datos (ASCII, MIME/base64), cómo cifrar (TLS) y cómo mantener una sesión (cookies).
- Un **protocolo de aplicación** define: **tipos de mensajes** (request/response), **sintaxis** (qué campos hay y cómo se delimitan), **semántica** (qué significa cada campo) y **reglas** (cuándo y cómo se responde).
- No confundir la **aplicación** (el navegador) con el **protocolo de aplicación** (HTTP): el protocolo es solo una parte de la aplicación.

### Arquitecturas: cliente-servidor y P2P
- **Cliente-servidor**: un **servidor siempre prendido**, con dirección fija y conocida (IP + puerto well-known), atiende pedidos de muchos clientes. Los clientes no hablan entre sí. Ejemplos: web, mail, DNS. Problema: el servidor es el **cuello de botella** → data centers, réplicas, CDNs.
- **P2P (peer-to-peer)**: los pares hablan directamente entre sí y cada uno es cliente y servidor a la vez. **Escala sola**: cada par nuevo trae demanda pero también capacidad. Ejemplo: BitTorrent. Problemas: pares que entran y salen todo el tiempo, NAT, seguridad.

### Cómo se comunican los procesos: sockets y puertos
- Para hablarle a un proceso remoto hacen falta dos cosas: la **IP del host** (capa 3) y el **puerto** (capa 4) que identifica al proceso dentro del host.
- **Socket**: la interfaz (API) entre la aplicación y la capa de transporte. Es "la puerta" del proceso: la app escribe en el socket y lo que pasa de ahí para abajo lo resuelve el sistema operativo.
- **Puertos well-known**: HTTP 80, HTTPS 443, SMTP 25, DNS 53, POP3 110, IMAP 143, SSH 22, Telnet 23, FTP 21 (control) y 20 (datos).
- Cada aplicación elige el transporte según lo que necesita:

| | TCP | UDP |
|---|---|---|
| Entrega confiable y en orden | Sí | No (si hace falta, lo resuelve la app) |
| Control de congestión | Sí (te puede frenar) | No |
| Establecer conexión | 3-way handshake (1 RTT extra) | No hace falta |
| Estado en el servidor | Uno por conexión | Ninguno |
| Header | 20 bytes | 8 bytes |
| Lo usan | Web, mail, transferencia de archivos (no toleran pérdidas) | Consultas DNS, voz y video en tiempo real (toleran pérdidas, no toleran demoras) |

### Servidor de procesos vs servidor de nombres (pregunta 108)
Esta pregunta viene de Tanenbaum (direccionamiento en transporte). El problema es que el cliente sabe **qué servicio** quiere, pero no sabe **en qué puerto** escucha.
- **Puertos well-known**: lo más simple, se fijan de antemano (en Unix, `/etc/services`).
- **Servidor de procesos** (en Unix, `inetd`): **un solo proceso escucha en muchos puertos a la vez**. Cuando llega una conexión a un puerto, **crea** el servidor correspondiente y le pasa la conexión. Ventaja: no hay decenas de servidores ociosos ocupando memoria para servicios que casi no se usan.
- **Servidor de nombres o de directorio** (en RPC de Unix, el `portmapper`): escucha en un puerto conocido. Los servicios **se registran** al arrancar ("soy el servicio X y estoy en el puerto P"). El cliente le pregunta "¿en qué puerto está X?", recibe el puerto y se conecta ahí.
- **Ventaja del servidor de nombres sobre el de procesos**: sirve para servicios que **no se pueden crear a pedido**, porque ya están corriendo, tienen estado o necesitan un hardware especial (el ejemplo de Tanenbaum es un servidor de archivos, que tiene que correr en la máquina que tiene el disco). Además permite **asignar puertos dinámicamente**: el cliente solo necesita conocer un puerto, el del servidor de nombres.
- **Ojo**: el PDF responde esta pregunta hablando de DNS (nombre → IP: si el servidor cambia de IP, los clientes no se enteran). Es la misma idea de **indirección** (en lugar de hardcodear una dirección, se la pregunta a alguien), pero la pregunta original va por el lado de los puertos. Si te la toman, contá las dos cosas.

### DNS — Domain Name System
- **Problema**: las personas recuerdan nombres (`www.dc.uba.ar`), los routers rutean por IP. DNS traduce **nombre → IP** (y algunas cosas más, ver registros).
- **¿Por qué no un único servidor central?** Sería un **punto único de falla**, tendría un **volumen de tráfico** imposible, estaría **lejos** de casi todos y sería imposible de **mantener** actualizado. No escala.
- Entonces DNS es una **base de datos distribuida y jerárquica**, con **caché**. Es la base de datos distribuida más grande del planeta (pregunta 106).

#### Espacio de nombres jerárquico
- Es un **árbol**. La raíz (`.`) → **TLDs** (dominios de primer nivel): genéricos (`.com`, `.org`, `.edu`) y de país (`.ar`, `.uy`) → dominios de segundo nivel (`uba.ar`) → subdominios (`dc.uba.ar`) → hosts (`www.dc.uba.ar`).
- El nombre se lee **de derecha a izquierda**, de lo general a lo particular.
- Cada nodo **delega** la administración de sus hijos: la raíz no sabe nada de `uba.ar`, solo sabe quién maneja `.ar`. Nadie tiene que saber todo, y por eso escala.
- **Zona**: porción del árbol que administra una misma autoridad. Cada zona tiene sus **servidores autoritativos**: un **primario** (donde se editan los datos) y **secundarios** (réplicas, para redundancia y repartir carga), que se sincronizan con el primario mediante **transferencias de zona**.

#### Tipos de servidores
- **Raíz (root)**: hay 13 nombres (`a.root-servers.net` a `m.root-servers.net`), pero cada uno está replicado en muchísimos lugares del mundo (anycast). Saben quién maneja cada TLD.
- **TLD**: saben cuáles son los servidores autoritativos de cada dominio bajo su TLD (ej: los de `.ar` saben quién maneja `uba.ar`).
- **Autoritativos**: tienen la respuesta "oficial" para los nombres de su zona.
- **DNS local / resolver** (el del ISP, el de la facultad, o uno público como 8.8.8.8): no es parte de la jerarquía. Es al que le pregunta tu máquina: hace el trabajo pesado y **cachea** las respuestas.

#### Consulta recursiva vs iterativa (pregunta 11 del PDF 2)
- **Recursiva**: "resolvémelo vos y traeme la respuesta final (o un error)". El que recibe la consulta se encarga de todo.
- **Iterativa**: "no lo sé, pero preguntale a este otro". El servidor devuelve una **referencia** al siguiente servidor y el que preguntó sigue por su cuenta.
- **Cómo pasa en la práctica**, para resolver `www.example.com` con la caché vacía:
  1. Tu host → DNS local: consulta **recursiva**. Tu máquina tiene un *stub resolver* que no sabe recorrer el árbol, así que le pide la respuesta final.
  2. DNS local → root (iterativa). Root: "no sé, preguntale a los servidores de `.com`: [lista de IPs]".
  3. DNS local → TLD `.com` (iterativa). "Preguntale a los autoritativos de `example.com`: [lista de IPs]".
  4. DNS local → autoritativo de `example.com`: "`www.example.com` es 192.0.2.10".
  5. DNS local → tu host: la respuesta final. De paso **cachea** todo lo que aprendió (incluido quiénes son los servidores de `.com`).
- Los root y los TLD **solo contestan en forma iterativa**: si tuvieran que hacer la recursión de todo Internet, no darían abasto.
- **Ojo con el PDF 2**: el primer párrafo de su respuesta está confuso. La parte que dice "Revisión" sí está bien (es este mismo recorrido).

#### Caché y TTL
- Cada registro tiene un **TTL** (time to live). Los servidores, y también el host, guardan las respuestas hasta que vence el TTL. Casi todas las consultas se resuelven desde alguna caché: los root casi nunca reciben consultas, porque los resolvers ya tienen cacheados los servidores de los TLD.
- Una respuesta sacada de una caché es **no autoritativa**: puede estar vieja si el dueño cambió la IP antes de que venciera el TTL. La del servidor de la zona es **autoritativa**.
- **Trade-off del TTL**: alto → menos tráfico, pero los cambios tardan en propagarse. Bajo → los cambios se ven rápido (sirve para balanceo de carga o migraciones), pero hay más consultas.

#### Registros (resource records)
Cada registro es una tupla (nombre, valor, tipo, TTL).

| Tipo | Qué guarda | Ejemplo |
|---|---|---|
| **A** | nombre → IPv4 | `www.example.com` → `192.0.2.10` |
| **AAAA** | nombre → IPv6 | `www.example.com` → `2001:db8::10` |
| **NS** | dominio → nombre de su servidor autoritativo | `example.com` → `ns1.example.com` |
| **CNAME** | alias → nombre canónico (el "real") | `www.example.com` → `web1.example.com` |
| **MX** | dominio → su servidor de mail (con prioridad) | `example.com` → `mail.example.com` |
| **PTR** | IP → nombre (resolución inversa, bajo `in-addr.arpa`) | `10.2.0.192.in-addr.arpa` → `www.example.com` |
| **SOA** | datos de la zona (primario, número de serie, cada cuánto refrescan los secundarios) | |

- **Glue records**: si el NS de `example.com` es `ns1.example.com`, para encontrar ese servidor habría que resolver un nombre de la propia zona, lo que es circular. Por eso el servidor de `.com` devuelve también el registro A de `ns1.example.com` (el "pegamento").

#### ¿Por qué DNS usa UDP? (pregunta 107)
- **DNS usa los dos.** Para las **consultas** usa **UDP**:
  - Es un pedido y una respuesta, los dos chiquitos (originalmente tenían que entrar en 512 bytes).
  - Con TCP habría que pagar el 3-way handshake (1 RTT extra) y el cierre en cada consulta, y el servidor tendría que mantener el estado de miles de conexiones. Es mucho overhead para un solo request/response.
  - Con UDP el servidor **no guarda estado**, así que aguanta muchísimas consultas.
  - Si un paquete se pierde, el cliente **reintenta por timeout**: la confiabilidad la resuelve la aplicación.
- Usa **TCP** para:
  - **Transferencias de zona** (primario → secundarios): son muchos datos y tienen que llegar todos y sin errores.
  - **Respuestas que no entran en un datagrama UDP**: el servidor responde con el bit **TC** (truncated) prendido y el cliente repite la consulta por TCP. Pasa cada vez más, por DNSSEC (firmas) e IPv6.
- **Respuesta corta para el final**: "UDP para las consultas (rápido, sin estado, poco overhead) y TCP para las transferencias de zona y las respuestas grandes".

#### Seguridad en DNS (sigue en el cap. 10)
- El DNS original no autentica nada. **Cache poisoning**: meterle a la caché de un resolver respuestas falsas, para mandar a sus usuarios a un sitio trucho. Se mitiga con IDs de consulta y puertos aleatorios, y con **DNSSEC** (los registros vienen firmados digitalmente).
- **Ataques de amplificación**: consultas chiquitas con IP origen falsificada (la de la víctima) generan respuestas grandes que le llegan a la víctima.

### HTTP y la Web
- **Web**: una página es un documento HTML que referencia **objetos** (imágenes, CSS, JS). Cada objeto tiene una **URL**: `protocolo://host:puerto/ruta`, por ejemplo `http://www.dc.uba.ar/materias/index.html`.
- **HTTP**: protocolo cliente-servidor de request/response, sobre **TCP puerto 80**. HTTPS es HTTP sobre TLS, puerto 443.
- **Sin estado (stateless)**: el servidor no recuerda nada de los pedidos anteriores. Eso simplifica el servidor: si se cae y vuelve no perdió nada, y escala mejor. Para "recordar" cosas (login, carrito de compras) se usan **cookies**.

#### Por qué se dice que HTTP es orientado a texto (pregunta 117)
- Los mensajes (la línea de pedido o de estado y los headers) son **líneas de texto ASCII legibles**, terminadas en CRLF (`\r\n`), con una **línea vacía** que separa los headers del cuerpo. No hay campos binarios de tamaño fijo como en los headers de TCP o IP: el mensaje se interpreta leyendo texto.
- **Consecuencia práctica**: se puede "hablar HTTP a mano" con `telnet servidor 80` (o `nc`), tipeando el pedido. Es fácil de debuggear y de extender: agregar un header nuevo no rompe nada, porque el que no lo entiende lo ignora.
- **Contra**: es más verboso y más lento de parsear que un formato binario. Por eso **HTTP/2 pasó a usar framing binario** (misma semántica, distinta codificación).
- Lo "de texto" es el **protocolo** (comandos y headers), no necesariamente el contenido: el **cuerpo** puede ser binario (una imagen), y se describe con `Content-Type` y `Content-Length`.
- SMTP, POP3 y FTP también son orientados a texto.

Pedido:
```
GET /materias/index.html HTTP/1.1
Host: www.dc.uba.ar
User-Agent: Mozilla/5.0
Accept-Language: es
Connection: keep-alive

```
(la línea vacía del final indica que terminaron los headers)

Respuesta:
```
HTTP/1.1 200 OK
Date: Sun, 06 Dec 2026 14:00:00 GMT
Content-Type: text/html
Content-Length: 5123

<html>...
```

- **Métodos**: **GET** (pedir un recurso), **POST** (mandar datos en el cuerpo, como un formulario), **HEAD** (como GET pero sin cuerpo, para chequear si algo existe o cambió), PUT, DELETE.
- **Códigos de estado**: 3 dígitos, y el primero indica la clase. 1xx informativo; 2xx éxito (**200 OK**); 3xx redirección (**301** Moved Permanently, **304** Not Modified); 4xx error del cliente (**400** Bad Request, 403 Forbidden, **404** Not Found); 5xx error del servidor (500, 503).

#### Conexiones persistentes vs no persistentes
- Traer un objeto cuesta **1 RTT para el handshake TCP + 1 RTT para el request/response + el tiempo de transmisión del archivo**. O sea, **≈ 2 RTT + transmisión** por objeto.
- **No persistente** (HTTP/1.0): **una conexión TCP por objeto**. Una página con 10 imágenes son 11 conexiones, de 2 RTT cada una, y cada una arranca de cero en slow start. Los navegadores lo compensaban abriendo varias conexiones en paralelo.
- **Persistente** (default en HTTP/1.1): la conexión queda abierta y se reusa para los objetos siguientes, que cuestan ~1 RTT cada uno. Con **pipelining** se mandan varios pedidos sin esperar las respuestas, y todos juntos cuestan ~1 RTT.
- **Ejemplo**: página base + 10 objetos chicos (transmisión despreciable), RTT = 100 ms.

| Modo | Cuenta | Total |
|---|---|---|
| No persistente, de a uno | 11 objetos × 2 RTT = 22 RTT | 2,2 s |
| Persistente sin pipelining | 2 RTT (base) + 10 × 1 RTT = 12 RTT | 1,2 s |
| Persistente con pipelining | 2 RTT (base) + 1 RTT (los 10 juntos) = 3 RTT | 0,3 s |

- **Problema de HTTP/1.1**: **head-of-line blocking**. Las respuestas salen en orden, así que un objeto grande frena a los chicos que vienen atrás. **HTTP/2** multiplexa varios streams en una misma conexión. **HTTP/3** corre sobre **QUIC** (arriba de UDP) para evitar también el bloqueo que genera TCP cuando se pierde un segmento.

#### Cookies
- En la primera respuesta, el servidor manda `Set-Cookie: id=1678`. El navegador la guarda y la manda en cada pedido siguiente a ese sitio (`Cookie: id=1678`). El servidor usa ese id para buscar el estado del usuario en su base de datos.
- Así se mantiene una **sesión** arriba de un protocolo sin estado.
- Contra: **privacidad**. Las cookies de terceros permiten seguir a un usuario entre sitios distintos.

#### Caché web (proxy)
- Es un servidor intermedio que guarda copias de objetos. El navegador le pide el objeto al proxy: si lo tiene (hit), responde directo; si no, lo pide al servidor original, se guarda una copia y lo entrega.
- **Ventajas**: respuestas más rápidas (el proxy está en la red local) y **menos tráfico en el enlace de acceso** de la institución (suele salir más barato que ampliar el enlace).
- **GET condicional**: para no servir copias viejas, el proxy pregunta con `If-Modified-Since: <fecha>`. Si el objeto no cambió, el servidor responde `304 Not Modified` **sin cuerpo**.
- Las **CDN** son la misma idea a escala mundial: copias del contenido en servidores repartidos por el mundo, y DNS te manda al más cercano.

### Correo electrónico

#### Componentes (pregunta 103)
- **User Agent (UA)**: el programa con el que el usuario lee y escribe mails (Thunderbird, Outlook, la interfaz web de Gmail).
- **Servidores de mail / MTA (Mail Transfer Agent)**: tienen el **buzón** (mailbox) de cada usuario y una **cola** de mensajes salientes.
- **Protocolos**: **SMTP** para *enviar* (del UA a su servidor, y de servidor a servidor). **POP3 o IMAP** (o HTTP, en el webmail) para que el destinatario *traiga* los mails de su buzón.
- **Recorrido de un mail** de `alice@a.com` a `bob@b.com`:
  1. Alice escribe en su UA, que lo manda por SMTP a **su propio** servidor de mail (el de `a.com`). El mail queda en la cola.
  2. El servidor de `a.com` le pregunta a **DNS** por el registro **MX** de `b.com`, para saber cuál es su servidor de mail.
  3. Abre una conexión TCP al puerto 25 de ese servidor y le pasa el mail por SMTP. Si no puede, lo deja en la cola y **reintenta** (típicamente cada 30 minutos, durante varios días).
  4. El servidor de `b.com` deja el mail en el buzón de Bob.
  5. Bob, cuando quiere, se conecta a su servidor y lo baja o lo lee con POP3 o IMAP.
- **¿Por qué el UA no le manda directamente al servidor del destinatario?** Porque la PC del usuario no está siempre prendida y conectada: si el servidor de destino está caído, alguien tiene que guardar el mail y reintentar. Por la misma razón el **buzón** vive en un servidor y no en la PC de Bob, que no puede estar siempre prendida esperando mails.
- **SMTP es push** (el emisor empuja el mail). **HTTP es pull** (el cliente pide lo que quiere). Por eso, para el último tramo (traer los mails del buzón) hace falta otro protocolo pull: POP3 o IMAP.
- El PDF habla de pasar por varios MTAs intermedios hasta llegar al de destino (relays). Existió y todavía puede pasar dentro de una organización, pero lo normal hoy es que el servidor de origen le entregue directamente al de destino, gracias al MX.

#### SMTP (pregunta 104)
- Corre sobre **TCP, puerto 25** (los clientes que mandan con usuario y contraseña usan el 587). Es **orientado a texto**: comandos ASCII y respuestas con un **código de 3 dígitos más un texto**.
- **Ojo con el PDF**: dice que el servidor responde "con los códigos propios de HTTP". Son **códigos propios de SMTP** (220, 250, 354, 221...). El estilo es el mismo porque HTTP lo heredó de SMTP y FTP, que son más viejos.
- Tiene tres fases: **handshake** (saludo), **transferencia** de uno o más mensajes y **cierre**.

Ejemplo (S = servidor de `b.com`, C = servidor de `a.com`):
```
S: 220 b.com
C: HELO a.com
S: 250 Hello a.com, pleased to meet you
C: MAIL FROM: <alice@a.com>
S: 250 alice@a.com ... Sender ok
C: RCPT TO: <bob@b.com>
S: 250 bob@b.com ... Recipient ok
C: DATA
S: 354 Enter mail, end with "." on a line by itself
C: From: alice@a.com
C: To: bob@b.com
C: Subject: Final de redes
C:
C: Nos vemos en el final.
C: .
S: 250 Message accepted for delivery
C: QUIT
S: 221 b.com closing connection
```
- **Sobre vs contenido**: `MAIL FROM` y `RCPT TO` son el **sobre** (lo que SMTP usa para entregar). Los headers `From:`, `To:` y `Subject:` son parte del **contenido** del mensaje. No tienen por qué coincidir: así funciona la copia oculta (BCC)... y también el spoofing.
- Usa **conexiones persistentes**: si hay varios mails para el mismo servidor, van todos por la misma conexión TCP.
- **Restricción histórica**: el mensaje tiene que ser **ASCII de 7 bits**. De ahí sale MIME.

#### Datos binarios: MIME (pregunta 105)
- SMTP solo transporta texto ASCII de 7 bits, en líneas cortas. Un adjunto (un PDF, una imagen) o un texto con tildes y eñes no se puede mandar así nomás.
- **MIME** (Multipurpose Internet Mail Extensions) agrega headers que describen el contenido:
  - `MIME-Version: 1.0`
  - `Content-Type: image/jpeg` (tipo/subtipo), o `multipart/mixed; boundary=...` para mezclar texto y adjuntos en partes separadas por un delimitador.
  - `Content-Transfer-Encoding: base64` (o `quoted-printable`, para texto que es casi todo ASCII salvo algunas tildes).
- **Base64**: toma los datos de a **3 bytes (24 bits)** y los parte en **4 grupos de 6 bits**. Cada grupo (un número de 0 a 63) se manda como un carácter ASCII "seguro" (A–Z, a–z, 0–9, `+`, `/`). Todo queda como texto imprimible, a costa de **~33% más de tamaño** (4 caracteres por cada 3 bytes). Si el largo no es múltiplo de 3, se completa con `=`.
  - Ejemplo: `Man` = 77, 97, 110 = `01001101 01100001 01101110` → de a 6 bits: `010011 010110 000101 101110` = 19, 22, 5, 46 → `TWFu`.
- MIME **no cambia SMTP**, solo el formato del mensaje: los servidores siguen viendo texto.
- Conexión con el cap. 2: base64 **agrega** redundancia (lo contrario de comprimir), a cambio de que el mensaje pueda pasar por un canal que solo acepta texto.

#### Acceso al buzón: POP3 vs IMAP
- **POP3** (puerto 110): simple. Autorización (usuario y contraseña) → bajar los mensajes → en general, borrarlos del servidor. El modo "bajar y borrar" no sirve si leés el mail desde varios dispositivos. No guarda estado entre sesiones.
- **IMAP** (puerto 143): los mails **quedan en el servidor**, organizados en carpetas, y el estado (leído, no leído) se sincroniza entre dispositivos. Se pueden bajar solo los headers o partes de un mensaje. Guarda estado del usuario entre sesiones.
- **Webmail**: el UA es el navegador, que habla HTTP con el servidor. Entre servidores sigue siendo SMTP.

#### Qué está obsoleto del mail (pregunta 116)
El mail se diseñó en los '80 para una red chica, de gente que se conocía. Lo que quedó viejo:
- **Todo viaja en texto plano**: cualquiera que vea el tráfico puede leer los mails y, con POP3 o IMAP sin cifrar, también el usuario y la contraseña. Hoy se usa TLS (STARTTLS, SMTPS, IMAPS, POP3S) y, para cifrar de punta a punta (que tampoco lo lean los servidores), **PGP** o **S/MIME**.
- **No autentica al remitente**: en `MAIL FROM` y en `From:` se puede poner cualquier cosa → **spoofing, phishing y spam**. Los parches: **SPF** (el dominio publica en DNS qué IPs pueden mandar mail en su nombre), **DKIM** (el servidor de origen firma digitalmente los mensajes) y **DMARC** (la política de qué hacer si esos chequeos fallan).
- La **restricción a ASCII de 7 bits**, que obliga a usar MIME y base64 (con un 33% de overhead).
- **Respuesta corta**: "El texto plano y la falta de autenticación del remitente. Se parchea con TLS, PGP o S/MIME y SPF/DKIM".

### Otros protocolos que pueden aparecer
- **FTP** (puertos 21 y 20): transferencia de archivos con **control fuera de banda** (*out-of-band*): una conexión para los comandos y otra conexión aparte para cada archivo. Guarda estado (usuario, directorio actual). Todo en texto plano.
- **Telnet** (puerto 23): terminal remota, todo en texto plano (incluida la contraseña). Lo reemplazó **SSH** (puerto 22), que cifra todo.

### Ideas clave para el final
- La capa de aplicación es **end-to-end**: solo está en los hosts. Cada protocolo elige su transporte según lo que necesita: **TCP** si no tolera pérdidas (web, mail, transferencias de zona de DNS) y **UDP** para un request/response chiquito o para tiempo real (consultas DNS, voz y video).
- **DNS** es una base de datos **distribuida, jerárquica y con caché**. Escala porque nadie sabe todo: cada nivel delega en el de abajo, y la caché con TTL evita preguntarle a la raíz todo el tiempo. Del host al resolver la consulta es **recursiva**; del resolver a root, TLD y autoritativo es **iterativa**.
- **HTTP** es **stateless** y **orientado a texto**; el estado se agrega con cookies. Persistente vs no persistente se reduce a cuántos RTT pagás por objeto.
- **Mail** = UA + servidores de mail + **SMTP** (push, para mandar) + **POP3/IMAP** (pull, para leer). La restricción de 7 bits obliga a usar MIME y base64. Los problemas de diseño: texto plano y remitente sin autenticar.
- **Patrón que se repite**: protocolos de texto (HTTP, SMTP, POP3, FTP), con comandos y códigos de respuesta de 3 dígitos. En todos, la seguridad **se agregó después** (TLS, PGP, DNSSEC), y eso conecta con el cap. 10.

**Guía rápida de las preguntas de práctica de Capa 7** (`Preguntas_de_Final_de_Redes.pdf`, preguntas 103–108, 116 y 117; y `Preguntas_Redes_Final.pdf`, pregunta 11):

| # | Pregunta | Dónde está |
|---|---|---|
| 103 | Cómo se compone un sistema de mail | Correo → Componentes |
| 104 | Protocolo SMTP | SMTP (los códigos son de SMTP, **no** "de HTTP" como dice el PDF) |
| 105 | Datos binarios por mail | MIME y base64 |
| 106 | Base de datos distribuida más grande | DNS: jerarquía, zonas, primarios y secundarios, caché |
| 107 | Por qué DNS usa UDP y no TCP | ¿Por qué DNS usa UDP? (usa **los dos**) |
| 108 | Servidor de nombres vs servidor de procesos | Servidor de procesos vs servidor de nombres (`inetd` vs `portmapper`) |
| 116 | Qué está obsoleto del mail | Qué está obsoleto del mail (también entra en Seguridad) |
| 117 | HTTP orientado a texto | Por qué se dice que HTTP es orientado a texto (el PDF no la responde) |
| PDF 2, #11 | Espacio de nombres DNS; recursiva vs iterativa | Espacio de nombres + Consulta recursiva vs iterativa |

---

## 10. Seguridad en Redes

> No está en el PDF fuente: reconstruido de la bibliografía de la materia (Kurose & Ross, Tanenbaum, Stallings) y de las respuestas de los PDFs de preguntas, con correcciones donde hacía falta.

### Por qué hace falta
- Internet se diseñó para una red chica de gente que se conocía. Los protocolos originales (IP, TCP, DNS, SMTP, HTTP) **no traen seguridad**: todo viaja en claro y nadie verifica quién es quién. La seguridad se fue **agregando después**, como capas o extensiones.
- **Modelo del atacante** (los personajes clásicos: Alice y Bob se quieren comunicar, Trudy es la intrusa). Un intruso puede:
  - **Escuchar** el tráfico (*eavesdropping* o *sniffing*).
  - **Modificar, insertar o borrar** mensajes.
  - **Hacerse pasar por otro** (por ejemplo, *IP spoofing*: mandar paquetes con una IP de origen falsa).
  - **Secuestrar** una conexión en curso (*hijacking*).
  - **Repetir** mensajes viejos (*replay*).
  - **Denegar el servicio** (DoS).
- **Pasivo** (solo escucha) vs **activo** (modifica o inyecta).

### Propiedades que se buscan (pregunta 111; pregunta 6b del PDF 2)

| Propiedad | Qué garantiza | Contra qué protege | Cómo se logra |
|---|---|---|---|
| **Confidencialidad** | Solo emisor y receptor entienden el contenido | Que alguien escuche | Cifrado (simétrico o asimétrico) |
| **Integridad** | El mensaje no se modificó en el camino, ni por error ni a propósito | Modificación | Hash + MAC, o firma digital |
| **Autenticación** | La otra parte es quien dice ser, y el mensaje viene de quien dice | Que alguien se haga pasar por otro | Contraseñas, MAC, firmas, certificados, nonces |
| **No repudio** | El emisor no puede negar después que mandó el mensaje | Que alguien niegue una transacción | Firma digital (con la clave **privada**) |
| **Autorización / control de acceso** | Cada uno solo hace lo que tiene permitido | Accesos indebidos | Listas de control de acceso (ACLs), firewalls |
| **Disponibilidad** | El servicio sigue funcionando para los usuarios legítimos | DoS y DDoS | Firewalls, SYN cookies, filtrado, sobredimensionar, CDNs |

- El PDF 2 suma dos más: **originalidad** (el mensaje no es una copia repetida, o sea, protección contra *replay*: se logra con nonces, números de secuencia o timestamps) y **temporalidad** (el mensaje no fue demorado a propósito).
- **Diferencias finas** (lo que más suelen preguntar):
  - **Integridad ≠ autenticación**: un hash sin clave detecta errores, pero un atacante puede cambiar el mensaje **y** recalcular el hash. Para que sirva contra un atacante hay que meter una clave (MAC) o una firma, y con eso además se autentica el origen.
  - **Autenticación ≠ no repudio**: un **MAC** (con una clave que comparten Alice y Bob) le prueba **a Bob** que el mensaje vino de Alice, pero Bob **no se lo puede probar a un tercero**, porque él también tiene la clave y podría haber fabricado el mensaje. Una **firma digital** usa la clave privada, que solo tiene Alice. Cualquiera la puede verificar, y por eso da no repudio.
  - **Confidencialidad no implica integridad**: cifrar no impide que alguien cambie bits del texto cifrado. Con un cifrado de flujo, invertir un bit del cifrado invierte el mismo bit del texto plano, y el receptor no se entera.

### Criptografía: vocabulario básico
- **Texto plano** $m$ → algoritmo de cifrado con una **clave** $K$ → **texto cifrado** $K(m)$ → descifrado → $m$.
- **Principio de Kerckhoffs**: el algoritmo es **público** y el secreto está **solo en la clave**. La "seguridad por oscuridad" no sirve: los algoritmos se filtran o se sacan por ingeniería inversa, y uno público lo revisa todo el mundo.
- **Tipos de ataque** según lo que tiene el atacante: solo texto cifrado; pares de texto plano y cifrado conocidos; texto plano elegido por el atacante.
- **Fuerza bruta**: probar todas las claves. Una clave de $n$ bits tiene $2^n$ valores posibles, por eso el largo importa. DES (56 bits) hoy se rompe en horas; AES-128 tiene $2^{128}$ claves, imposible de recorrer.
- **Sustitución monoalfabética** (cada letra se cambia siempre por la misma otra letra): tiene $26!$ claves posibles, pero se rompe con **análisis de frecuencias**: la letra más frecuente del cifrado probablemente sea la E. **Conexión con el cap. 2**: el texto plano tiene **redundancia** (entropía baja), y si el cifrado no la esconde, se filtra.

### Criptografía simétrica (clave secreta compartida)
- Emisor y receptor comparten **la misma clave** $K_{AB}$ para cifrar y descifrar: $m = K_{AB}(K_{AB}(m))$.
- **Algoritmos**:
  - **DES** (1977): bloques de 64 bits, clave de **56 bits**, hoy rompible por fuerza bruta. **3DES** aplica DES tres veces con dos o tres claves distintas.
  - **AES** (2001, el reemplazo de DES): bloques de **128 bits**, claves de **128, 192 o 256 bits**. Es el estándar actual.
  - **De bloque** (DES, AES: cifran bloques de tamaño fijo) vs **de flujo** (RC4, ChaCha20: generan una secuencia pseudoaleatoria de bits y le hacen XOR al texto).
- **Modos de operación**: si cada bloque se cifra por separado (modo **ECB**), bloques de texto plano iguales dan bloques cifrados iguales y se filtran los patrones (el ejemplo famoso: el pingüino de Linux cifrado en ECB se sigue viendo). Por eso los bloques se **encadenan**: en modo **CBC**, a cada bloque se le hace XOR con el bloque cifrado anterior antes de cifrarlo, y el primero arranca con un vector inicial (IV) aleatorio.
- **Ventajas**: es **muy rápida** (órdenes de magnitud más que la asimétrica; los procesadores hasta tienen instrucciones especiales para AES) y usa claves cortas.
- **Desventajas**:
  - **Distribución de claves**: ¿cómo acuerdan la clave Alice y Bob, si todavía no tienen un canal seguro? Es el problema del huevo y la gallina.
  - **Escala mal**: si $N$ usuarios quieren hablar de a pares, hacen falta $\frac{N(N-1)}{2}$ claves (1000 usuarios → casi 500.000 claves).
  - **No da no repudio**, porque los dos tienen la misma clave.
- **Soluciones a la distribución**: un **KDC** (Key Distribution Center, como Kerberos), que es un servidor de confianza que comparte una clave con cada usuario y genera claves de sesión a pedido; o usar criptografía asimétrica para acordar la clave (ver abajo).

### Criptografía de clave pública o asimétrica (pregunta 110)
- Cada usuario tiene **un par de claves**: una **pública** $K^+$, que conoce todo el mundo, y una **privada** $K^-$, que solo tiene el dueño. Lo que cifra una solo lo descifra la otra: $K^-(K^+(m)) = m = K^+(K^-(m))$.
- **Requisito**: tiene que ser **computacionalmente inviable** sacar la privada a partir de la pública.
- **Dos usos**, según con qué clave se cifre:
  - **Confidencialidad**: Alice cifra con la **pública de Bob**. Solo Bob, que tiene la privada, lo puede leer.
  - **Firma / autenticación**: Alice cifra con **su propia privada**. Cualquiera lo puede descifrar con la pública de Alice, pero solo Alice pudo haberlo generado.
- **Pensalo así**: la clave pública es un **candado abierto** que le repartís a todo el mundo. Cualquiera puede cerrar una caja con tu candado, pero la llave para abrirla la tenés solo vos.

#### RSA (Rivest, Shamir y Adleman, 1977)
- Se basa en que **multiplicar dos primos grandes es fácil, pero factorizar el producto es inviable** (hasta donde se sabe).
- **Cómo se generan las claves**:
  1. Elegir dos primos grandes $p$ y $q$ (de 1024 bits cada uno, por ejemplo).
  2. Calcular $n = p \cdot q$ y $z = (p-1)(q-1)$.
  3. Elegir un $e < n$ que no tenga factores comunes con $z$.
  4. Elegir un $d$ tal que $e \cdot d \equiv 1 \pmod z$ (o sea, $e \cdot d - 1$ es divisible por $z$).
  5. Clave pública: $(n, e)$. Clave privada: $(n, d)$.
- **Cifrar**: $c = m^e \bmod n$. **Descifrar**: $m = c^d \bmod n$. Para firmar se hace al revés (primero con $d$, se verifica con $e$).
- **Ejemplo chiquito** (el de Kurose): $p=5$, $q=7$ → $n=35$, $z=24$. Se elige $e=5$ (no comparte factores con 24) y $d=29$ (porque $5 \cdot 29 = 145 = 6 \cdot 24 + 1$). Para el mensaje $m=12$: $c = 12^5 \bmod 35 = 248832 \bmod 35 = 17$. Para descifrar: $17^{29} \bmod 35 = 12$ ✓.
- **Por qué es seguro**: para sacar $d$ hace falta $z = (p-1)(q-1)$, y para eso hay que factorizar $n$. Con un $n$ de 2048 bits, no se puede en un tiempo razonable.

#### Diffie-Hellman (acuerdo de claves)
- Permite que dos partes **acuerden una clave secreta compartida hablando por un canal público**, sin haberse visto nunca.
- Son públicos un primo grande $p$ y una base $g$.
  1. Alice elige un secreto $a$ y manda $A = g^a \bmod p$.
  2. Bob elige un secreto $b$ y manda $B = g^b \bmod p$.
  3. Alice calcula $B^a \bmod p$ y Bob calcula $A^b \bmod p$. Los dos dan $g^{ab} \bmod p$: es **la misma clave**, y nunca viajó por la red.
- **Ejemplo**: $p=23$, $g=5$, $a=6$, $b=15$ → $A = 5^6 \bmod 23 = 8$, $B = 5^{15} \bmod 23 = 19$ → Alice: $19^6 \bmod 23 = 2$; Bob: $8^{15} \bmod 23 = 2$ ✓.
- Un espía ve $p$, $g$, $A$ y $B$, pero para sacar $a$ a partir de $A$ tendría que resolver el **problema del logaritmo discreto**, que es inviable con números grandes.
- **Debilidad: man-in-the-middle**. Diffie-Hellman solo no autentica a nadie. Trudy se pone en el medio, hace un intercambio con Alice y otro con Bob, y reenvía todo leyéndolo. La solución es **autenticar** los valores que se intercambian (firmarlos), y para eso hacen falta certificados.

#### Simétrica vs asimétrica: ventajas y desventajas (pregunta 6 del PDF 2)

| | Simétrica | Asimétrica |
|---|---|---|
| Claves | Una, compartida | Un par (pública y privada) por usuario |
| Velocidad | Muy rápida | Lenta (cientos a miles de veces más) |
| Distribución | El problema: la clave tiene que pasar por un canal seguro | La pública se puede publicar |
| Claves para $N$ usuarios | $N(N-1)/2$ | $2N$ ($N$ pares) |
| No repudio | No | Sí (con firma) |
| Largo típico de clave | 128–256 bits | 2048–4096 bits (RSA) |
| Problema propio | Compartir la clave | ¿Esta clave pública **es realmente** de Bob? → certificados |

- **El esquema que pide la pregunta**: A y B le quieren mandar información confidencial a C por una red insegura.
```
SIMÉTRICA: C comparte una clave distinta con cada uno
  A --[ AES(K_AC, m1) ]--> C      C descifra con K_AC
  B --[ AES(K_BC, m2) ]--> C      C descifra con K_BC
  K_AC y K_BC se tuvieron que acordar antes, por un canal seguro.
  (Si A y B usaran la misma clave, B podría leer lo que manda A.)

ASIMÉTRICA: C publica su clave pública K_C+ y guarda la privada K_C-
  A --[ RSA(K_C+, m1) ]--> C      C descifra con K_C-
  B --[ RSA(K_C+, m2) ]--> C      C descifra con K_C-
  No hubo que compartir ningún secreto antes, y B no puede leer m1.
```
- **Una ventaja y una desventaja de cada uno**: la simétrica es rápida, pero hay que distribuir la clave y hace falta una por cada par de usuarios. La asimétrica resuelve la distribución, pero es lenta y hay que confiar en que la clave pública sea de quien dice ser.
- **En la práctica se combinan (cifrado híbrido)**: la asimétrica (RSA o Diffie-Hellman) se usa **solo para acordar una clave de sesión**, y todo el tráfico se cifra después con esa clave en forma simétrica (AES). Se obtiene lo mejor de los dos: distribución fácil y velocidad. Así funcionan TLS, PGP, SSH e IPsec.

### Hash criptográfico (pregunta 115)
- Es una función $H(m)$ que toma un mensaje de **cualquier largo** y devuelve un **resumen (digest) de largo fijo**: 128 bits en MD5, 160 en SHA-1, 256 en SHA-256.
- **Propiedades que tiene que cumplir**:
  - Ser **rápida** de calcular.
  - Ser **de una sola vía**: dado un resumen $h$, tiene que ser inviable encontrar un $m$ con $H(m) = h$.
  - Ser **resistente a colisiones**: tiene que ser inviable encontrar dos mensajes distintos $m \neq m'$ con $H(m) = H(m')$. Las colisiones existen (hay infinitos mensajes y finitos resúmenes), pero no se tienen que poder *encontrar*.
  - **Efecto avalancha**: cambiar un solo bit del mensaje cambia más o menos la mitad de los bits del resumen.
- **El principio en que se basan MD5 y SHA es la integridad**: si el mensaje cambia aunque sea un bit, cambia el resumen, y no se puede fabricar otro mensaje con el mismo resumen. Funciona como la **huella digital** del mensaje.
- **Diferencia con el checksum y el CRC** (caps. 4 y 8): el CRC detecta errores **aleatorios** del canal, pero un atacante puede modificar el mensaje y fabricar otro con el mismo CRC sin esfuerzo (es una función lineal). Un hash criptográfico aguanta a un atacante que modifica **a propósito**.
- **Estado actual**: **MD5 y SHA-1 están rotos** (se encontraron colisiones en la práctica: MD5 en 2004 y SHA-1 en 2017). Hoy se usa SHA-256 o SHA-3.
- **Usos**: verificar la integridad de un archivo descargado (comparando contra el SHA-256 publicado), firma digital (se firma el hash) y guardar contraseñas (se guarda el hash con una "sal" aleatoria, nunca la contraseña).

#### MAC (Message Authentication Code)
- Un hash solo no alcanza contra un atacante: Trudy cambia $m$ por $m'$ y manda $H(m')$. La solución es mezclar un **secreto compartido** $s$: Alice manda $m$ junto con $H(m + s)$. Bob recalcula $H(m + s)$ con su copia de $s$ y compara. Sin $s$, Trudy no puede fabricar un MAC válido.
- Da **integridad + autenticación del origen** (solo alguien que tiene $s$ pudo generarlo), pero **no da no repudio** (Bob también tiene $s$).
- El estándar es **HMAC**. No hace falta cifrar nada, solo calcular un hash, así que es barato.

### Firma digital (preguntas 112 y 113)
- **Objetivo**: lo mismo que una firma manuscrita. Tiene que ser **verificable** por cualquiera e **imposible de falsificar**: prueba que Alice, y nadie más, produjo o aprobó el documento. Da **autenticación, integridad y no repudio**.
- **Se firma el hash, no el mensaje entero**, porque cifrar con clave pública es lento.
- **Emisor (Alice)**:
  1. Calcula $h = H(m)$ (con SHA-256, por ejemplo).
  2. Lo cifra con **su clave privada**: $\text{firma} = K_A^-(H(m))$.
  3. Manda $m$ junto con la firma. Si además quiere confidencialidad, cifra todo con la pública de Bob o con una clave de sesión.
- **Receptor (Bob)**:
  1. Descifra la firma con la **clave pública de Alice**: $K_A^+(\text{firma}) = H(m)$.
  2. Calcula él mismo $H(m)$ sobre el mensaje que recibió.
  3. Si los dos coinciden, el mensaje **no se modificó** (integridad) y **lo firmó Alice** (solo ella tiene $K_A^-$). Alice no puede negarlo después (**no repudio**): Bob puede mostrarle $m$ y la firma a un juez, que la verifica con la pública de Alice.
- **Algoritmos (pregunta 112)**: **RSA** con un hash (SHA-256), **DSA** y **ECDSA** (curvas elípticas). Para el final alcanza con "RSA sobre un hash SHA".
- **No repudio, emisor y receptor (pregunta 113)**: el mecanismo es la firma digital, con los pasos de arriba. Lo importante es la **asimetría**: la clave con la que se firma la tiene **solo el emisor**. Con una clave compartida (MAC) no hay no repudio, porque el receptor podría haber fabricado el mensaje. Para que el emisor tampoco pueda decir "esa clave pública no es mía", la pública tiene que estar **certificada** por una CA.
  - Si además se quiere que el **receptor** no pueda negar haberlo **recibido**, el receptor devuelve un **acuse de recibo firmado** con su propia privada (sobre el hash del mensaje).

### Certificados y autoridades certificantes (PKI)
- **El problema de la asimétrica**: si Trudy le manda a Bob **su** clave pública diciendo "soy Alice", todo se cae (man-in-the-middle). ¿Cómo sé que una clave pública es de quien dice ser?
- **Autoridad Certificante (CA)**: una entidad de confianza que verifica la identidad de alguien y **firma digitalmente** (con su propia privada) un **certificado** que dice "la clave pública $K^+$ pertenece a `www.banco.com`".
- **Certificado X.509**: nombre del dueño, su clave pública, quién lo emitió (la CA), período de validez, número de serie y la **firma de la CA**.
- **Verificación**: el navegador y el sistema operativo ya traen instaladas las claves públicas de las **CAs raíz**, y con ellas se verifica la firma del certificado. En general hay una **cadena**: CA raíz → CA intermedia → certificado del sitio.
- Si una CA es comprometida (pasó con DigiNotar en 2011), puede emitir certificados falsos que parecen válidos. Para eso existen los mecanismos de **revocación** (listas CRL y el protocolo OCSP).

### Seguridad en cada capa (pregunta 109)

| Capa | Mecanismos | Qué protege |
|---|---|---|
| Física | Cables con gas a presión monitoreada (si los pinchan, baja la presión y salta una alarma); fibra óptica (difícil de pinchar sin que se note); **spread spectrum** (cap. 3: sin conocer la secuencia, la señal parece ruido) | Que no se intercepte el medio |
| Enlace | **WPA2 / WPA3** en Wi-Fi (WEP, el original, está roto); **802.1X** (autenticación antes de habilitar el puerto) | Un solo salto: entre el host y el access point o switch |
| Red | **IPsec** (cifra y autentica datagramas IP), **VPNs**, firewalls de filtrado de paquetes | Todo el tráfico IP entre dos hosts o dos redes, sin que las aplicaciones se enteren |
| Transporte | **TLS/SSL** (HTTPS, IMAPS, SMTPS...) | Una conexión entre dos procesos |
| Aplicación | **PGP / S/MIME** (mail), **SSH**, **DNSSEC** | Cada mensaje de punta a punta, incluso frente a los servidores intermedios |

- **Trade-off**: cuanto más abajo, más tráfico protege sin que las aplicaciones se enteren, pero es más grueso (no distingue usuarios ni aplicaciones). Además, en capa 2 se protege **un solo salto**: el access point descifra, y de ahí en adelante el paquete sigue como venía. Cuanto más arriba, más específico y **end-to-end**, pero cada aplicación lo tiene que implementar.

#### TLS (antes SSL)
- Corre **arriba de TCP** (necesita un transporte confiable) y **abajo de la aplicación**. La app usa un "socket seguro" casi igual que un socket TCP común. HTTPS es HTTP sobre TLS, en el puerto 443.
- Da **confidencialidad, integridad y autenticación del servidor** (y, opcionalmente, del cliente).
- **Handshake**, simplificado:
  1. Cliente → servidor: "hola", las versiones y algoritmos que soporta (*cipher suites*) y un **nonce** (un número aleatorio que se usa una sola vez).
  2. Servidor → cliente: los algoritmos elegidos, su **certificado** firmado por una CA y su propio nonce.
  3. El cliente **verifica el certificado** con las claves de las CAs que trae instaladas. Ahora sabe que la clave pública es realmente del servidor.
  4. Acuerdan un **secreto compartido** con criptografía asimétrica. En las versiones viejas, el cliente generaba un secreto y lo mandaba cifrado con la pública RSA del servidor. En TLS 1.3 se usa **Diffie-Hellman efímero**, autenticado con la firma del servidor.
  5. A partir de ese secreto y de los nonces, los dos derivan las **claves de sesión simétricas**: unas para cifrar con AES y otras para el MAC, distintas para cada sentido.
  6. Se intercambian un MAC de **todos los mensajes del handshake**. Si alguien en el medio modificó algo (por ejemplo, borró de la lista los algoritmos fuertes), se detecta.
- **Después del handshake**, los datos viajan en **registros** cifrados con AES y con un MAC que incluye un **número de secuencia**, lo que protege contra el replay y el reordenamiento de registros. Los **nonces** del handshake evitan que se pueda repetir un handshake entero grabado.
- Es el ejemplo más claro de **cifrado híbrido**: asimétrica para autenticar y acordar la clave, simétrica para los datos.
- **Forward secrecy** (gracias al DH efímero): si mañana alguien roba la clave privada del servidor, igual no puede descifrar las sesiones que grabó hoy, porque las claves de sesión salieron de valores DH que ya se descartaron.

#### IPsec
- Seguridad **en capa de red**: protege datagramas IP entre dos hosts, entre un host y un router, o entre dos routers. Es transparente para transporte y aplicación: protege TCP, UDP, ICMP o lo que venga.
- **Dos protocolos**:
  - **AH** (Authentication Header): **autenticación del origen e integridad**, pero **no confidencialidad** (no cifra).
  - **ESP** (Encapsulating Security Payload): **confidencialidad** (cifra) además de autenticación e integridad. Es el que se usa en la práctica.
  - **Ojo con el PDF 2**: dice que AH da no repudio. Como AH usa claves compartidas (HMAC), en sentido estricto no lo da (ver la diferencia entre MAC y firma).
- **Dos modos**:
  - **Transporte**: protege solo el payload; el header IP original queda como está. Se usa host a host.
  - **Túnel**: cifra **el datagrama original entero**, incluidas las IPs reales, y lo mete adentro de un datagrama IP nuevo entre los dos gateways. Así funcionan las **VPN**: dos sucursales unidas por Internet como si fueran una red privada.
- Antes de mandar datos se establece una **SA** (Security Association): una "conexión" lógica en un solo sentido, con los algoritmos, las claves y un número de secuencia. Se negocia con el protocolo **IKE**.

#### PGP (mail seguro)
- Seguridad **de punta a punta para el mail**: los servidores intermedios no pueden leerlo. Combina todo lo anterior:
  1. Alice firma: $K_A^-(H(m))$.
  2. Genera al azar una clave de sesión simétrica $K_S$ y cifra con ella el mensaje y la firma.
  3. Cifra $K_S$ con la pública de Bob, $K_B^+$, y manda todo junto, convertido a base64 para que pueda viajar por SMTP.
  4. Bob descifra $K_S$ con su privada, con eso descifra el mensaje, y verifica la firma con la pública de Alice.
- Da confidencialidad, integridad, autenticación y no repudio. En lugar de CAs usa una **red de confianza** (*web of trust*): los usuarios firman las claves de la gente que conocen.

### Firewalls
- Aíslan la red interna de Internet: dejan pasar algunos paquetes y bloquean otros, según una **política**.
- **Filtrado de paquetes sin estado**: decide paquete por paquete mirando los headers IP, TCP y UDP: IPs de origen y destino, protocolo, puertos y flags de TCP. Ejemplos de reglas: "bloquear los SYN que entran, salvo al puerto 80 del servidor web"; "bloquear todo UDP salvo DNS". Las reglas se evalúan en orden (como una ACL).
- **Con estado (stateful)**: lleva una tabla de las conexiones TCP abiertas, y deja entrar un paquete de afuera solo si pertenece a una conexión que inició alguien de adentro.
- **Gateway de aplicación (proxy)**: mira el contenido a nivel aplicación. Por ejemplo, que solo ciertos usuarios puedan hacer SSH hacia afuera, o filtrar URLs.
- **IDS / IPS** (sistemas de detección o prevención de intrusos): inspeccionan el contenido de los paquetes buscando firmas de ataques conocidos o comportamientos raros.
- **Limitaciones**: no ven el IP spoofing (confían en la IP de origen) y no frenan lo que entra por un servicio permitido (un mail con malware entra por el puerto 25).

### Ataques típicos
- **Sniffing**: capturar el tráfico de un medio compartido (un Wi-Fi abierto, un hub). Defensa: cifrar.
- **IP spoofing**: mandar paquetes con una IP de origen falsa. Funciona porque nadie verifica la IP de origen: los routers solo miran el destino. Defensa: que los ISPs filtren en el ingreso los paquetes con IPs de origen que no son de su red, y autenticación criptográfica (IPsec).
- **Man-in-the-middle**: Trudy se mete entre Alice y Bob y retransmite todo (por ejemplo, con ARP spoofing en una LAN, con un Diffie-Hellman sin autenticar o con un certificado falso). Defensa: autenticación con certificados.
- **Replay**: grabar un mensaje legítimo (un login, una orden de pago) y repetirlo más tarde. Defensa: **nonces** y números de secuencia.
- **DoS / DDoS**: agotar algún recurso de la víctima (ancho de banda, CPU, memoria). Un DDoS se hace desde miles de máquinas a la vez (una botnet).
  - **SYN flood** (pregunta 96; pregunta 15 del PDF 2): el atacante manda miles de SYN, con IPs de origen falsas, y nunca completa el 3-way handshake. El servidor reserva memoria para cada conexión **a medio abrir** hasta que se le llena la cola y empieza a rechazar a los clientes legítimos. **Defensa: SYN cookies**. Al recibir un SYN, el servidor **no guarda ningún estado**: mete la información de la conexión adentro de su número de secuencia inicial (un hash de las IPs, los puertos, un secreto y la hora). Si después llega el ACK con ese número + 1, el servidor reconstruye la conexión a partir de él. Un atacante que falsificó su IP nunca recibe el SYN-ACK, así que no puede completarlo.
  - **Amplificación** (con DNS o NTP): consultas chicas con la IP de origen falsificada (la de la víctima) hacen que los servidores le manden respuestas grandes a la víctima.
- **DNS cache poisoning**: meterle registros falsos a la caché de un resolver para mandar a sus usuarios a un sitio trucho (cap. 9). Defensa: IDs y puertos aleatorios, DNSSEC.

### ¿Existe un sistema perfectamente seguro? (pregunta 114; pregunta 13 del PDF 2)
- **Sí: el one-time pad** (cifrado de Vernam con clave de un solo uso). Se hace XOR del texto plano con una clave que tiene que ser:
  1. **totalmente aleatoria**,
  2. **tan larga como el mensaje**,
  3. **usada una sola vez**.
- **Shannon (1949)** demostró que tiene **secreto perfecto**: el texto cifrado **no da ninguna información** sobre el texto plano, o sea $P(m \mid c) = P(m)$. Para cualquier cifrado $c$ y cualquier mensaje $m$ del mismo largo existe una clave que transforma $m$ en $c$, así que "ATACAR AL ALBA" y "RETIRADA YA!!" son igual de probables. Ni con poder de cómputo infinito se puede romper.
- **Conexión con el cap. 2**: en términos de entropía, $H(M \mid C) = H(M)$: ver el cifrado no reduce en nada la incertidumbre sobre el mensaje. Shannon también probó que para lograrlo hace falta $H(K) \geq H(M)$: **la clave tiene que tener al menos tanta entropía como el mensaje**. Por eso tiene que ser igual de larga y aleatoria.
- **¿Se usa en redes?** Casi nunca, porque solo traslada el problema. Para mandar $n$ bits en secreto, antes hay que haber compartido $n$ bits de clave por un **canal seguro**... y si tenías ese canal, mandabas el mensaje por ahí. Además, reusar la clave lo rompe: $c_1 \oplus c_2 = m_1 \oplus m_2$ (la clave se cancela). Se usó en ámbitos diplomáticos y militares (por ejemplo, en la línea directa entre Washington y Moscú durante la Guerra Fría).
- Todo lo que se usa en la práctica (AES, RSA) tiene **seguridad computacional**: en teoría se puede romper, pero con la tecnología actual llevaría muchísimo más que la edad del universo.

### Ideas clave para el final
- **Las cuatro grandes**: **confidencialidad** (cifrado), **integridad** (hash con MAC o firma), **autenticación** (MAC, firmas, certificados) y **no repudio** (firma con clave privada). A eso se suma la **disponibilidad** (contra DoS).
- **Simétrica**: rápida, pero el problema es distribuir la clave. **Asimétrica**: resuelve la distribución, pero es lenta y hay que confiar en que la pública sea de quien dice (certificados). En la práctica se usa un **esquema híbrido**: asimétrica para acordar una clave de sesión y simétrica para los datos (TLS, PGP, IPsec, SSH).
- **Qué clave se usa para qué**: para cifrar algo para Bob, la pública de Bob. Para firmar como Alice, la privada de Alice. Para verificar una firma de Alice, la pública de Alice.
- **Hash** (MD5, SHA) = integridad. Solo no alcanza contra un atacante: hace falta un MAC (con un secreto compartido) o una firma (con la privada). MD5 y SHA-1 están rotos.
- **Firma digital** = $K_A^-(H(m))$ → integridad + autenticación + no repudio.
- Se puede poner seguridad en **cualquier capa**. Más abajo protege todo, pero es menos específica y no es end-to-end (el Wi-Fi solo protege un salto). Más arriba es end-to-end, pero cada aplicación la tiene que implementar.
- **One-time pad** = el único perfectamente seguro (Shannon), pero impráctico por la distribución de la clave.

**Guía rápida de las preguntas de práctica de Seguridad** (`Preguntas_de_Final_de_Redes.pdf`, preguntas 96 y 109–116; y `Preguntas_Redes_Final.pdf`, preguntas 6, 6b, 13 y 15):

| # | Pregunta | Dónde está |
|---|---|---|
| 96 | DoS con TCP | Ataques típicos → SYN flood (también va en el cap. 8) |
| 109 | Seguridad en las distintas capas | Seguridad en cada capa (tabla) |
| 110 | Algoritmo de clave pública y privada | Criptografía de clave pública + RSA |
| 111 | Conceptos principales de seguridad | Propiedades que se buscan |
| 112 | Firma digital y su algoritmo | Firma digital (RSA, DSA o ECDSA sobre un hash SHA) |
| 113 | No repudio: emisor y receptor | Firma digital (pasos del emisor y del receptor + acuse firmado) |
| 114 | ¿Hay un sistema perfectamente seguro? | One-time pad |
| 115 | Principio de MD5 y SHA | Hash criptográfico (integridad) |
| 116 | Qué está obsoleto del mail | Cap. 9 → Qué está obsoleto del mail |
| PDF 2, #6 | Esquemas simétrica vs clave pública (A y B → C) | Simétrica vs asimétrica (esquemas + tabla) |
| PDF 2, #6b | Confidencialidad, integridad, autenticación y no repudio | Propiedades que se buscan + diferencias finas |
| PDF 2, #13 | Sistemas perfectamente seguros según Shannon | One-time pad |
| PDF 2, #15 | Vulnerabilidad del establecimiento de conexión TCP | Ataques típicos → SYN flood y SYN cookies |
