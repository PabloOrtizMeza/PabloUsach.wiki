#                                            Tercer informe de laboratorio
##  Alumnos: Pablo Ortiz Meza, Daniel Riquelme Alarcón, Esteban Rosas Olivares
## Profesor guía: Marcelino Araya
##  USACH 
### Resumen
> En la tercera experiencia de laboratorio, en grupos conformados por 3 alumnos, se le asigno a cada uno de estos un sensor y un adaptador, cada grupo debía ingeniárselas de forma en que estos dos instrumentos funcionaran correctamente.

### Objetivo General
Poder realizar un circuito FUNCIONAL con al menos un adaptador y un sensor.

### Materiales
- Arduino Uno R3 (Marca AMG kits)
- Protoboard 400 puntos (Marca AMG kits)
- Sensor ultrasonico de Distancia
- Resistencia
- Led
- Cables
- Cable conexión USB

### Metodología experimental

Primero, con el fin de administrar bien los tiempos, a cada uno de los integrantes se le dio una tarea distinta,en un principio cada integrante se encarga de investigar las mejores propuestas para armar el circuito, posteriormente un integrante se encargaba de comprobar que los programas funcionen correctamente, otro integrante se encarga del montaje del circuito, y un ultimo se encargaba de verificar y apoyar a los otros dos integrantes.

Se realizo un circuito donde solo utilizamos el sensor ultrasonico de distancia con el fin de comprobar su correcto funcionamiento, para esto buscamos un código en internet (Ver en github en code), donde al hacer correr este programa (en el software de arduino) mediante la herramienta "Monitor Serial", se pudo observar la distancia detectada por este sensor en centrimetros [cm], un vez de verificar que el sensor estuviese en correctas condiciones se procede a conectar un LED que es el actuador en nuestro circuito, para esto tambien se investigo un programa en internet (Codigo tambien en la seccion de CODE en github), donde este LED se enciende en el momento que un objeto se interpone a menos de 200 [cm].


## Diagrama Eléctrico

- Primer circuito, Solo sensor

![](http://www.naylampmechatronics.com/img/cms/Blog/Tutorial%20arduino%20y%20HC-SR04/Tutorial%20sensor%20ultrasonico%201.jpg)

- Segundo circuito, Sensor y Actuador


![](https://www.prometec.net/wp-content/uploads/2014/10/Img_18_11-600x432.jpg)
![](https://www.prometec.net/wp-content/uploads/2014/10/Img_18_2.jpg)



