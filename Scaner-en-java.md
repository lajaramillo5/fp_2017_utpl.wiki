# ¿Que es scaner en java?
 La clase Scanner de Java provee métodos para leer valores de entrada
de varios tipos y está localizada en el paquete java.util. Los valores de
entrada pueden venir de varias fuentes, incluyendo valores que se entren por
el teclado o datos almacenados en un archivo.
Para utilizar esa clase tenemos que crear primero un objeto de ella
para poder invocar sus métodos. La siguiente declaración crea un objeto de la
clase Scanner que lee valores de entrada del teclado.
Scanner teclado = new Scanner(System.in);
El propósito de pasar a System.in como argumento es conectar o
establecer una relación entre el objeto tipo Scanner, con nombre teclado en la
declaración anterior, y el objeto System.in, que representa el sistema
estándar de entrada de información en Java. Si no se indica lo contrario, el
teclado es, por omisión, el sistema estándar de entrada de información en
Java. 
## Java Scanner para lectura de datos
1. Escribir el import
 La clase Scanner se encuentra en el paquete java.util por lo tanto se debe incluir al inicio del programa la instrucción: import java.util.Scanner;
2. Crear un objeto Scanner
Tenemos que crear un objeto de la clase Scanner asociado al dispositivo de entrada.
Si el dispositivo de entrada es el teclado escribiremos:
Scanner sc = new Scanner(System.in);
Se ha creado el objeto sc asociado al teclado representado por System.in
Una vez hecho esto podemos leer datos por teclado.

** Ejemplo de lectura por teclado de un número entero:

int n;
System.out.print("Introduzca un número entero: ");
n = sc.nextInt();
## Obtener datos desde un archivo

La forma de obtener el contenido de un archivo con la clase Scanner es sin duda muy limpia, lo que cambia son los parámetros que se pasan al constructor, esta vez sera un objeto File: 

Scanner entrada=new Scanner(System.in);
 long numero=-1;
 
 try
 {
      entrada = new Scanner(new File("ruta_a_miArchivo/miArchivo"));
 
      while (entrada.hasNextLong()) 
      {
         numero = entrada.nextLong();
      }
      
     entrada.close();        
  
 } 
 catch (FileNotFoundException e)
 {
     e.printStackTrace();
 }
     
System.out.println(" numero: "+numero);
## Obtener datos desde una variable String
Igualmente a un objeto Scanner se le podría pasar una variable String en vez de un archivo

Scanner entrada=new Scanner(System.in);
 
float cantidad1=0.0f;
 
int cantidad2=0;
 
String cantidad3="";
 
String cantidad4="";
 
String texto="cantidad: 45,14 cantidad: 3262625 cantidad: 2x10^4 cantidad: cuatro ";//float con coma
 
 
    
entrada = new Scanner(texto).useDelimiter("\\s*cantidad:\\s*");
 
 
 
cantidad1=entrada.nextFloat();
 
cantidad2=entrada.nextInt();
 
cantidad3=entrada.next(); 
 
cantidad4=entrada.next();
 
entrada.close();
 
    
System.out.println(cantidad1);  
System.out.println(cantidad2);
System.out.println(cantidad3);
System.out.println(cantidad4);
## Especificar una base para un número dado
Otra utilidad interenzante tiene que ver con los números, algunos métodos aceptan un parámetro numérico correspondiente a la base con la que se quiere manejar un número y de cierta manera no estar siempre con los decimales, ejemplo: 

Scanner entrada=new Scanner(System.in);    
   
   
System.out.print("Ingrese un octal: ");
  
//se espera un número en base 8 es decir caracteres del 0 al 7  
int numero = entrada.nextInt(8); 
 
System.out.println("el número octal ingresado, en decimal es: "+numero);
   
System.out.print("Ingrese un hexadecimal: ");
       
//se espera un número en base 16 es decir caracteres del 0 al 9 y/o A a la F
numero = entrada.nextInt(16); 
 
System.out.println("el número hexadecimal ingresado, en decimal es: "+numero);
    
System.out.print("Ingrese un binario: ");
        
//se espera un número en base 2 es decir solo caracteres 0 y 1
numero = entrada.nextInt(2); 
 
System.out.println("el número binario ingresado, en decimal es: "+numero);

### Bibliografia
* http://www.programacion-java.carimobits.com/Documentos%20en%20PDF/La_clase_estandar_Scanner_de_Java%20v%202Web.pdf
* http://puntocomnoesunlenguaje.blogspot.com/2012/08/java-scanner.html
* http://empezandoconjava.blogspot.com/2012/01/clase-scanner-en-java.html
