Para crear un objeto de una clase determinada, es decir, _instanciar una clase_, se usa el nombre de la clase y luego se añaden paréntesis (como si se llamara a una función).  

![Ejemplo objeto en pyhton](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen7.png)  

Este código, está creando una nueva instancia de la clase “MiClase” y asigna dicho objeto a la variable “obj”. Lo que significa, que crea un objeto vacío, sin estado.  
Se puede dar el caso, de que ciertas clases necesiten crear instancias de objetos con un estado inicial, es por ello que, Lozano (2018) menciona que esto se logra implementando el método especial __init__().  (conocido como el constructor de la clase) e invocando cada vez que se instancia un nuevo objeto.  
El método __init__() determina un primer parámetro especial (self). Pero puede especificar otros parámetros siguiendo las mismas reglas que cualquier otra función.  
#### Constructor de una clase denominada coche: 
 
![Ejemplo constructor](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen8.png)  
 
En este caso, además del parámetro self, se presentan los parámetros “color” y “aceleración”, mismos que determinan el estado inicial de un objeto del tipo de la clase, en este caso (clase Coche).  
Finalmente, para lograr instanciar un objeto de tipo coche, debemos pasar como argumentos el color y la aceleración de la siguiente manera: 
 
![Ejemplo instanciar objeto](https://github.com/ProgOrientadaObjetos-PPA-AA2022/consulta01-grupo006/blob/main/Im%C3%A1genes%20wiki/Imagen9.png)