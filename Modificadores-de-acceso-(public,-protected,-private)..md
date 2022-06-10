# Modificadores de acceso (public, protected, private)
Bien, en java tenemos 4 modificadores de acceso:

•	Private: Cuando un método o atributo (variable) es declarada como private, su uso queda restringido al interior de la misma clase, no siendo visible para el resto. Una clase no puede ser Private, sólo atributos y métodos.

•	(default): Si no se le asigna ningún modificador al elemento (variable, método y clase) Java asigna uno denominado "por defecto" el cual permite la visibilidad de los elementos(variables, métodos y clases) en clases que se encuentren en el mismo paquete(posteriormente explicaremos los paquetes)

•	Protected: Un método o atributo definido como protected es visible para las clases que se encuentren en el mismo paquete y para cualquier subclase de esta aunque este en otro paquete. Este modificador es utilizado normalmente para Herencias, así que lo estudiaremos más a fondo cuando lleguemos a las Herencias.

•	Public: El modificador public ofrece la máxima visibilidad, una variable, método o clase con modificador public será visible desde cualquier clase, aunque estén en paquetes distintos


JAVA

<img width="516" alt="Captura de Pantalla 2022-06-10 a la(s) 13 04 16" src="https://user-images.githubusercontent.com/93013179/173125106-df8ed48c-8813-4ac6-b37c-19b78c24246f.png">

En este caso hemos inicializado únicamente los atributos en privado, y hemos repasado las diferencias y los diferentes tipos de modificadores de acceso, por lo cual ya sabemos la diferencia dentro de nuestro programa y cuál es su utilidad correspondiente

KOTLIN

<img width="456" alt="Captura de Pantalla 2022-06-10 a la(s) 13 05 25" src="https://user-images.githubusercontent.com/93013179/173125272-31fd3407-9190-4c4e-9073-9adfee3d5469.png">

En este lenguaje de programación sí que hay una diferencia como ya lo habíamos repasado anteriormente pero ahora lo vamos a aclarar más a fondo, en este lenguaje de programación no se utiliza la palabra públic y es el mismo IDE 
<img width="467" alt="Captura de Pantalla 2022-06-10 a la(s) 13 09 12" src="https://user-images.githubusercontent.com/93013179/173125645-518386e2-9795-488a-b471-d28bbe576aaa.png">
el cual sugiere no utilizar esta palabra ya que es irrelevante, esto quiere decir que el lenguaje de programación entiende que si no se le pone modificador de acceso, por defecto tendrá que ser público, mientras que si se define el modificador de acceso como privado si lo aceptará
