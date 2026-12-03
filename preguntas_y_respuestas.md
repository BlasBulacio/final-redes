# Preguntas y Respuestas — Teoría de la Información

> Instrucciones: respondé cada pregunta debajo de "Tu respuesta:", con tus propias palabras. Yo las corrijo/completo después.

## 1. ¿Qué es la información? ¿Cómo se calcula la de un suceso puntual?
La informacion es lo que aprendes dado un simbolo X. La cantidad de informacion esta relacionada
a la probablidad de que aparezca ese simbolo. Si un simbolo es poco probable aporta mucha informacion 
y viceversa. I(S) = log2 1/(P(s)) -> algo asi, no me acuerdo la formula exacta.

## 2. ¿Qué es la entropía de una fuente? Dar al menos dos interpretaciones distintas de qué representa.
La entropia de una fuente es que tan distrbuida esta la probablidad de los simbolos que se emiten.
Osea cuanto nos vaoms a sorprender al ver el siguiente simbolo. A mayor probabilidad de sorprenderse (simbolos equiprobables > 1) mayor es la entropia. 

## 3. ¿Qué es una fuente de memoria nula? ¿Por qué es importante esa propiedad para poder calcular la entropía como la vimos?
Una fuente de memoria nula es una fuente que no guarda informacion de los simbolos que ya vio. 
Eso es importante porque nos ayuda a asumir que la aparicion de los simbolos son eventos independientes y la probabilidad del siguiente no depende de el que acaba de aparecer.

## 4. ¿Cuándo se maximiza la entropía y cuándo se minimiza? Explicar por qué (no solo la condición matemática, la intuición).
Minimiza: Cuando hay un solo simbolo con P(s) = 1 -> no nos sorprendemos nada cuando aparece, no aporta nada de informacion
Maximiza: Cuando tenemos mas de un simbolo equiprobable -> cualquier simbolo que venga siguiente nos aporta la cantidad maxima de informacion. 

## 5. Si tenés una fuente $S$ y hacés una extensión de orden $n$ (agrupás símbolos de a $n$), ¿cómo queda la entropía de la fuente extendida? Dar un ejemplo breve.
No se. 

## 6. ¿Qué es un código? ¿Qué significa que sea no singular, unívocamente decodificable, e instantáneo? ¿Cómo se relacionan estas tres propiedades entre sí?
Un codigo es un mapeo de tu lenguaje de simbolos a otro lenguaje X de maquina. Que sea no singular singifica que existe mas de un simbolo que mapea a otor simbolo de nuestro codigo. Univocamente decodificble singifica que solo viendo un simbolo dle codigo podemos decodificarlo al simbolo original. Instanteneo es que podemos decodificar la secuencia entera sin importar que hay antes/despues (no estoy seguro). Si el codigo no es singular entonces nos e cumple ninguna de las otras propoedades porque no podemos decodificar ningun simbolo por si solo (dependen del resto)

## 7. ¿Qué es la condición de los prefijos y para qué sirve?
Te dan informacion de el simbolo que estas decodificando. Sin el prefijo no podes decodificar el simbolo actual.

## 8. ¿Qué es la longitud media de un código $L(C)$? ¿Cómo se relaciona con la entropía $H(S)$? ¿Qué dice el teorema de codificación sin pérdida?
La longitud media de un codigo es cuanto va a medir en promedio una secuencia que codifiques. Esta dada por la longitud de un simbolo codificado por la probilidad e que aparezca este simbolo. Si tenes mucha entropia vas a tener nua longitud media de codigo alta. Que la lontid media de un codigo no puede ser mayor a la entropia (algo asi, no me acuerdo)

## 9. ¿Qué es la eficiencia de un código? ¿Puede ser mayor a 1? ¿Por qué?
La eficiencia de un codigo es que tan bien asignaste la longitud los simbolos codificados a los simbolos de tu fuente segun la probabilidad de que aparezcan estos. Si asignaste codigos cortos a los simbolos mas probables fuiste eficiente. No se la formula, no me acuerdo por que no puede ser mayor a 1.

## 10. ¿Qué hace el algoritmo de Huffman y por qué genera códigos óptimos?
No se, no lo vimos

## 11. Enuncie dos conclusiones prácticas de la teoría de la información y la codificación.
1- Si tenemos mucha informacion para transmitir va a ser dificil codificarla.
2- no se me ocurre

## 12. ¿Cómo aplicarías un mecanismo de compresión en un texto ASCII basándote en estadística?
**Tu respuesta:**

## 13. ¿Qué es el ruido? ¿Qué tipos de ruido existen y de dónde sale cada uno?
**Tu respuesta:**

## 14. ¿Cuál es la diferencia entre ruido, atenuación y distorsión de retardo?
**Tu respuesta:**

## 15. ¿Qué es el SNR y por qué importa más la relación señal/ruido que el ruido en términos absolutos?
**Tu respuesta:**

## 16. Enunciar y describir el Teorema de Capacidad de Shannon. ¿Por qué no alcanza con aumentar el ancho de banda o la potencia de la señal para transmitir más rápido?
**Tu respuesta:**

## 17. ¿Qué NO te dice el Teorema de Shannon? (pensar en la diferencia entre un límite teórico y una receta de implementación)
**Tu respuesta:**
