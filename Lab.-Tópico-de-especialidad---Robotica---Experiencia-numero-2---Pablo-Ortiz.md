#                                             Segundo informe de laboratorio
##  Alumno: Pablo Ortiz Meza
## Profesor guía: Marcelino Araya
##  USACH  Fecha de entrega: 10-10-2019
### Resumen
> En la experiencia de laboratorio, se realizo el primer acercamiento a arduino, circuito y programación en arduino (específicamente utilizando el mismo software de la pagina ofical de arduino). Se trabajo con dos circuitos, el primero se basaba en el circuito básico de resistencia-led, mientras que el segundo se utilizaba un potenciometro. Para el primer circuito variamos la intensidad de la luz del led, como tambien dejamos que este sea continuo, mientras que para el segundo registramos la resistencia del potenciometro en el software a medida que esta cambiase. 
### Objetivos 
- Reconocer los distintos componentes y funciones de un arduino
- Comprender el funcionamiento del software "arduino"
- Poder realizar un circuito con resistencia-Led y pontenciometro

### Materiales
- Arduino Uno R3 (Marca AMG kits)
- Protoboard 400 puntos (Marca AMG kits)
- Potenciometro
- Resistencia
- Led
- Cables
- Cable conexión USB
### Metodología experimental
 Para la primera parte de la experiencia se realizara un circuito donde se encienda un LED, para esto es necesario cargar en el programa "Ejemplo"->"Basics"-"Blink", dependiendo de nuestro pin es que debemos configurar este programa, donde podemos varias la intensidad de la luz del led mediante los comandos "HIGH" y LOW, como también variar la frecuencia del parpadeo modificando el tiempo en "delay". La función loop en Arduino es la que se ejecuta un número infinito de veces. Al encenderse el Arduino se ejecuta el código del setup y luego se entra al loop, el cual se repite de forma indefinida hasta que se apague o se reinicie el microcontrolador. El esquema de como realizar las conexiones están mas adelante en este documento.

Para la segunda parte, lo único que cambiamos es la resistencia por un potenciometro, este se encarga de darnos una resistencia variable según vayamos modificando su posición, esta vez cargaremos un código el que nos permitirá ver la variación de esta resistencia en una nueva ventana, al igual que la primera parte los esquemas se encuentran al final de este documento.

### Desarrollo:

1.  ¿Que es un Protoboard? 

El protoboard o también conocido como placa de pruebas, es un tablero con orificios que se encuentran conectados eléctricamente entre si de manera interna, habitualmente siguiendo patrones de linea en el cual se pueden insertar componentes electrónicos y cables para armado prototipado de circuitos electrónicos y sistemas similares. Esta placa esta hecha de un material aislante y de un conductor, este último conecta los diversos orificios entre si. Esta placa se compone de tres bloques, dos que usualmente se destinan para la corriente y uno de centro donde van los componentes, en la parte del centro los orificios están conectados entre si mediante columnas, mientras que las dos partes para la corriente están conectados entre si mediante filas.

2.  Potencia de trabajo del led 

Los sistemas de iluminación LED, a diferencia de los sistemas convencionales de iluminación, van alimentados con corriente continua (DC), por ello al ser enchufados a la corriente alterna (AC) necesitaremos hacerlo a través de una fuente de alimentación o driver para su funcionamiento. Esta potencia total consumida por la luminaria se llama potencia aparente (KVA) es la suma de estas dos potencias:

- Potencia activa (kW): Es la energía eléctrica transformada en trabajo útil, en el caso de los LED es la potencia que realmente necesita nuestra luminaria LED para iluminar

- Potencia reactiva (kWr): Es la energía que realmente usa el equipo para su funcionamiento.
Potencia aparente (KVA) =  Potencia activa (kW) + potencia reactiva (kWr)

- Factor de potencia: El factor de potencia se mide en una escala de 0 a 1,0. Si un sistema eléctrico funciona con una eficacia del 100% (toda la energía consumida es aprovechada) el factor de potencia será de 1 (El máximo). Si un sistema eléctrico sólo logra el aprovechamiento de un 50% de la energía su factor potencia será de 0,50. Cuanto menor sea el factor de potencia más se desaprovecha la energía, normalmente en forma de calor, que además provoca el deterioro de los materiales y un posible mal funcionamiento del sistema. Cuanto mayor factor de potencia tenga una luminaria LED, más eficiente será y más vida útil tendrá y rentable será su compra. _(Información obtenida de LEDBOX)_

3.  Diagrama Eléctrico
- Primer circuito "BLINK"

Circuito LED

![](http://i.imgur.com/JgGzN.png)

Diagrama

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/LED_circuit.svg/220px-LED_circuit.svg.png)

Esquema experimental LED

![](https://aprendiendoarduino.files.wordpress.com/2019/06/115e7-programablinkarduino.png?w=625)

- Segundo circuito, Potenciometro 

Diagrama

![](https://www.prometec.net/wp-content/uploads/2014/10/img_12_2-300x248.jpg)

Esquema

![](https://programarfacil.com/wp-content/uploads/2016/03/Potenciomentro_monitor_serie_bb-768x296.jpg)


4.- Los códigos se adjuntan en la sección "Proyect", tanto el código de "blink" como el de "readserial".