# Clases y Objetos
Por definición son los conceptos más importantes cuando se refiere a Programación Orientada a Objetos ya que estos dos conceptos se complementan debido a que los objetos se crean a partir de clases y las clases son plantillas para crear objetos
## Clase
Son “plantillas” que especifican el comportamiento y los atributos de los objetos de la clase, quiere decir que proviene nuestro objeto en la que se establecen los atributos y métodos que contendrán dicho objeto.
Son templates de un conjunto de objetos.
Antes de crear o usar un objeto debemos crear una clase.
## Objetos
Un objeto es todo lo que involucra el dominio del problema planteado; es decir, son entidades, sujetos o cosas que se necesitan para plasmar la solución a un nivel informático.
Los objetos están formados por dos elementos que son los _datos_ y los _métodos_
### Datos
Son un conjunto de atributos que describen la forma o apariencia del objeto
### Métodos
Conjunto de acciones que se implementan para manipular los datos de entrada, salida y los procesos.
Por ejemplo para crear una clase y objeto, se recomienda que el nombre de la clase empiece con mayúscula y quedaría de la siguiente forma.
```
class Ejemplo_clase:
    def __init__(self):
        print ("Hola mundo")

objeto = Ejemplo_clase()
```
Para hacer referencia a atributos se usa la sintaxis estándar de todas las referencias a atributos en Python: objeto.nombre
# Constructores
Se ejecuta con la palabra reservada new cuando se requiere indicar en miniespecificación o lenguajes como Java.
Inicializa valores 
Existen dos tipos de constructores:
### Constructor predeterminado
Es el constructor el cual no acepta ningún argumento o valor y como definición tiene un solo argumento que es una referencia a la instancia que se construye
```
class Ejemplo_constructor:
    def __init__(self):
        ejemplo = 'Soy ejemplo de un constructor predeterminado'
        print(ejemplo)

objeto = Ejemplo_constructor()
```
### Constructor parametrizado
Este constructor toma como primer argumento al _self_ y los demás argumentos serán los dados por el programador
```
class Constructor_parametrizado: 
    def __init__(self, a, b): 
        self.primero = a
        self.segundo = b
      
    def pantalla(self): 
        print("Primer número = " + str(self.primero)) 
        print("Segundo número = " + str(self.segundo)) 
        print("Suma = " + str(self.respuesta)) 
  
    def respuestas(self): 
        self.respuesta = self.primero + self.segundo 
  
objeto = Constructor_parametrizado(1000, 2000) 
  
objeto.respuestas()
  
objeto.pantalla()
```
# Bibliografía
### Weisfeld, M. (2008). The object-oriented thought process. Pearson 
Education.
### Mundo, H. (1994). Programación orientada a objetos.
### Álvarez, M. A. (2001). Qué es la programacion orientada a objetos. Desarrolloweb. https://desarrolloweb. com/articulos/499. php (acceso: 03 de junio de 2022).
### Gallardo López, D., & Pomares Puig, C. (2008). Programación orientada a objetos. Lenguajes y Paradigmas de Programación.
