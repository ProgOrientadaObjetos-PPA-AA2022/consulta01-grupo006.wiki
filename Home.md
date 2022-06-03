<div class=text-justify>
# **CLASES, CONSTRUCTORES Y OBJETOS EN PYHON**
  Como es de nuestro conocimiento “Python también permite la programación orientada a objetos, que es un paradigma de programación en la que los datos y las operaciones que pueden realizarse con esos datos se agrupan en unidades lógicas llamadas objetos” Sánchez (2021).

![Ejemplo de clases, objetos y constructores en python](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen1.png)

### **Clases en Pyhton:**
  En base a los conceptos tratados en clase, podemos decir que una clase es una plantilla genérica de un objeto que proporciona variables iniciales de estado (donde se guardan los atributos) e implemente comportamientos o métodos.  
  Según Python Software Foundation (2020) las clases en este lenguaje de programación, nos brindan una forma de empaquetar datos y funcionalidad juntos. Cuando se crea una nueva clase, estamos creando un nuevo tipo de objeto, de manera que se permita crear nuevas instancias de este tipo, donde cada instancia de clase posea atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.  
  En comparación con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas, siendo así, una combinación de los mecanismos de clases encontrados en C++ y Modula-3.  
  Las clases de Python, además, suministra todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de su(s) clase(s) base, y un método puede llamar al método de la clase base con el mismo nombre. Los objetos pueden tener una cantidad arbitraria de datos de cualquier tipo. Igual que con los módulos, las clases participan de la naturaleza dinámica de Python: se crean en tiempo de ejecución, y pueden modificarse luego de la creación.  
#### SINTAXIS DE DEFINICIÓN DE CLASES
La manera más simple de definir una clase se visualiza así:

![Ejemplo de definición de clase Pyhton](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen2.png)  

  Entonces, para crear una nueva clase, se emplea la palabra reservada class, seguido de un nombre escrito en minúscula, a excepción de la primera letra de cada palabra, ya que estas van en mayúscula y sin guiones bajos.  
  Cabe recalcar, que las definiciones de clases son similares a las definiciones de funciones (instrucciones def) ya que deben ejecutarse antes de que se efectúen (De preferencia se debe poner una definición de clase dentro de una rama de un if, o dentro de una función.)
  Las definiciones de funciones dentro de una clase usualmente poseen una lista de argumentos peculiar, dictada por las convenciones de invocación de métodos.  
  Python Software Foundation (2020) menciona que, cuando se ingresa una definición de clase, se crea un nuevo espacio de nombres, el cual se usa como ámbito local; por lo tanto, todas las asignaciones a variables locales van a este nuevo espacio de nombres. En particular, las definiciones de funciones asocian el nombre de las funciones nuevas allí.   
  Cuando una definición de clase se finaliza normalmente se crea un objeto clase. Básicamente, este objeto envuelve los contenidos del espacio de nombres creado por la definición de la clase.  
  El ámbito local original (el que tenía efecto justo antes de que ingrese la definición de la clase) es restablecido, y el objeto clase se asocia allí al nombre que se le puso a la clase en el encabezado de su definición.
</div>