Investigación SDN: [SDN - Proyecto Final.docx](https://github.com/Khadahel/Proyecto-Final---Redes/files/11509006/SDN.-.Proyecto.Final.docx)

`1. Metodología:` Los pasos realizados en el montaje y configuración de la topología fueron: 


1. Importar las bibliotecas necesarias: Para la implementación de la topología fue necesaria la instalación de dos bibliotecas en el entorno de desarrollo antes de la inicialización de su configuración. Estas bibliotecas fueron 

     -> mininet: Esta biblioteca es necesaria para trabajar con Mininet y crear la topología de red.

     -> snd: Esta biblioteca es necesaria para utilizar SND y configurar el controlador SND en la topología.

2. Crear una instancia de Mininet usando la clase Mininet() para iniciar la simulación de la red.

3. Agregar los switches necesarios mediante el comanto net.AddSwitch()

4. Crear cuatro hosts utilizando la clase Host y añadirlos a la instancia de Mininet. Se pueden crear los hosts mediante el comando net.AddHost.
Luego, se conectarán los hosts a los switches correspondientes utilizando el método "addLink" de la siguiente manera para los tres switch:

![image](https://github.com/Khadahel/Proyecto-Final---Redes/assets/125773121/b181dfc9-a876-483a-be03-f6f70a689a69)

Topología: 

![WhatsApp Image 2023-05-18 at 9 52 55 AM](https://github.com/Khadahel/Proyecto-Final---Redes/assets/125773121/7d86d301-a3e0-41a6-960f-f21ec8739ca9)


Iniciar Mininet:

5. Iniciar la instancia de Mininet utilizando el método net.start(). Además, se debe esperar a que la inicialización se complete antes de continuar con los pasos posteriores. Para esto, se utiliza el método net.waitConnected() en la instancia de Mininet para esperar hasta que todos los nodos estén conectados correctamente.


6. Se crea una instancia del controlador SND utilizando la clase SNDController. Se configuran los parámetros necesarios, como la dirección IP y el puerto del controlador en la máquina virtual, siendo el puerto 22 en este caso. El puerto del controlador POX es 6633
Iniciar el controlador.

7. Se ejecuta la topología de la red y se permite la interacción con ella. Para esto, se utiliza el método CLI().
Se invoca al método CLI() en la instancia de Mininet para abrir la interfaz de línea de comandos de Mininet, desde la cual se pueden ejecutar comandos y probar la red simulada.
Se utilizan entonces los comandos ping e iperf para enviar y recibir datos.

Verificación del envío y recibo de paquetes en al topología.

![image](https://github.com/Khadahel/Proyecto-Final---Redes/assets/125773121/c95b4431-901a-4bc2-a354-08c28e375fb6)


Al finalizar, utiliza el método net.stop() para detener la simulación y liberar los recursos.

`2. Resultados y análisis:` Fue asignada una dirección IPv4 a cada host y para verificar la conectividad entre ellos, se utilizaron comandos ping, pingall e iperf. Para tener una guía gráfica de la topología se utilizó Miniedit y en este programa se representó gráficamente todas las configuraciones y conexiones realizadas en los scripts de Mininet. 

`3. Conclusiones:` Mediante la aplicación de este proyecto, fue posible determinar la importancia y utilidad de las máquinas virtuales para simular redes empresariales con requerimientos cercanos a la vida real, además de ser útiles debido a la capacidad de configuración que estas proveen al usuario. Garantizan una aplicación práctica de configuraciones que puedan ser requeridas en un entorno laboral en la que se pueden llegar a aplicar diferentes conceptos informáticos que un ingeniero podrá encontrarse, proporcionando soluciones a partir de la adaptación de la situación. Este proyecto permitió recordar conocimientos básicos de programación para utilizar el software de manera eficiente y dar solución al requerimiento dado. 
