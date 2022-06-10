# Constructores
Un "constructor" es un método especial que se ejecuta en el momento que se crea un objeto de la clase (new).  Su misión es reservar memoria e inicializar las variables miembro de la clase.



Debemos tener en cuenta ciertas cosas a la hora de crear un constructor:

Los constructores no tienen valor de retorno, ni siquiera "void".

El nombre tiene que ser el mismo que el de la clase.

Una clase puede tener varios constructores, se diferencian así mismo por la cantidad de argumentos y su tipo(sobrecargados), mas adelante explicaremos lo que son métodos sobrecargados y sobrescritos.
En caso de no poner ningún constructor, Java nos pone un por defecto (invisible), con el mismo nombre y modificador de acceso que la clase y con una sola linea de código (super()). TODAS las clases llevan constructor, ya sea explicito o implícito.
Una cosa antes de continuar, vamos a hacer referencia a palabras claves de Java (this, super), en el siguiente post explicaremos que quiere decir, y completaremos la información que vaya dando en este post. 

Un constructor de una clase puede llamar a otro constructor de la misma clase haciendo referencia con la palabra clave this. Esta palabra clave solo puede aparecer en la primera linea de código de un constructor.

Un constructor de una subclase puede llamar a otro constructor de su superclase con la palabra super();

Los constructores pueden tener cualquiera de los 4 tipos de modificadores de acceso (public, protected, default o package y private)

Dentro de una clase los constructores solo pueden ser llamados por otros constructores o por métodos "static".

JAVA

<img width="802" alt="Captura de Pantalla 2022-06-10 a la(s) 1 05 53" src="https://user-images.githubusercontent.com/93013179/173001132-305034b3-38ce-4d24-ba11-085a3a7f4c2e.png">

El constructor que utilizaremos es el de fracción y llamamos a las variables numerador y denominador, este constructor no servirá para establecer el valor de numerador y el denominador, a su vez también nos servirá para verificar y validar datos lo cual veremos más adelante

KOTLIN

![Captura de Pantalla 2022-06-10 a la(s) 12 26 42](https://user-images.githubusercontent.com/93013179/173119681-7a2475be-8230-4810-a3f2-ea3e4fc3622d.png)

Los constructores en este lenguaje de programación son un poco diferentes, debido a que se necesita la palabra constructor para definir uno, sin embargo estos constructores no se pueden nombrar simplemente se declara que es un constructor y dentro de este constructor se colocan las variables a utilizar las cuales deben estar definidas según su tipo, en este caso debe ser un entero, esto contrasta mucho en la inicialización de sus atributos 

