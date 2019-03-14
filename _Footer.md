# Introducción OSPF
Es un protocolo de direccionamiento de tipo enlace-estado, desarrollado para las redes IP y basado en el algoritmo de primera vía más corta.
En una red OSPF, los direccionadores o sistemas de la misma área mantienen una base de datos de enlace-estado idéntica que describe la topología del área. Cada direccionador o sistema del área genera su propia base de datos de enlace-estado a partir de los anuncios de enlace-estado (LSA) que recibe de los demás direccionadores o sistemas de la misma área y de los LSA que él mismo genera. 

## Algoritmo
OSPF usa un algoritmo de trayectoria más corta primero para construir y calcular la trayectoria
más corta a todos los destinos conocidos. 
Esta trayectoria se calcula con el uso del algoritmo Dijkstra

* 

El algoritmo coloca cada router en la raíz de un árbol y calcula la trayectoria más corta a cada
destino basándose en el costo acumulativo necesario para alcanzar ese destino.

