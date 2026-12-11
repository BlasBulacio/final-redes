# Finales de Teoría de las Comunicaciones (Redes) — Preguntas y Respuestas

> **Fuente**: [CubaWiki – Teoría de las Comunicaciones › Finales](https://www.cubawiki.com.ar/index.php/Teor%C3%ADa_de_las_Comunicaciones#Finales). Incluye las 44 páginas de finales (Castro y Righetti), el PDF del final del 25/10/2018 y la página "Preguntas de final varias". Scrapeado el 11/12/2026.
>
> **Cómo está organizado**
> - **Parte 1 — Finales por fecha**: cada final con sus preguntas tal como figuran en el wiki (o casi). Al lado de cada pregunta hay un link **→ [Xn]** a la respuesta.
> - **Parte 2 — Respuestas por tema**: como las preguntas se repiten muchísimo (Delay/RTT, entropía, Mathis, criptografía simétrica vs pública…), las respuestas están agrupadas **una sola vez por tema** y cubren todas las variantes.
>
> **Sobre las respuestas**: la mayoría de las páginas del wiki solo tienen los enunciados. Las respuestas de este documento son una síntesis propia, que incorpora las pocas respuestas que había en el wiki y corrige sus errores (marcados con ⚠️). Conviene contrastarlas con el Peterson y las clases.

## Índice de temas (Parte 2)

| | Tema | Respuestas |
|---|---|---|
| A | Teoría de la Información | [A1 Información](#a1) · [A2 Entropía](#a2) · [A3 Entropía de un texto](#a3) · [A4 Extensión](#a4) · [A5 Tipos de códigos / Kraft](#a5) · [A6 Longitud media ≥ H](#a6) · [A7 Huffman / compresión](#a7) · [A8 Conclusiones prácticas](#a8) · [A9 Diagrama y fórmulas](#a9) · [A10 Fuente + canal con ruido](#a10) · [A11 Capacidad de Shannon / BW](#a11) · [A12 Secreto perfecto / One-time pad](#a12) |
| B | Nivel físico | [B1 Ancho de banda](#b1) · [B2 Fourier / onda cuadrada](#b2) · [B3 Analógico vs digital](#b3) · [B4 Digitalización](#b4) · [B5 PCM / E1](#b5) · [B6 8 vs 16 bits](#b6) · [B7 Módem](#b7) · [B8 Sincrónico/asincrónico](#b8) |
| C | Performance | [C1 Delay y RTT](#c1) · [C2 Throughput/Delay/Potencia vs carga](#c2) · [C3 Ventana deslizante, T<W/C](#c3) · [C4 Mathis](#c4) · [C5 Throughput máximo de TCP](#c5) · [C6 Escenarios hogareños](#c6) |
| D | Enlace / LAN | [D1 TDM/FDM/estadística](#d1) · [D2 CSMA/CD vs CSMA/CA](#d2) · [D3 Nodo oculto/expuesto](#d3) · [D4 Dominios y VLAN](#d4) · [D5 Ethernet vs Token Ring](#d5) · [D6 Spanning Tree](#d6) · [D7 802.11](#d7) · [D8 WLAN + LAN 10 Mbps](#d8) · [D9 Control de errores N2/N3/N4](#d9) · [D10 Stop&Wait vs Sliding Window](#d10) · [D11 ARP](#d11) |
| E | Red / Ruteo | [E1 Circuitos vs paquetes](#e1) · [E2 Datagramas vs CV](#e2) · [E3 Fragmentación / MTU / MSS](#e3) · [E4 DV vs LS / RIP vs OSPF](#e4) · [E5 Congestión en N3 / leaky bucket](#e5) · [E6 RED](#e6) · [E7 QoS (IP / ATM)](#e7) · [E8 MPLS](#e8) · [E9 Varios N3](#e9) |
| F | Transporte / TCP | [F1 TCP/IP vs OSI](#f1) · [F2 UDP](#f2) · [F3 Puertos, seq, URG, opciones](#f3) · [F4 Establecimiento y cierre / dos ejércitos](#f4) · [F5 SYN flood](#f5) · [F6 Control de flujo](#f6) · [F7 Control de congestión](#f7) · [F8 RTO](#f8) · [F9 Teoría de control](#f9) · [F10 Equidad TCP vs UDP](#f10) · [F11 SCTP](#f11) · [F12 ¿Por qué seguimos con TCP?](#f12) |
| G | Aplicación | [G1 DNS](#g1) · [G2 Mail / SMTP / MIME](#g2) · [G3 HTTP orientado a texto](#g3) · [G4 Servidor de nombres vs procesos](#g4) |
| H | Seguridad | [H1 CIA + no repudio](#h1) · [H2 Simétrica vs pública](#h2) · [H3 Hash / integridad](#h3) · [H4 Firma digital](#h4) · [H5 IPsec/TLS/VPN](#h5) |
| I | Reflexivas | [I1 Qué te llevás / red de computadoras](#i1) |

## Temas más tomados (según la frecuencia en los finales)

1. **Diagrama del sistema de comunicaciones + $\bar L\ge H$, Shannon, entropía** ([A9](#a9)) y **entropía / máximo / ejemplo de 1 bit** ([A2](#a2)): aparecen en casi todos los finales de Castro.
2. **Criptografía simétrica vs pública con esquemas** ([H2](#h2)).
3. **Delay vs RTT y sus componentes** ([C1](#c1)).
4. **Dominio de broadcast vs colisión + VLAN** ([D4](#d4)), **CSMA/CD vs CSMA/CA** ([D2](#d2)), **nodo oculto/expuesto** ([D3](#d3)).
5. **Mathis** ([C4](#c4)), **RED como lazo cerrado** ([E6](#e6)), **equidad de TCP** ([F10](#f10)).
6. **Control de congestión TCP** ([F7](#f7)), **RTO** ([F8](#f8)), **establecimiento/cierre TCP** ([F4](#f4)).
7. **RIP vs OSPF / inundación confiable / conteo a infinito** ([E4](#e4)).
8. **TCP/IP vs OSI** ([F1](#f1)), **DNS** ([G1](#g1)).

---

# Parte 1 — Finales por fecha

## Mesa Castro

Castro toma un final escrito bastante tranquilo, de 2 horas. Las preguntas son directas: si se leyó el material, sale.

### Final del 11/09/2024
1. TDM, FDM y contención estadística. Explicarlas, hablar de su escalabilidad y de por qué son importantes en las LANs. → [D1](#d1)
2. Capacidad de Shannon, entropía y la desigualdad L ≥ H. Breve explicación, dar las unidades, hacer el gráfico de una comunicación y ubicar las fórmulas en las distintas etapas. → [A9](#a9), [A11](#a11), [A2](#a2), [A6](#a6)
3. Dominio de broadcast y de colisión. Explicar cada uno y decir qué artefactos separan cada dominio (switch, bridge y router). Explicar VLANs y cómo cambia el direccionamiento en capa 2 y 3. → [D4](#d4)
4. RED. Explicarlo y decir cómo se puede modelar como lazo cerrado. → [E6](#e6)

### Final del 20/07/2022
*Mesa de Castro y Righetti. Virtual y escrito, 2 h.*
1. Enumere y describa brevemente las capas del modelo TCP/IP de comunicaciones. Mencione al menos una tecnología o protocolo asociado a cada capa. Compare conceptualmente el modelo TCP/IP con el modelo OSI propuesto para los mismos objetivos. → [F1](#f1)
2. Realice un diagrama conceptual de un esquema de comunicaciones incluyendo emisor, receptor y canal, y las etapas intermedias que considere necesarias para ubicar conceptualmente las siguientes relaciones fundamentales: $L \ge H(S)$; $C = B\log_2(1+S/N)$; $H = \sum_k p_k \log_2(1/p_k)$. Para cada relación defina brevemente su significado, explicando las unidades de medición de cada magnitud interviniente. → [A9](#a9)
3. Explique sintéticamente la organización del espacio de nombres en DNS y describa sus dos tipos principales de mecanismos de consulta. → [G1](#g1)
4. Uno de los mecanismos que ayuda al control de la congestión es RED. ¿Podría explicar qué parte del mismo se puede modelar como un sistema de control de lazo cerrado? → [E6](#e6)

### Final del 17/02/2022
*Presencial y escrito, 2 h (solo estuvo Castro).*
1. Describir brevemente las capas del modelo TCP/IP. Mencionar al menos una tecnología o protocolo asociado a cada capa. Comparar conceptualmente TCP/IP con OSI. → [F1](#f1)
2. Diagrama conceptual de un esquema de comunicaciones (emisor, receptor, canal y etapas intermedias) ubicando $L \ge H(S)$, $C = B\log_2(1+S/N)$ y $H = \sum p_k \log_2(1/p_k)$. Explicarlas y dar las magnitudes. ¿Cuándo es máxima la entropía, en base a qué se define? Dar un ejemplo de una fuente cuya entropía máxima sea de 1 bit/símbolo. → [A9](#a9), [A2](#a2)
3. Explique la diferencia entre dominio de broadcast y dominio de colisión en una red LAN. Explique qué dispositivos de red son capaces de separarlos. Comente el concepto de la tecnología VLAN y cómo se ubica en el contexto del direccionamiento en capa 2 (enlace) y en capa 3 (red). → [D4](#d4)
4. Uno de los mecanismos que ayuda al control de la congestión es Random Early Detection (RED). ¿Podría explicar qué parte del mismo se puede modelar como un sistema de control de lazo cerrado? → [E6](#e6)

### Final del 18/11/2021
*Escrito virtual + un oral de 10 minutos con Righetti.*

**Oral** (probablemente le tocó algo distinto a cada alumno):
1. ¿Por qué se dice que TCP es equitativo? (No buscaba que se mencionara RED, sino que TCP en los hosts tiende a reducir el envío de todas las aplicaciones cuando hay congestión.) → [F10](#f10)
2. Diferencias entre los algoritmos de ruteo interno de nivel 3 (RIP, OSPF). → [E4](#e4)
3. ¿Por qué decimos que IP fragmenta? → [E3](#e3)
4. ¿Qué es la entropía de una fuente de información? → [A2](#a2)

**Escrito:**
1. Enumerar y describir brevemente las capas del modelo TCP/IP, con al menos una tecnología o protocolo por capa. Comparar con OSI. → [F1](#f1)
2. Explique el concepto de ancho de banda de un medio de transmisión. Explique cómo se lo relaciona mediante una ecuación con la capacidad máxima de transmisión binaria sobre un canal con ruido. → [B1](#b1), [A11](#a11)
3. Tu vecino de edificio y amigo, que estudia Física, contrató el mismo servicio de banda ancha que vos, por cable coaxial: "INTERNET 1000MB — velocidad de bajada hasta 1000 megas — módem WiFi — velocidad de subida hasta 30 megas". El cablemódem incluye un router WiFi 5 (IEEE 802.11ac) con un "Max Data Rate" de 7 Gbps. Tu amigo se queja de que los números no le dan con los tiempos que tarda en bajar unos videos de un sitio "pirata" vía FTP; vos decís que el servicio anda "de diez". ¿Qué explicación le darías de por qué no obtiene la performance que espera? → [C6](#c6)

### Final del 16/09/2021
*Escrito + un oral de 10 minutos con Righetti.*

**Oral:**
1. Control de congestión en TCP: Slow Start, Fast Retransmit / Fast Recovery y Additive Increase / Multiplicative Decrease. → [F7](#f7)
2. CSMA/CD y CSMA/CA. → [D2](#d2)
3. RIP y OSPF: en los algoritmos link-state, y en especial en OSPF, se dice que se realiza una "inundación confiable". ¿Podría explicar este concepto? (Porque manda un ACK, no por el TTL.) → [E4](#e4)
4. RTO, SRTT y RTTVAR: cómo se calculan. → [F8](#f8)
5. ¿Por qué decimos que IP fragmenta? → [E3](#e3)

**Escrito:**
1. RED: ¿qué parte se puede modelar como un sistema de control de lazo cerrado? → [E6](#e6)
2. Realice 2 esquemas que pongan en evidencia la diferencia entre el sistema de criptografía de clave simétrica y el de clave pública, para una comunicación entre dos usuarios A y B que necesitan enviar información confidencial a un tercer usuario C a través de una red insegura. Describa una ventaja y una desventaja de cada método. → [H2](#h2)
3. Explique la relación entre Delay y Round Trip Time y los principales elementos de retardo que los componen. Realice un diagrama de una topología genérica de red ubicando dónde ocurre cada uno. → [C1](#c1)
4. Se tiene una fuente de información S de memoria nula que produce n símbolos, cada uno con una probabilidad asociada Pi. En función de ellos describa la expresión de la entropía H(S). ¿Qué define la entropía y cuándo es máxima? Dé un ejemplo de una fuente con H máxima = 1 bit/símbolo. → [A2](#a2)

### Final del 10/08/2021
*Escrito, 2 h.*
1. Explique mediante Teoría de la Información la relación entre una fuente de datos aleatoria de memoria nula y la posibilidad de transmitir los símbolos generados por un canal binario sometido a ruido. → [A10](#a10)
2. Relación entre Delay y RTT y sus componentes de retardo, con un diagrama de topología genérica. → [C1](#c1)
3. Capas del modelo TCP/IP con protocolos, y comparación con OSI. → [F1](#f1)
4. Explique en forma concisa las diferencias fundamentales entre el control de acceso CSMA-CD y CSMA-CA. → [D2](#d2)
5. Explique por qué se considera que el mecanismo de control de congestión de TCP tiene un comportamiento "equitativo" cuando varios flujos comparten el mismo recurso (por ejemplo, varias aplicaciones TCP en distintos dispositivos de mi casa, todos usando el mismo router de acceso de banda ancha). → [F10](#f10)
6. Esquemas de criptografía de clave simétrica vs clave pública (A y B → C por una red insegura); una ventaja y una desventaja de cada uno. → [H2](#h2)

### Final del 10/06/2021
1. Explique sintéticamente la organización del espacio de nombres en DNS y describa sus dos tipos principales de mecanismos de consulta. → [G1](#g1)
2. Explique en forma concisa las diferencias fundamentales entre CSMA-CD y CSMA-CA. → [D2](#d2)
3. Explique la diferencia entre dominio de broadcast y dominio de colisión en una red LAN. → [D4](#d4)
4. Explique la diferencia entre los conceptos de confidencialidad, integridad, autenticación y no repudio en el contexto de la seguridad informática. → [H1](#h1)

### Final del 04/03/2021
**Escrito:**
1. En la liberación de una conexión TCP, ¿cómo se "resuelve" el problema de los dos ejércitos? → [F4](#f4)
2. Fuente de información S de memoria nula con un alfabeto de n símbolos, cada uno con probabilidad Pi. ¿Cómo se define la entropía de la fuente? ¿Qué interpretaciones puede darle? ¿Cuándo es máxima? Dé un ejemplo de una fuente con entropía máxima = 1 bit/símbolo. → [A2](#a2)
3. Dominio de broadcast vs dominio de colisión; dispositivos que los separan; VLAN en capa 2 y capa 3. → [D4](#d4)
4. Esquemas de clave simétrica vs clave pública (A y B → C); ventajas y desventajas. → [H2](#h2)

*Hubo además un oral con Castro, con pocas preguntas: congestión en TCP, etc.* → [F7](#f7)

### Final del 25/02/2021
*Fue oral con Castro (eran 3 alumnos). Solo preguntó TCP, control de congestión y control de flujo.* → [F7](#f7), [F6](#f6)

**El escrito:**
1. Dominio de broadcast vs colisión; dispositivos; VLAN en capa 2 y 3. → [D4](#d4)
2. Esquemas de clave simétrica vs clave pública (A y B → C); ventajas y desventajas. → [H2](#h2)
3. Capas del modelo TCP/IP con protocolos, y comparación con OSI. → [F1](#f1)
4. Describa mediante un diagrama de secuencia el establecimiento y el cierre de una conexión TCP entre un cliente y un servidor. Indique ambas secuencias de mensajes sobre la máquina de estados de TCP. → [F4](#f4)

### Final del 09/02/2021
1. Diagrama conceptual de un esquema de comunicaciones ubicando $L \ge H(S)$, $C = B\log_2(1+S/N)$ y $H = \sum p_k\log_2(1/p_k)$. → [A9](#a9)
2. Relación entre Delay y RTT, sus componentes, y un diagrama de topología genérica. → [C1](#c1)
3. Esquemas de clave simétrica vs clave pública (A y B → C); ventajas y desventajas. → [H2](#h2)
4. Mathis y coautores propusieron en 1997 una expresión para la performance en estado estacionario de TCP Reno: $BW = \frac{MSS\cdot C}{RTT\sqrt p}$, con C constante y p la probabilidad de error. Describa de forma simplificada la relación que guarda esta expresión con la dinámica de un protocolo de ventana deslizante. → [C4](#c4)

### Final del 09/10/2020
*Escrito: el mismo para todos, 2 h.*
1. Diagrama conceptual de un esquema de comunicaciones ubicando $L \le H(S)$ [sic], $C = B\log_2(1+S/N)$ y $H = \sum p_k\log_2(1/p_k)$. → [A9](#a9) (ojo: la relación correcta es $\bar L \ge H$)
2. Explique la diferencia entre los protocolos de acceso múltiple CSMA/CD y CSMA/CA, y muestre dos casos de tecnologías actuales que los implementan. → [D2](#d2)
3. Explique las diferencias entre los algoritmos de ruteo link-state y distance-vector. ¿Se pueden usar como protocolos de ruteo externo? → [E4](#e4)
4. ¿Qué impacto tienen el tamaño máximo de segmento, la tasa de errores y el RTT en la performance de TCP en estado estacionario? → [C4](#c4)

**Recopilación de preguntas del oral:**
1. ¿Qué es el delay y cómo se compone? → [C1](#c1)
2. ¿Se puede mejorar el tiempo de propagación? → [C1](#c1)
3. ¿Cómo funcionan los algoritmos de control de congestión de TCP? → [F7](#f7)
4. ¿Por qué, si hay mejores algoritmos de capa 4 y tanta investigación sobre otras opciones, seguimos usando TCP? → [F12](#f12)
5. ¿Cómo es la idea de clave pública y privada? → [H2](#h2)

### Final del 05/03/2020
1. Explique mediante Teoría de la Información la relación entre una fuente de datos aleatoria de memoria nula y la posibilidad de transmitir los símbolos generados por un canal binario sometido a ruido. → [A10](#a10)
2. Explique la relación entre Delay y RTT. Enumere los componentes del delay en una conexión, especificando cuáles suelen ser despreciables y cuáles significativos. Dé un ejemplo de una comunicación entre un emisor y un receptor con delays asimétricos (un caso en el que predomine un tipo de delay y otro en el que predomine otro). → [C1](#c1)
3. Describa los problemas del nodo oculto y del nodo expuesto en WiFi. → [D3](#d3)
4. Explique Random Early Detection y ubique su implementación en un diagrama de topología de red simple de lazo cerrado de TCP: dibujar un par de computadoras y routers, decir en cuáles se ejecuta RED y en cuáles no, y muy sintéticamente qué se ejecuta en los nodos que no corren RED. → [E6](#e6)

### Final del 27/02/2020
1. Fuente de memoria nula y transmisión por un canal binario con ruido (TI). → [A10](#a10)
2. Describa los procesos de establecimiento y cierre de una conexión TCP. → [F4](#f4)
3. Describa los problemas del nodo oculto y del nodo expuesto en WiFi. → [D3](#d3)
4. Explique la diferencia entre CSMA/CD y CSMA/CA y muestre dos tecnologías que los implementan. a) ¿A qué capa del modelo TCP/IP pertenecen? b) ¿Cómo podría un dispositivo interconectar dos nodos que usan uno y otro mecanismo? → [D2](#d2)

### Final del 20/02/2020
1. Fuente de memoria nula y transmisión por un canal binario con ruido (TI). → [A10](#a10)
2. Explique por qué TCP tiene un comportamiento "equitativo" comparado con UDP (apunta a la *fairness*, y a que TCP tiene control de congestión y UDP no). → [F10](#f10)
3. Explique la diferencia entre dominio de broadcast y de colisión en una LAN, y cómo se puede usar el direccionamiento IP para conectar distintas LANs. → [D4](#d4)
4. CSMA/CD vs CSMA/CA, con dos tecnologías. a) ¿A qué capa pertenecen? b) ¿Cómo interconectar dos nodos que usan uno y otro? → [D2](#d2)

### Final del 16/08/2019
1. Explicar el ancho de banda y relacionarlo con la capacidad teórica de un canal (teorema de Shannon). → [B1](#b1), [A11](#a11)
2. Mostrar la relación entre Delay y RTT. Comentar la composición del delay. Hacer un esquema con los elementos que lo componen. → [C1](#c1)
3. Hacer un esquema de clave pública y clave privada y describirlos. Dar ventajas y desventajas. → [H2](#h2)
4. Mostrar la expresión de Mathis y relacionarla con la dinámica del protocolo de ventana deslizante. → [C4](#c4)

### Final del 14/06/2019
1. Diferencias entre RIP y OSPF. → [E4](#e4)
2. Definir dominio de colisión y de broadcast. → [D4](#d4)
3. Diferencias entre CSMA/CA y CSMA/CD. → [D2](#d2)
4. Graficar el throughput y el delay en función de la carga del sistema. Explicar por qué los gráficos tienen esa forma. → [C2](#c2)

### Final del 17/05/2019
1. Diferencias entre RIP y OSPF. → [E4](#e4)
2. Explicar Random Early Detection. → [E6](#e6)
3. Explicar el teorema de la capacidad de Shannon (dar una interpretación). → [A11](#a11)
4. Enumerar todos los tiempos que hay que considerar para calcular el tiempo desde que un paquete sale del emisor hasta que llega al receptor en una red IP genérica ($T_{tx} + T_{prop} + T_{cola} + T_{proc}$). → [C1](#c1)

### Final del 26/04/2019
1. ¿En qué categorías entran RIP y OSPF? Explicar las diferencias. → [E4](#e4)
2. Diagrama conceptual de un esquema de comunicaciones ubicando $\bar L \ge H(S)$, $C = B\log_2(1+S/N)$ y $H = \sum_{k=0}^{K-1}p_k\log_2(1/p_k)$. Para cada relación, definir su significado y las unidades. → [A9](#a9)
3. Explicar los dominios de broadcast y de colisión. Cómo se separan. Qué es una VLAN y cómo funciona en capa 2 y capa 3. → [D4](#d4)
4. Explicar RED. Cómo sería un sistema de lazo cerrado. → [E6](#e6)

### Final del 07/03/2019
1. Explicar el teorema de la capacidad de Shannon (dar una interpretación y explicar las unidades de cada magnitud). → [A11](#a11)
2. Explicar cómo se establece y cómo se libera una conexión TCP. → [F4](#f4)
3. Explicar el problema del nodo oculto en WiFi y qué consecuencias podría tener. → [D3](#d3)
4. Explicar clave simétrica y clave pública. Discutir ventajas y desventajas. → [H2](#h2)

### Final del 25/10/2018 (PDF; Castro y Righetti)
*(En el wiki figura como "25/08/2018", pero el PDF dice 25 de octubre de 2018.)*
1. Diagrama conceptual de un esquema de comunicaciones ubicando $\bar L\ge H(S)$, $C=B\log_2(1+S/N)$ y $H=\sum_{k=0}^{K-1}p_k\log_2(1/p_k)$. Para cada relación, su significado y unidades. → [A9](#a9)
2. Describa mediante un diagrama de secuencia el establecimiento y el cierre de una conexión TCP entre un cliente y un servidor. Indique ambas secuencias sobre la máquina de estados de TCP (CLOSED, LISTEN, SYN_RCVD, SYN_SENT, ESTABLISHED, FIN_WAIT_1, FIN_WAIT_2, CLOSING, TIME_WAIT, CLOSE_WAIT, LAST_ACK). → [F4](#f4)
3. Esquemas de clave simétrica vs clave pública (A y B → C por una red insegura); una ventaja y una desventaja de cada método. → [H2](#h2)
4. En los algoritmos de ruteo link-state, y en especial en OSPF, se dice que se realiza una "inundación confiable". ¿Podría explicar este concepto? → [E4](#e4)

---

## Mesa Righetti

Righetti suele tomar una parte oral y otra escrita. En el oral te lleva a recorrer el Pabellón 1 mientras te hace preguntas de cualquier tema. Si aprobás el oral, aprobaste el final, y el escrito es para levantar la nota.

### Final del 26/07/2024
*Online y escrito, sin oral.*

**Consigna**: tu casa tiene varios dormitorios y un servicio de Internet por fibra óptica de 100 Mbps de bajada y 10 Mbps de subida. Todas las casas de tu manzana contrataron el mismo servicio, que incluye un módem con WiFi 4 y Ethernet de 1 Gbps. WiFi 4 (IEEE 802.11n) llega como máximo teórico a 450 Mbps en 2,4 GHz y a 900 Mbps en 5 GHz, con 3 antenas (3x3 MIMO). Dos personas usan Internet por WiFi desde sus computadoras en sus dormitorios; vos estás en un escritorio, también por WiFi; y otras dos personas usan el celular por WiFi en el jardín. Estás descargando un archivo de 800 GB de un servidor en Estados Unidos y la velocidad te parece "lenta" en comparación con los 100 Mbps contratados.
1. ¿Qué escenarios podrían estar afectando el rendimiento y haciendo que la descarga sea más lenta de lo esperado? Analizá los posibles factores, teniendo en cuenta que estás usando FTP para bajar el archivo. → [C6](#c6)
2. Cuando entrás a Netflix percibís una performance mejor, aunque, igual que FTP, corre sobre TCP. → [C6](#c6)

### Final del 27/07/2023
*Presencial y oral.*
1. ¿Qué te llevás de la materia? → [I1](#i1)
2. De lo visto en la materia, ¿cuál fue el mayor aporte de Shannon? (El alumno habló de la capacidad y agregó la idea del one-time pad.) → [A12](#a12), [A11](#a11)
3. ¿Qué significa ancho de banda? (No confundir con tasa de transferencia.) → [B1](#b1)
4. Control de congestión (Slow Start, Congestion Avoidance, FR/FR). → [F7](#f7)
5. Timeout en TCP. → [F8](#f8)

### Final del 22/12/2021
*Virtual, solo escrito, con la cámara prendida. Había que resolver 5 de los 7 ejercicios (se podían hacer más para compensar errores).*
1. Explique el concepto de ancho de banda de un medio de transmisión. Explique cómo se lo relaciona mediante una ecuación con la capacidad máxima de transmisión binaria sobre un canal con ruido. → [B1](#b1), [A11](#a11)
2. Fuente S de memoria nula con n símbolos de probabilidad Pi: ¿cómo se define la entropía? ¿Qué interpretaciones tiene? ¿Cuándo es máxima? Dé un ejemplo con H máxima = 1 bit/símbolo. → [A2](#a2)
3. Relación entre Delay y RTT y sus componentes, con un diagrama de topología genérica. → [C1](#c1)
4. CSMA/CD vs CSMA/CA, con dos tecnologías actuales. ¿A qué capa del modelo TCP/IP pertenecen? ¿Cómo podría un dispositivo interconectar 2 nodos que usan uno y otro mecanismo? → [D2](#d2)
5. ¿Por qué el control de congestión de TCP es "equitativo" (varias aplicaciones TCP desde distintos dispositivos detrás del mismo router)? → [F10](#f10)
6. Mathis (1997): $BW = MSS\cdot C/(RTT\sqrt p)$. Relación con la dinámica de un protocolo de ventana deslizante. → [C4](#c4)
7. Esquemas de clave simétrica vs clave pública (A y B → C); ventajas y desventajas. → [H2](#h2)

### Final del 08/08/2017
1. Explique la diferencia entre dominio de broadcast y dominio de colisión en una LAN. Explique qué dispositivos son capaces de separarlos. Comente el concepto de VLAN y cómo se ubica en el direccionamiento de capa 2 y capa 3. → [D4](#d4)
2. El diagrama presenta un canal de comunicación digital y las ecuaciones fundamentales que lo caracterizan según la Teoría de la Información: $I=\log_2(1/p_k)$; $H=\sum P_k\log_2(1/p_k)$; $\bar L\ge H(S)$; $C=B\log_2(1+S/N)$; $\frac{H(S)}{T_s}\le\frac{C}{T_c}$. Explique el nombre, el significado y la unidad de las magnitudes I, U [sic], L, C y B. Explique el sentido de cada una de las 3 igualdades y las 2 desigualdades. Cuando corresponda, identifíquelas con el nombre del teorema asociado. → [A9](#a9), [A10](#a10)
   - *Nota del wiki*: la última ecuación (teorema de codificación de canal) apenas se menciona en una slide. $T_s$ es cada cuánto se emite un símbolo, $T_c$ cada cuánto se usa el canal, y acá **C está en bits por uso del canal** (no en bits/s, como la capacidad).
3. Explique el concepto detrás de la regla empírica $T < \frac{W}{C}$ en el contexto de un mecanismo de ventana deslizante. Asigne nombres y unidades a cada magnitud. Dibuje un diagrama cualitativo de la evolución temporal típica de W en el control de congestión de TCP. → [C3](#c3)
4. Explique la diferencia entre el problema del nodo oculto y el del nodo expuesto en redes inalámbricas. → [D3](#d3)

### Final del 21/06/2017
1. Se tiene una fuente de información S de memoria nula que produce n símbolos con probabilidades $P_i$, cuya entropía es $H(S)=\sum -P_i\log_2 P_i$. ¿Qué define la entropía? Si la fuente de información es un archivo de texto con únicamente 28 caracteres, ¿cuándo es máxima? Dada esa fuente, ¿se la puede modelar como otra fuente de menor entropía? → [A3](#a3), [A2](#a2)
2. Un servicio de banda ancha ADSL ("12 megas") da acceso a Internet. A través de un AP WiFi IEEE 802.11n (conectado por Ethernet FD de 100 Mbps al HGW de la figura) brinda conectividad a otros dispositivos WiFi del hogar. La PC se conecta al HGW por Ethernet FD de 100 Mbps. Hay que bajar un archivo de 2 GB: ¿uso la PC o una notebook con WiFi? → [C6](#c6)
3. Los mecanismos de acceso al medio de Ethernet y WiFi son protocolos de acceso aleatorio, pero difieren por el tipo de medio. Explique las diferencias fundamentales entre la MAC de 802.3 y la de 802.11. → [D2](#d2)

### Final del 10/03/2017
*(Es el mismo que el de la semana anterior.)*
1. ADSL "1 Giga". El módem ADSL está conectado a un AP WiFi 802.11ac wave 1 por Ethernet full duplex de 100 Mbps (todo el conjunto es la "caja" HGW). La PC se conecta al HGW por Ethernet full duplex de 100 Mbps. Hay que transferir un archivo de 2 GB: ¿uso la PC o una notebook con WiFi? ¿Qué significa "1 Giga"? ¿Es simétrico? Queremos transferir un archivo de 10 GB desde un servidor en EE.UU. a la notebook: ¿cuánto estimamos que tarda (en orden de magnitud)? ¿Cuál es el RTT al servidor? Si el upstream está ocupado por aplicaciones P2P, ¿en qué afecta? ¿El WiFi es un cuello de botella? → [C6](#c6)
2. En los algoritmos de ruteo link-state, en especial OSPF, se dice que se realiza un cálculo centralizado. Explique a qué se refiere. → [E4](#e4)
3. Explicar el mecanismo de CSMA/CA de la figura. → [D2](#d2)
4. Mathis et al. proponen $perf = \frac{MSS\cdot C}{RTT\sqrt p}$ para la performance de TCP Reno. ¿Guarda alguna relación con el análisis que se hace del protocolo de ventana deslizante a nivel de enlace? → [C4](#c4)
5. Explique, desde el punto de vista de la teoría de control, cómo actúan el mecanismo de timeout de retransmisión y el control de congestión de TCP. → [F9](#f9), [F8](#f8), [F7](#f7)

### Final del 03/03/2017
*(Es el único con respuestas en el wiki; acá están integradas y corregidas.)*
1. ADSL "1 Giga" con AP 802.11ac wave 1 y Ethernet FD de 100 Mbps: ¿PC o notebook para 2 GB? ¿Qué significa "1 Giga", es simétrico? Transferencia de 10 GB desde EE.UU.: tiempo estimado, RTT, efecto del P2P en el upstream, ¿el WiFi es cuello de botella? → [C6](#c6)
2. En los algoritmos de ruteo distance-vector, en especial RIP, se dice que se realiza un cálculo distribuido. Explique a qué se refiere. → [E4](#e4)
3. En la liberación de una conexión TCP, ¿cómo se "resuelve" el problema de los dos ejércitos? ¿Cuál es el tiempo de vida máximo de un segmento? → [F4](#f4)
4. Explicar el mecanismo de CSMA/CA de la figura. → [D2](#d2)
5. Mathis: ¿guarda relación con el análisis de la ventana deslizante a nivel de enlace? → [C4](#c4)
6. Un transmisor emite una señal cuadrada de ±5 V y 100 MHz, que se inyecta en un canal con frecuencia de corte inferior de 0 Hz y superior de 120 MHz. ¿Qué forma de onda llega aproximadamente al receptor? (La figura muestra los primeros términos de la serie de Fourier.) Explique el ancho de banda de un medio de transmisión. → [B2](#b2), [B1](#b1)
7. Las centrales telefónicas se interconectan mediante troncales digitales. El troncal mínimo es el E1, que permite multiplexar 32 canales de voz. Se usa PCM, tomando 4 kHz como ancho de banda de la voz. Describa los procesos que intervienen en PCM y cuál debe ser la velocidad de transmisión de un E1. Para transportar señales digitales por las centrales telefónicas hacen falta módems: explique por qué. → [B5](#b5), [B4](#b4)

### Final del 06/09/2016
1. Dé la definición de entropía (con log2). ¿Qué es la entropía? Si tengo un archivo de texto plano con 28 caracteres, ¿qué fuente de memoria nula tengo que plantear para que la entropía sea máxima? ¿Puedo modelar esa misma S para que tenga una entropía menor? → [A3](#a3), [A2](#a2)
2. En un hogar hay una red WiFi 802.11n conectada a una Ethernet de 100 Mbps full duplex, que a su vez se conecta a un HGW con una conexión de "12 megas". Hay que bajar un archivo de 2 GB con una notebook (por WiFi) o con una PC conectada directamente a la Ethernet. ¿Cuál conviene? (Se pedía una reflexión que mostrara qué ideas quedaron de la materia: "no hay dos respuestas iguales".) → [C6](#c6)
3. Explicar las diferencias entre 802.3 y 802.11 (orientado al acceso al medio compartido, es decir, el tema de las colisiones). → [D2](#d2)
4. ¿Cómo resuelve TCP el "problema de los dos ejércitos" al terminar una conexión? ¿Qué es el tiempo de vida máximo de un segmento? → [F4](#f4)
5. Mathis: ¿guarda relación con el análisis de la ventana deslizante a nivel de enlace? → [C4](#c4)
6. TCP presenta una vulnerabilidad conocida desde hace décadas: ¿podría explicar de qué se trata? → [F5](#f5)
7. ¿Por qué se dice que en el control de congestión TCP es equitativo? ¿Cómo se comporta UDP? → [F10](#f10)
8. Según Shannon, existen sistemas criptográficos perfectamente seguros. ¿Se usan en las redes de información actuales? → [A12](#a12)
9. En los algoritmos link-state (OSPF en particular) se dice que se hace una inundación confiable. ¿Podría explicar por qué es confiable? → [E4](#e4)

### Final del 26/02/2016 (en el índice del wiki figura como 27/02/2016)
1. ¿Qué significa que TCP tenga un comportamiento equitativo frente a la congestión, y cómo se comporta UDP? → [F10](#f10)
2. Troncal E1: 32 canales de voz, PCM con 4 kHz de ancho de banda para la voz. a) Describa todos los procesos de PCM y la velocidad de transmisión de un E1. b) Explique por qué hacen falta módems para transportar señales digitales por las centrales telefónicas. → [B5](#b5), [B4](#b4)
3. Fuente S de memoria nula con n símbolos de probabilidad $p_i$, entropía $H(S)=\sum -p_i\log_2 p_i$. ¿Qué define la entropía? ¿Cuándo es máxima? Dé un ejemplo de una fuente con H máxima = 1 bit/símbolo. → [A2](#a2)
4. El mecanismo de establecimiento de una conexión TCP presenta una vulnerabilidad conocida desde hace décadas. Explíquela. → [F5](#f5)

### Final del 30/07/2015 (fecha de Righetti/Castro, pero tomó solo Righetti)
*De la página "Preguntas de final varias".*

**Oral:**
1. ¿Qué es un módem? ¿Por qué es necesario? Comparación con el códec. (Relacionado: hablar de ondas senoidales y cuadradas.) → [B7](#b7), [B2](#b2)
2. Lo que más tarda en un enlace punto a punto es el tiempo de propagación. ¿Qué es ese tiempo? → [C1](#c1)
3. ¿Cuál es la velocidad de propagación? (Si le respondés "la velocidad de la luz", te manda a casa.) → [C1](#c1)
4. ¿Qué es el ancho de banda? → [B1](#b1)
5. Explicar el control de congestión de TCP. → [F7](#f7)

*Si aprobás el oral, aprobaste y pasás al escrito; si no, te manda a casa sin pasar nota. El escrito dura una hora: "12 minutos por pregunta".*

**Escrito:**
1. Diferencias fundamentales entre el acceso al medio de Ethernet y de WiFi. → [D2](#d2)
2. Arquitectura y funcionamiento de DNS. → [G1](#g1)
3. Throughput: protocolo de ventana deslizante (explicar por qué es |window|/RTT) o TCP (más complicado; explicar este para sacar 10). → [C3](#c3), [C4](#c4)
4. Diferencias fundamentales entre link-state y distance-vector. → [E4](#e4)
5. "Algo para lucirme" (literalmente). → [I1](#i1)

### Final del 06/08/2013
1. Fuente S de memoria nula con n símbolos de probabilidad $p_i$, entropía $H(S)=\sum -p_i\log_2 p_i$. ¿Qué define la entropía? ¿Cuándo es máxima? Dé un ejemplo de H máxima = 1 bit/símbolo. → [A2](#a2)
2. Un transmisor emite una señal cuadrada de ±1 V y 20 MHz, que se inyecta en un canal con corte inferior de 0 Hz y superior de 58 MHz. ¿Qué forma de onda llega aproximadamente al receptor? Explique el concepto de ancho de banda de un medio de transmisión. → [B2](#b2), [B1](#b1)
3. Troncal E1 y PCM: procesos y velocidad de transmisión; ¿por qué hacen falta módems? → [B5](#b5)
4. En los algoritmos de ruteo link-state, en especial OSPF, se dice que se realiza una inundación confiable. ¿Podría explicar este concepto? → [E4](#e4)
5. Durante más de dos décadas se discutió entre los dos paradigmas de las redes de conmutación de paquetes: orientado a conexión versus sin conexión (datagramas). ¿Qué beneficios introdujo la adopción de cada uno? ¿Cuál tiene mayor penetración en el mundo? → [E2](#e2)
6. Uno de los mecanismos que ayudan al control de congestión es la estimación del timeout de retransmisión en TCP. ¿Podría explicar por qué se lo puede modelar como un sistema de control de lazo cerrado? → [F9](#f9), [F8](#f8)
7. Mathis et al.: $BW = \frac{MSS\cdot C}{RTT\sqrt p}$. ¿Guarda relación con la performance de un protocolo de ventana deslizante de nivel de enlace? → [C4](#c4)
8. ¿Existen sistemas criptográficos "perfectamente seguros" según la definición de Shannon? ¿Se usan en redes de información? (Comentario del wiki: "esta pregunta me la hizo re caber. La respuesta es sí: one-time pad".) → [A12](#a12)

### Final del 28/02/2013
**Escrito:**
1. ¿Por qué se dice que el cálculo del RTO en TCP es adaptativo? → [F8](#f8)
2. Velocidad inicial de TCP luego de establecerse la conexión. → [F7](#f7), [C5](#c5)
3. Diferencia entre un módem y un conversor analógico-digital. → [B7](#b7)
4. ¿Por qué se dice que Internet está organizada en sistemas autónomos? → [E4](#e4)
5. ¿Para qué sirve el campo de opciones en TCP? → [F3](#f3)

**Oral:**
1. Información y entropía. → [A1](#a1), [A2](#a2)
2. Ancho de banda y Fourier. → [B1](#b1), [B2](#b2)
3. RSA como mecanismo de no repudio. → [H4](#h4)

### Final del 01/03/2011
**Oral** (con las respuestas resumidas del wiki):
- ¿Cuál es el limitante del throughput? (wiki: el RTT. A mayor RTT, menos datos por unidad de tiempo.) → [C5](#c5), [C4](#c4)
- ¿Cómo se puede extender la ventana del receptor en el sliding window de TCP? (wiki: con la opción de escala de ventana en el campo de opciones.) → [C5](#c5), [F3](#f3)
- ¿Con qué protocolo se establece una conexión TCP? (Three-way handshake.) → [F4](#f4)
- Diferencias en el acceso al medio entre Ethernet y wireless. (Sensado del medio, estación oculta y expuesta, MACA/MACAW con RTS/CTS.) → [D2](#d2), [D3](#d3)
- ¿Cómo implementarías una firma digital? (Hash MD5/SHA del documento, cifrado con RSA con la clave privada; el receptor lo descifra con la pública y compara. Da integridad y no repudio, pero no confidencialidad.) → [H4](#h4)

**Escrito:**
- Control de congestión TCP. ("Siempre lo toma. Hay que saberlo bien. Leer el RFC 2581: Slow Start, Congestion Avoidance, Fast Retransmit (Tahoe) + Fast Recovery (Reno).") → [F7](#f7)
- Teoría de la Información (fuente de memoria nula y entropía). → [A2](#a2)
- Diferencia entre un módem telefónico y un conversor analógico-digital. → [B7](#b7)

### Final del 13/05/2010
**Escrito:**
1. Explique 802.11 (WiFi). → [D7](#d7)
2. Explique el mecanismo de control de congestión en TCP. → [F7](#f7)
3. Explique la transformación de analógico a digital y viceversa. → [B4](#b4)
4. Explique MPLS. → [E8](#e8)

**Oral:**
- ¿Qué es el ancho de banda? → [B1](#b1)
- ¿Qué es la entropía? → [A2](#a2)
- ¿Qué pasa si cambio la forma de medir la entropía? → [A1](#a1)
- ¿Cuándo es máxima la entropía? → [A2](#a2)
- ¿Cómo es el problema del conteo a infinito en distance-vector? → [E4](#e4)
- ¿Cómo se calcula el RTT en TCP? ¿Por qué se calcula de esa manera? ¿Para qué interesa calcularlo? → [F8](#f8)
- ¿Cómo finaliza una conexión TCP? → [F4](#f4)
- ¿Cómo se implementa el mecanismo de firma digital? → [H4](#h4)

### Final del xx/03/2010
**Escrito:**
1. Explicar el proceso de modulación y el de digitalización. → [B7](#b7), [B4](#b4)
2. Stop & Wait vs Sliding Window. → [D10](#d10)
3. ¿Qué relación hay entre el ancho de banda y la capacidad de un canal? → [A11](#a11)
4. Mecanismos para evitar la congestión en nivel 3. → [E5](#e5)
5. ¿Cómo se inicia y se libera una conexión en TCP? → [F4](#f4)
6. ¿Cómo se estima el RTO en TCP? → [F8](#f8)
7. … (no figura)

**Oral:**
1. ¿Cómo funciona wireless en relación con Ethernet? → [D2](#d2)
2. Throughput, capacidad del canal, ventana deslizante… → [C3](#c3), [A11](#a11)
3. ¿Cómo usarías funciones de hash para hacer conexiones seguras? ¿Y firmas digitales? → [H3](#h3), [H4](#h4)
4. Performance en Internet. → [C1](#c1), [C4](#c4)

### Final de diciembre de 2008 (3ra fecha)
1. Fuente S de memoria nula con n símbolos de probabilidad Pi y $H(S)=\sum -P_i\log_2P_i$. Cuando hago una extensión de orden n de S, se demuestra que la entropía de la nueva fuente es $H(S^n)=n\,H(S)$. ¿Puede explicar con un ejemplo qué significa el concepto de extensión? → [A4](#a4)
2. ¿Cómo se puede implementar un mecanismo de no repudio mediante algoritmos de clave pública? → [H4](#h4)
3. ¿Cómo se digitaliza una señal analógica? → [B4](#b4)
4. En los algoritmos de ruteo link-state, en especial OSPF, se dice que se realiza una inundación confiable. ¿Podría explicar este concepto? → [E4](#e4)
5. Durante más de 2 décadas se discutió entre los 2 paradigmas de conmutación de paquetes: orientado a conexión vs sin conexión (datagramas). ¿Qué beneficios introdujo cada uno? ¿Cuál tiene mayor penetración en el mundo? → [E2](#e2)
6. Uno de los mecanismos que ayudan al control de congestión es RED. ¿Podría explicar qué parte del mismo se puede modelar como un sistema de control de lazo cerrado? → [E6](#e6)
7. Mathis et al.: $MSS\cdot C/(RTT\sqrt p)$. ¿Guarda relación con la performance de un protocolo de ventana deslizante de nivel de enlace? (Respuesta parcial del wiki: sí; Mathis plantea un escenario sin colas, con varianza del RTT nula, y el modelo concuerda con la simulación para p < 0,1, que es lo esperable en nivel 2.) → [C4](#c4)

### Final de diciembre de 2008 (2da fecha)
1. Fuente S de memoria nula con $H(S)=\sum -P_i\log_2P_i$. Si quiero codificar sus símbolos con dígitos binarios, ¿qué relación debe cumplir la longitud media del código respecto de la entropía? ¿Es posible codificar la fuente con longitudes menores? → [A6](#a6)
2. Un transmisor emite una señal cuadrada de ±5 V y 3 kHz, que se inyecta en un canal con corte inferior de 10 Hz y superior de 4 kHz. ¿Qué forma de onda llega aproximadamente al receptor? (La figura muestra los primeros términos de la serie de Fourier.) ¿Cómo puedo transmitir la información de esa onda por ese canal? → [B2](#b2)
3. ¿Cómo se digitaliza una señal analógica? (wiki: dos parámetros, la frecuencia de muestreo, al doble de la frecuencia máxima por Nyquist, y la cantidad de bits por muestra.) → [B4](#b4)
4. ¿Cuáles son los mecanismos propuestos para evitar el problema del conteo a infinito en los protocolos de ruteo distance-vector? (wiki: split horizon y split horizon con poison reverse.) → [E4](#e4)
5. Durante más de un siglo se usaron redes de conmutación de circuitos; a principios de 1960 se propone un nuevo paradigma, la conmutación de paquetes. ¿Qué beneficios introdujo su adopción? ¿El tráfico de una red telefónica se comporta igual que, por ejemplo, el generado por conexiones HTTP? → [E1](#e1)
6. ¿Existen sistemas criptográficos "perfectamente seguros" (Shannon)? ¿Se usan en redes de información? → [A12](#a12)
7. El mecanismo de establecimiento de una conexión TCP presenta una vulnerabilidad conocida desde hace décadas. Explíquela. (wiki: SYN flood, un DoS; defensa: SYN cookies.) → [F5](#f5)

### Final de diciembre de 2008 (1ra fecha)
1. Fuente S de memoria nula con $H(S)=\sum -P_i\log_2P_i$. ¿Qué define la entropía? ¿Cuándo es máxima? Dé un ejemplo de una fuente con H máxima = 1 bit/símbolo. → [A2](#a2)
2. Un transmisor emite una señal cuadrada de ±1 V y 10 MHz, que se inyecta en un canal con corte inferior de 10 Hz y superior de 35 MHz. ¿Qué forma de onda llega aproximadamente al receptor? → [B2](#b2)
3. En PCM para la telefonía pública se digitaliza con 8 bits (en realidad uno es de señalización). En cambio, para grabar un CD de audio se usan 16 bits. ¿Podría explicar por qué? → [B6](#b6)
4. El protocolo SCTP provee, respecto de TCP, servicios de transporte adicionales como multistreaming, multihoming y la preservación de los límites de los mensajes. Explique cada uno. → [F11](#f11)
5. Más de un siglo de conmutación de circuitos; en los 60, conmutación de paquetes. ¿Qué beneficios introdujo su adopción? (wiki: permite muchísimas comunicaciones simultáneas porque no se reservan canales.) → [E1](#e1)
6. ¿Existen sistemas criptográficos "perfectamente seguros" (Shannon)? ¿Se usan en redes de información? (wiki: sí, Shannon demostró que el one-time pad es perfectamente seguro con una clave totalmente aleatoria; no se usa mucho porque requiere un canal seguro para transmitir la clave.) → [A12](#a12)
7. En la liberación de una conexión TCP, ¿cómo se resuelve el problema de los 2 ejércitos? (wiki: no tiene solución; TCP usa timers para zafar.) → [F4](#f4)

### Final del 27/12/2007
1. ¿Cuál es el marco de trabajo para la seguridad en redes de información? → [H1](#h1)
2. Mathis et al. proponen $BW = \frac{MSS\cdot C}{RTT\sqrt p}$ para TCP Reno en estado estacionario. ¿Qué diferencias tiene esta expresión con la de BW de un protocolo de ventana deslizante de nivel 2 en un enlace punto a punto sin errores? (wiki: tiene en cuenta la probabilidad de descarte, y la gobierna congestion avoidance, que hace variar la ventana, cosa que no pasa en nivel 2.) → [C4](#c4)
3. Dado un archivo de texto codificado con un código ALFA, ¿qué relación se debe cumplir entre la entropía y la longitud media de ALFA? → [A6](#a6)
4. Una onda cuadrada de 10 kHz se inyecta en un canal de transmisión con un ancho de banda de 15 kHz. ¿Cómo llega la señal al receptor? → [B2](#b2)
5. ¿Por qué se dice que un protocolo de ruteo basado en algoritmos link-state está libre de ciclos? → [E4](#e4)
6. Explique los paradigmas de conmutación de circuitos vs conmutación de paquetes. → [E1](#e1)
7. Explique y fundamente qué mecanismos del protocolo TCP se pueden analizar bajo la Teoría de Control. → [F9](#f9)
8. Esquema de una WLAN (IEEE 802.11g, 54 Mbps) cuyos APs están interconectados por una LAN IEEE 802.3 de 10 Mbps:
   - ¿Cuál es la velocidad de transferencia a nivel 3 (IP) entre 2 notebooks, una con la MAC registrada en el AP del canal 1 y la otra en el AP del canal 6: 54, 11, 10 o menos de 7 Mbps? → [D8](#d8)
   - Explique brevemente cómo accede a Internet una notebook (¿el router hace NAT? Si no, ¿la notebook tiene una IP pública? ¿Los APs tienen IP pública? ¿Hacen NAT?). → [D8](#d8)

### Final del 20/12/2007
**Oral:** SCTP → [F11](#f11) · RTT y RTO → [F8](#f8) · Circuit switching y packet switching → [E1](#e1) · Datagramas y circuitos virtuales → [E2](#e2)

**Escrito:**
1. ¿En qué se fundamentan los algoritmos de clave pública para redes de información? → [H2](#h2)
2. Mathis et al.: $BW = MSS\cdot C/(RTT\sqrt p)$. ¿Cómo es que asumen un comportamiento de diente de sierra para el tamaño de la ventana de congestión? → [C4](#c4)
3. Dado un archivo codificado en ASCII, ¿cuándo es máximo el valor de la entropía? → [A3](#a3)
4. ¿Para qué se utiliza el mecanismo de modulación de una señal analógica? → [B7](#b7)
5. ¿Cuáles son los mecanismos propuestos para evitar el problema del conteo a infinito en los protocolos de ruteo basados en *link-state*? (¡trampa! el conteo a infinito es de distance-vector) → [E4](#e4)
6. ¿Qué significa que TCP Reno tenga un comportamiento equitativo frente a la congestión, y cómo se comporta UDP? → [F10](#f10)
7. Un enlace de 2 Mbps a Internet; con la herramienta MRTG se obtiene un gráfico del tráfico. ¿A partir de qué momento se puede inferir que el administrador del router habilitó RED? (gráfico de las 22 h) → [E6](#e6)
8. Esquema de una WLAN (IEEE 802.11b, 11 Mbps) cuyos APs están interconectados por una LAN IEEE 802.3 de 10 Mbps: 1) ¿cuál es la velocidad de transferencia a nivel 3 (IP) entre dos notebooks, una de cada lado: 11 Mbps, 10 Mbps o menos de 9 Mbps? 2) ¿Qué campos de dirección MAC intervienen en esa transferencia? → [D8](#d8)

### Final del 13/12/2007
*Temas: los esperados (TI, nivel físico, TCP, congestión, WiFi, seguridad), más ruteo, mail y DNS.*

**Escrito:**
1. ¿Cómo se puede implementar un mecanismo de no repudio mediante algoritmos de clave pública? → [H4](#h4)
2. ¿Cuáles son las grandes diferencias entre los mecanismos de acceso al medio de WiFi y de Ethernet? → [D2](#d2)
3. Algunos autores usan la relación que llaman Potencia (P = Throughput/delay) como métrica de la eficiencia de un esquema de asignación de recursos. Para un flujo de paquetes que entra a un router de una red de conmutación de paquetes, el gráfico muestra cómo varía la potencia en función de la carga (paquetes/s). → [C2](#c2)
   - a) ¿En qué zona de la función Potencia se presenta el fenómeno de congestión? ¿Se pueden aplicar en esa zona mecanismos de calidad de servicio para determinados flujos IP? → [C2](#c2), [E7](#e7)
   - b) ¿Cómo se clasifican los mecanismos que lidian con el control de congestión? → [C2](#c2)
   - c) En un router con un enlace a Internet por el que pasan cientos de flujos TCP, al congestionarse se produce un efecto de sincronización que impide usar al máximo la capacidad del enlace. ¿Por qué RED, en principio, mejora la utilización del enlace? → [E6](#e6)
4. Mathis et al.: ¿qué condiciones se deben cumplir para llegar a $BW = \frac{MSS\cdot C}{RTT\sqrt p}$? → [C4](#c4)
5. Dado un archivo de texto codificado en ASCII, ¿el valor de la entropía es único? → [A3](#a3)
6. ¿Cómo se digitaliza una señal analógica? → [B4](#b4)
7. ¿Cuáles son los mecanismos propuestos para evitar el problema del conteo a infinito en los protocolos de ruteo distance-vector? → [E4](#e4)

**Oral:**
1. ¿Qué es el ancho de banda? ¿A qué tipo de señales se relaciona? → [B1](#b1)
2. ¿Se puede pasar una señal cuadrada por un medio de transmisión? → [B2](#b2)
3. ¿Lleva información una señal cuadrada periódica? → [B2](#b2)
4. ¿Cómo se puede asegurar la integridad de los datos? → [H3](#h3)
5. ¿Qué le llama la atención de DNS? (Una base de datos mundial y distribuida que funciona.) → [G1](#g1)
6. ¿Qué es lo arcaico del mail? ¿Por qué es así? (Viaja en texto plano.) → [G2](#g2)
7. ¿Por qué algunos autores dicen que HTTP es un protocolo orientado a texto? → [G3](#g3)
8. ¿Cómo se calcula el RTO en TCP? ¿Se consideran los ACKs duplicados? → [F8](#f8)

### Final del 13/03/2007
*(El wiki trae respuestas a casi todo; acá están integradas.)*
1. En el nivel de enlace hay control de errores, control de flujo, etc., igual que en el nivel de transporte. Sin embargo, en transporte los controles son más complejos. ¿Por qué? → [D9](#d9)
2. ¿En qué se basa el mecanismo de integridad de datos que implementan algoritmos como MD5 o SHA? → [H3](#h3)
3. Se dice que en IEEE 802.11b/g (WiFi) la "detección de portadora es virtual", ya que el acceso es CSMA/CA, a diferencia de IEEE 802.3 (Ethernet), que usa CSMA/CD. ¿Cómo se implementa? → [D2](#d2)
4. Potencia (P = Throughput/delay) en función de la carga, para un flujo de paquetes que entra a un router de una red de conmutación de paquetes: → [C2](#c2)
   - a) ¿En qué zona de la función Potencia se presenta la congestión? ¿Qué significa la congestión en redes de conmutación de paquetes? → [C2](#c2)
   - b) ¿Cuáles son dos soluciones posibles para evitar entrar en congestión? → [C2](#c2)
   - c) Una causa de congestión es el tráfico en ráfagas; para eso se desarrollaron mecanismos de *traffic shaping* que lo "fuerzan" a ser más predecible. Mencione un mecanismo de traffic shaping. ¿Es de lazo abierto o cerrado? → [E5](#e5)
5. Mathis et al. proponen una expresión para la performance de TCP Reno bajo ciertas condiciones: ¿cómo se determina? → [C4](#c4)
6. ¿Cómo se implementa el cálculo del timeout de retransmisión en TCP? ¿Y la liberación de una conexión? → [F8](#f8), [F4](#f4)
7. Dado un archivo de texto codificado en ASCII, ¿cómo aplicaría un mecanismo de compresión (método estadístico: codificación basada en la frecuencia de los símbolos) y qué relaciones de la Teoría de la Información y la Codificación se deben cumplir? → [A7](#a7)
8. ¿Qué función cumple el proceso de modulación en un módem para línea telefónica? → [B7](#b7)
9. ¿Cómo escala el protocolo de ruteo OSPF dentro de un sistema autónomo? → [E4](#e4)

### Final del 12/12/2003
1. Congestión en TCP. → [F7](#f7)
2. Fragmentación en IP. → [E3](#e3)
3. Distance-vector vs link-state. → [E4](#e4)
4. ¿Qué es la información? → [A1](#a1)
5. ¿Qué es un módem? → [B7](#b7)
6. Timeout de retransmisión en TCP. → [F8](#f8)

### Final del 07/08/2001
1. Explique qué relación existe entre el ruido presente en un canal de transmisión y su capacidad. → [A11](#a11)
2. ¿Cuál es el objetivo de los mecanismos de ventana deslizante en los distintos protocolos de las capas N2 y N4? → [C3](#c3), [D10](#d10)
3. Explique el mecanismo de convergencia del algoritmo de ruteo distance-vector. → [E4](#e4)
4. ¿Qué relación debe existir entre el tamaño máximo de un paquete IP y la MTU de una trama 802.3? → [E3](#e3)
5. Mecanismo de congestión en TCP. → [F7](#f7)

### Final del 10/04/2001
1. Describa el mecanismo de control de congestión en TCP. → [F7](#f7)
2. ¿Qué diferencia existe entre el control de errores de N4 y el de N2? → [D9](#d9)
3. Describa el mecanismo para implementar el proceso de no repudio. → [H4](#h4)
4. Describa el mecanismo de fragmentación en IP. → [E3](#e3)
5. Relación entre la información y la entropía de una fuente de información. → [A1](#a1), [A2](#a2)

### Final de marzo de 2000
1. ¿Por qué la entropía es un límite para hacer un código compacto? → [A6](#a6)
2. ¿Cuál es el ancho de banda de una línea analógica? → [B1](#b1)
3. ¿Cuál es el mecanismo de control de congestión en TCP? → [F7](#f7)
4. ¿Cómo se comporta una LAN 802.3 frente al aumento de tráfico? ¿Y una 802.5? → [D5](#d5)
5. ¿Cómo se implementan los mecanismos de clave pública? → [H2](#h2)
6. ¿Por qué OSPF requiere mayor complejidad computacional que RIP? → [E4](#e4)

---

## Preguntas de final varias (página "Preguntas de final" del wiki)

### "Final 1"
1. Métodos de control de errores en capa física. (Los errores ocurren en capa física, pero se controlan en capa 2: paridad, paridad bidimensional, CRC, checksum.) → [D9](#d9)
2. En redes de área amplia, ¿se puede garantizar el acceso al medio en tiempo acotado? → [D5](#d5)
3. ¿Cómo se efectúa la multiplexación en TCP? → [F3](#f3)
4. ¿Cómo garantiza la escalabilidad link-state? ("siempre pregunta algo de esto o del otro método") → [E4](#e4)
5. ¿Cómo establece TCP una conexión y cómo la libera? → [F4](#f4)
6. UDP: ¿qué es y para qué se usa? → [F2](#f2)
7. ¿Cómo se puede minimizar la entropía? → [A3](#a3)

### "Final 2"
1. ¿Cómo es el proceso de conversión de señales analógicas a digitales? → [B4](#b4)
2. ¿Qué controles de errores se realizan en los niveles 2, 3 y 4? → [D9](#d9)
3. Principal diferencia en la implementación del servicio orientado a conexión en nivel 2 y en nivel 4 (qué se hace cuando se pierde un mensaje). → [D9](#d9)
4. (Oral) Definición de entropía y de longitud media. Relación entre ellas. → [A2](#a2), [A6](#a6), [A5](#a5)
5. ¿Cómo se implementa QoS en ATM? → [E7](#e7)
6. ¿Por qué se usa UDP en lugar de usar IP directamente? → [F2](#f2)
7. ¿Cómo se establece una conexión en TCP? → [F4](#f4)
8. ¿Qué es el número de secuencia en TCP? → [F3](#f3)
9. ¿Para qué sirve el puntero urgente en TCP? → [F3](#f3)

### "Final 3"
1. ¿Por qué se dice que Ethernet es no determinístico y Token Ring determinístico? → [D5](#d5)
2. Describir el control de congestión en circuitos virtuales. → [E7](#e7), [E5](#e5)
3. Dar 3 ventajas del algoritmo de ruteo link-state. → [E4](#e4)
4. *(Righetti, oral)* Control de congestión en TCP. → [F7](#f7)
5. ¿Cómo se calcula el MSS? (A partir de la MTU.) → [E3](#e3)
6. En nivel 1, ¿a qué se aplica el concepto de ancho de banda? → [B1](#b1)
7. Dibujo con 2 nodos y 2 switches: ¿cuál es el problema? (Los switches están en loop.) → [D6](#d6)
8. ¿Cuál es la solución? (Spanning tree.) → [D6](#d6)
9. ¿Cuándo empieza a funcionar spanning tree? → [D6](#d6)
10. ¿Cómo se eligen los enlaces que forman el árbol? → [D6](#d6)
11. ¿Qué pasa si se quiere usar más de un enlace como si fuera uno solo (EtherChannel), por ejemplo 2 enlaces de 10 Mbps? → [D6](#d6)
12. ¿Qué es la información? (La fórmula.) → [A1](#a1)

### "Final 4" (oral)
1. ¿Cómo hago para pasar una señal analógica a digital? → [B4](#b4)
2. ¿Cómo fragmenta IP? → [E3](#e3)
3. ¿Cómo hace TCP el control de congestión? → [F7](#f7)
4. ¿Cómo brinda IP calidad de servicio (en su mejor esfuerzo por dar un buen servicio a pesar de las dificultades reales de las redes)? → [E7](#e7)

### "Final 5" (oral)
- Si aumento la cantidad de máquinas en Ethernet, ¿se degrada la performance? ¿Y en Token Ring? → [D5](#d5)
- ¿Qué es la información? → [A1](#a1)
- ¿Qué es un módem? ¿Por qué necesito uno? → [B7](#b7)
- ¿Cómo hace TCP el control de congestión? → [F7](#f7)
- ¿Qué es una red de computadoras? → [I1](#i1)
- Diferencias entre el control de errores en nivel 2 y en nivel 4. ¿Son lo mismo? ¿Son redundantes? → [D9](#d9)
- ¿Qué es SMTP? → [G2](#g2)
- ¿Cómo hago para mandar un archivo binario por mail? → [G2](#g2)
- ¿Qué métodos de control de errores conoce? → [D9](#d9)

### "Final 6"
1. ¿Hay circunstancias en las que un servicio de circuito virtual entregaría (o al menos debería entregar) paquetes desordenados? → [E2](#e2)
2. Dado que ARP brinda un servicio a IP, ¿es un protocolo de nivel 2? → [D11](#d11)
3. Diferencias entre distance-vector y link-state. → [E4](#e4)
4. ¿Qué es el ancho de banda? → [B1](#b1)
5. ¿Qué tipos de ondas se pueden transmitir (senoidales, cuadradas, triangulares)? → [B2](#b2)
6. ¿Qué es la información? → [A1](#a1)
7. ¿Cuál es la base de datos distribuida más grande del planeta? (DNS.) → [G1](#g1)
8. ¿Cómo funciona DNS? → [G1](#g1)
9. ¿Qué es UDP? → [F2](#f2)
10. ¿Para qué sirve UDP, si no hace nada más que enviar paquetes IP? → [F2](#f2)
11. ¿Cómo hace TCP el control de congestión? → [F7](#f7)
12. ¿Cómo se fija y cómo se ajusta el timeout en TCP? → [F8](#f8)
13. ¿Qué método de detección de errores de capa 2 es el más frecuente? (CRC.) → [D9](#d9)
14. Hay casos en los que se usa control de flujo en nivel 2 y en nivel 3 [sic]. ¿Son necesarios los dos o son redundantes? → [D9](#d9)
15. Explique la falla del siguiente razonamiento: "packet switching requiere bits de control y de dirección en cada paquete, lo que causa un overhead considerable. En circuit switching se establece un circuito transparente y no hacen falta bits extra, así que no hay overhead." → [E1](#e1)
16. ¿Puedo estar seguro de que un paquete llega al otro lado? → [F4](#f4)

### "Final 7"
1. ¿Cómo hace TCP el control de flujo? → [F6](#f6)
2. ¿Cómo está compuesto el sistema de mail? → [G2](#g2)
3. ¿Qué es un servidor de nombres? → [G4](#g4), [G1](#g1)
4. Diferencias entre distance-vector y link-state. → [E4](#e4)
5. ¿Qué es un port? → [F3](#f3)
6. ¿Por qué, si tengo un BW de 3000 Hz, no puedo pasar una onda cuadrada? → [B2](#b2)
7. ¿Para qué se usa un módem? → [B7](#b7)
8. ¿Puedo pasar señales digitales y analógicas por la línea de teléfono? → [B7](#b7)
9. ¿Cómo se establece una conexión TCP? (Bits SYN y FIN.) → [F4](#f4)
10. ¿Qué es la información? → [A1](#a1)

### "Final 8"
1. Asincrónico, sincrónico. → [B8](#b8)
2. ¿Tiene sentido el nivel 3 a nivel local (Ethernet, Token Ring)? → [E9](#e9)
3. ¿Es lo mismo el concepto de sincrónico/asincrónico a nivel de aplicación que a nivel 1? → [B8](#b8)

### "Final 9"
1. Enuncie dos conclusiones prácticas de la teoría de la información y la codificación. → [A8](#a8)
2. ¿Cuál es la relación entre el ancho de banda en Hz y la capacidad medida en bits? → [A11](#a11)
3. Describa algunos mecanismos de control de congestión a nivel 3 (red). → [E5](#e5)
4. Describa alguna red de conmutación de paquetes que ofrezca un servicio orientado a conexión (circuitos virtuales). → [E2](#e2), [E7](#e7)
5. Una aplicación usa TCP como protocolo de transporte. Suponiendo un canal físico libre de errores y gran capacidad de procesamiento, ¿cuál es el throughput máximo que alcanza la aplicación? → [C5](#c5)
6. Diferencia conceptual entre los protocolos de nivel 2 y de nivel 4. → [D9](#d9)
7. (Oral) ¿Cómo funciona DNS? → [G1](#g1)
8. ¿Cómo funcionan las firmas digitales? → [H4](#h4)
9. ¿Cómo es el control de congestión en TCP? → [F7](#f7)
10. ¿En base a qué se calcula el tamaño del MSS? → [E3](#e3)
11. ¿Cuál es la MTU de Ethernet? (1500 bytes.) → [E3](#e3)

### "Final 10/2006" (oral)
1. ¿Qué es un módem? → [B7](#b7)
2. ¿Qué es la entropía? → [A2](#a2)
3. Si dos personas distintas toman un documento cualquiera, ¿obtienen la misma entropía? → [A3](#a3)
4. Congestión en TCP. → [F7](#f7)
5. ¿Cuál es el problema de distance-vector y 2 formas de evitarlo? → [E4](#e4)
6. ¿Cuáles son los problemas de 802.11 y cómo los soluciona CSMA/CA? → [D2](#d2), [D3](#d3)
7. Si tengo una empresa en dos edificios que quedan a varios km, ¿qué puedo usar para hacer una LAN? ¿Qué protocolos intervienen? Si no tenés el dispositivo, crealo. → [H5](#h5)
8. ¿Cómo hacer una comunicación segura sobre IP? → [H5](#h5)
9. ¿Cómo implementás un protocolo de nivel 3 con conexión sobre IP? → [E2](#e2)
10. ¿Cómo se firma un mensaje con firma digital? → [H4](#h4)
11. ¿Para qué sirve ESMTP y qué problemas soluciona? → [G2](#g2)

### "Final 20/07/2006"
1. En el nivel de enlace hay control de errores y de flujo, igual que en transporte, pero en transporte son más complejos. ¿Por qué? → [D9](#d9)
2. ¿Qué mecanismos y arquitectura permiten que DNS sea uno de los sistemas distribuidos más grandes? → [G1](#g1)
3. ¿Qué significa que TCP Reno tenga un comportamiento equitativo? → [F10](#f10)
4. ¿Cómo es el mecanismo de acceso al medio en IEEE 802.11b/g? → [D2](#d2), [D3](#d3)
5. (Gráfico de MRTG y RED.) → [E6](#e6)

### "Final 12/2005"
1. El mecanismo del balde pinchado (leaky bucket). → [E5](#e5)
2. Entropía: ¿qué es y cuándo es máxima? Dar un ejemplo de entropía máxima. → [A2](#a2)
3. ¿Qué puede limitar la velocidad de transferencia de una conexión TCP suponiendo un ancho de banda infinito? → [C4](#c4), [C5](#c5)
4. (Oral) ¿Cómo se calcula el RTT en TCP? ¿Con y sin fast retransmit? ¿Cuándo se aumenta el timeout? → [F8](#f8)
5. (Oral) Firma digital. RSA. → [H4](#h4), [H2](#h2)
6. (Oral) Módem: cómo modula una señal; señales analógicas vs digitales. → [B7](#b7), [B3](#b3)
7. (Oral) ¿Por qué fragmenta IP? → [E3](#e3)
8. (Otro oral, la misma fecha) ¿Viste el paper "Macroscopic Behavior of TCP"? Preguntó por la fórmula $BW < \frac{MSS\cdot C}{RTT\sqrt p}$ y cómo se llega a ella (diente de sierra). → [C4](#c4)

### "Final 11/08/2005"
1. Mencionar 3 ventajas de un protocolo de ruteo interno link-state respecto de uno distance-vector. → [E4](#e4)
2. Un paquete IP de 1500 bytes llega a un router cuya tabla indica despacharlo por una interfaz con MTU de 200 bytes. El paquete tiene el bit DF activado. ¿Qué pasa con el paquete? ¿IP avisa de alguna forma al emisor? → [E3](#e3)
3. El establecimiento de una conexión TCP se hace con un intercambio de 3 segmentos (3-way handshake). Un ataque de denegación de servicio muy conocido consiste en abrir múltiples conexiones TCP a un servidor sin terminar de establecerlas: el atacante envía el SYN, la víctima responde SYN+ACK, y el atacante nunca envía el tercer mensaje. Indique cómo puede defenderse el host víctima solo, sin ayuda de otro dispositivo de la red, y explique el mecanismo. → [F5](#f5)
4. Indicar 2 situaciones en las que el control de congestión de TCP baja la CWND a su valor inicial (IW, *initial window*). → [F7](#f7)
5. ¿Qué relación existe entre la entropía de una fuente de información y la longitud media de un código posible? → [A6](#a6)

### Preguntas de final hechas en clase
1. ¿Qué algoritmo (simétrico o asimétrico) se usa para la firma digital? → [H4](#h4)
2. Cuando hay pérdida de paquetes, ¿qué asume el software de TCP? → [F7](#f7)
3. ¿Cuál es más sensible a la pérdida de performance, Ethernet u 802.5? → [D5](#d5)
4. ¿Cuáles son las 2 grandes estrategias de nivel 3? → [E2](#e2)
5. ¿Qué relación hay (si la hay) entre la información de una señal y el ancho de banda? → [A11](#a11)

### Preguntas orales varias repetidas
1. ¿Qué es un módem? → [B7](#b7)
2. ¿Qué es una señal analógica? ¿Y una digital? → [B3](#b3)
3. ¿Pasa una onda digital por un cable de cobre? → [B2](#b2)
4. Fourier. → [B2](#b2)
5. Servidor de nombres vs servidor de procesos. → [G4](#g4)
6. ¿Por qué se producen los errores en N2? ¿Y en N4? → [D9](#d9)
7. Máscaras IP y subnetting. → [E9](#e9)
8. Protocolo para multicasting. → [E9](#e9)
9. Ancho de banda. → [B1](#b1)
10. ¿Qué pasa con los paquetes que después de mucho tiempo no llegan a destino? ¿Cómo mueren? → [E9](#e9)
11. DNS: ¿por qué usa paquetes UDP y no TCP? → [F2](#f2)
12. ARP. → [D11](#d11)

---

# Parte 2 — Respuestas por tema

> Cada respuesta cubre todas las variantes de la pregunta que aparecieron en los finales. Donde la respuesta del wiki tenía un error, está marcado con ⚠️.

---

## A. Teoría de la Información y Codificación

<a id="a1"></a>
### A1. ¿Qué es la información? ¿Cómo se mide?

- Shannon asocia la información a **sucesos aleatorios**. Si un suceso $E$ tiene probabilidad $P(E)$, al ocurrir aporta:
  $$I(E) = \log_2 \frac{1}{P(E)} \quad [\text{bits}]$$
- Intuición: cuanto **menos probable** es el suceso, **más información** aporta (más "sorpresa"). Un suceso seguro ($P=1$) aporta 0 bits.
- Se usa el logaritmo para que la información de sucesos **independientes se sume**: $I(E_1 E_2) = I(E_1) + I(E_2)$, porque $P(E_1E_2)=P(E_1)P(E_2)$.
- **Unidades**: dependen de la base del logaritmo. Base 2 → **bits** (shannons), base $e$ → **nats**, base 10 → **hartleys**.
- *"¿Qué pasa si cambio la forma de medir?"*: cambiar la base solo cambia la unidad, multiplicando por una constante: $\log_b x = \log_a x / \log_a b$. Por ejemplo, 1 nat ≈ 1,443 bits. Las conclusiones (qué fuente tiene más información, cuándo es máxima, etc.) no cambian.

<a id="a2"></a>
### A2. Entropía de una fuente de memoria nula: definición, interpretaciones, máximo y ejemplo de 1 bit/símbolo

**Fuente de memoria nula**: emite símbolos de un alfabeto finito $S=\{s_1,\dots,s_n\}$ con probabilidades fijas $p_i$, y cada símbolo es **estadísticamente independiente** de los anteriores. Esto importa porque así la probabilidad de una secuencia es el producto de las probabilidades y la información se suma. Si la fuente tuviera memoria (de Markov), habría que usar probabilidades condicionales.

**Definición:**
$$H(S) = \sum_{i=1}^{n} p_i \log_2 \frac{1}{p_i} = -\sum_{i=1}^{n} p_i \log_2 p_i \quad [\text{bits/símbolo}]$$

**Interpretaciones** (la pregunta suele pedir al menos dos):
1. **Información media por símbolo**: es la esperanza de $I(s_i)$.
2. **Incertidumbre media** del observador *antes* de ver el próximo símbolo, o cuánto se "sorprende" en promedio.
3. **Cota inferior de la longitud media** de cualquier código unívocamente decodificable: la mínima cantidad media de dígitos binarios por símbolo necesaria para representar la fuente sin pérdida ([A6](#a6), primer teorema de Shannon).
4. Una medida del "desorden" de la fuente.

**Cotas:** $0 \le H(S) \le \log_2 n$
- **Mínima (H = 0)**: un símbolo tiene $p=1$ y el resto 0. No hay incertidumbre.
- **Máxima ($H=\log_2 n$)**: todos los símbolos son **equiprobables**, $p_i = 1/n$. No hay ninguna forma de "apostar" por un símbolo, así que la incertidumbre es la mayor posible. Se demuestra con la desigualdad $\ln x \le x-1$ (o Gibbs).
- La entropía depende **solo de las probabilidades**, no de qué son los símbolos.

**Fuente binaria** con probabilidades $p$ y $1-p$: $H(p) = -p\log_2 p-(1-p)\log_2(1-p)$. Es una curva en forma de "campana" con máximo 1 bit en $p=0.5$ y que vale 0 en $p=0$ y en $p=1$.

**Ejemplo de entropía máxima = 1 bit/símbolo**: una moneda equilibrada, $S=\{\text{cara},\text{ceca}\}$ con $p=1/2$ cada una: $H = 2\cdot\frac12\log_2 2 = 1$ bit/símbolo. En general sirve cualquier fuente de **2 símbolos equiprobables**, por ejemplo un generador de bits aleatorios.

<a id="a3"></a>
### A3. Entropía de un archivo de texto (28 caracteres / ASCII): ¿cuándo es máxima? ¿es única? ¿puedo modelarla con menor entropía?

- **¿Cuándo es máxima?** Cuando se modela como una fuente de memoria nula con los símbolos **equiprobables**:
  - Con 28 caracteres posibles: $H_{max} = \log_2 28 \approx 4{,}81$ bits/símbolo, con $p_i = 1/28$.
  - Con ASCII (7 bits, 128 símbolos): $H_{max} = 7$ bits/símbolo. Con ASCII extendido (256 símbolos): 8 bits/símbolo.
- **¿El valor de la entropía es único?** **No.** La entropía no es una propiedad del archivo, sino del **modelo de fuente** que uno elige:
  - qué se toma como símbolo (caracteres, pares de caracteres, palabras);
  - cómo se estiman las probabilidades (frecuencias en ese archivo, frecuencias del idioma);
  - si el modelo es de memoria nula o con memoria (Markov).

  Dos personas que analizan el mismo documento pueden obtener valores distintos. Solo coinciden si usan el mismo modelo, es decir, el mismo alfabeto y las mismas probabilidades.
- **¿Puedo modelar la misma fuente con menor entropía?** **Sí.**
  - Usar las frecuencias reales del idioma en vez de equiprobables: la 'e' o la 'a' son mucho más frecuentes que la 'w'. Eso baja $H$ por debajo de $\log_2 28$.
  - Usar un modelo **con memoria**: la entropía condicional cumple $H(S\mid\text{contexto}) \le H(S)$. Por ejemplo, después de una 'q' casi siempre viene una 'u'. Shannon estimó que el inglés tiene ~1 a 1,5 bits/letra, contra ~4,7 si las letras fueran equiprobables.
  - Menor entropía modelada significa que se puede comprimir más.
- **"¿Cómo se puede minimizar la entropía?"**: conociendo mejor la fuente, con un modelo más preciso, contexto o memoria, que reduce la incertidumbre sobre el próximo símbolo. Y desde los datos: si la distribución se concentra en pocos símbolos (por ejemplo, un documento con muchos símbolos repetidos), la entropía baja.

<a id="a4"></a>
### A4. Extensión de orden n de una fuente: $H(S^n)=n\,H(S)$

- La **extensión de orden $n$** de una fuente $S$ con $q$ símbolos es una nueva fuente $S^n$ cuyos símbolos son **todas las secuencias de $n$ símbolos** de $S$: tiene $q^n$ símbolos $\sigma_j = (s_{i_1}, \dots, s_{i_n})$.
- Como $S$ es de memoria nula, $P(\sigma_j) = p_{i_1}\cdots p_{i_n}$.
- $H(S^n) = n\,H(S)$: cada símbolo extendido "contiene" $n$ símbolos originales independientes, y la información de sucesos independientes se suma. La información **por símbolo original** no cambia.
- **Ejemplo**: $S=\{0,1\}$ con $p_0=0.9$ y $p_1=0.1$ → $H(S)\approx 0.469$ bits.
  - $S^2=\{00,01,10,11\}$ con probabilidades $\{0.81, 0.09, 0.09, 0.01\}$ → $H(S^2)\approx 0.938 = 2\times0.469$.
- **¿Para qué sirve?** Para codificar de forma más eficiente:
  - Codificando $S$ directamente, el mejor código binario necesita 1 bit por símbolo: $L=1$ y eficiencia 47 %.
  - Con Huffman sobre $S^2$ (00→0, 01→10, 10→110, 11→111) queda $L_2 = 0.81+0.18+0.27+0.03 = 1.29$ bits cada 2 símbolos, es decir **0,645 bits/símbolo**.
  - En general $H(S) \le \frac{L_n}{n} < H(S) + \frac1n$, así que $L_n/n \to H(S)$. Es el primer teorema de Shannon.

<a id="a5"></a>
### A5. Códigos: no singular, unívocamente decodificable, instantáneo, condición de prefijos, Kraft

- **Código (bloque)**: asigna a cada símbolo de la fuente una secuencia fija (palabra código) de símbolos de un alfabeto código, por ejemplo $\{0,1\}$.
- **No singular**: todas las palabras código son distintas (la asignación es inyectiva).
- **Unívocamente decodificable**: cualquier **secuencia** de palabras código se decodifica de una sola manera. Equivale a que la extensión de orden $n$ sea no singular para todo $n$.
- **Instantáneo**: cada palabra se puede decodificar **apenas termina**, sin mirar los símbolos que vienen después.
- **Condición de prefijos**: ninguna palabra código es prefijo de otra. Un código es **instantáneo ⇔ cumple la condición de prefijos**. Para eso sirve: garantiza decodificación inmediata y sin ambigüedad (se decodifica recorriendo un árbol).
- **Relación**: instantáneos ⊂ unívocamente decodificables ⊂ no singulares ⊂ códigos.
  - $\{0, 0, 1\}$: singular.
  - $\{0, 1, 00\}$: no singular, pero no unívoco ("00" puede ser $s_1s_1$ o $s_3$).
  - $\{0, 01, 011\}$: unívoco pero **no** instantáneo (hay que ver el bit siguiente).
  - $\{0, 10, 110, 111\}$: instantáneo.
- **Inecuación de Kraft**: existe un código instantáneo binario con longitudes $l_i$ ⇔ $\sum_i 2^{-l_i} \le 1$. McMillan probó que la misma condición vale para códigos unívocamente decodificables. Por eso alcanza con buscar códigos instantáneos.

<a id="a6"></a>
### A6. Longitud media y relación con la entropía ($\bar L \ge H$), código compacto, eficiencia

- **Longitud media**: $\bar L = \sum_i p_i\, l_i$ [dígitos binarios/símbolo].
- **Primer teorema de Shannon** (codificación de fuente sin ruido): para **todo código unívocamente decodificable** binario,
  $$\bar L \ge H(S)$$
  Vale la igualdad si y solo si $p_i = 2^{-l_i}$ para todo $i$.
- **¿Por qué la entropía es un límite?** $H$ es la información media real por símbolo. Si en promedio usáramos menos dígitos binarios que esa información, estaríamos perdiendo información: el código no sería unívocamente decodificable (violaría Kraft). Además siempre existe un código con $H \le \bar L < H+1$ (por ejemplo $l_i=\lceil\log_2 1/p_i\rceil$), y con extensiones $\bar L_n/n \to H$.
- **Código compacto**: el que tiene la menor $\bar L$ posible entre los unívocamente decodificables para esa fuente. Huffman lo construye.
  - Si $\bar L = H$, el código es compacto.
  - La recíproca no vale: un código compacto puede tener $\bar L > H$.
- **Eficiencia**: $\eta = H(S)/\bar L \le 1$. **No puede ser mayor a 1** porque $\bar L \ge H$. **Redundancia**: $1-\eta$.
- **"¿Es posible codificar la fuente con longitudes menores?"** (2da fecha dic-2008):
  - Un símbolo individual puede tener una palabra más corta que su información $I(s_i)$.
  - Pero la **longitud media** de un código unívoco **nunca** puede bajar de $H(S)$.
  - Se puede **acercar** a $H$ codificando extensiones de la fuente.
  - Para bajar de ahí habría que cambiar el **modelo** (una fuente con memoria tiene menor $H$) o aceptar **pérdida** (compresión con pérdida).
  - ⚠️ El wiki responde "Longitud media = H". Eso es solo el caso ideal: la relación general es $\bar L \ge H$.
- **Archivo codificado con un código ALFA** (dic-2007): si ALFA es unívocamente decodificable, entonces $\bar L_{ALFA} \ge H(S)$. Por ejemplo, ASCII de 7 bits tiene $\bar L = 7 \ge H$.

<a id="a7"></a>
### A7. Compresión de un texto ASCII con un método estadístico (Huffman)

1. **Modelar la fuente**: contar la frecuencia de cada carácter en el texto y estimar $p_i$ (modelo de memoria nula sobre caracteres; se podrían usar pares o palabras, pero la tabla crece exponencialmente).
2. **Construir el código de Huffman**:
   - Ordenar los símbolos por probabilidad.
   - Combinar los dos menos probables en un nodo cuya probabilidad es la suma, y repetir hasta que quede un solo nodo (el árbol).
   - Asignar 0/1 a las ramas. Resultado: los símbolos frecuentes quedan con palabras cortas y los raros con palabras largas.
3. **Codificar** el texto y **transmitir también el código** (la tabla o el árbol, o las frecuencias) para que el receptor pueda decodificar.

**Relaciones de TI que se cumplen o se usan:**
- El código es **instantáneo**: cumple la condición de prefijos y por lo tanto Kraft.
- Huffman es **compacto** (óptimo) entre los códigos símbolo a símbolo: $H(S)\le \bar L < H(S)+1$.
- La compresión lograda es ≈ $8/\bar L$ (o $7/\bar L$) respecto de ASCII, y nunca puede superar $8/H(S)$.
- Para acercarse más a $H$: codificar extensiones, usar modelos con contexto, codificación aritmética, o métodos de diccionario (LZ77/LZW).

<a id="a8"></a>
### A8. Dos conclusiones prácticas de la Teoría de la Información

1. **La compresión sin pérdida tiene un límite**: no se puede representar una fuente con menos de $H(S)$ bits/símbolo en promedio (primer teorema de Shannon), pero sí acercarse tanto como se quiera (Huffman, extensiones). Esa es la base de zip, PNG, etc.
2. **Todo canal tiene una capacidad máxima** $C = B\log_2(1+S/N)$. Si la tasa de información es $R < C$, existe una codificación que transmite con probabilidad de error **arbitrariamente baja**, aunque haya ruido (segundo teorema de Shannon). Si $R > C$, es imposible. Para transmitir más rápido hay que conseguir más ancho de banda o mejor S/N. No alcanza con "mandar más rápido".
3. (Extra) **Separación fuente/canal**: primero se elimina la redundancia (compresión) y después se agrega redundancia *controlada* (códigos correctores) adaptada al canal.
4. (Extra) **Seguridad**: el secreto perfecto exige una clave con al menos tanta entropía como el mensaje ([A12](#a12)).

<a id="a9"></a>
### A9. Diagrama del sistema de comunicaciones y ubicación de $\bar L\ge H(S)$, $C=B\log_2(1+S/N)$, $H=\sum p_k\log_2(1/p_k)$ (y también $I$ y $H/T_s \le C/T_c$)

```
 ┌────────┐   ┌──────────────┐   ┌──────────────┐   ┌───────────┐            ┌─────────────┐   ┌──────────────┐   ┌──────────────┐   ┌─────────┐
 │ Fuente │──▶│ Codificador  │──▶│ Codificador  │──▶│ Modulador │──▶ CANAL ──▶│ Demodulador │──▶│ Decodificador│──▶│ Decodificador│──▶│ Destino │
 │   S    │   │  de fuente   │   │  de canal    │   │ /Transm.  │  (B Hz)    │  /Receptor  │   │  de canal    │   │  de fuente   │   │         │
 └────────┘   └──────────────┘   └──────────────┘   └───────────┘     ▲      └─────────────┘   └──────────────┘   └──────────────┘   └─────────┘
  I, H(S)        L̄ ≥ H(S)        H/Ts ≤ C/Tc                       Ruido N
                                                                 C = B·log2(1+S/N)
```

| Relación | Dónde va | Significado | Unidades |
|---|---|---|---|
| $I = \log_2 \frac{1}{p_k}$ | Fuente | Información que aporta un símbolo de probabilidad $p_k$ | bits ($p_k$ es adimensional) |
| $H = \sum_k p_k \log_2 \frac1{p_k}$ | Fuente | **Entropía**: información media por símbolo de una fuente de memoria nula ([A2](#a2)) | bits/símbolo |
| $\bar L \ge H(S)$ | Codificador de fuente | **Primer teorema de Shannon** (codificación sin ruido): la longitud media de un código unívoco no puede ser menor que la entropía ([A6](#a6)) | $\bar L$ en dígitos binarios/símbolo |
| $C = B\log_2(1+S/N)$ | Canal | **Shannon-Hartley**: capacidad máxima del canal con ruido blanco gaussiano ([A11](#a11)) | $C$ en bits/s, $B$ en Hz, $S/N$ adimensional (cociente de potencias, W/W; se suele dar en dB: $10\log_{10} S/N$) |
| $\frac{H(S)}{T_s} \le \frac{C}{T_c}$ | Codificador de canal | **Teorema de codificación de canal** (segundo teorema de Shannon): si la tasa de información de la fuente no supera la capacidad del canal, existe un código que transmite con error arbitrariamente chico | $T_s$: segundos entre símbolos de la fuente. $T_c$: segundos entre usos del canal. Acá $C$ está en **bits por uso de canal** (no bits/s) |

- Las **igualdades** son definiciones: $I$, $H$ y $C$.
- Las **desigualdades** son teoremas: $\bar L\ge H$ es el primer teorema de Shannon y $H/T_s\le C/T_c$ es el segundo.
- En el final del 08/08/2017 se pide también la "U". No aparece en ninguna fórmula: probablemente sea un error de tipeo.

<a id="a10"></a>
### A10. Relación entre una fuente aleatoria de memoria nula y la posibilidad de transmitir sus símbolos por un canal binario con ruido

1. La fuente produce en promedio $H(S)$ bits de información por símbolo, uno cada $T_s$ segundos. Su **tasa de información** es $R = H(S)/T_s$ bits/s.
2. El **codificador de fuente** representa cada símbolo con $\bar L \ge H(S)$ dígitos binarios (primer teorema), quitando redundancia.
3. El canal binario con ruido (canal binario simétrico con probabilidad de error $p$) tiene capacidad $C = 1 - H(p)$ bits por uso, donde $H(p)$ es la entropía binaria.
   - Ejemplo: con $p = 0.11$, $H(p)\approx 0.5$ y entonces $C\approx 0.5$: se necesitan al menos 2 usos del canal por bit de información.
4. **Teorema de codificación de canal**: si $\frac{H(S)}{T_s} \le \frac{C}{T_c}$, existe un **código de canal**, que agrega redundancia controlada (códigos correctores), con el que la probabilidad de error es arbitrariamente baja. Si no se cumple, es imposible: siempre quedan errores.
5. Si el canal físico es analógico, su capacidad está dada por $C = B\log_2(1+S/N)$ bits/s ([A11](#a11)).

Conclusión: el ruido **no** impide la comunicación confiable. Solo limita la **velocidad** máxima a la que se puede transmitir confiablemente.

<a id="a11"></a>
### A11. Ancho de banda y capacidad de un canal (Nyquist y Shannon). Relación entre ruido y capacidad

- **Nyquist (canal sin ruido)**: por un canal de ancho de banda $B$ se pueden enviar como máximo $2B$ símbolos/s (baudios). Con $M$ niveles: $C = 2B\log_2 M$ bits/s. Sin ruido se podría aumentar $M$ indefinidamente.
- **Shannon-Hartley (canal con ruido gaussiano)**:
  $$C = B \log_2\left(1+\frac{S}{N}\right)$$
  - $C$: capacidad en bits/s. $B$: ancho de banda en Hz. $S/N$: relación señal/ruido como cociente de potencias (adimensional). Si viene en dB, se convierte con $S/N = 10^{dB/10}$.
  - El ruido limita cuántos niveles se pueden distinguir: $M \approx \sqrt{1+S/N}$.
- **Interpretación**:
  - Es la **tasa máxima teórica de información libre de errores**. Shannon prueba que existe una codificación que la alcanza, pero no dice cuál.
  - La capacidad crece **linealmente con B** y solo **logarítmicamente con S/N**: duplicar la potencia rinde poco, más ancho de banda rinde mucho.
  - Más ruido (menor S/N) da menor capacidad.
- **Ejemplo**: línea telefónica con $B\approx 3100$ Hz (300–3400 Hz) y S/N = 30 dB = 1000 → $C \approx 3100\cdot\log_2 1001 \approx 31$ kbps. Esto explica por qué los módems analógicos se estancaron en 33,6 kbps. Los de 56k funcionan porque el tramo desde la central ya es digital.
- ⚠️ No confundir "capacidad = delay × bandwidth": eso es el *producto delay×ancho de banda* (cuántos bits "caben en el caño"), un concepto distinto.

<a id="a12"></a>
### A12. ¿Existen sistemas criptográficos perfectamente seguros (Shannon)? ¿Se usan? Mayor aporte de Shannon

- **Secreto perfecto** (Shannon, 1949): el criptograma no aporta **ninguna** información sobre el mensaje: $P(M\mid C) = P(M)$, o sea $I(M;C)=0$. Ni con poder de cómputo infinito se puede romper.
- Shannon demostró que **existen** y que requieren $H(K) \ge H(M)$: una clave al menos tan larga (en entropía) como el mensaje.
- El ejemplo es el **one-time pad** (cifrado de Vernam): $C = M \oplus K$, con $K$ **realmente aleatoria**, tan larga como el mensaje y **usada una sola vez**.
- **¿Se usan en redes?** Prácticamente **no**:
  - Hay que distribuir de forma segura una clave tan larga como todo lo que se va a transmitir. Si existiera ese canal seguro, se podría mandar el mensaje por ahí.
  - Hace falta generar mucha aleatoriedad real.
  - Reutilizar la clave rompe la seguridad.
  - Solo se usaron en nichos (canales diplomáticos o militares, el "teléfono rojo"). En la práctica se usa seguridad **computacional**: AES, RSA, etc.
- **Mayor aporte de Shannon a la materia** (pregunta oral 2023): la *Teoría matemática de la comunicación* (1948).
  - Definió y midió la información (bit, entropía).
  - Fijó el límite de la compresión ($\bar L\ge H$).
  - Fijó la **capacidad de canal**: se puede transmitir sin errores sobre un canal ruidoso si $R<C$.
  - Además fundó la criptografía moderna (secreto perfecto, one-time pad) y aportó el teorema de muestreo.

---

## B. Nivel físico

<a id="b1"></a>
### B1. ¿Qué es el ancho de banda? (de un medio, de una señal, de una línea analógica)

- **Ancho de banda de un medio de transmisión**: el **rango de frecuencias** que el medio deja pasar sin atenuación significativa (por ejemplo, donde la atenuación es menor a 3 dB): $B = f_{max} - f_{min}$, en **Hz**. Es una propiedad analógica: el medio se comporta como un filtro pasabanda.
- **Ancho de banda de una señal**: el ancho de su **espectro** (el rango de frecuencias de sus componentes de Fourier). Suele ser infinito en teoría, así que se habla de **ancho de banda efectivo**: la banda donde se concentra la mayor parte de la energía.
- **A qué señales se relaciona**: a todas. Por Fourier, cualquier señal es una suma de senoidales. Las componentes que caen fuera del BW del medio se pierden o se atenúan, y la señal llega deformada ([B2](#b2)).
- **No confundir con tasa de transferencia (bps)**. En redes se dice "ancho de banda" coloquialmente por bits/s, pero el ancho de banda es en Hz. La relación entre ambos la dan Nyquist y Shannon ([A11](#a11)).
- **Línea telefónica analógica**: ≈ 300–3400 Hz, es decir ≈ 3,1 kHz, por los filtros de la central. El par de cobre en sí tiene mucho más ancho de banda (por eso existe ADSL).

<a id="b2"></a>
### B2. Fourier: ¿qué pasa con una onda cuadrada que entra a un canal de ancho de banda limitado? ¿Qué ondas se pueden transmitir?

- **Fourier**: toda señal periódica es una suma de senoidales (armónicas) con frecuencias múltiplos de la fundamental.
- **Onda cuadrada simétrica** de amplitud $\pm A$ y frecuencia $f$:
  $$x(t) = \frac{4A}{\pi}\sum_{k\ \text{impar}} \frac{1}{k}\sin(2\pi k f t) = \frac{4A}{\pi}\left[\sin(2\pi f t) + \tfrac13\sin(2\pi\,3f\,t) + \tfrac15\sin(2\pi\,5f\,t)+\dots\right]$$
  - Tiene solo armónicas **impares**, con amplitud decreciente $1/k$.
  - Su valor medio es 0, así que no tiene componente de continua.
  - Para reproducirla perfectamente hace falta **ancho de banda infinito**.
- El canal actúa como **filtro**: las armónicas fuera de $[f_{inf}, f_{sup}]$ se eliminan. Cuantas más armónicas pasan, más se parece la salida a la cuadrada original.

**Ejercicios que aparecieron:**

| Señal | Canal | Armónicas que pasan | Qué llega |
|---|---|---|---|
| ±5 V, 100 MHz | 0 – 120 MHz | solo $f$ (3f = 300 MHz no) | **Senoidal** de 100 MHz y amplitud $\frac{4}{\pi}\cdot5 \approx 6{,}37$ V |
| ±1 V, 20 MHz | 0 – 58 MHz | solo $f$ (3f = 60 MHz > 58) | **Senoidal** de 20 MHz y ≈ 1,27 V |
| ±1 V, 10 MHz | 10 Hz – 35 MHz | $f$ y $3f$ (30 MHz) | **Cuadrada "redondeada"**: fundamental de 1,27 V + 3ª armónica de 0,42 V (con ondulaciones). El corte inferior de 10 Hz no afecta porque no hay continua |
| ±5 V, 3 kHz | 10 Hz – 4 kHz | solo $f$ | **Senoidal** de 3 kHz y ≈ 6,37 V |
| 10 kHz | BW 15 kHz | solo $f$ (30 kHz no) | **Senoidal** de 10 kHz |

⚠️ En el final del 03/03/2017 el wiki pone la amplitud como $4/\pi$. Falta multiplicar por $A$ (5 V).

- **"¿Cómo puedo transmitir la información de esa onda por ese canal?"** (3 kHz por 4 kHz):
  - Aunque llegue una senoidal, el receptor puede **regenerar** los bits detectando el signo o los cruces por cero, con un comparador. Por Nyquist, un canal de 4 kHz admite hasta 8 kbaudios.
  - En general, la solución es **modular** una portadora que entre en la banda (módem, [B7](#b7)) o usar una codificación multinivel.
- **¿Se puede pasar una señal cuadrada por un medio de transmisión?** No de forma perfecta (necesitaría BW infinito). Solo una aproximación, si el BW cubre varias armónicas. Por un BW de 3000 Hz (teléfono), una cuadrada de frecuencia comparable pierde casi todas sus armónicas: por eso hace falta un módem.
- **Tipos de ondas**:
  - **Senoidales**: sí pasan, si su frecuencia está dentro de la banda. Por eso se usan como portadora.
  - **Triangulares**: tienen armónicas impares que decaen como $1/k^2$, más rápido que la cuadrada, así que con pocas armónicas se aproximan mejor.
  - **Cuadradas**: siempre llegan deformadas.
- **¿Lleva información una señal cuadrada periódica?** **No.** Una vez conocida su forma y su período es totalmente **predecible**: $P=1$, entonces $I=0$. La información está en las **variaciones impredecibles** (cambios de nivel que dependen de los datos).
- **¿Pasa una onda digital por un cable de cobre?** Sí: el par trenzado tiene un BW de MHz (Ethernet transmite en banda base con codificación de línea: Manchester, 4B5B, PAM). Igual se deforma y se atenúa con la distancia, por eso hay límites de longitud y repetidores. Lo que no deja pasar una "onda digital" es la **línea telefónica** filtrada a 3,1 kHz.

<a id="b3"></a>
### B3. Señal analógica vs señal digital

- **Analógica**: continua en el tiempo y en amplitud; puede tomar infinitos valores (voz, por ejemplo).
- **Digital**: discreta; toma un **conjunto finito de niveles** en instantes discretos.
- ⚠️ El wiki define mal la analógica ("se limita a un conjunto finito de niveles"): eso es la digital.
- Datos y señales se combinan de 4 maneras:

| Dato → Señal | Técnica | Ejemplo |
|---|---|---|
| Digital → Digital | Codificación de línea (NRZ, Manchester, 4B5B) | Ethernet |
| Digital → Analógica | **Modulación** (ASK, FSK, PSK, QAM) | **Módem**, WiFi |
| Analógica → Digital | **Digitalización** (PCM) | **Códec**, telefonía digital |
| Analógica → Analógica | Modulación AM/FM | Radio |

<a id="b4"></a>
### B4. ¿Cómo se digitaliza una señal analógica? (conversión A/D, modulación vs digitalización)

1. **Filtrado pasabajos (anti-aliasing)**: limita la señal a un ancho de banda $B$.
2. **Muestreo**: tomar muestras de la amplitud a intervalos regulares. **Teorema de Nyquist**: hay que muestrear a $f_s \ge 2B$ para poder reconstruir la señal. Si se muestrea más lento, aparece **aliasing**. Ejemplo: voz con $B=4$ kHz → $f_s=8000$ muestras/s (una cada 125 μs).
3. **Retención (sample & hold)**: mantener el valor de la muestra el tiempo necesario para medirla.
4. **Cuantificación**: aproximar cada muestra a uno de $2^n$ niveles discretos. Introduce **ruido de cuantificación**; la relación señal/ruido de cuantificación es $SQNR \approx 6{,}02\,n + 1{,}76$ dB, o sea ~6 dB por bit.
5. **Codificación**: representar cada nivel con $n$ bits.

- Tasa resultante: $f_s \times n$. Telefonía: 8000 × 8 = **64 kbps**. CD: 44.100 × 16 × 2 canales ≈ 1,41 Mbps.
- **Proceso inverso (D/A)**: decodificar, generar los niveles y filtrar para reconstruir la señal.
- **Modulación vs digitalización**:
  - La **modulación** monta datos (digitales o analógicos) sobre una **portadora analógica** para adaptarlos al medio. Lo hace el **módem**.
  - La **digitalización** convierte una **señal analógica en bits**. Lo hace el **códec**.

<a id="b5"></a>
### B5. PCM y troncal E1. ¿Por qué se necesitan módems para transportar datos digitales por la red telefónica?

**PCM (Pulse Code Modulation) aplicado a la voz:**
- Muestreo a $2 \times 4$ kHz = **8000 muestras/s**.
- Cuantificación **no uniforme** (compansión: ley A en Europa y Argentina, ley μ en EE.UU.) con **8 bits** por muestra.
- Resultado: **64 kbps por canal** (DS0).

**E1**: multiplexación **TDM síncrona** de **32 time slots** de 8 bits cada 125 μs. Son 256 bits por trama × 8000 tramas/s = **2,048 Mbps** (= 32 × 64 kbps).
- Slot 0: sincronismo / alineación de trama.
- Slot 16: señalización.
- Los 30 restantes: canales de voz.

⚠️ El wiki (03/03/2017) calcula 8 kbps × 32 = 256 kbps. **Es incorrecto**: se olvida de los 8 bits por muestra.

**¿Por qué módems?**
- La red telefónica se diseñó para **voz**: el bucle de abonado y las interfaces de la central filtran a **300–3400 Hz**, y el códec de la central muestrea la "voz" a 8 kHz.
- Una señal digital en banda base (cuadrada) no entra en ese ancho de banda: sus armónicas se cortan ([B2](#b2)).
- Por eso hay que **modular** una portadora dentro de la banda vocal (FSK, PSK, QAM). Para la central, los datos del usuario son "voz".
- Entre centrales la red ya es digital (E1), pero el acceso del abonado es analógico.

<a id="b6"></a>
### B6. ¿Por qué PCM telefónico usa 8 bits por muestra y el CD de audio 16?

- La cantidad de **bits por muestra** define la cantidad de niveles de cuantificación ($2^n$), y con ellos el **ruido de cuantificación** y el **rango dinámico**: ~6 dB por bit.
- **Telefonía**: el objetivo es la **inteligibilidad**, no la fidelidad. 8 bits con cuantificación **logarítmica** (ley A/μ) dan una calidad comparable a ~12–13 bits lineales, suficiente para la voz, y mantienen el canal en 64 kbps. En algunos sistemas (T1) incluso se "roba" un bit para señalización.
- **CD**: el objetivo es **alta fidelidad** de música, con un rango dinámico ~96 dB. Eso exige 16 bits lineales. Además se muestrea a 44,1 kHz para cubrir los 20 kHz audibles.
- Nota del wiki: la pregunta es sobre **bits por muestra**, no sobre la frecuencia de muestreo. Nyquist (no Shannon) fija la frecuencia de muestreo y no dice nada de la cantidad de bits.

<a id="b7"></a>
### B7. ¿Qué es un módem? ¿Para qué sirve la modulación? Módem vs códec / conversor A/D. ¿Puedo pasar señales digitales y analógicas por la línea telefónica?

- **MOdulador-DEModulador**: convierte **datos digitales** en una **señal analógica** apta para un medio pasabanda (línea telefónica, coaxial, radio) y hace la conversión inversa del otro lado.
- **¿Por qué es necesario?** Porque un medio con ancho de banda limitado no deja pasar una señal cuadrada ([B2](#b2)). Hay que usar una **portadora senoidal** dentro de la banda del medio.
- **Modulación**: variar un parámetro de la portadora según los datos.
  - **ASK**: amplitud.
  - **FSK**: frecuencia.
  - **PSK**: fase.
  - **QAM**: amplitud + fase. Varios bits por símbolo dan más bps con los mismos baudios.
- La modulación también permite **multiplexar en frecuencia** (FDM): ADSL separa voz, upstream y downstream en distintas bandas del mismo par.
- **Módem vs códec (conversor A/D)**:
  - El **códec** hace lo inverso: toma una señal **analógica** (voz) y la convierte en **bits** (PCM), y viceversa.
  - El **módem** toma **bits** y genera una señal **analógica**.
  - **No son intercambiables**: el códec reconstruye una señal analógica a partir de las muestras que generó otro códec, pero no puede convertir a analógico cualquier dato digital.
  - Internamente un módem moderno usa conversores A/D y D/A más un DSP.
- **¿Señales digitales y analógicas por la línea telefónica?**
  - En el bucle de abonado viajan señales **analógicas**. Pero pueden llevar datos digitales (modulados por un módem) y voz.
  - Para la red, el módem "suena" como una persona hablando.
  - Con ADSL voz y datos viajan **al mismo tiempo**, multiplexados en frecuencia.

<a id="b8"></a>
### B8. Sincrónico vs asincrónico (¿es lo mismo en nivel 1 que en nivel de aplicación?)

- **Nivel físico/enlace** (sincronización de relojes de bit):
  - **Asincrónica**: cada carácter viaja enmarcado con bits de start/stop. Los relojes no están sincronizados y se resincronizan en cada carácter (RS-232/UART). Simple, con mucho overhead.
  - **Sincrónica**: bloques largos de bits. El reloj se recupera de la señal (Manchester, transiciones garantizadas) o va por una línea aparte; hay preámbulos y flags. Más eficiente.
- **Nivel de aplicación** (acoplamiento temporal de las partes):
  - **Sincrónica**: ambas partes participan al mismo tiempo y el que pide espera la respuesta (llamada telefónica, RPC, HTTP request/response).
  - **Asincrónica**: desacoplada en el tiempo (mail con store-and-forward, colas de mensajes).
- **No es lo mismo**: en N1 se trata de sincronizar el reloj de bit. En aplicación, de si emisor y receptor necesitan estar activos y coordinados al mismo tiempo.

---

## C. Performance

<a id="c1"></a>
### C1. Delay vs RTT: componentes del retardo, diagrama, cuáles son despreciables, ejemplos asimétricos. Tiempo y velocidad de propagación

**Delay (latencia en un sentido)** = suma, **en cada salto**, de:

| Componente | Fórmula / causa | Dónde ocurre | Valores típicos |
|---|---|---|---|
| **T. de transmisión** $T_{tx}$ | $\frac{\text{tamaño}}{\text{BW del enlace}}$: tiempo de "poner" los bits en el medio | En la interfaz de salida de cada nodo (host o router) | 1500 B a 1 Gbps = 12 μs; a 56 kbps = 214 ms |
| **T. de propagación** $T_{prop}$ | $\frac{\text{distancia}}{v_{prop}}$, con $v_{prop}\approx 2\times10^8$ m/s (≈ 0,66 c) en cobre y fibra | En cada **enlace** | 5 μs/km. Bs As–Miami ≈ 35 ms; satélite GEO ≈ 120 ms por tramo |
| **T. de encolado** $T_{cola}$ | Espera en el buffer del router. Variable según la carga: causa **jitter** | En cada **router/switch** (cola de salida) | 0 a cientos de ms (congestión, bufferbloat) |
| **T. de procesamiento** $T_{proc}$ | Leer el header, consultar la tabla, checksum | En cada **router** | μs. **Casi siempre despreciable** |

**RTT** = delay de ida + delay de vuelta (+ el procesamiento del receptor). Si el camino es simétrico, $\text{RTT} \approx 2 \times \text{delay}$. Puede **no ser simétrico**:
- rutas de ida y vuelta distintas;
- enlaces asimétricos (ADSL: la subida es más lenta);
- los datos son grandes y el ACK es chico, así que el $T_{tx}$ de ida es mayor.

**Diagrama:**
```
 Host A ──link1──▶ [R1] ──link2──▶ [R2] ──link3──▶ Host B
   │Ttx            │Tproc+Tcola+Ttx │Tproc+Tcola+Ttx
   └── Tprop(link1) ┘└── Tprop(link2) ┘└── Tprop(link3) ┘
  Delay = Σ_saltos (Tproc + Tcola + Ttx + Tprop)       RTT = Delay(A→B) + Delay(B→A)
```

**¿Cuáles son despreciables y cuáles significativos?**
- $T_{proc}$: casi siempre despreciable.
- $T_{prop}$: despreciable en una LAN; **dominante** en enlaces largos.
- $T_{tx}$: despreciable en enlaces rápidos con paquetes chicos; **dominante** en enlaces lentos.
- $T_{cola}$: domina cuando hay congestión.

**Ejemplos de delays donde predomina un componente distinto:**
1. Enlace satelital de 1 Gbps: domina la **propagación** (~250 ms de ida).
2. Dos PCs en la misma oficina unidas por un enlace serie de 9600 bps: domina la **transmisión**.
3. Router hogareño con el upstream saturado por P2P: domina el **encolado** (bufferbloat).

**¿Se puede mejorar el tiempo de propagación?**
- No más allá de la física: la velocidad está acotada por la de la luz en el medio.
- Lo que sí se puede es **reducir la distancia**: CDNs y cachés cerca del usuario, servidores locales, rutas más directas, satélites LEO en lugar de GEO, enlaces por aire (microondas, ~c) en lugar de fibra (~0,66 c).

**"¿Cuál es la velocidad de propagación?"**: **no** es "la velocidad de la luz" (Righetti insistía con esto). En medios guiados es ≈ **2/3 a 0,7 c** (~200.000 km/s). En el aire es ≈ c.

**"Lo que más tarda en un enlace punto a punto es el tiempo de propagación, ¿qué es?"**: es el tiempo que tarda **un bit** (el frente de la señal) en recorrer físicamente el enlace, desde que sale del emisor hasta que llega al receptor. No depende del tamaño del paquete ni del ancho de banda.

<a id="c2"></a>
### C2. Throughput y delay en función de la carga. Potencia (throughput/delay), zona de congestión, clasificación de mecanismos

```
 Throughput                     Delay                          Potencia = Thr/Delay
   │      ___________ C          │                 │            │      ╭─╮
   │     /           ╲ (colapso) │                ╱             │     ╱   ╲
   │    /                        │              ╱               │    ╱     ╲
   │   /                         │          __╱                 │   ╱       ╲___
   │  /                          │ ________╱                    │  ╱  óptimo    ╲__ congestión
   └──────────────── carga       └──────────────── carga        └───────────────── carga
```
- **Throughput**: crece linealmente con la carga ofrecida hasta acercarse a la capacidad $C$, se satura y, si la congestión provoca descartes y retransmisiones, **cae** (colapso por congestión).
- **Delay**: casi constante (propagación + transmisión) a baja carga. Crece muy rápido cerca de la capacidad por el **encolado**. En una cola M/M/1, $D = 1/(\mu-\lambda) \to \infty$ cuando $\lambda\to\mu$.
- **Potencia** = Throughput / Delay: crece, tiene un **máximo** (el punto óptimo de operación, la "rodilla") y después cae hacia 0.
- **Congestión**: es la zona **a la derecha del máximo**, con la carga cerca de la capacidad o por encima. Llegan más paquetes de los que la red puede procesar con sus recursos (ancho de banda, buffers, CPU): las colas se llenan, hay descartes y retransmisiones, el throughput útil cae y el delay explota.
- **¿Se puede aplicar QoS en esa zona?** **Sí**, y es justamente donde tiene sentido. Sin congestión todos los flujos pasan bien. Con congestión hay que decidir quién espera o quién se descarta: prioridades, WFQ, DiffServ, reservas ([E7](#e7)).
- **Clasificación de los mecanismos de control de congestión:**
  - **Lazo abierto** (prevención, sin realimentación): control de admisión, reserva de recursos, traffic shaping (leaky bucket).
  - **Lazo cerrado** (con realimentación): implícita (TCP detecta pérdidas o aumento del RTT) o explícita (ECN, DECbit, choke packets, celdas RM de ATM).
  - Otras clasificaciones: **centrado en el router vs en el host**; **basado en reserva vs basado en realimentación**; **por ventana vs por tasa**.
  - También se distingue el **control** de congestión (reaccionar una vez que ocurre: TCP Reno) de la **prevención** (anticiparse: RED, DECbit, TCP Vegas).
- **Dos soluciones posibles para evitar entrar en congestión**:
  1. Reservar recursos o hacer control de admisión (circuitos virtuales: no se admiten nuevos flujos si no hay capacidad).
  2. Avisar temprano a los emisores para que bajen su tasa (RED, ECN, DECbit) junto con fuentes que reaccionen (TCP).
- **Traffic shaping**: por ejemplo **leaky bucket**. Es de **lazo abierto** ([E5](#e5)).

<a id="c3"></a>
### C3. Ventana deslizante: throughput = W/RTT, regla $T < W/C$, objetivo en N2 y N4, evolución de W en TCP

- **Stop & wait**: se manda 1 trama y se espera su ACK. El throughput es $\frac{\text{tamaño}}{RTT}$, muy bajo cuando el producto delay × BW es grande.
- **Ventana deslizante**: se pueden tener hasta $W$ bytes enviados y sin confirmar. Throughput $\approx \min\left(\frac{W}{RTT}, C\right)$: se manda una ventana por RTT.
- **Regla $T < \frac{W}{C}$** (dic-2017). Sea $T$ el **RTT** [s], $W$ el **tamaño de ventana** [bits] y $C$ la **capacidad** del enlace [bits/s].
  - $W/C$ es el tiempo que se tarda en transmitir toda la ventana.
  - Si el RTT es menor, el primer ACK vuelve **antes** de que el emisor termine de mandar la ventana: nunca se frena y el enlace queda 100 % utilizado.
  - Equivale a $W \ge C\cdot RTT$: la ventana tiene que cubrir el **producto delay × ancho de banda** ("llenar el caño").
  - Si $T > W/C$, el emisor queda ocioso esperando ACKs y el throughput es $W/T < C$.
- **Objetivos de la ventana deslizante en N2 y N4**:
  - **Confiabilidad** (ARQ: ACKs, timeouts, retransmisión).
  - **Entrega en orden** (números de secuencia).
  - **Control de flujo** (el receptor limita la ventana).
  - **Uso eficiente del canal** (pipelining en vez de stop & wait).
  - En N4 (TCP), además, la ventana se usa para el **control de congestión**: es variable (cwnd).
- **Evolución típica de la ventana de congestión en TCP:**
```
 cwnd │            timeout
      │        /\    /\  │      3 dup ACKs: cwnd/2 (diente de sierra)
      │       /  \  /  \ │
      │ssthr /    \/    \│            /\    /
      │     /            │           /  \  /
      │    /  (lineal)   │  slow    /    \/
      │   / ← slow start │  start  /
      │  /  (exponencial)│ ↓      /
      │_/________________│_/_____/______________ tiempo
```

<a id="c4"></a>
### C4. Fórmula de Mathis $BW = \frac{MSS\cdot C}{RTT\sqrt{p}}$: hipótesis, deducción (diente de sierra), relación con la ventana deslizante de nivel 2

**Hipótesis del modelo** (Mathis, Semke, Mahdavi, Ott, 1997, *"The Macroscopic Behavior of the TCP Congestion Avoidance Algorithm"*):
- TCP Reno en **estado estacionario**, siempre en **congestion avoidance**: no hay slow start ni timeouts.
- Pérdidas **periódicas** con probabilidad $p$: se pierde 1 paquete cada $1/p$.
- Cada pérdida se detecta por 3 ACKs duplicados y la ventana cae a la mitad (fast retransmit / fast recovery).
- **RTT constante**, sin colas (varianza del RTT nula).
- El ancho de banda del enlace y la ventana del receptor **no limitan**.
- El emisor siempre tiene datos para enviar, y la conexión dura lo suficiente.

**Deducción:**
1. La cwnd oscila entre $W/2$ y $W$ (**diente de sierra**) y crece 1 MSS por RTT, así que cada ciclo dura $W/2$ RTTs.
2. Los paquetes enviados por ciclo son el área bajo la curva: $\left(\frac W2\right)^2 + \frac12\left(\frac W2\right)^2 = \frac{3}{8}W^2$.
3. Como hay una pérdida por ciclo, $\frac38 W^2 = \frac1p$, de donde $W=\sqrt{\frac{8}{3p}}$.
4. $BW = \frac{MSS\cdot\frac38W^2}{RTT\cdot\frac W2} = \frac{MSS}{RTT}\cdot\frac{3W}{4} = \frac{MSS}{RTT}\sqrt{\frac{3}{2p}}$, con $C=\sqrt{3/2}\approx 1{,}22$.

**Relación con la ventana deslizante de nivel 2.** Sí guarda relación:
- En N2, el throughput de una ventana fija sin errores es $\frac{W \cdot MSS}{RTT}$.
- Mathis tiene **la misma forma**: $\frac{MSS}{RTT}$ multiplicado por una **ventana promedio** $\frac{3W}{4} = \frac{C}{\sqrt p}$.

**Diferencias con N2:**
- En N2 (punto a punto sin errores) la ventana es **fija** y el RTT casi constante. El throughput solo depende de $W$ y del RTT.
- En TCP la ventana **varía** según la congestión (AIMD): la gobierna congestion avoidance. Las pérdidas son por **congestión**, el RTT es variable, y aparece la probabilidad de descarte $p$.
- El paper muestra que el modelo coincide con las simulaciones para $p$ chico (< ~0,1). Ese es el caso de un enlace de nivel 2 con pocos errores.

**Impacto de cada parámetro en la performance de TCP** (Castro, 2020):
- $BW \propto MSS$: segmentos más grandes dan más throughput.
- $BW \propto 1/RTT$: las conexiones lejanas son más lentas. Esto genera **injusticia** contra los flujos de RTT grande.
- $BW \propto 1/\sqrt p$: más pérdidas, menos throughput. Por eso TCP rinde mal en enlaces con errores (WiFi), donde interpreta los errores como congestión.

**Ejemplo**: MSS = 1460 B, RTT = 100 ms, p = $10^{-4}$ → $BW \approx \frac{11680}{0{,}1}\cdot\frac{1{,}22}{0{,}01}\approx 14$ Mbps.

**Lectura del límite**: con ancho de banda "infinito", lo que limita a TCP es $p$ y el RTT (y el tamaño máximo de ventana, [C5](#c5)). La fórmula aproxima el throughput de TCP mejor que el simple $BW < MSS/RTT$.

<a id="c5"></a>
### C5. Throughput máximo de TCP sin errores; limitante del throughput; cómo extender la ventana; velocidad inicial

- **Throughput ≤ ventana / RTT**, con ventana efectiva $=\min(cwnd, rwnd)$.
- Sin opciones, el campo AdvertisedWindow es de **16 bits**, así que la ventana máxima es **64 KB**:
  - RTT = 1 s → ≈ 524 kbps (64 KB/s).
  - RTT = 100 ms → ≈ 5,2 Mbps.
  - RTT = 10 ms → ≈ 52 Mbps.
- Con un canal sin errores y procesamiento infinito, el límite **depende exclusivamente del RTT** (y de la ventana máxima).
- **Cómo extender la ventana del receptor**: con la opción **Window Scale** (RFC 1323/7323), que se negocia en el SYN. El valor del campo se multiplica por $2^s$, con $s\le14$, lo que permite ventanas de hasta 1 GB.
- **Velocidad inicial de TCP** después de establecer la conexión:
  - Arranca en **slow start** con la ventana inicial **IW**: originalmente 1–2 MSS (RFC 3390: ≈ 4 KB; RFC 6928: 10 MSS).
  - La tasa inicial es ≈ $IW/RTT$ y se **duplica cada RTT** hasta ssthresh o hasta la primera pérdida ([F7](#f7)).

<a id="c6"></a>
### C6. Casos de "mi conexión en casa es más lenta de lo esperado" (ADSL 12 megas, "1 Giga", 1000 Mbps vs WiFi 7 Gbps, fibra 100 Mbps + WiFi 4, Netflix)

**Método**: el throughput extremo a extremo es el **mínimo** entre todos los tramos (WiFi/LAN, acceso contratado, red del ISP, Internet, servidor), **limitado además por TCP**.

**Factores a analizar:**
1. **Unidades**: "1000 MB" son en realidad **1000 Mbps** = 125 MB/s. Los clientes FTP y los navegadores muestran MB/s (bytes).
2. **"Hasta"**: es una velocidad máxima, no garantizada. El acceso es **compartido** (el coaxial HFC/DOCSIS se comparte con los vecinos, GPON también) y hay sobresuscripción. Además el servicio es **asimétrico** (bajada ≫ subida).
3. **WiFi**:
   - Las tasas anunciadas (7 Gbps en 802.11ac, 450/900 Mbps en 802.11n) son **tasas PHY teóricas** con muchas antenas y canales anchos (por ejemplo 8 streams a 160 MHz). La notebook suele tener 2×2.
   - Es un **medio compartido half-duplex** con CSMA/CA (DIFS, backoff, ACKs, preámbulos): el throughput real es ≈ **50–60 %** de la tasa PHY, **repartido entre todos** los dispositivos de la casa.
   - La **atenuación** (distancia, paredes) baja la tasa por adaptación de modulación. Un dispositivo lejos y lento ocupa el aire más tiempo y frena a todos (la "anomalía de performance" de 802.11).
   - Hay **interferencia** de las redes vecinas: en 2,4 GHz solo hay 3 canales que no se solapan (1, 6, 11). Además, nodo oculto.
4. **Ethernet de 100 Mbps** entre el módem y el AP o la PC: puede ser el cuello de botella.
5. **TCP**:
   - Throughput ≤ $W/RTT$. A un servidor en EE.UU. el RTT es ≈ 150–200 ms. Sin window scaling (64 KB): 64 KB / 0,2 s ≈ **2,6 Mbps**.
   - Con pérdidas, aplica Mathis ([C4](#c4)): $BW\propto \frac{MSS}{RTT\sqrt p}$.
   - Slow start al inicio. Una sola conexión (FTP) no llena el caño; además el ancho se reparte **equitativamente entre flujos** ([F10](#f10)).
6. **Subida saturada** (P2P, backups, videollamadas): los **ACKs** de la descarga suben por el upstream. Si está lleno, se encolan (bufferbloat), el RTT sube y la descarga se frena. El P2P además abre muchas conexiones (y a veces usa UDP, sin control de congestión) y acapara.
7. **Congestión en Internet** (enlaces internacionales) o un **servidor** saturado o con límite de tasa (un sitio "pirata").
8. **Overhead de headers** (~3–5 %).

**Cálculos de los enunciados:**
- **ADSL "12 megas"**, archivo de 2 GB, ¿PC por Ethernet 100 Mbps o notebook por WiFi 802.11n?
  - El cuello de botella es el **acceso de 12 Mbps**: 2 GB = 16 Gb, y 16 Gb / 12 Mbps ≈ 1333 s ≈ **22 min**, más el overhead.
  - Ni el WiFi n (≥ 100 Mbps reales) ni la Ethernet de 100 Mbps limitan, así que **da casi igual**.
  - Conviene la PC por cable: es más estable, full duplex, y no compite con otros dispositivos WiFi ni sufre interferencias. Pero la diferencia es chica salvo con mala señal. (La consigna pide "reflexionar": no hay una única respuesta.)
- **ADSL "1 Giga"** (en realidad ADSL no llega a 1 Gbps: sería fibra o HFC).
  - Significa "hasta 1 Gbps de **bajada**". Normalmente **no es simétrico**: la subida es mucho menor.
  - El AP 802.11ac wave 1 llega a ~845 Mbps según el gráfico, pero está conectado por **Ethernet FD de 100 Mbps**, igual que la PC. **Ambos caminos quedan limitados a 100 Mbps**: el cuello de botella es la LAN de 100 Mbps.
  - 2 GB a 100 Mbps ≈ **160 s** como mínimo. Conviene la **PC por cable**: en WiFi se suma el medio compartido half-duplex.
  - **10 GB desde EE.UU.**: el RTT es ≈ 150–200 ms.
    - Ideal (con window scaling y sin pérdidas): 80 Gb / 100 Mbps ≈ **800 s ≈ 13–14 min**.
    - Para llenar 100 Mbps con un RTT de 0,2 s hace falta una ventana ≥ 100 Mbps × 0,2 s = **2,5 MB**.
    - Con ventana de 64 KB: ≈ 2,6 Mbps → ≈ **8,5 h**.
    - Orden de magnitud: entre ~15 minutos y horas, según la ventana y las pérdidas.
  - **P2P usando el upstream**: satura la subida, los ACKs se demoran, sube el RTT y baja la descarga (punto 6).
  - **¿El WiFi es el cuello de botella?** En este escenario no: lo es la Ethernet de 100 Mbps. Salvo que haya mala señal o muchos usuarios.
- **Vecino físico con "1000 MB" y router WiFi 5 de 7 Gbps, bajando videos por FTP de un sitio pirata**: los 7 Gbps son PHY teórico (8 antenas, 160 MHz); el real es ~50 % y compartido. "1000 MB" son 1000 Mbps "hasta". El servidor está lejos y limitado; el RTT es alto y TCP queda limitado por ventana y pérdidas; hay una sola conexión FTP. El throughput es el **mínimo** de toda la cadena. Hay que mostrarle las cuentas ($W/RTT$, Mathis).
- **Fibra de 100/10 Mbps, 5 personas por WiFi 4, archivo de 800 GB por FTP desde EE.UU.**:
  - 800 GB = 6,4 Tb; a 100 Mbps son **64.000 s ≈ 18 h** en el mejor caso.
  - Los 100 Mbps se reparten entre los flujos de la casa (equidad de TCP).
  - El WiFi se comparte entre 5 dispositivos (algunos lejos, en el jardín, con tasas bajas), y hay interferencia de los vecinos con el mismo equipo en 2,4 GHz.
  - Pesan el RTT a EE.UU. y las pérdidas (Mathis), la subida de 10 Mbps cargada por los otros, y el servidor.
- **¿Por qué Netflix "anda mejor" si también usa TCP?**
  - Los servidores de la **CDN** (Open Connect) están **dentro del ISP**: el RTT es de pocos ms, así que TCP alcanza tasas mucho mayores (throughput ∝ 1/RTT).
  - Usa **streaming adaptativo** (DASH): ajusta la calidad al ancho de banda disponible y precarga en un **buffer**.
  - Necesita solo ~5–25 Mbps, no 100.
  - La percepción de fluidez no depende de usar todo el ancho de banda: depende de no vaciar el buffer.

---

## D. Enlace y redes LAN

<a id="d1"></a>
### D1. TDM, FDM y multiplexación (contención) estadística: escalabilidad e importancia en las LANs

- **FDM (multiplexación por división de frecuencia)**: el ancho de banda del medio se divide en **bandas** separadas por bandas de guarda. Cada flujo tiene su banda **todo el tiempo**. Ejemplos: radio FM, TV por cable, ADSL.
- **TDM síncrona (división de tiempo)**: el tiempo se divide en **ranuras (slots)** que se asignan cíclicamente (round robin) a cada flujo, **tenga o no datos**. Ejemplos: E1/T1, SONET/SDH.
- **Problema de FDM y TDM**:
  - La asignación es **estática**: si un flujo no tiene datos, su porción se desperdicia.
  - La cantidad de flujos tiene que conocerse de antemano.
  - Agregar usuarios exige reasignar bandas o slots.
  - **Escalan mal** con muchos usuarios de tráfico en **ráfagas** (bursty), que es el caso de los datos.
- **Multiplexación estadística (contención)**:
  - El enlace se comparte **bajo demanda**: cada paquete usa **toda la capacidad** cuando le toca.
  - La contención se resuelve con **colas** (FIFO en switches y routers) o con **protocolos de acceso al medio** en medios compartidos (ALOHA, CSMA/CD, CSMA/CA).
  - Aprovecha que no todos transmiten a la vez (ganancia estadística): es mucho más **eficiente** y **escala**.
  - Costo: retardo variable, posibles pérdidas o colisiones, y necesidad de control de congestión.
- **En las LANs**: muchos hosts comparten un medio (el bus de la Ethernet clásica, el aire en WiFi) con tráfico en ráfagas. La contención estadística permite **agregar hosts sin reconfigurar ni reservar nada** y que cada uno use todo el ancho de banda cuando los demás no transmiten.

<a id="d2"></a>
### D2. CSMA/CD vs CSMA/CA (MAC 802.3 vs 802.11): diferencias, tecnologías, capa, cómo interconectarlas, detección de portadora virtual, figura de CSMA/CA

**CSMA/CD** (Ethernet 802.3 clásica, half duplex, con hubs):
- Escuchar el medio antes de transmitir (1-persistente) y transmitir cuando está libre.
- **Mientras transmite, escucha**: si detecta una **colisión**, aborta y manda una señal de *jam* (32 bits).
- Hace **backoff exponencial binario**: espera $k\times 51{,}2\,\mu s$ con $k$ al azar en $[0, 2^n-1]$, para $n$ hasta 10, con un máximo de 16 intentos.
- Requiere un **tamaño mínimo de trama** (64 bytes = 512 bits) para que la colisión se detecte mientras todavía se está transmitiendo ($2\,T_{prop}$).
- **No hay ACK** a nivel MAC.
- Hoy, con switches full duplex, no hay colisiones y CSMA/CD quedó en desuso.

**CSMA/CA** (WiFi 802.11, DCF):
- En inalámbrico **no se pueden detectar colisiones** mientras se transmite:
  - la radio es half-duplex y la señal propia tapa a las demás;
  - la colisión ocurre **en el receptor**, no en el emisor (nodo oculto, [D3](#d3)).
- Por eso se intenta **evitarlas**:
  1. Si el medio está libre durante **DIFS**, se transmite.
  2. Si está ocupado, se espera a que se libere, después DIFS y después un **backoff aleatorio** (un contador de slots dentro de la ventana de contención CW, que se **congela** si el medio se vuelve a ocupar).
  3. El receptor responde con un **ACK** después de **SIFS**.
  4. Si no llega el ACK, se asume colisión: se duplica CW y se retransmite.
- Opcionalmente **RTS/CTS** (MACA/MACAW) para el nodo oculto.

**Diferencias fundamentales:**

| | 802.3 (Ethernet) | 802.11 (WiFi) |
|---|---|---|
| Estrategia | **Detección** de colisiones | **Evitación** de colisiones |
| Visibilidad | Todas las estaciones se "ven" (medio broadcast) | Alcance limitado: nodo oculto y expuesto |
| Confirmación | Sin ACK MAC | **ACK** obligatorio por trama unicast |
| Carrier sense | Físico | Físico + **virtual (NAV)** |
| Duplex | Half (hub) / full (switch) | Siempre half-duplex |
| Direcciones MAC | 2 | 3 o 4 (según ToDS/FromDS) |
| Otros | — | Asociación al AP, ahorro de energía, fragmentación, cifrado (WPA2/3), adaptación de tasa |

- **Tecnologías actuales**:
  - CSMA/CD: Ethernet 10BASE-T/100BASE-TX en half duplex (hubs); también la Ethernet coaxial (10BASE5/10BASE2).
  - CSMA/CA: WiFi 802.11a/b/g/n/ac/ax, y también Zigbee (802.15.4).
- **Capa**: capa de **acceso a la red / enlace** del modelo TCP/IP (subcapa MAC).
- **¿Cómo interconectar dos nodos que usan uno y otro mecanismo?** Con un **bridge/switch de nivel 2 traductor**. Un **Access Point** hace exactamente eso: es un bridge 802.11 ↔ 802.3 que traduce el formato de trama y las direcciones. También se puede con un **router** de nivel 3.
- **Detección de portadora virtual**:
  - Cada trama (y cada RTS/CTS) lleva un campo **Duration** con el tiempo que va a ocupar el medio.
  - Las estaciones que la escuchan cargan ese valor en su **NAV** (*Network Allocation Vector*) y consideran el medio **ocupado** durante ese tiempo, aunque físicamente no detecten señal.
  - Con RTS/CTS, el CTS del receptor "reserva" el medio frente a nodos que no oyen al emisor: resuelve el **nodo oculto**.
  - Es "virtual" porque la estación no sensa la portadora: se entera de que el medio está ocupado por la información que viaja en las tramas. En Ethernet, en cambio, todos ven el medio completo.
- **Explicación de la figura de CSMA/CA** (DIFS → trama → SIFS → ACK → DIFS → ventana de contención):
  - Los espacios entre tramas definen **prioridades**: **SIFS < PIFS < DIFS**.
  - El ACK (y el CTS) usan **SIFS**, el más corto: nadie puede meterse entre una trama y su ACK.
  - PIFS es para el modo PCF (punto de coordinación). DIFS es para las tramas de datos normales.
  - Las estaciones que encontraron el medio ocupado ("defer access") esperan DIFS y después su backoff aleatorio en slots. Gana la que tiene el backoff menor; las demás **congelan** su contador y lo retoman en el próximo período de contención, lo que da cierta equidad.

<a id="d3"></a>
### D3. Problemas del nodo oculto y del nodo expuesto en WiFi

```
  Nodo oculto:     A ))) B ((( C        A y C no se escuchan entre sí; ambos alcanzan a B
  Nodo expuesto:   A ((( B ))) C ))) D   B transmite a A; C quiere transmitir a D
```
- **Nodo oculto**:
  - A transmite a B. C, que está fuera del alcance de A, sensa el medio "libre" y también transmite a B. Se produce una **colisión en B** que ni A ni C pueden detectar.
  - **Consecuencias**: colisiones frecuentes, retransmisiones, throughput bajo, más delay. El *carrier sense* no sirve.
  - **Solución**: **RTS/CTS**. A manda un RTS (con la duración); B responde con un CTS, que **C sí escucha**, y C se calla durante la transmisión (NAV).
- **Nodo expuesto**:
  - B transmite a A. C, que está en el alcance de B pero no de A, quiere transmitir a D, que está fuera del alcance de B.
  - C sensa el medio ocupado y **se abstiene innecesariamente**, aunque su transmisión no interferiría en A.
  - **Consecuencia**: se **desperdicia capacidad** (se pierde reuso espacial).
  - **MACA**: si C escucha el RTS de B pero **no** el CTS de A, sabe que está expuesto y podría transmitir. En la práctica es difícil de aprovechar, porque C necesita recibir los CTS/ACK de D, que colisionarían con la señal de B en C.
- **Diferencia**: el oculto provoca **colisiones** (falsos "libre"). El expuesto provoca **subutilización** (falsos "ocupado").

<a id="d4"></a>
### D4. Dominio de colisión vs dominio de broadcast; qué dispositivos los separan; VLANs en capa 2 y capa 3; usar IP para conectar LANs

- **Dominio de colisión**: conjunto de interfaces que comparten el medio, de modo que si dos transmiten a la vez **colisionan**. Es un segmento de nivel 1.
- **Dominio de broadcast**: conjunto de interfaces que reciben una trama de **broadcast de nivel 2** (`FF:FF:FF:FF:FF:FF`; por ejemplo ARP o DHCP). En IP equivale a una subred.

| Dispositivo | Capa | ¿Separa dominios de colisión? | ¿Separa dominios de broadcast? |
|---|---|---|---|
| Repetidor / Hub | 1 | No (todos los puertos en el mismo) | No |
| Bridge / Switch | 2 | **Sí** (cada puerto es un dominio; en full duplex no hay colisiones) | **No** (inunda los broadcasts), salvo con **VLANs** |
| Router | 3 | Sí | **Sí** (no reenvía broadcasts de N2) |

- **VLAN (IEEE 802.1Q)**: particiona **lógicamente** uno o varios switches en varias LANs virtuales independientes.
  - **Capa 2**:
    - Cada VLAN es un **dominio de broadcast separado**. Hosts de distintas VLANs no se ven a nivel 2 (no comparten broadcasts ni ARP), aunque estén en el mismo switch.
    - La pertenencia se define típicamente por **puerto** (también puede ser por MAC, etc.).
    - Entre switches se usan **enlaces trunk**: cada trama lleva un **tag 802.1Q** de 4 bytes con el **VLAN ID** (12 bits, 4094 VLANs) y la prioridad (PCP, 3 bits, para QoS 802.1p).
  - **Capa 3**:
    - Cada VLAN se corresponde normalmente con una **subred IP distinta**.
    - Para comunicar dos VLANs hace falta **ruteo**: un router "on a stick" con subinterfaces por VLAN, o un switch de capa 3.
  - **Beneficios**: menos tráfico de broadcast, seguridad o aislamiento, y la posibilidad de agrupar por función y no por ubicación física.
- **Usar direccionamiento IP para conectar distintas LANs**:
  - Cada LAN es una **red/subred IP** (prefijo/máscara).
  - Un **router** con una interfaz en cada LAN reenvía por prefijo de destino (tabla de ruteo, *longest prefix match*).
  - Dentro de la LAN se entrega por MAC, que se obtiene con **ARP**. Hacia afuera, el host manda al **default gateway** (la MAC del router).
  - Las IP de origen y destino se mantienen extremo a extremo; las **MAC cambian en cada salto**.

<a id="d5"></a>
### D5. Ethernet "no determinístico" vs Token Ring "determinístico"; comportamiento ante más estaciones o más tráfico (802.3 vs 802.5); acceso en tiempo acotado

- **Ethernet (CSMA/CD)**:
  - **Acceso aleatorio**: cualquiera transmite cuando ve el medio libre. Las colisiones y el backoff aleatorio hacen que **no se pueda acotar** el tiempo de acceso al medio (en teoría una estación podría esperar indefinidamente): es **no determinístico**.
  - Con poca carga es excelente: acceso inmediato.
  - Con **muchas estaciones o mucha carga**, aumentan las colisiones, la eficiencia cae y el retardo crece mucho. **La performance se degrada**.
- **Token Ring (802.5)**:
  - Circula un **token** y solo transmite quien lo tiene, durante un tiempo máximo de retención (THT).
  - El tiempo de acceso está **acotado**: $\le N\cdot THT + \text{latencia del anillo}$. Es **determinístico**.
  - Con carga alta es muy eficiente (no hay colisiones; eficiencia cercana al 100 %). Con poca carga paga la espera del token.
  - Agregar estaciones aumenta linealmente la cota de espera, pero **no colapsa**.
- **¿Cuál es más sensible a la pérdida de performance?** **Ethernet**: al aumentar la cantidad de estaciones que compiten aumentan las colisiones.
- **¿Se puede garantizar acceso al medio en tiempo acotado?**
  - En LANs con acceso controlado (token ring, token bus, polling), sí.
  - En redes de área amplia de conmutación de paquetes (datagramas, best effort), **no**, porque las colas son variables. Solo se puede con **reserva de recursos** (conmutación de circuitos/TDM, ATM CBR, IntServ).

<a id="d6"></a>
### D6. Switches en loop y Spanning Tree (cuándo arranca, cómo elige los enlaces, EtherChannel)

- **Problema**: dos o más switches/bridges con enlaces redundantes forman un **ciclo**.
  - Los broadcasts (y los unicast desconocidos) se inundan **indefinidamente**: es una **tormenta de broadcast**, porque en N2 no hay TTL.
  - Hay tramas duplicadas y las tablas MAC oscilan.
- **Solución: Spanning Tree Protocol** (IEEE 802.1D, Radia Perlman):
  - Los bridges intercambian **BPDUs** (mensajes de configuración) **desde que se encienden**, y después periódicamente (*hello* cada 2 s).
  - Se elige el **bridge raíz**: el de menor *bridge ID* (prioridad + MAC).
  - Cada bridge elige su **puerto raíz**: el de menor costo hacia la raíz.
  - En cada segmento se elige un **bridge designado**: el de menor costo, desempatando por ID.
  - Los puertos que no son raíz ni designados quedan **bloqueados**. El resultado es un **árbol sin ciclos** que mantiene los enlaces redundantes como backup.
  - Si dejan de llegar BPDUs (*max age*), se recalcula. RSTP (802.1w) converge mucho más rápido.
- **Cómo se eligen los enlaces**: por el **costo de camino**, que depende de la velocidad (en 802.1D: 10 Mbps = 100, 100 Mbps = 19, 1 Gbps = 4, 10 Gbps = 2). Se **prefieren los enlaces más rápidos**.
- **EtherChannel / LACP** (802.3ad/802.1AX):
  - Agrupa varios enlaces físicos en **uno lógico**. STP lo ve como **un solo enlace**, con un costo que corresponde a la **suma** de los anchos de banda, y no bloquea a sus miembros.
  - El tráfico se reparte entre los enlaces (por hash de flujo), y si uno se cae, el grupo sigue funcionando.

<a id="d7"></a>
### D7. Explique 802.11 (WiFi)

- **Arquitectura**:
  - **BSS**: un AP con sus estaciones.
  - **ESS**: varios APs unidos por un **sistema de distribución**, típicamente Ethernet.
  - Modo **ad hoc** (IBSS), sin AP.
- **Capa física**:
  - Bandas de 2,4, 5 y 6 GHz.
  - DSSS (802.11b, 11 Mbps); OFDM (a/g, 54 Mbps); MIMO y canales más anchos (n: hasta 600 Mbps; ac: Gbps; ax/WiFi 6: OFDMA).
  - **Adaptación de tasa** según la calidad de la señal.
- **MAC**: CSMA/CA con DIFS/SIFS, backoff y ACK; RTS/CTS y NAV (carrier sense virtual) ([D2](#d2)); nodo oculto y expuesto ([D3](#d3)); tramas con 4 campos de dirección.
- **Asociación**:
  - *Scanning* pasivo (escuchar los *beacons*) o activo (*probe request/response*).
  - Autenticación y asociación con un AP.
  - **Handoff** entre APs del mismo ESS.
- **Seguridad**: WEP (roto), WPA/WPA2 (AES-CCMP, 802.1X), WPA3.
- **Otros**: ahorro de energía (las estaciones duermen y el AP bufferea), fragmentación.
- **Performance real**: ≈ 50 % de la tasa nominal, compartida, half-duplex, sensible a la distancia y a las interferencias.

<a id="d8"></a>
### D8. WLAN con APs interconectados por una LAN 802.3 de 10 Mbps: velocidad a nivel IP entre dos notebooks, campos de dirección MAC, acceso a Internet (NAT)

**Topología**: Notebook A → (WiFi) → AP1 → (Ethernet 10 Mbps) → AP2 → (WiFi) → Notebook B.

- **802.11g (54 Mbps), APs en los canales 1 y 6**. Opciones: 54, 11, 10 o < 7 Mbps.
  - Los canales 1 y 6 **no se superponen**, así que cada tramo inalámbrico es un medio independiente.
  - 54 Mbps es la tasa **PHY** nominal: el throughput real de 802.11g es ≈ 20–25 Mbps (overhead de CSMA/CA, ACKs, preámbulos).
  - El tramo **Ethernet de 10 Mbps** es el cuello de botella, así que el resultado es ≤ 10 Mbps.
  - Hay que descontar el overhead de los headers (Ethernet, LLC, IP). Si la LAN es compartida (hub half-duplex, con CSMA/CD), además se comparte con los ACKs de TCP que vuelven y con otros hosts.
  - **Respuesta esperada: < 7 Mbps**. Nunca 54 ni 11, y 10 sería el ideal teórico de la Ethernet, inalcanzable a nivel IP.
- **802.11b (11 Mbps) con LAN de 10 Mbps**. Opciones: 11, 10 o < 9 Mbps.
  - El throughput real de 802.11b es ≈ 5–6 Mbps. El cuello de botella es el **WiFi**.
  - **Respuesta: < 9 Mbps**.
- **Campos de dirección MAC que intervienen**: 802.11 tiene **4 campos de dirección**, que se interpretan según los bits **ToDS/FromDS**.

| Tramo | ToDS/FromDS | Addr1 (receptor) | Addr2 (transmisor) | Addr3 | 
|---|---|---|---|---|
| A → AP1 (WiFi) | 1/0 | BSSID (MAC de AP1) | MAC A (origen) | MAC B (destino final) |
| AP1 → AP2 (Ethernet) | — | Dst = MAC B | Src = MAC A | (los APs son bridges transparentes) |
| AP2 → B (WiFi) | 0/1 | MAC B (destino) | BSSID (MAC de AP2) | MAC A (origen) |

  - La Addr4 solo se usa con ToDS = FromDS = 1 (WDS: un AP con otro AP por aire).
  - Si las notebooks estuvieran en subredes distintas, intervendría un router y las MAC cambiarían en él.
- **¿Cómo accede a Internet una notebook?**
  - El router hogareño o de borde tiene la **IP pública** (o una de CGNAT) en su interfaz WAN y hace **NAT/PAT**: traduce IP:puerto privados a su IP pública con distintos puertos.
  - Las notebooks reciben una **IP privada** (RFC 1918, por ejemplo 192.168.0.x) por **DHCP** y usan el router como **default gateway**.
  - Los **APs son bridges de nivel 2**: no necesitan IP pública (a lo sumo una privada para administrarlos) y **no hacen NAT**, salvo que estén configurados en modo router.

<a id="d9"></a>
### D9. Control de errores: métodos; qué se hace en N2, N3 y N4; por qué es más complejo en transporte; ¿son redundantes?

**Origen de los errores**: los errores de bits (ruido impulsivo, interferencia, atenuación) se producen en la **capa física**. Se **detectan** en capa 2 y hay verificaciones adicionales en capas 3 y 4.

**Métodos:**
- **Bit de paridad**: 1 bit cada $n$ para que la cantidad de 1s sea par (o impar). Detecta una cantidad **impar** de bits errados; no detecta errores de 2 bits.
- **Paridad bidimensional**: paridad por fila y por columna. Detecta todos los errores de 1, 2 y 3 bits y muchos de 4, y **corrige** errores de 1 bit.
- **Checksum de Internet**: suma en complemento a 1 de palabras de 16 bits, complementada.
  - Se usa en **IP** (solo cubre el header), **TCP** y **UDP** (header + datos + pseudo-header).
  - Es fácil de calcular en **software**, pero débil: por ejemplo, no detecta palabras reordenadas.
- **CRC**: se trata el mensaje como un polinomio, se divide por un generador $C(x)$ de grado $k$ y se envía el **resto** ($k$ bits). El receptor repite la división.
  - Detecta todos los errores de 1 y 2 bits, todos los de cantidad impar (si $(x+1)$ es factor del generador) y todas las **ráfagas** de longitud ≤ $k$.
  - Se implementa fácil en **hardware** (registro de desplazamiento + XOR). Ethernet y WiFi usan CRC-32.
- **Códigos correctores (FEC)**: Hamming, Reed-Solomon. **Corrigen** sin retransmitir; sirven en enlaces muy ruidosos o sin canal de retorno.
- **Recuperación por retransmisión (ARQ)**: stop & wait, go-back-N, selective repeat, con ACKs/NAKs y timeouts.

**Qué se hace en cada nivel:**

| Nivel | Errores de bits | Pérdida / desorden / otros |
|---|---|---|
| **N2** | **CRC** | En algunos enlaces hay ARQ con ACKs (WiFi, HDLC). Ethernet descarta la trama y no retransmite |
| **N3 (IP)** | **Checksum del header** (se recalcula en cada router porque cambia el TTL) | Errores de ruteo o entrega se reportan por **ICMP** (TTL excedido, destino inalcanzable). Sin retransmisión: es best effort |
| **N4** | **Checksum** de todo el segmento | **TCP**: números de secuencia, ACKs acumulativos, timeouts, retransmisión por timeout o por 3 ACKs duplicados; detecta pérdidas, duplicados y desorden. **UDP**: solo el checksum |

**¿Por qué el control es más complejo en transporte que en enlace?** (N2 punto a punto vs N4 extremo a extremo)
- **N2** opera sobre **un único enlace físico**:
  - el RTT es conocido y casi constante;
  - las tramas no se reordenan ni se duplican por la red;
  - el receptor es siempre el mismo;
  - los errores vienen del medio;
  - no hay congestión intermedia.
- **N4** opera **extremo a extremo** sobre una red de conmutación de paquetes:
  - el **RTT es variable y desconocido** (hace falta un timeout adaptativo, [F8](#f8));
  - los paquetes se **pierden por congestión** en los routers, llegan **desordenados** o **duplicados**, o quedan **demorados mucho tiempo** en la red (MSL, [F4](#f4));
  - la conexión hay que **establecerla explícitamente** con cualquier host (handshake, ISN aleatorio);
  - los receptores son heterogéneos (hace falta control de flujo con ventana anunciada);
  - además hay que hacer **control de congestión**.
- ⚠️ El wiki (13/03/2007) sugiere "chequear": el **CRC** de N2 es más *robusto* que el checksum de N4. Lo que es más complejo en N4 es el **protocolo** (todo lo anterior), no el código de detección.

**¿Son redundantes?** No necesariamente. Es el **argumento extremo a extremo** (Saltzer, Reed y Clark):
- La confiabilidad completa **solo** se puede garantizar en los extremos: hay errores que N2 no ve, como corrupción en la memoria de un router, bugs o pérdidas por congestión. Por eso **N4 es necesario**.
- El control en N2 es una **optimización de performance**: recuperar localmente es más rápido en enlaces con muchos errores, como WiFi.
- **CRC vs checksum**: el CRC es más robusto y barato en hardware. El checksum es más débil y barato en software, y **cubre errores introducidos dentro de los routers** (entre enlaces), donde el CRC de N2 ya se verificó y se recalculó. En la práctica resultó suficiente para atrapar lo que N2 no detecta.
- En general, qué controles se hacen y en qué nivel es una **decisión de arquitectura**. Por ejemplo, Internet hace control de flujo en N4 (y en algunos enlaces de N2).
- **Por qué se producen errores en N2 y en N4**: en N2 por el **medio** (ruido). En N4, además, por la **red** (congestión, ruteo, desorden, duplicados).

<a id="d10"></a>
### D10. Stop & Wait vs Sliding Window

- **Stop & Wait**:
  - Se manda 1 trama y se espera su ACK. Si no llega, timeout y retransmisión.
  - Números de secuencia de 1 bit (para distinguir duplicados).
  - Utilización $U = \frac{T_{tx}}{T_{tx}+RTT}$: **muy baja** cuando el producto delay × BW es grande.
- **Sliding Window**:
  - Se pueden tener hasta **SWS** tramas enviadas sin confirmar; el receptor acepta hasta **RWS** fuera de orden.
  - ACKs acumulativos, o NAK/ACK selectivos. Al recibir errores: **go-back-N** (se retransmite todo desde la trama perdida) o **selective repeat** (solo la perdida).
  - $U \approx \min\left(1, \frac{SWS\cdot T_{tx}}{T_{tx}+RTT}\right)$: con $SWS \ge$ producto delay × BW, se llena el enlace.
  - Hace falta $\text{MaxSeqNum} \ge SWS + RWS$ (si RWS = SWS, el espacio de secuencia debe ser $2\times SWS$).
  - Además permite **control de flujo** y **entrega en orden**.

<a id="d11"></a>
### D11. ARP. Dado que brinda un servicio a IP, ¿es un protocolo de nivel 2?

- **ARP** (Address Resolution Protocol) traduce una **dirección IP** (N3) a la **dirección MAC** (N2) dentro de una misma LAN:
  - el que pregunta manda un *request* en **broadcast** ("¿quién tiene la IP X?");
  - el dueño responde con un *reply* unicast que lleva su MAC;
  - el resultado se guarda en una **caché** (tabla ARP) con timeout.
- Se encapsula **directamente en tramas Ethernet** (ethertype 0x0806), no dentro de IP.
- **¿Es de nivel 2?** El que dé un servicio a IP no lo convierte en un protocolo de N2.
  - ARP **conoce y maneja direcciones de nivel 3**: su función es justamente vincular ambos niveles.
  - Por eso se lo considera parte de la **capa de red** (protocolo de soporte de IP, o "capa 2.5").
  - Righetti esperaba: **"no es de nivel 2"**.

---

## E. Nivel de red y ruteo

<a id="e1"></a>
### E1. Conmutación de circuitos vs conmutación de paquetes: beneficios, overhead, tipo de tráfico (telefonía vs HTTP)

- **Conmutación de circuitos** (red telefónica, más de un siglo):
  - Antes de transmitir se **establece un camino dedicado**, con recursos reservados (slots TDM o bandas FDM) en cada enlace.
  - Tiene 3 fases: **establecimiento, transferencia, liberación**.
  - Da capacidad **garantizada** y retardo **constante**.
  - Los recursos quedan reservados **aunque no se usen** (silencios), así que es ineficiente con tráfico en ráfagas.
  - Si se cae un nodo, se corta la comunicación.
- **Conmutación de paquetes** (Baran, Kleinrock, Davies, principios de los 60):
  - Los datos se dividen en **paquetes con header** (dirección) y se hace **store & forward** con multiplexación estadística.
  - No hay reserva.
- **Beneficios de adoptar conmutación de paquetes:**
  - **Uso eficiente** de los enlaces: la capacidad ociosa de uno la usa otro (ganancia estadística), y muchísimas comunicaciones pueden ser simultáneas.
  - **Robustez**: si falla un nodo, los paquetes se re-rutean. Esta era la motivación militar de Baran.
  - Permite interconectar redes heterogéneas y **tasas distintas** (no hace falta que todos vayan a la misma velocidad).
  - **Escalabilidad**, y una buena adaptación al tráfico de datos en ráfagas.
  - Costos: retardo variable (colas), posibles pérdidas, overhead de headers y necesidad de control de congestión.
- **"Packet switching tiene overhead de headers; circuit switching no tiene overhead". ¿Dónde está la falla del razonamiento?**
  - Circuit switching **también** tiene overhead:
    - **señalización** para establecer y liberar el circuito (SS7), con un tiempo de establecimiento;
    - bits de **sincronismo y framing** en el TDM;
    - sobre todo, la **capacidad reservada y desperdiciada** cuando el circuito no transmite.
  - Con tráfico en ráfagas, ese desperdicio supera ampliamente el overhead de los headers.
- **¿El tráfico telefónico se comporta igual que el de HTTP?** **No.**
  - **Telefonía**: llamadas relativamente largas, con llegadas que se modelan como **Poisson** y tasa **constante** (64 kbps). Se dimensiona con el modelo de **Erlang**.
  - **HTTP y datos**:
    - tráfico **en ráfagas**, con alta variabilidad;
    - **autosimilar** o *self-similar* (Leland et al., 1994): las ráfagas aparecen en todas las escalas de tiempo y **no se suavizan al agregar** flujos;
    - tamaños de objetos con distribución de **cola pesada**;
    - muchas conexiones **cortas**: en HTTP/1.0 se abre una conexión TCP por cada objeto (no persistente).
  - Por eso no sirven los mismos modelos ni el mismo dimensionamiento.

<a id="e2"></a>
### E2. Datagramas vs circuitos virtuales: beneficios de cada uno, cuál tiene más penetración, ejemplos de redes con CV, desorden en CV

| | **Datagramas** (IP) | **Circuitos virtuales** (X.25, Frame Relay, ATM, MPLS) |
|---|---|---|
| Establecimiento | No: se manda directamente | Sí: hay **señalización** antes de enviar (cuesta un RTT) |
| Direccionamiento | Cada paquete lleva la **dirección completa** de destino | Cada paquete lleva un **identificador corto** (VCI/etiqueta) |
| Estado en los nodos | **Ninguno** por conexión | **Estado por conexión** en cada switch (tabla VCI de entrada → salida) |
| Ruta | Cada paquete se rutea **independientemente** | Todos los paquetes siguen el **mismo camino** |
| Orden | Pueden llegar desordenados | Llegan **en orden** |
| Fallas | **Robusto**: se re-rutea | Si cae un enlace, el circuito se corta y hay que reestablecerlo |
| QoS | Difícil de garantizar | Se pueden **reservar recursos** en el setup: QoS y control de admisión |

- **Beneficios de cada uno**:
  - Los **datagramas** dieron simplicidad, robustez, ausencia de estado (escala), facilidad para interconectar redes heterogéneas ("IP sobre todo") y para innovar en los extremos.
  - Los **CV** dieron calidad de servicio, reserva de recursos, conmutación rápida por etiqueta, ingeniería de tráfico y orden garantizado.
- **¿Cuál tiene mayor penetración en el mundo?** Los **datagramas**: Internet/IP ganó. Los CV sobreviven **dentro** de los backbones de los operadores (MPLS para ingeniería de tráfico y VPNs).
- **Redes de conmutación de paquetes con servicio orientado a conexión**:
  - **ATM**: celdas de 53 bytes, VPI/VCI, clases de servicio CBR/VBR/ABR/UBR.
  - **Frame Relay**: DLCI, CIR.
  - **X.25**.
  - **MPLS**: LSPs con etiquetas.
- **¿Un servicio de CV puede entregar paquetes desordenados?** En principio **no**: el camino es único y las colas son FIFO. Podría pasar si la implementación reparte la carga por **enlaces paralelos** (multilink), o si después de una falla se reestablece el circuito por otra ruta mientras quedan paquetes viejos en tránsito. Righetti lo consideró una pregunta rebuscada.
- **¿Cómo implementar un nivel 3 con conexión sobre IP?** Agregando **señalización** (setup y teardown) y **estado** en los nodos: túneles, MPLS con LDP o RSVP-TE. Otra opción es encapsular sobre TCP.
- **"Las 2 grandes estrategias de nivel 3"**: **datagramas** y **circuitos virtuales**.

<a id="e3"></a>
### E3. Fragmentación IP, MTU, bit DF, MSS

- **¿Por qué fragmenta IP?** Porque interconecta **redes heterogéneas** con distintas **MTU** (Ethernet: 1500 bytes; 802.11: 2304; otras más chicas). Si un datagrama es más grande que la MTU del enlace de salida, el **router lo divide en fragmentos**, cada uno con un header IP completo.
- **¿Cómo lo hace?** Usa estos campos del header:
  - **Identification**: igual en todos los fragmentos del mismo datagrama.
  - **Flags**: **MF** (*more fragments*) y **DF** (*don't fragment*).
  - **Fragment Offset**: en unidades de 8 bytes. Por eso los datos de cada fragmento son múltiplo de 8, salvo el último.
  - **Total Length**.
- **Reensamblado**: solo en el **destino final**. Los fragmentos pueden tomar caminos distintos e incluso volver a fragmentarse.
  - Si se pierde un fragmento, se **descarta el datagrama entero** al vencer un timer. N3 no retransmite.
  - Es ineficiente, por eso se evita con **Path MTU Discovery**. En IPv6 los routers **no** fragmentan: solo el origen.
- **Ejemplo**: un datagrama de 1500 B (20 de header + 1480 de datos) que sale por una interfaz con MTU 200 y **DF = 0**.
  - Cada fragmento lleva como máximo 180 B de datos, pero debe ser múltiplo de 8: **176 B**.
  - Resultan **9 fragmentos**: 8 × 176 = 1408 y el último de 72 B.
  - Los offsets son 0, 22, 44, … 176 (en unidades de 8 bytes). MF = 1 en todos menos en el último.
- **Mismo caso con DF = 1**: el router **descarta** el paquete y avisa al emisor con **ICMP Destination Unreachable, código 4 "Fragmentation needed and DF set"**, informando la MTU del próximo salto. En esto se basa Path MTU Discovery.
  - ⚠️ El wiki dice "unreachable host": el tipo es "destination unreachable", pero el **código** correcto es el 4.
- **Relación entre el paquete IP y la MTU de 802.3**: el datagrama IP **completo** (header + datos) tiene que ser ≤ MTU, que es el payload de la trama.
  - En Ethernet: **MTU = 1500 bytes**. La trama completa mide hasta 1518 (14 de header + 4 de FCS), o 1522 con tag de VLAN. El payload mínimo es de 46 bytes.
  - IP admite hasta 64 KB, así que si se supera la MTU hay que fragmentar.
- **MSS (Maximum Segment Size)**:
  - Se calcula a partir de la **MTU**: $MSS = MTU - \text{header IP} - \text{header TCP} = 1500-20-20 = 1460$ bytes en Ethernet.
  - Se anuncia como **opción en el SYN** y se usa el menor de los dos.
  - El objetivo es **evitar la fragmentación IP**.

<a id="e4"></a>
### E4. Ruteo: Distance Vector vs Link State (RIP vs OSPF), conteo a infinito, inundación confiable, cálculo distribuido vs centralizado, libre de ciclos, escalabilidad, sistemas autónomos

**Comparación:**

| | **Distance Vector** (RIP) | **Link State** (OSPF, IS-IS) |
|---|---|---|
| Qué conoce cada nodo | Los costos a sus **vecinos** y un **vector de distancias** a todos los destinos | El **mapa completo** de la red (LSDB) |
| Qué envía y a quién | Su **vector completo**, **solo a los vecinos** (RIP: cada 30 s y ante cambios) | Su **LSP** (el estado de **sus** enlaces), **a todos** por inundación confiable |
| Algoritmo | **Bellman-Ford distribuido**: $D_x(y)=\min_v\{c(x,v)+D_v(y)\}$ | **Dijkstra** local en cada nodo |
| Visión | **Local** ("ruteo por rumores") | **Global** |
| Convergencia | Lenta; tiene **conteo a infinito** | Rápida; sin conteo a infinito |
| Recursos | Poca CPU y memoria | Más CPU (Dijkstra) y memoria (LSDB) |
| Ejemplo | RIP: métrica en saltos, máximo 15 (16 = ∞), sobre UDP 520. Para redes chicas | OSPF: costo configurable (según el BW), áreas, autenticación, balanceo de carga (ECMP), directamente sobre IP (protocolo 89) |

- **¿En qué categoría entran RIP y OSPF?** Ambos son **IGP** (*Interior Gateway Protocols*): ruteo **intradominio**, dentro de un sistema autónomo. RIP es **distance-vector** y OSPF es **link-state**.
- **¿Se pueden usar como protocolos de ruteo externo?** **No.**
  - Entre ASes lo que importa son las **políticas** (por quién se deja transitar, acuerdos comerciales), no el camino más corto. Además las métricas de distintos AS no son comparables.
  - Link-state expondría la topología interna de cada AS y no escala a toda Internet.
  - Distance-vector tiene conteo a infinito y no permite expresar políticas.
  - Entre AS se usa **BGP**, que es **path-vector**: anuncia el camino completo de ASes (lo que permite detectar loops) y aplica políticas de import y export.
- **Convergencia en distance-vector**:
  1. Cada nodo inicializa su vector con el costo a sus vecinos directos y ∞ para el resto.
  2. Lo envía a sus vecinos.
  3. Cada nodo recalcula con Bellman-Ford usando los vectores que recibió y, si su vector cambia (o se vence el período), lo reenvía.
  4. Si la topología no cambia, después de un tiempo todos llegan a los caminos mínimos.
  5. Pero puede **no converger rápido** por el conteo a infinito.
- **"Cálculo distribuido" (RIP)**: ningún nodo tiene la imagen completa. Cada uno calcula su parte **usando los resultados de sus vecinos**, y la solución global surge de la iteración: es Bellman-Ford distribuido y asincrónico.
- **"Cálculo centralizado" (OSPF)**: cada router tiene **toda la topología** y corre Dijkstra **solo**, como si fuera un algoritmo centralizado (cada uno lo hace en paralelo). Como todos tienen la misma LSDB, los resultados son consistentes.
- **Conteo a infinito**:
  - Ejemplo en una topología A — B — C: se cae el enlace B–C. B pierde la ruta a C, pero A le anuncia "C a distancia 2" (ruta que en realidad pasaba por B).
  - B cree que llega a C por A con costo 3; A actualiza a 4; y así sucesivamente: los costos suben sin límite y mientras tanto hay **loops**.
- **Mecanismos propuestos para evitarlo** (en **distance-vector**):
  1. Un **"infinito" chico** (RIP: 16), que lo acota.
  2. **Split horizon**: no anunciar una ruta al vecino de quien se aprendió.
  3. **Split horizon con poison reverse**: anunciarla a ese vecino con distancia ∞.
  4. **Triggered updates**: enviar las actualizaciones apenas hay un cambio.
  5. **Hold-down timers**.

  Ninguno lo resuelve del todo: split horizon falla en ciclos de 3 o más nodos.
  - ⚠️ El final del 20/12/2007 pregunta por los mecanismos "en protocolos basados en **link-state**": es una trampa. El conteo a infinito es un problema de **distance-vector**; link-state no lo tiene.
- **Inundación confiable** (*reliable flooding*), en OSPF:
  - Cada **LSP** contiene: el ID del nodo que lo creó, la lista de vecinos con sus costos, un **número de secuencia** y un **TTL/edad**.
  - Al recibir un LSP: si es **más nuevo** (número de secuencia mayor) que el que el nodo tenía guardado, lo guarda y lo **reenvía por todas las interfaces menos por la que llegó**. Si no es más nuevo, lo descarta.
  - Es **confiable** porque cada LSP se **confirma con ACK** al vecino que lo mandó y **se retransmite** si el ACK no llega (confiabilidad salto a salto). Así se garantiza que **todos** los nodos terminen con la copia **más reciente** de cada LSP. (El final de 2021 aclara: "porque manda un ACK, no por el TTL".)
  - El número de secuencia distingue la información nueva de la vieja; el TTL o edad elimina los LSPs viejos.
  - Los LSPs se generan periódicamente y ante cambios.
  - **Por qué importa**: garantiza que todas las LSDB sean **consistentes**, así todos calculan los mismos caminos y no hay loops.
- **¿Por qué link-state es "libre de ciclos"?**
  - Todos los nodos tienen la **misma base topológica** (gracias a la inundación confiable) y aplican el mismo algoritmo **determinístico** (Dijkstra).
  - Como todo subcamino de un camino mínimo es mínimo, los próximos saltos que elige cada router son consistentes entre sí: forman un **árbol** hacia cada destino, sin ciclos.
  - Solo puede haber ciclos **transitorios** mientras las LSDB no estén sincronizadas, justo después de un cambio.
- **Tres ventajas de link-state frente a distance-vector**:
  1. Converge más rápido.
  2. No tiene conteo a infinito y está libre de ciclos persistentes.
  3. Escala con **áreas** jerárquicas.

  Otras: métricas más ricas (por ejemplo según el ancho de banda: menos saltos no siempre es mejor), autenticación de mensajes, balanceo de carga por varios caminos de igual costo, y cada nodo calcula de forma independiente. Una vez estabilizada la red, solo circulan LSPs periódicos.
- **¿Cómo escala OSPF dentro de un AS?** Con **áreas**:
  - Hay un **área 0** (backbone) y otras áreas conectadas a ella por **routers de borde de área** (ABR), que **resumen** la información de su área hacia el backbone.
  - La inundación queda dentro de cada área: la LSDB, el Dijkstra y el tráfico de LSPs son más chicos.
  - Es ruteo **jerárquico**, a costa de que las rutas entre áreas puedan no ser óptimas.
- **¿Por qué OSPF requiere más cómputo que RIP?**
  - Cada router de OSPF **guarda toda la topología** (memoria proporcional a la cantidad de enlaces), corre **Dijkstra** ($O(E\log N)$) ante cada cambio, y procesa e inunda los LSPs de todos.
  - En RIP cada router solo guarda un vector y hace un mínimo sobre sus vecinos para cada destino. El cálculo está **distribuido**.
- **¿Por qué se dice que Internet está organizada en sistemas autónomos?**
  - Internet es una red de redes bajo **administraciones distintas**. Un **AS** es un conjunto de routers y redes bajo una administración técnica única, con una política de ruteo común, identificado por un **ASN**.
  - El ruteo es **jerárquico**: dentro de cada AS cada uno elige su IGP (RIP, OSPF, IS-IS) y sus métricas; entre ASes se usa **BGP**.
  - **Beneficios**: escalabilidad (las tablas no contienen todos los routers del mundo; se agregan prefijos), **autonomía** administrativa, **políticas** de tránsito y privacidad de la topología interna.
  - (Hay respuestas del wiki que dicen que link-state "garantiza escalabilidad con sistemas autónomos". Lo correcto para OSPF son las **áreas**; los AS son la jerarquía de toda Internet.)

<a id="e5"></a>
### E5. Mecanismos de control/prevención de congestión en nivel 3. Leaky bucket y token bucket

- **Disciplinas de cola en los routers**:
  - **FIFO con tail drop** (lo que más se usa).
  - **Fair Queueing / WFQ**: una cola por flujo con round robin ponderado, que **aísla** los flujos entre sí.
  - Colas de prioridad.
- **Gestión activa de colas (AQM)**:
  - **RED**: descarte temprano probabilístico ([E6](#e6)).
  - **ECN**: el router **marca** los paquetes en lugar de descartarlos y el receptor avisa al emisor.
  - **DECbit**: el router pone un bit de congestión cuando la cola promedio es ≥ 1; el receptor lo copia en el ACK y el emisor ajusta su ventana.
- **Notificación explícita**: ICMP **Source Quench** (obsoleto), choke packets.
- **Control de admisión y reserva de recursos** (lazo abierto): circuitos virtuales, ATM, RSVP/IntServ. No se acepta un flujo nuevo si no hay capacidad.
- **Traffic shaping / policing** en el borde:
  - **Leaky bucket** ("balde pinchado"):
    - Es una cola FIFO de capacidad finita que se **vacía a tasa constante** $r$.
    - El tráfico entra en ráfagas y a tasa indeterminada, pero **sale a tasa fija**: suaviza las ráfagas, hace el tráfico predecible y reduce el jitter.
    - Si el balde se llena, descarta (o marca).
    - Es de **lazo abierto**: no usa realimentación de la red.
  - **Token bucket**:
    - Se generan tokens a tasa $r$ y se acumulan hasta un máximo $b$. Un paquete sale solo si hay tokens.
    - Permite **ráfagas de hasta $b$** con una tasa media $r$.
    - Si no hay tokens, el paquete espera, o se lo marca o descarta (policing).
- **En circuitos virtuales**: control de admisión (no aceptar circuitos nuevos hasta que se descongestione la red), reservas, descarte de celdas con **CLP = 1** (ATM) o marcadas como **DE** (Frame Relay), y notificaciones **FECN/BECN** ([E7](#e7)).

<a id="e6"></a>
### E6. RED (Random Early Detection): funcionamiento, qué parte es un lazo cerrado, dónde se ejecuta, por qué mejora la utilización, cómo reconocerlo en MRTG

**Funcionamiento** (Floyd y Jacobson, 1993). Es un mecanismo de AQM que corre en los **routers**:
- Calcula la **longitud promedio de la cola** con un promedio móvil exponencial:
  $$AvgLen = (1-w)\cdot AvgLen + w\cdot SampleLen \quad (w\approx 0{,}002)$$
  Funciona como un **filtro pasabajos**: tolera ráfagas cortas y reacciona a la congestión **persistente**.
- Usa dos umbrales:
  - $AvgLen < MinThreshold$: siempre encola.
  - $Min \le AvgLen < Max$: descarta (o marca con ECN) con probabilidad $P = MaxP\cdot\frac{AvgLen-Min}{Max-Min}$. Esa probabilidad se ajusta según `count` (los paquetes que pasaron desde el último descarte), $P_{final} = P/(1-count\cdot P)$, para **espaciar** los descartes.
  - $AvgLen \ge Max$: siempre descarta.

**Objetivos:**
- **Avisar temprano** a las fuentes TCP de que la congestión es inminente: el descarte es una señal implícita y TCP reduce su cwnd **antes** de que la cola se llene.
- Mantener **colas cortas**, con menor delay.
- **Evitar la sincronización global**:
  - Con tail drop, cuando la cola se llena se descartan paquetes de **muchos flujos a la vez**.
  - Todos los TCP reducen su ventana al mismo tiempo, el enlace queda **subutilizado**, y después todos vuelven a crecer juntos. El resultado es una oscilación.
  - RED descarta **al azar y de a pocos flujos**, así la carga total es más estable y la **utilización del enlace mejora**.
- Los flujos que envían más reciben más descartes (proporcionalmente), lo que da algo de equidad, y no penaliza el tráfico en ráfagas.

**Modelo como sistema de control de lazo cerrado:**

| Elemento | En RED + TCP |
|---|---|
| Planta | La cola del router (o el enlace) |
| Variable controlada / salida | Longitud **promedio** de la cola |
| Sensor | Medición de la cola + filtro EWMA |
| Referencia | Rango [MinThreshold, MaxThreshold] |
| Controlador | La función de probabilidad de descarte de RED |
| Actuador | El **descarte o marcado** de paquetes |
| Realimentación | La pérdida le llega al emisor TCP (ACKs duplicados o timeout) y este **reduce su cwnd** (AIMD), lo que cambia la **tasa de entrada** a la cola y **cierra el lazo** |

- El lazo tiene un retardo de ~1 RTT.
- La parte que se modela como lazo cerrado es justamente esta **realimentación**: medir la cola promedio → descartar con probabilidad creciente → los emisores TCP reducen la tasa → la cola baja.
- **Solo funciona con fuentes que reaccionan** (TCP). Con UDP no hay lazo.

**Dónde se ejecuta (diagrama):**
```
 [Host A: TCP]──▶[R1: FIFO]──▶[R2: RED (cuello de botella)]──▶[Host B: TCP receptor]
      ▲                                │ descarte/marca                  │
      └────────── dup ACKs / timeout ◀─┴──────────── ACKs ◀──────────────┘
```
- **RED** corre en los **routers**, sobre todo en el del cuello de botella o en el borde.
- En los **hosts** corre **TCP**: el emisor hace control de congestión (slow start, AIMD, FR/FR) y el receptor genera los ACKs (y los duplicados).
- Los demás routers pueden usar FIFO con tail drop.

**Gráfico de MRTG de un enlace de 2 Mbps: ¿desde cuándo se habilitó RED?**
- **Sin RED** (tail drop): el tráfico **oscila** en forma de serrucho (subidas y caídas sincronizadas) o queda pegado al máximo con muchas pérdidas.
- **Con RED**: la curva se vuelve **más estable y plana**, cerca del máximo, sin grandes oscilaciones.
- Hay que señalar el momento en que cambia el patrón. En el gráfico de ese final era alrededor de las 22 h. El wiki menciona además que desde ahí se ven niveles más o menos estables que asocia a los 3 regímenes de RED (siempre encolar, descartar con probabilidad p, siempre descartar).

<a id="e7"></a>
### E7. Calidad de servicio (QoS): en IP y en ATM; control de congestión en circuitos virtuales

**En IP** ("best effort", pero con herramientas para diferenciar):
- El campo **ToS** del header IPv4 (8 bits) hoy se usa como **DSCP** (6 bits) + **ECN** (2 bits).
- **IntServ** (Servicios Integrados):
  - Reserva de recursos **por flujo** con **RSVP**: el flujo describe su tráfico (TSpec) y lo que pide (RSpec).
  - Control de admisión. Clases *guaranteed* y *controlled load*.
  - **No escala**: exige estado por flujo en cada router. Se usa poco.
- **DiffServ** (Servicios Diferenciados):
  - En el **borde** se clasifica y **marca** el DSCP con pocas clases.
  - En el núcleo, cada router aplica un **PHB** (*per-hop behavior*) según la clase:
    - **EF** (*Expedited Forwarding*): baja latencia, para voz.
    - **AF** (*Assured Forwarding*): 4 clases × 3 niveles de descarte.
    - **BE**: best effort.
  - Escala, pero no da garantías estrictas por flujo.
- **Mecanismos en los routers**:
  - **Entrada**: clasificación (por ToS/DSCP, CoS 802.1p, IP, puertos, tamaño), marcado y policing.
  - **Salida**: shaping (leaky/token bucket), policing, descarte selectivo (WRED) y planificación de colas:
    - FIFO;
    - **PQ** (colas de prioridad estricta);
    - **CQ** (round robin entre colas configurables);
    - **FQ/WFQ** (equidad por flujo, ponderada por prioridad);
    - **CBWFQ**;
    - **LLQ** (WFQ + una cola de prioridad estricta para la voz).
- En LAN: **802.1p** (los 3 bits de prioridad del tag VLAN). En backbones: **MPLS-TE**.

**En ATM** (orientado a conexión, con QoS nativa):
- Al establecer el VC se negocia un **contrato de tráfico** (PCR, SCR, MBS, CDVT) y una **clase de servicio** (CBR, rt-VBR, nrt-VBR, ABR, UBR).
- **Control de admisión (CAC)**: el VC se acepta o se rechaza según los recursos disponibles.
- **Policing en el borde** (UPC/GCRA, que es un leaky bucket): las celdas que no cumplen el contrato se descartan o se **marcan con CLP = 1** (*Cell Loss Priority*).
- Ante congestión se descartan **primero las celdas con CLP = 1**. Esto permite aceptar tráfico extra sin reservar de más.
- **ABR** usa realimentación explícita de tasa con celdas RM (y el bit EFCI).

**Control de congestión en circuitos virtuales en general**:
- control de admisión (no aceptar circuitos nuevos);
- reserva de recursos (todo el tiempo, lo que subutiliza la red, o solo ante congestión);
- descarte selectivo por **CLP** (ATM) o **DE** (Frame Relay);
- notificación explícita **FECN/BECN** en Frame Relay;
- traffic shaping con **leaky bucket**.

<a id="e8"></a>
### E8. MPLS

- **Multiprotocol Label Switching**: combina el **ruteo IP** con la **conmutación por etiquetas**, al estilo de los circuitos virtuales. Se lo llama "capa 2.5".
- **Funcionamiento**:
  - En el borde de entrada, el **LER de ingreso** clasifica cada paquete en una **FEC** (*Forwarding Equivalence Class*: por ejemplo un prefijo de destino o una clase de QoS) y le agrega una **etiqueta**.
  - La etiqueta va en un *shim header* de 32 bits entre el header de nivel 2 y el de nivel 3: label (20 bits), TC (3), S/bottom-of-stack (1) y TTL (8).
  - Los **LSR** del núcleo reenvían por **coincidencia exacta de etiqueta** (*label swap*: etiqueta de entrada → etiqueta de salida) sin mirar el header IP, siguiendo un **LSP** (*Label Switched Path*).
  - El LER de salida quita la etiqueta (o lo hace el penúltimo salto: *penultimate hop popping*).
  - Las etiquetas se distribuyen con **LDP** (siguiendo el IGP) o con **RSVP-TE** (rutas explícitas).
  - Se pueden **apilar etiquetas** (*label stack*), lo que permite jerarquía y túneles.
- **Usos**:
  1. Forwarding rápido (era la motivación histórica).
  2. **Ingeniería de tráfico**: rutas explícitas que no son necesariamente las más cortas, reserva de ancho de banda y *fast reroute* (protección en menos de 50 ms).
  3. **VPNs**: L3VPN BGP/MPLS y L2VPN/VPLS, que aíslan el tráfico de cada cliente aunque los espacios de direcciones se superpongan.
  4. Transportar varios protocolos (Ethernet, ATM, Frame Relay sobre MPLS).
  5. QoS (con el campo TC).

<a id="e9"></a>
### E9. Varios de nivel 3: ¿tiene sentido nivel 3 en una LAN?, máscaras y subnetting, TTL, multicast, ¿qué pasa con los paquetes que no llegan?

- **¿Tiene sentido el nivel 3 a nivel local (Ethernet, Token Ring)?**
  - Para comunicarse dentro de una LAN alcanza con el nivel 2: la entrega se hace por **MAC**. Existieron protocolos solo de N2, como NetBEUI.
  - En la práctica igual se usa IP, porque las aplicaciones hablan IP y ARP resuelve IP → MAC.
  - Y es **indispensable** para salir de la LAN e interconectar redes distintas.
- **Máscaras y subnetting**:
  - La **máscara** (o prefijo /n) indica qué bits de la IP son de **red/subred** y cuáles de **host**.
  - El **subnetting** divide una red en subredes más chicas tomando bits de la parte de host. Por ejemplo, 192.168.1.0/24 se puede dividir en 4 subredes /26 de 62 hosts útiles cada una.
  - **CIDR** generaliza esto (sin clases, con agregación de prefijos). Los routers usan *longest prefix match*.
- **¿Qué pasa con los paquetes que tardan mucho o no llegan? ¿Cómo "mueren"?**
  - Por el **TTL** (8 bits). Cada router lo **decrementa**: originalmente representaba segundos, en la práctica son saltos.
  - Cuando llega a **0**, el paquete se **descarta** y se envía un **ICMP Time Exceeded** (tipo 11) al origen.
  - Así se evita que circulen para siempre en loops. *traceroute* se basa en esto.
- **Protocolos de multicasting**:
  - **IGMP**: entre el host y el router, para la membresía a grupos (direcciones clase D 224.0.0.0/4).
  - Ruteo multicast entre routers: **PIM-SM/DM**, DVMRP, MOSPF.
  - En transporte, **UDP** (TCP no soporta multicast); para multimedia, **RTP** sobre UDP.
  - **RSVP** para reservar ancho de banda.

---

## F. Transporte y TCP

<a id="f1"></a>
### F1. Capas del modelo TCP/IP (con protocolos) y comparación con OSI

**Modelo TCP/IP** (4 capas, o 5 si se separa la física):

| Capa TCP/IP | Función | Protocolos / tecnologías |
|---|---|---|
| **Aplicación** | Servicios para el usuario. Incluye lo que en OSI es sesión y presentación | HTTP, DNS, SMTP, FTP, SSH, DHCP, (TLS) |
| **Transporte** | Comunicación **proceso a proceso**, extremo a extremo: multiplexación por puertos, confiabilidad, control de flujo y de congestión | **TCP**, **UDP**, SCTP, QUIC |
| **Internet (red)** | Datagramas, direccionamiento global, **ruteo** y forwarding entre redes, fragmentación | **IP** (v4/v6), ICMP, IGMP, OSPF, RIP, BGP |
| **Acceso a red (enlace + física)** | Transmitir tramas por un enlace o LAN: acceso al medio, direccionamiento físico, detección de errores. La física se ocupa de bits y señales en el medio | **Ethernet 802.3**, **WiFi 802.11**, PPP, ARP; UTP, fibra, DSL |

**Modelo OSI** (ISO, 7 capas): física, enlace, red, transporte, **sesión**, **presentación**, aplicación.

**Comparación conceptual:**
- **Origen**:
  - OSI es un **modelo de referencia** formal diseñado **antes** que los protocolos, por comité (*de jure*).
  - TCP/IP es una **descripción de protocolos que ya existían y funcionaban** (ARPANET, IETF: *"rough consensus and running code"*; *de facto*).
- **Cantidad de capas**: TCP/IP junta sesión, presentación y aplicación en "aplicación", y física y enlace en "acceso a red" (y casi no especifica estas últimas).
- **Conceptos**: OSI distingue con claridad **servicio, interfaz y protocolo**. TCP/IP no tanto, y no es estrictamente estratificado: una aplicación puede usar IP directamente.
- **Con conexión o sin conexión**:
  - OSI ofrece ambos en la capa de red, pero en transporte **solo con conexión**.
  - TCP/IP es **solo sin conexión en red** (IP) y **ambos en transporte** (TCP/UDP).
- **Forma de "reloj de arena"** en TCP/IP: **IP es la cintura** ("todo sobre IP, IP sobre todo"). Esto permite que debajo y arriba haya diversidad de tecnologías.
- **Resultado**: OSI fracasó como pila de protocolos (por complejidad, por el momento en que llegó y por implementaciones malas), pero quedó su **terminología** (capa 2, capa 3, capa 7). TCP/IP ganó en la práctica.

<a id="f2"></a>
### F2. UDP: qué es, para qué se usa, por qué no usar IP directamente. ¿Por qué DNS usa UDP?

- **UDP** (RFC 768) es un protocolo de transporte:
  - **sin conexión** y **no confiable**: sin ACKs, sin retransmisión, sin orden;
  - sin control de flujo ni de congestión;
  - **orientado a mensajes**: preserva los límites de cada mensaje.
- **Header de 8 bytes**: puerto de origen, puerto de destino, longitud y checksum (que cubre también un pseudo-header IP).
- **Usos**:
  - **Consultas cortas** de tipo pedido/respuesta: DNS, DHCP/BOOTP, SNMP, NTP.
  - **Tiempo real**, donde una retransmisión tardía no sirve ("prefiero que no llegue a que llegue tarde"): VoIP, videoconferencia, juegos, RTP.
  - **Multicast/broadcast**: TCP no los soporta.
  - Aplicaciones que implementan **su propia confiabilidad** o control: QUIC/HTTP3, TFTP, RPC.
- **¿Por qué no usar IP directamente?**
  - IP entrega a un **host**. UDP agrega la **demultiplexación a procesos** mediante **puertos**: muchas aplicaciones o servicios en el mismo host, varios canales entre dos máquinas.
  - Agrega un **checksum de los datos**.
  - Las aplicaciones de usuario normalmente no tienen acceso a IP crudo (los *raw sockets* requieren privilegios).
  - Todo esto con overhead mínimo.
- **¿Por qué DNS usa UDP y no TCP?**
  - Las consultas y respuestas son **chicas** y entran en un solo paquete.
  - Con TCP habría que agregar el **handshake** (3 mensajes), el cierre (4 mensajes) y **estado** por conexión en servidores que atienden millones de consultas. Ese overhead no se justifica frente a la información que se transmite.
  - La confiabilidad la maneja el cliente, con **timeout y reintento**.
  - DNS usa TCP (puerto 53) para las **transferencias de zona** y para respuestas grandes (truncadas en UDP).

<a id="f3"></a>
### F3. TCP: multiplexación, puertos, número de secuencia, puntero urgente, opciones

- **Multiplexación**:
  - Una conexión TCP se identifica por la **4-tupla** (IP origen, puerto origen, IP destino, puerto destino).
  - Así dos hosts pueden tener muchas conexiones simultáneas entre procesos distintos, y un servidor puede atender muchas conexiones en el **mismo puerto** (por ejemplo el 80), distinguidas por la IP y el puerto del cliente.
- **Puerto**:
  - Es un número de 16 bits (65.536 por host) que funciona como **localizador abstracto** (*mailbox*) del proceso o servicio dentro del host.
  - Hay *well-known ports* (0–1023: 25 SMTP, 53 DNS, 80 HTTP, 22 SSH), registrados y **efímeros** (del lado del cliente).
  - También existe el **port mapper**: un servicio que informa en qué puerto atiende un servicio dado (RPC).
- **Número de secuencia**:
  - TCP es **orientado a byte-stream**: cada byte tiene un número.
  - El campo *SequenceNum* de un segmento es el número del **primer byte de datos** del segmento.
  - El valor **inicial (ISN)** se elige **al azar** (o a partir de un reloj) en el SYN. Así se evita confundir segmentos de conexiones anteriores con la misma 4-tupla y se dificulta el *spoofing*.
  - SYN y FIN consumen un número cada uno. El campo es de 32 bits y da la vuelta (*wrap-around*); la opción Timestamps (PAWS) protege contra eso.
  - El **ACK** indica el **próximo byte esperado** (es acumulativo).
- **Puntero urgente**:
  - Si el flag **URG** está en 1, el campo *UrgPtr* indica dónde **terminan los datos urgentes**, como offset desde *SequenceNum*.
  - Sirve para mandar datos "fuera de banda" que el receptor tiene que procesar con prioridad, saltando el orden normal: por ejemplo **Ctrl+C**/interrupción en Telnet o rlogin, o abortar una transferencia FTP.
  - Hoy se usa poco. No confundir con **PSH**, que pide entregar los datos a la aplicación inmediatamente.
- **Campo de opciones** (hasta 40 bytes; el header mide entre 20 y 60 bytes):
  - Sirve para **extender el protocolo sin cambiar el header fijo**, de forma compatible: las opciones se negocian, mayormente en el SYN.
  - Opciones principales:
    - **MSS** (en el SYN);
    - **Window Scale**, para ventanas de más de 64 KB ([C5](#c5));
    - **SACK permitted / SACK**, para ACKs selectivos;
    - **Timestamps**, para medir el RTT de cada segmento y para PAWS;
    - NOP/EOL (relleno).
  - También las usan TCP Fast Open y MPTCP.

<a id="f4"></a>
### F4. Establecimiento y cierre de una conexión TCP (diagrama de secuencia y máquina de estados), TIME_WAIT y MSL, problema de los dos ejércitos

**Establecimiento: three-way handshake**
```
 Cliente                                            Servidor
 CLOSED                                             LISTEN   (passive open)
   │ active open ── SYN, seq=x ──────────────────────▶ │
 SYN_SENT                                           SYN_RCVD
   │ ◀────────────── SYN+ACK, seq=y, ack=x+1 ──────── │
 ESTABLISHED ─────── ACK, seq=x+1, ack=y+1 ─────────▶ │
   │                                                ESTABLISHED
```
- **¿Por qué 3 mensajes?**
  - Cada lado elige su **ISN** y necesita saber que el otro lo **recibió**.
  - Además impide que un **SYN viejo duplicado** abra una conexión "fantasma": el cliente respondería con RST.
- En el handshake se negocian el MSS, el window scale y SACK.

**Cierre: 4 segmentos, porque cada sentido se cierra por separado (half-close)**
```
 Cliente                                            Servidor
 ESTABLISHED                                        ESTABLISHED
   │ close ── FIN, seq=u ────────────────────────────▶ │
 FIN_WAIT_1                                         CLOSE_WAIT  (puede seguir enviando datos)
   │ ◀──────────────────────────── ACK, ack=u+1 ───── │
 FIN_WAIT_2                                            │ close
   │ ◀──────────────────────────── FIN, seq=v ─────── LAST_ACK
 TIME_WAIT ── ACK, ack=v+1 ──────────────────────────▶ │
   │ (espera 2·MSL)                                 CLOSED
 CLOSED
```
- **Variantes**:
  - El FIN y el ACK pueden ir juntos: cierre en 3 segmentos.
  - **Cierre simultáneo**: los dos mandan FIN; ambos pasan por FIN_WAIT_1 → **CLOSING** → TIME_WAIT.
  - **Cierre abortivo**: con **RST**.
- **Sobre la máquina de estados**:
  - Apertura: CLOSED → (*active open*/SYN) → SYN_SENT → (SYN+ACK/ACK) → ESTABLISHED. Del otro lado: LISTEN → (SYN/SYN+ACK) → SYN_RCVD → (ACK) → ESTABLISHED.
  - Cierre activo: ESTABLISHED → (close/FIN) → FIN_WAIT_1 → (ACK) → FIN_WAIT_2 → (FIN/ACK) → TIME_WAIT → (timeout de 2 MSL) → CLOSED.
  - Cierre pasivo: ESTABLISHED → (FIN/ACK) → CLOSE_WAIT → (close/FIN) → LAST_ACK → (ACK) → CLOSED.
- **TIME_WAIT de 2·MSL**:
  1. Si se **pierde el último ACK**, el otro lado retransmite su FIN y hace falta poder responderle.
  2. Los segmentos viejos de esta conexión que todavía andan por la red tienen que **morir** antes de que se pueda abrir una conexión nueva con la misma 4-tupla (una nueva "encarnación").
- **MSL** (*Maximum Segment Lifetime*): el tiempo máximo que puede existir un segmento en la red (está ligado al TTL de IP). El RFC 793 sugiere **2 minutos** (las implementaciones usan entre 30 s y 2 min), así que TIME_WAIT dura entre 1 y 4 min.

**Problema de los dos ejércitos (dos generales):**
- Dos ejércitos tienen que ponerse de acuerdo para atacar al mismo tiempo, pero solo se comunican por mensajeros que pueden ser capturados (un canal no confiable).
- **No existe un protocolo finito** que garantice que ambos estén seguros de que el otro está de acuerdo. El **último mensaje** siempre se puede perder; si el protocolo funcionara igual sin ese mensaje, sería innecesario. Por inducción se llega al absurdo.
- Aplicado al cierre de TCP: es **imposible** que ambos extremos sepan con certeza que el otro sabe que la conexión terminó.
- **¿Cómo lo "resuelve" TCP?** No lo resuelve (no se puede): lo **evita en la práctica**.
  - Cada lado cierra **su sentido independientemente**, así que no hace falta un acuerdo simultáneo.
  - Se usan **timers**: un FIN se retransmite una cantidad limitada de veces y después se cierra igual. TIME_WAIT de 2·MSL sirve para contestar los FIN retransmitidos.
  - Si el último ACK se pierde y se agotan los reintentos, el otro lado cierra por timeout.
- **"¿Puedo estar seguro de que un paquete llega al otro lado?"**: con un ACK, el emisor puede saber que llegó. Lo que **no** se puede lograr es *conocimiento común*: que el receptor sepa que el emisor sabe, y así sucesivamente.

<a id="f5"></a>
### F5. La vulnerabilidad del establecimiento de conexión TCP (SYN flood) y cómo defenderse

- **SYN flooding** es un ataque de **denegación de servicio** (DoS) conocido desde hace décadas (masificado en 1996):
  - El atacante envía muchos **SYN**, en general con la **IP de origen falsificada**.
  - El servidor responde con SYN+ACK, **reserva estado** (un TCB) para cada conexión **semiabierta** en SYN_RCVD y espera un ACK que **nunca llega** (con reintentos, hasta ~75 s).
  - La cola de conexiones pendientes (*backlog*) se llena y el servidor **deja de aceptar conexiones legítimas**.
- **Defensa en el propio host, sin otros dispositivos: SYN cookies** (D. Bernstein):
  - Al recibir el SYN, **no** se guarda estado.
  - El servidor **codifica** en su número de secuencia inicial (el ISN del SYN+ACK) un **hash criptográfico** de las IPs, los puertos, un contador de tiempo y un **secreto**, más el MSS codificado.
  - Recién cuando llega el **ACK final**, verifica que `ack − 1` sea una cookie válida y **ahí** crea la conexión.
  - Un atacante con la IP falsificada nunca ve el SYN+ACK, así que no puede completar el handshake. Para atacar tendría que usar su IP real y responder, lo que deja de ser un ataque "ciego" y le cuesta recursos.
- **Otras defensas**: agrandar el backlog, reducir el timeout de SYN_RCVD, descartar al azar conexiones semiabiertas cuando la cola se llena. En la red: firewalls o proxies de SYN y filtrado anti-spoofing (BCP 38).
- **Otra vulnerabilidad histórica**: la **predicción del ISN** (ataque de Mitnick, 1994) permitía secuestrar o falsificar conexiones. Por eso hoy los ISN son aleatorios.

<a id="f6"></a>
### F6. Control de flujo en TCP (≠ control de congestión)

- **Objetivo**: que el emisor no **desborde el buffer del receptor**. El control de **congestión**, en cambio, se ocupa de no saturar **la red**.
- El receptor anuncia en cada segmento su **AdvertisedWindow**, el espacio libre en su buffer:
  $$AdvertisedWindow = MaxRcvBuffer - ((NextByteExpected-1) - LastByteRead)$$
- El emisor garantiza que $LastByteSent - LastByteAcked \le AdvertisedWindow$, así que su ventana efectiva es $EffectiveWindow = AdvertisedWindow - (LastByteSent - LastByteAcked)$.
- La ventana real de envío es $\min(cwnd, rwnd)$.
- **Ventana 0**: el emisor manda periódicamente **sondas** de 1 byte (*persist timer*) para enterarse de cuándo se vuelve a abrir.
- **Silly window syndrome**: se mitiga con el algoritmo de **Nagle** en el emisor y el de **Clark** en el receptor.
- Para ventanas mayores a 64 KB se usa **window scaling**.
- ⚠️ La primera respuesta del wiki (Final 7) mezcla flujo con congestión: el descarte en los routers es **congestión**, no flujo.

<a id="f7"></a>
### F7. Control de congestión de TCP: Slow Start, Congestion Avoidance (AIMD), Fast Retransmit / Fast Recovery, cuándo vuelve cwnd a la ventana inicial

**Idea general** (Jacobson, 1988, después del colapso por congestión de 1986):
- Cada emisor **estima** cuánta capacidad hay disponible en la red **sin ayuda de los routers**.
- Es un lazo cerrado con **realimentación implícita**: una **pérdida** significa **congestión** (TCP asume que las pérdidas son por congestión), y los ACKs funcionan como **reloj** (*self-clocking*).
- El emisor mantiene una variable **cwnd**, y la ventana de envío es $\min(cwnd, rwnd)$.

**Mecanismos** (RFC 5681):
1. **Slow Start**
   - Se usa al inicio de la conexión y después de un timeout.
   - Arranca con $cwnd = IW$: históricamente 1–2 MSS, hoy hasta 10.
   - Por **cada ACK**: $cwnd \mathrel{+}= 1\,MSS$, así que la ventana **se duplica cada RTT** (crecimiento **exponencial**).
   - Sigue así hasta llegar a **ssthresh**.
   - Se llama "slow" en comparación con mandar de entrada toda la ventana del receptor.
2. **Congestion Avoidance (AIMD)**
   - Cuando $cwnd \ge ssthresh$.
   - **Aumento aditivo**: $cwnd \mathrel{+}= MSS\cdot\frac{MSS}{cwnd}$ por ACK, es decir ≈ **+1 MSS por RTT** (lineal).
   - **Decremento multiplicativo** ante una pérdida: $ssthresh = \max(FlightSize/2,\ 2\,MSS)$.
3. **Timeout** (una señal fuerte de congestión)
   - $ssthresh = FlightSize/2$ y $cwnd = 1\,MSS$.
   - Vuelve a slow start.
4. **Fast Retransmit** (TCP Tahoe)
   - El receptor manda un **ACK duplicado** por cada segmento que llega fuera de orden.
   - Con **3 ACKs duplicados**, el emisor retransmite el segmento faltante **sin esperar el timeout**.
   - En Tahoe, después de eso $cwnd = 1$ y vuelve a slow start.
5. **Fast Recovery** (TCP Reno)
   - Después del fast retransmit: $ssthresh = FlightSize/2$ y $cwnd = ssthresh + 3\,MSS$ (los 3 segmentos que ya salieron de la red).
   - Por cada ACK duplicado adicional, $cwnd \mathrel{+}= 1\,MSS$: la ventana se **infla** y permite mandar segmentos nuevos.
   - Cuando llega un **ACK nuevo**, $cwnd = ssthresh$ (se **desinfla**) y se sigue en **congestion avoidance**, **sin** volver a slow start.
   - El resultado es el patrón de **diente de sierra** ([C3](#c3)).

**Evolución posterior**:
- **NewReno**: maneja varias pérdidas dentro de una misma ventana.
- **SACK**.
- **Vegas**: basado en el delay; es **prevención** de congestión.
- **CUBIC**: el que usa Linux por defecto.
- **BBR**: basado en un modelo de BW y RTT, no en las pérdidas.

**Situaciones en las que cwnd vuelve a la ventana inicial**:
1. Un **timeout** de retransmisión.
2. **3 ACKs duplicados en TCP Tahoe** (sin fast recovery).
3. Retomar después de un **período ocioso** mayor al RTO (*restart window*).
4. (El inicio de cada conexión.)

**Otras preguntas cortas:**
- **Velocidad inicial de TCP** después de establecer la conexión: ≈ $IW\cdot MSS/RTT$, y se duplica cada RTT.
- **¿Qué asume TCP cuando hay pérdida de paquetes?** Que hay **congestión** en la red.
- **¿Por qué el control de congestión es "equitativo"?** Ver [F10](#f10).

<a id="f8"></a>
### F8. Timeout de retransmisión (RTO): cómo se calcula el RTT y el RTO, por qué es adaptativo, Karn/Partridge, Jacobson/Karels, ACKs duplicados

**Por qué hace falta**:
- El RTO tiene que ser **mayor que el RTT**: si no, hay retransmisiones innecesarias que empeoran la congestión.
- Pero no mucho mayor: si no, se reacciona tarde a las pérdidas.
- Entre extremos el RTT **varía mucho** (muchos saltos, colas), a diferencia de un enlace de N2. Por eso la estimación tiene que ser **adaptativa**.

**Algoritmos, en orden histórico:**
1. **Original** (RFC 793):
   - $EstimatedRTT = \alpha\cdot EstimatedRTT + (1-\alpha)\cdot SampleRTT$, con $\alpha\in[0.8, 0.9]$. Es un promedio móvil exponencial, un filtro pasabajos.
   - $TimeOut = 2\cdot EstimatedRTT$.
2. **Karn/Partridge**:
   - **No** se toman muestras de RTT de segmentos **retransmitidos**: es ambiguo si el ACK corresponde al envío original o a la retransmisión.
   - **Backoff exponencial**: en cada timeout se **duplica** el RTO, hasta recibir el ACK de un segmento no retransmitido.
3. **Jacobson/Karels** (1988). Incorpora la **varianza**:
   - $Difference = SampleRTT - EstimatedRTT$
   - $EstimatedRTT \mathrel{+}= \delta\cdot Difference$
   - $Deviation \mathrel{+}= \delta\,(|Difference| - Deviation)$
   - $TimeOut = \mu\cdot EstimatedRTT + \phi\cdot Deviation$, con $\mu=1$ y $\phi=4$ (y $\delta = 1/8$)
   - Si la varianza es chica, $TO\approx RTT$. Si es grande, domina el término de la desviación.
   - Es sensible a la **granularidad del reloj** del sistema operativo.
4. **RFC 6298** (el actual):
   - Con la primera muestra $R$: $SRTT = R$ y $RTTVAR = R/2$.
   - Con cada muestra siguiente $R'$:
     - $RTTVAR = (1-\beta)\,RTTVAR + \beta\,|SRTT - R'|$, con $\beta = 1/4$;
     - $SRTT = (1-\alpha)\,SRTT + \alpha R'$, con $\alpha=1/8$.
   - $RTO = SRTT + \max(G,\ 4\cdot RTTVAR)$, con un mínimo recomendado de 1 s (Linux usa 200 ms).
   - Con la opción **Timestamps** se puede medir el RTT de cada segmento.

**¿Por qué se dice que el cálculo del RTO es adaptativo?** Porque **se ajusta con cada muestra** a las condiciones actuales de la red (el RTT medio y su variación) y además **crece** con backoff exponencial ante cada timeout.

**¿Cuándo aumenta el timeout?** Cuando aumenta el RTT medido o su varianza, y cuando ocurre un timeout (se duplica).

**¿Se consideran los ACKs duplicados?**
- **No** para medir el RTT: no permiten saber con certeza a qué envío corresponden, y la regla de Karn excluye los segmentos retransmitidos.
- **Sí** se usan para **fast retransmit**: 3 ACKs duplicados disparan la retransmisión **antes** del RTO. En ese caso no hay timeout, así que no se aplica el backoff.

⚠️ El wiki (Final 6) mezcla el timeout de TCP con el **TTL** de IP ("se va decrementando en cada salto"). No tienen nada que ver.

<a id="f9"></a>
### F9. Qué mecanismos de TCP se pueden analizar con Teoría de Control (lazo cerrado): RTO, control de congestión, RED

- **Sistema de control de lazo cerrado**: se mide la **salida**, se la compara con una **referencia**, el **controlador** calcula una acción a partir del **error**, un **actuador** la aplica sobre la **planta**, y la salida vuelve a medirse (**realimentación**, en general negativa, para lograr estabilidad).
- **Lazo abierto**: actúa sin medir la salida. Por ejemplo leaky bucket, reserva de recursos.

**Control de congestión de TCP:**

| Elemento | |
|---|---|
| Planta | La red: colas de los routers y enlaces |
| Variable controlada | Tasa de envío / ocupación de las colas |
| Sensor | Detección de pérdidas (timeouts, 3 ACKs duplicados), ECN, variación del RTT |
| Controlador | **AIMD** (+ slow start, FR/FR) |
| Actuador | **cwnd** |

- AIMD (aumento aditivo, decremento multiplicativo) es una ley de control que **converge** a un punto eficiente y equitativo (Chiu y Jain), y la realimentación negativa la hace **estable**.
- El lazo tiene un retardo de ≈ 1 RTT y la realimentación es **implícita**.
- Los ACKs dan el *self-clocking*.

**Estimación del RTO** (por qué se puede modelar como un lazo cerrado):
- El estimador EWMA es un **filtro pasabajos** (un sistema de primer orden) que sigue al RTT a partir de muestras ruidosas.
- En cada paso la estimación se **corrige con el error** ($Difference = SampleRTT - EstimatedRTT$), y ese mismo error alimenta la estimación de la varianza (Jacobson). Es realimentación.
- Hay además un lazo con la red: el RTO determina las retransmisiones, que cambian la carga de la red y por lo tanto el RTT que se mide.
- El **backoff exponencial** ante timeouts es una realimentación que **estabiliza**: sin él, las retransmisiones agravarían la congestión, lo que daría más timeouts y un sistema inestable.

**Control de flujo**: es un lazo cerrado entre el receptor y el emisor a través de la *AdvertisedWindow*.

**RED**: ver [E6](#e6).

<a id="f10"></a>
### F10. ¿Por qué se dice que TCP es "equitativo" frente a la congestión? ¿Cómo se comporta UDP?

- **Equidad (fairness)**: si $N$ flujos TCP comparten un enlace cuello de botella de capacidad $C$, cada uno tiende a obtener ≈ $C/N$.
- **¿Por qué?** Por **AIMD**:
  - Todos aumentan **linealmente** al mismo ritmo, y ante una pérdida reducen **a la mitad**.
  - El que tiene más, pierde más en términos absolutos.
  - Las tasas **convergen** a la línea de equidad. En el gráfico de Chiu-Jain ($x_1$ vs $x_2$), el aumento aditivo se mueve a 45° y el decremento multiplicativo apunta hacia el origen: el sistema converge a $x_1=x_2$ sobre la línea de eficiencia $x_1+x_2=C$.
  - Una forma de medirlo es el **índice de Jain**: $f=\frac{(\sum x_i)^2}{n\sum x_i^2}\in[1/n,1]$. TCP tiende a 1.
- **Ejemplo de la casa**: varias aplicaciones TCP en distintos dispositivos, detrás del mismo router de banda ancha.
  - Cuando el enlace de acceso se congestiona, la cola del router **descarta paquetes de todos los flujos**.
  - Cada TCP de cada host reduce su cwnd y después vuelve a crecer.
  - El enlace se reparte de forma pareja **de manera descentralizada**: el router no hace nada especial; la equidad sale del algoritmo que corre en los hosts.
  - (En el oral de 2021 aclararon que **no** buscaban que se mencionara RED, sino esto: que TCP en los hosts reduce el envío de todas las aplicaciones cuando hay congestión.)
- **Salvedades**:
  - La equidad es **por conexión**, no por aplicación ni por usuario. Una aplicación con 10 conexiones (gestores de descarga, P2P) se lleva 10 veces más.
  - Los flujos con **RTT menor** se llevan más ancho de banda ($BW\propto 1/RTT$, por Mathis [C4](#c4)).
- **UDP**:
  - **No tiene control de congestión**: envía a la tasa que decide la aplicación, sin reaccionar a las pérdidas.
  - Ante congestión **no reduce**: los TCP sí reducen y quedan **desplazados**, mientras el flujo UDP **acapara** el enlace.
  - **No es equitativo**, y si fuera mayoritario podría llevar a un colapso por congestión.
  - Soluciones: que las aplicaciones sobre UDP implementen su propio control de congestión (TFRC, QUIC con CUBIC o BBR), *fair queueing* en los routers, y policing.

<a id="f11"></a>
### F11. SCTP: multistreaming, multihoming, preservación de límites de mensajes

**SCTP** (*Stream Control Transmission Protocol*, RFC 4960):
- Es un protocolo de transporte confiable y orientado a conexión (a la conexión la llama **asociación**).
- Se diseñó para llevar **señalización telefónica** sobre IP (SIGTRAN).
- Tiene control de congestión y de flujo similares a los de TCP.

**Servicios adicionales respecto de TCP:**
- **Preserva los límites de los mensajes**:
  - Es **orientado a mensajes**, como UDP, pero **confiable**.
  - Cada mensaje que envía la aplicación se entrega **completo** y por separado (en *chunks* DATA), así la aplicación no tiene que delimitar mensajes dentro de un *byte-stream*.
- **Multistreaming**:
  - Una asociación contiene **varios streams independientes**.
  - El **orden** se garantiza **dentro de cada stream**, no entre streams.
  - La pérdida o retransmisión de un mensaje en un stream **no bloquea** la entrega de los demás. Evita el *head-of-line blocking* de TCP.
  - Ejemplo: una página con muchos objetos, o varias llamadas de señalización.
- **Multihoming**:
  - Cada extremo puede tener **varias direcciones IP** (varias interfaces o varios ISPs).
  - La asociación usa un camino **primario** y monitorea los otros con *heartbeats*. Si el primario falla, **conmuta a otra dirección sin cortar la asociación**, de forma transparente para la aplicación (tolerancia a fallas).
  - ⚠️ El wiki lo describe como "dos conexiones TCP". No es así: es **una única asociación** con varias direcciones.

**Otras características**:
- Handshake de **4 vías con cookie**: resistente al SYN flood por diseño.
- Entrega no ordenada opcional.
- Checksum CRC32c.
- No tiene *half-close*.

<a id="f12"></a>
### F12. ¿Por qué seguimos usando TCP si hay tanta investigación sobre alternativas?

- **Osificación de Internet**: los *middleboxes* (NATs, firewalls, balanceadores, proxies) solo dejan pasar **TCP y UDP**, y muchas veces inspeccionan o modifican los headers TCP. Un protocolo de transporte nuevo directamente sobre IP (SCTP, DCCP) **no atraviesa los NATs**.
- **Despliegue**:
  - TCP está implementado en el **kernel** de todos los sistemas operativos: cambiarlo implica actualizar miles de millones de dispositivos.
  - Para usar un protocolo nuevo, **ambos extremos** tienen que soportarlo.
- **TCP es "suficientemente bueno" y extensible**:
  - Las **opciones** permiten agregarle funcionalidades.
  - Los algoritmos de congestión (Reno → CUBIC → BBR) se pueden cambiar **solo en el emisor**, sin romper la compatibilidad.
- **Madurez**: décadas de robustez probada, herramientas y conocimiento acumulado. El costo de una transición es enorme.
- La innovación se terminó haciendo **sobre UDP**: **QUIC** (HTTP/3) se implementa en espacio de usuario y va **cifrado**, justamente para evitar la osificación.

---

## G. Aplicación

<a id="g1"></a>
### G1. DNS: organización del espacio de nombres, consultas recursivas e iterativas, por qué es uno de los sistemas distribuidos más grandes

**Qué es**: un sistema de nombres **jerárquico y distribuido**. Traduce nombres a direcciones IP y guarda también otros registros: A, AAAA, MX, NS, CNAME, PTR, TXT, SOA.

**Espacio de nombres**:
- Es un **árbol**:
  - **raíz** (".");
  - **TLDs**: genéricos (.com, .org, .edu) y de país (.ar, .uk);
  - dominios de segundo nivel (uba.ar);
  - subdominios (dc.uba.ar);
  - nombres de host (www.dc.uba.ar).
- Un nombre completo (FQDN) es el camino desde la hoja hasta la raíz.
- El árbol se divide en **zonas**, que son unidades de **administración delegada**:
  - Cada zona tiene **servidores autoritativos** (un primario y secundarios que replican la información).
  - Cada zona delega sus subzonas con registros **NS** (más *glue records*).
- Hay **13 nombres de root servers**, con cientos de instancias replicadas por **anycast**.

**Mecanismos de consulta:**
- **Recursiva**: el cliente (*stub resolver*) le pide a un servidor (el resolver local del ISP, o 8.8.8.8) que le devuelva la **respuesta final**. El servidor hace todo el trabajo.
- **Iterativa**: el servidor consultado responde con la **mejor referencia** que tiene ("no sé, preguntale a este NS"), y el que consulta sigue preguntando él mismo: raíz → TLD → autoritativo.
- Lo típico: el host le hace una consulta **recursiva** al resolver local, y el resolver local hace consultas **iterativas** a la raíz, al TLD y al servidor autoritativo.
- **Caché** con **TTL** en cada nivel (también caché negativa para los nombres que no existen).

**¿Qué permite que sea uno de los sistemas distribuidos más grandes? ¿Qué llama la atención?** (Es "la base de datos distribuida más grande del planeta, y funciona".)
- **Jerarquía y delegación**: cada organización administra su zona y nadie tiene toda la base.
- **Replicación**: varios servidores por zona, y anycast en la raíz.
- **Caching agresivo** con TTL: la gran mayoría de las consultas no llega a la raíz.
- **Consistencia débil** (eventual), aceptable para este uso.
- Consultas simples sobre **UDP**, de muy bajo costo ([F2](#f2)).
- Un protocolo simple y estable desde 1987 (RFC 1034/1035), tolerante a fallas y escalable.

<a id="g2"></a>
### G2. Correo electrónico: componentes, SMTP, MIME (enviar binarios), qué es "arcaico" del mail, ESMTP

**Componentes:**
- **User Agents** (UA): el cliente de mail (Thunderbird, Outlook, webmail).
- **Servidores de correo / MTA** (sendmail, postfix): con los **buzones** de los usuarios y una **cola** de salida.
- **Protocolos**:
  - **SMTP**: para el envío, tanto del UA al servidor como de servidor a servidor. Es *push*, sobre TCP en el puerto 25 (587 para submission).
  - **POP3 / IMAP**: para que el UA acceda al buzón (*pull*, puertos 110 y 143).
  - El **formato** del mensaje es RFC 822/5322: headers (To, From, Subject, Date…), una línea en blanco y el cuerpo en ASCII de 7 bits.
  - Registros **MX** de DNS para encontrar el servidor de correo del dominio de destino.

**SMTP**:
- El cliente abre una conexión TCP al puerto 25 y dialoga en **texto ASCII**, con comandos y respuestas numéricas:
  `220` → `HELO/EHLO` → `250` → `MAIL FROM:<…>` → `250` → `RCPT TO:<…>` → `250` → `DATA` → `354` → mensaje… terminado con una línea que solo tiene "`.`" → `250` → `QUIT` → `221`.
- Es **store-and-forward**: los servidores encolan los mensajes y reintentan. Así el envío es **asincrónico**: el destinatario no necesita estar conectado.

**¿Cómo mando un archivo binario por mail?** Con **MIME**:
- Se agregan headers: `MIME-Version`, `Content-Type` (tipo/subtipo: `image/jpeg`, `application/pdf`; `multipart/mixed` con *boundaries* para los adjuntos) y `Content-Transfer-Encoding`.
- **base64**: cada 3 bytes se codifican en 4 caracteres ASCII (33 % de overhead). Para texto casi ASCII se usa *quoted-printable*.

**¿Qué es "arcaico" del mail y por qué?** Se diseñó en 1982 para una comunidad chica y confiable:
- todo es **texto plano ASCII de 7 bits** (los binarios necesitan base64);
- **sin cifrado**: los mensajes, y en sus comienzos también las contraseñas, viajan en claro;
- **sin autenticación** del remitente: el From se puede falsificar, lo que da lugar al spam y al phishing;
- los mensajes pasan por varios relays.

Se fue emparchando con ESMTP, STARTTLS, SPF/DKIM/DMARC y PGP/S-MIME.

**ESMTP** (Extended SMTP, RFC 1869/5321):
- El cliente saluda con **EHLO** y el servidor responde con la lista de **extensiones** que soporta:
  - **AUTH**: autenticación, para evitar los *open relays*;
  - **STARTTLS**: cifrado;
  - **8BITMIME**, **SIZE**, **PIPELINING**, **DSN**.
- **Qué problemas soluciona**: la falta de **autenticación** y de **confidencialidad** de SMTP, y limitaciones como los 7 bits y el tamaño.

<a id="g3"></a>
### G3. ¿Por qué se dice que HTTP es un protocolo orientado a texto?

- Los mensajes de HTTP/1.x son **texto ASCII legible**:
  - una **línea de pedido** (`GET /index.html HTTP/1.1`) o de **estado** (`HTTP/1.1 200 OK`);
  - **headers** de la forma `Nombre: valor`, uno por línea, separados por CRLF;
  - una **línea vacía**;
  - el **cuerpo**.
- Se puede "hablar HTTP a mano" con telnet. Lo mismo pasa con SMTP y FTP.
- **Ventajas**: simple, fácil de depurar y **extensible** (para agregar funcionalidad se agregan headers).
- **Desventajas**: es verboso (los headers se repiten en cada pedido) y parsearlo cuesta más.
- HTTP/2 y HTTP/3 pasaron a un formato **binario** (frames) con compresión de headers (HPACK/QPACK).
- (Relacionado: HTTP/1.0 **no es persistente**, una conexión TCP por objeto. HTTP/1.1 tiene conexiones **persistentes** y *pipelining*.)

<a id="g4"></a>
### G4. Servidor de nombres vs servidor de procesos (preguntas viejas)

- **Servidor de procesos** (por ejemplo *inetd*):
  - Un proceso escucha en varios puertos y, cuando llega una conexión, **lanza** el proceso que atiende ese servicio, que se inicia bajo demanda.
  - Es **transparente** para el cliente.
  - Es menos eficiente que un servicio *standalone* por el overhead de crear el proceso.
- **Servidor de nombres / port mapper** (RPC):
  - Atiende en una dirección fija. El cliente le pide un servicio y el port mapper le **responde en qué puerto** lo atienden.
  - El cliente **tiene que saberlo**: le hace un pedido especial antes de conectarse.
  - Permite distribuir la carga derivando a otras máquinas.
- **"¿Qué es un servidor de nombres?"** En el sentido moderno, un servidor **DNS** ([G1](#g1)).

---

## H. Seguridad

<a id="h1"></a>
### H1. Confidencialidad, integridad, autenticación y no repudio. Marco de trabajo para la seguridad en redes

| Propiedad | Qué garantiza | Mecanismo típico |
|---|---|---|
| **Confidencialidad** | Que solo los destinatarios autorizados puedan **entender** el contenido | **Cifrado**, simétrico o asimétrico |
| **Integridad** | **Detectar** si el mensaje fue modificado en tránsito | Hash criptográfico + **MAC/HMAC**, o **firma digital** |
| **Autenticación** | Verificar la **identidad** del otro extremo o del origen de un mensaje | Contraseñas, desafío-respuesta con nonces, **certificados** (PKI), MAC |
| **No repudio** | Que el emisor **no pueda negar** haber enviado un mensaje (ni el receptor haberlo recibido) | **Firma digital** con la clave **privada**, que solo tiene el firmante. Un MAC con clave compartida **no** sirve, porque cualquiera de las dos partes pudo generarlo |

También importan la **disponibilidad** (frente a ataques DoS) y el control de acceso. Confidencialidad, integridad y disponibilidad forman la tríada **CIA**.

**Marco de trabajo** para la seguridad en redes de información:
1. **Modelo de amenazas**:
   - atacante **pasivo**: escucha;
   - atacante **activo**: modifica, inyecta, repite mensajes (*replay*), se hace pasar por otro, hace *man-in-the-middle* o DoS.
2. **Servicios** de seguridad: los de la tabla.
3. **Mecanismos**:
   - cifrado simétrico (AES) y asimétrico (RSA, ECC);
   - funciones hash (SHA-2);
   - MAC y firmas digitales;
   - **certificados** y **PKI** (autoridades certificantes);
   - intercambio de claves (Diffie-Hellman);
   - nonces y timestamps contra el *replay*.
4. **Protocolos** que combinan esos mecanismos en distintas capas:
   - **WPA2/3** en N2;
   - **IPsec** en N3;
   - **TLS/SSL** sobre transporte;
   - **SSH**;
   - **PGP/S-MIME** en la aplicación.
5. **Protección perimetral**: firewalls, IDS/IPS, VPNs.

(Es la arquitectura de seguridad X.800 de OSI.)

<a id="h2"></a>
### H2. Criptografía de clave simétrica vs clave pública: esquemas A y B envían información confidencial a C por una red insegura; ventajas y desventajas; fundamentos de la clave pública

**Esquema con clave simétrica** (misma clave para cifrar y descifrar; AES, 3DES, ChaCha20):
```
 A: M_A ──E(K_AC, ·)──▶  [ red insegura ]  ──▶ C: D(K_AC, ·) ──▶ M_A
 B: M_B ──E(K_BC, ·)──▶  [ red insegura ]  ──▶ C: D(K_BC, ·) ──▶ M_B
        (K_AC y K_BC son distintas y se acordaron ANTES por un canal seguro;
         si A y B usaran la misma clave, B podría leer lo de A)
```

**Esquema con clave pública** (cada usuario tiene un par pública/privada; lo cifrado con la **pública** de C solo se descifra con la **privada** de C):
```
 A: M_A ──E(K_C⁺, ·)──▶  [ red insegura ]  ──▶ C: D(K_C⁻, ·) ──▶ M_A
 B: M_B ──E(K_C⁺, ·)──▶  [ red insegura ]  ──▶ C: D(K_C⁻, ·) ──▶ M_B
        (K_C⁺ es pública, la conocen todos; K_C⁻ solo la tiene C.
         A y B usan la MISMA clave pública y aun así no pueden leer lo del otro)
```

| | **Clave simétrica** | **Clave pública** |
|---|---|---|
| **Ventajas** | **Muy rápida**: 100 a 1000 veces más que RSA. Claves cortas (128–256 bits). Sirve para grandes volúmenes de datos | **Resuelve la distribución de claves**: la clave pública se puede publicar. Con $n$ usuarios alcanzan $n$ pares. Permite **firma digital** y **no repudio** |
| **Desventajas** | **Distribución de claves**: hace falta un canal seguro previo. Con $n$ usuarios se necesitan $n(n-1)/2$ claves. **No da no repudio** (las dos partes comparten la clave) | **Lenta**, computacionalmente costosa. Claves largas (RSA ≥ 2048 bits). Hay que **autenticar** que la clave pública es realmente de C (si no, *man-in-the-middle*): hacen falta **certificados/PKI** |

- **En la práctica se usa un esquema híbrido**: la clave pública se usa para **intercambiar o acordar una clave de sesión** simétrica, y la simétrica para cifrar los **datos**. Así funciona TLS.

**¿En qué se basan los algoritmos de clave pública?**
- En **funciones trampa de un solo sentido**: fáciles de calcular en un sentido e **intratables computacionalmente** en el inverso, salvo que se conozca un secreto (la *trapdoor*, la clave privada).
- **RSA**: se basa en la dificultad de **factorizar** $n=p\cdot q$ con $p$ y $q$ primos grandes.
  - Se elige $e$ y se calcula $d$ tal que $e\cdot d \equiv 1 \pmod{\varphi(n)}$.
  - Cifrar: $c=m^e \bmod n$. Descifrar: $m = c^d \bmod n$.
- **Diffie-Hellman / ElGamal**: se basan en el **logaritmo discreto**. **ECC**: en el logaritmo discreto sobre curvas elípticas.
- Su seguridad es **computacional**, no perfecta en el sentido de Shannon ([A12](#a12)).

<a id="h3"></a>
### H3. Integridad con funciones hash (MD5, SHA): en qué se basa. Uso de hash para conexiones seguras

- Una **función hash criptográfica** (MD5 de 128 bits y SHA-1 de 160 bits, ambas **rotas**; hoy SHA-256) transforma un mensaje de cualquier longitud en un **resumen de longitud fija**.
- **Propiedades**:
  1. **Resistencia a preimagen** (*one-way*): dado $h$, es inviable encontrar un $m$ con $H(m)=h$.
  2. **Resistencia a segunda preimagen**: dado $m$, es inviable encontrar otro $m'$ con $H(m')=H(m)$.
  3. **Resistencia a colisiones**: es inviable encontrar cualquier par $m \ne m'$ con el mismo hash.
  4. **Efecto avalancha**: cambiar un bit del mensaje cambia ~50 % de los bits del hash. Para fabricar un mensaje modificado con el mismo hash habría que cambiar casi todo el mensaje (una distancia de Hamming enorme), y además es computacionalmente inviable.
- **Integridad**: el emisor manda $m$ junto con $H(m)$, y el receptor recalcula el hash y compara.
  - Pero un atacante **activo** podría reemplazar $m$ y también $H(m)$. Por eso el hash tiene que estar **protegido**:
    - con un **MAC** usando una clave compartida: **HMAC** $=H(K\oplus opad \,\|\, H(K\oplus ipad\,\|\, m))$, que da integridad + autenticación del origen;
    - o **firmando** el hash con la clave privada ([H4](#h4)), que además da no repudio.
- **Uso de hash en conexiones seguras**:
  - HMAC sobre cada registro o paquete en TLS, SSH e IPsec (integridad + autenticación);
  - derivación de claves (PRF/HKDF);
  - desafío-respuesta sin mandar la contraseña (CHAP: $H(nonce\,\|\,secreto)$);
  - almacenar contraseñas (hash + *salt*).

<a id="h4"></a>
### H4. Firma digital y no repudio con clave pública (RSA). ¿Qué algoritmo se usa para firmar?

**Firmar** (A firma el mensaje $m$):
1. A calcula el hash $h = H(m)$.
2. Lo **cifra con su clave privada**: $s = E(K_A^-, h)$. En RSA, $s = h^d \bmod n$.
3. Envía $(m, s)$, en general junto con su **certificado**.

**Verificar** (B, o cualquier tercero):
1. Descifra $s$ con la **clave pública de A**: $h' = D(K_A^+, s)$.
2. Calcula $H(m)$ y compara con $h'$.

**Qué garantiza**:
- **Integridad**: cualquier cambio en $m$ cambia su hash.
- **Autenticación del origen**.
- **No repudio**: solo A tiene $K_A^-$. Un tercero (un juez) puede verificar la firma con la clave pública, así que A no puede negar haberlo firmado.

**Qué no garantiza**: **confidencialidad**, porque $m$ viaja en claro. Si hace falta, se cifra además con la clave pública de B o con una clave de sesión.

**¿Por qué se firma el hash y no el mensaje?** Porque RSA es lento y el mensaje puede ser enorme. El hash tiene tamaño fijo y es chico.

**Certificados**: un certificado **X.509** firmado por una **CA** vincula una identidad con su clave pública, y evita el *man-in-the-middle*. Se pueden agregar **timestamps** para tener fecha cierta.

**No repudio de recepción**: que el receptor tampoco pueda negar haber recibido el mensaje.
- El receptor devuelve un **acuse firmado**.
- O interviene un **tercero de confianza** (árbitro o notario) que recibe y valida los mensajes y los acuses.

**¿Qué algoritmo se usa para la firma digital, simétrico o asimétrico?**
- **Asimétrico**: RSA, DSA, ECDSA, EdDSA.
- Con criptografía simétrica (un MAC) **no hay no repudio**, porque la clave la conocen las dos partes y cualquiera de ellas pudo generar el MAC.

<a id="h5"></a>
### H5. Comunicación segura sobre IP; LAN entre dos edificios separados por varios km

**¿Cómo hacer una comunicación segura sobre IP?**
- **IPsec** (N3):
  - **AH**: autenticación e integridad del datagrama, sin cifrado.
  - **ESP**: cifrado + integridad.
  - **Modo transporte**: de host a host. **Modo túnel**: encapsula el datagrama entero; es lo que usa una **VPN** entre gateways.
  - Las asociaciones de seguridad (SAs) y las claves se negocian con **IKE** (Diffie-Hellman + autenticación).
- **TLS** (sobre TCP): un handshake con certificados acuerda la clave de sesión, y después hay cifrado simétrico + MAC por registro. Ejemplos: HTTPS, VPNs SSL (OpenVPN).
- **SSH**: con túneles y *port forwarding*.

**Empresa en dos edificios a varios km: ¿qué uso para armar una LAN? ¿Qué protocolos intervienen?**
- **Enlace propio**:
  - **fibra óptica**: Ethernet sobre fibra monomodo alcanza decenas de km;
  - o un **radioenlace** punto a punto.
- **Servicio de un operador**: Metro Ethernet, L2VPN/VPLS sobre MPLS.
- **Sobre Internet, con un túnel (VPN)**:
  - **Capa 2**: encapsular las **tramas Ethernet sobre IP** (L2TP, GRE/EoIP, VXLAN, OpenVPN en modo TAP), para que los dos edificios formen **una misma LAN** (el mismo dominio de broadcast).
  - **Capa 3**: rutear entre dos subredes con una VPN **IPsec**.
- Intervienen Ethernet, IP, UDP o TCP para el túnel, e IPsec o TLS para la seguridad. En cada edificio hay un bridge o router que funciona como extremo del túnel.
- *"Si no tenés el dispositivo, crealo"*: un **bridge** que toma las tramas Ethernet de una LAN, las encapsula en paquetes IP (o incluso en TCP o HTTP, según lo que deje pasar el ISP) y las desencapsula del otro lado.

---

## I. Preguntas abiertas / reflexivas

<a id="i1"></a>
### I1. "¿Qué te llevás de la materia?", "Algo para lucirte", "¿Qué es una red de computadoras?"

- **¿Qué es una red de computadoras?**
  - Un conjunto de **nodos autónomos** (hosts, switches, routers) **interconectados** por enlaces, que intercambian información siguiendo **protocolos** comunes.
  - A diferencia de la red telefónica o la de TV, es de **propósito general**: soporta aplicaciones nuevas sin cambiar la red.
  - Peterson resume sus requerimientos en: **conectividad** escalable, **compartir recursos de forma costo-efectiva** (multiplexación estadística), **servicios comunes** para las aplicaciones (canales confiables, etc.) y **administrabilidad**.
- **Temas "para lucirse" o para responder qué te llevás** (elegir uno y desarrollarlo):
  - **Los límites de Shannon**: no se puede comprimir por debajo de $H$ ni transmitir confiablemente por encima de $C$. Todo lo demás es ingeniería para acercarse a esos límites ([A8](#a8)).
  - **El argumento extremo a extremo** y la arquitectura de capas con IP como "cintura" del reloj de arena: un núcleo simple sin estado y la inteligencia en los extremos ([D9](#d9), [F1](#f1)).
  - **Multiplexación estadística vs reserva**: el *trade-off* entre eficiencia y garantías, que vuelve a aparecer en circuitos vs paquetes, CSMA vs token y DiffServ vs IntServ ([E1](#e1)).
  - **TCP como un sistema de control distribuido**: millones de emisores comparten la red de forma estable y equitativa sin coordinación central ([F7](#f7), [F9](#f9), [F10](#f10)).
  - **Diferencias entre punto a punto (N2) y extremo a extremo (N4)**: RTT variable, desorden, congestión ([D9](#d9)). (Esto es lo que respondió quien rindió el 30/07/2015.)
  - **La performance real vs la nominal**: el cuello de botella, $W/RTT$, Mathis, el WiFi compartido ([C6](#c6)).
