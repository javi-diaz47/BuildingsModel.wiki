### ## Welcome to the BuildingsModel wiki!

Convencionalmente, el plano arquitectónico de un edificio se puede
modelar como lo muestra la Figura 1 (parte izquierda). Sin embargo, dicha
representación puede ser simplificado usando grafos, como se muestra en la parte
derecha de la Figura 1.

***
![](https://raw.githubusercontent.com/javi-diaz47/BuildingsModel/master/Example.png)

Fig. 1. Notación convencional con base en grafos adoptada para representar mapas
de piso de edificios [5]: {contenido inicial, capacidad de nodo}; (tiempo de
desplazamiento, capacidad de arco, identificador de arco)

Cada nodo, vértice, representa una ubicación dentro de un edificio (e.g., cuartos,
corredores, áreas seguras, escaleras, o intersecciones). 

Cada nodo se identifica con un identificador único; así como el piso en el que se ubica. Cada arco, o arista, por su parte, representa espacios que conectan un área con otra. 
Por ejemplo, corredores, puertas, o entradas. El modelo debe capturar las restricciones impuestas
por el mismo edificio [5]. Específicamente, cada nodo tiene una capacidad limitada
expresada por un entero no-negativo, capn, la cual representa el número de
personas que pueden ser acomodadas en dicho nodo. La ocupación inicial de cada
nodo se asigna a cada ubicación con un entero no-negativo, icn, la cual representa
el número de personas en cualquier ubicación. Además, la tasa de flujo máximo del
corredor (i,j, k) se define por un entero positivo, cap(i,j,k), la cual representa el
número máximo de personas que pueden pasar a través del corredor
simultáneamente. Cabe anotar que los corredores pueden actuar como cuellos de
botella en el mapa del piso. Finalmente, cada corredor (i,j, k) está restringido por
el tiempo de desplazamiento, λ(i,j,k), un entero no-negativo que mide el tiempo que
una persona requiere para atravesar la longitud entera de un corredor. Es
importante mencionar que es el experto o grupo de expertos los encargados de
especificar cada una de las restricciones mencionadas previamente en el edificio de
interés [5][6][7][8][9][10][11][12].

