---
title: Estimación de la mediana
draft: false
---
Elegir las [[regla|reglas]] del grupo [[votación por mediana|según la mediana]] de las valoraciones de los participantes puede ser costoso, dado que las personas tienen tiempo y atención limitadas y, en principio, un grupo grande podría querer regular muchas acciones. 

Para sortear el obstáculo anterior, la elección de reglas podría paralelizarse tomando la mediana de muestras aleatorias de la población. A diferencia de lo que sucede con los promedios, la media muestral es un estimador robusto de la mediana poblacional (no se ve afectada por valores atípicos).

La estimación de la mediana por una muestra menor a la población general implica la vulnerabilidad de que grupos pequeños ganen el poder de manipular el resultado. Algunas formas de mitigar este problema son:
1. Poner reglas que obliguen a mantener el secreto sobre las votaciones en que uno participa.
2. Poner un sistema de apelaciones, similar al de las [[apelaciones a la validación]], que amplíe el tamaño de la muestra y desincentive las manipulaciones.
3. Poner reglas severas contra la manipulación de resultados.
## Elecciones binarias

Una forma de simplificar el proceso de votación es ofrecer elecciones binarias a los participantes. En las elecciones binarias, un participante recibe una valoración parcial, y él sólo comunica si su valoración ideal se encuentra más arriba o más abajo de la valoración parcial. Después, se actualiza la valoración parcial según el voto del participante, y se ofrece la nueva valoración parcial (más alta o más baja que la anterior) para que vote un nuevo participante.

Este proceso hace que las valoraciones parciales converjan a la mediana de las valoraciones:
1. Si el valor se encuentra por arriba de la mediana, más personas votarían que baje que las que votarían que suba. Entonces tiende a bajar.
2. Si el valor se encuentra por debajo de la mediana, más personas votarían que suba que las que votarían que baje, entonces el valor tiende a subir.
3. Si el valor se encuentra en la mediana, la mitad de las personas votarían que suba y otra mitad votaría que baje, entonces el valor no tiende a subir ni a bajar.