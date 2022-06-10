# Atributos (clase e instancia)

Que son los atributos:

_**Definición:**_

Los atributos determinan el estado que tiene un objeto. Estos pueden ser tipo de datos primitivos u objetos de cualquier clase.

_**Atributos de Instancia**_

Los atributos de instancia son aplicables a un solo objeto. Determinan el estado en el que se encuentra un objeto.

_**Atributos de clase:**_

Un atributo de clase es un atributo común a todos los objetos instanciados de la clase. Al estar definido en la clase no hace falta instanciar la clase para utilizarlo. Las constantes se suelen definir como atributos de clase

JAVA

<img width="489" alt="Captura de Pantalla 2022-06-10 a la(s) 1 03 34" src="https://user-images.githubusercontent.com/93013179/173000867-145c472a-4993-41a8-a992-94fbf5c31777.png">

Para comenzar las instancias y las clases primero debemos identificar que se necesita dependiendo del tipo de problema planteado, en este caso como estamos haciendo una división de fracciones primero debemos aclarar como instancia que la cantidad de numerador de una fracción solo puede ser uno, y la cantidad de denominadores también solo será uno, eso quiere decir que los atributos de fracción los cuales son numerador y denominador solo tendrán el valor de uno


KOTLIN

![Captura de Pantalla 2022-06-10 a la(s) 12 24 38](https://user-images.githubusercontent.com/93013179/173119329-b601f21a-98ce-4e02-8b0d-468e56c6b8ad.png)

En Kotlin nos encontramos diferencias bastante evidentes en la creación de instancias y atributos, quién es el lenguaje de programación debemos inicializar los atributos con la palabra "var", se necesita inicializar con el valor que se va a utilizar en este caso como utilizaremos enteros y por esta razón inicializaremos el atributo en cero
Para inicializar las instancias se necesitará de una declaración especial, para inicializar las instancias primero necesitamos ponerlas dentro de un método llamado "companion object", en el cual iniciaremos nuestra instancia con la palabra "var", Y le daremos el valor que le corresponde, en este caso la cantidad de numeradores y denominadores es uno por cada fracción
