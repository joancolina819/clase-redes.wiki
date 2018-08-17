## Comparación de los modelo de referencia OSI y TCP/IP

Ambos modelos funcionan con una pila de protocolos independientes y la funcionalidad de las capas es muy similar.  Pero también traen diferencias, los tres conceptos básicos (la distinción entre los tres es bastante fuerte) para el modelo OSI son:

### 1.	Servicios: 
Cada capa desempeña un servicio a la capa superior. 
### 2.	Interfaces: 
la interfaz de una capa indica a los procesos superiores como pueden acceder a ella (no habla brinda información sobre el funcionamiento).
### 3.	Protocolos: 
la capa misma es quien decide el protocolo, un protocolo es el funcionamiento especifico de la capa y puede ser cambiado a gusto sin afectar el software. 
### Ejemplo: 
en los métodos de programación orientada a objetos, la semántica de los métodos define el conjunto de servicio que ofrece, los parámetros y resultados forman la interfaz (la manera de acceder a ellos) y la lógica interna forma el protocolo (el funcionamiento).

los protocolos en el modelo OSI están ocultos de una mejor forma que en el modelo TCP/IP, además se pueden reemplazar con relativa facilidad a medida que la tecnología cambia. Gracias a poder realizar estos cambios con facilidad es unos de los más grandes motivos para tener protocolos por capas. 

Una de las mayores diferencias es en las capas, el modelo OSI cuenta con siete capas mientras que el modelo TCP/IP cuenta con cuatro. De las capas de ambos protocolos podemos decir que ambos tienen capas de (inter)red, transporte y aplicación, pero las demás capas son distintas.

Otra de las mayores diferencias es en la comulación, el modelo OSI soporta comunicación con o sin conexión, pero en la capa de transporte soporta comunicación orientada a conexión. Por otro lado, TCP/IP solo soporta comunicación sin conexión (en la capa de red) y en la capa de transporte soporta ambas formas de comunicación.

## Una critica al modelo y los protocolos OSI

OSI presenta problemas como:
1. Mala sincronización: 
2. Mala tecnología
3. Malas implementaciones: 
4. Mala política

## Una critica al modelo de referencia TCP/IP

El modelo no diferencia con claridad los conceptos de servidores, interfaces y protocolos. Lo anterior provoca que el modelo TCP/IP no sirve de guía para diseñas redes modelas con nuevas tecnologías 
“Segundo, el modelo TCP/IP no es nada general y no es muy apropiado para describir cualquier pila de protocolos aparte de TCP/IP. Por ejemplo, es imposible tratar de usar el modelo TCP/IP para describir Bluetooth.”


## Unidades Metricas

![](https://chsos20122908521.files.wordpress.com/2012/08/unid.png)