## Fortalezas del algoritmo
* Una de sus mayores fortalezas es que el protocolo es DUAL, distribuye la computación de routing entre varios routers.
* El algoritmo DUAL se utiliza para asegurar una red libre de bucles. El FS es escogido sólo porque tiene una métrica menor.
* EIGRP envía actualizaciones parciales no periódicas. Esto significa que cuando hay un cambio se envía la actualización con únicamente la información que ha sido modificada. 
* EIGRP utiliza RTP para garantizar la entrega, esencialmente cuando las actualizaciones de routing no son periódicas. 
* El criterio para seleccionar las rutas primarias y de backup en la tabla topológica y en la tabla de routing aseguran que las rutas están libre de bucles. Las rutas están libres de bucles porque al escoger el Successor cogeremos el de menor métrica y el Feassible Successor será el de menor métrica del vecino.
* EIGRP es un protocolo moderno que permite la utilización de las más recientes topologías como por ejemplo NBMA.
* El uso del algoritmo DUAL almacena la mejor ruta y las siguientes mejores, así en caso de fallo de la ruta se puede empezar a utilizar la ruta alternativa de forma automática.
* Utilizando direcciones de multicast y de unicast para enviar y aceptar las actualizaciones reduce el ancho de banda y la CPU. EIGRP utiliza únicamente actualizaciones incrementales, NO periódicas.
* EIGRP funciona como protocolo de routing para IP, AppleTalk e IPX. Se utiliza una tabla de routing diferente por protocolo. EIGRP redistribuye de forma automática IPX RIP, AppleTalk RTMP e IP IGRP dentro del mismo AS.
* Ya que EIGRP fue diseñado para el hardware en el cual corre, la configuración del mismo es muy sencilla y requiere menos consideraciones de diseño que OSPF.

## Ejemplo de implementación de cada algoritmo
# Algoritmo dual 
El diagrama de red que se muestra a continuación ilustra el modo en que DUAL converge. El ejemplo hace hincapié sólo en el destino N. Cada nodo muestra su coste a N (en los saltos). Las flechas muestran el sucesor del nodo. Entonces, por ejemplo, C usa A para llegar a N y el costo es 2.

