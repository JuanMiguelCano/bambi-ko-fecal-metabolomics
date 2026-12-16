# bambi-ko-fecal-metabolomics
Metabolómica LC-Orbitrap en heces de ratón Bambi KO frente a WT, en tres modos de adquisición

Informe completo (borrador): https://drive.google.com/drive/folders/172OeRZsd19mP4pVKtMSweqxRcxPqu5lM?usp=sharing

6 ratones KO y 6 WT. Querían saber si se diferencian y tenían una lista de compuestos que les interesaban: colina, betaína, folato, B12, ácidos grasos de cadena corta y larga y acilcarnitinas.

Cada ratón se pinchó dos veces en el Orbitrap Exploris 120 y se pasó todo de tres maneras: positivo, negativo y negativo derivatizando con 3-NPH para los SCFA.

El informe separa los compuestos en tres tipos: los que pedía el grupo (muchos con el problema de que harían falta en HILIC), los significativos entre KO y WT, y los que separan a los dos ratones raros del resto. En el PDF se enseña cómo rompe cada uno, porque es el punto donde más cuidado hay que tener y lo que sirve para valorar si la identificación es suficiente y cómo seguir.

Lo principal es que KO y WT se separan en el PCA en los tres modos, con p=0,012 en el PC1 en los tres. Para llegar ahí hay que quitar dos ratones, KO 5 y WT 4, que se van lejos del resto en las tres tandas. Como hay uno de cada genotipo no puede ser por Bambi, será dieta, jaula o microbiota. A esos dos les faltan casi del todo dos conjugados de ácido biliar (m/z 897,54) y tienen unas diez veces menos N-palmitoil serinol, que lo fabrican bacterias.

Todo son áreas relativas, aquí no hay concentraciones. Aun así, de momento salen cosas lógicas. En los calibradores se metió la misma concentración de todos los SCFA, y en las muestras el acético queda muy por encima de los calibradores, mientras que con el valérico y el isovalérico pasa lo contrario. Es lo esperado, y habrá que tenerlo en cuenta para hacer bien la curva, con un rango distinto para cada uno.

Pendiente: columna HILIC para que los polares se retengan, meter desde el principio los SCFA marcados con 13C que ya tenemos para poder cuantificar, antioxidante si quieren folato y comprar patrones de lo que más cambia. Si el día de mañana se quieren comparar no solo muestras del día 0 anticiparse también y valorar cómo hacer ese puente (ser capaces de justificar que son cambios biológicos y no variaciones de la medida del equipo)
