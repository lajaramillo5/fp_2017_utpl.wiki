# Instalación de netbeans en windos
1.	Primero entramos al navegador e ingresamos a la página www.oracle.com , nos dirigimos a la pestaña Downloads y damos clic en Java SE.
2.	Damos clic en “NetBeans with JDK 8” para poder iniciar con la descarga.
3.	Aceptamos los términos y condiciones de Oracle para poder continuar con la descarga.(para la descarga debemos ver qué tipo de procesador tiene nuestro ordenador (86x para 32bits y 64x para 64bits).
4.	Cuando la descarga haya finalizado, nos dirigimos a nuestra carpeta de Descargas y le damos doble clic para que inicie el instalador. 
5.	Al iniciar el instalador le damos clic en “Next” y nos pedirá que indiquemos la ruta de instalación para JDK en nuestro equipo. 
6.	Al terminar de elegir nuestra ruta para la instalación de JDK pinchamos en “Next” y nos pedirá que indiquemos la ruta para la instalación de NeatBeans y sus componentes. 
7.	Al terminar de elegir la ruta para la instalacion de NeatBeans y sus componentes damos clic en “Next” y nos saldra un dialogo final indicandonos las rutas elegidas para su instalación, al estar de acuerdo con las rutas establecidas damos clic en “Install” para terminar con el proceso. 
8.	Al dar clic en “Install” empezará la instalación de JDK y Neatbeans. El proceso tardara de 5 a 10 minutos dependiendo de su procesador y velocidad de internet. 
9. Al finalizar el proceso de instalación nos aparecerá un cuadro de dialogo final, damos clic en “Finish”
# Instalacion de netbeans en linux
1. Esto es necesario para poder instalar Netbeans, primero vamos a visitar este enlace: http://www.oracle.com/technetwork/java/javase/downloads/index.html Seleccionan el enlace de la izquierda
2. Luego seleccionan la arquitectura y el archivo .tar.gz para descargarlo (si tienen una distribución que use rpm, pues enhorabuena!, descarguen ese y pueden saltarse la instalación del JDK descrita aquí, los que usamos debian-based sigamos)
3. Para poder instalarlo una vez completan la descarga, proceden a abrir una terminal y siguen estos pasos
   * Se mueven a la carpeta a donde se descargo el archivo con el comando cd, por ejemplo cd /home/usuario/Descargas
*    Adquieren permisos de administrador--> sudo su
*    Una vez como administrador, crean el directorio /usr/lib/jvm -->mkdir -p /usr/lib/jvm
*    Luego mueven el archivo a /usr/bin/jvm-->mv jdk-.tar.gz /usr/lib/jvm/
*    Se mueven a la carpeta /usr/bin/jvm:-->cd /usr/lib/jvm/
*    descomprimen el .tar.gz-->tar -xvf jdk-.tar.gz
*    Y así de simple, ya estará listo el JDK para que Netbeans lo pueda usar, así que ahora podremos pasar a instalar este 
*    excelente IDE.
*    Nota, para ahorrar espacio en disco, pueden luego borrar el .tar.gz con el comando rm -->rm jdk-.tar.gz
4. Descargar e Instalar Netbeans
Visitan este enlace y seleccionan su sistema operativo (es multi-plataforma eh!), arquitectura…:
https://netbeans.org/downloads/
En este caso, descargaré la versión que tiene todo incluido, a ustedes, toca revisar la que mas les convenga (aunque la que trae de todo no es mala opción, nunca se sabe cuando podría hacer falta y el espacio que ocupa ya instalado es de unos 700mb por todo).
5. Esperamos un rato a que termine la descarga y luego Abren una terminal y adquieren permisos de administrador-->sudo su
6. Luego con el comando cd localizan el archivo, tal y como hicieron con el .tar.gz del JDK, entonces, una vez localizado 7. El .sh hay que darle permisos de ejecución-->chmod 755 archivoInstalador.sh
8. Para poder ejecutar el archivo con el comando sh, así:-->sh archivoInstalador.sh
9. Luego, ya saben, como si de un instalador de Windows se tratase: siguiente, siguiente siguiente, acepto los términos y condiciones
10. Sino, les aparecerá un mensaje de error, que falta el JDK y les de un enlace para descargarlo (el que aparece al inicio de esta entrada).
Ahora, posiblemente aparecerán pantallas de la ruta de la instalación de Glassfish y Apache Tomcat (esto en caso de haberlas marcado para instalación al principio), basta con click en siguiente, a menos que sepan lo que hacen y prefieran cambiar la ruta predeterminada.
Finalmente se instalará y podrán ejecutarlo con el comando “netbeans”. O bien, entontrarlo en su menú principal, en caso de Xfce, aparece en la categoría de “Desarrollo” del Whisker Menu.
