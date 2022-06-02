# Clases y Objetos
Una clase es una plantilla en la cual proviene nuestro objeto en la que se establecen los atributos y métodos que contendrán dicho objeto.
Por ejemplo para crear una clase se recomienda que el nombre de la clase empiece con mayúscula y queda de la siguiente forma.
```
class Ejemplo_clase:
    def __init__(self):
        print ("Hola mundo")

objeto = Ejemplo_clase()
```
Para hacer referencia a atributos se usa la sintaxis estándar de todas las referencias a atributos en Python: objeto.nombre
# Constructores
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
