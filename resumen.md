# Resumen Final — Teoría de las Comunicaciones

> Construido en conjunto durante las sesiones de estudio. Cada sección se completa a medida que la vamos viendo.

## Índice
1. [Introducción](#1-introducción)
2. [Teoría de la Información](#2-teoría-de-la-información)
3. [Nivel Físico](#3-nivel-físico)
4. [Nivel de Enlace: Protocolos Punto a Punto](#4-nivel-de-enlace-protocolos-punto-a-punto)
5. Nivel de Enlace: Protocolos de Acceso Múltiple
6. Nivel de Red: Ruteo
7. Nivel de Red: IP
8. Nivel de Transporte *(no está en el resumen fuente — reconstruir)*
9. Nivel de Aplicación *(no está en el resumen fuente — reconstruir)*
10. Seguridad en Redes *(no está en el resumen fuente — reconstruir)*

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
*(pendiente)*

## 6. Nivel de Red: Ruteo
*(pendiente)*

## 7. Nivel de Red: IP
*(pendiente)*

## 8. Nivel de Transporte
*(pendiente — no está en el PDF fuente, reconstruir con apuntes)*

## 9. Nivel de Aplicación
*(pendiente — no está en el PDF fuente, reconstruir con apuntes)*

## 10. Seguridad en Redes
*(pendiente — no está en el PDF fuente, reconstruir con apuntes)*
