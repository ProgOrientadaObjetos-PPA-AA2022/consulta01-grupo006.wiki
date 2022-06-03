## Constructores en Python
Se denomina “constructor” al método especial con el que Python instancia un objeto usando las definiciones encontradas en la clase.  
En otras palabras, la tarea de los constructores es inicializar (asignar valores) a los atributos de una clase cuando se crea un nuevo objeto.  
“En Python, existen “métodos mágicos” construidos con un nombre en especial y llamados bajo las circunstancias necesarias únicamente, ya que la llamada directa de estos métodos no es usual en el ámbito de un programa” (Solvetic, 2013).  
El método _init_ es el encargado de fungir como constructor, es decir que este va a inicializar una serie de atributos y ejecutar el código que le definamos al momento de que se cree un objeto de la clase, al ser llamado “__init__” con dos guiones bajos al inicio y final de la palabra init entonces ya tiene la sintaxis adecuada para que Python lo tome como un método “mágico” y sepa que debe ejecutarse al momento de hacer una instancia de la clase.  
Además, se usa la palabra clave “self” en el método __init__() para dar valor inicial a cada atributo de la instancia que se está inicializando. No es necesario declarar o crear variables antes de inicializarlas o asignarles valores para que podamos dar valores iniciales a los atributos de la instancia >(DelftStack, 2022). 
 
### TIPOS DE CONSTRUCTORES

Según Lima (2018) existen dos tipos de constructores y son:  
- #### Constructor predeterminado:  
Es un constructor simple que no acepta ningún argumento. Su definición tiene solo un argumento que es una referencia a la instancia que se está construyendo.  

Por ejemplo:  

![Ejemplo constructor](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen3.png)

Salida:   

![Ejemplo salida constructor](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen4.png)

- ### Constructor parametrizado:  
Es un constructor que recibe parámetros. El constructor parametrizado toma su primer argumento como una referencia a la instancia que se está construyendo conocida como “self” y el resto de los argumentos son proporcionados por el programador.

Por ejemplo:  

![Ejemplo Constructor Parametrizado](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen5.png)

Salida:
  
![Ejemplo salida constructor parametrizado](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen6.png)  


